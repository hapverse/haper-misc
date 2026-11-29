# Design spec: "Refund to bank" (Wallet history drawer, super_admin + owner OTP)

Status: design only, not committed. **Rev 2 (2026-11-29): aligned to the APPROVED backend in `plan-wallet-refund-to-bank.md` (O1 OTP step-up, section 3 API contract).** Rev-2 changes are marked "(rev 2)". Owner: Chanchal. Implementer: tanmoy-web.
Supersedes the record-only flow in `design-wallet-refund-record.md` (that spec's structure, z-index findings and a11y rules are reused here; its refund-id field, verification and "add id later" path are DROPPED).

**What this action does, in one line:** our backend asks Razorpay (the payment company) to send money back to the card or UPI the customer originally paid with, and takes the same amount out of the wallet. Money really leaves Haper. Every screen must say so plainly.

Gateway words used on screen, each explained where it first appears:
- **Razorpay** - the company that took the customer's card/UPI payment.
- **Refund id** - Razorpay's reference number for the refund, starts with `rfnd_`. Shown so the owner can quote it to the customer or the bank.
- **Pending** - Razorpay accepted the refund and the bank is moving the money (example: sent Monday, reaches the customer the next week).
- **Processed** - the bank confirmed the money was sent to the customer.
- **Failed** - the bank refused it; we put the money back in the wallet.

All names, phones, order and refund ids below are fictional.

---

## 0. What exists (read from source, 2026-11-29)
- `haper-admin/src/pages/Users/WalletHistoryDrawer.tsx`: right drawer `width: min(440px,100vw)`, `zIndex: 200`, header (Wallet icon, "Wallet history", `{userName} • Balance ₹n`, X), scroll body of ledger rows (icon, label, sublabel, `fmtDateTime` date, signed amount). Credit vs debit is decided ONLY by `isCredit(entry.type)` (types 1 and 6). **Gotcha:** the failure re-credit row (section 8) will render RED with a minus sign unless the backend writes it as type 6 or `isCredit` also honours `crDr === 'CR'`. This is a required change, flagged for arijit-frontend-arch / backend.
- `describeEntry` REDEEMED (type 4) shows `meta.title` + sublabel; if `meta.orderId`/`orderDisplayId` exist it shows "Order X" instead of the refund id. Keep plan decision D6: use `sourceOrderId` / `sourceOrderDisplayId` in meta.
- No super_admin action exists in the drawer yet (record-only flow was never built), so this is the first.
- `haper-admin/src/pages/Warehouse/ui.tsx`: `Modal` (z-index 1000, above the drawer), `btn('primary'|'ghost'|'danger')`, `input`, `card`, `errMsg`, `dialogLabelledBy` prop. **Use this Modal.**
- `haper-admin/src/components/common/ConfirmDialog.tsx`: z-index 60, renders BEHIND the drawer. **Do not use.** The confirm step lives inside the same Modal.
- Tokens (`src/index.css`): `--bg-panel`, `--bg-secondary`, `--border-color`, `--text-primary/secondary`, `--accent-primary`, `--accent-soft`, `--success`, `--danger`, `--warning-text/-soft/-border/-fill`. `--danger` is weak as small text in light mode: errors use 0.85rem/600 + icon, never colour alone.
- Toast: `toast` from `src/stores/toastStore`; errors through `apiErrorMessage` (`src/utils/apiError`). Chip look: copy `chip(color)` idea from `src/pages/Orders/RefundBox.tsx` (12% tint bg, 0.75rem, 600).
- Gate (rev 2): the button renders only when the wallet-history response has `canRefundToBank === true`. The server decides (super_admin + approver phone configured + kill switch on). **No role, admin id or phone is hard-coded in the FE.** Missing/false/undefined -> button hidden (not disabled), no banner logic for the action. The in-progress banner still renders whenever `refundInProgress` is non-null (even if `canRefundToBank` is false, so everyone who can see the drawer is warned).
- Why OTP (rev 2): Haper has one shared super_admin login, so the logged-in user is not proof of who approved. The owner's phone gets a 6-digit code per refund; the owner checks the refund details, then reads out/enters the code. The screen must make that duty obvious.

---

## 1. User flow
1. Super admin opens a customer's wallet drawer (Users list, wallet icon).
2. If `refundInProgress` is non-null the drawer shows the amber banner (section 9) and the action button is aria-disabled with the reason. Stop.
3. Taps **Refund to bank** (header second row; only present when `canRefundToBank`).
4. Modal opens, loads the customer's online payments from the server (skeleton).
5. Picks one payment (only eligible ones selectable; preselected if exactly one).
6. Types an amount (whole rupees, capped by server-provided max). Picks a reason, note required for "Other".
7. Taps **Review** -> Confirm view: one plain sentence + summary.
8. Taps **Send OTP to ******9591** -> server texts a 6-digit code to the OWNER's phone (rev 2).
9. OTP view: enters/pastes the 6 digits, taps the danger button **Send ₹X to bank** -> single-flight submit with `clientRequestId` + `challengeId` + `otp`.
10. Modal switches to the Result view (it does NOT auto-close). Drawer refetches page 1 behind it.
11. Taps **Done** -> modal closes, focus back to the header button, new rows visible at the top.
Exits: Cancel / Esc / X on form, confirm or OTP view (never while a request is in flight). Errors that can be fixed (cap exceeded, balance changed) return to the form with fields kept. OTP errors stay on the OTP view (section 5A, 6.3). Errors that must not be retried (unknown, in progress) end on a Result view with only **Done**.

---

## 2. Layout

### 2.1 Drawer header entry
Second header row, below title block, existing row untouched:
```
+--------------------------------------------+
| [wallet] Wallet history                [X] |
|          Ravi Kumar • Balance ₹1,252       |
|  [ Refund to bank ]                        |
+--------------------------------------------+
| (!) Refund of ₹1,252 in progress ...       |  <- section 9, only when one is open
```
- Rendered only if `canRefundToBank` (rev 2). `btn('ghost')`, lucide `Landmark` 14px + "Refund to bank". Ghost on purpose: rare, serious, not the drawer's main job. Full width under 360px.
- aria-disabled (stays focusable, click is a no-op) with a visible reason line under it (0.75rem `--text-secondary`) when:
  - balance is ₹0: "Nothing to send - this wallet is empty."
  - `refundInProgress` is non-null: "Wait for the refund in progress to finish."
- While the drawer's first page loads: aria-disabled, no reason text.

### 2.2 Modal
`Modal` from `ui.tsx`, `width={480}`, `dialogLabelledBy="wrb-title"`. Title changes per view: "Refund to bank" / "Check before sending" / result title (section 6).

Component tree:
```
WalletHistoryDrawer                      (existing, edited)
 ├─ RefundToBankButton                   (new, tiny; header row 2)
 ├─ RefundInProgressBanner               (new; under header, section 9)
 ├─ LedgerRow                            (existing markup + new RefundStatusChip)
 │    └─ RefundStatusChip                (new; Pending|Processed|Failed)
 └─ RefundToBankModal                    (new, src/pages/Users/RefundToBankModal.tsx)
     ├─ Modal                            (reused, src/pages/Warehouse/ui.tsx)
     ├─ [view=form]
     │   ├─ InfoNote                     (local; --accent-soft box)
     │   ├─ PaymentPicker                (local; role=radiogroup)
     │   │    └─ PaymentOption x n
     │   ├─ AmountField                  (local; ₹ prefix, numeric)
     │   ├─ ReasonSelect                 (local; native <select>)
     │   ├─ NoteField                    (textarea, 2 rows, maxLength 200)
     │   ├─ FormErrorBanner              (role=alert, server errors that return to form)
     │   └─ Footer: Cancel (ghost) · Review (primary)
     ├─ [view=confirm]
     │   ├─ ConfirmSentence              (tabIndex=-1, focused on arrival)
     │   ├─ SummaryList                  (dl)
     │   ├─ ConfirmErrorBanner           (OTP-send errors)
     │   └─ Footer: Back (ghost) · Send OTP to ******9591 (primary)      (rev 2)
     ├─ [view=otp]                       (rev 2, section 5A)
     │   ├─ OtpHeadline + ApproverReminder
     │   ├─ OtpInput                     (6 digits, one field, autofocus)
     │   ├─ OtpTimerLine + ResendLink
     │   ├─ OtpErrorBanner               (role=alert)
     │   └─ Footer: Back (ghost) · Send ₹X to bank (danger, needs 6 digits)
     └─ [view=result]
         ├─ ResultIcon + ResultTitle + ResultBody
         ├─ RefundIdLine                 (copy button) when id exists
         └─ Footer: Done (primary)  [+ "Check status" for unknown/network]
```
State ownership (one reducer: view / form / submit / result) is arijit-frontend-arch's call. The Modal needs a focus trap and the drawer behind it needs `inert` (section 11).

### 2.3 Form view (480px)
```
Refund to bank                                         [✕]
+--------------------------------------------------------+
| (i) This sends real money back to the customer's card  |
|     or UPI through Razorpay (the company that took the |
|     payment). The same amount leaves Ravi's wallet.    |
+--------------------------------------------------------+
Which payment should the money go back to?
 (•) HP2041 · 12 Nov 2026                    Paid ₹1,500
     Already refunded ₹0 · You can send now ₹1,252
 ( ) HP1987 · 03 Nov 2026                     Paid ₹900
     Already refunded ₹200 · You can send now ₹300
 ( ) HP1850 · 21 Apr 2026       (greyed)      Paid ₹400
     Can't use: older than 180 days
 Show older payments

Amount to send
 [ ₹ 1252          ]  Most you can send: ₹1,252
 Only money this order put into the wallet can go back to its payment.

Reason
 [ Customer asked for money in bank   v ]
Note (optional)
 [                                                    ]
                                        [Cancel] [Review]
```
Type: section labels 0.8rem/600 `--text-primary`; helpers 0.75rem `--text-secondary`; field gap 1rem; option cards padding .65rem .8rem, radius `--radius-md`, border `--border-color`, selected = border `--accent-primary` + bg `--accent-soft`. Amounts right-aligned in the card's top line, `font-variant-numeric: tabular-nums`. Dates `fmtDate` (same util family as the drawer).

---

## 3. Payment picker
- Server provides everything per payment (`GET .../bank-refund/payments`): `paymentId`, `orderDisplayId`, `createdAt`, `paidPaise`, `alreadySentRupees`, `maxRefundRupees`, `ineligibleReason` (null or a CODE). The UI only formats (paise / 100, `₹1,252.30`; whole-rupee elsewhere); **it never computes caps or eligibility.** Note: the paise part of a payment can never go to bank, so "You can send now" is always whole rupees.
- Card line 1: "HP2041 · 12 Nov 2026" left, "Paid ₹1,500.00" right. Line 2: "Already refunded ₹{alreadySentRupees} · You can send now ₹{maxRefundRupees}".
- Ineligible: visible, opacity .55, `aria-disabled`, skipped by arrow keys, line 2 replaced by "Can't use: {reason}". Reason copy by code (unknown code -> "not available"):
  | Code | Copy after "Can't use:" |
  |---|---|
  | TOO_OLD | older than 180 days |
  | COINS_SPENT | the money from this order has already been spent |
  | NOTHING_LEFT | nothing left to send for this order |
  | REFUND_IN_PROGRESS | a refund is already in progress for this customer |
  | FULLY_REFUNDED | already fully refunded |
  | PAYMENT_MISMATCH | this payment doesn't match our records - tell the owner |
- Only TOO_OLD, COINS_SPENT, NOTHING_LEFT appear in the list response today; the other three arrive from the live check at OTP/submit (section 6.3) and are rendered with this same copy by greying the option. Support all six.
- Newest first, show 5, "Show older payments" text button for the rest.
- Radio group: `role="radiogroup"` labelled by the question, roving tabindex, arrows move. Preselect when exactly one eligible. Changing payment clears the amount if it now exceeds the new max (with the helper turning to the error).

## 4. Amount, reason, note
- Whole rupees: strip non-digits on input, `inputMode="numeric"`, font-size >= 16px. Default value = the selected payment's `maxNow` (most common case is "send it all"); the admin can lower it.
- Helper: "Most you can send: ₹{max}" + the one-line cap explanation "Only money this order put into the wallet can go back to its payment." (Example the owner will meet: wallet ₹1,452 = ₹1,252 from a cancelled order + ₹200 referral bonus; only ₹1,252 can go back to that order's UPI.)
- Errors (inline, `aria-invalid`, `--danger` border):
  - blank / 0: "Enter at least ₹1."
  - over max: "You can send at most ₹{max} for this payment."
- Reason (required) native `<select>`, first option placeholder "Choose a reason". Labels (fixed copy, keyed by server `reasonCode`; the server's `reasons[]` supplies `noteRequired`):
  - `CUSTOMER_WANTS_BANK` "Customer wants money in bank"
  - `ORDER_ISSUE` "Problem with the order"
  - `OTHER` "Other (write a note)" -> Note becomes required: "Please add a short note for 'Other'."
- Note: optional (required for `OTHER`), max 200 chars (`maxLength`), counter appears after 150. Label becomes "Note (required)" when `OTHER` is chosen.
- Review disabled until payment + valid amount + reason (+ note when `OTHER`). Visible hint under the footer when disabled: "Choose a payment, amount and reason to continue."

## 5. Confirm view
```
Check before sending                                   [✕]
+--------------------------------------------------------+
| Send ₹1,252 from Ravi Kumar's wallet back to the card/ |
| UPI used for order HP2041. This can't be undone.       |
+--------------------------------------------------------+
 Money usually reaches the customer in 5-7 working days.

 Wallet balance now        ₹1,252
 Wallet balance after      ₹0
 Payment                   HP2041 · 12 Nov 2026 · paid ₹1,500
 Reason                    Customer asked for money in bank
 Note                      Called on 28 Nov
                              [Back]  [Send ₹1,252 to bank]
```
- Sentence box: `--warning-soft` bg, `--warning-border`, 0.95rem/600 `--text-primary`.
- Name fallback when missing: "the customer ending 4821" (last 4 of phone).
- Footer (rev 2): **Back** (ghost) and **Send OTP to ******9591** (primary, not danger: nothing irreversible happens yet). Masked number comes from `approverMasked` in the payments response, then `sentTo` from the OTP response is the truth shown on the next view. Under the sentence add: "A 6-digit code will be sent to the owner's phone. The owner must check these details before giving the code."
- Initial focus on the sentence (`tabIndex=-1`), never a button, so a stray Enter does nothing.
- Pressing Send OTP is single-flight (label "Sending code…", spinner, Back/X/Esc disabled). Server checks everything first (caps, in-progress, live Razorpay payment) with no money written, so OTP-send errors are safe: "Nothing was sent" is true for all of them.

## 5A. OTP view (rev 2)
```
Enter the code from the owner's phone                  [✕]
+--------------------------------------------------------+
| Only share this code if you checked this refund        |
| yourself.                                              |
+--------------------------------------------------------+
 Sending ₹1,252 to the card/UPI of order HP2041.
 Code sent to ******9591 · expires in 4:59

   [ 4 8 1 0 2 7 ]          (one input, 6 digits)
 (error line here)
 Didn't get it?  Resend in 0:29

                          [Back]  [Send ₹1,252 to bank]
```
- Reminder box (`--warning-soft`, `--warning-border`, 0.9rem/600): exact copy "Only share this code if you checked this refund yourself." Always visible, above the input. Subline: "Sending ₹{n} to the card/UPI of order {HP}." so the approver sees what the code approves.
- **OtpInput:** ONE `<input>` (not 6 boxes), `inputMode="numeric"`, `autocomplete="one-time-code"`, `pattern="[0-9]*"`, maxLength 6, font-size >= 20px (no iOS zoom), `letter-spacing: .4em`, `tabular-nums`, centered, `aria-label="6-digit code sent to {sentTo}"`. Strips non-digits on type and on paste (paste of "481 027" or "481-027" -> "481027"); extra digits dropped. Autofocus when the view opens and after a wrong-code error (input cleared). One field keeps paste, SMS autofill and screen readers simple.
- **Timer line:** "Code sent to {sentTo} · expires in m:ss" counts down from `expiresInSec` (300 -> 4:59). Updates visually each second but is NOT a live region (announce only at 1:00 left and at 0:00: "Code expired" `role="status"`). At 0:00 the line becomes "Code expired" in `--danger` text + icon, input disabled, and the danger button disabled; the **Resend** link becomes the primary way out (see 410 copy).
- **Resend:** text-button link under the input. Disabled until `resendAfterSec` (30) elapses: "Resend in 0:29" (`aria-disabled`, not a live region); then "Resend code". Click -> `POST .../otp` again with the same fields; on 200 the view replaces `challengeId`, clears the input, resets both timers from the new response, announces "New code sent" (`role="status"`). The old code stops working.
- **Danger button** "Send ₹1,252 to bank": `btn('danger')`, **aria-disabled/disabled until exactly 6 digits and code not expired**. Visible hint when disabled: "Enter the 6-digit code to continue." Enter in the input with 6 digits = submit (the only place Enter submits money; it is deliberate here because the code itself is the confirmation).
- **Back** returns to Confirm and DISCARDS the challenge in the UI (server one expires on its own); coming forward again requests a fresh code (30 s resend gap applies: show section 6.3 "wait" copy if hit). Editing payment/amount/reason also regenerates `clientRequestId`.
- Submit sends `{paymentId, amount, reasonCode, note?, clientRequestId, challengeId, otp}`. The code is consumed once the server accepts it; any 4xx after that needs a NEW code (so those errors send the admin back to Review with the next click producing a new OTP).
- Never log, persist or echo the typed code (no sessionStorage, no toasts, no error text containing it).
- No typed-amount confirmation: review screen + OTP from the owner's phone + named amount is proportionate.

## 6. Submit and results
Submit (from the OTP view):
- Idempotency key = `clientRequestId`: uuid created when the modal opens, reused on every retry of the same submission (the server replays the original result with `replayed:true` even though the OTP is already used, so a lost-connection retry with the same key is safe); regenerated only if the admin goes Back and changes payment/amount/reason.
- Single-flight: on click disable Back, Send, Resend, the input, X, Esc. Button label "Sending…" + 14px spinner. Under the button after 3 s: "Waiting for Razorpay. Don't close this window." (`aria-live="polite"`).
- No optimistic update. After every outcome (any HTTP result, including errors) call the drawer's `fetchPage(1)` so the balance, ledger and in-progress banner are server truth.

### 6.1 Result views (modal title / icon / body / buttons)
| Outcome (server) | Title | Icon colour | Body copy | Buttons |
|---|---|---|---|---|
| Accepted, status pending | "Refund sent" | `--success` check | "₹1,252 is on its way to the card/UPI used for order HP2041. It arrives in 5-7 working days. ₹1,252 has been taken out of Ravi's wallet." | Done |
| Accepted, status processed | "Refund done" | `--success` check | "The bank has sent ₹1,252 to the card/UPI used for order HP2041. ₹1,252 has been taken out of Ravi's wallet." | Done |
| Failed (Razorpay refused, wallet re-credited) | "Refund didn't go through" | `--danger` x-circle | "Razorpay couldn't send this refund, so ₹1,252 is back in Ravi's wallet. Nothing left Haper. Reason from Razorpay: {plainReason}." | Done |
| Unknown / timeout | "Waiting for Razorpay" | `--warning-text` clock | "Razorpay didn't answer in time. We'll confirm automatically - don't try again. ₹1,252 stays out of the wallet until then; if the refund didn't happen, it comes back by itself." | Done |
| 409 REFUND_IN_PROGRESS | "A refund is already in progress" | `--warning-text` clock | "Another refund for this customer is still being processed. Wait for it to finish before sending a new one." | Done |

Refund id line (pending / processed / failed when an id exists), under the body:
"Refund id (Razorpay's reference): rfnd_Ab12Cd34Ef56Gh  [Copy]". Copy button label "Copy", becomes "Copied" for 1.5 s (`aria-live`). Mono 0.8rem, `word-break: break-all`.

Also a toast on close for success outcomes only: "₹1,252 sent to bank for Ravi Kumar." (the result view is the primary feedback; toast is a backup once the modal is gone).

### 6.2 Status-driven outcomes (response 201 / 200 replayed)
Map `record.status` exactly as the table in 6.1 (SENT -> "Refund sent", PROCESSED -> "Refund done", FAILED -> "didn't go through" using `failureMessage` as the plain reason, UNKNOWN -> "Waiting for Razorpay"). A `replayed:true` response shows the same view (no extra copy). Show `record.refundId` when present. Server `failureMessage` values are already plain English (e.g. "Haper's Razorpay balance is too low"); render verbatim, omit the sentence if absent.

### 6.3 Errors by code (rev 2; `{msg, code}` from the server, copy below is what the FE shows, never the raw `msg`)
Where "stay" = stay on the current view with a `role="alert"` banner; "form" = back to form, fields kept, payments refetched; "end" = result-style view, only **Done**.

| Code (HTTP) | Raised at | Exact copy | Where / next |
|---|---|---|---|
| OTP_INVALID (401, `attemptsLeft` n) | submit | "Wrong code. {n} tries left." (n=1: "Wrong code. 1 try left."; n=0: "Wrong code. No tries left. Send a new code.") | stay on OTP view; input cleared + refocused |
| OTP_INVALID (403) | submit | "This code can't be used. Send a new code." | stay; Resend emphasised |
| OTP_BINDING_MISMATCH (409) | submit | "The refund details changed after the code was sent. Start again." | button **Start again** -> form, fields kept, new `clientRequestId`; code is dead |
| OTP_EXPIRED (410) | submit | "This code has expired. Send a new one." | stay; input disabled; **Send new code** = Resend (ignores the 30 s gap only if the server allows) |
| OTP_LOCKED (429) | submit | "Too many wrong tries. Send a new code." | stay; input disabled until a new code is sent |
| OTP_RESEND_TOO_SOON (429, `retryAfterSec`) | send OTP / resend | "Please wait {m:ss} before asking for another code." | stay; resend countdown set to `retryAfterSec` |
| OTP_CAP_REACHED (429) | send OTP / resend | "Today's limit for codes has been reached. Try again tomorrow." | stay; Send OTP / Resend aria-disabled; Back and X still work |
| OTP_SEND_FAILED (502) | send OTP / resend | "The code SMS didn't go. Try again." | stay on Confirm (or OTP view); button re-enabled |
| RAZORPAY_UNAVAILABLE (502) | send OTP / submit | "Razorpay isn't answering. Nothing was sent. Try again in a minute." | stay; button re-enabled. (Server writes nothing in this case.) |
| OTP_STORE_UNAVAILABLE, APPROVER_NOT_CONFIGURED, OTP_NOT_CONFIGURED, FEATURE_DISABLED, INDEXES_MISSING (503) | send OTP / submit | "Refunds to bank are switched off right now. Contact the owner." | end view, title "Refunds are switched off", Done. Same copy for all five: the admin cannot fix any of them |
| REFUND_IN_PROGRESS (409) | send OTP / submit | see 6.1 row | end view; drawer refetch shows the banner |
| CLIENT_REQUEST_CONFLICT (409) | submit | "This request was already used for a different refund. Close this window and start again." | end view, Done. Nothing sent |
| INSUFFICIENT_BALANCE (422) | send OTP / submit | "{name}'s wallet now has less than ₹{amount} (it changed since you opened this). Lower the amount and review again." | form; wallet balance refetched |
| EXCEEDS_REFUNDABLE (422) | send OTP / submit | "Razorpay will refund at most ₹{max} on this payment now. Lower the amount and review again." | form; payments refetched |
| EXCEEDS_ORDER_WALLET_CREDIT (422) | send OTP / submit | "Only ₹{max} from this order's money can go back to its payment. Lower the amount and review again." | form |
| COINS_SPENT (422) | send OTP / submit | "The money this order put into the wallet has already been spent, so it can't go back to the payment." | form; option greys out |
| AMOUNT_OVER_LIMIT (422) | send OTP / submit | "One refund can be at most ₹{perRefundMax}. Lower the amount and review again." | form (`perRefundMax` from payments response) |
| DAILY_CAP_REACHED (422) | send OTP / submit | "The daily refund limit has been reached. Try again tomorrow, or send less (₹{dailyRemaining} left today)." | form; omit the bracket if `dailyRemaining` is 0 |
| PAYMENT_TOO_OLD (422) | send OTP / submit | "This payment is older than 180 days, so Razorpay can't refund it." | form; option greys out (TOO_OLD) |
| NOTE_REQUIRED, VALIDATION (400) | send OTP / submit | "Please check the amount, reason and note, then review again." | form |
| USER_NOT_FOUND, PAYMENT_NOT_FOUND (404) | any | "We can't find that payment any more. Pick another payment." | form; payments refetched |
| NOT_REFUND_APPROVER (403) | any | "You're not allowed to send refunds to bank. Nothing was sent." Title "You can't do this" | end view, Done; also hide the header button for the session until the next drawer load |
| (route limiter, 429 without code) | any | "Too many refund attempts this hour. Try again later." | stay |
| Network error (no response) on send OTP | send OTP | "We couldn't reach the server. No code was sent. Try again." | stay |
| Network error (no response) on SUBMIT | submit | "We lost connection and don't know if the refund was sent. Check the wallet history before trying again." | stay on OTP view; **Check wallet history** (primary): refetch page 1; if a refund row / `refundInProgress` appears -> matching result view; else "No refund was made. You can send it again." and enable **Send again** (same `clientRequestId`, same code; replay-safe) |
| Other 5xx / unknown | submit | `apiErrorMessage(err, "The refund couldn't be completed. Check the wallet history before trying again.")` | stay; Back / Send again (same key) |

Rules:
- "Nothing was sent" only when the server says so explicitly (4xx and the OTP/gateway-lookup 502s above). Never on submit timeout, network loss or unknown 5xx.
- After ANY submit 4xx the code is spent (server consumes it first). Returning to form/OTP means a new Send OTP is needed; the OTP view clears its state.
- Unknown `code` with a 4xx: generic copy "The refund couldn't be started. Nothing was sent." and form view.
- Error text is written by the FE from the code; server `msg` is logged to console in dev only, never shown (it may contain amounts or ids not meant for the screen).

---

## 7. States table (whole feature)
| State | What the admin sees |
|---|---|
| Drawer loading | existing "Loading..."; button aria-disabled, no reason |
| Balance ₹0 | button aria-disabled + "Nothing to send - this wallet is empty." |
| Refund in progress | amber banner (section 9) + button aria-disabled + "Wait for the refund in progress to finish." |
| Not allowed (`canRefundToBank` false/absent) | no button, no modal. Drawer unchanged |
| Sending OTP | Confirm footer "Sending code…", all controls disabled |
| OTP view idle | reminder + input focused, danger button disabled until 6 digits |
| OTP view expired / locked | input disabled, timer line "Code expired", Resend primary, danger disabled |
| OTP view resend cooling down | "Resend in 0:29" aria-disabled |
| OTP daily SMS cap | Send OTP / Resend aria-disabled + "Today's limit for codes has been reached. Try again tomorrow." |
| Feature off (503) | end view "Refunds to bank are switched off right now. Contact the owner." |
| Payments loading | 2 skeleton option cards (static under reduced motion), fields disabled, sr-only "Loading online payments…" |
| Payments error | banner "Couldn't load this customer's payments. Try again." + Try again; Review disabled |
| Empty (no eligible payment) | picker replaced by: "No payment can take this money back. Refunds go only to card or UPI payments from the last 180 days whose order put money in this wallet. Wallet-only and cash orders can't be refunded to bank." Only **Close** |
| Form invalid / disabled | Review disabled + visible hint (section 4) |
| Sending | all controls disabled, "Sending…", 3 s hint |
| Result: sent/processed/failed/unknown/409/403 | section 6.1 / 6.2 |
| Fixable and OTP errors | section 6.3 |

---

## 8. Ledger rows afterwards
Debit row (one per refund):
- Label "Refunded to bank account", red `ArrowUpCircle`, "-₹1,252".
- Sublabel "To card/UPI of order HP2041 · rfnd_Ab12Cd34Ef56Gh" (before the id exists: "To card/UPI of order HP2041").
- **RefundStatusChip** right under the label, inline with it on wide widths:
  | Status | Chip text | Colour | Extra line |
  |---|---|---|---|
  | pending / unknown | "Pending" + clock 12px | `--warning-text` on `--warning-soft` | "Reaches the customer in 5-7 working days." (unknown: "Waiting for Razorpay to confirm.") |
  | processed | "Processed" + check | `--success` 12% tint | none |
  | failed | "Failed" + x | `--danger` 12% tint | "Money returned to wallet - see the row above." |
  Chip text always says the status in words (never colour alone); `aria-label="Refund status: Pending"`.
- Data needed: `meta.refundStatus` on the debit row, updated by the backend (webhook/auto-check). No status field = no chip (old rows unaffected).

Re-credit row on failure (separate, newer row, sits above the debit):
- Label "Refund to bank failed - money returned to wallet", green `ArrowDownCircle`, "+₹1,252". Sublabel "Order HP2041 · rfnd_Ab12Cd34Ef56Gh".
- Must render as a credit: see the `isCredit` gotcha in section 0.

Fresh rows after a result: 1.5 s `--accent-soft` background fade on new rows (none under reduced motion). Rows never steal focus.

## 9. In-progress banner (stops retries)
Shown at the top of the drawer scroll body (above the ledger, below the header) whenever the server says a refund is pending/unknown for this customer:
```
+--------------------------------------------------+
| (clock) Refund of ₹1,252 in progress             |
| Sent 28 Nov, 3:42 PM to the card/UPI of HP2041.  |
| It usually arrives in 5-7 working days.          |
| Don't send it again.                             |
+--------------------------------------------------+
```
- `--warning-soft` bg, `--warning-border` 1px, radius `--radius-md`, padding .75rem; title 0.85rem/700 `--warning-text`, body 0.8rem `--text-primary`. `role="status"`.
- Unknown variant body: "Razorpay hasn't confirmed this yet. We'll check automatically. Don't send it again."
- Not dismissible. Disappears on next load after processed/failed.
- Data (rev 2): wallet-history `refundInProgress: {amount, status, createdAt, refundId?, orderDisplayId?} | null`. Banner reads `amount`, `status` (PENDING/SENT/UNKNOWN), `createdAt` (formatted `fmtDateTime`); if `orderDisplayId` is present add "to the card/UPI of {HP}", else drop that phrase; `refundId` (when present) shown as mono line "Refund id: rfnd_…". Status copy: PENDING/SENT use the body above; UNKNOWN uses the unknown variant. Nullable/absent = no banner.
- Optional freshness: refetch page 1 when the drawer regains focus/visibility, no polling.

---

## 10. Interaction details
- Every control gets `:focus-visible` 2px `--accent-primary` outline, offset 2px (scoped `<style>` block, project convention for inline-style screens).
- View switches: 120 ms opacity cross-fade, none under reduced motion. Spinner is the only loop; under reduced motion show static "Sending…".
- Enter in the amount field = Review (if valid), never Send.
- Destructive confirm pattern = separate Confirm view with amount-named danger button (no ConfirmDialog, see section 0).

## 11. Accessibility
- Modal: role=dialog, aria-modal, `aria-labelledby="wrb-title"`; focus moves in on open. `ui.tsx` Modal does not trap focus: add a Tab/Shift+Tab trap (local, or in the shared Modal - open question 4). Set `inert` on the drawer panel while the modal is open. Esc closes except while sending. On close focus returns to "Refund to bank".
- Tab order (form): X, payment radio group (one stop), amount, reason, note, Cancel, Review. Confirm: sentence (focused), X, Back, Send OTP. OTP view: title/reminder (focused on first arrival only), OTP input (autofocus after reminder is announced), Resend, X, Back, Send ₹X to bank. After a wrong code, focus returns to the input and the banner is `role="alert"`. Result: title (focused, `tabIndex=-1`), Copy, Done.
- Radio accessible name: "Order HP2041, 12 November 2026, paid 1,500 rupees, you can send 1,252 rupees now"; ineligible adds ", can't use: older than 180 days".
- Field labels visible with `htmlFor`; helpers/errors via `aria-describedby`; errors `aria-invalid`.
- OTP: input has visible label text ("6-digit code") plus the `aria-label`; error line linked via `aria-describedby`; the countdown is not announced every second (only at 1:00 and expiry); "New code sent" and "Code expired" are `role="status"`. Numeric keyboard on mobile; paste works; no auto-submit on 6th digit (the admin presses the button on purpose).
- Live regions: form/confirm banners `role="alert"`; result title announced by focus move; in-progress banner `role="status"`; Copy feedback polite.
- Contrast: chips and banner use `--warning-text` / `--success` / `--danger` with words + icon; recheck `--danger` and `--warning-text` small text in light theme (>= 4.5:1), fallback to 0.85rem/600.
- Touch targets: radio cards, buttons, Copy >= 44px tall on narrow widths. aria-disabled header button stays focusable so its reason is reachable.

## 12. Narrow widths
- <= 480px: modal full width minus 1rem; footer buttons stack full width, primary/danger on top; payment card amounts wrap to their own line; summary `dl` stacks label over value.
- Drawer is 100vw under 440px; header button full width; banner full width.
- 320px: refund id breaks anywhere; inputs 16px font (no iOS zoom).

## 13. Copy index
- Button: "Refund to bank". Reasons: "Nothing to send - this wallet is empty." / "Wait for the refund in progress to finish."
- Info note: "This sends real money back to the customer's card or UPI through Razorpay (the company that took the payment). The same amount leaves {firstName}'s wallet."
- Labels: "Which payment should the money go back to?" / "Amount to send" / "Reason" / "Note (optional)"
- Card: "Already refunded ₹{a} · You can send now ₹{max}" / "Can't use: {reason}" / "Show older payments"
- Amount helper: "Most you can send: ₹{max}" + "Only money this order put into the wallet can go back to its payment."
- Confirm: "Send ₹{n} from {name}'s wallet back to the card/UPI used for order {HP}. This can't be undone." + "Money usually reaches the customer in 5-7 working days."
- Buttons: "Cancel", "Review", "Back", "Send ₹{n} to bank", "Sending…", "Done", "Copy"/"Copied", "Check wallet history", "Send again", "Try again", "Close".
- OTP (rev 2): "Send OTP to {sentTo}" / "Only share this code if you checked this refund yourself." / "Code sent to {sentTo} · expires in {m:ss}" / "Resend in {m:ss}" / "Resend code" / "Enter the 6-digit code to continue." / "New code sent" / "Code expired" / "Start again" / "Send new code".
- Reasons: "Customer wants money in bank", "Problem with the order", "Other (write a note)".
- Results/errors: sections 6.1-6.3. Ledger: section 8. Banner: section 9.

## 14. Open design questions
0. (rev 2) Cap/ineligible names: the briefing listed EXCEEDS_WALLET, ORDER_CAP, PER_REFUND_MAX and ineligible REFUND_IN_PROGRESS, FULLY_REFUNDED, PAYMENT_MISMATCH; plan section 3 uses INSUFFICIENT_BALANCE, EXCEEDS_ORDER_WALLET_CREDIT, AMOUNT_OVER_LIMIT, and list-time ineligible only TOO_OLD/COINS_SPENT/NOTHING_LEFT (plus PAYMENT_TOO_OLD, EXCEEDS_REFUNDABLE, DAILY_CAP_REACHED). Spec maps the PLAN names and also supports the briefed ones as aliases (EXCEEDS_WALLET=INSUFFICIENT_BALANCE, ORDER_CAP=EXCEEDS_ORDER_WALLET_CREDIT, PER_REFUND_MAX=AMOUNT_OVER_LIMIT). Backend to confirm the final strings.
0b. (rev 2) Plan reason labels differ from the owner-approved ones here ("Customer asked for money in bank" / "Order cancelled / problem with order"); spec hard-codes the briefed labels keyed by code and uses the server only for `noteRequired`. Tell backend to align `reasons[].label`, or drop the labels from the response.
0c. (rev 2) `refundInProgress` in the plan has `orderDisplayId` but not `refundId`; the briefing has `refundId?` but not `orderDisplayId`. Spec treats both as optional.
0d. (rev 2) Should the OTP view reveal who is expected to read out the code ("the owner") by name? Spec says "the owner's phone" generically.
1. Unknown/timeout: does the wallet stay debited until settled (spec assumes yes, with banner + "comes back by itself" copy)? Backend must confirm, or the copy changes.
2. Failure reason from Razorpay: will the server map it to plain English (e.g. "the customer's bank account is closed"), or should the UI hide it? Spec assumes a server-mapped `plainReason`, omitted when absent.
3. `isCredit` change: backend writes the re-credit as type 6, or the drawer honours `crDr`? (Needed either way, else the green row shows red.)
4. Focus trap in shared `ui.tsx` Modal (benefits all warehouse modals) vs local only.
5. Reason list: owner to approve the 4 options; should reason be stored as a code + label for reports?
6. Should a Processed/Failed change notify the admin (e.g. in-app), or is the chip + banner enough? Spec assumes the latter.
