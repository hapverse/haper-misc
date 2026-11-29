# Admin: wallet history labels

Users page → wallet icon on a user → Wallet history drawer.

- ✅ An entry with a saved title shows that title (e.g. "Order Placement", "Refund reversed", "Refund credited to wallet", "Refunded to bank account") — the same text the customer sees in the app.
- ✅ Entries tied to an order show "Order HP…" (the order number), not the long internal id; refund credits keep the " — <reason>" suffix.
- ✅ A manual bank refund shows "Refunded to bank account" with "Wallet balance refunded to the original payment method via Razorpay", plus the refund id in brackets once it is recorded.
- ✅ Entries without a saved title look as before: "Referral bonus", "Wallet redeemed", "Refund credited".
- ✅ Credits stay green with +, debits red with −; the balance at the top is unchanged.
- ❌ No entry ever shows "undefined" or "null".

Needs: haper-admin commit "fix(users): show saved title in wallet history" on dev, then an admin deploy.

## Refund to bank rows, banner and button

Full walkthrough: `test-wallet-refund-to-bank.md`. What to check in this drawer:

- ✅ **Refunded to bank account**: red row, minus sign, with a status chip right under the label: **Pending** (amber clock, "Reaches the customer in 5-7 working days."; while waiting on Razorpay: "Waiting for Razorpay to confirm."), **Processed** (green tick), **Failed** (red cross, "Money returned to wallet - see the row above.").
- ✅ **Refund to bank failed — money returned to wallet**: separate green row with a plus sign, newer than (above) the red row. The credit shows green, not red.
- ✅ Amber banner "Refund of Rs N in progress" shows while a refund is open (Pending / waiting on Razorpay), with the time, order number and refund id. Gone once Processed or Failed.
- ✅ While the banner shows, the **Refund to bank** button is disabled with "Wait for the refund in progress to finish."
- ✅ The **Refund to bank** button shows only for the shared super admin. Store admin / manager / support see the drawer without it (not greyed, absent). It is also absent when the switch `WALLET_BANK_REFUND_ENABLED` is off.
- ✅ Old rows (no refund status) show no chip. Other rows unchanged.
- ❌ No row or banner shows "undefined" or "null".

Needs: backend (admin, user, cron) first, then the admin FE deploy.
