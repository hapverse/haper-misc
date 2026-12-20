# Plan: rider self-service account deletion (Haper Delivery app)

Status: DRAFT, awaiting user approval. Plan only, no code written.
Repos: haper-backend (dev), haper-delivery (dev, versionCode 3), haper-admin (dev), haper-misc, Builds/Delivery privacy draft.

---

## 1. Goal

A delivery rider can ask, from inside the Haper Delivery app, for their account to be deleted. They confirm with their password. They are signed out straight away and can no longer be assigned orders. Within 15 days the backend wipes their personal details (name, phone, email, username, password, photo, device tokens). The rider record itself stays, with the personal fields blanked, so past orders, cash settlements, incentives and ratings still add up for accounting.

Plain example: rider Ravi (username `ravi01`) taps "Delete my account" on 1 Dec and enters his password. He is logged out. Old orders in admin now show "Ravi (deletion requested)". On 8 Dec the nightly job runs. From then on those orders show "Deleted rider". `ravi01`, his phone and his email are free again, and the ₹4,200 of COD he handed over is still in the cash ledger.

### Acceptance criteria
- [ ] Account tab, "Delete my account", then the confirm dialog with a password field and "Delete". The app calls the API; it no longer opens an email draft.
- [ ] A wrong password shows "Incorrect password". After 5 wrong tries in 15 min the API returns 429.
- [ ] If the rider has an order in ASSIGNED / PROCESSING / OUT_FOR_DELIVERY, the API refuses with `ACTIVE_ORDERS` and the app says "Finish or hand back your N active orders first".
- [ ] If the rider still holds COD cash (outstanding > 0), the API refuses with `CASH_OUTSTANDING` and the app shows "Hand over ₹X to your store first".
- [ ] On success the rider is logged out. Their current token, their refresh token and any token on another device stop working within 60 s (status cache). Login with the old password returns 403 "deletion requested".
- [ ] The rider gets no push notifications after deletion (fcmTokens cleared).
- [ ] Admin cannot assign or reassign orders to them (same guard as LEFT).
- [ ] Admin rider list shows the rider as "Deletion requested · data erased on <date>". During the cancel window a manager can press "Cancel deletion", and the rider can log in again.
- [ ] After the window the nightly job anonymises the rider. Name becomes "Deleted rider". Phone, email and username become unique placeholders. The password becomes unusable, the avatar is removed from S3 and tokens are cleared. Erasure finishes no later than 15 days after the request.
- [ ] After anonymisation, past orders, cash reconciliation, incentive and rating reports still load with the same totals, and the rider shows as "Deleted rider".
- [ ] The same phone, email or username can be used for a new rider account afterwards.
- [ ] Customers looking at an old order see "Deleted rider" and no phone number.
- [ ] Old app builds (versionCode 2) keep working: they still open the email draft, and nothing else changes.

---

## 2. Current state

- **Rider model** `packages/shared/models/delivery-boys.schema.js`: `name`, `phone`, `email` and `username` are all `required` + `unique` (plain unique, NOT partial). Also `avatar`, `password` (bcrypt in pre-save / pre-findOneAndUpdate), `status` {AVAILABLE 1, LEAVE 0, LEFT 2, BUSY 3}, `storeId`, `fcmTokens[]`, `notificationPreferences`. The model has no deletion fields.
- **Rider auth** `packages/shared/utils/jwt.utils.js` `authenticateDeliveryBoy`: checks the blacklist, then status with a 60 s Redis cache (`dboy_status_<id>`). Only LEFT blocks. `packages/delivery/src/routes/auth/controller.js` `isLoginAllowedStatus` rejects LEFT on login AND on refresh. So LEFT is already the "this rider is locked out" status everywhere.
- **Admin "delete"** `DELETE /admin/d-boy/:id` → `DeliveryBoyRepository.softDeactivateByStore` sets `status: 2` (LEFT). Assign/reassign guards in `packages/admin/src/routes/order/controller.js` (~L1845, ~L2012) reject LEFT.
- **Customer flow to mirror** `packages/user/src/routes/profile/controller.js` (`deleteAccountPreview`, `deleteAccountSendOtp`, `deleteAccountConfirm`, `restoreAccount`) + `packages/cron/src/jobs/account-purge.js` (daily 02:00 IST, `_id` cursor, batch 50, per-row try/catch, anonymise in place, keep the doc for references). Tests: `packages/user/__tests__/delete-account.test.js`, `packages/cron/__tests__/account-purge.test.js`.
- **Money/records that reference the rider by id** (all kept):
  - `orders.assignedTo`, `orders.rejectionHistory[].riderId` (+ free-text `note`).
  - `cash-reconciliations.riderId` (append-only ledger). `CashReconciliationRepository.getRiderSummary` returns `outstanding`.
  - `delivery-incentives.deliveryBoyId` / `delivery-monthly-bonus` (status NOT_ELIGIBLE/PENDING/PAID). The incentive feature is currently OFF in store config.
  - `ratings.riderId`.
- **Readers of rider PII** (they populate `assignedTo` with `name phone username status`): `packages/shared/repositories/order.repository.js` L231, 406, 430, 450, 481, 496, 709, 726, 2043, 2078, 2107, 2258; `$lookup` on `delivery-boys` in `delivery-boys.repository.js` (3) and `delivery-incentives.repository.js` (3); `packages/delivery/src/routes/order/controller.js` (4). Admin UI: `haper-admin/src/pages/DeliveryBoys/DeliveryBoysList.tsx`, `DeliveryBoyModal.tsx`, `CashReconcileModal.tsx`, `pages/Orders/OrderBoard.tsx`, `Dashboard.tsx`.
- **Rider app** (concurrent work): `DeliveryHomeScreen.kt` ~L1178 entry + ~L1254 dialog; `DeliveryFormatters.kt` L144-152 mailto. `app/build.gradle*` versionCode 2. Guide `haper-misc/test-delivery-account-deletion.md` describes the mailto version.
- **S3** `s3Utils.deleteFromS3(url)` exists. It is best-effort and never throws or returns a result.

---

## 3. Proposed design

**Decision: reuse status LEFT and add nullable deletion fields. Do NOT add a new status value.**
Why: LEFT already blocks login, refresh, every authenticated request, and admin assignment. Every existing reader (status counts, filters, admin badges, Android enum mapping) already knows LEFT. A new numeric status (e.g. 4) would need every switch and enum on 3 clients updated, and old admin builds would show "unknown". The deletion state is `status = LEFT` + `deletionRequestedAt != null`. Anonymised = `anonymisedAt != null`.

**Identity re-confirmation: current password in the request body, not an SMS OTP.** Riders log in with a password, and this avoids SMS cost and the SMS-gateway dependency. The confirm call must also carry a valid rider access token, so two factors are checked: the session and the password. Wrong passwords are counted with `distributedCacheUtils.incrWithTtl` (5 per 15 min, then 429), the same as customer `DELETE_CONFIRM_FAIL`.

**Cancel window: 7 days. A manager cancels it from admin; there is no self-restore in the app.**
- The erasure deadline is 15 days. A 7-day window plus a daily job gives 7 days of slack for job failures and retries. The deadline is `deletionRequestedAt + 7d` (window) and the hard SLA is 15 days.
- A LEFT rider cannot log in, so self-restore would need the customer-style `restoreToken` side door. That is extra attack surface for little value, since riders work for a store and can simply ask their manager. (See Open questions.)

**Data flow: request**
```
App ──POST /delivery/profile/delete-account {password, reason?}──► delivery svc
  1. auth middleware (token valid, status != LEFT)
  2. fail-counter check (429 if ≥5)
  3. load rider (+password) → bcrypt compare → wrong: incr counter, 400 INVALID_PASSWORD
  4. blockers (service fn, shared with preview):
       active orders  = orders.count({assignedTo: id, status ∈ {ASSIGNED, PROCESSING, OUT_FOR_DELIVERY}})
       cash           = CashReconciliationRepository.getRiderSummary({riderId}).outstanding > 0
  5. ONE conditional write (atomic, no txn needed: single doc):
       findOneAndUpdate({_id, status: {$ne: LEFT}, deletionRequestedAt: null},
                        {$set: {status: LEFT, statusBeforeDeletion: <old>, deletionRequestedAt: now,
                                deletionReason, fcmTokens: []}})
       null result → 409 ALREADY_REQUESTED (idempotent double-tap)
  6. after the write: jwtUtils.expire(current token); del dboy_status_<id>; del fail counter
  7. 200 {deletionRequestedAt, erasureBy: +7d}
```
Race note: an admin can assign an order between step 4 and step 5. Mitigation: after step 5, re-count active orders. If > 0, revert with a conditional `findOneAndUpdate({_id, deletionRequestedAt: now}, {status: statusBeforeDeletion, deletionRequestedAt: null, ...})` and return 409 `ACTIVE_ORDERS`. The admin assign guard also re-reads status, so after step 5 no new assignment can land. This is cheaper than a multi-collection transaction and gives the same result. The customer flow uses a txn because it moves wallet money; here no money moves.

**Data flow: purge (cron)**
```
02:10 IST daily  packages/cron/src/jobs/rider-account-purge.js
  find delivery-boys {deletionRequestedAt ≤ now-7d, anonymisedAt: null, status: LEFT}
       _id cursor, batch 50, PAGES_MAX 100 (copy of account-purge loop)
  per rider (try/catch, continue on error):
    1. s3Utils.deleteFromS3(avatar)   (best-effort; log failure)
    2. DeliveryBoyRepository.anonymiseDeletedRider(id)  — single conditional updateOne
         filter {_id, anonymisedAt: null, deletionRequestedAt: {$ne: null}}
    3. del dboy_status_<id>
```
Idempotency: the `anonymisedAt: null` filter means a second run (or two cron instances) is a no-op. Anonymise is one `updateOne`, so it is all-or-nothing per rider. A failed rider is retried the next night, and the 15-day SLA leaves 8 nights of retries. Add a log line plus a payment-alert style warning when a row is older than 12 days and still not anonymised. (Optional: hook into the existing `payment-alert-digest` mail.)

**SOLID/DRY placement**
- `packages/shared/services/`: no such directory exists. Put the logic in the existing repository + a small util so nothing new is invented:
  - `DeliveryBoyRepository.requestDeletion / cancelDeletion / anonymiseDeletedRider / findDueForAnonymise` hold all writes to the rider doc in one place.
  - `packages/shared/utils/rider-deletion.utils.js` holds `getDeletionBlockers(riderId)` (orders + cash), used by preview, confirm and admin, plus constants. Add `deletionWindowDays: 7` and `erasureSlaDays: 15` in `delivery-boy.constant.js`.
- Do not refactor the customer `account-purge.js` into a generic job now. Its loop is ~20 lines, and changing a working money-adjacent job for DRY's sake is not worth the regression risk. Mark it as a follow-up.

---

## 4. Data model changes

`delivery-boys.schema.js`. All fields are new, nullable or defaulted, and need no migration:
```
deletionRequestedAt:   { type: Date,   default: null }
deletionReason:        { type: String, default: null, maxlength: 280 }
statusBeforeDeletion:  { type: Number, default: null }   // restore target on cancel
anonymisedAt:          { type: Date,   default: null }
deletionCancelledAt:   { type: Date,   default: null }   // audit only
```
Index: `{ deletionRequestedAt: 1, anonymisedAt: 1 }` as a partial index with `partialFilterExpression: { deletionRequestedAt: { $type: "date" } }`. It stays tiny (only requesters). Building it on a small collection is fast. Check how this repo builds indexes (`mongo-index.utils.js`, `autoIndex`) before relying on autoIndex.

**Anonymised values (the unique-index answer).** `phone`, `email` and `username` are `required` + plain `unique`. Setting them to null would (a) collide on the SECOND deleted rider (unique treats null as a value) and (b) fail `required` if the doc is ever `save()`d. Use per-rider placeholders instead:
```
name      = "Deleted rider"
phone     = "deleted-<_id>"
email     = "deleted-<_id>@deleted.invalid"     (.invalid TLD is reserved, never deliverable)
username  = "deleted-<_id>"
password  = bcrypt(random 32 bytes)  → nobody can ever log in
avatar    = null
fcmTokens = []
deletionReason = null
notificationPreferences: left (not personal)
```
`_id` is globally unique, so the placeholders can never collide, and the real values are freed at once. Changing the unique indexes to partial is NOT needed. That avoids a risky index rebuild on a live collection.

Note: `updateOne` with `password` in `$set` does NOT go through the `findOneAndUpdate` pre-hook. Hash in the repository method explicitly, or use `findOneAndUpdate` so the hook hashes it. Pick one and test it.

**Erased vs retained**

| Data | Action | Why |
|---|---|---|
| name, phone, email, username, password, avatar (+S3 object), fcmTokens, deletionReason | erased / placeholder | personal |
| rider doc `_id`, storeId, status, timestamps, deletion dates | kept | references from orders/ledgers must resolve; audit of when we erased |
| orders.assignedTo, deliveredOn, COD amounts | kept | accounting / tax |
| orders.rejectionHistory[].note | kept (see Open Q4) | free text by the rider; may contain personal info but is operational |
| cash-reconciliations | kept (append-only) | money owed/settled |
| delivery-incentives / monthly-bonus | kept | payroll records |
| ratings.riderId | kept | aggregate stats |
| Firebase Analytics / Crashlytics rider id | not in backend. Firebase default retention applies, and the privacy text must say so | outside this plan |

**Readers after anonymise**: every `populate assignedTo name phone username` now returns "Deleted rider" / `deleted-<id>`. Phone placeholder risk: the customer app and the admin may render a "Call rider" button from `assignedTo.phone`. See section 7 "tel: link". Fix by mapping in one place: in `order.repository.js` add a tiny post-populate helper `maskDeletedRider(order)` that nulls `phone`/`username` when `anonymisedAt` is set (add `anonymisedAt` to the populate selects), OR simply make the clients hide the call button when the phone starts with `deleted-`. Backend masking is preferred: it is one place and protects old clients.

---

## 5. API contract

All rider routes sit under the existing delivery router mount (`/delivery/profile/...`), with `jwtUtils.authenticateDeliveryBoy` and the global delivery limiter.

**GET `/delivery/profile/delete-account/preview`**: auth rider. Lets the app show blockers before asking for the password.
```
200 { msg, data: { activeOrders: 2, cashOutstanding: 450.0, pendingIncentives: 1200.0,
                   canProceed: false, windowDays: 7, erasureSlaDays: 15 } }
```

**POST `/delivery/profile/delete-account`**: auth rider + a dedicated limiter (10/15 min keyed by rider id).
```
req  { password: string (required, 1..128), reason?: string (≤280) }
200  { msg: "Deletion requested", data: { deletionRequestedAt, erasureBy } }
400  { msg: "INVALID_PASSWORD" }
400  { msg: "ACTIVE_ORDERS",     data: { activeOrders } }
400  { msg: "CASH_OUTSTANDING",  data: { cashOutstanding } }
409  { msg: "ALREADY_REQUESTED" }        (unreachable normally: LEFT is blocked by middleware)
429  { msg: "RATE_LIMITED", data: { retryAfterSec } }
```
The `msg` codes match the customer flow's style (`PENDING_ORDERS`, `RATE_LIMITED`) so the patterns line up.

**Login / refresh** (`packages/delivery/src/routes/auth/controller.js`): when status is LEFT AND `deletionRequestedAt` is set, the 403 body gains `code: "DELETION_PENDING"` plus a message "Your account deletion is in progress. Contact your store manager to cancel." The status code is unchanged, and old apps just show the message. The projection must add `deletionRequestedAt`.

**Admin** (`packages/admin/src/routes/delivery-boy/router.js`):
- `GET /admin/d-boy/` list: each rider gains `deletionRequestedAt`, `anonymisedAt`, `erasureBy` (derived). These are additive. Optional query `deletion=pending|done`.
- `POST /admin/d-boy/:deliveryBoyId/cancel-deletion`: `requirePermission(P.DELIVERY_BOYS.EDIT)`, store-scoped. It works only if `deletionRequestedAt != null && anonymisedAt == null`. It restores `status = statusBeforeDeletion ?? AVAILABLE`, sets `deletionRequestedAt: null`, stamps `deletionCancelledAt`, deletes `dboy_status_<id>`, and writes an admin audit-log row (`auditUtils`).
- `PUT /admin/d-boy/:id` (update): reject with 409 when `anonymisedAt != null`, so nobody can type real data back into an erased record. Also reject when the edit would set `status` away from LEFT while `deletionRequestedAt` is set: cancel must go through cancel-deletion so the fields stay consistent.
- `DELETE /admin/d-boy/:id` stays "mark LEFT", unchanged. (Optional, see Open Q3: `POST /:id/request-deletion` lets support run the same service on behalf of riders who email.)

---

## 6. Step-by-step build order

Each step is one reviewable commit on `dev`. Backend first, app last.

1. **Schema + constants** (`packages/shared/models/delivery-boys.schema.js`, `packages/shared/constants/delivery-boy.constant.js`): 5 nullable fields, partial index, `deletionWindowDays`, `erasureSlaDays`, `deletionReasons` (optional list). Specialist: aabha-dba to sanity-check the index.
2. **Repository methods** (`packages/shared/repositories/delivery-boys.repository.js`): `requestDeletion`, `revertDeletionRequest`, `cancelDeletion`, `findDueForAnonymise`, `anonymiseDeletedRider` (conditional filters as in §3, explicit bcrypt of random password).
3. **Blockers util** (`packages/shared/utils/rider-deletion.utils.js` + export in `utils/index.js`): `getDeletionBlockers(riderId)` → `{activeOrders, cashOutstanding, pendingIncentives}`. Active statuses come from `OrderConstants.orderStatus` (ASSIGNED, PROCESSING, OUT_FOR_DELIVERY).
4. **Rider endpoints** (`packages/delivery/src/routes/profile/{router,controller,validator}.js`): preview + confirm, fail counter, token expire, cache delete.
5. **Login/refresh 403 code** (`packages/delivery/src/routes/auth/controller.js`): additive `code: DELETION_PENDING`.
6. **Purge cron** (`packages/cron/src/jobs/rider-account-purge.js`, register in `packages/cron/src/scheduler.js` at `'10 2 * * *'`). Make `s3Utils.deleteFromS3` return `true/false` (additive; existing callers ignore it) so the job can log failures.
7. **Masking deleted riders in order reads** (`packages/shared/repositories/order.repository.js`): add `anonymisedAt` to the 12 `assignedTo` populate selects and null phone/username for anonymised riders in one helper. Check the user-package order controller paths that use these reads (customer "your rider" card).
8. **Admin backend** (`packages/admin/src/routes/delivery-boy/{router,controller,validator}.js`, `delivery-boys.repository.js` getAll projection): cancel-deletion, update guards, list fields.
9. **RIDER_SAFE_PROJECTION fix** (separate commit, see §10).
10. **Admin UI** (`haper-admin/src/pages/DeliveryBoys/DeliveryBoysList.tsx`, `DeliveryBoyModal.tsx`, admin types/api file): badge "Deletion requested · erased on <date>" / "Deleted rider", "Cancel deletion" button (EDIT permission, FE `hasPermission` mirror), edit disabled for anonymised. Specialist: admin web engineer (+ chanchal-designer only if a new badge style is wanted).
11. **Rider app** (`haper-delivery`): replace the mailto action in `DeliveryHomeScreen.kt` dialog with preview → password field → POST. Map the error codes to messages. On 200, clear session (same path as logout) → login screen with "Deletion requested" snackbar. On the login screen, show the `DELETION_PENDING` message. Remove `deleteAccountEmailBody`/mailto (or keep it as the fallback for network failure, Open Q5). Bump `versionCode = 3`. Specialist: Android engineer.
12. **Docs**: rewrite `haper-misc/test-delivery-account-deletion.md`, and update the privacy draft section "Deleting your account or data" in `Builds/Delivery/store-listing/privacy-rider-section.md` (remove "The app has no delete-account button"; describe the in-app flow + 7-day cancel + 15-day erasure + retained records + email fallback).

---

## 7. Edge cases & risks

- **Double tap / two devices**: the conditional `findOneAndUpdate` on `deletionRequestedAt: null` lets exactly one request win. The second gets 409 or is stopped by middleware.
- **Admin assigns at the same moment**: handled by the post-write re-count + revert (§3), and the admin guard rejects LEFT after the write.
- **Order assigned before deletion and later re-opened (UN_DELIVERED → reassign)**: the existing reassign guard rejects LEFT riders, so admin picks someone else.
- **Cash collected after the request**: impossible, since there are no active orders and the rider is locked out. Outstanding is checked at request time. Edge case: a COD order the rider closed is later corrected by admin. The cash ledger still works on the retained rider id, and admin can settle against "Deleted rider".
- **Pending incentives (money owed TO the rider)**: I recommend NOT blocking on these, only showing them in preview + admin badge. Blocking would let an unpaid admin task trap a rider who wants out. Records are kept, so the payout can still be made. (Open Q1.)
- **Status cache**: `dboy_status_<id>` TTL 60 s. Delete it on request, cancel and anonymise. Worst case, another device's token keeps working ≤ 60 s if Redis delete fails. That device still cannot get assignments.
- **Refresh tokens are stateless**: they are already rejected by the LEFT check on refresh. Nothing to revoke server-side.
- **FCM**: tokens are cleared at request time (not at purge), so no pushes go out during the window. The app should also call its local logout to drop the token on the device.
- **tel: link to a placeholder phone**: without masking (step 7), the customer app or admin could offer "Call deleted-64f…". Mask on the backend.
- **Erasure deadline slip**: if the cron service is down for more than 8 nights, the 15-day promise breaks. Add a warning when anything is older than 12 days and not anonymised.
- **S3 delete failure**: the avatar URL is nulled anyway (it is personal data in the DB), and the orphaned object is logged. Follow-up: a sweep like `retailer-document-sweep` if failures are seen. Avatars are public-read URLs, so this matters; consider keeping the key on failure and retrying (mirrors `retailerDocumentUtils.removeEach` + `keepKeys`). (Open Q6.)
- **Hard-to-reverse step**: anonymisation is irreversible by design. The 7-day window is the only undo, so the cron filter must check BOTH `status: LEFT` and `deletionRequestedAt ≤ cutoff`, so that a cancelled request is never purged.
- **Security**: the password is compared with bcrypt, and the error message is generic. Never log the password or reason. The rate limiter is keyed by rider id. The endpoint is not callable for another rider, because the id comes only from the token.
- **Rollback**: if the backend is reverted, the new fields stay on the docs and are harmless; LEFT riders stay locked out (the same as admin-marked LEFT). App v3 against old backend: the POST returns 404 and the app shows "Couldn't submit, email support@haper.in" (fallback). Do not ship the app before the backend is on the environment it points at.

**Backward compatibility**
| Existing thing | Why it keeps working |
|---|---|
| Admin "delete rider" (mark LEFT) | untouched; `deletionRequestedAt` stays null so the purge never selects it |
| Admin status counts / filters | deletion riders are LEFT, so they are counted as left, the same as today |
| Login/refresh 403 for LEFT | same status code; only an extra `code` field |
| Android Gson (rider app v2, admin) | new fields are nullable; v2 never reads them |
| Customer flow + `account-purge.js` | not modified |
| Order/cash/incentive aggregations | join by `_id`, which is unchanged; totals identical |
| Unique indexes | unchanged; placeholders are unique |
| `deleteFromS3` callers | return value added, still never throws |
| Rider app v2 delete button | still opens the email; support can now use admin request-deletion (if Q3 = yes) |

---

## 8. Test strategy (in-memory Mongo only: `cd packages/<pkg> && NODE_ENV=test npx jest`)

**packages/delivery/__tests__/delete-account.test.js** (new)
- preview returns counts. Confirm with wrong password → 400 + counter. The 6th try → 429.
- active order (each of ASSIGNED/PROCESSING/OUT_FOR_DELIVERY) → 400 ACTIVE_ORDERS; CLOSED orders do not block.
- cash outstanding > 0 → 400; outstanding 0 after a settlement row → allowed.
- success: status LEFT, `statusBeforeDeletion` set, fcmTokens [], the token used now returns 401, `/me` with a fresh call → 401/403, login → 403 with `code: DELETION_PENDING`, refresh → 403.
- concurrent double confirm (`Promise.all`) → exactly one 200.
- race: an order assigned between check and write (stub) → reverted, 409.

**packages/delivery/__tests__/auth.test.js**: existing LEFT tests still pass; a plain admin-LEFT rider has no `code`.

**packages/cron/__tests__/rider-account-purge.test.js** (new)
- day-6 request not purged; day-8 purged with exact placeholder values; the password no longer matches the old one; avatar delete called (mock s3).
- cancelled request (deletionRequestedAt null) and admin-LEFT rider never touched.
- run twice → second is a no-op (`anonymisedAt` unchanged).
- two anonymised riders coexist (unique index, no E11000); a new rider created with the freed phone/email/username succeeds.
- one failing row (stub throws) does not stop the others.
- after purge: `getRiderSummary`, incentive summary and the order list populate still return the same totals; populated `assignedTo.phone` is null.

**packages/admin/__tests__/** (extend picker-management/delivery-boy tests): cancel-deletion within the window restores the previous status; after anonymise → 409; PUT on anonymised → 409; assign to a deletion-pending rider → rejected.

**Order privacy**: extend `order-cod-conversion-privacy.test.js` style: rider reads do not contain `deliveryOtp` (§10).

**Android**: unit test for error-code → message mapping; `./gradlew assembleDebug testDebugUnitTest`. **Admin**: vitest for the badge/button visibility; `tsc -b`, eslint (no new errors beyond the 113 baseline).

**Manual guide**: `haper-misc/test-delivery-account-deletion.md`, rewritten with ✅/❌ steps for all of the above, including "wait for cron" instructions (or a dev-only manual trigger, if the cron package has one).

---

## 9. Rollout order (dev only)

1. Backend steps 1-9 pushed to dev; jest green in `delivery`, `cron`, `admin`, `shared` consumers (`user` tests too, since `order.repository.js` changes).
2. Deploy backend to dev (user-driven) → smoke-test the API with curl against `dapi.haper.in`.
3. Admin UI (step 10) to dev.
4. Rider app (step 11) versionCode 3 build from dev. The concurrent "Delete my account" mailto work lands first; this replaces only its confirm action.
5. Privacy text updated BEFORE the v3 store listing goes up (the store's data-safety form must say "users can request deletion in-app").

---

## 10. Separate small fix: `deliveryOtp` leaks to riders

`packages/shared/repositories/order.repository.js:147`: `RIDER_SAFE_PROJECTION = { ...CUSTOMER_SAFE_PROJECTION, retailerSnapshot: 0 }` does not exclude `deliveryOtp`. Every rider order read (L403, L493) therefore returns the customer's 6-digit handoff code to the rider. That defeats the code: a rider could close an order as "delivered" without meeting the customer. The status/accept/reject handlers return raw documents (`packages/delivery/src/routes/order/controller.js` `RIDER_HIDDEN_FIELDS`), which leak it too.

**Fix**: add `deliveryOtp: 0` to `RIDER_SAFE_PROJECTION` and `"deliveryOtp"` to `RIDER_HIDDEN_FIELDS`. The close-order check (`controller.js:259`, `currentOrder.deliveryOtp`) reads its own unprojected document. Verify it uses a raw read and not `getDelivery*`; if it does, give it its own projection.

**Consumers found**:
- Rider app `DeliveryHomeScreen.kt:1638`: shows the row "Customer OTP: Ask on handoff" only when `order.deliveryOtp != null` (it never displays the value). After the fix, that row disappears for every build. App fix: show the row whenever `status == OUT_FOR_DELIVERY` (ship it in v3). v2 builds lose a hint row, which is cosmetic.
- `OrderModels.kt:82` (`deliveryOtp: Int? = null`): nullable, so Gson is fine. `OrderModelsTest.kt:43/67` stays valid (it parses fixture JSON).
- Socket/push payloads to riders: grep `realtime.utils` / `order-event.utils` emits to the rider room for full order docs before closing this out. `order.handler.js:263` already excludes it on one path.
- Tests: add an assertion to `print-rider-privacy.test.js` / `order-retailer-snapshot-privacy.test.js` style suites.

---

## 11. Specialists

- **Backend platform engineer**: steps 1-9 (aabha-dba reviews the step 1 index + placeholder approach).
- **Admin web engineer**: step 10.
- **Android engineer (haper-delivery)**: step 11 + the deliveryOtp hint row.
- **Docs / QA**: step 12 + test guide.
- Not needed: hemant-payments (no money moves; cash blocker is a read), stas-realtime, deepanshu-data, rohit-ai, chanchal-designer (unless a new badge design is wanted).

---

## 12. Open questions

1. **Pending incentives**: block deletion until paid, or just warn (recommended: warn, keep records, admin pays later)?
2. **Cancel window length**: 7 days recommended (leaves 8 retry nights before the 15-day promise). OK, or shorter or longer?
3. **Cancel path**: manager-only via admin (recommended), or also a self-restore for riders (customer-style restoreToken on login)?
4. **Free-text notes** (`orders.rejectionHistory[].note`, undelivered `reason`): keep as operational records (recommended), or blank them on purge?
5. **Support-initiated deletion**: add admin "Request deletion" for riders who email support (v2 app users), reusing the same service? Recommended yes, with super-admin/manager permission.
6. **Avatar S3 failure**: accept best-effort + log, or keep-the-key-and-retry sweep like retailer documents?
7. **Archive copies**: the customer purge keeps `phoneArchived/emailArchived`. For riders I recommend NOT archiving (true erasure). Does finance or legal need the real phone of a rider who handled cash (e.g. for disputes) kept for N years?

---

## Approved decisions 2026-12-20

The user approved these answers to the open questions:

1. **Pending incentives**: warn only. They are shown in preview and admin; they never block deletion.
2. **Cancel window**: 7 days.
3. **Cancel path**: only the store manager cancels, from admin. There is no rider self-restore.
4. **Free-text notes** (`orders.rejectionHistory[].note`, undelivered reason): kept as operational records, not blanked on purge.
5. **Support-initiated deletion**: yes. Add an admin "Request deletion" action for a rider who emailed support. It reuses the same blockers and repository write as the in-app flow.
6. **Avatar S3 failure**: keep the avatar key on failure and retry it nightly until the delete succeeds (the rest of the personal data is erased on the first run).
7. **Archive copies**: keep NO hidden copy of phone or email.

Hard requirement: personal data is erased within 15 days of the request.
