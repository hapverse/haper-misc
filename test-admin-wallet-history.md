# Admin: wallet history labels

Users page → wallet icon on a user → Wallet history drawer.

- ✅ An entry with a saved title shows that title (e.g. "Order Placement", "Refund reversed", "Refund credited to wallet", "Refunded to bank account") — the same text the customer sees in the app.
- ✅ Entries tied to an order show "Order HP…" (the order number), not the long internal id; refund credits keep the " — <reason>" suffix.
- ✅ A manual bank refund shows "Refunded to bank account" with "Wallet balance refunded to the original payment method via Razorpay", plus the refund id in brackets once it is recorded.
- ✅ Entries without a saved title look as before: "Referral bonus", "Wallet redeemed", "Refund credited".
- ✅ Credits stay green with +, debits red with −; the balance at the top is unchanged.
- ❌ No entry ever shows "undefined" or "null".

Needs: haper-admin commit "fix(users): show saved title in wallet history" on dev, then an admin deploy.
