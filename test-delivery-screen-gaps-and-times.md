# Delivery app: header gap and order times

Needs: delivery app build from dev with versionCode 4. No backend deploy.
The server sends times in UTC (world time). Example: an order assigned at 3:44 PM in India
arrives as 10:14 AM UTC and must show as 3:44 PM.

Spacing:
1. ✅ Home, Orders, Account, order detail: the header sits just below the status bar. ❌ A large blank band above it.
2. ✅ The bottom menu sits just above the gesture bar / 3-button bar, with no extra empty strip below it. Check both navigation styles.
3. ✅ Sign-in screen: top card starts below the status bar; with the keyboard open you can still scroll to "Sign in".
4. ✅ Rotate to sideways: back button, refresh and bottom menu are not hidden under system bars.
5. ✅ Order detail, progress card: "Processing" stays on one line and the four dots are level. Also check at the largest font size.

Times (phone set to India time):
6. ✅ Order card, detail header and "Assigned" row show the same clock time the admin panel shows. ❌ 5 hours 30 minutes earlier.
7. ✅ Account, incentives: delivery and "Paid on" times are India time.
8. ✅ An order assigned at 12:30 AM shows today's date, not yesterday's.
9. ✅ "Time active" and the incentive countdown match the time since assignment (unchanged by this fix).
10. ✅ Change the phone time zone, reopen the app: displayed times follow the phone.
11. ✅ Run 1, 2 and 6 once on an Android 7 (API 24) phone too.
