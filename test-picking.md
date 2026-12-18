# Picker app — End-to-End Test Guide

A single **sequential** walkthrough for the tester on the **Android picker app** (Kotlin/
Compose), against **dev** (`dapi.haper.in`). You set up one pickable order in the admin/
customer side, then exercise every picker change in order. Each step says **what to do**
and **what to expect** (✅ good / ❌ should be blocked). The `(feat)` tags map a step to the
change it exercises.

> Companion to `test-inventory.md` (admin/inventory). That guide explicitly **doesn't**
> cover the picker app — this one does.
>
> Admin-side counterpart: `test-picker-stats.md` covers the **Pickers-page performance
> metrics** (per-picker leaderboard + drawer) that these completed picks roll up into.

---

## 0. Prerequisites (read once)

1. **Backend on dev** with the picking improvements deployed:
   - `oosReason` persistence — haper-backend **PR #95** (merged).
   - **undo (reset) endpoint** — haper-backend **PR #96** (merged; the dev box must be
     **deployed** for §L to work).
   - **partial-pick (short-pick) endpoint + order-audit logging** — haper-backend **new PR**
     (the `pick` endpoint now accepts a quantity < required and reduces/refunds the line;
     OOS + short-pick now write an `order_audit_logs` row). Needed for §J and the §K audit
     check. If "Pick 3 of 5" returns 400 on dev, this PR isn't deployed yet.
   - If a step below "does nothing", the dev box is a build behind.
   - Health check: `GET https://dapi.haper.in/picking/health` → `200 {"ok":true}`.
   - **Picker-app PRs:** scan-gate / OOS / scanner / scan-anything / urgency = **#1 / #2**
     (merged); **undo** = **#3** (merged); **partial pick (quantity stepper)** = **#4**
     (merge before testing §J).
2. **Picker app** — a **debug** build (its `BuildConfig.API_BASE_URL` points at dev,
   `dapi.haper.in`), installed on a **real Android device or an emulator with a camera**.
   Build: `cd haper-picker && ./gradlew assembleDebug` → `app/build/outputs/apk/debug/`.
3. **A store with picking ON** — `config.pickingEnabled = true`. A super admin sets this
   in the admin under **Config → Settings → Store Controls → Picker Workflow → "Enable
   picking"**, or it's set in the DB. Without it **no pick task is ever created** and the
   order never reaches the queue. (On dev, **Haper Mart** is already enabled.)

   > **How to save the toggle (important — this is a batch form, not an instant toggle).**
   > The "Enable picking" switch shares **one** "Save Store Settings" button with the
   > pricing and delivery-incentive fields in the same panel. Flipping the switch alone
   > does **not** call the API and does **not** persist — you **must click "Save Store
   > Settings"**. Confirming it saved:
   > - After you flip the switch, the footer shows an amber **"● Unsaved changes — click
   >   Save Store Settings to apply"** and the Save button becomes active (it's greyed out
   >   until you actually change something).
   > - Click Save → success toast **"Store settings saved"**, footer returns to **"All
   >   changes saved."** Refresh the page → the switch stays **ON**.
   > - ❌ If you're a **super admin with no store selected**, Save fails with a red
   >   **"Failed to save store settings"** toast (the store config PUT needs a store in
   >   context). Pick a store first, then Save.
   > - This is *Issue 6 ("Enable Picking toggle not working")*: the report was flipping the
   >   switch and refreshing **without** clicking Save — expected behavior, now made obvious
   >   by the Unsaved-changes indicator + disabled-until-changed Save button.
4. **A picker account** assigned to that store (the `pickers` collection: `email`/
   `username` + `storeId` = the store). On dev: `raunakbbs@gmail.com` → Haper Mart.
5. **Seed pickable orders** in that store (place via the customer app or POS), so a pick
   task is created on each order reaching **OPEN**:
   - **Order A** — **prepaid (Razorpay)**, with a line of **quantity ≥ 3** (for partial
     pick + refund) and at least one other item.
   - **Order B** — any order with **2+ different items** (for mixed in-stock/OOS).
   - One item should have **no barcode on file** (to test inline enroll), and one **with**
     a barcode (to test scan match/mismatch + the scan gate).

> If an order you placed isn't in the queue: confirm the store has `pickingEnabled`, the
> order is **OPEN**, and its `storeId` matches the picker's. (A backfill may be needed for
> orders placed *before* picking was turned on — they don't auto-create a task.)

---

## The walkthrough

### A. Login + the three tabs  (feat: IA rename 7/10)
1. Log in with the picker's username + password.
2. ✅ Three tabs read **Available · My Pickings · Picking History** (not "My picking /
   Completed").
3. ✅ **Available** lists unclaimed orders for this store, oldest first; each row shows
   `#orderId · N item(s) · Pending`.

### B. Order urgency timer  (feat: urgency timer)
1. On an Available row, ✅ a **"⏱ Waiting Xm"** line shows how long it's waited (from the
   pick task's `createdAt`).
2. ✅ Past **10 minutes** it turns **red + bold** (pick the oldest first). "just now" under
   a minute; "1h 5m" format past an hour.

### B2. New-order push notification  (feat: picker new-task push)
Pick tasks are a **shared store pull-queue**, so a new order pings **every** picker of that store.
1. Log the picker in at least once (this registers the device token — `POST picking/profile/fcm-token`).
2. Put the app in the **background**. On the customer side, place a **new order** at this
   (picking-enabled) store so a fresh pick task is created.
3. ✅ The picker device gets a push: **"New order to pick 🧺 — Order #HP… is ready to pick."**
   (Android channel **"picker_orders"**, high importance — sound + vibrate.)
4. ✅ Tapping it opens the picker app on the **Available** queue with the new task.
5. ✅ **Only one** push per order (fired on task creation, not on retries). A second identical
   order to the same store pings again; re-processing the *same* order does **not** re-ping.
6. ✅ If a picker turned **newTask** off in prefs, they're skipped; others still get it.
- ❌ Non-picking store (picking disabled) → no task, no push.
- Note: notification is **fire-and-forget** — if FCM is down the order/task still creates fine.
  (Covered by `packages/picking/__tests__/auto-create.test.js`.)
- **CI fix (2026-08-09):** Pick-task creation fires twice — the app calls `ensurePickTaskForOrder()` directly, **and** an `open-order-created` event listener runs in the background when an OPEN order is saved. Tests asserting on the picker notification must **poll** for it (up to 2 seconds) instead of checking instantly after `await`, or they flake ~10% of the time (the background listener wins the race and notifies a moment later). **No behaviour changed:** pickers still get exactly one push per task (unique index on `orderId` guarantees one creator). Test-harness fix only; no production code changed, no re-testing needed.

### C. Claim an order  (feat: existing flow)
1. Open **Order A** → **Start picking**.
2. ✅ It moves to **My Pickings**; the bottom bar shows "N item(s) left to pick".
3. ✅ Admin side: the order status is now **PICKING** (was OPEN).

### D. Scan-to-reveal gate  (feat: #2)
On a fresh, unscanned line:
1. ✅ The product **name / image / quantity are hidden** — the card shows **"Scan to
   reveal product"** + only the **📍 location**.
2. ✅ Actions available: **Scan to verify / register**, **Enter barcode manually**, **Out
   of stock**, **Confirm without scan (override)**.

### E. The scanner screen  (feat: #1 + torch + polish)
Tap **Scan to verify** (or **Scan to register barcode**):
1. ✅ A full-screen camera scanner opens with a **Back arrow** (top-left) **and** a
   **Cancel** button (top-right) — you can always get out without scanning.
2. ✅ First run prompts for **camera permission**; denying shows a "Grant camera access"
   screen (still has Cancel).
3. ✅ A **torch/flashlight** toggle (top bar) turns the light on/off.
4. ✅ **Tap** the preview = focus; **pinch** = zoom.
5. ✅ On a successful decode: a **beep + haptic**, then it returns to the line.
6. ❌ Back / Cancel returns without changing the line.

> The **system back gesture / button** (edge swipe on Android 13+, 3-button back) now closes
> this scanner too — same as Cancel — instead of minimising the app. Full back-navigation
> coverage for every picker screen is in **`test-picker-back-navigation.md`**.

### F. Scan to verify / mismatch / no-barcode  (feat: existing + error tone; CH-12)
1. Scan the **correct** barcode → ✅ toast **"Product verified ✓"**; the card now **reveals
   name/image/qty** and a **"Pick N"** button.
2. Scan a **wrong** barcode on a barcoded line → ✅ **"Wrong product scanned ✗"** (distinct
   error tone), line stays unverified.
3. On the **no-barcode** item, scan any code → **CHANGED (CH-12):** the picker **no longer
   enrolls** it. Backend returns `result: "no_barcode"`; the app should show **"No barcode on
   file — ask the warehouse to set it. Pick without a scan."** The line stays unverified — pick
   it via **"Confirm without scan (override)"**. Barcode is now set only in **Product Master** by
   a super admin / warehouse manager (usually at goods-receipt). *(App message pending — see
   client-followups CH-12; until the picker app ships it, the scan just won't verify.)*

### G. Scan-anything (continuous) mode  (feat: scan-anything)
1. From the order's top bar, tap the **scan icon** ("Scan order items").
2. ✅ The scanner stays open; scan items **one after another without reopening**.
3. ✅ Per scan, a bottom **overlay**: **green "✓ <product>"** for a match, **red "Not in
   this order"** / "out of stock" otherwise — with matching success/error tones.
4. ✅ No toast spam (the overlay is the feedback). Tap **Done** to exit.
5. ✅ Back on the list, scanned lines are now revealed/verified.

### H. Manual barcode entry  (feat: existing fallback)
1. On a line, **Enter barcode manually** → type the code → **Verify**.
2. ✅ Same result as a camera scan (match / mismatch / enroll). Use this when the camera/
   scanner gun is unavailable.

### I. Confirm without scan (override)  (feat: #2 + report)
1. On an unscanned line, tap **Confirm without scan (override)**.
2. ✅ The line is **picked but marked un-scanned**; the chip reads **"Picked (no scan)"**.
3. ✅ It will appear in **Products Without Scan** (§N).

### J. Partial pick (short stock)  (feat: partial pick — needs picker PR #4 + backend partial-pick PR deployed)
On **Order A**'s line with quantity ≥ 3 (reveal it first via scan):
1. ✅ A **quantity stepper** (−/+) shows `qty / required`, defaulting to the full quantity
   (only when required > 1).
2. Step it **down** (e.g. 3 of 5). ✅ The button reads **"Pick 3 of 5"**.
3. Tap it → ✅ toast **"Picked 3 of 5 — rest adjusted"**; the chip reads **"Picked 3/5"**.
4. ✅ Backend (admin/DB):
   - The **order line quantity** is reduced to 3.
   - **Prepaid (Order A):** the shortfall is **refunded to the wallet** (₹ = short units ×
     price); `refundedAmount` + `hasPartialRefund` set. (COD order: no wallet credit — the
     **total is reduced**.)
   - The item's **stock is forced to 0** (the picker took all that was on the shelf).
   - An **order-audit row** is written (`action: "order.line.short_pick"`, `metadata`:
     itemId/pickedQty/shortQty/refundAmount, `actor.roles: ["picker"]`) so the reduction
     is traceable in the order history — see §K note.
   - **NEW — customer sees it:** an `adjustments[]` entry is written **on the order**
     (`reason: "short_pick"`, `originalQty` → `newQty`) for **every** payment method — so the
     **customer app** shows it, not just admin. Verify in §O.
5. ❌ Try to step **above** required → the **+** is disabled (and the server rejects >
   required). Quantity **0** isn't possible (min 1 — use Out of stock instead).

> ⚠️ **Until the backend partial-pick PR is deployed on dev**, stepping below the required
> quantity returns **400** ("Picked quantity must be between 1 and the required quantity").
> The picker UI shipped first (picker PR #4); the backend that *accepts* a short quantity is
> the new partial-pick PR. If "Pick 3 of 5" errors on dev, the backend box is a build behind.

### K. Out of stock + reason  (feat: #3/#4/#5/#9)
On **Order B**, mark one line out of stock:
1. Tap **Out of stock** → ✅ a **reason dialog** opens (it no longer fires immediately).
2. ✅ Fixed reasons: **Not on shelf · Damaged · Expired · Near expiry · Wrong location ·
   Other**. Picking **Other** reveals a free-text box.
3. Pick a reason → **Confirm**.
4. ✅ The line card turns a **distinct error/red tint** (stands out from in-stock lines in
   a mixed order) and shows **"Reason: <chosen>"**; chip reads **"Out of stock"**.
5. ✅ Backend: for a **prepaid** order the OOS item is **removed + refunded**; for COD the
   total drops. The reason is persisted (`oosReason`).
6. ✅ **Audit trail (new):** an **order-audit row** is written
   (`action: "order.line.out_of_stock"`, `metadata.oosReason` = the chosen reason,
   `actor.roles: ["picker"]`). Previously a picker-removed line vanished from the order with
   no record — now the removal/short-pick is logged on the order itself, not just the pick
   task. **Three ways to view it in admin** (all show it in chronological order):
   - **Order modal → "Order Activity"** section (lists action, reason, who, when) + an
     **"Open full page ↗"** link.
   - **Order list → the history (⟳) icon** next to the eye icon on each row.
   - **Sidebar → "Order Activity"** page (Sales & Orders): search any order by id / `HP…`
     display id (`GET /admin/order/audit-trail/:query`).
   Or directly in the `order_audit_logs` collection (by `orderDisplayId`). Note: only rows
   written *after* the audit logging is deployed appear — orders OOS'd before that have no row.
7. ✅ **NEW — customer sees it:** an `adjustments[]` entry is written **on the order**
   (`reason: "out_of_stock"`, `newQty: 0` = removed) so the **customer app** shows the removal,
   not just admin. Verify in §O.

### L. Undo a picked line  (feat: undo — needs backend PR #96 deployed)
1. On a **PICKED** line (full or partial), ✅ an **"Undo — move back to to-do"** button
   shows (while the order is in progress).
2. Tap it → ✅ toast **"Pick undone"**; the line returns to **PENDING** (hidden again until
   re-scanned) and is **re-pickable**.
3. ✅ **OOS** lines have **no Undo** button (undoing a refund is a separate phase).

### M. Complete → Picking History  (feat: #8 + #5)
1. Resolve every line (pick or OOS) → the bottom bar shows **Complete picking** → tap it.
2. ✅ Toast "Picking complete — ready for dispatch"; you're taken to **Picking History**
   and the just-completed order is **visible immediately** (no manual tab reload).
3. ✅ Open it from history → OOS lines still show their **reason** (§K).
4. ✅ Admin side: order status is **PACKED**. (If **every** line went OOS the order is already
   **CANCELED** — it auto-cancels the moment the last item is OOS'd, see §Q — so you won't be
   completing an empty order in the normal flow.)

### N. Products Without Scan report  (feat: #6)
1. From the task-list top bar, tap the **audit icon** (Products without scan).
2. ✅ It lists every line you **picked via override / without a scan** across your **active
   + completed** pickings, each with the order id, qty, and an **Active / Completed** chip.
3. ✅ If everything was scan-verified, it shows "Every product was scan-verified…".

### O. Customer sees the change in their order  (feat: order adjustments — needs backend adjustments PR + android build with the change)
> **Why:** before this, a picker short-pick / OOS only showed in **Admin → Order Activity**.
> For a **COD** order there was **no refund entry**, so the customer app showed the new lower
> quantity with **no indication it had changed** — they had no visibility (original bug
> HP50999049). Now the change is recorded on the order itself (`adjustments[]`) for **every**
> payment method and rendered in the customer app.
1. Place a **COD** order with an item at qty ≥ 2, then short-pick it (§J) or mark it OOS (§K).
2. Open the **customer app → Orders → that order's details**.
3. ✅ A **"Changes while preparing your order"** card appears (above Wallet refunds), listing
   each changed item with a badge: **"Qty 3 → 1"** for a reduction, **"Removed"** for OOS, plus
   a plain-language reason ("Reduced — limited stock available" / "Out of stock — removed…").
4. ✅ **Prepaid** order: the card shows **and** the existing "Wallet refunds" card shows (the
   refund is the money-back; the adjustments card is the what-changed). COD: only the
   adjustments card (no money moved).
5. ✅ A **full** pick (no short/OOS) adds **no** card (nothing changed).
6. ✅ **Android, iOS, and web** all render this card (same copy + "Qty X → Y" / "Removed" badge).
   **Admin** doesn't need it — it already shows the change (richer) in **Order Activity**. Old app
   builds without the field decode it to null/empty and simply don't show the card (no crash —
   the field is nullable / always-emitted).

### P. Admin assign + close a packed order — notification integrity  (fix: Issue 2, no push on a failed op)
> **Why:** after a pick the order is **PACKED**; admin then assigns a rider and later closes it.
> Previously the customer "success" push fired from the DB write hook the instant `status` was
> written — and the close runs inside a **transaction**, so a "Delivered 🎉" push went out *before
> commit*. If the close then failed (it could: the invoice number was written without the
> transaction's session, conflicting with the order's own lock → **"Failed to close"**), the order
> rolled back to PACKED but the customer was already (wrongly) notified (bug HP50999049, Issue 2).
1. Pick + complete an order so it is **PACKED** (§J–§M).
2. **Assign** a rider (Admin → order → assign). ✅ Status → **ASSIGNED**; rider gets the new-job
   push; customer gets **"Order Assigned 📦"**. (Assign is non-transactional, so it only ever
   notifies on a write that actually landed.)
3. **Close** the order (Admin → mark status **Delivered/CLOSED**). ✅ It **succeeds** (no "Failed to
   close"); status → **CLOSED**; an **invoice number** (`INV-…`) is assigned; customer gets
   **"Delivered 🎉"** — fired **after** the commit, exactly once.
4. ❌ **Failure path (the bug):** if a close/assign **fails** on the admin side, the customer must
   get **NO** push and the order must stay in its prior status. The push is now queued on the DB
   session and only flushed **after** `commitTransaction()` succeeds — an aborted transaction emits
   nothing. (Covered by `packages/admin/__tests__/order-close-notification.test.js`.)
5. ✅ The same post-commit rule applies to **admin cancel**, **user cancel** (1-min window), and the
   **payment-abandonment cron** — all transactional status writers.

### Q. All items out of stock → the order auto-cancels  (fix: Issue 3)
> **Why:** before this, OOS'ing the **only** item left the order stranded in **Preparing** with an
> empty Items list, a live **Delivery OTP**, and a phantom **₹2** (delivery + platform) bill — even
> though there was nothing to deliver (bug HP70989050). Now an order that loses its **last** item
> cancels itself the instant that item is marked OOS.
1. Place an order with a **single** item (or a few). In the picker, mark the last remaining item
   **Out of stock** (§K).
2. ✅ The order **auto-cancels immediately** (no need to tap Complete): status → **Cancelled**, the
   **pick task auto-completes** (leaves your queue), and a follow-up **Complete** returns **409**.
   ✅ **Picker app:** the OOS response carries `cancelled: true` → the app shows
   **"Order cancelled — all items out of stock"** and drops you into **Picking History** (it does
   NOT reload the finished task with a stale Complete button).
3. ✅ **Customer app (Orders → that order):**
   - Status shows **Cancelled** (not "Preparing").
   - **No Delivery OTP** (it's cleared — the order isn't deliverable).
   - **Bill is ₹0** — delivery + platform fees are zeroed (not the misleading ₹2).
   - The **"Changes while preparing your order"** card (§O) shows the item **Removed — Out of stock**.
4. ✅ **Money:** **COD** → nothing was collected, nothing to refund (bill just goes to ₹0).
   **Prepaid** → the wallet is refunded **everything**, including the delivery + platform fees (each
   item's amount was already refunded as its line went OOS; the cancel adds back the leftover fees).
5. ✅ A **multi-item** order stays **active** (PICKING) while it still has at least one item — it only
   cancels on the OOS that removes the **last** one.
6. ✅ **Backstop:** if an order somehow reaches **Complete** already empty (e.g. an order stuck from
   before this fix), Complete runs the same full cancel (status/OTP/fees/refund).

### R. Admin (super admin) clicks the OOS browser notification → order opens  (fix: Issue 4)
> **Why:** the picker OOS/short-pick/cancel fires a **store push** that super admins also receive.
> Clicking it deep-links to the order and opens the Order Details popup. Before, if the super admin
> had **switched into a different store** (the app sends `x-store-id`), the order was scoped to that
> store, came back empty, and the popup rendered **blank**.
1. As a **super admin**, switch into **Store A** in the admin UI. Have the picker OOS an item on an
   order that belongs to **Store B** (so a store notification fires).
2. Click the **browser notification** → it navigates to `/orders?orderId=<id>` and opens the popup.
3. ✅ The popup shows the **complete** Store-B order details (status, items, customer, bill) — **not**
   blank — even though the super admin is currently viewing Store A.
4. ✅ If the order genuinely can't be loaded (deleted / network error), the popup shows
   **"Order data could not be loaded."** — never an empty shell.
5. ✅ **Security unchanged:** a **store admin** still cannot open another store's order (scoped out).
   (Backend: `getOrder`/`getOrderAudit` are global for super_admin only — `order-detail-scope.test.js`.)

### S. A cancelled order leaves the picker queue  (fix: stranded pick task)
> **Why:** a pick task used to live **only** off its own status — the queue never re-checked the
> order. So when an order was **cancelled** (by the customer, or an admin) while it was still
> waiting to be picked, its task stayed **PENDING** and the order kept showing in **Available**
> forever. Tapping it just bounced back ("not available") and it reappeared — a permanent ghost
> (this is exactly what happened to **HP55349056**). Now cancelling an order also cancels its pick
> task (via the `order-status-changed` event → `cancelPickTaskForUnpickableOrder`), a 1-min cron
> sweeps any that slip through, and claiming a ghost self-cleans it.
1. Seed a fresh pickable order on the picking store; confirm it appears in **Available** (a PENDING
   task exists).
2. **Cancel that order** — either from the **customer app** (within the 1-min cancel window) or from
   **Admin → set status → Cancelled**.
3. ✅ Within a moment the order **disappears from Available** (refresh the queue). The pick task is
   now **CANCELLED** in the DB (`pick-tasks`, `status: 3`) — it is **not** re-created by the cron.
4. ✅ **Self-clean fallback:** if a ghost is already sitting in Available (order already cancelled),
   **tapping it to claim** returns **"This order was cancelled and is no longer available."** and it
   **leaves the queue** (does not bounce back).
5. ✅ **Reopen works too:** in Admin, **reopen** a cancelled order back to **OPEN** (Confirmed). It
   **reappears in Available** with a fresh task (the cancelled task is **reactivated** to PENDING,
   not stranded) and the picker gets a new-task push.
6. ❌ A **legitimately OPEN** order is never removed by any of this — only cancelled/failed orders.

### T. Test Barcode tool  (feat: test-barcode — read-only verification)
> **What this is:** a **read-only** tool for a picker to scan barcodes and check what the system
> says each one is — no picks recorded, no stock changed, no actions. The picker walks the store,
> scans, and **judges by eye** whether the barcode matches the product actually on the shelf.
> **Not every picker gets it** — an admin switches it on per picker.
>
> **Why:** shelf location codes are often missing or wrong (1,296 of 1,580 items are `DefaultShelf1`,
> 110 are blank); this tool lets a picker verify stock placement without creating fake picks.
1. **Admin setup:** Admin → **Pickers** → edit a picker → scroll to **"Test Barcode"** checkbox
   (off by default). ✅ Checkbox only appears when **editing** an existing picker, not on create.
   ✅ Only visible to admins who can edit pickers. Click to toggle, save.
2. Picker opens the app (already logged in). Navigate to **Settings → Tools**.
   - ✅ If flag is **ON**, a **"Test Barcode"** entry appears.
   - ❌ If flag is **OFF**, the entry is **not** shown.
3. Tap **Test Barcode** → ✅ the screen **opens** and **downloads this store's barcode list**
   (roughly 769 items in a real store). Downloads take ~2 seconds; results are then instant (local
   cache, no signal needed).
4. ✅ **Last five scans** stay on screen, most recent first, in memory only. Leave the screen →
   they vanish.
5. ✅ **Pull to refresh** re-downloads the barcode list mid-walk.
6. **Scan flow is Done-gated, not continuous:** tap **Start scanning** → camera opens → scan **one**
   barcode → camera closes automatically and the result card appears on the landing screen → picker
   reviews it → taps **"Done — scan next"** on that (newest) card → camera reopens for the next scan.
   - ✅ The camera does **not** stay open firing off scan after scan — every scan needs its own
     Done tap before the next one can happen. This gives the picker time to actually read each
     result instead of the camera racing ahead.
   - ✅ While a scan's server lookup is still pending (spinner card "Checking last scan…"), the
     **Start scanning** button is hidden — it only comes back once that card resolves, so the
     picker can't kick off a second scan whose result would misleadingly outrank the one still
     in flight.

#### Known barcode
1. Scan a barcode you know is in the list (any item the store stocks).
   - ✅ Result appears **instantly** (no network needed); shows **product name, image, weight + unit,
     MRP, and Qty** (stock quantity — e.g. "Qty: 12"). ✅ If the backend has no quantity data for
     that item, it shows **"Qty: —"** (dash), not a misleading "Qty: 0" (0 is a real "confirmed no
     stock" value, "—" means "unknown").
   - ✅ **Shelf location shows only when it is a real value** (e.g. `A3`, `D6`). Hidden for:
     `DefaultShelf1` (the placeholder on ~1,296 items), empty/blank (110 items). Only ~174 items
     have a genuine shelf code. (Because shelf is often wrong/empty in production, hiding it avoids
     misinformation.)
   - ✅ Tap **"Done — scan next"** on the card → camera reopens for the next scan.

#### Unknown barcode (never existed)
1. Scan a barcode that is **not** in the system.
   - ✅ After the server checks, a clear **"Not recognised"** message appears.
   - ✅ **One tone only** — a distinct error tone (not a success beep followed by an error tone).
     The camera itself stays silent on capture in this tool; the app decides success vs error
     once it knows the actual result, so the picker never hears a misleading "success" beep for
     a barcode that turns out unknown or fails to look up.

#### Barcode added *after* the download
1. An item is **added to the system** (new item in catalog). Its barcode is added to the master
   list.
2. A picker has already downloaded the list (old snapshot). Then they scan the **new item's** barcode.
   - ✅ The app asks the server once. ✅ Server finds it and shows the result (not wrongly reported
     as unknown).
   - Note: it is **not** cached into the local list — next refresh re-downloads and includes it.

#### No signal
1. Picker is walking in a basement or area with **no network**.
   - ✅ Scan a **known barcode** → result appears instantly (local list, no network needed).
   - ✅ Scan an **unknown** barcode → instead of false "Not recognised", a clear **"Couldn't check online"** appears (picker knows it's a network fault, not that the barcode is genuinely unknown).

#### Unbarcoded stock
> Note: about **half** of all items have no barcode on file; only `~400 of ~800` items carry one.
1. Walk past / try to scan a shelf section with **unbarcoded stock** (common in the store).
   - ✅ Scanning empty air → nothing matches (expected). Tester should move on; unbarcoded stock is
     normal and expected, not a fault.

#### Access control
1. **Flag is OFF** for a picker. No Test Barcode entry in Settings → Tools.
2. Manually call the backend API (`GET /picking/test-barcode/list` or similar) as that picker.
   - ✅ Returns **403** (forbidden). The server is the security boundary, not just the UI.
3. **Admin enables the flag**, saves. Picker's app is **still open** (doesn't need to logout/re-login).
4. Picker brings app to foreground, goes back to **Settings → Tools**.
   - ✅ **"Test Barcode"** now appears **immediately**. (The menu list refreshes on return from
     settings or re-fetches the flag.)

#### Store isolation
1. A picker is assigned to **Store A**. Open Test Barcode and scan a barcode.
   - ✅ Only **Store A's items** appear; results are instant.
   - ✅ Scan a barcode for an item in **Store B** (a different store).
   - ❌ Store B's item is **never** returned (picker only sees their assigned store's catalog).

#### Security notes
- ✅ **Cost price is never shown** — even in this tool. A picker has no need for cost data.
- ✅ Results are **read-only** — no pick recorded, no stock changed. A picker cannot adjust
  anything from this screen.

#### Deployment requirements
- **Backend:** API endpoint for downloading the store's barcode list (~769 items, ~2s download), the single-item fallback lookup when a barcode is not in the cached list, and the permission check (only pickers with the flag can access).
- **Admin:** the **"Test Barcode"** checkbox on the Pickers edit form, with the helper text "Lets this picker scan any barcode to check it against the catalogue. View only — no stock changes."
- **Picker app build:** new release (app store) to ship the Test Barcode tool screen, the Settings → Tools menu entry, barcode-list download + caching, local scan matching, pull-to-refresh, and the three-outcome UI (Found / Not recognised / Couldn't check).

---

### U. Shelf location in Admin Order details  (feat: admin FE only, no backend change)
- ✅ Open an order (Orders → Order #HP…) → under an item's brand/weight line a chip "Shelf AG72" shows for items with a real shelf code.
- ✅ Items whose shelf is blank or the placeholder "DefaultShelf1" (any case) show no chip and no empty gap.
- ❌ Chip must never read "Shelf DefaultShelf1" or "Shelf undefined".

## Negative / edge cases to confirm
- **Partial above required** → **+** disabled; server 400 if forced.
- **Pick quantity 0** → not possible (min 1).
- **Scan gate on a partial pick** of a *barcoded* line → must scan or override first (400
  without).
- **Undo an OOS line** → no Undo button; server returns **409** if called directly.
- **Undo after Complete** → not offered; server **409** (task no longer in progress).
- **Another picker** acting on your claimed task → **403**.
- **Mark OOS on an already-picked line** (or vice-versa) → **409**.
- **Mixed order**: one line OOS (red), others in-stock (normal) → visually distinct.
- **Empty states**: "No orders waiting", "You have no active pickings", "No completed
  pickings yet".
- **(Test Barcode) Flag ON, app too old** → app doesn't have the feature, so no entry in Settings → Tools (expected; picker app store build is needed).
- **(Test Barcode) Flag revoked mid-session** → picker is still on the Test Barcode screen; next scan or pull-to-refresh returns **403** and a **"Capability disabled"** or **"Access revoked"** message.
- **(Test Barcode) Scan while offline, then online** → if a barcode is in the local cache (from the last download), it shows instantly (no network call); if not in cache and network comes back, the next scan triggers the server lookup and succeeds.
- **(Test Barcode) Try to edit or note a scan** → no buttons to edit, pick, or comment; results are display-only.

---

## Backend verification (admin panel / DB) — spot checks
| After… | Check |
|---|---|
| **Partial pick** (prepaid) | wallet credited the shortfall; order line qty reduced; `refundedAmount`/`hasPartialRefund` set; item stock = 0; `order_audit_logs` has `order.line.short_pick` |
| **Partial pick** (COD) | order total reduced; no wallet credit; item stock = 0; `order_audit_logs` has `order.line.short_pick` |
| **Out of stock** (prepaid) | item removed from order; wallet refunded full line; item stock = 0; line `oosReason` set; `order_audit_logs` has `order.line.out_of_stock` |
| **Order audit trail** | every picker-driven removal/reduction shows in the admin order modal's **Order Activity** section (and as a row in `order_audit_logs`, `actor.roles: ["picker"]` + reason in `metadata`) |
| **Customer-visible change** (any payment method) | the **order** has an `adjustments[]` entry (`reason` short_pick/out_of_stock, `originalQty`→`newQty`); the **customer app order details** shows the "Changes while preparing your order" card. This is the ONLY in-app record for COD (no refund entry). |
| **Undo a picked line** | task line back to PENDING (`pickedQty` 0, `scanVerified`/override cleared); **no** order/refund change |
| **Complete** | order PICKING → PACKED (all-OOS orders are already CANCELED from §Q) |
| **All items OOS** (Issue 3) | order auto-**CANCELED** on the last OOS; `deliveryOtp` **null**; `price`/`actualOrderValue`/`charges.*` all **0**; pick task COMPLETED; **prepaid** wallet refunded incl. delivery+platform fees; **COD** no refund (`refunds[]` empty) |
| **Cancel an order waiting in the queue** (customer or admin) | its pick task flips **PENDING → CANCELLED** (`pick-tasks`, `status: 3`); the order **leaves Available**; the cron does **not** re-create it. Primary path = `order-status-changed` event; safety net = `pick-task-reconcile` cron (cancels any still-open task whose order is no longer OPEN/PICKING) |
| **Reopen a cancelled order to OPEN** | the same task is **reactivated** to PENDING (`pickerId`/`claimedAt`/`completedAt` cleared, fresh line snapshot) — **not** a second task (unique `orderId`); order reappears in Available |
| **Claim a ghost** (task PENDING but order already cancelled) | claim returns **409 "This order was cancelled and is no longer available."** and the task is **CANCELLED** (self-clean), not released back to the queue |
| **Close a PACKED order** | succeeds (no "Failed to close"); status CLOSED; `invoiceNumber` (`INV-…`) set **post-commit**; customer "Delivered 🎉" push fires **once, after commit** |
| **Any failed/rolled-back status op** (close, assign, cancel) | order keeps its prior status **and** the customer gets **no** push — order-status pushes are queued on the txn session and flushed only after a successful commit (`order-event.utils.js`) |
| **Scan in Test Barcode tool** | **no audit log, no stock change** — picker is checking, not picking. Barcode list is downloaded from backend; unknown barcode triggers a single server lookup; results are purely informational. Zero rows appear in `order_audit_logs` / `pick_tasks` / `item_stock`. |

---

## Troubleshooting
| Symptom | Likely cause |
|---|---|
| Order never appears in Available | Store `pickingEnabled` off, order not OPEN, or wrong `storeId`. A dropped pick task (checkout creates it best-effort) now **self-heals within ~1 min** via the `pick-task-reconcile` cron — any OPEN order on a picking store with no task gets one automatically. If it's still missing after a couple minutes, check `pickingEnabled` + that the cron service is running. |
| **Cancelled order still showing in Available** (taps bounce back "not available") | Pre-fix build: cancelling an order didn't cancel its pick task, so the PENDING task lingered forever (e.g. **HP55349056**). Fixed — cancel now cancels the task (`order-status-changed` → `cancelPickTaskForUnpickableOrder`), the `pick-task-reconcile` cron sweeps stragglers, and claiming a ghost self-cleans it. Already-stuck ghosts clear on the next cron run **or** the moment a picker taps them. |
| Quantity stepper missing on a line | Picker **PR #4** not merged (partial-pick UI) |
| "Pick 3 of 5" returns **400** ("must be between 1 and the required quantity") | Backend **partial-pick PR** not deployed on dev (the `pick` endpoint still requires the full qty) |
| Undo button does nothing / 404 | Backend **PR #96** not deployed on dev (the reset endpoint) |
| OOS reason not shown in history | Backend `oosReason` (PR #95) not deployed on the running dev build |
| Item silently gone from an order, no record | Backend **partial-pick PR** not deployed — order-audit logging for OOS/short-pick ships with it |
| **"Failed to close"** on a packed order + customer still got "Delivered" | Pre-Issue-2 build: invoice number was written inside the close transaction (no session) → conflict; and the push fired from the DB hook before commit. Fixed — invoice gen + pushes now run **post-commit** (`order-event.utils.js`, `order.handler.js`). |
| All-OOS order **stuck in "Preparing"** with an OTP + a ₹2 (fees-only) bill | Pre-Issue-3 build: OOS'ing the last item left the order in PICKING (it only cancelled if the picker tapped Complete, and even then fees/OTP weren't cleared). Fixed — the order now auto-cancels on the last OOS (`cancelEmptiedOrder`). **Already-stuck orders** (e.g. HP70989050) need a one-off resolve: have the picker tap **Complete** (runs the backstop cancel) or cancel from Admin. |
| Scanner opens then closes immediately | Camera permission denied — grant it (Settings → app → Permissions) |
| "Wrong product scanned ✗" on the right item | The item's on-file barcode differs from the physical one — re-enroll via manual entry |
| Nothing in Products Without Scan | Everything was scan-verified (expected) — do an override pick (§I) to populate it |
