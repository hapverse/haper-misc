# Test: Refund wallet money to the customer's bank (Razorpay refund API)

**Area:** Admin → Users → wallet icon → Wallet history → **Refund to bank** (super admin only).
**Plan:** `plan-wallet-refund-to-bank.md` · **UI spec:** `design-wallet-refund-to-bank.md`.
**Backend:** admin `packages/admin/src/routes/user/{router,controller,validator}.js`, shared `wallet-bank-refund.utils.js`, `wallet-bank-refund-otp.utils.js`, `wallet-bank-refund.constant.js`; user webhook `routes/razorpay/controller.js`; cron `jobs/wallet-bank-refund-reconcile.js`.
**Apps:** admin only. Android / iOS / web / delivery / picker: no change.
**Run on:** DEV (`damin.haper.in` / `dapi.haper.in`) with Razorpay **TEST** keys. Never on prod until this guide passes.

## What it does (plain words)

A customer's order was paid online (card/UPI), then cancelled. The money came back as **wallet coins**, not to his bank. He wants it in his bank.
This feature takes the coins out of his wallet and tells **Razorpay** (the payment company Haper uses) to send the same rupees back to the card/UPI he paid with. Money really leaves Haper's Razorpay balance. It cannot be pulled back once sent.

Terms used below:
- **Refund (gateway)**: Razorpay sending money back to the customer's card/UPI. Example: customer paid Rs 500 by UPI, refund sends Rs 500 back to that UPI.
- **OTP**: a 6-digit code texted to the **owner's** phone. The owner checks the refund himself, and only then reads the code out. No code, no refund.
- **Webhook**: Razorpay calling Haper's server to say "that refund is done / failed". Like a delivery notification.
- **Idempotency key**: a label sent with the request so that sending it twice still makes only ONE refund. Example: a timeout, then a retry, still refunds Rs 500 once.
- **Cron**: a job that runs every 5 minutes and settles refunds that are still open.

## Rules that are built in (owner decisions, 2026-11-29)

| Rule | Value |
|---|---|
| Who sees the button | Only the shared **super_admin** login (server flag `canRefundToBank`). Store admins / managers / support never see it. |
| Approval | 6-digit OTP to the owner's phone (`REFUND_APPROVER_PHONE`) for **every** refund. Valid 5 minutes, 5 tries. Uses the existing login SMS template. |
| Limits | Rs 10,000 per refund. Rs 25,000 per day (IST) across all customers. Whole rupees only. |
| Speed | Normal: 5-7 working days to reach the customer. Free. |
| One at a time | One unfinished refund per customer. |
| Reasons | Customer wants money in bank / Problem with the order / Other (note required, max 200 characters). |
| Reopen | An order that has a bank refund (not failed) cannot be reopened. |
| Delete account | Customer cannot delete the account while a refund is in flight. |
| Stuck refunds | If Razorpay shows nothing for 24 hours (checked twice, 1 hour apart), coins go back to the wallet by themselves. |
| Kill switch | `WALLET_BANK_REFUND_ENABLED` is on **only** when the value is exactly `true`. Anything else (empty, `1`, `TRUE`, missing) = off. |

---

## 0. Setup (once, before testing)

| # | Where | What | ✅ Check |
|---|---|---|---|
| 1 | **admin** service env | `WALLET_BANK_REFUND_ENABLED=true` | Boot log has no `[wallet-bank-refunds] CRITICAL` line |
| 2 | **admin** service env | `REFUND_APPROVER_PHONE=<10-digit owner phone>` (no +91) | Wallet history for a super admin returns `canRefundToBank: true` |
| 3 | **cron** service env | `WALLET_BANK_REFUND_ENABLED=true` | Cron boot log shows the `wallet-bank-refund-reconcile` job registered |
| 4 | admin **and** cron env | `RAZORPAY_ID` / `RAZORPAY_SECRET` are the **TEST** keys (start with `rzp_test_`) | Razorpay dashboard is in "Test mode" |
| 5 | admin env (every instance) | `REDIS_URL` is set and reachable | Without Redis the OTP step answers 503 `OTP_STORE_UNAVAILABLE` (on purpose: no OTP is ever kept in plain memory) |
| 6 | Razorpay dashboard (TEST mode) → Webhooks | On the existing webhook tick **`refund.processed`** and **`refund.failed`** (keep `payment.captured` / `payment.failed`) | Both boxes saved |
| 7 | admin service | Restart after changing env: `pm2 restart <app> --update-env` | New values picked up |

Secrets live in the env files / Parameter Store. Do not paste them anywhere.
No manual database step: the indexes are built when the admin service boots.

You also need: a test **customer**, the shared super admin login, and a second admin with another role (store admin or manager). The OTP SMS goes to the owner's phone, so the owner (or whoever holds that phone) must be on hand.

---

## 1. Happy path: refund Rs 1252 of a cancelled online order

**Prepare the data**
1. In the customer app/web (dev, Razorpay TEST), place an order that costs about Rs 1252.30 and pay **online**. Test card `4111 1111 1111 1111`, any future expiry, any CVV, or test UPI `success@razorpay`.
   - ✅ Order shows as paid online in admin.
2. In admin, **cancel** that order.
   - ✅ Customer wallet is credited **1252 coins** (the paise stay behind; see section 11).
   - ✅ Wallet history shows the order-cancel refund credit (green).

**Refund it**
3. Log in to admin as the shared **super admin**. Users → customer → wallet icon.
   - ✅ Drawer header has a **Refund to bank** button (second row).
4. Click it.
   - ✅ Modal lists the payment with order number, date and a max amount (Rs 1,252). Payments that cannot be refunded are greyed with a reason.
5. Pick the payment, amount `1252`, reason **Customer wants money in bank**. Click **Review**.
   - ✅ A sentence summarises: amount, customer, order.
6. Click **Send OTP**.
   - ✅ The owner's phone gets a 6-digit SMS within a minute. The modal shows `Code sent to ******NNNN` with a 5-minute countdown. The reminder says: "Only share this code if you checked this refund yourself."
7. Owner checks the customer, order and amount, then reads out the code. Type it. Click **Send Rs 1252 to bank**.
   - ✅ Result title "Refund sent" (or "Refund done"). Razorpay refund id shown (`rfnd_...`) with a Copy button.
   - ✅ Wallet balance dropped by 1252.
8. Close the modal. Check the drawer:
   - ✅ New **red** row "Refunded to bank account", `-1,252`, a chip **Pending** and the line "Reaches the customer in 5-7 working days."
   - ✅ An amber banner "Refund of Rs 1,252 in progress" shows while it is open. The **Refund to bank** button is disabled with "Wait for the refund in progress to finish."
9. In the Razorpay TEST dashboard → Refunds: ✅ a refund of Rs 1,252.00 on that payment, speed normal, notes contain `walletBankRefundId`.
10. Wait for Razorpay to finish (test mode: usually seconds to minutes; the webhook or the 5-minute cron picks it up).
    - ✅ Chip changes to **Processed** (green). Banner disappears. Button is usable again.
11. The owner gets the "Wallet refunded to bank" note in the daily payment-alert digest email. ✅ Amount, payment id, admin id present; no phone number or name.

---

## 2. Guards: every ❌ case (nothing may be debited or sent)

For each case below, afterwards check: ✅ wallet balance unchanged, ✅ no new wallet history row, ✅ no new refund in the Razorpay dashboard.
The modal shows its own plain-English message; the server code is in brackets.

Use a customer with a paid-online cancelled order unless the case says otherwise. Wrong OTP uses HTTP **400** with reason `OTP_INVALID` and `attemptsLeft`.

| # | Do this | ✅ Expected |
|---|---|---|
| 2.1 | Request an OTP, type a **wrong** code | Error "wrong code", with how many tries are left (`OTP_INVALID`, 400, `attemptsLeft: 4`). Nothing debited. |
| 2.2 | Type a wrong code **5 times**, then the **correct** code on try 6 | Locked (`OTP_LOCKED`, 429). The correct code no longer works. You must go Back and request a new OTP. |
| 2.3 | Request an OTP, wait **over 5 minutes**, type the right code | "Code expired" (`OTP_EXPIRED`, 410). Request a new one. |
| 2.4 | Click **Resend** twice within 30 seconds (or Send OTP again straight after) | Second request refused with a wait time (`OTP_RESEND_TOO_SOON`, 429). Only one SMS arrives. |
| 2.5 | Get an OTP for Rs 500. Go **Back**, change the amount to Rs 400 (same payment, same reason), and try to use the old code | Refused (`OTP_BINDING_MISMATCH`, 409): "details changed after the code was sent". The old code is now dead. Same for changing payment or reason. (The modal normally forces a fresh OTP; to prove the server rule, replay the create call with an edited amount in Postman.) |
| 2.6 | Amount **more than the wallet** (wallet 300, try 400) | Refused (`INSUFFICIENT_BALANCE`, 422). |
| 2.7 | Amount **more than this order put in the wallet** (order credited 1252, wallet has 5000 from other credits, try 1300) | Refused (`EXCEEDS_ORDER_WALLET_CREDIT`, 422). The refund can never exceed what this order's cancel credited. |
| 2.8 | **Coins already spent.** Rs 500 order cancelled (+500 coins). Customer then spends the 500 coins on another order. Later he gets 500 referral coins. Wallet shows 500, but those are not the refund coins | Payment is greyed "The money from this order has already been spent" (`COINS_SPENT`). Posting it by API gives 422 `COINS_SPENT`. |
| 2.8b | ✅ **Two cancelled orders (hotfix, 2026-12-01).** Order A +1182, order B +1226 (wallet 2408). Refund A's 1182 to the bank. Open B | B offers its full **Rs 1226** (wallet 1226). Before the fix it wrongly said "at most Rs 44" because A's bank refund was counted as B being spent. A real Rs 300 purchase after that drops B to Rs 926. If A's bank refund FAILS (money back in wallet), A offers 1182 again and B still 1226. |
| 2.8c | Send an order's whole wallet credit to the bank, then open **Refund to bank** again | That payment is greyed "Can't use: already refunded to bank"; posting it by API still answers 422 `EXCEEDS_ORDER_WALLET_CREDIT`. |
| 2.9 | Amount **over Rs 10,000** (e.g. `10001`) | Refused (400 validation or 422 `AMOUNT_OVER_LIMIT`). Max per refund is Rs 10,000. |
| 2.10 | **Daily cap.** Refund Rs 10,000 + Rs 10,000 (two customers, same IST day), then try Rs 6,000 on a third | Refused (`DAILY_CAP_REACHED`, 422). The modal says how much is left today (Rs 5,000). Next IST day it works again. Tip: lower test amounts are fine if you only check the arithmetic: the day total never goes over Rs 25,000. |
| 2.11 | **Second refund while one is open** for the same customer | Button disabled with the banner. By API: 409 `REFUND_IN_PROGRESS`. A different customer is NOT blocked. |
| 2.12 | **Double click / two tabs** on the final "Send" button | One refund only. The second call replays the first answer (same request id) or gets 409. Razorpay shows one refund. |
| 2.13 | Log in as a **store admin / manager**, open the same wallet drawer | No **Refund to bank** button at all (hidden, not greyed). By API, every bank-refund route answers 403. |
| 2.14 | **Switch off.** Set `WALLET_BANK_REFUND_ENABLED=false` (or any value other than `true`) on admin, restart with `--update-env` | Button disappears for the super admin (`canRefundToBank: false`). Existing refunds still show and still settle. By API, OTP/create answer 503 `FEATURE_DISABLED`. Set it back to `true` after. |
| 2.15 | Remove `REFUND_APPROVER_PHONE` (or set 9 digits), restart | Button hidden; routes answer 503 `APPROVER_NOT_CONFIGURED`. Restore after. |
| 2.16 | Reason **Other** with an empty note | Refused (`NOTE_REQUIRED`, 400). Note longer than 200 characters is also refused. |
| 2.17 | Payment already fully refunded in the Razorpay dashboard, or older than 180 days | Greyed with the reason; by API 422 `EXCEEDS_REFUNDABLE` / `PAYMENT_TOO_OLD`. |
| 2.18 | More than 30 OTP/create requests in one hour (one shared admin login, so this is a total across everyone) | 429 `RATE_LIMITED`. Wait an hour. |

Also ✅: the OTP is never shown anywhere in admin, logs or the audit trail. Check the server logs for the test run: no 6-digit code, no full phone number.

---

## 3. Failure path: Razorpay refuses, money returns to the wallet

What happens: Razorpay answers "no" (for example: Haper's Razorpay balance is too low, or the payment is already refunded). The coins are put back in the wallet by the system, once.

How to force one on DEV is limited, because the server checks the payment live with Razorpay before it debits. Options, best first:
- **Automated proof (always run):** `packages/admin/__tests__/wallet-bank-refund-core.test.js`, `packages/user/__tests__/razorpay-refund-webhook.test.js`, `packages/cron/__tests__/wallet-bank-refund-reconcile.test.js`.
- **Manual (if you can):** with a refund open (status Pending), in the Razorpay TEST dashboard use "send test webhook" for `refund.failed` on that refund, or let Razorpay fail it (for example drain the TEST balance). Only do this if your dashboard offers it. If not, mark this section **STATIC ONLY** in your report.

When a refund fails:
1. ✅ Wallet is credited the same amount back. Exactly once (replaying the webhook does not credit twice).
2. ✅ A **green** row "Refund to bank failed - money returned to wallet" with `+` sign appears above the red row.
3. ✅ The red "Refunded to bank account" row chip says **Failed** with "Money returned to wallet - see the row above."
4. ✅ Banner gone, button usable again.
5. ✅ Today's Rs 25,000 counter gives the amount back (try another refund the same day).
6. ✅ The customer app shows the green row with the same title (no app change needed).
7. ✅ Digest alert `bankrefund.reversed` ("Bank refund failed - coins back in wallet"); nothing to fix.

---

## 4. Unclear path: Razorpay did not answer (timeout)

What happens: our server asked Razorpay for the refund and the answer never came back (network, Razorpay slow). We do not know if the refund exists. We must **not** put the coins back (that could pay the customer twice) and must **not** send again blindly.

Example: request sent, 15 seconds pass, no reply. Razorpay may or may not have made the refund.

How to see it:
1. ✅ Modal title "Waiting for Razorpay". Text says the coins stay out of the wallet until it is confirmed, and "don't try again".
2. ✅ Red row chip **Pending** with "Waiting for Razorpay to confirm." Banner "Razorpay hasn't confirmed this yet. We'll check automatically."
3. ✅ Button is disabled (one refund at a time).
4. Within about 5-10 minutes the cron looks the refund up at Razorpay:
   - refund found, so it settles to Pending, then Processed. ✅ Never re-credited.
   - not found, so it sends the **identical** request again (same idempotency key, so no double refund).
5. After 6 tries or 24 hours it only **looks**, never sends again. It returns the coins to the wallet only after Razorpay showed no refund in two checks at least 1 hour apart, at least 24 hours after the last send. Then alert `bankrefund.reversed_by_timeout`.

How to test: the timeout cannot be forced by hand on shared dev. Use the automated tests listed in section 3 (`wallet-bank-refund-core.test.js`, `wallet-bank-refund-reconcile.test.js`). If you can block the admin box's access to `api.razorpay.com` for 20 seconds right after clicking Send (no tool for this is provided here), do it and walk the list above. Otherwise record **STATIC ONLY**.

---

## 5. Reopen blocked

1. Take the order from section 1 (bank refund Pending or Processed). In admin, try **Reopen** on it.
   - ✅ Refused 409 `BANK_REFUNDED`: "Part of this order's refund was already sent to the customer's bank. Place a new order instead."
2. Take an order whose bank refund **Failed** (coins returned).
   - ✅ Reopen is allowed again.
3. ❌ An order with no bank refund: reopen works as before.

## 6. Delete account blocked

1. While a refund is Pending/Waiting, the customer tries **Delete account** in the app.
   - ✅ Refused 409: "A refund to your bank is still being processed. Please try again after it completes."
   - ✅ Wallet and account untouched.
2. After the refund is Processed or Failed: ✅ deletion works as before.

## 7. Reading a refund's status in admin

| Where | What it tells you |
|---|---|
| Red row "Refunded to bank account" chip | **Pending** = sent or waiting, **Processed** = Razorpay finished, **Failed** = refused, coins are back (see the green row). |
| Amber banner under the header | A refund is open for this customer. Shows amount, time, order, refund id. |
| Brackets in the row line | Razorpay refund id `rfnd_...`. Search it in the Razorpay dashboard. |
| Modal result title | Refund sent / Refund done / Refund didn't go through / Waiting for Razorpay. |

## 8. Paise note

Only **whole rupees** can go to the bank. Example: customer paid Rs 1252.30 online, order cancelled, wallet got 1252 coins (paise are not kept). Max refund is **Rs 1252**, never 1252.30. The remaining 30 paise cannot be sent by this tool.
- ✅ A payment where Razorpay can refund less than 1 whole rupee shows nothing left / `EXCEEDS_REFUNDABLE`.

---

## 9. Needs

1. **Backend** (admin + user + cron services) from `dev`: the wallet-bank-refund commits (models, repository, shared utils, admin routes, reopen block, webhook, delete-account block, cron job + alert codes). Deploy admin, user and cron. Boot log: no `[wallet-bank-refunds] CRITICAL`.
2. Env: section 0. Razorpay webhook events: section 0, step 6.
3. **Admin FE** (`haper-admin`: `RefundToBankModal.tsx`, `WalletHistoryDrawer.tsx`) deployed **after** the backend.
4. Customer apps: nothing.
5. Prod: the switch stays `false` until sections 1-6 pass on dev. Prod deploy and env are the owner's manual step.

## 10. Automated tests

Run from each package folder, e.g. `cd packages/admin && NODE_ENV=test npx jest wallet-bank-refund`:
- admin: `wallet-bank-refund-{model,repo,otp-util,core,routes}.test.js`, `order-reopen-bank-refund.test.js`
- user: `razorpay-refund-webhook.test.js`, `delete-account-bank-refund.test.js`
- cron: `wallet-bank-refund-reconcile.test.js`
- admin FE: `cd haper-admin && npx vitest run RefundToBankModal`

All use in-memory Mongo and a mocked Razorpay. They never touch the real DB or the real gateway.

---

## 11. RUNBOOK (owner / on-call)

### Golden rules
1. **Wait.** Most "stuck" refunds settle by themselves (webhook, or the 5-minute cron). Real bank delivery takes 5-7 working days.
2. **Never edit the database by hand** (wallet, ledger, refund records, flags). The system moves money only through guarded steps; a hand edit can pay the customer twice.
3. **Never resend a refund from the Razorpay dashboard** for a refund this feature started. The system already tracks it; a second refund pays twice. (Check the dashboard to LOOK only.)
4. If unsure, do nothing and ask engineering. Money sent by Razorpay cannot be pulled back.

### Suspected misuse or a leaked admin login
1. Set `WALLET_BANK_REFUND_ENABLED=false` on **admin** (and cron) and restart with `--update-env`. New refunds stop at once; open ones still settle. (Cron with the switch off does not re-send; it only checks.)
2. **Change the shared admin password.** Admin sessions last 1 day and cannot be logged out from the server, so the password change plus the switch is the real stop. If one named admin account is involved, set that admin's `status` to 0 (takes effect on the next request).
3. Check recent refunds: wallet history of the customer, and the Razorpay dashboard Refunds list (notes show `walletBankRefundId`).
4. Only turn the switch back to `true` after the cause is closed.

### Alerts (payment-alert email / digest)

Urgent ones go out at :25 each hour; the rest are in the daily digest.

| Alert | Tier | Plain meaning | What to do |
|---|---|---|---|
| `bankrefund.sent` | digest | An admin sent a wallet refund to a card/UPI. For your records. | Check it was expected. |
| `bankrefund.reversed` | digest | Razorpay refused; coins are back in the wallet. | Nothing. |
| `bankrefund.pending_stale` | digest | Razorpay accepted it over 7 days ago and has not finished. | Look at that refund in the Razorpay dashboard (status, bank delay). Do not resend. |
| `bankrefund.day_counter_mismatch` | digest | A failed refund could not be taken off today's Rs 25,000 total. Limit may read a bit high. | Nothing moved. Tell engineering if it repeats. |
| `bankrefund.drift_locked_final` | digest | A finished refund still held the customer's lock; the cron released it. | Nothing, unless it repeats. |
| `bankrefund.unresolved` | urgent | Sent 6 times (or over a day) and Razorpay still shows no refund. Coins held, not lost. | Look the payment up in Razorpay: if a refund with this record id exists, wait. Otherwise wait for the auto-reverse (24h proof). Never refund by hand. |
| `bankrefund.reversed_by_timeout` | urgent | Razorpay showed nothing for 24h+, so coins went back to the wallet. | Check the payment once in Razorpay. If a refund appears later you will get `processed_after_failed`. |
| `bankrefund.processed_after_failed` | urgent | Razorpay DID send the money after we returned the coins. Customer may have it twice. | Confirm in Razorpay. Decide with the owner how to recover the extra coins. No automatic fix. |
| `bankrefund.failed_after_processed` | urgent | Razorpay now says a refund we marked done has failed. Coins were NOT returned. | Confirm in Razorpay; if the bank really did not get it, the owner credits the wallet through the normal process. |
| `bankrefund.entity_mismatch` | urgent | Razorpay's refund does not match our record (payment, amount or id). Nothing was moved. | Compare the refund in the dashboard with the record before anything else. |
| `bankrefund.webhook_orphan` | urgent | Razorpay sent a refund event with our record id but no such record exists. | Look at the refund in the dashboard. Nothing was moved. |
| `bankrefund.webhook_failed` | urgent | A `refund.processed` / `refund.failed` event could not be applied. | The cron retries in minutes. If it repeats for the same refund, check the cron logs. |
| `bankrefund.drift_active_unlocked` | urgent | An open refund lost its one-per-customer lock. | Tell engineering. Do not start another refund for this customer. |
| `bankrefund.drift_no_next_check` | urgent | An open refund has no next-check time; the cron will not settle it. | Tell engineering. Do not edit the record or refund by hand. |

The same list with the exact wording lives in `haper-backend/packages/cron/src/lib/payment-alert-codes.js`.

### Quick checks (read-only, run by the owner, never write)
- Open refund count: `db["wallet-bank-refunds"].countDocuments({inFlight:true})` (must be 0 before rolling the backend back).
- Rollback order: switch off (admin + cron), revert admin FE, revert backend only when the count above is 0. Records, ledger rows and indexes stay.
