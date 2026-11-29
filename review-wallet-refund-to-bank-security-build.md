# Security re-audit — Refund wallet to bank (BUILT code, uncommitted on dev)

Reviewer: navjot-security, 2026-11-29. Read-only. No jest run (another engineer owns the suites). Plan review: `review-wallet-refund-to-bank-security.md`.
Scope: haper-backend `git diff` + untracked files listed in the brief; haper-admin `RefundToBankModal.tsx`, `WalletHistoryDrawer.tsx`, `api/walletBankRefund.ts`, `types/user.ts`.

**Verdict: APPROVE.** Every plan finding is closed in code, or was accepted by the owner (H1). There are no Critical, High or Medium findings. The 4 Lows below are hardening. Fix L1 before turning `WALLET_BANK_REFUND_ENABLED` on in prod, because it is a one-line change.

Paths below are short: `utils/` = `packages/shared/utils/`, `wbr.utils` = `utils/wallet-bank-refund.utils.js`.

## Plan findings: status

| # | Status | Evidence |
|---|---|---|
| H1 blind approval | **Accepted by owner** (owner's phone, owner checks every refund before sharing the code). Residual: the SMS is the login template with no amount or customer. Record it in the test guide. | `wallet-bank-refund-otp.utils.js:129` (login template), `:105` (OTP bound to admin+user+payment+amount+reason) |
| H2 referral cash-out | **Closed** | `wbr.utils:109-148` `refundCoinFlow`: counts only `ORDER_REFUND_TO_WALLET` rows whose `meta.orderId` is this order and that have no `meta.kind`, so reversals don't count. It subtracts **every** REDEEMED DR after the first credit, except this order's own bank-refund DRs, which are subtracted once via `sumActiveByOrder` (`:182`). `:189` puts `unspentRefund` into the `min`. `:197` → `COINS_SPENT`. Checked against every coin debit: order placement `user/.../order/controller.js:757-773`, print checkout `print/checkout.controller.js:303-309`, reopen clawback `reopen.service.js:222-235`, account-delete forfeit `profile/controller.js:400-412`. All write REDEEMED DR, so all count as spends. Referral credits (type 1) and restore credits (no `orderId`) are never counted as credits. The cap also requires a captured online payment and excludes COD and print orders (`:92-107`). It is bounded by the live Razorpay refundable amount (`:184`). No path is left for referral or bonus coins to reach a bank. |
| M1 4xx after ambiguity | **Closed** | `wbr.utils:451` FAILED only when `OUTCOME.DEFINITE && attempts===1 && !everAmbiguous && status===PENDING` **and** a complete `listRefunds` does not contain our refund. `razorpay-refund.client.js:225-227`: a duplicate receipt or idempotency key → `DUP_RECEIPT`, and busy/retry wording → `AMBIGUOUS`. `wbr.utils:465-469`: DUP → UNKNOWN, then a lookup. The list returns `ok` only when complete (`client:179-196`). A timeout reversal needs ≥24h of silence plus 2 complete empty lists ≥1h apart after the last create (`:728-738`). See L1 for one narrow residual race. |
| M2 daily cap + owner notice | **Closed** | `wallet-bank-refund.repository.js:248-260`: a conditional `$inc` on one day document (`total ≤ 25000 − amount`) inside txn1 (`wbr.utils:620`). That makes it atomic across admins and customers. The upsert E11000 is retried (`:711`). The cap is released on FAILED (`:334`). Per-refund notice: `alertOnce(...,"SENT")` (`:416`, `:431`) goes to the daily owner digest (`cron/src/lib/payment-alert-codes.js:166`). See Info I1. |
| M3 secrets in logs | **Closed** | OTP util: SMS errors are swallowed and only `{op, kind}` is logged (`otp.utils:122-138, 191`). `sms.utils.js:29` logs only `error.message`. The Razorpay client drops the caught error and logs `op, kind, httpStatus, code` (`client:50-54, 83-86`). The Basic header lives only in `request()`. Store errors are rebuilt (`otp.utils:62-68`). Validator messages name only the field (`admin/.../user/validator.js:15-26`), so `Invalid otp.` never contains the value. Audit `buildActor` does not capture the body. Morgan logs only the URL. Phone is masked (`otp.utils:83-86`). The OTP is never returned. |
| L1 fail-closed store | **Closed** (OTP path) | `distributed-cache.utils.js:68` `isDistributed()`; `otp.utils:70-73` called on both issue and verify → 503. Residual: the express-rate-limit store is still per instance (accepted). |
| L2 HMAC | **Closed** | `otp.utils:42-52, 105-106`: HKDF(JWT_SECRET, "wbr-otp") HMAC-SHA256; `timingSafeEqual` (`:54-59`). |
| L3 audit rows | **Closed** | `otp_issued` with `gatewayMessageId` (`admin/.../user/controller.js:179`). `otp_failed` on issue and verify. `otp_verified` including after-OTP refusals. `bankrefund.create` is atomic in txn1 (`wbr.utils:685-700`). `bankrefund.failed` is atomic (`:356-371`). All of them carry `userId`; create, failed and verified also carry `bankRefundId`. |
| L5 E11000 replay | **Closed** | `wbr.utils:705-710` turns `wbr_client_request` / `wbr_inflight_per_user` into `replayIfCommitted`. Replay matches `createdBy`, userId, paymentId and amount, otherwise 409 (`:558-566`). |
| L6 per-record claim | **Closed** | `repository.js:238-245` claim, a CAS on `nextCheckAt`. `sendCreate` stamps with `expectAttempts` (`wbr.utils:502-509`), and so does the empty-list check (`:778-781`). There is no `/recheck` route. |
| L7 SMS timeout | **Closed (soft)**: a 10s `Promise.race` (`otp.utils:122-138`). See L4. |
| L8 ledger meta | **Closed** | The DR meta has no `note`, `lastError` or `reasonCode` (`wbr.utils:667-680`). |

## New checks

- **Wrong OTP is 400, and nothing returns 401.** `otp.utils:250` gives 400. The other outcomes: 403 for another admin's challenge, 409 for a binding mismatch, 410 for expired or consumed, 429 for locked or over the cap, 502 for a failed send, 503 for a store or config problem. A Razorpay 401 never reaches the client (it becomes 502 `RAZORPAY_UNAVAILABLE`). The FE 401 interceptor (`haper-admin/src/api/axios.ts:44`) can no longer log the approver out.
- **Gate order is correct.** `router.js:221-224`: `authenticate` → `requireRoles([SUPER_ADMIN])` → `bankRefundApprover` → limiter (POST only) → `bankRefundWritable` (switch + indexes) → Joi. `startRefund` checks the gates again on its own (`wbr.utils:575-578`).
- **Webhook `refund.*` is safe.** It sits after the raw-body HMAC check (`razorpay/controller.js:162-171`) and runs after the ack (`:364-365`). The handler never throws (`:127-149`). Refunds without our notes id, such as dashboard refunds, are ignored (`:135-138`). `entityMatches` pins payment, amount, refundId and notes id (`wbr.utils:382-387`). `transition` moves only from ACTIVE, so a replay after settle is a no-op or an alert, and the re-credit runs only on a matched FROM-filtered transition (`:330-333`). A forged event needs the webhook secret; see L2.
- **No IDOR.** The order is looked up by `{userId: :userId, "meta.payment.id"}` (`wbr.utils:604`). The live payment must match the order's `meta.id` and be captured INR (`:158-163`). `bankRefundGet` checks `record.userId === :userId` (`controller.js:260`). Everything sits behind super_admin.
- **Customer APIs are unchanged.** `packages/user/src/routes/wallet/controller.js` is not in the diff and still strips `meta`.
- **FE.** The button is driven by the server flag `canRefundToBank` (`WalletHistoryDrawer.tsx:157`). The OTP is held only in React state, never in storage. `clientRequestId = crypto.randomUUID()` is reused across retries (`RefundToBankModal.tsx:497-499`). The server re-checks every gate.
- **Delivery master OTP is untouched.** `packages/delivery` is not in the diff, and the `config/index.js` diff only adds 3 lines. The separate ticket is still open.
- **Other changes look right.** Reopen is blocked while any non-FAILED bank refund exists on the order (`reopen.service.js:193`). Account delete is blocked while a refund is in flight, on both the OTP step and in the txn (`profile/controller.js:283, 384`). Indexes are verified at boot and fail closed with 503 (`admin/src/connections/mongo.js`, `repository.js:302-322`).

## Findings

### Low

**L1: The first-attempt FAILED path has no attempts check, so a slow list can race a cron re-send.**
- Location: `wbr.utils:330` (`markFailed` → `transition(record._id, ACTIVE_STATUSES, set, session)`), reached from `:451-460`.
- How it happens:
  1. The request path reads `attempts===1`, gets a DEFINITE 400, and calls `listRefunds`.
  2. If Razorpay is slow, up to 10 pages × 10s can pass, which is close to the 2-minute `nextCheckAt`.
  3. The cron can then claim the record, CAS-stamp `attempts=2`, and re-send.
  4. If that re-send succeeds (for example, a transient "insufficient balance" was topped up in between), the request path's `markFailed` still matches and re-credits the coins.
- Impact: the money goes out twice. The `PROCESSED_AFTER_FAILED` urgent alert would fire afterwards, but the double payout has already happened.
- Fix: pass `expectAttempts: record.attempts` into `markFailed`'s `transition` for the DEFINITE branch, and `after.attempts` for the timeout branch.

**L2: A `refund.failed` webhook re-credits from the payload without re-fetching.**
- Location: `razorpay/controller.js:139` → `applyEntity` → `wbr.utils:400`.
- Impact: the signature makes a forged event infeasible. But if the webhook secret ever leaks, a forged `refund.failed` for a processed refund re-credits the wallet, which is a double payout.
- Fix: before `markFailed`, `fetchRefund(refund.id)` and act only on the fetched `status:"failed"`. This is one extra GET, only on the failure path. A `processed` event can stay payload-driven.

**L3: Two residual gaps in the per-instance limiter and the cache.**
- Location: `router.js` `bankRefundPostLimiter` (in-memory store), and `distributed-cache.utils.js:14-29`.
- What happens:
  - The 10/hour per-admin limit resets on each deploy and multiplies by the number of instances.
  - While ioredis is reconnecting, individual cache operations after `isDistributed()` can fall through to NodeCache.
- Why it is only Low: verify then reads no challenge and returns 410, so it fails closed.
- Fix: accept it, or give the limiter a Redis store. Make sure `REDIS_URL` is set on every admin instance (anuj-devops).

**L4: The SMS "timeout" only stops waiting; the send carries on, and the daily cap is not counted.**
- Location: `otp.utils:122-138, 187-198`; `sms.utils.js:26`.
- What happens:
  - The axios GET still has no timeout.
  - On timeout or a gateway error, the gap key is released and the 30/day counter is not bumped.
  - A slow gateway can therefore deliver more than 30 SMS a day (still bounded by 10/hour per admin). Late-arriving codes are harmless (410).
- Fix: pass `{ timeout: OTP.SEND_TIMEOUT_MS }` to `axios.get` in `sms.utils`. Bump the day counter before the send, not only after a success.

### Info

- **I1:** In `constants/wallet-bank-refund.constant.js:82-92`, `URGENT_ALERTS` lists `bankrefund.sent` as urgent, but the cron classes it as digest (`payment-alert-codes.js` URGENT_PREDICATE). The constants are unused. Delete them, or make them match. If the owner wants a real-time notice for each refund, add `bankrefund.sent` to URGENT_PREDICATE.
- **I2:** The replay lookup (`wbr.utils:582`) runs before OTP verification. It returns only the existing record to the same admin, customer, payment and amount, and moves no money. This is acceptable.
- **I3:** Admin wallet history (USERS.VIEW, store admins within scope) now also returns `refundInProgress` {amount, status, refundId, orderDisplayId} (`controller.js` `refundInProgressFor`). This is acceptable for staff.
- **I4:** Ops: `refund.processed` and `refund.failed` must be ticked on the Razorpay webhook. If they are not, settling falls back to the 5-minute cron, which is still correct.

## Fix checklist (top to bottom)

1. [hemant-payments] L1: `expectAttempts` on `markFailed`'s transition, plus a race test. Do this before the prod switch is turned on.
2. [hemant-payments] L2: `fetchRefund` before re-crediting on a webhook `failed`.
3. [sumit-backend] L4: axios timeout in `sms.utils.sendSMS`; count the day cap per attempted send.
4. [anuj-devops] L3: `REDIS_URL` on every admin and cron instance; optionally a Redis store for express-rate-limit.
5. [hemant-payments] I1: remove or align the unused `URGENT_ALERTS`/`DIGEST_ALERTS`; ask the owner whether `bankrefund.sent` should be urgent.
6. [plan author] Test guide: record H1 as accepted (login-template SMS), add the runbook line (admin `status=0` + switch off), and tick the `refund.*` webhook events.
7. [sumit-backend, separate ticket] Delivery master OTP (`config/index.js:60`, `delivery/.../order/controller.js:259`) is still open.

## Re-audit 2026-11-29 (L1 + L2 only, uncommitted dev tree)

Pinned: `wallet-bank-refund.utils.js` 3d842d6c, `wallet-bank-refund.repository.js` 152808d8, `razorpay/controller.js` 06b7d782.

- **L1: CLOSED.** `markFailed` always CASes on attempts (`wbr.utils:325, 333` → `repository.js:162`). The value comes from the read taken BEFORE the slow call: `applyOutcome:469` before `listRefunds:480`, the cron pre-claim read used for `sendCreate:535` and the empty-list push `:808`, and the timeout `after` read `:814`. On a miss with no Razorpay-confirmed refund and attempts moved, it returns `raced` (`:380`) with no credit. `creditCoinsInSession` has exactly one call site (`:336`), inside that matched transition. Test: `wallet-bank-refund-core.test.js:656-677` (a cron resend lands pending/processed during the slow list → 0 reversals, coins 500, attempts 2), plus the timeout-loses-to-stamp test `:925-945`.
- **L2: CLOSED.** A webhook payload claiming failed goes to `applyClaimedFailure` (`:475` → `:398`). It calls `fetchRefund`. If the fetch fails, the record goes to `markUnknown` (PENDING/UNKNOWN→UNKNOWN; SENT is untouched) and nothing is credited (`:400`). The fetched refund must have the same id and our notes id (`:402`); no notes means rejected. It must also pass `entityMatches` (payment, amount, refundId). Only after that does `applyEntity` act on Razorpay's own status: processed → PROCESSED + entity_mismatch alert (`:408`); pending → SENT. A failed payload that does not match goes to `applyEntity` → `entity_mismatch` with no credit. Tests: `razorpay-refund-webhook.test.js:312-359` and `core.test.js:679-692`.
- Other changes checked: alertOnce un-stamps only its own stamp (matched by `at`, `repository.js:205-210`). `amountPaise` is immutable and required. The 30/h limiter is still bounded by the 30/day OTP cap and the daily money cap. Nothing new leaks: alert meta carries ids and codes only.
- **Verdict:** both CLOSED, no new findings. L3/L4/I-items from r1 are not re-checked here.
