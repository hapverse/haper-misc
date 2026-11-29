# Security review — Refund wallet to bank (plan stage)

Reviewer: navjot-security, 2026-11-29. Read-only, advisory. Inputs: `plan-wallet-refund-to-bank.md`, `design-wallet-refund-to-bank.md`, plus the live code in haper-backend and haper-admin.

**Verdict: APPROVE WITH CHANGES.** The skeleton is sound: a hard role gate, a conditional state machine, debit inside the transaction, re-credit only on proof, and an OTP bound to admin, customer, payment, amount and reason. Fix H1 and H2 in the plan before building. H1 also blocks turning the feature on in prod.

## Master OTP — where it lives (asked for)

- **Live, no NODE_ENV gate:** `config.otp.orderCompletion`, default `"898444"`, at `packages/shared/config/index.js:60`. It is used at `packages/delivery/src/routes/order/controller.js:259`: `const matchesMaster = submittedOtp === otpEnv.orderCompletion;`. Any rider can close any order assigned to them without the customer's delivery OTP, on the first try, so the per-order OTP and its attempt lock are both skipped. The literal value is also committed in `.env.example:62`, so treat it as public.
- **Dead but still defined:** `config.otp.userRegistration` `"995518"` at `config/index.js:59` and `.env.example:61`. Nothing reads it any more: login (`user/src/routes/auth/otpCache.js:20-22`, `auth/src/routes/otp/controller.js:45-46`) and delete-account (`profile/controller.js:356-357`) now accept only the cached code. Delete the key so nobody wires it back in.
- **Can the refund OTP path reach either one?** Not as planned. The new util uses only `distributedCacheUtils` and `smsUtil`, in its own `wbr:otp:*` namespace. Add a static test asserting that `wallet-bank-refund-otp.utils.js` never references `config.otp`, `otpCache` or `_OTP`.
- Fixing the delivery master OTP is a separate ticket (delete the constant and add a test-only seam). It is not part of this feature.

## Verified in code (no action)

- `requireRoles` (`shared/utils/common.utils.js:4-13`) returns 403 unless `req.user.hasRoles`. Admin `authenticate` (`admin/src/middleware/auth.js`) re-reads the admin's roles and status from the DB on every request, so demoting an admin or setting `status != 1` revokes access at once.
- Auth is a bearer header, not a cookie, so CSRF does not apply.
- The OTP comes from `crypto.randomInt` (`common.utils.js:15-22`).
- `set` stores the value JSON-stringified and the Lua in `releaseLockSafe` compares against `JSON.stringify(value)`. The plan's choice of a string value therefore works on both Redis and the NodeCache fallback.
- Webhook signing: `user/index.js:38-41` keeps the raw body for `/webhook` URLs, and `validateWebHook` HMACs that raw body. A missing secret throws inside the try and returns false, so it fails closed. Bodies are logged through `redactWebhookBody`, which drops email, contact, card, VPA and customer data. A refund entity carries no card or UPI data.
- Customer wallet history (`user/src/routes/wallet/controller.js:30-41`) sets `meta: undefined`, so `refundStatus`, `kind`, `bankRefundId`, `adminId` and `refundId` never reach the apps.
- Razorpay docs confirm that a duplicate `receipt` on the same payment is rejected, but with **HTTP 400** (see M1), and that a reused key returns 409.
- FE: `can.role()` exists (`haper-admin/src/hooks/usePermission.ts:55`). No new permission string means the FE/BE mirror is not touched.

## Findings

### High

**H1 — The approver signs off blind: the SMS is a login OTP with no amount or customer.** (Plan §1 Q8, §2a; `shared/constants/general.constant.js:16-17`)
- The approver (owner) and the person entering the OTP (staff) are usually different people. In practice the "second factor" is the owner reading a 6-digit code to staff.
- The text says "Your OTP for logging into your HAPER account… valid for 2 minutes". It does not mention a refund, an amount or a customer.
- So a compromised or dishonest super admin (or someone with a stolen super-admin token who phones the owner) can get any refund approved. Example: "Sir, I'm logging in, read me the OTP" → ₹10,000 leaves.
- If 8282829591 is also a customer login number, the owner also cannot tell a login OTP from a refund OTP.
- The binding hash protects the server, but the human never sees what they are approving.
- The SMS also says 2 minutes while the TTL is 5 minutes.

**Fix**, pick one before prod is enabled:
- (a) Preferred, no DLT wait: a two-person rule inside admin. Staff create a PENDING_APPROVAL request. The owner approves it in his own super-admin session, on a screen that shows amount, customer and order. The OTP goes to the approver's phone and is entered by the approver, never relayed.
- (b) A dedicated DLT template, e.g. "{#var#} is the OTP to APPROVE a bank refund of Rs {#var#} to customer XXXXXX{#var#} (order {#var#}). Never share it for login. Haper". Plus a rule: the approver never reads the code to anyone.

Keep the login template on dev only.

**H2 — Coins are one pool, so referral or bonus coins can be cashed out to the bank.** (Plan D6; `shared/models/wallet.schema.js` has only `coins`)
- The cap is `min(wallet coins, Razorpay refundable, orderCap)`. `orderCap` comes from the order's `refundedAmount` and ignores whether those refund coins were later spent.
- Example:
  1. Order A: ₹500 paid online, then cancelled → +500 coins.
  2. The customer spends the 500 coins on order B, which is delivered.
  3. The customer later earns 500 referral coins.
  4. The drawer shows A as eligible with max ₹500, prefilled. The caps are wallet 500, refundable 500, orderCap 500, so it passes.
  5. The customer now has goods B free plus ₹500 cash, and the referral coins became bank money.
- No attacker is needed; an honest admin pays this out because the form prefills it.

**Fix (simple, conservative):** in `computeCaps`, the "unspent refund from this order" is the order's cash refund credit minus Σ every wallet spend (type 4 REDEEMED DR rows) written after that credit's `createdAt`, floored at 0. This assumes refund coins are always spent first. Add it to the `min`. If it is 0, show `ineligibleReason: "COINS_SPENT"`. Add a mutation-check test for it.

### Medium

**M1 — "4xx + list shows nothing ⇒ FAILED + re-credit" is unsafe once an earlier send was ambiguous.** (D4, §2 `applyOutcome`, §4 rows 1 and 13)
- Razorpay answers a duplicate `receipt` with **400**, which the plan classifies as `DEFINITE_4XX`.
- Scenario:
  1. The first create times out, but Razorpay did create the refund.
  2. The cron re-sends after the idempotency key has expired (Razorpay does not document how long it keeps keys).
  3. Razorpay returns 400 "receipt already used".
  4. If the list call is lagging, stale, or the refund is not in the first 100, the record goes to FAILED and the coins are re-credited.
  5. Those coins can be bank-refunded again: a double payout.
- "Amount exceeds refundable" on a re-send fails the same way.

**Fix:**
- `DEFINITE_4XX` can lead to FAILED only when `attempts === 1` and nothing earlier was AMBIGUOUS.
- On any re-send, a 4xx goes to UNKNOWN and needs a fetched refund entity with `status: failed`.
- Map a duplicate-receipt 400 explicitly to "exists, look it up", never to absent.

**M2 — No total money cap per day, and no "money left" notice to the owner.** (D6, D8, §2a)
- The limits are per refund (₹10k), per admin (10/hour, OTP 15/day) and approver OTPs (30/day). The worst case after H1 social engineering is about 30 × ₹10,000 = ₹3 lakh a day.
- Nobody is told after a refund succeeds.

**Fix:**
- Add `DAILY_TOTAL_MAX` (for example ₹25,000 across all admins). Inside txn1, sum today's non-FAILED records and return 422 `DAILY_CAP_REACHED`.
- Send an urgent alert for any single refund at or above a threshold, and a daily digest listing every bank refund (admin, customer, amount, `rfnd_` id) to the owner.

**M3 — Raw axios or fetch errors would leak the SMS API key, the OTP and possibly Razorpay auth into logs.**
- The admin error handler runs `console.log(err)` on the whole error object (`admin/src/middleware/error.js:9-11`), and so does the global handler (`admin/index.js:185`).
- `sendSMS` is an axios GET with `APIKey` and the OTP text in the query string. An axios error carries `config.params`.

**Fix:**
- In the OTP util, catch the error, delete the challenge, and call `next(new errorUtils("OTP_SEND_FAILED", 502))`. Never pass the caught error on or log it. Log only `{kind, httpStatus}`.
- Same rule in `razorpay-refund.client.js`: never attach the request `init`, headers or `Authorization` to a thrown error; log `{op, httpStatus, error.code}` only.
- Add a test that spies on `console.*` and asserts the API key, the OTP and the `Basic` header never appear.

### Low

- **L1 — The Redis fallback does not fail closed; it fails soft.**
  - What happens: `distributed-cache.utils.js:14-29,52-58`. After a Redis error the process silently switches to its own NodeCache for good. `express-rate-limit` also uses in-memory storage.
  - Why it matters: the per-admin and approver caps reset on every redeploy and multiply by the number of instances. The OTP itself is still required.
  - Fix: accept it and correct the claim in §4, or have the OTP util return 503 when no ready Redis client exists. The second option needs a tiny `isDistributed()` export, which changes the plan's "neither file changes".
- **L2 — The stored OTP hash can be brute-forced offline.**
  - What happens: `otpHash = sha256(challengeId+otp)` can be cracked from Redis in milliseconds, because there are only 900k codes.
  - Fix: use HMAC-SHA256 with a server-side key (for example HKDF of `JWT_SECRET` with the label "wbr-otp").
- **L3 — The plan contradicts itself on audit writes.**
  - What happens: §3 says "/otp … no Mongo write" and "any failure → nothing written", but §2a requires `otp_issued` and `otp_failed` audit rows.
  - Fix: keep the audit rows. Disputes need "who requested an OTP, for what, and the wrong tries". Rephrase as "no money or record write". Add the SMS gateway message id to `otp_issued`.
- **L4 — Sessions: the admin JWT stays valid for 1 day and cannot be revoked from the server.**
  - What happens:
    - The token is a bearer token stored in localStorage.
    - Admin `authenticate` calls `verifyAdmin`, which does no blacklist check.
    - There is no admin logout route; only `/login` exists.
  - What already helps: the DB re-check of roles and status.
  - Fix: add a runbook step to `test-wallet-refund-to-bank.md`: on a suspected compromise, set the admin's `status` to 0 (takes effect at once) and turn off `WALLET_BANK_REFUND_ENABLED`.
- **L5 — Race on replaying the same request id.**
  - What happens: two concurrent POSTs with the same `clientRequestId` can both miss the replay lookup. The loser's E11000 on `wbr_client_request` would hit the generic "Duplicate entry" 400 handler.
  - Fix: catch that E11000 and return the replay instead. Also match `createdBy` on replay.
- **L6 — `/recheck` can run the re-send at the same time as the cron.**
  - Fix: take a per-record Redis lock (`setIfNotExists` plus `releaseLockSafe`) that the cron and `/recheck` share.
- **L7 — The SMS send has no timeout.**
  - What happens: axios has no timeout by default, so `/otp` can hang.
  - Fix: set an explicit timeout. In the dedicated template, show the TTL as 5 minutes.
- **L8 (Info) — Store admins can see some refund ids.**
  - What happens: admin wallet-history is gated on `USERS.VIEW`, so store admins and support also see the new DR meta (`paymentId`, `refundId`, `bankRefundId`, `adminId`). That is acceptable for admin staff.
  - Fix: keep `note`, `lastError` and `reasonCode` out of ledger meta. They belong on the super-admin-only record.

## Fix checklist (execute top to bottom)

1. [hemant-payments] H2: add an "unspent refund" term to `computeCaps` and the `COINS_SPENT` ineligible reason, plus a test and a mutation check.
2. [hemant-payments] M1: auto-FAILED on 4xx only on the first, unambiguous attempt; on a re-send, a 4xx means UNKNOWN; a duplicate-receipt 400 means look it up.
3. [owner via rahul, then hemant-payments and the platform engineer] H1: choose (a) in-admin approval by the approver, or (b) a dedicated DLT refund template. Prod stays off until one of them is live.
4. [hemant-payments] M2: add `DAILY_TOTAL_MAX` in txn1, a big-refund urgent alert, and a daily owner digest.
5. [hemant-payments] M3: never pass or log raw axios/fetch errors in the OTP util and the Razorpay client; add a console-spy test.
6. [hemant-payments] L2 (HMAC otpHash), L3 (keep the audit rows), L5 (E11000 → replay), L6 (per-record lock), L7 (SMS timeout).
7. [anuj-devops] L1: decide whether the OTP path requires Redis; confirm `REDIS_URL` is set on every admin instance.
8. [platform engineer, haper-admin] Hide the button with `can.role(SUPER_ADMIN)`; in option (a), build the approval screen with amount, customer and order.
9. [sumit-backend, separate ticket] Remove the delivery master OTP (`config/index.js:60`, `delivery/.../order/controller.js:259`, `.env.example:62`) and the dead `userRegistration` key.
10. [plan author] L4 runbook line; correct §4 "Redis down → fails closed".
