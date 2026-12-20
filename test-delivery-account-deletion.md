# Delivery app: delete my account (in-app)

Account tab, "Workspace" card, "Delete my account". The app checks blockers
(`GET /delivery/profile/delete-account/preview`), asks for the current password, then
`POST /delivery/profile/delete-account` and logs out. Replaces the old email-draft version.

Needs: delivery app build from dev (versionCode 3) AND the backend with these endpoints deployed to dev.
Use a throwaway rider. A manager cancels the request from admin within 7 days.

Entry and dialog:
1. ✅ "Delete my account" shows under "Log out". Tapping it shows a spinner, then the dialog.
2. ✅ No blockers: 15-day / 7-day / retained-records text, password field, optional reason. "Delete" is disabled until a password is typed.
3. ✅ Unpaid incentives: the amount shows as a warning; Delete still works.
4. ✅ Active order (assigned, processing or out for delivery): "Finish or hand back your N active orders first", no password field. "Check again" re-checks.
5. ✅ COD cash not handed over: "Hand over ₹X to your store first". Both blockers show together if both apply.
6. ✅ "Cancel", back gesture or tap outside closes it (not while "Delete" is in progress). Reopening shows an empty password.
6b. ✅ On a slow network, close the dialog while it is still checking and reopen it at once: it keeps loading, then shows the result. No "Something went wrong" flash.

Confirm:
7. ✅ Wrong password: "Incorrect password.", dialog stays, rider stays logged in.
8. ✅ After 5 wrong tries in 15 min: "Too many attempts. Try again ...".
9. ✅ Order assigned after the dialog opened: active-orders message, nothing deleted.
10. ✅ Correct password: login screen with "Deletion requested" dialog (15 days, cancel via store manager within 7). No pushes arrive afterwards. Restarting the app stays logged out.
11. ✅ Log in again with the same rider: "Your account deletion is in progress. Contact your store manager to cancel."
12. ✅ Manager cancels in admin: rider can log in again and gets pushes.

Failure and device cases:
13. ✅ Airplane mode: full-screen no-internet overlay; after reconnecting, a failed check shows an error with "Check again".
14. ✅ Backend without the endpoints (404): "Couldn't submit. Email support@haper.in to delete your account."
15. ✅ Rotate during the dialog: it stays open (password is cleared on purpose). Largest font size: text scrolls, buttons reachable.
16. ✅ TalkBack reads the fields, buttons, progress and error messages.
17. ✅ Run 2, 7, 10 and 11 on an Android 7 (API 24) device and on a release (minified) build.

Privacy policy link:
17b. ✅ "Privacy policy" shows under "Delete my account" and at the bottom of the login card; both open https://haper.in/privacy-delivery-partner in the browser, showing the delivery partner policy (not the customer one or a blank page). Back returns to the app, still on the same screen. With no browser (disabled/removed) a "No browser found" message with the URL shows and the app does not crash. Fail on any other result.

Customer OTP row:
18. ✅ Open any out-for-delivery order: "Customer OTP: Ask on handoff" shows, and marking delivered still asks for the code. Other statuses do not show the row.

Fail if:
- ❌ The app logs out on a wrong password, a blocker or a network error.
- ❌ The password shows in release-build logcat or survives closing the dialog.
- ❌ A rider with active orders or unpaid cash can delete.

Unit tests: `./gradlew testDebugUnitTest --tests '*AccountDeletionTest*'`.

## Backend and admin API (dev: `dapi.haper.in`, `damin.haper.in`)

Needs: haper-backend from dev deployed to dev (delivery, admin, user and cron services). Use throwaway riders.

Rider API:
19. ✅ `GET /delivery/profile/delete-account/preview` returns `activeOrders`, `cashOutstanding`, `pendingIncentives`, `canProceed`, `windowDays: 7`, `erasureSlaDays: 15`. Nothing changes on the rider.
20. ✅ `POST /delivery/profile/delete-account` with a wrong password: 400 `INVALID_PASSWORD`. The 6th try within 15 min: 429 `RATE_LIMITED` (even with the right password).
20b. ✅ The 5 tries are shared with `PATCH /delivery/profile/password`: e.g. 3 wrong on delete + 2 wrong on change-password, then the 6th on either gets 429 (change-password: "Too many incorrect password attempts. Try again in 15 minutes."). A correct password resets the count. 8 wrong tries sent at once: only 5 get 400, 3 get 429.
21. ✅ Active order: 400 `ACTIVE_ORDERS`. COD cash not handed over: 400 `CASH_OUTSTANDING`. Unpaid incentives alone do not block.
22. ✅ Success: 200 with `deletionRequestedAt`, `erasureBy` (+7 days), `erasureDeadline` (+15 days). The same token now gets 401; a token from another device gets 403 within 60 s; login and refresh get 403 with `code: "DELETION_PENDING"`.
23. ✅ A rider an admin marked as left still gets the old 403 with no `code`.
23b. ✅ Push tokens are cleared only once the request really stands: if an order lands mid-request (409 `ACTIVE_ORDERS`), the rider keeps their tokens and still gets pushes.
23c. ✅ Request deletion, manager cancels: every token issued before the cancel (any device, access or refresh) gets 401 "Session expired. Please login again."; a fresh login works and keeps working. Riders who never requested deletion are not affected.
23d. ✅ Rider changes their photo in the app: the old photo is deleted from S3 (if that delete fails it is retried nightly). A photo that is not under `uploads/delivery-avatars/` is never deleted.

Admin API (and the admin rider list):
24. ✅ `GET /admin/d-boy` shows `deletionRequestedAt`, `anonymisedAt`, and for pending riders `erasureBy` / `erasureDeadline`. `?deletion=pending` and `?deletion=done` filter.
25. ✅ `POST /admin/d-boy/:id/request-deletion` (needs `delivery_boys.delete`) works for an active or already-left rider, with the same blockers. A second call: 409 `ALREADY_REQUESTED`.
26. ✅ `POST /admin/d-boy/:id/cancel-deletion` (needs `delivery_boys.edit`; support cannot) inside 7 days restores the previous status. After 7 days: 410 `WINDOW_EXPIRED`. After erasure: 409 `ALREADY_ANONYMISED`. A rider of another store: 404.
27. ✅ Editing a pending rider's status: 409 (use Cancel deletion). Editing an erased rider at all: 409.
27b. ✅ Create/edit with phone or username starting `deleted-`, or an email ending `@deleted.invalid` (any case, leading spaces too): 403. `undeleted-ravi` is fine.
27c. ✅ Create/edit with `avatar` set to a URL in the body: 403. `avatar: ""` / `null` clears the photo (old one deleted from S3). A new photo comes only as the `images` upload; the replaced photo is deleted from S3 (retried nightly on failure). The admin modal's normal edit (no `avatar` field) still saves.
27d. ✅ Order Activity (order modal and the Order Activity page) shows the rider's current name on rider rows (was their email), and "Deleted rider" once erased.
28. ✅ Assigning or reassigning an order to a pending rider is refused ("left the company").

Nightly purge (cron, 02:10 IST):
29. ✅ A request older than 7 days is erased: name "Deleted rider", phone/username `deleted-<id>`, email `deleted-<id>@deleted.invalid`, photo removed from S3, old password no longer works.
29b. ✅ Their order audit rows keep the action, order and `metadata.riderId`, but `actor.email`, `actor.ip`, `actor.userAgent` become null and `metadata.riderName` is gone. Other riders' and admins' rows are untouched. If this step fails it is retried the next night (rider's `auditErasedAt` stays null until it succeeds).
29c. ✅ A photo URL that is not in our bucket under `uploads/delivery-avatars/` is cleared from the record and logged, never deleted.
29d. ✅ A rider past 7 days who still has an active order or COD cash (should not happen) is skipped and the alert mail lists `rider.erasure_blocked` with the rider id; they are erased the night after it is resolved.
30. ✅ The same phone, email and username can create a new rider.
31. ✅ Old orders show "Deleted rider" with no phone to the customer and in admin; cash, incentive and rating totals are unchanged.
32. ✅ A cancelled request or a plain admin-left rider is never erased.
33. ✅ If anything is still not erased 12 days after the request (record, audit rows or a photo), the daily alert mail lists `rider.erasure_overdue`.

Rider order privacy:
34. ✅ No rider order response (list, detail, accept, reject, mark-status) contains `deliveryOtp`. The customer order detail still does, and closing with the customer's code still works.

Fail if:
- ❌ Any rider order response contains `deliveryOtp`.
- ❌ A pending deletion can be cancelled from another store, by support, or after 7 days.
- ❌ An erased rider's real phone, email or name shows anywhere (admin list, orders, audit log, Order Activity).
- ❌ New rider audit rows contain the rider's email or name.
- ❌ Any S3 object outside `uploads/delivery-avatars/` is deleted by the purge or by a photo change.

Backend tests: `cd packages/delivery && NODE_ENV=test npx jest __tests__/delete-account.test.js`, `cd packages/cron && NODE_ENV=test npx jest __tests__/rider-account-purge.test.js`, `cd packages/admin && NODE_ENV=test npx jest __tests__/delivery-boy-deletion.test.js __tests__/s3-delete-ownership.test.js`, `cd packages/delivery && NODE_ENV=test npx jest __tests__/order.test.js`, `cd packages/user && NODE_ENV=test npx jest __tests__/order-rider-privacy.test.js`.
