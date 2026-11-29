# Plan — Refund wallet to bank via the Razorpay refund API (single approver)

**Status: APPROVED 2026-11-29** (owner). Build-ready. Author: shavinder-planner. Nothing built yet.
Inputs folded in: `review-wallet-refund-to-bank-arch.md` (all H/M/L + cuts), `review-wallet-refund-to-bank-security.md`
(H2, M1–M3, L1–L8), `design-wallet-refund-to-bank.md` (FE spec; P3 updates it). Prior art: `plan-wallet-refund-record.md`.
Resume rule: a fresh session starts at §7 (phases), first phase not yet marked DONE there.

**Why:** on 2026-11-27 a cancelled ₹1252.30 online order put 1252 coins in the wallet; the customer wanted it in his bank,
so the owner ran a hand-written prod mongosh txn + a manual Razorpay dashboard refund. This feature makes that one button.
Plain words: "refund to bank" = take coins out of the customer's Haper wallet and send the same rupees back to the
card/UPI he originally paid with, through Razorpay. Money really leaves Haper's Razorpay balance.

## 0. Owner decisions (final, 2026-11-29)

| # | Decision |
|---|---|
| O1 | **super_admin role + OTP to `REFUND_APPROVER_PHONE`** (owner's phone, 8282829591; shared super_admin login, so no per-admin gate — owner decision 2026-11-29, replaces the approver-admin-id). The owner verifies each refund before sharing the code. Every bank-refund route (list payments, `/otp`, create, list/get records) → 403 `NOT_REFUND_APPROVER` for any non-super_admin. Phone config missing/invalid → 503 `APPROVER_NOT_CONFIGURED`. FE learns via `canRefundToBank` on wallet-history. Login SMS template accepted for prod by the owner (O-decision); a dedicated DLT "approve ₹X refund" template is an optional follow-up. Resolves security H1 for v1 (the owner holding the phone is the real approver). |
| O2 | `PER_REFUND_MAX` ₹10,000; `DAILY_TOTAL_MAX` ₹25,000 across all refunds per IST day, enforced in txn1. Owner notified after every refund (§2.9). |
| O3 | speed `normal` (free, 5–7 working days). |
| O4 | Admin reopen blocked for an order with any non-FAILED bank refund (409 `BANK_REFUNDED`). |
| O5 | Unclear refunds: arch H1/H2/H3 exactly (§2.6). No manual "mark failed" button. |
| O6 | One unfinished bank refund per customer. |
| O7 | Reasons: `CUSTOMER_WANTS_BANK`, `ORDER_ISSUE`, `OTHER` (note required). `DUPLICATE_PAYMENT` dropped (arch M4). |
| O8 | Kill switch `WALLET_BANK_REFUND_ENABLED`: `true` dev, `false` prod until the dev walkthrough passes. Blocks ALL `createRefund` calls incl. cron re-sends; checks/settlement keep running. Set on admin + cron. |
| O9 | Owner steps: enable `refund.processed` + `refund.failed` on the existing Razorpay webhook; add the 3 envs (§8); no manual index step (built at admin boot). |

## 1. Engineering decisions

| # | Decision |
|---|---|
| D1 | **Direct HTTPS, not the SDK** (razorpay-node 2.9.4 drops `X-Refund-Idempotency`, has no timeout). Node 20 `fetch` + `AbortSignal.timeout(15000)` (10 s for fetch/list), basic auth from `config.razorpayId/razorpaySecret`. No new dependency. |
| D2 | Create body `{ amount: paise, speed:"normal", receipt:<recordId>, notes:{ walletBankRefundId:<recordId>, userId } }`, header `X-Refund-Idempotency: <recordId>`. Both stored on the record in txn1 and re-sent **byte-identical** forever; never rebuilt. |
| D3 | New collection `wallet-bank-refunds` (state machine) + tiny `wallet-bank-refund-days` (daily-cap counter). Ledger `logs` rows keep the incident convention; customer apps unchanged. |
| D4 | Re-credit only on proof of failure (§2.6). UNKNOWN never re-credits. |
| D5 | One shared `applyOutcome()` used by request path, webhook and cron; every transition is a conditional update on allowed FROM-states; re-credit runs only if the FAILED transition matched 1 doc, same txn. |
| D6 | Cap (whole ₹): `min(wallet coins, Razorpay refundable (live, selected payment only), orderCap, unspentRefund, PER_REFUND_MAX, DAILY_TOTAL_MAX − todayTotal)`. `orderCap = min(order.refundedAmount, floor(capturedPaise/100)) − Σ non-FAILED bank refunds on the order`. `unspentRefund` per §2.3. Paise part can never go to bank (arch L5; documented in test guide). |
| D7 | Eligible payments: this user's orders with `meta.payment.status==="captured"`, `paymentMethod!==COD`, `orderType!==PRINT`, `refundedAmount>0`. At `/otp` and create the live payment must match `order_id===order.meta.id`, `status==="captured"`, `currency==="INR"`, created ≤180 days ago. Newest first, max 20. |
| D8 | Gates in order: `requireRoles([SUPER_ADMIN])` (router) → approver check (O1) → route limiter 10 POST/h per admin → kill switch (create only) → `indexesReady` → Joi (400). |
| D9 | `meta.refundStatus` on the DR row: **kept** — the design's status chip reads it, and only `applyOutcome` writes it (one extra `updateOne` by `debitLogId` in the same txn), so there is one writer, not three. |
| D10 | All transactions `withTransaction(..., { readPreference:'primary' })`. Webhook/cron/replay record lookups `.read('primary')` (arch L1). |
| D11 | Secrets never logged: no raw axios/fetch error, request `init`, headers, `Authorization`, SMS `APIKey`, OTP or full phone ever passed to `next(err)`, `console.*` or audit. Log `{op, kind, httpStatus, code}` only (security M3). |
| D12 | Ledger meta never carries `note`, `lastError`, `reasonCode` (those live on the approver-only record; security L8). |
| D13 | OUT of v1: print-job/COD-converted/duplicate-capture payments, instant speed, customer push/SMS, manual force-fail, `/recheck` route, refund-to-source on cancel. |

## 2. Design

### 2.1 Record `wallet-bank-refunds` (all fields nullable/defaulted)
`_id, userId, paymentId, sourceOrderId, sourceOrderDisplayId, amount (int ₹), amountPaise, speed, status, inFlight (true|unset),
requestBody, idempotencyKey, refundId, razorpayStatus, attempts (0), everAmbiguous (false), lastCreateAt, lastError {kind,httpStatus,code,description},
emptyListChecks [{at}] (max 2 kept), checkOnly (false), debitLogId, reversalLogId, createdBy, clientRequestId, reasonCode, note (≤200),
otpChallengeId, failureCode, capDay ("YYYY-MM-DD" IST), nextCheckAt, alerted {<code>: Date}, sentAt, settledAt, timestamps`.
STATUS: `PENDING | SENT | UNKNOWN | PROCESSED | FAILED`.

Indexes (`autoIndex` is effectively off under `secondaryPreferred`; built + verified at admin boot via `ensureIndexesFor` + `missingIndexes`; empty collection → instant):
- `wbr_inflight_per_user` `{userId:1}` unique, partial `{inFlight:true}` (O6 lock).
- `wbr_refund_id` `{refundId:1}` unique, partial `{refundId:{$type:"string"}}`.
- `wbr_client_request` `{clientRequestId:1}` unique.
- `wbr_due` `{status:1, nextCheckAt:1}`; `wbr_order` `{sourceOrderId:1, status:1}`; `wbr_payment` `{paymentId:1}`; `wbr_day` `{capDay:1}`.
Verification fails → `indexesReady=false` → create/`/otp` 503 `INDEXES_MISSING`; GETs stay up.

`wallet-bank-refund-days`: `{ _id: "YYYY-MM-DD" (IST), total: int ₹ }`. Only `_id` index.

### 2.2 State machine
```
 /otp: challenge in Redis only (no money/record write)
 create + OTP consumed → txn1 → PENDING ──2xx pending──▶ SENT ──processed──▶ PROCESSED (final)
                                   │                      │
                                   ├─AMBIGUOUS──▶ UNKNOWN ─┴──failed / proof (§2.6)──▶ FAILED (final, re-credit once)
                                   └─DEFINITE (first attempt, never ambiguous)──────▶ FAILED
 any non-final + entity seen ──▶ SENT | PROCESSED | FAILED per entity.status
 inFlight:true while PENDING/UNKNOWN/SENT; $unset on PROCESSED/FAILED. PROCESSED→FAILED and FAILED→anything never automatic (alerts).
```

### 2.3 Caps (`computeCaps`, shared; also drives `/payments` rows)
- `unspentRefund` (security H2): `credits` = Σ type-6 rows with `meta.orderId === String(order._id)` and no `meta.kind`; `t0` = earliest such row's `createdAt`; `spends` = Σ type-4 `crDr:"DR"` rows of this user with `createdAt > t0`, **excluding** rows with `meta.reason==="WALLET_TO_BANK_REFUND"` and `meta.sourceOrderId===order._id` (already counted in orderCap). `unspentRefund = max(0, credits − spends)` (assumes refund coins are spent first — conservative). 0 → `ineligibleReason:"COINS_SPENT"`.
  Example: ₹500 order cancelled (+500), 500 coins spent on order B, later 500 referral coins → unspent 0 → not eligible.
- `/payments` list uses DB-derived caps only (no Razorpay calls; arch cut 3). The live payment fetch happens only at `/otp` and create, for the selected payment.
- Daily: `todayTotal` read from `wallet-bank-refund-days` for display; enforcement is in txn1.

### 2.4 Approver gate (`assertRefundApprover(req)`, shared util, used by every route + wallet-history flag)
`config.refundApproverPhone` matches `/^\d{10}$/` else 503 `APPROVER_NOT_CONFIGURED`;
`req.user.hasRoles([SUPER_ADMIN])` else 403 `NOT_REFUND_APPROVER` (no admin-id check: one super_admin login is shared; the OTP on the owner's phone is the approval).
(admin `authenticate` already re-reads roles + `status` from DB per request, so demotion/`status!=1` takes effect at once).
`canRefundToBank` = requester is super_admin AND phone configured AND `config.walletBankRefundEnabled` (false, never throws, when config is missing).

### 2.5 Create flow (`POST /:userId/bank-refund`)
1. Gates (D8).
2. Replay (primary read): record with this `clientRequestId` AND same `userId` AND `createdBy` → 200 `replayed:true`, no money moves. Same id under another user/admin → 409 `CLIENT_REQUEST_CONFLICT`. Checked before the OTP so a network retry after the OTP was consumed gets the original result.
3. `verifyAndConsume(challengeId, otp, binding)` (§2.7). After this the OTP is gone; any later 4xx needs a new OTP.
4. Outside txn: resolve order (D7) from `{userId, "meta.payment.id": paymentId}`; live `fetchPayment` (10 s). Failure → 502 `RAZORPAY_UNAVAILABLE`, nothing written. Client ids never trusted.
5. **txn1** (primary): re-read order + wallet, recompute caps (D6) → 422 codes; daily counter: `updateOne({_id:capDay},{$setOnInsert:{total:0}},{upsert:true})` then `updateOne({_id:capDay, total:{$lte: DAILY_TOTAL_MAX−amount}},{$inc:{total:amount}})` matched 0 → 422 `DAILY_CAP_REACHED`; insert record `PENDING, inFlight:true, nextCheckAt: now+2min, capDay, requestBody, idempotencyKey` (E11000 `wbr_inflight_per_user` → 409 `REFUND_IN_PROGRESS`; E11000 `wbr_client_request` by `keyPattern` → re-read → replay or 409, arch L6/security L5); `WalletRepository.debitCoinsInSession` (short → 422 `INSUFFICIENT_BALANCE`); DR ledger row type 4 `{amount, title:"Refunded to bank account", desc:"Wallet balance refunded to the original payment method via Razorpay", crDr:"DR", reason:"WALLET_TO_BANK_REFUND", paymentId, refundId:null, refundStatus:"PENDING", bankRefundId, sourceOrderId, sourceOrderDisplayId, adminId}` (no `orderId`/`orderDisplayId` keys); `auditUtils.logAtomic` (`reasonCode`, `otpChallengeId`, `otpVerifiedAt`, never the OTP). The wallet-doc write serialises against checkout/reopen; the day-doc write serialises concurrent refunds for different customers. **Debit stays inside txn1.**
6. Outside txn: kill switch re-checked → `createRefund`; `attempts+1`, `lastCreateAt`; `classify()` → `ENTITY | DEFINITE | DUP_RECEIPT | AMBIGUOUS`.
7. `applyOutcome(recordId, result)` (txn2). Crash here → webhook/cron finish it.
Once txn1 commits the POST always answers 201 with `status` ∈ SENT/PROCESSED/FAILED/UNKNOWN.

### 2.6 `classify` + `applyOutcome` (shared, the only status writer)
**classify** (arch H1/H2):
- 2xx with refund entity → `ENTITY`.
- 400 whose description matches duplicate receipt (`/duplicate receipt/i`) → `DUP_RECEIPT` ("it exists — look it up"), never definite.
- 400 with JSON `error.code==="BAD_REQUEST_ERROR"` or 401 → `DEFINITE` (candidate).
- Everything else (timeout, abort, network, 5xx, 408, 404, 409, 429, non-JSON body) → `AMBIGUOUS`.

**applyOutcome:**
- `ENTITY`: verify `payment_id===record.paymentId` and `amount===record.amountPaise`, else urgent `bankrefund.entity_mismatch`, stop. Map entity status → target. Conditional `transition({_id, status:{$in:allowedFrom}}, …)`; DR row `meta.refundId` (where null) + `meta.refundStatus` in the same txn. SENT sets `nextCheckAt = now+10min` (backoff to hourly) (arch M2). If it matched 0 and current status is FAILED while entity is not failed → urgent `bankrefund.processed_after_failed` (arch M3). Current PROCESSED + entity failed → urgent `bankrefund.failed_after_processed`.
- `DEFINITE` → FAILED **only if** `attempts===1 && !everAmbiguous` AND a successful `listRefunds` shows no refund with our `notes.walletBankRefundId`/`receipt`. Otherwise → treated as AMBIGUOUS.
- `DUP_RECEIPT` / `AMBIGUOUS`: from `{PENDING, UNKNOWN}` → UNKNOWN, `everAmbiguous:true`, `lastError` (sanitised), `nextCheckAt = now + 2min×attempts`. Money stays out of the wallet (shows "Checking with Razorpay…").
- **FAILED** (one txn, primary): conditional transition from `{PENDING,UNKNOWN,SENT}`, `$unset inFlight`, `failureCode`; only if matched 1: `creditCoinsInSession` (coins only, `total` untouched, must match exactly 1 wallet else throw, no upsert — arch L4); day counter `$inc:{total:−amount}` on `record.capDay`; type-6 CR row `{amount, title:"Refund to bank failed — money returned to wallet", desc:"The bank refund could not be completed, so the amount is back in your wallet", crDr:"CR", kind:"WALLET_TO_BANK_REFUND_REVERSAL", bankRefundId, paymentId, refundId}` (no `reason`, no `orderId`); DR row `meta.refundStatus:"FAILED"`; audit. Matched 0 → no-op (webhook replay / cron race re-credit once).
- **Timeout proof (arch H3)**, evaluated by `reconcileOne` only: `attempts ≥ MAX_CREATE_ATTEMPTS (6)` or record > 24 h old → `checkOnly:true` (never create again; hourly `nextCheckAt`, forever). Auto-FAILED with alert `bankrefund.reversed_by_timeout` when ALL hold: two successful empty lists ≥1 h apart (`emptyListChecks`), and ≥24 h since `lastCreateAt`. Any list that finds the entity resets to ENTITY handling; any failed list does not count.
- Failure map (`failureCode`/`failureMessage`, on `error.reason`, then description substring, then fallback): `INSUFFICIENT_GATEWAY_BALANCE` "Haper's Razorpay balance is too low", `PAYMENT_TOO_OLD` "Payment is older than 6 months", `ALREADY_REFUNDED` "This payment is already fully refunded", `AMOUNT_TOO_HIGH` "Amount is more than what can be refunded", fallback `GATEWAY_REFUSED` "Razorpay refused the refund".

### 2.7 OTP step-up (`wallet-bank-refund-otp.utils.js`)
- **Redis required (security L1, decided):** `distributedCacheUtils` has no way to tell Redis from the NodeCache fallback today, so add one additive export `isDistributed()` (`Boolean(await getRedisClient())`). `/otp` and verify → 503 `OTP_STORE_UNAVAILABLE` when false. No other change to that file.
- **Send** (`POST …/otp`): all create-time checks without writing (gates, D7 + live payment fetch, caps incl. daily, no `inFlight` record, reason/note). Limits: 30 s gap per admin (`wbr:otp:last:<adminId>`) and 30/day on the approver phone (`wbr:otp:day:<IST date>`) via `incrWithTtl`; stamped only after a successful send; over → 429 `OTP_RESEND_TOO_SOON` / `OTP_CAP_REACHED` with `retryAfterSec`.
  `otp = commonUtils.generateRandomNumber(6)`, `challengeId = randomUUID()`. Key = `crypto.hkdfSync('sha256', config.jwtSecret, 'wbr-otp', 'v1', 32)`. Store `wbr:otp:<challengeId>` TTL 300 s, a **string** `JSON.stringify({adminId, otpHash: HMAC(key, challengeId+":"+otp), bindingHash: HMAC(key, adminId|userId|paymentId|amount|reasonCode)})` (security L2). Plaintext OTP never stored.
  `sendSMS(SMS_TYPE.OTP, "91"+phone, otp)` wrapped in a 10 s `Promise.race` timeout (security L7; `sms.utils.js` unchanged). Throw / timeout / `resp.ErrorMessage` → delete challenge → 502 `OTP_SEND_FAILED`, caught error never forwarded (D11).
  200 `{challengeId, sentTo:"******9591", expiresInSec:300, resendAfterSec:30}`.
- **Verify + consume** (create step 3): `incrWithTtl("wbr:otp:att:<id>",300)` > 5 → del → 429 `OTP_LOCKED`; missing → 410 `OTP_EXPIRED`; other admin → 403 `OTP_INVALID`; `timingSafeEqual` on both hashes: binding mismatch → burn → 409 `OTP_BINDING_MISMATCH`; OTP mismatch → 401 `OTP_INVALID` + `attemptsLeft`; match → `releaseLockSafe(key, storedString)`; only a `true` proceeds (two parallel creates → one wins, other 410).
- **Forbidden:** any static/master/test OTP in any env (incl. `NODE_ENV=test`); `config.otp`, `otpCache`, `<phone>_OTP`, auth controllers. A **static test** asserts the util source never contains `config.otp`, `otpCache` or `_OTP`.
- **Audit** (security L3: "no money or record write", audit rows allowed): `bankrefund.otp_issued` (+ SMS gateway message id if the response has one), `.otp_verified`, `.otp_failed` (reason, attempts) with `challengeId, adminId, userId, paymentId, amount` only.

### 2.8 Webhook + cron
- **Webhook** (`user/.../razorpay/controller.js`): new `else if (event==="refund.processed"||event==="refund.failed")` branch after signature verification. Primary lookup by `entity.notes.walletBankRefundId`, fallback `refundId`. Notes carry our id but no record → alert `bankrefund.webhook_orphan`; no notes → log only (dashboard refunds). Then `applyOutcome(ENTITY)`. Errors → own code `bankrefund.webhook_failed` (never `PROCESSING_FAILED`, arch L3). Existing ack-first behaviour unchanged.
- **Cron** `wallet-bank-refund-reconcile.js`, `*/5 * * * *`, `cron-job-state` lock. Due = `status ∈ {PENDING,UNKNOWN,SENT}` AND `nextCheckAt ≤ now`. `reconcileOne` first **claims**: `updateOne({_id, status, nextCheckAt:<read value>}, {$set:{nextCheckAt: now+5min}})`, proceeds only if matched 1 (arch M1).
  - SENT → `fetchRefund` → `applyOutcome`. Pending > 7 days → digest `bankrefund.pending_stale`.
  - PENDING/UNKNOWN → `listRefunds(paymentId, count 100)`, match `notes.walletBankRefundId` or `receipt`: found → ENTITY; empty & `!checkOnly` & kill switch ON → re-send identical request → classify → applyOutcome; empty & (`checkOnly` or switch OFF) → record empty check, evaluate timeout proof; list fails → back off.
  - Attempts exhausted → urgent `bankrefund.unresolved` once.
- **Alerts** = existing `alertLog` rows (`logs` type 3, `meta.alert:true`) read by `payment-alert-digest.js`. Each code written **once per record** (stamp `alerted.<code>`, arch L2). Urgent: `unresolved, entity_mismatch, failed_after_processed, processed_after_failed, reversed_by_timeout, webhook_orphan, webhook_failed, sent`. Digest: `pending_stale, reversed`.

### 2.9 Owner notification (O2)
Cheapest existing channel = the **payment-alert email** (hourly urgent job at :25 to super admins / configured recipients). After every refund that reaches SENT/PROCESSED (or UNKNOWN), `applyOutcome` writes `bankrefund.sent` once with `{bankRefundId, userId, paymentId, amount, adminId, refundId}`. SMS rejected: DLT allows only registered templates (none fits), and a new template is the O1 follow-up.

### 2.10 Reopen block + delete-account block
- `reopen.service.js`, inside its txn, before the clawback: count `{sourceOrderId, status:{$ne:"FAILED"}}` > 0 → `{ok:false, httpStatus:409, code:"BANK_REFUNDED", msg:"Cannot reopen: ₹X of this order's refund was sent to the customer's bank account."}`.
- `user/.../profile/controller.js` delete-account (forfeits the wallet, ~line 384): any `inFlight` bank refund → 409 "A refund to your bank is still being processed. Please try again in a few days." (arch L4).

## 3. API contract (admin service, base `/admin/user`, admin JWT + `super_admin` + approver)

| Method + path | Request | 2xx `data` |
|---|---|---|
| `GET /:userId/bank-refund/payments` | — | `{ walletBalance, perRefundMax, dailyRemaining, reasons:[{code,label,noteRequired}], approverMasked, payments:[{ paymentId, orderId, orderDisplayId, createdAt, paidPaise, walletCreditFromOrder, unspentRefund, alreadySentRupees, maxRefundRupees, ineligibleReason:null\|"TOO_OLD"\|"COINS_SPENT"\|"NOTHING_LEFT" }], inFlight:<record>\|null }` (DB-only; live refundable checked at `/otp`) |
| `POST /:userId/bank-refund/otp` | `{ paymentId, amount, reasonCode, note? }` | 200 `{ challengeId, sentTo, expiresInSec, resendAfterSec }` |
| `POST /:userId/bank-refund` | `{ paymentId:/^pay_[A-Za-z0-9]{10,20}$/, amount:int 1..10000, reasonCode, note?:≤200, clientRequestId:uuid, challengeId:uuid, otp:/^\d{6}$/ }` | 201 (200 + `replayed:true`): `{ record:{ id, status, amount, paymentId, refundId, razorpayStatus, reasonCode, failureCode, failureMessage, createdAt }, walletBalance }` |
| `GET /:userId/bank-refund` | `?page` | `{ records, total }` newest first, 20/page |
| `GET /:userId/bank-refund/:refundRecordId` | — | `{ record }` (FE polls every 5 s while PENDING/UNKNOWN, max 2 min) |
| `GET /:userId/wallet-history` (existing, additive) | unchanged | + `canRefundToBank: boolean`, + `refundInProgress: {amount, status, orderDisplayId, createdAt} \| null`; rows' `meta.refundStatus` nullable |

Reasons: `CUSTOMER_WANTS_BANK` "Customer asked for money in bank"; `ORDER_ISSUE` "Order cancelled / problem with order"; `OTHER` "Other (write in note)" (noteRequired).
Errors `{msg, code}`: 400 `VALIDATION, NOTE_REQUIRED` · 401 `OTP_INVALID`(+attemptsLeft) · 403 `NOT_REFUND_APPROVER` (not super_admin), `OTP_INVALID` · 404 `USER_NOT_FOUND, PAYMENT_NOT_FOUND, RECORD_NOT_FOUND` · 409 `REFUND_IN_PROGRESS, OTP_BINDING_MISMATCH, CLIENT_REQUEST_CONFLICT` · 410 `OTP_EXPIRED` · 422 `INSUFFICIENT_BALANCE, EXCEEDS_REFUNDABLE, EXCEEDS_ORDER_WALLET_CREDIT, COINS_SPENT, AMOUNT_OVER_LIMIT, DAILY_CAP_REACHED, PAYMENT_TOO_OLD` · 429 `OTP_LOCKED, OTP_RESEND_TOO_SOON, OTP_CAP_REACHED` + limiter · 502 `RAZORPAY_UNAVAILABLE, OTP_SEND_FAILED` · 503 `FEATURE_DISABLED, INDEXES_MISSING, APPROVER_NOT_CONFIGURED, OTP_STORE_UNAVAILABLE`.
`FEATURE_DISABLED` applies to `/otp` and create. `userId`/`refundRecordId` must be 24-hex.

## 4. Failure modes (money result)

| Case | Result |
|---|---|
| First attempt 400 BAD_REQUEST_ERROR + list empty | FAILED + one re-credit |
| Duplicate-receipt 400 | UNKNOWN → list/fetch finds the entity; never re-credit |
| Timeout / 5xx / 409 / 429 / network / proxy page | UNKNOWN, `everAmbiguous`; later 4xx never proves failure |
| Never found after 6 attempts | check-only hourly forever; auto-reverse only on H3 proof (`reversed_by_timeout`) |
| Crash after txn1 / after 2xx before txn2 | `nextCheckAt` set on insert → cron sends / lists and settles |
| Cron overlap | per-record claim → one runner |
| Webhook replay, cron vs webhook | FROM-filter → re-credit at most once |
| Entity arrives for a FAILED record | urgent `processed_after_failed` (human) |
| Double click / two tabs / two customers at once | replay; in-flight index 409; day-doc write serialises the daily cap |
| Customer spends coins meanwhile | `coins ≥ amount` in txn1 |
| Kill switch OFF | no create anywhere; settlement continues; UNKNOWN stays debited (safe) |
| Not the approver / not super_admin | 403 on every route; button hidden |
| Redis on fallback | OTP routes 503 |
| Wrong OTP ×5 / expired / reused / field edited | 429 / 410 / 409; nothing debited |
| Admin reopen / customer deletes account while in flight | 409 |
| Incident order (refundable 0.30) | floor 0 → `EXCEEDS_REFUNDABLE` |

## 5. Backward compatibility
`deductWallet`, `creditWallet`, `refundToWallet`, `LogRepository.add`, cancel, existing wallet-history fields and FE `describeEntry` unchanged.
`payment.captured`/`payment.failed` webhook branches unchanged; the new branch fires only on `refund.*`. No order/wallet schema change.
Apps render types 4/6 from `title/desc/crDr`; customer wallet controller strips `meta`. New keys are nullable/additive.
Login OTP untouched (own `wbr:otp:*` namespace; `sms.utils.js`, `otpCache.js`, auth unchanged). `distributed-cache.utils.js` gets one additive export only.
Reopen changes only for orders with a non-FAILED bank refund; delete-account only while a bank refund is in flight.

## 6. Tests (in-memory Mongo replica set per package `__tests__/setup.js`; never the real DB)
Razorpay HTTP: `jest.mock('shared/utils/razorpay-refund.client')` in route/webhook/cron tests; the client unit test stubs `globalThis.fetch`. `sendSMS` mocked (tests read the OTP from the mock). `isDistributed` spied → `true` (and `false` for the 503 case). No `nock`, no new deps.
Mutation check (reviewer flips each locally; each must fail ≥1 test): FROM-state filter; list-before-recredit; `everAmbiguous` guard; dup-receipt mapping; orderCap; `walletUsed` clamp; `unspentRefund`; daily cap; `wbr_inflight_per_user`; approver gate; role gate; reopen block; `creditCoinsInSession` vs `creditWallet` (`total` assertion); OTP check, binding compare, `releaseLockSafe` consume, 5-attempt lock; per-record claim; kill switch on cron re-send.
Commands: backend `cd /Users/office/Documents/haper/haper-backend/packages/<admin|user|cron> && NODE_ENV=test npx jest <file>` then the full package suite; FE `cd /Users/office/Documents/haper/haper-admin && npx vitest run <file>` then full (baseline = exactly the 5 known OrderDetailsModal failures), `npx tsc -b`, `npx eslint .` (no new problems vs 113).

## 7. Phases (disjoint file ownership; each ~10–15 min of work + review)
Shared-util tests live in `packages/admin/__tests__` (shared has no test dir). Barrel files (`shared/{models,repositories,utils}/index.js`) are touched sequentially by P1a slices only.

**P1a-i — model, constants, config** · **DONE (uncommitted)** · hemant-payments (aabha-dba reviews indexes) · 7 files · depends: none
- NEW `packages/shared/models/wallet-bank-refunds.schema.js` (fields §2.1, STATUS enum, named indexes), NEW `packages/shared/models/wallet-bank-refund-days.schema.js`, `packages/shared/models/index.js`.
- `packages/shared/constants/log.constant.js`: `walletBankRefund { REASON, TITLE, DESC, REVERSAL_TITLE, REVERSAL_DESC, REVERSAL_KIND, PER_REFUND_MAX:10000, DAILY_TOTAL_MAX:25000, MAX_CREATE_ATTEMPTS:6, REASONS, FAILURE_MAP, ALERT codes, OTP:{TTL_SEC:300, MAX_ATTEMPTS:5, MIN_GAP_MS:30000, APPROVER_PER_DAY:30, SEND_TIMEOUT_MS:10000} }`.
- `packages/shared/config/index.js`: `walletBankRefundEnabled` (`=== "true"`, default false), `refundApproverPhone` (no defaults). `.env.example`: 2 keys with one-line comments.
- NEW `packages/admin/__tests__/wallet-bank-refund-model.test.js`.
- Accept: model builds all §2.1 indexes on a fresh in-memory DB; `missingIndexes` reports none; config defaults off/null; existing admin suite green.
- Note (PM-approved deviation): the `walletBankRefund` constants live in NEW `packages/shared/constants/wallet-bank-refund.constant.js` (exported as `WalletBankRefundConstants`), NOT `log.constant.js`, which is unchanged.

**P1a-ii — repositories** · **DONE (uncommitted)** · hemant-payments · 4 files · depends: P1a-i
- NEW `packages/shared/repositories/wallet-bank-refund.repository.js` (`insertPending, findByClientRequestId, findById, findByGatewayRef (primary), transition(id, from, set, session), sumActiveByOrder, countActiveByOrder, listDue, claim(id, status, nextCheckAt), dayIncWithCeiling, dayDecrement, verifyIndexes, indexesReady`); `packages/shared/repositories/wallet.repository.js` ADD `debitCoinsInSession`, `creditCoinsInSession` (session required, no re-wrap, exactly-1 match, no upsert); `packages/shared/repositories/index.js`.
- NEW `packages/admin/__tests__/wallet-bank-refund-repo.test.js`.
- Accept: transition with wrong FROM matches 0; claim races → one wins; day ceiling refuses over 25000; new wallet methods leave `total` unchanged and rethrow driver errors raw; existing `wallet.test.js` green.
- DBA fix pass applied (2026-11-29, uncommitted): repo `findDrift()` + `releaseFinalLock()` for the P2-ii cron; `nextCheckAt` required while active (schema + `transition` throws without it); `sourceOrderId` required; once-written fields `immutable`; indexes now 6 (`wbr_day`/`wbr_payment` cut, `wbr_user_created` added); single `inFlightFilter`; bounded `emptyListChecks` push; `istDay`/`isCapDay` single IST-day source rejecting impossible dates; `requestBody.amount === amountPaise` at insert; `dayDecrement` returns matched count (0 logged); classify: 400 busy/try-later → AMBIGUOUS.

**P1a-iii — Razorpay HTTP client + classify** · hemant-payments · 3 files · depends: P1a-i
- NEW `packages/shared/utils/razorpay-refund.client.js` (`createRefund, fetchRefund, listRefunds, fetchPayment, classify`); `packages/shared/utils/index.js`.
- NEW `packages/admin/__tests__/razorpay-refund-client.test.js`.
- Accept: exact URL/basic-auth/idempotency header/body; abort → AMBIGUOUS; 5xx/408/404/409/429/non-JSON → AMBIGUOUS; 400 BAD_REQUEST_ERROR + 401 → DEFINITE; dup-receipt 400 → DUP_RECEIPT; thrown errors carry no headers/`Authorization` (console spy: no `Basic `).

**P1a-iv — OTP util** · **DONE (uncommitted)** · hemant-payments · 4 files · depends: P1a-i
- NEW `packages/shared/utils/wallet-bank-refund-otp.utils.js` (`issueChallenge, verifyAndConsume, maskPhone`); `packages/shared/utils/distributed-cache.utils.js` ADD `isDistributed` only; `packages/shared/utils/index.js`.
- NEW `packages/admin/__tests__/wallet-bank-refund-otp-util.test.js`.
- Accept: no plaintext OTP in cache value; HMAC hashes; 30 s gap + 30/day; SMS throw/timeout/ErrorMessage → 502 + challenge gone + counters unstamped; 5-wrong lock even if 6th right; binding mismatch burns; parallel consume → one `true`; `isDistributed` false → 503; static test (no `config.otp|otpCache|_OTP`); console spy (no OTP, APIKey, full phone).

**P1a-v — core service** · **DONE (uncommitted)** · hemant-payments · 3 files · depends: P1a-ii, P1a-iii, P1a-iv
- NEW `packages/shared/utils/wallet-bank-refund.utils.js` (`assertRefundApprover, canRefundToBank, computeCaps, startRefund (txn1 + send), applyOutcome, reconcileOne (claim, list/fetch, resend, H3 proof), alertOnce`); `packages/shared/utils/index.js`.
- NEW `packages/admin/__tests__/wallet-bank-refund-core.test.js`.
- Accept: every §2.6 rule incl. everAmbiguous/dup-receipt/processed_after_failed/H3 two-list-24h reversal; FAILED re-credits once (+ day decrement); unspentRefund COINS_SPENT example; walletUsed clamp; daily cap; kill switch blocks reconcile re-send; txn1-crash record picked up via insert `nextCheckAt`; `bankrefund.sent` written once.

**P1b-i — admin routes** · **DONE (uncommitted)** · hemant-payments · 4 files (+ 3 constants in `wallet-bank-refund.constant.js`: `INELIGIBLE_LABELS`, `ADMIN_POST_LIMIT`, `PAYMENTS_LIST_MAX`) · depends: P1a-v
- As built: non-super_admin 403 body is requireRoles' `{message:"Forbidden"}` (no `reason`); errors carry `reason` (not `code`) on the wire; extra fields `ineligibleLabel`, `noteMax`, record `orderDisplayId`, `refundInProgress.id`; limiter 429 `RATE_LIMITED`.
- `packages/admin/src/routes/user/router.js` (sub-router: `requireRoles([SUPER_ADMIN])` + approver middleware + limiter), `controller.js` (5 handlers + wallet-history `canRefundToBank`/`refundInProgress`), `validator.js`.
- NEW `packages/admin/__tests__/wallet-bank-refund-routes.test.js`.
- Accept: store_admin/manager → 403 on all 5 routes; any super_admin passes to the OTP step; config missing → 503; flag off → 503 on `/otp`+create; happy path ledger rows exact; concurrency (two ids → 201+409, one debit; same id → replay; E11000 replay race); all 422s; OTP-without/wrong/expired/reused → no debit, client never called; wallet-history `canRefundToBank` true only for a super_admin with phone configured + flag on.

**P1b-ii — reopen block + index boot** · **DONE (uncommitted)** · hemant-payments · 3 files · depends: P1a-v (parallel with P1b-i)
- `packages/admin/src/routes/order/reopen.service.js`; `packages/admin/src/connections/mongo.js` (`ensureIndexesFor` + `verifyIndexes`, CRITICAL log).
- NEW `packages/admin/__tests__/order-reopen-bank-refund.test.js`.
- Accept: 409 `BANK_REFUNDED` with non-FAILED record; allowed after FAILED; `order-closed-capture-reopen-guard.test.js` + existing reopen tests green.

**P2-i — webhook + delete-account block** · **DONE (uncommitted)** · hemant-payments · 4 files · depends: P1a-v (parallel with P1b)
- `packages/user/src/routes/razorpay/controller.js` (`refund.*` branch only); `packages/user/src/routes/profile/controller.js` (delete-account in-flight block).
- NEW `packages/user/__tests__/razorpay-refund-webhook.test.js`, NEW `packages/user/__tests__/delete-account-bank-refund.test.js`.
- Accept: processed/failed settle; replay ×2 → one CR; orphan-with-notes alert; dashboard refund ignored; `webhook_failed` code; all existing `razorpay-*.test.js` + `delete-account.test.js` green.

**P2-ii — cron + alert codes** · **DONE (uncommitted)** · hemant-payments · depends: P1a-v
- NEW `packages/cron/src/jobs/wallet-bank-refund-reconcile.js`; `packages/cron/src/scheduler.js` (`*/5`); `packages/cron/src/lib/payment-alert-codes.js` (codes into `URGENT_PREDICATE`/digest per §2.8; `bankRefundId, refundId, razorpayStatus, amount` into `SAFE_META_FIELDS`; header comment).
- NEW `packages/cron/__tests__/wallet-bank-refund-reconcile.test.js`.
- Accept: list-found → SENT; empty → identical re-send (body/key asserted); 6 attempts → `unresolved` once, check-only; H3 reversal; overlapping runs claim once; switch off → no create; cron+webhook `Promise.all` → one CR; `payment-alert-digest.test.js` green.
- Built: job + `*/5` registration + `cron-job-state` lock + 4-min run budget; drift sweep (lockedFinal → `releaseFinalLock` + digest `bankrefund.drift_locked_final`; activeUnlocked / no nextCheckAt → urgent `drift_active_unlocked` / `drift_no_next_check`, alert only). `transition({expectAttempts})` makes the pre-send attempt stamp a CAS (startRefund + cron resend + the empty-list record). `alertOnce` takes its stamp back when the row write fails. Alert `meta.amount` is now paise (the mail reads `amount` as paise). Tiering per review: `sent` (owner notice) is DIGEST, not urgent; the constants file's `URGENT_ALERTS` still lists it (reader-only list, not consumed).

**P3 — admin FE** · chanchal-designer (spec update first: approver-only button via `canRefundToBank`, OTP step, 3 reasons, daily-remaining line, COINS_SPENT copy, note ≤200), then tanmoy-web · 5 files · depends: P1b-i contract final
- `haper-misc/design-wallet-refund-to-bank.md` (designer); NEW `haper-admin/src/pages/Users/RefundToBankModal.tsx`; `haper-admin/src/pages/Users/WalletHistoryDrawer.tsx` (button only when `canRefundToBank`; banner from `refundInProgress`; status chip from `meta.refundStatus`; refetch on close; `describeEntry` untouched); the users API/type file holding the wallet-history call + `src/types/user.ts`; NEW `RefundToBankModal.test.tsx`.
- Accept: button hidden when flag false; edit of amount/payment/reason returns to "Send OTP"; 6-digit input + resend timer; result views for SENT/FAILED/UNKNOWN; vitest/tsc/eslint per §6.

**P4 — test guides** · tanmoy-web or durga (QA) · 3 files · depends: P1b, P2 (P3 for UI steps)
- NEW `haper-misc/test-wallet-refund-to-bank.md` (walkthrough with Razorpay TEST payment, forced failure, paise note, **runbook**: what each alert means; wait, never edit DB; on suspected compromise set the admin's `status` to 0 and turn `WALLET_BANK_REFUND_ENABLED` off — security L4); `haper-misc/test-admin-wallet-history.md` (bank-refund DR + reversal rows, chip, banner); `haper-misc/client-followups.md` (admin only; other clients none).

## 8. Deploy (dev; prod user-driven, same order)
1. Backend P1+P2 to `dev`. User sets on **admin** env: `WALLET_BANK_REFUND_ENABLED=true`, `REFUND_APPROVER_PHONE=8282829591`; on **cron** env: `WALLET_BANK_REFUND_ENABLED=true` (+ confirm `RAZORPAY_ID/SECRET`); confirm `REDIS_URL` on every admin instance. Boot log: no `[wallet-bank-refunds] CRITICAL`.
2. Owner enables `refund.processed` + `refund.failed` on the existing webhook (test mode for dev).
3. Admin FE P3. 4. Walk `test-wallet-refund-to-bank.md`. Prod: flag stays `false` until step 4 passes on dev.
**Rollback:** flag off (admin + cron) → revert FE → revert backend only after `db["wallet-bank-refunds"].countDocuments({inFlight:true})` is 0 (read-only, user-run). Records/ledger/indexes stay. **Hard to reverse:** money sent via Razorpay cannot be pulled back — hence approver gate, OTP, ₹10k/₹25k caps.

## 9. Follow-ups (not this plan)
Dedicated DLT refund-approval template (then the SMS shows amount/customer, TTL 5 min); a second approver; delivery master OTP `config.otp.orderCompletion` + dead `userRegistration` key (separate ticket); `razorpay.utils.js` `return` without `await`; `deductWallet`/`creditWallet` re-wrap driver errors; `deductWallet` `Math.floor` on negatives; razorpay SDK 2.9.4 → 2.9.8; express-rate-limit is in-memory per instance; admin JWT not revocable (no logout/blacklist).

## 10. Open questions
None. All owner decisions recorded in §0.
