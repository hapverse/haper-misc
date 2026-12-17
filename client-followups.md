# Client follow-ups — change tracker

Every backend change that *might* need a matching change in a client app goes here,
with a checklist for **each** client so nothing is missed.

**Clients:** `admin` (ops console) · `web` (customer site) · `android` · `ios` ·
`delivery` (rider app) · `picker` (picker app).

**Status key:** ✅ done · ⏳ to do · ❓ verify (probably nothing) · — not affected

## How to use (new session)
> **GATE PASSED:** the ENTIRE inventory-v2 backend (Phases 0–4) is **done, on `feat/inventory-v2`,
> and DEPLOYED + MIGRATED on dev (`dapi.haper.in`)** — so every endpoint below is **live on dev to
> build and test against.** Prod is still pristine (the user runs prod later). Client work can begin.
> **Order chosen by the user: `admin` first → `android` next → web/ios/picker/delivery later.**

1. Read this whole file (it's self-sufficient — every change, every client, every endpoint is here).
2. Say **"let's do the admin client changes"**. Work the ⏳ items for that client **one at a time**,
   test against `dapi.haper.in`, flip the status to ✅ here as each lands.
3. **Repos:** `haper-admin` (React ops console, on `dev`) · `haper-web` · `haper-android` (Kotlin) ·
   `haper-ios` (Swift) · `haper-picker` · `haper-delivery`. Branch off **`dev`**, PR into **`dev`** (NEVER `main`).
4. **Android/iOS rule:** any NEW field in an item/order/category JSON must be nullable or always-sent,
   or old app versions can crash (memory `android_gson_kotlin_defaults`). Only **CH-5** adds a
   customer-facing field (order line) — everything else is admin-only.

### Discovering exact request/response shapes (so you never need to ask)
- The dev backend is live at `dapi.haper.in` — **call the endpoint and read the JSON** to see the real shape.
- Or read the route + validator + controller in **haper-backend** (`packages/admin/src/routes/<area>/`):
  `router.js` = path + permission, `validator.js` = the exact request body it accepts, `controller.js` = the response.
- Per-change detail + the shipped behaviour: `haper-misc/inventory-v2-design.md` **§11.9–§11.13**.

## Admin build order (recommended)
Do the standalone catalogue/data changes first, then the master that ties them together:
1. **CH-1** global categories (super-admin CRUD + per-store on/off toggle) — foundational.
2. **CH-2** Stock-In batch fields (small, isolated).
3. **CH-3** goods-receipt batch-no + warehouse-stock view (wavg cost/min-expiry) + recall.
4. **CH-4** reservation columns (Available/Reserved/In-transit + free-to-promise) + EXPIRED + **status legends everywhere**.
5. **CH-5** product-COGS / margin report + cross-store toggle + margin = profit/costKnownRevenue.
6. **CH-6** Product Master screen + assign (onboarding) + route catalogue editing to the master (biggest).
7. **CH-7** required serving-warehouse on store create (optional; has a small backend prerequisite).

## Already built — DON'T rebuild (just enhance)
The earlier centralized-inventory feature already shipped these admin screens; the CH blocks **add fields onto them**, they don't build them from scratch:
- Warehouse CRUD + **warehouse-stock list view**, **routing-health** page, **Missing-Barcode filter**.
- **Goods-receipt** form, **stock-transfer** create/dispatch/receive, **replenishment** request/approve/fulfil screens.
- Stock-alert / inventory-group screens.
> If a base screen is missing in `haper-admin`, build the minimal version first, then layer the CH change on top.

---

## CH-1 · Global categories + per-store enable/disable
**Backend:** `feat/inventory-v2` (haper-backend) — committed + pushed; PR into `dev` pending.
**Plain summary:** categories/sub-categories are now ONE shared list for all stores
(not a copy per store). A store's categories appear automatically based on what it
stocks. Only head office (super admin) can create / rename / delete a category; a
store admin can only turn a category **on/off** for their own store.

| Client | What to do | Status |
|---|---|---|
| **admin** | • Drop the "store / add-to-all-stores" picker when creating a category or sub-category — they're global now, so it's one create.<br>• Show **Create / Rename / Delete** for category & sub-category **only to super admin**; hide for store admin & manager (backend now returns 403 for them).<br>• Add a per-store **on/off toggle** on each category for store admins → calls `PATCH /admin/category/:id/store-state` with `{ "enabled": true|false }`.<br>• Category list can show all global categories + this store's item count + the on/off state.<br>• Item add/edit: the category dropdown is just the global list (no per-store filtering). | ✅ done |
| **web** | No code change expected — the customer category & sub-category responses are the **same shape**; categories now show up automatically when the store stocks an item. Just verify browsing + store-switch still work. | ❓ verify |
| **android** | No new fields were added to the category JSON → no Gson crash risk, no change expected. Verify category browse. | ❓ verify |
| **ios** | Same as android — no change expected; verify. | ❓ verify |
| **delivery** | Not affected (riders don't use categories). | — |
| **picker** | Not affected (works on items/tasks, not category management). | — |

**Backend endpoints for clients (CH-1):**
- **NEW** `PATCH /admin/category/:categoryId/store-state` — body `{ enabled: boolean }`,
  needs `x-store-id` — store admin/manager turns a category on/off for the current store.
- Category create / update / delete / activate — now **super-admin only** (others get 403).
- `GET /admin/category/catalog` now returns **`enabledForStore`** per row (added this session so the
  admin toggle can show current on/off honestly; absent/true when there's no store context) alongside
  the existing `itemCount` (per-store) + `subCategoryCount` (global). Note: the catalog validator makes
  `page` **required** and 403s on a missing/invalid query, so the admin always sends `?page=1`.
- Customer `GET /user/home/category` and `/user/home/sub-category/:categoryId` — **same shape**;
  results are membership-based now (a category shows only if the store stocks an item in it).

---

## CH-2 · Store batch ledger / FEFO (inventory-v2 Phase 2A)
**Backend:** `feat/inventory-v2` (haper-backend `bafb1cb`) — committed; PR into `dev` pending.
**Plain summary:** a store's stock is now tracked as dated **batches** (each with its own
cost + expiry) behind a per-store flag (`config.batchesEnabled`, default OFF). Sales
consume the **soonest-to-expire** batch first (FEFO). The app/admin still see ONE number
per item (`quantity`) — batches are internal. **Customer apps see no new fields** (item
JSON is unchanged; `costPrice` stays admin-only). Day-one numbers are identical to today.

| Client | What to do | Status |
|---|---|---|
| **admin** | • Stock-In / Stock-Adjust modal (`PATCH /admin/item/:id/quantity`) **may** add 3 optional fields: `batchNo`, `costPrice`, `expiresAt` (so a received lot records its real cost/expiry). All optional — sending just `quantity` still works.<br>• A **negative** `quantity` now means "adjust down" and is **rejected (400) if it exceeds stock** (previously it could go negative) — surface that error.<br>• Response shape is now `{ acknowledged, matchedCount, modifiedCount, data:{ quantity } }` — read `data.quantity` for the new total if needed.<br>• (Optional, ops) a per-store "batch tracking" toggle if you want to flip `config.batchesEnabled` from the UI; otherwise it's set by ops during rollout. | ✅ done (batch toggle deferred to ops) |
| **web** | No change — item/cart/order JSON unchanged. Verify normal browse/checkout. | ❓ verify |
| **android** | No new item/order JSON fields → no Gson risk. Verify. | ❓ verify |
| **ios** | Same — no change expected; verify. | ❓ verify |
| **delivery** | Not affected. | — |
| **picker** | Not affected — pick-confirm still returns the new `quantity`; out-of-stock still zeroes the item (now batch-aware internally, same response). | ❓ verify |

**Backend endpoints for clients (CH-2):**
- `PATCH /admin/item/:itemId/quantity` — now also accepts optional `batchNo` (string), `costPrice` (number), `expiresAt` (ISO date); `quantity` may be negative (guarded). Response shape noted above.

---

## CH-3 · Warehouse batches + goods-receipt + transfer batch flow + recall (inventory-v2 Phase 2B)
**Backend:** `feat/inventory-v2` (haper-backend `dfe50d7`) — committed; PR into `dev` pending.
**Plain summary:** the warehouse also tracks dated batches now (behind `warehouse.batchesEnabled`,
default OFF). A goods-receipt creates a real batch (with `batchNo`); a transfer dispatch picks
the soonest-expiry lots and **carries their real cost + expiry into the receiving store** (instead
of guessing an average). Warehouse cost is now a **weighted average** and expiry the **earliest open
lot** (fixes the old last-cost-overwrite + false near-expiry). Recall is a batch **HOLD/RECALL** flag
+ a "which stores got batch X" lookup. All admin/warehouse-side — **no customer-app impact.**

| Client | What to do | Status |
|---|---|---|
| **admin** | • Goods-receipt (`POST /admin/procurement/receive`): surface a per-line **batch-no** field (auto / supplier-printed / manual) alongside the existing cost + expiry (re-receiving the same `batchNo` merges).<br>• Warehouse stock view: `costPrice` is now weighted-avg, `expiresAt` is the earliest open lot — labels/tooltips can say so. Optionally a per-row "view batches" drill-down.<br>• Transfer detail: each line now carries `batchAllocations: [{batchNo, qty, costPrice, expiresAt}]` (the lots shipped) — show if useful.<br>• Stock-movement/ledger views now have real `batchNo` + `iId` fields (was free-text note).<br>• **Recall** UI: trace a batch via `GET /admin/procurement/batch/:batchNo` (lists warehouses + stores holding it) and quarantine/re-instate a lot via `PATCH /admin/procurement/batch/status` (HOLD / RECALL / AVAILABLE). **Backend route now built.**<br>• (Optional, ops) per-warehouse "batch tracking" toggle for `warehouse.batchesEnabled`. | ✅ done (warehouse batch-flag toggle deferred to ops) |
| **web** | Not affected (warehouse/transfer are internal). | — |
| **android** | Not affected — `batchAllocations` is on the warehouse→store **transfer** line, not the customer order. No Gson risk. | — |
| **ios** | Same — not affected. | — |
| **delivery** | Not affected. | — |
| **picker** | Not affected. | — |

**Backend notes (CH-3):**
- `POST /admin/procurement/receive` — `items[].batchNumber` / `costPrice` / `expiresAt` already accepted; now they create/merge a real `warehouse_batch`.
- Transfer responses: `items[].batchAllocations[]` (new, default `[]`). `stock-movements`: new `batchNo` + `iId`.
- **Recall endpoints (built):** `GET /admin/procurement/batch/:batchNo` (trace) and `PATCH /admin/procurement/batch/status` (body `{ location: "warehouse"|"store", batchNo, status, warehouseId?, sku?, itemId? }`). Warehouse roles only (`view_ledger` to trace, `warehouse.manage` to set).

---

## CH-4 · Reservation buckets + free-to-promise + auto-expiry (inventory-v2 Phase 2C)
**Backend:** `feat/inventory-v2` (haper-backend `a95116c`) — committed; PR into `dev` pending.
**Plain summary:** warehouse stock now has two extra counters — **Reserved** (approved, not yet shipped)
and **In-transit** (shipped, not yet received). **Free-to-promise = Available − Reserved** is now
**enforced on the server**: approving more than is free is **rejected**. A reservation that sits
approved-but-unshipped for >7 days is auto-released and the request marked **EXPIRED**. Admin/warehouse-side only.

| Client | What to do | Status |
|---|---|---|
| **admin** | • Warehouse stock view: show **Available / Reserved / In-transit** columns + **Free-to-promise (Available − Reserved)** (new fields `reservedQty`, `inTransitQty` on warehouse-stock rows).<br>• Replenishment **approve** screen: it now **enforces** free-to-promise — `POST /admin/replenishment/:id/approve` returns **400** if the approved qty exceeds it (previously always succeeded). Show free-to-promise per line and handle the 400 gracefully.<br>• Replenishment status legend gains **EXPIRED** (auto-released stale approval; can be re-raised).<br>• **Status legends everywhere** (standing UX rule): Available/Reserved/In-transit, Free-to-promise, batch AVAILABLE/HOLD/RECALL, replenishment PENDING/APPROVED/PARTIALLY_APPROVED/FULFILLED/REJECTED/CANCELLED/**EXPIRED**, transfer CREATED/DISPATCHED/RECEIVED/CANCELLED.<br>• The old `GET /admin/replenishment/committed` hint still works but is superseded by `reservedQty` — can switch the screen to the real bucket. | ✅ done (switched approve to real reservedQty) |
| **web** | Not affected. | — |
| **android** | Not affected. | — |
| **ios** | Not affected. | — |
| **delivery** | Not affected. | — |
| **picker** | Not affected. | — |

**Backend notes (CH-4):**
- Warehouse-stock rows: new `reservedQty`, `inTransitQty` (additive; `availableQty` unchanged). Free-to-promise = `availableQty − reservedQty`.
- `POST /admin/replenishment/:id/approve` — now **400** on over-commit (reserves atomically).
- New replenishment status `EXPIRED`; nightly auto-expiry cron releases stale reservations.

---

## CH-5 · Per-batch COGS on order lines + cross-store reporting (inventory-v2 Phase 3)
**Backend:** `feat/inventory-v2` (haper-backend `420eae8` 3A, `329ccc2` 3B, + 3C) — committed; PR into `dev` pending.
**Plain summary:** each **order line** now records the TRUE cost of the stock sold (the FEFO lots
consumed) via two new fields — `iId` (the cross-store product id) and `batchAllocations`
(`[{batchNo, qty, costPrice}]`). Profit/margin now reads that real cost and **never fakes a 0% margin**
for a no-cost line (it flags it instead). Reports can roll the **same product up across all stores**.
**This is the FIRST change that touches the customer-facing ORDER JSON** → the Android/iOS decoding rule applies.

| Client | What to do | Status |
|---|---|---|
| **admin** | • New report `GET /admin/analytics/product-cogs` (revenue-gated): margin/COGS **by product** — `unitsSold`, `revenue`, `cogs`, `grossProfit`, `marginPct`, `costUnknownUnits`. Add a screen/table; support a **per-store ↔ all-stores** toggle (`?crossStore=true`, or super admin with no store).<br>• Best-sellers (`/analytics/item-frequency`) gains the same `?crossStore=true` toggle (merge a product across stores).<br>• Profit dashboard: a new `costKnownRevenue` is returned — compute **margin% = profit / costKnownRevenue** (NOT profit / revenue), and surface `revenue − costKnownRevenue` as **"₹X revenue has unknown cost"** instead of showing 0% margin.<br>• (Optional) order detail can show the per-line `batchAllocations` (which lots, at what cost) for COGS drill-down. | ✅ done (order-line batchAllocations drill-down deferred — optional) |
| **web** | Order history/detail JSON now has extra line fields (`iId`, `batchAllocations`). The site doesn't need them — just **verify it ignores unknown fields** (JS does by default). No change expected. | ❓ verify |
| **android** | **CRITICAL (Gson):** old orders have NO `iId`/`batchAllocations` → if you DECLARE them as non-null Kotlin fields, Gson decodes missing → null → crash (see `android_gson_kotlin_defaults`). The app **doesn't need these COGS fields** → simplest + safest is to **NOT add them to the Order model** (Gson silently ignores unknown JSON keys). If you ever do add them, make them **nullable** (`iId: String?`, `batchAllocations: List<…>? = null`). Verify order history/detail still parse. | ⏳ verify/guard |
| **ios** | Same as android (Codable): don't add the new line fields, or make them optional. Verify order parsing. | ⏳ verify/guard |
| **delivery** | Order lines it receives now carry the new internal fields — rider app doesn't read them; same "ignore / don't add as non-null" rule. Verify order parse. | ❓ verify |
| **picker** | Same — picker reads order items; the new COGS fields are internal. Verify pick-list/order parse. | ❓ verify |

**Backend notes (CH-5):**
- Order line: `iId` (string, default ""), `batchAllocations: [{batchNo, qty, costPrice}]` (default []) — both always emitted.
- Profit responses (`/analytics/profit`): new `costKnownRevenue` on each bucket. Snapshot schema adds it (default 0).
- New `GET /admin/analytics/product-cogs` (revenue-gated) + `?crossStore=true` on `/analytics/item-frequency`.
- **Admin nuance (verified in controller):** `product-cogs` resolves the store from `?storeId` OR the `x-store-id` header, and forces `crossStore` whenever there's NO store — so its per-store↔all-stores is driven by the **top store switcher**, a separate checkbox would be a no-op (the admin uses the switcher + a mode banner). `item-frequency`'s `crossStore` is an **independent** flag (does NOT auto-merge when no store), so it gets a real "merge across stores" toggle shown only in all-stores mode. `product-cogs` rows also include `costKnownRevenue`; `marginPct` is `null` when no cost was known.

---

## CH-6 · Product master + central catalogue editing + onboarding (inventory-v2 Phase 4)
**Backend:** `feat/inventory-v2` (haper-backend `10ee6b8` 4A, `47b05c4` 4B, `faa0280` 4C) — committed; PR into `dev` pending.
**Plain summary:** there's now ONE shared **product master** per product (keyed by `iId`). The catalogue/display
fields (name, brand, images, unit, weight, description, tags, GST, category) live on the master; each store's
item is a **projection** that copies them. **Edit the master once → it fans out to every store.** Onboarding a
store to a product is now "assign it" (creates a qty-0 item). All admin-side — **customer apps unaffected.**

| Client | What to do | Status |
|---|---|---|
| **admin** | • New **Product Master** screen (`/admin/product`): list/detail + **super-admin** create/edit/discontinue. Editing display fields here fans out to all stores.<br>• **Assign** UI: `POST /admin/product/:id/assign` `{ storeIds: [...] \| "ALL", price, sellingPrice, lowQty }` — multi-store picker (+ ALL) to onboard a product as qty-0 projections (reports assigned/skipped). This **replaces** clone-based onboarding.<br>• **Item edit form must change:** for a materialised item, **display fields are read-only for store admins** (the backend 403s a genuine display change by a non-super-admin) and editing them as super-admin **changes every store**. Move name/brand/images/unit/weight/description/tags/GST/category editing to the **product master**; the per-store item form keeps only price/sellingPrice/costPrice/lowQty/maxStock/reorderQty/location/status/popular/barcode/stock. (`categoryId` is now optional on item edit.)<br>• Surface "this is shared — edit the product" affordance on the item form. | ✅ done |
| **web** | Not affected — customer item/cart/order JSON shape unchanged (items still carry their denormalised display fields). Verify browse/checkout. | ❓ verify |
| **android** | Not affected — no item/order JSON shape change (display fields still on the item, just sourced from the master). No Gson risk. Verify. | ❓ verify |
| **ios** | Same — not affected; verify. | ❓ verify |
| **delivery** | Not affected. | — |
| **picker** | Not affected. | — |

**Backend notes (CH-6):**
- `GET/POST/PATCH /admin/product` (super-admin CRUD), `POST /admin/product/:id/assign`, `PATCH /admin/product/:id/status`.
- Item edit (`PUT /admin/item/:id`): a genuine display-field change on a materialised item → routed to master (super-admin) or **403** (store admin); per-store fields unchanged. `categoryId` now optional.
- `items.brand`/`items.weight` no longer required at the schema (default ""); the add validator still requires what it did.
- **Admin note:** the product master endpoints are **JSON-only** (`images` is an array of URL strings — there's no multipart upload on `/admin/product`). The admin Product Master form therefore edits images as **URLs** (existing masters already carry their migrated S3 URLs); true file-upload for the master is deferred (add an upload route + multipart later if needed). `unit` must be one of the stored values (`unit(s)`/`ml`/`L`/`kg`/`g`). `PATCH /admin/product/:id` returns `syncedItems` (how many store projections it fanned out to).
- **Single-creation-path follow-up (2026-06-29):** the redundant **Add New Item** button on the Items screen was removed (PR hapverse/haper-admin#73 → `dev`) so products are created **only** via Product Master → Add Product → Assign. The Items screen stays edit-only (per-store price/stock/location/barcode). Backend `POST /admin/item` left intact (no longer reached from the UI) — can be role-locked later. Trade-off accepted: single-store add is now two steps (Add Product → Assign to that store).

---

## CH-7 · Required serving-warehouse on store create (inventory-v2 P9) — ✅ DONE (backend + admin)
**Backend:** ✅ **built on `feat/inventory-v2`** — store-create now requires an **active** `servingWarehouseId`
(400 otherwise); update validates an active one when set (clearing allowed). `/admin/warehouse/routing-health`
still flags any legacy stores without a resolvable warehouse. Region is now a fallback label only.
**Plain summary:** when creating a store, the admin must pick the warehouse that supplies it. Any **active** warehouse
is allowed (cross-region / cross-state is fine — region becomes just a label/fallback).

| Client | What to do | Status |
|---|---|---|
| **backend (do FIRST)** | Enforce a valid **active** `servingWarehouseId` on the **store-create** endpoint (haper-backend `packages/admin/src/routes/store/controller.js` — controller, **not** the Mongoose schema, so model-level `generateStore()` in tests stays valid). On update, a serving warehouse being SET must be active (clearing to null allowed). Added tests. | ✅ done (feat/inventory-v2) |
| **admin** | StoreModal (create/edit): the **Serving warehouse** dropdown (active warehouses, `GET /admin/warehouse`) is now **required on create** (submit blocked + client guard); region relabelled as a fallback only. Edit keeps it optional (reassign/clear). Pairs with the routing-health page (already exists). | ✅ done |
| **web / android / ios / delivery / picker** | Not affected (serving-warehouse is internal supply routing). | — |

**Decide:** P9 is a robustness nicety, not required for correctness (region fallback + routing-health already cover gaps).
Skip it if you don't need hard enforcement yet; the rest of CH-1…6 is independent of it.

---

## Android client — QA findings & open items (session 2026-06-27)
**What this is:** a full customer-flow QA pass of **haper-android** (Kotlin, on `dev`) against the
inventory-v2 backend (`feat/inventory-v2`, live on `dapi.haper.in`). Each screen was traced into the real
backend code to check (a) Gson decode-safety of new/missing JSON fields and (b) store-identity correctness.
**No code was changed this session.** This block is the resume point — come back and work the OPEN items below.
Gson rule throughout: memory `android_gson_kotlin_defaults` (plain `GsonBuilder().setLenient().create()`,
no Kotlin adapter → a missing JSON key decodes to `null` even when the Kotlin field has a default).

### Verified SAFE — no Android change needed (decode-safety confirmed this session)
- **CH-1 categories / CH-2 item-cart-order / CH-6 product-master:** no JSON shape change. `CategoryModel`,
  `SubCategoryModel`, `ItemModel` unchanged; existing `ApiContractTest.kt` cases already cover their decode.
- **CH-5 order-line COGS fields:** the order line `OrderItem` (`OrderModels.kt:181`) declares **neither**
  `iId` nor `batchAllocations`; the names appear nowhere in the app (grep clean). Gson silently drops unknown
  keys, so both new orders (which now emit `iId:""` + `batchAllocations:[]`, schema `orders.schema.js:47-78`)
  and old orders (which omit them) decode fine. **Do NOT add these fields to the model.**
- **Checkout cannot leak across stores:** backend `CartRepository.getById` AND `ItemRepository.getDetail`
  both filter by `storeId` (`item.repository.js:364`), so a foreign-store item can never be sold from the
  wrong store — it throws "Item no longer available" instead. No data-corruption path.
- **CH-3 / CH-4** (warehouse batches, reservations): admin/warehouse-only → Android not affected.

### OPEN items — come back to these (priority order)
| # | Pri | Item | Detail / what to do |
|---|---|---|---|
| **A1** | 🔴 high | **Harden `refunds` against the Gson NPE (real crash risk).** | The server-side `normalizeRefundFields` that the memory says always re-emits `refunds`/`refundedAmount`/`hasPartialRefund` **no longer exists anywhere in haper-backend** (grep-confirmed; the one-time backfill script is also gone). Reads use `.lean()`, so schema defaults are NOT re-applied on read. `OrderDetailScreen.kt:664` does `order.refunds.isNotEmpty()` on a **non-null** `List` (`OrderModels.kt:82`) → any order returned without the key NPE-crashes the detail screen (the original "BH…" bug). **Fix (small):** make the model defensive — `refunds: List<OrderRefund>? = null` + read `order.refunds?.isNotEmpty() == true`. Also verify dev order data still carries the field. Pre-existing (not caused by inventory-v2), but it's the only true crash risk found. |
| **A2** | ✅ rec | **Add CH-5 regression test (permanent guard).** | CH-5 is safe only by *omission* — nothing stops a future edit from adding `iId`/`batchAllocations` as non-null and reviving the crash class. Add ~2 cases to `ApiContractTest.kt`: order **list** + order **detail** whose `items[]` carry `iId` + `batchAllocations:[{batchNo,qty,costPrice}]`, asserting clean decode + the app's real fields (`quantity`/`salePrice`/`itemId`) still read. Test-only, no production change. |
| **A3** | ⚠️ med | **Store-switch cart UX (P15 not fully built).** | Backend cart is **store-LOCKED** (pre-existing guard `cart.storeId !== storeId → null`, on `dev` since 2026-03-21). Android cart has **no `iId`** → it can't be store-portable. Two gaps, both newly visible once Chapra opens: (1) switching stores with items in cart shows an **empty cart with no message** (design P15 wanted "removed — not available at this store"); (2) low-likelihood "poisoned cart" — items added while a foreign cart is hidden pile into the stale cart and then **block checkout** in the original store until removed (no bad order placed, just stuck). **Fix:** on store switch, clear the local cart + tell the user; optionally backend `add` starts a fresh cart when the active store differs. Low urgency while stores are geographically far apart. |

### Housekeeping noticed (not Android code)
- Memory **`android_gson_kotlin_defaults` is partly stale**: it states the backend always re-emits `refunds`
  via `normalizeRefundFields` in the user order controller — that function has since been **deleted**. Update
  the memory so a future session doesn't trust a guard that's gone (ties to **A1**).

### Status of the Android column above
The android cells in CH-1/CH-2/CH-6 are **verified decode-safe** (see "Verified SAFE" above). CH-5 android = ✅.

### ✅ A1 + A2 SHIPPED (android) + iOS CH-5 (session 2026-06-27)
- **A1 ✅ DONE** (haper-android **PR #31**, branch `feat/inventory-v2-android`) — `Order.refunds` +
  `OrderRefund.items` made **nullable**; `OrderDetailScreen` reads them via `.orEmpty()`. Removes the NPE
  crash on orders that omit `refunds` (Gson doesn't apply Kotlin defaults). Verified: `./gradlew
  :app:testDebugUnitTest --tests "*ApiContractTest"` BUILD SUCCESSFUL.
- **A2 ✅ DONE** (same PR) — `ApiContractTest` now decodes order list + detail with CH-5
  `iId`+`batchAllocations` on the line, and an old order with no `refunds` key.
- **A3 ✅ DONE (all clients)** — store-switch cart (P15). **Root fix in backend** `CartRepository.add`
  (haper-backend **PR #93**, branch `feat/inventory-v2-cart`): when the active store differs from the
  cart's store, the stale cart is **dropped and a fresh one started** for the new store — kills the
  "poisoned cart / stuck checkout" edge for every client (+ user cart test, 21 green). Clients:
  **android PR #31** (shared cart already refetches on switch → badge correct; added a one-time per-store
  toast); **iOS PR #15** (`selectStore` now also refreshes the cart + a per-store notice — it wasn't
  refreshing before); **web** = N/A (no store switcher; single nearest-store session).
- **iOS CH-5 ✅ DONE** (haper-ios **PR #15**, branch `feat/inventory-v2-ios`) — **no model change** (Codable
  already ignores unknown keys + decodes refunds defensively `try? … ?? []`); added decode regression tests.
  Verified: `xcodebuild build-for-testing -sdk iphonesimulator` → TEST BUILD SUCCEEDED (sim runtime out of
  date locally, so tests run in CI). iOS CH-5 cell = ✅; CH-1/CH-2/CH-6 ios still ❓ verify (no shape change).
- **web ✅ verified — no code change needed** — CH-5 order rendering ignores the unknown line fields (JS
  drops unknown keys) and refunds are already guarded with `Array.isArray(order.refunds)` /
  `Array.isArray(r.items)` (`pages/OrderDetail.tsx`), so the android A1 risk doesn't exist on web. P15 N/A
  (no store switcher — `setStoreId` only set once to the nearest store). CH-1/2/6 = same JSON shapes.

---

## Admin / operator QA findings — super-admin + store-admin walkthrough (session 2026-06-27)
**What this is:** a real-world operator QA pass of **haper-admin** (`feat/inventory-v2-admin`, **merged to dev
+ deployed at damin.haper.in**) against the backend (`feat/inventory-v2`, **deployed at dapi.haper.in**). Walked
the actual "open a 2nd store (Chapra) → build catalog → stock warehouse → transfer to store → sell → report →
recall" lifecycle, tracing each step into real admin + backend code. **No code changed.** This is the resume point.

**Deployment is LIVE on dev — verified** (credential-free route probes, 2026-06-27): every new route returns
`401` (deployed + auth-gated) — `/admin/product`, `/admin/analytics/product-cogs`, `/admin/category/catalog`,
`/admin/warehouse/routing-health`, `/admin/procurement/batch/:no` — a non-existent route returns `404`, and the
admin SPA at damin.haper.in returns `200`. So CH-1 `enabledForStore` + CH-7 enforcement ARE live (earlier
"not redeployed" caveat is RESOLVED). **Authenticated end-to-end flows were NOT click-tested** (no admin creds;
won't fetch per rules) — findings are from code trace + route-liveness. **Dev is fully migrated and live.**

### Verified WORKING (operator features, code-traced)
CH-1 global categories + per-store toggle · CH-2 stock-in/adjust batch fields + clean over-adjust 400 ·
CH-3 goods-receipt per-line batch (merge on re-receive) + transfer FEFO dispatch/receive carrying real cost/expiry
+ **Recall** trace + HOLD/RECALL/AVAILABLE · CH-4 replenishment approve enforces **free-to-promise** (400 + warning
+ "fill to free") + EXPIRED + **status legends everywhere** · CH-5 **Product-COGS** page (units/revenue/cogs/margin
/cost-unknown) + profit margin = profit ÷ **costKnownRevenue** + best-sellers cross-store toggle · CH-6 Product
Master CRUD + multi-store **Assign** (+ALL) + item display-field gating · CH-7 required serving-warehouse + routing-health.

### OPEN items — operator gaps / new changes needed (priority order)
| # | Pri | Item | Detail / what to do |
|---|---|---|---|
| **B1** | 🔴 high | **No UI to turn batch tracking ON (store + warehouse).** | Batches are gated behind `store.config.batchesEnabled` + `warehouse.batchesEnabled`, both default **OFF**, and `batchesEnabled` appears **nowhere** in `haper-admin/src` (grep-confirmed empty). So an operator types batchNo/cost/expiry into goods-receipt/stock-in and the backend **silently ignores it** (legacy flat-qty path) until someone flips the flag in the DB. The entire Phase-2 batch investment (FEFO, per-lot cost/expiry, true COGS) is inert until then. **Needed:** a "batch tracking" toggle on the Store edit modal (`config.batchesEnabled`) + Warehouse form (`warehouse.batchesEnabled`), with the rollout order enforced (warehouse flag first, seed batches, then store flag — a sale in the gap drifts the legacy batch). Was deliberately "deferred to ops"; for real rollout it's the #1 gap. |
| **B2** | 🔴 high | **Product images are URL-only — no upload.** | `ProductModal.tsx:157` is a `https://…` text box; backend `/admin/product` is JSON-only (no multipart). Onboarding a real catalog (100s of products) means hosting every image elsewhere and pasting URLs one-by-one — unusable for store staff. **Needed:** a multipart upload route on `/admin/product` + a file-upload widget on the master form. |
| **B3** | 🟠 med | **Super-admin "All Stores" mode can't create an item.** (medium confidence — verify on damin) | `ItemModal` sends no `storeIds` and reads no `activeStoreId` — it relies only on the `x-store-id` header. In All-Stores mode that header is absent → backend 400 "Store context required", with no store picker in the add form. **Needed:** a store picker (or "assign after create") in the item add form for super admin, OR require selecting a store first with a clear hint. |
| **B4** | 🟡 low | **No bulk category/sub-category create.** | One modal at a time; a new store's ~20–50 categories + 100+ sub-categories is tedious/error-prone. **Needed (nice-to-have):** CSV/bulk create. |
| **B5** | 🟡 low | **Stock views have no per-batch drill-down or near-expiry flag.** | Warehouse/store stock shows one aggregate `expiresAt`, not "LOT-A Dec vs LOT-B Nov", and no "⚠ expires in 3 days" colour. Blind FEFO/reorder planning once batches are on. **Needed:** per-row "view batches" drill-down + near-expiry colour coding. |
| **B6** | 🟡 note | **Per-store custom item image is overwritten on master edit.** (by design) | Master→item sync is one-way, so a store-uploaded image vanishes when HQ edits the product. Intended (display fields are shared) — but **add a warning** on the master edit form so HQ knows it fans out. |
| **B7** | ⏳ future | **Interstate GST / e-way bill / per-state GSTIN absent.** | Fine now (Bihar WH → Bihar stores). Blocks a Bihar-WH → Jharkhand-store transfer when multi-state. Correctly deferred (design §9) — list for the multi-state expansion. |

### Recommended order
1. **B1** batch toggle (else the batch feature stays off in real use). 2. **B2** image upload (before onboarding a real catalog). 3. **B3** all-stores item create. 4. Backlog: **B4/B5/B6**. 5. **B7** when going multi-state.

### ✅ Status — fixes shipped (session 2026-06-27, branch `feat/inventory-v2-admin-gaps`)
Built on `feat/inventory-v2-admin-gaps` (off `origin/dev`) in **haper-backend PR #90** + **haper-admin PR #68**
(into `dev`, **not merged** — user merges). Verified: backend **282** tests green across all changed areas;
admin `tsc -b` clean + **60** vitest + `vite build` ok.
- **B1 ✅ DONE** — batch-tracking toggle on the Store modal + Warehouse form (super-admin). Backend accepts
  `batchesEnabled` on store/warehouse create+update and **seeds LEGACY batches on enable** (idempotent
  `seedStore`/`seedWarehouse`) so flipping it on can't break the first FEFO sale/dispatch; gate cache reset.
- **B2 ✅ DONE** — `POST /admin/product/upload-image` (reuses the item S3 pipeline) + an **Upload image**
  control in ProductModal (device upload + URL paste).
- **B3 ✅ DONE** — item-add accepts `storeIds` as array **or** comma-string; ItemModal shows a required
  **Add to store** picker in All-Stores mode.
- **B5 ✅ DONE (warehouse)** — `GET /admin/warehouse/:id/stock/:sku/batches` + near-expiry colour on the
  warehouse stock list + a **Batches (lots)** table in the stock detail modal. *(Store-item batch drill-down
  not built — the store items list has no expiry column; follow-up if needed.)*
- **B6 ✅ DONE** — already present (ProductModal/ItemModal warn that catalogue edits fan out to every store). Verified.
- **B4 ⏭️ DEFERRED (by decision)** — category/sub-category icons are `required` **and customer-facing**, so a
  names-only bulk create would ship broken/placeholder icons to the storefront; a clean bulk flow needs an icon
  per row (≈ no savings over single-create). Left for a product decision.
- **B7 ⏳ future** — interstate GST, unchanged (multi-state only).

---

## Warehouse-manager QA findings — warehouse_manager + warehouse_staff walkthrough (session 2026-06-27)
**What this is:** a third operator QA pass of **haper-admin** (on `feat/inventory-v2-admin-gaps`) + its
backend, this time from the **warehouse_manager / warehouse_staff** persona (the personas the A-/B- passes
didn't cover). Walked every screen those roles reach — Dashboard, Replenishment, Transfers, Stock Ledger,
Batch Recall, Warehouses, Suppliers — and traced each into the real admin + backend code. Findings + fixes
recorded here; the standalone scratch file (`warehouse-manager-test-findings.md`) is folded in and removed.

**Key role facts (verified):** a warehouse role has `warehouse.manage` (manager) or the receive/transfer
subset (staff), and **no assigned store** — `/admin/me` returns `stores: []`. That one fact caused several
of the gaps below (no store switcher → no transfer target, store names render as raw ObjectIds, store
dashboard shows mock data).

### Findings → fixes (all shipped this session unless noted)
| # | Pri | Finding | Fix | Commit(s) |
|---|---|---|---|---|
| 1 | 🔴 | Login lands on the **mock "Store Admin" sales cockpit** (warehouse role is 403 on every analytics endpoint → silent fallback to mock data) | Dedicated **Warehouse dashboard** — real counts (requests waiting, to dispatch, in-transit, low/expiring, today's receipts) from endpoints the role already has; `/admin/me` now returns the assigned warehouse for the scope label | admin `545b472`; be `2bd207d` (me-field) |
| 2 | 🔴 | **Can't create a push transfer** — modal needs the store switcher, which warehouse roles don't have (`storeId` never set → dead end) | **Target-store dropdown** in New-transfer (`GET /admin/warehouse/:id/stores`) + item search **scoped to the chosen store** | admin `84a2ddd`; be `5351a04` |
| 3 | 🔴 | **No way to write off / adjust warehouse stock** (damage / expiry / count) — stock only ever goes up | **Write-off / adjust** action in stock detail → `POST /admin/warehouse/:id/stock/:sku/write-off` (txn, FEFO-aware, always writes a ledger row) | be `6224778`; admin `f513aac` |
| 4 | 🟠 | Stores show as **raw ObjectIds** on transfers / pick slip / recall; no Store column | Store names **denormalized** onto the transfer list + a **Store column** + name on the pick slip | admin `84a2ddd`; be `5351a04` |
| 5 | 🟠 | Reorder points (low/max/reorder) are **view-only** (PATCH endpoint existed, UI never called it) | **Editable reorder policy** in stock detail (wires the existing endpoint) | admin `6e3737c` |
| 6 | 🟠 | Reject / partial-approve gives the store **no reason** | **Reject reason** prompt + **approve note**; persisted + shown to the store | be `bf6c396`; admin `27846fd`, `393f019` |
| 7 | 🟠 | Approve screen shows **blank availability** past 200 SKUs (page-1 only) | Approve fetches availability for **exactly the requested SKUs** (`?skus=`) | be `6224778`; admin `f513aac` |
| 8 | 🟡 | **warehouse_staff can't view warehouses/stock/suppliers** (read gated on `manage`) → can't even reach goods-receipt | Read gates relaxed to **any warehouse role**; mutations stay on `manage` | be `2bd207d` |
| 9 | 🟡 | Buttons gated by **role** not **permission** → staff see New/Edit/Delete + Approve/Reject/Fulfil that 403 | Buttons **permission-gated** to match the backend | admin `2399299` |
| 10 | ⚪ | Goods-receipt accepts **₹0 cost** silently (poisons weighted-avg cost / COGS) | **Warns on ₹0 cost** | admin `6e3737c` |
| 11 | ⚪ | Goods-receipt accepts a **past expiry** silently | **Warns on past expiry** | admin `6e3737c` |
| 12 | ⚪ | Batch Recall needs the **exact batch no.** typed — no browse / "all held/recalled/expiring" view | ⏳ **Deferred** — needs a new batch-by-status list endpoint (trace-by-batchNo + per-SKU lots already exist) | — |
| 13 | ⚪ | No **CSV export** of warehouse stock (stock-take / audit) | **Stock CSV export** on the warehouse stock table | admin `545b472` |
| 14 | ⚪ | Top-bar 🔔 **bell is a dead button** | ⏳ **Deferred** — cross-role, no notification backend yet | — |
| 15 | ⚪ | The assigned **warehouse is never named** in the UI; role can open other warehouses | Addressed by #1 (dashboard names the warehouse via the new me-field). Cross-warehouse access review left as a note | be `2bd207d` |

### ✅ Status — fixes shipped (branch `feat/inventory-v2-admin-gaps`)
All blockers + medium + role-separation + the two low-risk polish items are **done** on
`feat/inventory-v2-admin-gaps` (haper-backend + haper-admin, into `dev`, **not merged** — user merges).
**Deferred by decision:** #12 (recall browse), #14 (dead bell). #15 partially (warehouse named on the dashboard).
**Verification:** the touched backend suites are green, incl. a complementary write-off test
(`warehouse-writeoff.test.js`) covering the two paths the parallel `admin-gaps` test misses — the **batch-ledger
FEFO write-off** (txn + FEFO + roll-up) and the **COUNT→MANUAL_ADJUST** reason mapping. Also fixed a
**duplicate `servedStores` object key** (`no-dupe-keys`) that landed in `warehouse/controller.js`. Note: the
full admin suite has an **intermittent isolation flake** in `health.test.js` — one run showed it 401-ing,
a re-run was fully green (37 suites / 715 tests) and it passes **16/16 in isolation**; the failing case is
unrelated to any warehouse-manager change. Pre-existing, worth a separate look.

---

## CH-8 · Customer-visible picking quantity changes (`order.adjustments[]`) — backend + android + ios + web DONE
**Bug:** a picker short-pick / out-of-stock only showed in **Admin → Order Activity**. For a **COD** order
(no refund entry) the customer app showed the new lower quantity with **no indication it had changed** —
the user had no visibility (reported on order **HP50999049**). Push notifications exist but are
fire-and-forget (no in-app inbox), so a missed push left no record.
**Backend:** ✅ on `dev` — new nullable, always-emitted `adjustments[]` on the order
(`itemId, name, originalQty, newQty, reason, note, at`). Written by the picking short-pick + OOS paths
(via `applyItemEdit`'s opt-in `adjustment` param) for **every** payment method — folded into the same
single atomic order write as the refund. Admin edit path unchanged (doesn't pass `adjustment`).
Returned by `getOne`/`getAll` automatically (exclusion projection). Tests in `packages/picking`.
**Plain summary:** the order now carries a durable "what changed during picking" list the customer app reads.

| Client | What to do | Status |
|---|---|---|
| **backend (do FIRST)** | `adjustments[]` on orders schema; record in `shared/utils/order-edit.utils.js` (gated by `adjustment` param); pass it from `packages/picking/.../task/controller.js` short-pick + OOS. Nullable/defaulted = Gson-safe. | ✅ done (dev) |
| **android** | Order model: `adjustments: List<OrderAdjustment>?` (nullable, A1). OrderDetailScreen: "Changes while preparing your order" card (Qty X → Y / Removed + reason), above Wallet refunds. | ✅ done (dev) |
| **ios** | `OrderAdjustment` struct + `adjustments` on `Order` (decode-safe `?? []`); `adjustmentsCard` in OrderDetailView above the refunds card. Builds clean. | ✅ done (dev) |
| **web** | `OrderAdjustment` in `types.ts` + `adjustments?` on `Order`; amber "Changes while preparing your order" section in `pages/OrderDetail.tsx` above Wallet refunds. `tsc` clean. | ✅ done (dev) |
| **admin** | **Not needed** — admin already surfaces these picker changes (richer: before/after, who, when, reason) via the **Order Activity** audit trail: order modal section + `/order-activity` page + order-list history icon (`OrderDetailsModal.tsx`, `OrderActivityPage.tsx`, `orderAudit.ts`). No customer-style card added. | — |
| **picker / delivery** | Not affected (this is a customer-facing surface). | — |

**Decode-safety:** `adjustments` is always emitted (`default: []`) and declared nullable on clients, so old
app builds decode it to null/empty and just don't show the card — no crash (memory `android_gson_kotlin_defaults`).
**Test guide:** `haper-misc/test-picking.md` §O + verification table.

---

## CH-9 · Super-admin notification opens a blank Order Details popup — backend + admin DONE
**Bug (Issue 4):** a super admin gets store push notifications for **every** store. Clicking one deep-links
to `/orders?orderId=<mongoId>` and opens the Order Details modal. If the super admin had switched their UI
into a **different** store (the axios interceptor sends `x-store-id`), `GET /admin/order/:id` was scoped to
that store → the cross-store order returned **null** → the modal showed a **blank shell** (because
`normalizeOrder(null)` spread null into a truthy empty object, bypassing the `!order` guard).
**Plain summary:** a super admin can open any store's order from a notification; a missing order shows an
error, never a blank popup.

| Client | What to do | Status |
|---|---|---|
| **backend (do FIRST)** | `getOrder` + `getOrderAudit` (haper-backend `packages/admin/.../order/controller.js`) now treat **super_admin as global** (not scoped to the selected `x-store-id` store); store/manager/support stay scoped to their own store. Tests in `order-detail-scope.test.js`. | ✅ done (dev) |
| **admin** | `normalizeOrder(null)` now returns **null** (so a missing order can't render as a blank shell); `OrderDetailsModal` clears `order` on a failed/empty fetch → shows its **"Order data could not be loaded."** state instead of blank. (`src/utils/orders.ts`, `src/pages/Orders/OrderDetailsModal.tsx`.) | ✅ done (dev) |
| **web / android / ios / picker / delivery** | Not affected (admin-only surface). | — |

**Related (not fixed here, flag if it bites):** the same `x-store-id` scoping means a super admin **acting** on a
cross-store order (mark-status / assign / edit) can still hit "Order not found" via `markOrderAdmin`/`assignOrder`,
which look up by `req.store`. The **view** is fixed; if cross-store *actions* are needed, switch the super admin's
store context to the order's store first, or extend the same super-admin-global rule to those handlers.

---

## CH-10 · Editing item quantity on a batch store did nothing (showed stock but OOS) — backend + admin DONE
**Bug:** on a store with `config.batchesEnabled=true`, an item's `quantity` is a **derived rollup of its batches**
(`Σ qtyRemaining`, recomputed by the ledger) and orders consume **batches** via FEFO. Editing quantity on the
**item-edit form** (`PUT /admin/item/:id`, plain `$set quantity`) set a number backed by **no sellable batch**
→ the item showed stock but was **OOS at order time**, and the next rollup reset it. Stock must go through
**Stock In** (`PATCH /admin/item/:id/quantity`), which creates a real batch.
**Plain summary:** on batch stores, the edit-form quantity is now ignored (backend) and locked (admin UI); use Stock In.

| Client | What to do | Status |
|---|---|---|
| **backend** | `updateItem` (`packages/admin/.../items/controller.js`) strips `quantity` from the edit when `StoreBatchRepository.isStoreBatchEnabled(storeId)` — non-batch stores unchanged. Tests in `items.test.js`. | ✅ done (dev) |
| **admin** | `ItemModal` fetches the active store's `config.batchesEnabled` and, when on, renders the Quantity field **read-only** with a hint pointing to **Stock In** (`src/pages/Items/ItemModal.tsx`). Best-effort; backend is the authoritative guard. | ✅ done (dev) |
| **web / android / ios / picker / delivery** | Not affected (admin-only surface). | — |

**Batch visibility (answer to the follow-up):** store-level batches are shown **only in the Warehouse section** —
Item Lookup (`/admin/warehouse/:wid/items/:itemId/batches`), Stock Health, and **Batch Recall** (`/recall`) — gated
by `WAREHOUSE.VIEW_LEDGER`. So **super_admin** and **warehouse_manager** can see batches there; a **store_admin**
(Items screens only) currently has **no batch viewer**. A store-facing "batches for this item" panel on the item
detail would close that gap — not built yet.

---

## CH-11 · Warehouse manager gets Product Master (create + assign-to-served-stores) + own-warehouse Staff — backend + admin DONE
**Backend + admin:** ✅ on `dev` (haper-backend + haper-admin).
**Why:** a warehouse manager is the one who physically receives new goods, so they hit the
"received a barcode that isn't a catalogued product yet" gap. They previously had **no** Product
Master access (super-admin-only), and couldn't staff their own warehouse (super-admin-only). This
gives them just enough — **create** a product + **assign it to the stores their warehouse serves**,
and manage **their own warehouse's staff** — without opening company-wide powers.
**Plain summary:** warehouse managers can now catalogue + onboard products to their served stores,
and add/manage their own warehouse's staff; they still can't edit shared products, price nothing
they don't serve, or create another manager.

| Client | What to do | Status |
|---|---|---|
| **backend** | `product` routes: View + Create + Assign + upload-image now allow **super_admin OR warehouse_manager** (Edit/Discontinue stay super-admin). `product/controller.assign` fences a warehouse caller to `StoreRepository.getServedStores(their warehouse)` — `"ALL"` collapses to served stores, an unserved store → **403**; super admin unchanged. `warehouse-staff` routes now allow **warehouse_manager**; the controller fences them to **STAFF of their OWN warehouse** (create forces role=staff + own warehouse; list/update/remove reject a manager target, another warehouse, or a permissions/warehouse-move edit → 403). Tests: `product-assign-warehouse-scope.test.js`, `warehouse-staff-manager-scope.test.js` (admin jest green). | ✅ done (dev) |
| **admin** | Sidebar: **Product Master** + **Warehouse Staff** now visible to warehouse_manager (`useMenu.ts` `requireAnyRole`); routes moved to a `['super_admin','warehouse_manager']` group (`App.tsx`). **ProductsList**: Edit + Discontinue hidden for non-super-admins (Create + Assign shown). **AssignModal**: for a warehouse manager the store picker loads **served stores** (`inventoryApi.listServedStores`) and the segment reads **"All my stores"**. **WarehouseStaffPage**: Role locked to **Staff**, Warehouse locked to **own**, list is backend-scoped. `tsc -b` + eslint clean; vitest green (`AssignModal.test.tsx` incl. a manager case). | ✅ done (dev) |
| **web / android / ios / picker / delivery** | Not affected (admin-only surface; no customer JSON change). | — |

**Backend notes (CH-11):**
- `POST /admin/product`, `POST /admin/product/:id/assign`, `POST /admin/product/upload-image`, `GET /admin/product(/:id)` — now super_admin **or** warehouse_manager. `PATCH /admin/product/:id` + `/status` stay super-admin-only.
- Assign fence: warehouse caller → served-store intersection (`"ALL"` = served only). Super admin → unrestricted.
- `warehouse-staff` (`GET/POST/PATCH/DELETE`) — warehouse_manager scoped to own-warehouse **staff**; role/warehouse forced; permissions + warehouse-move edits are super-admin-only.
- **Test guide:** `haper-misc/test-inventory.md` §15k (+ role-capabilities table).

---

## CH-12 · Barcode is master-owned (product identity) — super admin + warehouse manager only — backend + admin DONE; picker app PENDING
**Backend + admin:** ✅ on `dev`. **Picker app:** ⏳ one client change left (below).
**Why:** barcode is the cross-store identity — the **warehouse SKU** + the **picker scan key** + the
transfer link. When it was a freely-editable **per-store** field, a store admin or picker could set a
value that didn't match the physical product (or diverged across stores) → the warehouse couldn't map
stock to replenish, and the picker's scan never matched. Now there's **one barcode per product**, owned
by the master, set only by the two roles that handle product identity (HQ) + physical goods (warehouse).
**Plain summary:** barcode is now set ONLY in Product Master by **super admin or warehouse manager**, and
**fans out to every store's item**. Read-only everywhere else; the picker no longer enrolls.

| Client | What to do | Status |
|---|---|---|
| **backend** | **NEW** `PATCH /admin/product/:id/barcode` (super_admin + warehouse_manager) → sets the master barcode + **updateMany** all items with that `iId` + uniqueness guard (no other product/item may use it). Item edit (`PUT /admin/item/:id`) **drops `barcode`** from editable fields (ignored). Generic master edit (`PATCH /admin/product/:id`) **strips barcode** (only the fan-out endpoint changes it). Admin shelf-walk `enroll-barcode`/`clear-barcode` → **super-admin-only** + fan out to master + siblings. **Picker `verify`** no longer enrolls a missing barcode — returns `result: "no_barcode"`. Tests: `product-barcode.test.js` (8), `picking-lifecycle.test.js` updated. Migration `reconcile-product-barcodes.js` (dry-run) normalises legacy divergence + flags conflicts. | ✅ done (dev) |
| **admin** | ItemModal: **Barcode read-only** (+ "managed in Product Master" hint); helper text updated. ProductModal: barcode editable on **create**, read-only on **edit**. Product Master list: new **"Barcode"** action (super admin + warehouse manager) → `BarcodeModal` → `productApi.setBarcode` (fans out). `tsc` clean, vitest green. | ✅ done (dev) |
| **picker (app)** | **⏳ TODO:** the `verify` scan of an item with **no barcode** now returns `result: "no_barcode"` (was `"enrolled"`). The Kotlin app must show **"No barcode on file — ask the warehouse to set it. Pick without a scan."** instead of the old "Barcode registered ✓", and NOT treat it as verified (the picker uses "confirm without scan" to pick). Backend already enforces it; this is UX only. | ⏳ to do |
| **web / ios / delivery** | Not affected (barcode is admin/picker-internal; customer JSON unchanged). | — |

**Operational note:** the barcode must be set **before** a product is picked — the natural owner is the
**warehouse manager at goods-receipt** (physical product + scanner). If a product reaches a store with no
barcode, the picker can only "confirm without scan" until a super admin / warehouse manager sets it.
**Test guide:** `haper-misc/test-picking.md` §F (enroll step changed) + a Product-Master barcode step in `test-inventory.md`.

---

---

## Coordinate-confirmation flag on addresses — retroactive map-re-prompt for legacy addresses
**Backend:** ✅ on `dev` — new nullable `isCoordinateConfirmed` field (Boolean, default `null`) on address model (`packages/shared/models/addresses.schema.js`), accepted on create + update (`packages/user/src/routes/address/validator.js`), never defaulted (null is preserved).
**Android:** ✅ on `dev` — `AddressModel` + `AddressUpsertRequest` now carry nullable `isCoordinateConfirmed: Boolean?`. When loading an existing address for edit, the app checks the backend's flag via `isBackendCoordinateConfirmed(backendFlag: Boolean?): Boolean = backendFlag == true`.
**iOS:** ✅ on `dev` (uncommitted) — `AddressModel.isCoordinateConfirmed: Bool?` decodes the same field; `AddressCoordinatePolicy.Source.savedAddress(confirmed:)` + `AddressCoordinatePolicy.isBackendCoordinateConfirmed(_:)` mirror the Android resolver (only explicit `true` counts). The `AddEditAddressView` load path now calls a new testable seam, `AddressCoordinatePolicy.initialSource(for: AddressModel?)`, instead of assuming a saved coordinate is confirmed. Covered by a regression test decoding a legacy payload (key absent) and asserting it is NOT treated as confirmed.
**Plain summary:** legacy addresses with fake "pincode centroid" coordinates now re-prompt for map confirmation on edit (via `isCoordinateConfirmed: null` → NOT confirmed → map picker required). New/confirmed addresses (`true`) skip re-prompt. Fixes a bug where the app assumed "has coordinates = confirmed" and silently re-saved fake centroids on every edit. Both Android and iOS are fixed on `dev`.

| Client | What to do | Status |
|---|---|---|
| **backend** | New `isCoordinateConfirmed` nullable Boolean field on address model; optional on create + update routes; never defaulted. Tests verify null is persisted for legacy addresses, true/false for new edits. | ✅ done (dev) |
| **android** | `AddressModel`/`AddressUpsertRequest` carry nullable `isCoordinateConfirmed`. When loading an address, call `isBackendCoordinateConfirmed(backendFlag: Boolean?)` — only `true` skips map re-confirmation; `null` + `false` require it (same as a new address). The app persists the flag as `true` once a customer confirms via map or GPS. | ✅ done (dev) |
| **ios** | `AddressModel.isCoordinateConfirmed: Bool?` + `AddressCoordinatePolicy.Source.savedAddress(confirmed:)` mirror the Android logic. `AddEditAddressView`'s onAppear load path calls `AddressCoordinatePolicy.initialSource(for:)` — only a backend `true` skips map re-confirmation; `null` (legacy) + `false` require it, same as a new address. The app persists the flag as `true` once a customer confirms via map or GPS (existing save-path behavior, unchanged). | ✅ done (dev) |
| **web** | No address-edit screen (customer site has delivery address from checkout only). | — |
| **delivery** | Not affected (rider app does not edit customer addresses). | — |
| **picker** | Not affected (picker does not edit customer addresses). | — |

**Backend endpoints:** (no new routes; field rides on existing `POST /user/address` + `PATCH /user/address/:id`)
- `POST /user/address` — body now accepts optional `isCoordinateConfirmed: boolean` (or omitted → stays null).
- `PATCH /user/address/:id` — same optional field.
- Field is always returned on `GET /user/address` + `/user/address/:id`.

**Test guide:** `haper-misc/test-address-precise-coordinate.md` "FIX · Retroactive map-confirmation on legacy addresses (2026-09-03)".

---

## CH-13 · Unpaid online orders: edit items + switch PAYMENT_INITIATED to COD (payment-confirmation-retry A.2-A.4) — backend DONE (dev, uncommitted 2026-09-24); admin PENDING

| Client | What | Status |
|---|---|---|
| **backend** | `PATCH /admin/order/edit-order/:orderId` accepts statuses 6/8/9 (Razorpay): no refund, price net of coins, new codes `COINS_EXCEED_TOTAL`/`PAYMENT_ALREADY_CAPTURED`/`GATEWAY_UNVERIFIABLE`/`ORDER_CHANGED`/`UNEXPECTED_REFUND`, response `data.unpaid`; route now role-gated (warehouse roles 403). `POST /admin/order/:orderId/convert-to-cod` accepts status 6 (`data.mode: "confirm_and_convert"`, 503 at any value when Razorpay is down). | ✅ done (dev) |
| **admin** | Task A.5 (plan §12.7): Edit Items enabled for 6/8/9, no paid-order qty cap/refund reason/"₹X will be credited" for them, "Customer will pay ₹X" (items + fees − coins), INITIATED save warning (online payment closes), `MODE_C_STATUSES` + `confirm_and_convert` in `convertToCod.ts`. Ship right after the backend. | ⏳ |
| **android / ios / web** | `payment-status` already returns `retryBlockedReason: "ORDER_EDITED"` (Android handles it in Phase 2). | ❓ |
| **delivery / picker** | Not affected (Mode C orders arrive as ordinary OPEN COD orders). | — |

**Test guides:** `test-order-edit-unpaid.md`, `test-order-cod-conversion.md` "Mode C", `test-payment-confirmation-retry.md` §9-10.

---

## CH-14 · Return to Supplier (warehouse stock back to the supplier + refund tracking) — backend DONE (dev, uncommitted 2026-10-05); admin IN PROGRESS

| Client | What | Status |
|---|---|---|
| **backend** | New `/admin/supplier-returns` (list+stats, `/bill-context`, `/lots`, detail, create, refunds + undo, not-expected, reopen, cancel). Supplier change on a bill with live returns → 409 `BILL_HAS_SUPPLIER_RETURNS`. Verify Bill list rows gain `returnedUnits`, `returnCreditExpected`, `returnCreditReceived` (default 0). Ledger types `SUPPLIER_RETURN_OUT` / `SUPPLIER_RETURN_REVERSAL`. **Deploy BEFORE admin.** | ✅ done (dev) |
| **admin** | Supplier Returns page + modals (spec Phase 2), Ledger type labels, Verify Bill badge/Return button + Recall button (Phase 3). Hardening (2026-10-06): send optional `creditOverrideNote` (≤500) — required when a line's credit price is 0 / below lot cost (`CREDIT_OVERRIDE_NOTE_REQUIRED`, `details.lineIndex`); show Detail `creditOverrideNote`; handle `LOT_NOT_ON_BILL` (bill mode, per line) and `VOID_NEEDS_SUPER_ADMIN` (403 on Undo refund); optional list filter `voidedRefunds=true`; Verify Bill return totals sit on a bill's first row only. | ⏳ |
| **android / ios / web / delivery / picker** | Not affected (warehouse-only, admin API only). | — |

**Test guides:** `test-supplier-return.md` (API), `test-supplier-return-ui.md` (admin UI). Spec: `docs/plans/supplier-return-final-spec.md`.

---

## CH-15 · Search finds category / sub-category names ("biscuit" → Biscuits & Cookies) — backend DONE (dev, uncommitted 2026-10-17); Android chips PENDING

| Client | What | Status |
|---|---|---|
| **backend** | `GET /user/item/search/:query/:page`: `data.item` now also lists the matched categories' in-stock products after the name hits; page 2+ no longer repeats page 1 (skip fix). New **always-present** `data.categories` array (`[]` when no match and on page 2+): `{ categoryId, subCategoryId\|null, name, parentName\|null, icon\|null, itemCount }`. `item` / `cart` / `isFallback` unchanged. Env `SEARCH_CATEGORY_MATCH` (default on). | ✅ done (dev) |
| **android** | Old builds get the fix with no update (they render `data.item`). New build: chip row from `data.categories` (model fields ALL nullable), tap → aisle with the sub-category pre-selected. Plan `plans/category-search-plan.md` A1–A4, design `design-search-category-chips.md`. | ⏳ |
| **ios / web** | Same contract; ignore `categories` until chips are built. iOS dedupes by id on append; web loads page 1 only, so it needs no dedupe until it adds paging. | ⏳ later |
| **admin / delivery / picker** | Not affected. | — |

**Test guide:** `test-category-search.md`.

---

## CH-16 · Size variants: one card per product, sizes picked in a sheet — backend built (dev, UNCOMMITTED); admin built; Android built (NOT device-tested, NOT released)
**Plan:** `haper-backend/docs/plans/product-size-variants.md` (build log §16). **Test guide:** `test-product-size-variants.md` (Backend, Admin, Android sections).
**Plain summary:** a store can group the same product in several sizes (e.g. "Premium Sugar" 500 g / 1 kg / 5 kg).
In the customer app that group shows as **one card**. Tapping ADD opens a size sheet. Old apps and stores with the
switch OFF see exactly what they saw before.

**Three things must all be true** for a customer to see grouped cards: (1) the store's **Size variants** switch is ON
(`config.variantsEnabled`, default OFF); (2) the app sends `x-client-features: variants-v1`; (3) the group is active and has
at least 2 sizes in stock at that store.

| Client | What to do | Status |
|---|---|---|
| **backend (do FIRST)** | Additive only: `variantGroup` + `variants` keys on list/search/detail items when the header is sent and the switch is ON; the 3 raw keys (`variantGroupId`, `variantLabel`, `variantRank`) are stripped for legacy responses. New admin routes `/admin/variant-group`. Migration scripts (`build-variant-indexes.js`, `report-variant-candidates.js`, `seed-variant-groups.js`). | 🟡 built on `dev`, **UNCOMMITTED** (plan §16). Item-create inheritance (L3) **NOT built** |
| **admin** | "Size groups" screen (create / edit / dissolve, validation and "Save anyway" warnings), **Size variants** switch on the store config, Product Master badge. | ✅ built (lead-reported; not re-checked in this docs pass) |
| **android** | Sends the header on the main, invoice and print-upload clients (not the token-refresh client). Size sheet, picker-mode cards, de-dup by group on Home/Aisle/Search, "Select Unit" tiles on detail, rail hides same-group items. | 🟡 built, **NOT device-tested, NOT released**. QA steps: `test-product-size-variants.md` Android section |
| **ios** | Not started. Plan Phase 5 (I1–I7). Needs the Android QA pass first. Never trigger the iOS pipeline. | ⏳ to do |
| **web** | Not started. Plan Phase 6 (W1–W6). | ⏳ to do |
| **delivery** | Not affected (riders do not browse items). | — |
| **picker** | Not affected by the browse change. Barcode and pick flow unchanged by this feature. | — |

**Backend deploy order (dev; from plan §10):**
0. **Hard step first (user-run, dev DB only):** `node scripts/migrations/build-variant-indexes.js` (dry run), then `--apply`. The cron reconcile change must **not** ship before `items.idx_items_iid` exists.
1. Backend to dev (cron, admin and user on the same `shared` version), switch **OFF** everywhere. Check old apps on dev are unchanged.
2. Admin to dev. Then the read-only `report-variant-candidates.js` for the pilot store. Then groups (admin screen, or `seed-variant-groups.js` dry run then `--apply`). Fix brands first.
3. Turn **Size variants** ON for the **dev store only**. Test with a new Android dev build.
4. Android → iOS → web. Prod is user-driven; none of this runs on prod without the user.

**Decode-safety (Android / iOS):** the new keys are optional and nullable on the item model (`variantGroup`, `variants`).
Old builds never send the header, so the server never returns them to them. Still: never declare them non-null.

**Known gaps (decide before Android QA signs off):**
- Item created by hand in a store (admin item-create) does **not** inherit its size group until re-assigned (L3, plan §16).
- Detail "related" rail: a grouped card shows as a plain card and ADD adds that size directly. It does **not** open the size sheet (Android code). Intent to confirm.

## CH-17 to CH-22 · Retailer / wholesale Phase 1 and print cash on delivery (2026-10-31)
**Plan:** `haper-backend/docs/plans/retailer-wholesale.md`, `print-cod.md`. **Durable summaries:** `haper-backend/docs/reference/retailer-wholesale.md`, `print-cod.md`. **Runbook (user-run steps before switching on):** `runbook-wholesale-rollout.md`.
**Status key here:** built/committed = in the repo history on `dev` (not pushed unless you did it). built/uncommitted = files are in the working tree only. **No row below has been tested on a device or browser; that box stays unchecked until someone does it.**
**Backend for all of CH-17 to CH-22 is built but UNCOMMITTED in `haper-backend`.** Nothing is deployed. Wholesale stays OFF per store, and applications stay off (`RETAILER_APPLICATIONS_ENABLED`) until the runbook is done.

### CH-17 · Retailer apply + status (become a retailer)
| Client | What | Status |
|---|---|---|
| backend | `/user/retailer/me`, `/application` (apply, resubmit, withdraw); `/admin/retailer` verify/reject/suspend/settings. Test guides: `test-retailer-wholesale.md`, `-admin.md` | built/uncommitted |
| admin | Retailers list + detail modal (verify, reject, suspend, payment options) | built/committed (the blocked-GSTIN additions are CH-22) |
| android | Apply form, status screen, Profile entry (hidden while the program is off). `test-retailer-wholesale-android.md` | built/committed, not device-tested |
| ios | Same. `test-retailer-wholesale-ios.md` | built/committed, not device-tested |
| web | `/retailer/apply`, `/retailer/status`. `test-retailer-wholesale-web.md` | built/committed, not browser-tested |
| delivery | Not affected | — |
| picker | Not affected | — |

### CH-18 · Wholesale display + checkout options
Packs show a "Wholesale" pill and per-piece price for approved retailers; cart returns `paymentOptions`; checkout hides COD for a wholesale cart when the retailer's COD switch is off; errors `RETAILER_COD_DISABLED` / `RETAILER_WHOLESALE_NOT_ALLOWED` (HTTP 400).
| Client | What | Status |
|---|---|---|
| backend | `wholesale` block on items, `paymentOptions` on cart, checkout rules, B2B order lines. Guides: `test-retailer-wholesale-cart.md`, `-checkout.md`, `-orderlines.md`, `-discounts.md` | built/uncommitted |
| admin | Create pack from a product (pack mini form), retailer badge on orders. `test-retailer-wholesale-admin-packs.md` | built/uncommitted |
| android | Pill, per-piece line, hide COD, banner for refusals. `test-retailer-wholesale-android-shop.md` | built/uncommitted, not device-tested |
| ios | Same. `test-retailer-wholesale-ios-shop.md` | built/uncommitted, not device-tested |
| web | Pill, per-piece line, checkout options. No size sheet for packs. `test-retailer-wholesale-web-shop.md` | built/uncommitted, not browser-tested |
| delivery | Not affected (riders never receive the retailer snapshot) | — |
| picker | See CH-20 | — |
Not built: a wholesale rail/list screen (no endpoint), credit / pay later.

### CH-19 · Print cash on delivery
| Client | What | Status |
|---|---|---|
| backend | COD for print orders per store; gates `COD_OFF` (400), `COD_LIMIT`, `COD_NOT_ELIGIBLE`, `COD_OPEN_LIMIT` (409). Guides: `test-print-checkout.md`, `test-print-admin.md` | built/uncommitted |
| admin | COD controls on the Print service card, Cash chip in the print queue | built/committed |
| android | Payment choice, COD copy, reasons mapped (no server field names). `test-print-customer-android.md` | built/committed, not device-tested |
| ios | Same. `test-print-customer-ios.md` | built/committed, not device-tested |
| web | Same; after a COD order it goes to `/orders/:id` (no success screen). `test-print-customer-web.md` | built/committed, not browser-tested |
| delivery | No release: rider reads the existing `paymentMethod` and `price` | — |
| picker | Not affected | — |

### CH-20 · Picker pack lines (HARD GATE for wholesale)
Old picker builds match the first line with a scanned barcode, so a pack and its single can be confused. Do not switch wholesale on for any store until the new picker build is out.
| Client | What | Status |
|---|---|---|
| backend | Pick-task lines carry `unitsPerPack` / `baseItemId` / `baseName`; `looseUnitsFound` on short-pick/OOS. `test-retailer-wholesale-pack-ops.md` | built/uncommitted |
| picker | Pack pill "= N pcs", scan-anything picks the first NOT-done line, loose-pieces field. `test-picker-pack-lines.md` | built/uncommitted, not device-tested |
| admin / web / android / ios / delivery | Not affected | — |

### CH-21 · Invoice download: no redirect, header stripping kept
The API now answers every invoice request with 200 + the PDF (no redirect, no link). Same endpoints. Clients need no change; the header stripping stays as defence in depth.
| Client | What | Status |
|---|---|---|
| backend | Streamed from private storage, `Cache-Control: private, no-store`; admin invoice search store-scoped, limit at most 50. `test-retailer-wholesale-invoice.md` | built/uncommitted |
| admin | No change (PDF button and search table unchanged) | — |
| android | Invoice client strips `x-*` / `Content-Type` on cross-host hops (kept). `InvoiceRedirectHeadersTest` | built/uncommitted, not device-tested |
| ios | `InvoiceDownloader` session strips login/device headers on cross-host redirects (kept). `InvoiceRedirectPolicyTests` | built/uncommitted, not device-tested |
| web | No change | — |
| delivery / picker | Not affected | — |

### CH-22 · Blocked-GSTIN admin card
| Client | What | Status |
|---|---|---|
| backend | `blockedGstins` on the retailer profile; `POST /admin/retailer/:id/unblock-gstin` (super admin) | built/uncommitted |
| admin | "Blocked GSTINs" card on the retailer detail; reject reason `GSTIN_NOT_OWNED`. `test-retailer-wholesale-admin.md` section 9 | built/uncommitted |
| android / ios / web / delivery / picker | Not affected (customers only see 409 `GSTIN_BLOCKED` on apply) | — |

---

## Haper Business mode + wholesale bulk tiers (2026-11-01)
**Plan:** `haper-misc/plan-b2b-business-mode.md` (approved). **Design:** `haper-misc/design-retailer-wholesale.md` §12. **Test walkthrough:** `haper-misc/test-b2b-business-mode.md` (read it before any client work here).
**What it is, in plain words:** approved retailers get a second shop, **Haper Business** (wholesale items only, its own cart), reached by a switch on Home. The app sends one header, `x-shop-mode: business`, on every customer call. The server decides the real shop and answers with `x-shop-mode: business` or `x-shop-mode: retail`. If the app asked for Business and got `retail`, it must show Haper. The same change adds bulk tiers (for example Maggi Pack of 100 at Rs 1,150: 10+ packs = 2% off, 15+ packs = 5% off).
**Status key here:** built/uncommitted = in the working tree only. Nothing is committed, pushed or deployed. **No row has been tested on a device or browser.**

| Client | What to do | Status |
|---|---|---|
| backend | Business view (visibility, own cart, banners and coupon list empty in Business, `/user/retailer/me` gets `business.available`), `x-shop-mode` on `home`/`item`/`cart`/`coupon`/`retailer` routes, bulk tiers in cart, checkout, order lines, item JSON `wholesale.tiers`. Admin tiers API + `POST /admin/product/:id/wholesale-tiers/preview`. Deploy backend first. | built/uncommitted |
| admin | "Bulk discounts" block in the product form (super admin), live per-store preview, below-cost warning with an "I understand" tick. Guide: `test-b2b-business-mode.md` §8 (T1-T3). | built/uncommitted |
| android | **Built (uncommitted):** Home switch "Haper \| Haper Business" + 6-state sheet, header turns plum (`#6B3FA6` to `#4A2580`), "Business cart" title, `x-shop-mode` on requests, echo check (flips to Haper on `retail`), per-user mode memory, logout reset, deep links into Haper. **Also built:** item-page "Bulk price" table with "Add N" (raise-only, never lowers the cart), cart "2% OFF bulk" chip, struck price, "Line total", "Add N more" nudge, "Set quantity" sheet (can lower; re-reads the server quantity first; waits for an in-flight change), and the **6-per-line cap exemption** for wholesale packs (`util/CartQuantityCap.kt`; retail still 6). Unit tests: `ShopModeStateTest`, `ShopModeEchoTest`, `BusinessSwitchSheetTest`, `DeepLinkShopModeTest` (20, green on 2026-11-01); `BulkTiersTest`, `CartViewModelShopModeTest`, `CartQuantityCapTest` and others exist but were not re-run. **Not device-tested.** Open: with a coupon on a mixed cart the bill shows no separate tier-saving row (`test-b2b-business-mode.md` note 10). | built/uncommitted, not device-tested |
| ios | ⏳ **To do (not started).** **Send `x-shop-mode: business`** when the Business switch is on. **Read the response header `x-shop-mode`** on every call; if the app asked for Business and got `retail`, switch to Haper and show "Haper Business isn't available right now." once. Tapping Business before the profile has loaded must not switch: show "Please try again in a moment.". Also: Home switch (top of header, segmented, 48pt target, labels `Haper, normal shop` / `Haper Business, wholesale shop`) + the 6-state sheet (copy in design §12.3/§12.8); per-mode cart (Business cart title, separate lines; reload lists and cart on every switch, never show the other mode's list); item-page "Bulk price" table from `wholesale.tiers` ("Add N" is raise-only and never lowers the cart; every tier row the cart already meets shows "In cart"); wholesale lines exempt from the 6-per-line cap (up to stock); "Set quantity" sheet (waits for an in-flight change, re-reads the server quantity before working out the change, failure text "Couldn't update quantity. Try again."); cart tier label from `discountLabel` + "Add N more for X% off" nudge (computed from `wholesale.tiers`). Decoding: every new key is **optional** (`wholesale.tiers`, `/me` `business`, cart `discountLabel`, order line `appliedDiscounts`). A customer's order detail gives `appliedDiscounts` as `{label, amount}` only, so `kind` and `minQty` never reach the app: do not build on them. Place-order can now return **422 `ORDER_IN_PROGRESS`** (show the server message; 422 is not the maintenance screen, 409 is). Cart id for place-order must be 24-hex (cart `_id` already is). Test guide `test-retailer-wholesale-ios-shop.md` needs a Business section when this starts (not updated here). **Flat-rupee tiers (2026-12-17):** `wholesale.tiers[]` rows can now be flat. When this client is built, read `type` ("PERCENT"|"FLAT"), `flatOff`, `perUnitOff` and the ready-made `offLabel` ("2% off" / "₹23 off") from day one; never format a tier from `percent` alone (on a flat row `percent` is display-only, for old builds). Cart `discountLabel` is already server-made ("₹23 OFF bulk"). Nudge for flat: "Add 3 more to save ₹30 per pack". Android is done. Guide: `test-wholesale-flat-tiers.md`. | ⏳ to do |
| web | ⏳ **To do (not started).** **Send `x-shop-mode: business`** when the Business switch is on, and **read `x-shop-mode`** from each response (same rule as iOS). **CORS:** the user service exposes the header to browsers (`user/index.js`: `exposedHeaders: ["x-shop-mode"]`), and `allowedHeaders` is not set, so the `cors` package reflects the header the browser asks for. The allowed origin comes from `CORS_ORIGIN` (code default is the literal string `*.haper.in`, which the `cors` package sends back as-is; it is not a wildcard match). Before web adopts Business mode, confirm the deployed `CORS_ORIGIN` lists the web origin (not checked in this pass). Business responses carry `Cache-Control: private, no-store`; every response carries `Vary: x-shop-mode`, so HTTP caches keep the two shops apart. Also: Home switch + 6-state sheet; per-mode cart; item-page Bulk price table; cap exemption (packs up to stock); Set quantity (same raise-only "Add N" and stale-safe rules as iOS; the sheet itself can lower); tier nudge; place-order 422 `ORDER_IN_PROGRESS` shows the server message. Test guide `test-retailer-wholesale-web-shop.md` needs a Business section when this starts (not updated here). Note: `haper-web` has no eslint gate; verify with `tsc --noEmit` + `vite build`. **Flat-rupee tiers (2026-12-17):** `wholesale.tiers[]` rows can now be flat. When this client is built, read `type` ("PERCENT"|"FLAT"), `flatOff`, `perUnitOff` and the ready-made `offLabel` ("2% off" / "₹23 off") from day one; never format a tier from `percent` alone (on a flat row `percent` is display-only, for old builds). Cart `discountLabel` is already server-made ("₹23 OFF bulk"). Nudge for flat: "Add 3 more to save ₹30 per pack". Android is done. Guide: `test-wholesale-flat-tiers.md`. | ⏳ to do |
| delivery | Not affected (riders never receive the retailer snapshot or tiers). | — |
| picker | Not affected for this change. Picker reads order lines: a tier line is an ordinary line with a paid `salePrice` and a new optional `appliedDiscounts` entry. Verify pick-list parse. | ❓ verify |

**Deploy order (dev):** backend (`user` + `admin`, both ship `packages/shared`) → admin → Android. An old app with no switch sends no header, so a **retailer on that old build sees retail only** (no packs) until updated. Normal customers are unaffected.

---

## CH-23 · Shop by Brand in Haper Business (brand strip, All brands, brand page, search chips) — backend + Android built; admin, iOS, web TO DO
**Backend:** ✅ built (haper-backend, uncommitted at time of writing). Reference: `haper-backend/docs/reference/brand-shop.md`.
**Android:** ✅ built 2026-11-20 (uncommitted at time of writing). Not device-tested yet.
**Plan:** `haper-misc/plan-brand-shop-business.md` (APPROVED 2026-11-19). Design: `haper-misc/design-brand-shop-business.md`. Test guide: `haper-misc/test-brand-shop-business.md`.
**Plain summary:** Haper Business (wholesale) buyers get a "Shop by brand" strip on Home, an All brands screen, a brand page with that brand's wholesale items, and brand chips in search. A brand is the name on the pack (Amul, Dabur). Haper (retail) users see none of it.
**Flag:** `BRAND_SHOP_ENABLED` (backend env). **Off by default** (unset = off). The owner sets `true` on dev. Agents never touch env files or AWS.

| Client | What to do | Status |
|---|---|---|
| **backend** | `GET /user/brand` and `GET /user/brand/items?key=&page=&q=`. Search `data.brands` is an additive key. Flag `BRAND_SHOP_ENABLED`, off by default. | ✅ built (uncommitted) |
| **admin** | Phase 2 "Brands" screen (super admin): logos, merge spellings, hide brands. Starts only after Phase 1 is on dev. | ⏳ to do (after Phase 1) |
| **android** | Strip on Home (Business only, after "Shop by category"), All brands screen, brand page (search, paging, add to cart, size sheet), brand chips in search, "Under Rs 50" hidden in Business. All new model fields nullable (Gson). | ✅ built 2026-11-20 (uncommitted), not device-tested |
| **ios** | Not started. Needs the iOS Business switch first (see the Haper Business row above). Same API as Android. Every new key optional (Codable). | ⏳ to do |
| **web** | Not started. Needs the web Business switch first. Same API as iOS. Ignore `brands` until built. | ⏳ to do |
| **delivery** | Not affected. | — |
| **picker** | Not affected. | — |

**Backend notes (CH-23):**
- Brand object: `{ "key": "amul", "name": "Amul", "itemCount": 12, "logoUrl": null }`. `logoUrl` is always `null` in Phase 1.
- Gate: flag on AND Business audience. Otherwise HTTP 200 with empty data and no DB read. Haper mode always gets `brands: []`.
- `itemCount` = number of cards the brand page shows (size groups count once).
- Search chips: Business only, page 1, non-fallback, max 3.
- Hidden names: `generic, genric, na, n/a, unbranded, local, none`, and blank or symbol-only names.
- Cache: 120 s per store and view.
- Phase 0 (ops, not app code): staff fix misspelt brands in Product Master before Business goes live. Read-only report: `haper-backend/scripts/migrations/report-brand-duplicates.js`.

---

## CH-24 · Refund wallet to bank via Razorpay (admin only) — built on dev, uncommitted, not yet walked

Super admin sends a customer's wallet coins back to his card/UPI (OTP to the owner's phone). Guide: `test-wallet-refund-to-bank.md`.

| Client | What to do | Status |
|---|---|---|
| **backend** | admin routes `/admin/user/:userId/bank-refund/*`, wallet-history adds `canRefundToBank` and `refundInProgress` (additive), Razorpay `refund.*` webhook, reconcile cron, reopen and delete-account blocks. Kill switch `WALLET_BANK_REFUND_ENABLED`, `REFUND_APPROVER_PHONE`. | ✅ built (uncommitted) |
| **admin** | `RefundToBankModal.tsx` + `WalletHistoryDrawer.tsx` (button, chip, banner). | ✅ built (uncommitted) |
| **android / ios / web** | None. The ledger already shows each row's title and description ("Refunded to bank account", "Refund to bank failed — money returned to wallet"). Delete-account may now return 409 while a refund is open; the existing error message path shows it. | — |
| **delivery** | Not affected. | — |
| **picker** | Not affected. | — |

---

## Future changes
**This file is COMPLETE for inventory-v2** — CH-1…6 cover every shipped backend change (Phases 0–4) with a
per-client checklist + exact endpoints, and CH-7 covers the one optional P9 item (with its backend prerequisite).
**Customer-app surface across the whole project:** only **CH-5** adds fields to a customer-facing model (the order
line) — guard the Android/iOS decoders (don't declare `iId`/`batchAllocations` non-null). Everything else is
admin-only, and the apps already read the per-store `items` display fields unchanged.

For any FUTURE backend change beyond inventory-v2, add a new `CH-N` block above with the same per-client checklist.
Design source: `haper-misc/inventory-v2-design.md` (§7 = client scope; §11.9–§11.13 = what each phase shipped).
