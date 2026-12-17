# Plan: flat-rupee bulk tiers (Haper Business)

Status: APPROVED 2026-12-17. Planner: Shavinder. Date: 2026-12-17.
Builds on `plan-b2b-business-mode.md` (T1-T9) and `design-wholesale-flat-tiers.md` (designer draft, UI copy lives there).
Example used throughout: Maggi Pack of 100, store price Rs 1,150 a pack.

## 0. Decisions (ASSUMED, flip-able) and what flipping costs
| # | Assumed | Flip cost |
|---|---|---|
| D1 | Flat = "Rs X off EACH unit" (each pack for a pack item). 10 packs at Rs 23 off = Rs 230 off. | "Fixed unit price" later = a 3rd row key (`fixedPrice`); same inference design, small. "Rs off whole line" = new maths + parity tests, medium. |
| D2 | One product = all-percent OR all-flat tiers, never mixed. | Mixing later = relax one validator rule + add a price-aware "must rise" check. Cheap, because the type is per ROW (see D4). |
| D3 | Flat amount: > 0, max 2 decimals, strictly rising across tiers, AND at most 50% of the LOWEST store price of that product (same ceiling as today's 50% max percent). | Cap number is one constant (`MAX_FLAT_FRACTION = 0.5`). |
| D4 | Storage = per-row key: percent row `{minQty, percent}` (unchanged), flat row `{minQty, flatOff}`. No `type` field is stored; type is inferred from which key is present. | Backward-compatible by construction (see section 7). |
| D5 | At checkout, if a store's price has since dropped so the flat amount is now > 50% of that store's price (or would leave < Rs 1), the tier is NOT applied (full price), and an error is logged. Same "fail to no discount" rule today's code uses. | Alternative "fall back to the next lower tier" = ~10 lines + tests. |
| D6 | Old Android builds get a computed `percent` on flat tiers (Rs 23 of Rs 1,150 = "2% off") so their Bulk price table still shows. The rupee price column and the money charged are exact. | Hiding flat tiers from old builds instead = just do not send `percent`; old Android already drops rows without it. |

## 1. Goal
Let the super admin set Haper Business bulk tiers in rupees ("from 10 packs, Rs 23 off each") as well as in percent. Customers see the same prices in the item page, cart, checkout, order and GST invoice. Old app builds keep working and charge the same money the server works out.

Acceptance criteria (done means):
- [ ] F1. Admin "Bulk discounts" has a type switch "% off | Rs off per pack". Default and every existing product = "% off". Existing percent products look and behave exactly as before.
- [ ] F2. Saving flat tiers rejects: blank or 0 amount, more than 2 decimals, amount not higher than the row above, amount above 50% of the lowest store price ("Must be at most Rs 575 (half the lowest store price Rs 1,150)"). Mixed rows are rejected.
- [ ] F3. Below-cost warning + "I understand" tick works for flat (e.g. cost Rs 1,140, Rs 23 off gives Rs 1,127, so it warns).
- [ ] F4. Item page Bulk price row: "10+ packs, Rs 23 off, Rs 1,127 each" (new Android). Old Android shows "2% off, Rs 1,127 each".
- [ ] F5. Cart, qty 12: struck Rs 1,150, Rs 1,127 each, chip "₹23 OFF bulk", line Rs 13,524, nudge "Add 3 more to save ₹30 per pack" (new Android). Bill Discount row includes Rs 276.
- [ ] F6. Checkout (instant and scheduled) charges exactly the cart number. Order line: `salePrice` 1127, `originalSalePrice` 1150, `discountAmount` 23, `appliedDiscounts` `[{kind:"WHOLESALE_TIER", minQty:10, type:"FLAT", value:23, amount:23}]`, `discountTotal` includes 276.
- [ ] F7. GST invoice line amount = 1127 x 12; refund and order-edit use the paid price (same as percent).
- [ ] F8. Every existing percent tier test (T1-T9) still passes unchanged.

## 2. Current state (read from code, dev branch)
- Pure rule: `haper-backend/packages/shared/utils/wholesale-tier.utils.js` (`validateTiers`, `usableTiers` fail-open, `resolveTier`, `nextTier` (exported, no prod caller), `applyTiersToOrderLines` writes `type:"PERCENT"`).
- Storage: `wholesaleTiers` subdoc `{minQty, percent}` on BOTH `shared/models/products.schema.js:75` AND `shared/models/items.schema.js:117` (store items get a copy). Mongoose strict mode silently DROPS any key not in these subdocs.
- Fan-out to store items: `shared/repositories/product.repository.js:83` maps rows to `{minQty, percent}` only (drops new keys).
- Readers of the tier: cart preview `user/src/routes/cart/controller.js:92-117` (label `"2% OFF bulk"` hardcoded to percent); presenter `shared/utils/variant-present.utils.js:186-196` (`wholesale.tiers[] = {minQty, percent, unitPrice}`); checkout `user/src/routes/order/controller.js:379` (raw `tierSource`) and `:1363`/`:1945` (both call `applyTiersToOrderLines`; NO edit needed there).
- Admin: `admin/src/routes/product/controller.js` `checkedTiers` (:101, strips to `{minQty, percent}`), `tierRowsForIId` (:108) has a SECOND copy of the price formula (:129), `belowCostRows`, `sameTiers` (JSON.stringify compare). Routes are SUPER_ADMIN only (`router.js:38`). Create path has no store items yet, so no price check there.
- Order schema `orders.schema.js:211` `appliedDiscounts.type` already documents `"PERCENT" | "FLAT"` (discount rules use FLAT = Rs off per unit). `discount.utils.toCustomerDiscounts` already labels FLAT as "₹23 OFF" in customer order history.
- Type-agnostic (read paid `salePrice` / rupee `discountAmount`, never the percent): `invoice.utils.js:134,192`, `order-edit.utils.js:256-286` (carries the snapshot, never re-resolves), refunds, profit (sale-time `costPrice`). No report or admin order screen reads tier percent (grep: zero hits).
- Admin FE: `haper-admin/src/types/product.ts`, `src/pages/Products/productForm.ts` (`tierErrors`, `parseTiers`, `rowsFromTiers`, `previewLines` = THIRD copy of the formula at :140), `WholesaleTiersField.tsx`, `useWholesaleTierPreview.ts`, `ProductModal.tsx`.
- Clients: ONLY Android renders tiers (`data/model/HomeModels.kt:128 WholesaleTier{minQty, percent, unitPrice}`, `util/BulkTiers.kt`, `itemdetail/BulkPriceCard.kt`, `cart/CartBulkParts.kt`). Android `usableTiers` DROPS any row whose `percent` is null or 0. iOS and haper-web have no tier code (Business mode not started, `client-followups.md` rows "to do").
- Correction to the design draft section 5: an old Android build does NOT crash on a flat tier without `percent`; it silently hides that row (and the nudge).

## 3. Proposed design
One pure rule, one place. All maths stays in `wholesale-tier.utils.js`; every other copy of the formula calls it.
- `tierType(row)`: `"FLAT"` if `flatOff` is a number, else `"PERCENT"`. A row with both keys is invalid.
- `tierUnitPrice(row, price)`: PERCENT `round2(price * (1 - percent/100))` (unchanged expression); FLAT `round2(price - flatOff)`.
- `validateTiers` (static, no price): existing qty rules; all rows same type; PERCENT rules unchanged; FLAT `flatOff > 0`, 2dp, `<= MAX_FLAT_ABS` (Rs 100,000 sanity), strictly rising.
- `resolveTier` adds `type`, `value` (percent or flatOff) to its result; percent path byte-identical. FLAT extra runtime guard: `flatOff <= MAX_FLAT_FRACTION * price`, else null + `console.error` (D5). Existing `MIN_SANE_UNIT_PRICE` guard applies to both.
- `applyTiersToOrderLines`: `type: resolved.type, value: resolved.value` instead of hardcoded `"PERCENT"`.
- `tierLabels(resolved)`: chip `"2% OFF bulk"` / `"₹23 OFF bulk"`; row `"2% off"` / `"₹23 off"`. Rupee format: whole numbers without decimals, else 2dp (₹23, ₹2.50).
- Price-aware save check (admin controller only, needs store prices): flat rows must be `<= 0.5 x` the lowest `sellingPrice > 0` among the product's store items (one `findOne(...).sort({sellingPrice:1})`, NOT the capped `BELOW_COST_SCAN_LIMIT` scan). No store items yet (create) = skip; runtime guard D5 covers it.

Data flow (unchanged shape): admin save -> product master -> fan-out copies rows to every store item -> cart/presenter/checkout read the item's rows -> `resolveTier` -> order line stores paid `salePrice` + `appliedDiscounts`. Invoice/refund/edit read only paid rupees.

Rounding: prices are 2dp (resolveTier already refuses non-2dp prices); flatOff is 2dp; so `finalUnit = price - flatOff` exactly and `perUnitOff = flatOff`. Cart (total minus off x qty) and checkout (sum of rounded unit prices) agree to the paisa, same argument as percent.

## 4. Data model changes
- `products.schema.js:75` and `items.schema.js:117`: subdoc becomes `{minQty: Number, percent: Number, flatOff: Number}`. No defaults (keys exist only when set).
- No migration, no backfill, no new index. Existing rows stay `{minQty, percent}` = percent. Nothing for the user to run.

## 5. API contract (all additive; nothing renamed or removed)
- Admin `PATCH/POST /admin/product[/:id]` body `wholesaleTiers`: rows `{minQty, percent}` OR `{minQty, flatOff}`. Old admin builds send percent rows = unchanged. New 400 reasons under `errorType:"WHOLESALE_TIERS"`: `TIERS_INVALID` (static, includes mixed/flat rules), `TIERS_FLAT_TOO_HIGH` (with `data.maxFlatOff`, `data.lowestPrice`). 409 `TIERS_BELOW_COST` rows gain `type`, `flatOff` (keep `percent`, null for flat).
- Admin `POST /admin/product/:id/wholesale-tiers/preview`: per-tier rows gain `type`, `flatOff`, `perUnitOff`; `unitPrice` now from `tierUnitPrice`.
- Customer item JSON `wholesale.tiers[]`: today `{minQty, percent, unitPrice}`; add `type` ("PERCENT"|"FLAT"), `flatOff` (number|absent), `perUnitOff` (rupees off at this store's price), `offLabel` ("2% off" / "₹23 off"). For FLAT, `percent` = `round2(perUnitOff / price x 100)` floored at 0.01, display-only, for old builds (D6).
- Cart line `discountLabel`: "₹23 OFF bulk" for flat (old apps print it as-is). Cart `discount.labels` likewise.
- Order line `appliedDiscounts[]`: `type:"FLAT", value: flatOff`. Customer order detail already projects to `{label:"₹23 OFF", amount:23}`.
- Auth unchanged: product master routes stay `requireRole(SUPER_ADMIN)`.

## 6. Build order (one task = one reviewable change; lanes own disjoint files)
Lane BE (backend engineer; serial). Review: rajit-backend-arch (design of 6.1), hemant-payments (6.1-6.4), navjot-security (6.4).
1. DONE 2026-12-17. `packages/shared/utils/wholesale-tier.utils.js` (+ export `tierType`, `tierUnitPrice`, `tierLabels`, `MAX_FLAT_FRACTION`) and `packages/user/__tests__/wholesale-tier-utils.test.js`. Percent outputs must be byte-identical (golden test over today's T-fixtures).
2. DONE 2026-12-17. `packages/shared/models/products.schema.js`, `packages/shared/models/items.schema.js`, `packages/shared/repositories/product.repository.js:83` (copy only the keys present; never write `percent: undefined`), `packages/admin/__tests__/variant-product-sync.test.js` (flat row survives fan-out to items: the strict-mode trap).
3. DONE 2026-12-17. `packages/user/src/routes/cart/controller.js` (label via `tierLabels`), `packages/shared/utils/variant-present.utils.js` (`tiersBlock` new fields + derived percent), tests `wholesale-cart.test.js`, `wholesale-tier-presenter.test.js`.
4. DONE 2026-12-17. `packages/admin/src/routes/product/controller.js` (`checkedTiers` keeps the right keys; `tierRowsForIId` uses `tierUnitPrice` (delete the duplicate formula); `belowCostRows` type fields; price-aware cap; `sameTiers` compares normalised rows) and `packages/admin/__tests__/product-wholesale-tiers.test.js`. `validator.js` unchanged (row rules live in the util).
5. DONE 2026-12-17. Checkout: NO code change in `user/src/routes/order/controller.js`. Add flat cases to `wholesale-tier-checkout.test.js` and `wholesale-tier-edge.test.js` (both placeOrder and placeScheduledOrder; invoice; edit; refund).
Lane ADMIN-FE (after BE 4 is on dev). Designer copy: `design-wholesale-flat-tiers.md` section 1.
6. `haper-admin/src/types/product.ts` (`WholesaleTier` = percent row | flat row), `src/pages/Products/productForm.ts` (`TierRow.type`, `tierErrors`/`parseTiers`/`rowsFromTiers`/`previewLines` type-aware; mirror of the backend rule), `productForm.test.ts`.
7. `src/pages/Products/WholesaleTiersField.tsx` (segmented control + switch-clears-rows dialog), `useWholesaleTierPreview.ts`, `ProductModal.tsx` (below-cost table, `TIERS_FLAT_TOO_HIGH` message), `ProductModal.test.tsx`. Review: chanchal-designer (UI sign-off).
Lane ANDROID (after BE 3 is on dev; can run parallel to ADMIN-FE).
8. `haper-android/app/src/main/java/com/bheldi/data/model/HomeModels.kt` (`WholesaleTier` + nullable `type`, `flatOff`, `perUnitOff`, `offLabel`), `util/BulkTiers.kt` (`usableTiers` accepts percent>0 OR flatOff>0; `TierNudge` carries type + amount; flat nudge "Add 3 more to save ₹30 per pack|unit"), tests `BulkTiersTest.kt`, `WholesaleBlockGsonTest.kt` (old JSON + new JSON).
9. `ui/screens/itemdetail/BulkPriceCard.kt`, `ui/screens/cart/CartBulkParts.kt` (show `offLabel`, fall back to percent formatting when absent; TalkBack strings).
Lane DOCS (any engineer, same session as the code, per project rule).
10. New `haper-misc/test-wholesale-flat-tiers.md` (F1-F8 + edge cases below as ✅/❌ steps); update `test-b2b-business-mode.md` (note T6 `type` may be FLAT), `test-retailer-wholesale-admin.md`, `client-followups.md` (iOS + web Business rows: use `offLabel`/`type`/`flatOff` from day one), and fix `design-wholesale-flat-tiers.md` section 5 (old build hides, does not crash).
iOS and haper-web: no code in this feature (they render no tiers today).

Deploy order: backend (1-5) -> admin (6-7) -> Android release (8-9). Until admin ships nobody can create a flat tier, so backend-first is inert. Until the new Android ships, old Android shows the derived "2% off" + exact rupee price.

## 7. Edge cases, risks, backward compatibility
HIGHEST-RISK SPOTS (money):
- R1. Strict-mode key drop. If `flatOff` is added to the product schema but not `items.schema.js`, or the fan-out map at `product.repository.js:83` is not updated, store items get `{minQty}` only -> `usableTiers` fails open -> retailer silently gets NO discount while admin shows one. Test 6.2 must assert the item doc, not the product.
- R2. Three copies of the price formula (util, admin controller :129, admin FE :140). Backend copy is deleted (calls `tierUnitPrice`); FE copy is a mirror with shared fixture values in its test.
- R3. Store price drops after save (flat Rs 23 on a store that later sells at Rs 40 = 57% off). Runtime guard D5 drops the tier for that store. Today's below-cost check also only runs at tier save, not at store price edit (existing gap, percent too) -> follow-up, not in scope.
- R4. Cart/checkout parity: both go through `resolveTier`; only 2dp prices and 2dp flatOff are accepted, so paise match. Parity test required for flat in both checkout paths.
- R5. Below-cost acknowledge bypass: the tick is server-checked (`acknowledgeBelowCost === true`) and audited; flat must use the same path (no new bypass). navjot-security to confirm the price-aware cap cannot be skipped by `acknowledgeBelowCost` (it must not).
Other edge cases:
- Mixed rows in one payload -> 400. Row with both `percent` and `flatOff` -> 400.
- Switching a product from percent to flat replaces all rows in one save (audit log records before/after).
- Pack item: flatOff is per pack (Rs 23 off a pack of 100, not per piece); `perUnitPrice` in the wholesale block stays price/units of the base price (unchanged).
- Order edit crossing a tier (12 -> 8 packs): keeps Rs 1,127 each (carried, never re-resolved), same as percent today. Added line in an edit gets no tier (unchanged).
- Partial cancel / refund: by paid `salePrice` (unchanged). Reopen: unchanged.
- Derived percent for old Android rounding to 0 (Rs 0.01 off Rs 5,000) -> floored at 0.01 so the row is not dropped.
- Variant groups / packs: fan-out is per master iId; packs have their own master and own tiers (unchanged).
Backward compatibility (what keeps working unchanged):
- Existing percent products, orders and stored rows: untouched; percent maths is the same expression; golden test.
- Old admin build: sends `{minQty, percent}` -> accepted. Opening a FLAT product in an OLD admin build would show "undefined" in the percent box; admin deploys with backend, so only a cached tab is exposed (risk: low, note in test guide).
- Old Android: gets `percent` (derived) + exact `unitPrice` + server `discountLabel`; charges the server price. Gson: all new keys nullable.
- iOS / web: no tier code; nothing to break.
- Order history: `toCustomerDiscounts` already handles FLAT.
Rollback: revert the backend commit(s). Stored flat rows then fail the old `validateTiers` (no `percent`) -> fail open to NO tier (full price, nobody undercharged), item page shows no bulk table. To roll back cleanly, super admin re-enters those products as percent (or removes tiers). Nothing irreversible; no data script.

## 8. Test strategy
Unit (backend util, mutation-testable; each guard has a test that fails if the guard is deleted): type inference; mixed rows; flat 0 / 3dp / not rising / > MAX_FLAT_ABS; runtime 50% guard (exactly 50% passes, 50%+0.01 fails); MIN_SANE guard for flat; percent golden outputs unchanged; labels (₹23, ₹2.50, 2%, 2.5%).
Integration (in-memory Mongo, `cd packages/<pkg> && NODE_ENV=test npx jest`): fan-out writes `flatOff` to store items; presenter JSON (new keys + derived percent, raw keys never leak); cart vs placeOrder vs placeScheduledOrder parity for flat AND percent at qty 9/10/12/15; order line fields (F6); invoice line = paid price; order-edit carry-forward; refund amount; admin save: cap 400, below-cost 409 + acknowledge, audit row, old percent payload accepted.
Admin FE: Vitest `productForm.test.ts` (same fixture numbers as backend), `ProductModal.test.tsx` (switch dialog, errors). Baseline stays 5 known failures; `tsc -b` + eslint no new errors.
Android: JVM tests `BulkTiersTest.kt`, `WholesaleBlockGsonTest.kt` (old percent JSON, new flat JSON, missing keys); `./gradlew assembleDebug`.

## 9. Owner questions (each with a recommendation)
1. Flat = "Rs off each pack" (D1)? Recommend YES (matches how retailers compare pack prices; same rule as discount rules' FLAT).
2. Percent and flat never mixed in one product (D2)? Recommend YES (easy to read, "more packs = more off" stays checkable).
3. Flat cap = 50% of the lowest store price (D3)? Recommend YES (same ceiling as the 50% max percent).
4. If a store's price later drops so the flat amount is over that cap: no bulk discount in that store (D5), or fall back to the next lower tier? Recommend NO DISCOUNT + error log for v1 (safest for money, same as today); revisit if it happens.
5. Old Android builds: show an approximate "2% off" for flat tiers (D6) or hide those rows until users update? Recommend SHOW (rupee price shown is exact; hiding means retailers on old builds never learn the bulk offer exists).
6. Show retailers "₹23 off" AND "₹1,127 each", or only the final price? Recommend BOTH (matches today's percent row).
7. Flat below cost in one store but not another: keep warn-and-tick (as percent today) or block? Recommend KEEP warn-and-tick (one behaviour for both types).
8. Store price edits that push an existing tier below cost are not checked today (percent too). Add a check later? Recommend a separate follow-up, not this feature.
