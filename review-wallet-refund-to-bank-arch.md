# Arch review — Refund wallet to bank (plan-wallet-refund-to-bank.md)

Reviewer: rajit-backend-arch, 2026-11-29. Advisory, read-only. Checked against the code on `dev`
(`razorpay/controller.js`, `distributed-cache.utils.js`, `wallet.repository.js`, `reopen.service.js`,
`razorpay-capture.utils.js`, `refund.utils.js`, `cron-job-state.js`, `mongo-index.utils.js`,
`payment-alert-*.js`) and the Razorpay idempotent-refund docs.

## Verdict: APPROVE WITH CHANGES

The skeleton is right: write the record and debit first, then call Razorpay, then settle. Every
transition is a conditional update. An unclear result never re-credits. Duplicates are guarded by
the idempotency key plus `receipt`. This is the correct order for money. The holes are all in one
place: **what counts as proof that a refund failed**, plus a few operational gaps. Each fix is small.
None needs a new component.

## Answers to the review questions

**Q1. Crash points.** I walked every window:
- After txn1, before HTTP: covered.
- After HTTP 2xx, before txn2: covered.
- Webhook before txn2: covered.
- Webhook replay or out-of-order delivery: covered.
- Cron racing the webhook: covered.

The FROM-state filter carries all of these, and I could not break it.
- (a) **Sent twice:** this needs Razorpay to fail BOTH the idempotency key AND the documented
  duplicate-`receipt` check, and our list to also miss the refund. Not a realistic hole.
- (b) **Debited, never sent, never re-credited:** **YES, by design, with no exit.** See H3.
- (c) **Re-credited AND sent:** **YES, one narrow path.** A 4xx is currently treated as proof of
  failure. See H1/H2.

**Q2. Idempotency.** The key is `recordId`, so it is stable across cron re-sends. It is 24 chars of
`[0-9a-f]`, which is valid (Razorpay needs at least 10 chars, `[A-Za-z0-9_-]`). The docs **do not
state a key lifetime**. So the plan is right not to rely on the key, and right to also send
`receipt`. The docs say `receipt` "is treated as an idempotency key": a reused receipt on the same
payment returns **400 "Duplicate receipt found for this refund request"**. That 400 is the problem
in H1. The docs also do not say what a replayed key returns after the first refund FAILED. Either
answer (the failed entity, or a duplicate-receipt 400) is safe only once H1 is fixed.

**Q3. Transactions.** The txn1 boundaries are correct. `debitCoinsInSession` / `creditCoinsInSession`
that do not re-wrap errors are the right fix. `deductWallet` (`wallet.repository.js:49-68`) does turn
every driver error into an `errorUtils(400)`. Every txn (txn1, applyOutcome, reopen) must start with
`readPreference:'primary'`, as in the house pattern at `admin/src/routes/order/controller.js:535`.
The connections are `secondaryPreferred`, so reads outside a txn can be stale. That is fine for
advisory reads, because the unique indexes are the real guard. But see M5 and L1. Building the
indexes at admin boot, checking them with `missingIndexes` (which checks key, unique and the partial
filter) and failing closed is correct. The collection must exist before the first txn touches it,
and `ensureIndexesFor` creates it.

**Q4. Cap math.**
- `computeRefundOwed` semantics match the plan: `refundedAmount` is the running total and reopen
  resets it to 0.
- The concurrent per-order sum is safe. All refunds on an order belong to one user, so they all
  write the same wallet doc, and the WriteConflict serialises them.
- Dashboard refunds are covered by the live `refundable`.
- Gap: duplicate payments, see M4.
- Paise: an order of ₹1252.30 can only send ₹1252 to the bank. The 30 paise stays stranded (L5).

**Q5. Webhook.**
- Signature verification is reused correctly. `validateWebHook` runs before any branch.
- Ignoring unknown refund ids is correct.
- Ordering with `payment.*` is not a concern, because non-capture events are acked first.
- Fixes needed: an extra alert (M3), primary reads (L1), and its own alert code (L3).

**Q6. Cron.** The `cron-job-state` lock is correct for a single runner. But the lock is time-based,
and there is a second runner outside it (the `/recheck` route). Fixes: M1 (per-record claim) and M2
(`nextCheckAt` is never set on insert). The stuck-record story is H3.

**Q7. OTP.** Sound. I checked the encoding:
- `set` stores `JSON.stringify(string)`.
- `releaseLockSafe` stringifies ARGV the same way, so the Lua compare matches.
- The NodeCache fallback compares strings with `===`, so it also matches.
- `get` returns the inner string, which is passed back unchanged.

When Redis drops, `getRedisClient` falls back to the per-process NodeCache *on each call*, so a
challenge written to Redis can't be found on that call. The result is 410, which fails closed. The
counters also degrade to per-process while Redis is down. That is acceptable: a 6-digit code with 5
guesses per challenge and a cap on challenges leaves a negligible chance of guessing.

## Findings

### High

**H1 — "Duplicate receipt" 400 is treated as proof of failure** (§0 D4(b), §2 classify/applyOutcome,
§4 row "Idempotency key expired + refund existed").
- Razorpay returns this 400 only when a refund with our receipt **already exists** on that payment.
- Today it is classified DEFINITE_4XX. If the follow-up list misses the refund (because of lag, or
  because the refund is still being created after the first attempt timed out), the record goes
  FAILED and the wallet is re-credited. The customer then gets the money twice. Example: ₹500 to the
  bank, plus 500 coins back.
- **Fix:** in `classify()`, a duplicate-receipt error (matched on the description text) is never
  DEFINITE. Treat it as "the refund exists": stay or go UNKNOWN, and let list/fetch find the entity.
  Add a test for it.

**H2 — A 4xx on a re-send is not proof of failure** (§0 D4(b), §2 Cron "re-send … then classify").
- Once an earlier attempt was AMBIGUOUS (a timeout or 5xx), that attempt may have created the
  refund. A later 4xx plus an empty list does not prove it did not.
- Razorpay's 400/409 for "same key, different or in-progress request" is not clearly documented.
- **Fix:**
  - DEFINITE_4XX → FAILED only when **no earlier attempt on this record was AMBIGUOUS**. Track
    `everAmbiguous:true` on the record.
  - Otherwise stay UNKNOWN, and settle by the entity or by the time-based proof in H3.
  - Narrow DEFINITE to `400` with a JSON body whose `error.code` is `BAD_REQUEST_ERROR`, or `401`.
  - Every other 4xx (408, 404, any non-JSON proxy page) is AMBIGUOUS.

**H3 — A stuck UNKNOWN has no exit, so the owner will be back in prod mongosh** (§1 Q7, §2 Cron
"after 6 attempts or 24 h → alert. Never re-credit", §4).
- With the backoff of 2 min × attempts, 6 attempts take about 30 minutes, not 24 hours.
- After that the record is UNKNOWN forever. The customer's coins stay debited, and
  `wbr_inflight_per_user` blocks any further refund for that customer.
- The alert has no runbook. The only tool a human has is a hand-written prod transaction, which is
  the exact 2026-11-27 incident this feature exists to remove.
- **Fix, two parts:**
  1. After the attempts run out, the cron keeps **checking only** (list/fetch, never create) hourly,
     with no end date. Checking can never move money, so a late refund settles itself.
  2. Add an automatic, proof-based FAILED rule. All of these must hold:
     - every attempt got a response, or the last attempt is more than 24 h old;
     - at least 2 successful lists, at least 1 h apart, both show no refund with our
       notes/receipt;
     - at least 24 h have passed since the last create call.

     When all hold → FAILED + re-credit, with alert `bankrefund.reversed_by_timeout`.

  Also put a short runbook in `test-wallet-refund-to-bank.md`: what each alert means, and that the
  human waits or presses recheck, and never edits the DB. If the owner rejects automatic reversal,
  the same rule can sit behind a super-admin button. It is still proof-based, never a "force
  failed".

### Medium

**M1 — No per-record claim, so two runners can work the same record** (§2 Cron, §3 `/recheck`).
- The `cron-job-state` lock expires on time. One slow run (several records × a 15 s HTTP timeout)
  can overlap the next run.
- `/recheck` runs the same step with no lock at all.
- Two runners → two lists → two re-sends. The key and receipt still stop a double payment, but now
  you depend on Razorpay's 409 handling.
- **Fix:** `reconcileOne` first claims the record with a conditional write:
  `updateOne({_id, status, nextCheckAt: <value read>}, {$set:{nextCheckAt: now+5m}})`. It proceeds
  only if that matched 1. This covers cron overlap and `/recheck` with one line. Alternatively, cut
  `/recheck` (see Cuts).

**M2 — `nextCheckAt` is never set on insert or on SENT** (§2 Record, §2 Cron).
- The cron filter `nextCheckAt ≤ now` does not match null or missing fields.
- So a crash after txn1 leaves the record PENDING **forever**: money debited, never sent (Q1 b).
- **Fix:**
  - Insert with `nextCheckAt = createdAt + 2 min`.
  - Every transition to SENT sets `nextCheckAt` (for example now + 10 min, backing off to hourly).
  - Add a test: the txn1-crash simulation must be picked up without anything else setting
    `nextCheckAt`.

**M3 — "Money sent AND re-credited" is not detected** (§4 rows "refund.failed after PROCESSED" /
"Entity mismatch").
- The plan alerts on failed-after-processed only. It does not alert on the opposite case, which is
  the dangerous one: an entity that is `pending` or `processed` arriving for a record already
  **FAILED**.
- **Fix:** in `applyOutcome`, when an ENTITY matches 0 rows and the current status is FAILED while
  the entity is not failed → urgent `bankrefund.processed_after_failed`. This is the alarm for any
  leftover H1/H2 case.

**M4 — `DUPLICATE_PAYMENT` cannot target the duplicate payment** (§0 D7, Q10).
- `razorpay-capture.utils.js` credits a second capture on an order to the wallet and adds it to
  `refundedAmount`. It deliberately does **not** touch `meta.payment`.
- D7 lists only `meta.payment.id`. So the admin refunds the *original* payment, for goods that were
  delivered, and the duplicate stays "captured, fully refundable" in the dashboard. Someone who
  later refunds it from the dashboard pays the customer twice.
- **Fix, either:**
  - add the duplicate captures (the `paymentId` found in `order.refunds[].note`) as eligible
    payments and cap by that payment's amount; or
  - drop the `DUPLICATE_PAYMENT` reason from v1.

**M5 — The kill switch stops new POSTs but not cron re-sends** (§0 D8, §7 Rollback).
- If the reason to flip the switch is "we're double-sending", the cron keeps calling create.
- **Fix:** the switch blocks **every** `createRefund` (request path and cron re-send). Fetch, list
  and settlement keep running. This is safe, because UNKNOWN never re-credits. Set the env on the
  cron service too.

### Low

- **L1 —** The webhook and cron look up records on a secondary, so a fresh record can be missed.
  Read the record lookup from the primary (`.read('primary')`). If the notes carry a
  `walletBankRefundId` that still isn't found, write an alert instead of a log line. The POST replay
  check (§2 step 2) should also read from the primary.
- **L2 —** The cron writes `bankrefund.unresolved` / `.pending_stale` on every pass. That means up
  to 12 rows an hour per record in the hourly page. Stamp `alertedAt` on the record and write each
  alert once.
- **L3 —** Webhook processing errors on `refund.*` should use their own code
  (`bankrefund.webhook_failed`), not `ALERT.PROCESSING_FAILED`. `retryBudgetExhausted` counts that
  code per `paymentId`, which is the original payment's id here. This is the same reasoning as the
  `VERIFY_ALERT` comment in `controller.js`.
- **L4 —** `creditCoinsInSession` must check that it matched exactly 1 wallet and throw otherwise
  (no upsert). Also decide what happens when the account is deleted while a refund is in flight.
  The delete flow forfeits the wallet (`profile/controller.js:384`), so a later re-credit lands in
  a forfeited wallet. Simplest fix: block delete-account while the user has an `inFlight` record.
- **L5 —** Whole rupees only: the paise part of a payment can never go to the bank. Document this
  in the test guide. Not worth fixing in v1.
- **L6 —** E11000 on `wbr_client_request` (the same id under a different `userId`) must map to 409
  via `keyPattern`, not 500.

## What to cut (no loss of safety)

1. **`POST …/recheck`.** The cron runs every 5 minutes and the FE already polls GET. Cutting it
   removes the unlocked second runner (M1). Keep it only if M1's claim is built.
2. **OTP counters: keep two of the four.** Keep the 30 s gap and the approver's 30/day. Per-admin
   5/hour and 15/day add little when only super admins can call it and every SMS goes to one phone.
3. **Live Razorpay fetch for every row in `GET …/payments`** (up to 20 sequential calls with 10 s
   timeouts). Show DB-derived caps in the list, and fetch live only for the selected payment at
   `/otp` and create. Those are the calls that matter.
4. **Optional: D13 `meta.refundStatus` mirrored onto the ledger row.** It is a second copy of the
   status that every transition must keep in sync from three services. `refundInProgress` plus the
   record already show the state. Keep the one-time `meta.refundId` backfill.

Keep everything else. The record, the FROM-filter, list-before-resend, the receipt, OTP binding,
`PER_REFUND_MAX` and the reopen block each buy real safety.

## Do-not-break checklist for the implementer

- [ ] Only `applyOutcome` changes status. Every write is filtered on the allowed FROM-states. The
      re-credit runs only if the FAILED transition matched 1 row, in the same txn.
- [ ] `classify`: DEFINITE = 400 with `BAD_REQUEST_ERROR` or 401, AND not a duplicate receipt, AND
      no earlier AMBIGUOUS attempt. Everything else is AMBIGUOUS (H1/H2).
- [ ] `requestBody` and `idempotencyKey` are persisted in txn1 and re-sent byte-identical. Never
      rebuild them.
- [ ] `nextCheckAt` is set on insert and on every non-final transition (M2).
- [ ] Per-record claim before any list or create (M1).
- [ ] The kill switch gates every create call, including the cron's (M5).
- [ ] Every txn uses `readPreference:'primary'`. The new wallet methods never re-wrap driver errors.
- [ ] Urgent alerts: `unresolved`, `entity_mismatch`, `failed_after_processed`,
      `processed_after_failed`, `reversed_by_timeout`. Each is written once per record.
