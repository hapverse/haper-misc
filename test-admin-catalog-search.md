# Test: admin catalogue search — multi-word + iId (items & products)

**Area:** Backend admin catalogue search + admin FE item list.
- `packages/shared/utils/common.utils.js` (`tokenizedSearchClauses`)
- `packages/shared/repositories/item.repository.js` (`getAdminCatalogPage`, `getAdminCatalogSummary`)
- `packages/shared/repositories/product.repository.js` (`list`)
- `haper-admin/src/pages/Items/ItemsList.tsx` (show `iId` in each row)

**PR/deploy:** backend → `dev` (`dapi.haper.in`); admin FE → `damin.haper.in`. No client-app change.

## Why
Two gaps in admin search:
1. **Word order mattered.** Search was a single regex, so a product named
   **"Amul Lassi"** was found by `lassi` or `amul` but **not** by `lassi amul`
   (the literal substring "lassi amul" doesn't exist in the name). Staff type
   words in any order, so the useful match ("all these words appear") was missed.
2. **iId display.** The **product** list already showed the `iId` (e.g. `BI35814`)
   under the name; the **item** list did not, so staff couldn't read an item's
   product identity at a glance (needed it to spot/annotate duplicates).

Searching *by* `iId` already worked in both lists (it was one of the regex `$or`
fields) — that behaviour is unchanged.

## What changed
- New shared helper **`tokenizedSearchClauses(search, fields)`** splits the query
  into words and requires **every** word to match (case-insensitive substring)
  **at least one** field — different words may hit different fields. Returns
  `$and` clauses (composes with the missing-cost/missing-barcode filters instead
  of clobbering `$or`). One word → identical to the old single regex (backward
  compatible; full-iId search unchanged).
- **Item list** (`getAdminCatalogPage`) + **item counts** (`getAdminCatalogSummary`)
  now use the helper over the SAME field set (`name, brand, barcode, iId,
  location, tags, category.name, subCategory.name`) so the count always matches
  the rows shown.
- **Product list** (`ProductRepository.list`) uses the helper over
  `name, brand, barcode, iId`.
- **ItemsList.tsx** renders a monospace `iId` line under the name (mirrors
  `ProductsList`), shown only when `item.iId` exists.

## Steps — backend jest (in-memory)
`cd packages/admin && NODE_ENV=test npx jest items.test.js product-master-crud.test.js`

Item list — seed an item `name:"Amul Lassi", brand:"Amul", iId:"BI900111"` plus a
decoy `name:"Amul Butter"` (shares only "amul"):
- ✅ `q=lassi` → returns Amul Lassi.
- ✅ `q=amul` → returns Amul Lassi.
- ✅ `q=lassi amul` **and** `q=amul lassi` → returns Amul Lassi (order-independent).
- ✅ `q=amul lassi` → **excludes** "Amul Butter" (AND, not OR — "butter" lacks "lassi").
- ✅ `q=BI900111` → returns Amul Lassi (search by iId).
- ✅ `q=amul zzznope` → returns nothing (a word matching no field kills the row).

Product master list — same matrix via `GET /admin/product?search=` (masters
`BI900222 "Amul Lassi"`, `BI900333 "Amul Butter"`):
- ✅ single word / reversed order / by iId all find `BI900222`.
- ✅ `amul lassi` excludes `BI900333`.

Regression: full `items.test.js` + `product-master-crud.test.js` (85 tests) green.

## Steps — admin FE (`damin.haper.in`, manual)
- ✅ Items page → each row shows the `iId` (e.g. `BI35814`) in monospace under the
  name, above `brand • weight unit`. Items with no `iId` show no extra line.
- ✅ Items search box: type `lassi amul` → "Amul Lassi" still listed. Type an
  `iId` → that item listed.
- ✅ Products page: unchanged display; `lassi amul` finds the master.

## Edge cases / notes
- Query capped at 64 chars and **6 words** (`maxWords`) — extra words are ignored,
  not errored. Each word is `escapeRegex`-escaped (no regex injection / ReDoS).
- Different words may match different fields — e.g. an item `name:"Lassi"`,
  `brand:"Amul"` is still found by `amul lassi` (word→field mapping is free).
- **Not touched:** the Atlas `$search` autocomplete (`GET /admin/item/search` →
  `ItemRepository.search`, index `item_search`). That dropdown is a separate
  surface and the index has been stale/absent on dev — revisit separately if the
  autocomplete needs the same multi-word behaviour.
- Item list & summary share one field list on purpose; if you add a searchable
  field, add it to `ADMIN_ITEM_SEARCH_FIELDS` (one place) so counts stay in sync.

---

## Fix (2026-08-09): catalog search wasn't store-scoped — duplicate rows on Warehouse → Stock Transfers

**Area:** same endpoint as above (`GET /admin/item/catalog`), plus the admin FE screens that call it.
- `packages/admin/src/routes/items/controller.js` (new `resolveCatalogStoreId(req)` helper)
- `packages/admin/src/routes/items/validator.js` (new optional `storeId` query param)
- `packages/shared/repositories/item.repository.js` (catalog query can now filter on a **list** of
  store ids `$in`, not just one)
- `haper-admin/src/pages/Warehouse/useItemSearch.ts`
- `haper-admin/src/pages/Warehouse/ReplenishmentPage.tsx`

**PR/deploy:** needs **both** sides on `dev` — backend (`dapi.haper.in`) **and** admin FE
(`damin.haper.in`). If only the FE ships, the old backend rejects the new `storeId` param and the
search errors. If only the backend ships, the FE still isn't sending `storeId` and the duplicate
rows remain. Deploy them together.

### The bug (what the user saw)
Warehouse → **Stock Transfers** ("Move stock from a warehouse to a store. Store stock only rises
on receipt.") → **New transfer** → Source warehouse **"Chhapra - Warehouse (Bihar)"** → Target
store **"Haper - Bhagwan Bazar"** → type/scan barcode `8901052030316` → the item-search dropdown
returned **"Tata Agni Leaf Tea - 250gm" TWICE**, each with its own "+ add" button.

### Why (plain explanation)
This was never duplicate data. In Haper, **every store keeps its own item record for the same
physical product** — same barcode, different store, by design. Example: barcode `8901052030316`
exists once for "Haper Mart" and once for "Haper - Bhagwan Bazar" — that's correct and expected
(an offline check of the real data found **zero** same-store duplicates across 3383 items; the
database already enforces one record per store per barcode).

The real problem: the search wasn't filtered to the store you'd picked. The screen told the server
"only show me Bhagwan Bazar items" via a request **header** — but the server's login/permission
layer **ignored that header** for warehouse roles (`warehouse_manager`, `warehouse_staff`), and also
whenever a super admin had no store selected in the top switcher. With no store to filter on, the
search ran across **every store**, so a product that exists in two stores came back once per store.

### What changed
- New backend helper `resolveCatalogStoreId(req)` works out which store(s) to filter the catalog
  search on for the logged-in role.
- The catalog query can now filter on a **list** of store ids (`$in`) — needed for "every store my
  warehouse serves", not just a single store.
- Admin FE (`useItemSearch.ts`) now sends the store id as a **query parameter** as well as the
  existing header — the header alone was being dropped by the backend.
- `ReplenishmentPage.tsx`'s "Request stock" item picker is now scoped to the requesting store the
  same way.
- Fixed in passing: a store id typed in **UPPERCASE hex** used to be wrongly rejected with "Store is
  not served by this warehouse" — it now works.

### Rules now enforced

| Who is logged in | Store selected in top switcher? | What the item search returns |
|---|---|---|
| Store admin / manager / support | (always has one) | Their own store's items ONLY — even a hand-crafted request naming another store is ignored. |
| Super admin | yes | That store's items. |
| Super admin | no, but the screen names a target store (Transfers) | That target store's items. |
| Super admin | no, and no target store | Every store's items (global) — unchanged, intended. |
| Warehouse manager / staff | (no store switcher) | On Transfers/Replenishment where a store is chosen: that store's items only. |
| Warehouse manager / staff | picks a store their warehouse does NOT serve | ❌ Blocked — "Store is not served by this warehouse." |
| Warehouse manager / staff | no store named at all | **NEW:** only the stores their warehouse serves — no longer the whole company's catalogue. |
| Warehouse that serves ZERO stores | — | Empty list. Never a global list. |

### Steps — backend jest (in-memory)
`cd packages/admin && NODE_ENV=test npx jest item-catalog-store-scope.test.js`
- ✅ 14 cases, one per row of the table above plus the uppercase-hex case, all green.
- Helper added: `packages/admin/__tests__/testUtils.js`.

### Steps — admin FE (`damin.haper.in`, manual)
1. ✅ **Reported repro:** log in as a warehouse manager/staff → Warehouse → **Stock Transfers** →
   **New transfer** → Source **"Chhapra - Warehouse (Bihar)"** → Target store **"Haper - Bhagwan
   Bazar"** → search/scan barcode `8901052030316` → exactly **ONE** row for "Tata Agni Leaf Tea -
   250gm" (not two).
2. ✅ Same barcode, target store set to the **other** store instead → still exactly **one** row, and
   it's that other store's record (different item id/price/stock than step 1's row).
3. ❌ Pick a store the logged-in warehouse does **not** serve as the target → blocked with **"Store
   is not served by this warehouse."**
4. ✅ Log in as a warehouse whose warehouse serves **no** stores → item search returns an **empty
   list**, not the whole company's catalogue.
5. ✅ A store id typed in **UPPERCASE** hex (where lowercase used to be required) → no longer
   wrongly rejected.

### Regression checks (same search, must stay unchanged)
These screens call the same catalog search — re-check each still returns the correct, unaffected
results:
- ✅ Items list
- ✅ Categories
- ✅ Inventory Group modal
- ✅ Shelf Labels
- ✅ POS → New Sale
- ✅ Warehouse → Replenishment → "Request stock" item picker (now also store-scoped — confirm it
  shows only the requesting store's items, not global)

### Edge cases / notes
- A **deactivated** store that the warehouse serves quietly disappears from the list; naming it
  explicitly gives "Store is not served by this warehouse." — known, accepted behaviour, not a new
  bug.
- **Known limitation:** once a second store goes live (e.g. Chapra), a warehouse user who opens the
  search **without** choosing a target store will see **one row per served store** for the same
  product. That's safe and by design (they only ever see stores their warehouse serves) but it is
  **not de-duplicated**. In normal use this shouldn't surface — both real screens (Transfers,
  Replenishment) force a store to be picked first.

### Not fixed in this pass (flagged for a future session)
1. **Security, separate change needed:** the transfer **list** endpoint
   (`packages/admin/src/routes/transfer/controller.js`, lines ~29-38) lets a `?storeId=` /
   `?warehouseId=` query param **override the tenancy lock for every role** — a store admin can read
   another store's transfers, a warehouse user another warehouse's discrepancy report. Deferred here
   only because that file already carries unrelated unreviewed work-in-progress. — **FIXED
   2026-08-09, see the section below.**
2. `getAdminCatalogSummary` (the counts endpoint next to this list) was **not** given the same store
   scoping. Harmless today, but counts could contradict the rows shown if someone adds the parameter
   there later.
3. A shared `assertStoreServedByWarehouse` helper should be extracted — the same check is copied
   across several controllers, and one remaining copy still has the uppercase-hex bug fixed here.

---

## Fix (2026-08-09): Stock Transfers list & Transfer Discrepancies report weren't locked to your own store/warehouse

**Area:** two admin API endpoints — same class of bug as the fix above, different endpoints.
- `GET /admin/transfer` — Warehouse → **Stock Transfers** list
- `GET /admin/transfer/discrepancies` — Warehouse → **Transfer Discrepancies** report
- `packages/admin/src/routes/transfer/controller.js`

**PR/deploy:** backend only, `dapi.haper.in`. **No admin FE change** — neither screen sends
`storeId`/`warehouseId` today, so nothing on screen changes for anyone. Already committed and
pushed to `dev`, inside commit `45be680` — it got swept into an unrelated feature commit by a
parallel commit of the whole tree, so it doesn't have its own commit; look inside `45be680` for the
diff.

### The bug (what a hand-crafted web address could do)
Both endpoints support optional `?storeId=` and `?warehouseId=` filters, meant only for the super
admin to narrow results. The code applied them for **every** role, and they **overwrote** the normal
lock that keeps you inside your own store or warehouse. Nothing had to be hacked — just a different
id typed into the browser address bar.

Two real examples of what used to work:
- A **store admin** for one store could open `.../admin/transfer?storeId=<another store's id>` and
  read **that other store's** transfer list — item names, SKUs, quantities, the other store's name.
- A **warehouse staff** member could open
  `.../admin/transfer/discrepancies?warehouseId=<another warehouse's id>` and read that other
  warehouse's shortfall report — **which shows rupee values**.

### Rules now enforced (identical on both endpoints)

| Who is logged in | What they can filter to |
|---|---|
| Super admin | Anything — unchanged. Any store, any warehouse, or no filter (sees everything). |
| Store admin / manager / support | Always locked to their own store. Their **own** store id works exactly like passing no filter at all. Another store's id → ❌ "You do not have access to this store." |
| Warehouse manager / staff | Always locked to their own warehouse. Their **own** warehouse id works; another warehouse's id → ❌ "You do not have access to this warehouse." They may narrow further to a store their warehouse **serves**; a store served by a **different** warehouse → ❌ "Store is not served by this warehouse." |

Fixed in passing: a store id typed in **UPPERCASE** used to be wrongly rejected — it now works the
same as lowercase (the same underlying quirk as the catalog-search fix above).

### Steps — backend jest (in-memory)
`cd packages/admin && NODE_ENV=test npx jest transfer-list-scope.test.js`
- ✅ 24 cases covering both endpoints (one set per row of the table above, ×2 endpoints, plus the
  uppercase-id case), all green.
- Full backend regression: **66 suites / 1139 tests** passing.

### Manual verification (API only — neither screen sends these params)
Since no screen sends `storeId`/`warehouseId` today, there's nothing to click through in the admin
FE for the fix itself. Verify with a direct API call (Postman/curl, logged-in session) against
`dapi.haper.in`:
1. ✅ **The original attack, store side (most important):** log in as a store admin → call
   `GET /admin/transfer?storeId=<a different store's id>` → blocked: "You do not have access to this
   store."
2. ✅ **The original attack, warehouse side (most important):** log in as warehouse staff → call
   `GET /admin/transfer/discrepancies?warehouseId=<a different warehouse's id>` → blocked: "You do
   not have access to this warehouse."
3. ✅ Same store admin → call with **their own** store id → identical rows to calling with no
   `storeId` at all.
4. ✅ Same warehouse staff → call with `storeId=<a store their warehouse serves>` → narrowed to that
   store, still succeeds.
5. ❌ Same warehouse staff → call with `storeId=<a store a DIFFERENT warehouse serves>` → "Store is
   not served by this warehouse."
6. ✅ Log in as super admin → call either endpoint with any `storeId`/`warehouseId`, or with none at
   all → unchanged, works exactly as before.

### Regression check — normal screens must look untouched
None of these send `storeId`/`warehouseId`, so nothing on screen should change for anyone:
- ✅ Warehouse → **Stock Transfers** list
- ✅ **Warehouse Dashboard**
- ✅ Warehouse → **Transfer Discrepancies**

### Edge cases / notes
- A store a warehouse serves but which is currently **deactivated** quietly disappears from the
  allowed list — naming it explicitly still gives "Store is not served by this warehouse." This is
  known, existing behaviour (same as the catalog-search fix above), not a new bug — don't re-report
  it.

### Not fixed in this pass (flagged for a future session; reviewer-rated)
1. **HIGH — same bug, stock-movement ledger:** `packages/admin/src/routes/ledger/controller.js:28-29`.
   `VIEW_LEDGER` is held by both warehouse manager and warehouse staff, so
   `GET /admin/ledger?storeId=<another store>` returns another tenant's full stock-movement history.
   — **FIXED 2026-08-09, see the section below.**
2. **HIGH — same bug, worse, in replenishment:**
   `packages/admin/src/routes/replenishment/controller.js:63-67`. The lock is wrongly applied even to
   the **super admin** (narrows them by mistake), and then every role can override both filters.
   Reachable by store roles and warehouse roles. — **FIXED 2026-08-09, see the section below.**
3. **MEDIUM — no tenancy check at all on "get one by id":**
   `packages/admin/src/routes/replenishment/controller.js:75-83` and
   `packages/admin/src/routes/transfer/controller.js:665-673`. Knowing a record's id is enough to
   read it, regardless of which tenant it belongs to. — **FIXED 2026-08-09, see the section below.**
4. The role-check logic is now hand-copied in **four places** (this fix, ledger, replenishment ×2).
   It should become one shared helper — the day one copy drifts, one endpoint is wrong. — **FIXED
   2026-08-09, see the section below.**

---

## Fix (2026-08-09): Stock Ledger, Replenishment list, and "open one by id" weren't locked to your own store/warehouse

**Area:** the third and final part of the same problem as the two fixes above.
- `GET /admin/ledger` — Warehouse → **Stock Ledger** list
- `GET /admin/replenishment` — Warehouse → **Replenishment** list
- `GET /admin/transfer/:id` — opening a single transfer
- `GET /admin/replenishment/:id` — opening a single replenishment request
- `packages/admin/src/routes/ledger/controller.js`
- `packages/admin/src/routes/replenishment/controller.js`
- `packages/admin/src/routes/transfer/controller.js`
- A new shared store/warehouse-scoping rule, now used by all three controllers together (Transfers,
  Ledger, Replenishment) instead of four hand-copied copies.

**PR/deploy:** backend only, scope is `dev` (`dapi.haper.in`). No admin FE change was needed. **Not
yet committed** as of this writing — the change has been finished and reviewed (verdict: approve, no
critical or high findings), but don't treat it as live on `dev` until it's actually committed and
pushed.

### The bug (what a hand-crafted web address could do)
Several admin screens support optional `?storeId=` and `?warehouseId=` filters in the web address.
Those filters were meant for the super admin, but the code let **anyone** use them, and they
**overwrote** the lock that normally keeps you inside your own store or warehouse.

Four things were closed:
1. **Stock Ledger list** (`GET /admin/ledger`) — a store user could put another store's id in the
   address bar and read that store's entire stock-movement history; a warehouse user could put
   another warehouse's id in and read that warehouse's full ledger.
2. **Replenishment list** (`GET /admin/replenishment`) — a store admin could read any other store's
   replenishment requests. This one had a second, separate bug: the lock was applied even to the
   **super admin**, so a super admin was being silently limited to whichever store was picked in the
   top switcher.
3. **Open one transfer by id** (`GET /admin/transfer/:id`) — no ownership check at all. If you knew
   the id, you could open another store's or warehouse's transfer, including its items, quantities
   and cost prices.
4. **Open one replenishment request by id** (`GET /admin/replenishment/:id`) — same problem, same
   fix.

All of this now goes through **one shared rule** used by Transfers, the Ledger and Replenishment
together — previously the same logic was hand-copied in four places, and copies drift (that's how
the super-admin bug in point 2 happened).

### Rules now enforced (Stock Ledger and Replenishment lists behave identically)

| Who is logged in | What they can filter to |
|---|---|
| Super admin | Anything. No filter = everything. |
| Store admin / manager / support | Locked to their own store. Their own store's id works normally; another store's id is refused: ❌ "You do not have access to this store." |
| Warehouse manager / staff | Locked to their own warehouse. Their own warehouse id works; another warehouse's id is refused: ❌ "You do not have access to this warehouse." They may narrow to a store their warehouse serves; a store served by a different warehouse is refused: ❌ "Store is not served by this warehouse." |

**Opening a single transfer or replenishment request by id:** you get it only if it belongs to your
own store or your own warehouse; otherwise ❌ 403. An id that doesn't exist at all still gives a
plain "not found" (404) — so nobody can probe which ids exist by comparing 403 vs 404.

### One deliberate change to know about
As **super admin**, the Replenishment list used to be silently filtered to whichever store was picked
in the top switcher. It is now **global** — every store's requests — which matches how Transfers and
the Ledger already behaved, and fixes the Warehouse Dashboard showing global transfer tiles next to a
store-filtered requests tile.

⚠️ The Replenishment table currently has **no Store column**, so with several stores live it can be
hard to tell whose request is whose — see the follow-up below.

### Steps — backend jest (in-memory)
`cd packages/admin && NODE_ENV=test npx jest ledger-replenishment-scope.test.js`
- ✅ 29 cases covering both list endpoints and both "open by id" endpoints, all green.
- Full backend regression: **67 suites / 1168 tests** passing.

### Steps — admin FE (`damin.haper.in`, manual)
1. ✅ **The deliberate change:** log in as super admin, pick any single store in the top switcher,
   open Warehouse → **Replenishment** → the list now shows **every** store's requests, not just the
   switcher's store.
2. ✅ Warehouse user → Warehouse → **Replenishment** → narrow to a store their warehouse serves →
   list narrows to that store, still works.
3. ✅ Warehouse user → Warehouse → **Stock Ledger** → narrow to a store their warehouse serves → list
   comes back **empty**. Expected — see Edge cases below, not a bug.

### Manual verification of the attacks (API only — no real screen lets you type a cross-tenant id)
Verify with a direct API call (Postman/curl, logged-in session) against `dapi.haper.in`:
1. ✅ **Original attack, ledger/store side (most important):** store admin → `GET
   /admin/ledger?storeId=<another store's id>` → blocked: "You do not have access to this store."
2. ✅ **Original attack, ledger/warehouse side (most important):** warehouse staff → `GET
   /admin/ledger?warehouseId=<another warehouse's id>` → blocked: "You do not have access to this
   warehouse."
3. ✅ **Original attack, replenishment side (most important):** store admin → `GET
   /admin/replenishment?storeId=<another store's id>` → blocked: "You do not have access to this
   store."
4. ✅ **Original attack, open-a-transfer-by-id (most important):** store admin → `GET
   /admin/transfer/<another store's transfer id>` → ❌ 403.
5. ✅ **Original attack, open-a-replenishment-by-id (most important):** store admin → `GET
   /admin/replenishment/<another store's request id>` → ❌ 403.
6. ✅ Either "open by id" endpoint, an id that doesn't exist at all → plain 404 "not found", not 403.
7. ✅ Store admin → same ledger/replenishment calls with **their own** store id → identical result to
   passing no filter at all (proves nothing was over-tightened).
8. ✅ Super admin → any of the above calls, any id or none → unchanged, works exactly as before.

### Regression checks — these screens must look and behave exactly as before
- ✅ Warehouse → **Stock Ledger**
- ✅ Warehouse → **Replenishment**
- ✅ **Warehouse Dashboard**
- ✅ Warehouse → **Warehouses** → stock detail popup
- ✅ Warehouse → **Stock Transfers**
- ✅ **Transfer Discrepancies**

### Edge cases / notes
- Uppercase and lowercase ids now behave the same **everywhere** — ledger, replenishment, and open-by-
  id all share the one uppercase-hex fix noted in the two sections above.
- ⚠️ **Known quirk, not a bug — don't re-file it:** on the **Stock Ledger only**, a warehouse user who
  narrows by store gets an **empty list**. Each ledger row belongs to *either* a warehouse *or* a
  store, never both, so asking for "my warehouse AND that store" matches nothing. It's safe (shows
  nothing rather than too much) and behaved this way before this fix too. Transfers and Replenishment
  are unaffected — their records carry both a store and a warehouse.

### Not fixed in this pass (flagged for a future session)
1. The Replenishment list now shows every store's requests to a super admin, but the table has **no
   Store column** (and no store filter) to tell them apart. The Transfers list already has this
   column — Replenishment should get one too.
2. `GET /admin/warehouse` is still unscoped — a warehouse staff member can list every warehouse's name
   and details (no stock numbers). Flagged for the security audit, not fixed here.

---

## Feature (2026-09-19): "Missing Shelf" filter on `GET /admin/item/catalog`

**What:** new optional query param `missingShelf=true` lists items with **no shelf assigned**, so ops can
work through them. Sibling of `missingBarcode` / `missingSellingPrice`; it ANDs with `q`, `storeId`,
`status`, `categoryId` and the other chips. `catalog-summary` ignores it (same as the sibling chips).
**Needs a backend deploy** (admin chip is built separately against this param).

**"No shelf" means the item's `location` is:** missing, `null`, empty `""`, whitespace-only, or the
placeholder `DefaultShelf1` (any letter case). Constant: `ItemConstants.defaultShelf`.

### Steps — backend jest (in-memory)
`cd packages/admin && NODE_ENV=test npx jest __tests__/items-missing-shelf.test.js` → 6 tests green.

### Steps — manual (API, dev `dapi.haper.in`, admin token)
- ✅ `GET /admin/item/catalog?page=1&limit=100&missingShelf=true` → every row has `location` of `""` /
  `DefaultShelf1` / blank; `total` matches. (Example: item on shelf `L3` is NOT listed.)
- ✅ `...&missingShelf=true&q=<part of a name>` → only shelf-less items whose name matches.
- ✅ `...&missingShelf=true&status=ACTIVE&missingBarcode=true` → intersection of all three.
- ✅ Give a listed item a real shelf (e.g. `A3`) on the Items page → it drops out of the list.
- ✅ Set a listed item's shelf back to blank / `DefaultShelf1` → it comes back.
- ❌ `missingShelf=abc` → 4xx validation error (boolean only).
- ✅ No `missingShelf` param, or `missingShelf=false` → list unchanged from before.

### Edge cases
- ❌ A lookalike such as `L3-DefaultShelf1` or `DefaultShelf12` is a real value → must NOT be listed.
- `q=DefaultShelf1` (search by shelf) + `missingShelf=true` still works — the two `$or`s are AND-composed.
- Counts in `catalog-summary` do not change when the param is sent.

---

## Feature (2026-09-21): Shelf modes + shelf-first ordering on `GET /admin/item/catalog`

**What:** the Items page gets a **Shelf dropdown** and a **"shelved first"** ordering toggle. Two new
optional query params on the same endpoint:

- `shelf=with|without|all`
  - `without` — items with **no shelf** (identical to the existing `missingShelf=true`).
  - `with` — the **exact complement**: items whose `location` is a real shelf.
  - `all` (or param omitted) — no shelf filtering at all.
- `shelfFirst=true|false` (default `false`) — when true, items **with** a real shelf come **before**
  items without one; the chosen `sortBy`/`sortOrder` (`createdAt|name|price|quantity`) still orders
  **inside** each group. Pagination and `total` stay correct across the group boundary.

Both params AND-compose with every existing chip (`q`, `storeId`, `categoryId`, `subCategoryId`,
`status`, `stockState`, `expiringDays`, `missingCostPrice`, `missingBarcode`, `missingSellingPrice`).
`catalog-summary` accepts and **ignores** both, same as its sibling chips. **Needs a backend deploy**
(the admin dropdown is built separately against these params).

**Backward compatibility:** `missingShelf=true` is unchanged and still supported — it is exactly
`shelf=without`, and it **wins** if both are sent; with `shelf` omitted and `shelfFirst` off/omitted
the endpoint returns precisely what it returned before (same query, same order, same response shape),
so every existing caller — admin Items page, warehouse/transfer item pickers — is unaffected.

**"No shelf" means the item's `location` is:** missing, `null`, empty `""`, whitespace-only, or the
placeholder `DefaultShelf1` (any letter case). Constant: `ItemConstants.defaultShelf`. `with` is
derived as the literal `$nor` of that same list, so the two modes can never drift apart.

### Steps — backend jest (in-memory)
`cd packages/admin && NODE_ENV=test npx jest items-shelf-modes items-missing-shelf --runInBand` →
all green (`items-missing-shelf.test.js` must stay green and unchanged).

### Steps — manual (API, dev `dapi.haper.in`, admin token)
Set once: `T=<admin jwt>`, `S=<store id>`, `H="-H \"Authorization: Bearer $T\" -H \"x-store-id: $S\""`.

- ✅ **with**
  `curl -s "https://dapi.haper.in/admin/item/catalog?page=1&limit=100&shelf=with" -H "Authorization: Bearer $T" -H "x-store-id: $S"`
  → every row has a real `location` (e.g. `L3`, `AW3`); no row is blank / `DefaultShelf1`.
- ✅ **without**
  `curl -s ".../admin/item/catalog?page=1&limit=100&shelf=without" ...`
  → identical rows and `total` to `...&missingShelf=true` (run both and compare).
- ✅ **all / omitted**
  `...&shelf=all` and the same URL with no `shelf` param → identical, and the `total` equals
  `with.total + without.total` (the two modes partition the catalog exactly).
- ✅ **missingShelf wins**
  `...&missingShelf=true&shelf=with` → the **shelf-less** list (legacy param takes precedence).
- ✅ **shelf-first ordering**
  `...&shelfFirst=true&sortBy=name&sortOrder=asc` → all shelved rows first (A→Z among themselves),
  then all unshelved rows (A→Z among themselves). Flip `sortOrder=desc` → both groups reverse, the
  group order does not.
- ✅ **page-boundary check (the important one)** — with e.g. 3 shelved + 3 unshelved rows:
  `...&shelfFirst=true&sortBy=name&sortOrder=asc&limit=2&page=1`, then `page=2`, then `page=3`.
  Page 2 must **straddle the boundary** (last shelved row, then the first unshelved row), every page
  must report the same `total` (6), and the 6 rows across the 3 pages must have **no duplicates and
  no gaps**.
- ✅ **composes** `...&shelfFirst=true&shelf=with&status=ACTIVE&stockState=instock&missingBarcode=true&q=<name>`
  → intersection of all of them, still shelved-first ordered.
- ✅ `...&shelf=with&q=AW3` (search by the shelf code itself) → still works; `...&shelf=without&q=AW3`
  → `total: 0`.
- ✅ **response shape unchanged** — a `shelfFirst=true` row has exactly the same fields as a normal
  row (incl. `pricePerUnit` / `costPerUnit`), and no `__hasShelf` field leaks out.
- ✅ **cost redaction still applies** — repeat the `shelfFirst=true` call with a **store_admin /
  manager** token → `costPrice` and `costPerUnit` absent, `sellingPrice` present.
- ❌ `shelf=maybe` → 403 validation error (only `with|without|all`).
- ❌ `shelfFirst=abc` → 403 validation error (boolean only).
- ✅ `shelfFirst=false` or omitted → list byte-for-byte what it was before this change.

### Edge cases
- ❌ A lookalike such as `L3-DefaultShelf1` or `DefaultShelf12` is a **real shelf** → it must appear
  under `shelf=with` (and in the shelved group), never under `without`.
- `defaultshelf1` / `  DefaultShelf1  ` (any case, surrounding spaces) count as **no shelf**.
- A `location` written outside the app as a non-string is treated as a real shelf on both paths.
- A `location` that is only a non-breaking space (U+00A0) counts as a **real shelf** on both paths
  (only ASCII whitespace — space, tab, newline, CR, FF, VT — counts as blank).
- Non-string `location` values (number, boolean, array, object) never break `shelfFirst=true` (still
  200) and are grouped exactly like `shelf=with`.
- ✅ Store admin of store A with `shelfFirst=true` or `shelf=with` never sees store B's items;
  super admin is scoped by `x-store-id` / `?storeId=` the same as the normal list.
- Counts in `catalog-summary` do not change when either param is sent.

## Popular filter + sort (`popular`, `sortBy=popular`)
"Popular" = the item's existing `isSuggested` flag (set per item via `PATCH /admin/item/:id`).
No schema change, no migration. Backend only; deploy of haper-backend needed.

### Automated
`cd packages/admin && NODE_ENV=test npx jest items-popular-filter-sort items-shelf-modes --runInBand --coverage=false` → green.

### Steps — manual (API, dev `dapi.haper.in`, admin token; `T`/`S` as above)
- ✅ **filter** `curl -s "https://dapi.haper.in/admin/item/catalog?page=1&limit=100&popular=true" -H "Authorization: Bearer $T" -H "x-store-id: $S"`
  → every row has `isSuggested: true`; items with `false` or no flag are absent.
- ✅ `...&popular=false` or omitted → list byte-for-byte what it was before this change.
- ✅ **composes** `...&popular=true&shelf=with&status=ACTIVE&stockState=instock&missingBarcode=true&q=<name>`
  → intersection of all of them; also with `missingCostPrice=true`.
- ✅ **popular-first sort** `...&sortBy=popular` → all popular rows first, then the rest. Inside each
  group the normal default order applies (newest first, `important` items first among the rest).
  `sortOrder=asc` → oldest first **inside each group**; the popular group still comes first
  (sortOrder never flips the group).
- ✅ **page boundary** — e.g. 3 popular + 3 other rows, `...&sortBy=popular&limit=2&page=1..3`:
  page 2 straddles (last popular, first other), `total` is 6 on every page, no dupes/gaps.
- ✅ **with shelf-first** `...&shelfFirst=true&sortBy=popular` → priority is
  **shelved > popular > newest**. Example order: shelved+popular, shelved+not-popular,
  unshelved+popular, unshelved+not-popular.
- ✅ **response shape** — a `sortBy=popular` row has the same fields as a normal row; no `__isPopular`
  / `__hasShelf` field leaks out. With a store_admin/manager token `costPrice`/`costPerUnit` are absent.
- ✅ Store admin of store A never sees store B's items on `sortBy=popular` / `popular=true`.
- ❌ `popular=abc` → 403 (boolean only). ❌ `sortBy=bogus` → 403.
- `catalog-summary` accepts `popular` / `sortBy=popular` but its counts do not change.

## Relevance: name matches first, word-start tags (admin Items page)
Backend only (`getAdminCatalogPage` / `getAdminCatalogSummary`); deploy haper-backend to dev. Automated: `cd packages/admin && NODE_ENV=test npx jest admin-item-catalog-search-relevance --runInBand --coverage=false`.
- ✅ Search `rin` → Rin products (Rin Detergent Bar etc.) are on page 1, first; Brinjal / Mirinda / Glycerin still match but rank below them. The tiles/total equal the list total.
- ✅ Tags / category / sub-category match at a word START only: `drink` finds items tagged "drink,beverage"; `rin` no longer pulls in Dabur Honey / Glucon-D just because they are tagged "drink".
- ✅ Partial barcode, iId or shelf code (e.g. `0301234`, `B02`) still finds the item; `rin bar` (multi-word) works.
- ❌ Queries like `rin(` or `a.b` return a normal (maybe empty) list, never an error.
