# Test: flat-rupee bulk tiers (Haper Business)

**Status (2026-12-17):** dev only. Backend, admin and Android are built, **not committed and not deployed**. No device or browser run of this guide has been done. iOS and web have no Business mode, so they have no steps here.
**Plan (approved):** `haper-misc/plan-wholesale-flat-tiers.md` (acceptance F1-F8 in section 1, API in section 5, edge cases in section 7).
**Design (UI copy):** `haper-misc/design-wholesale-flat-tiers.md`.
**Builds on:** `test-b2b-business-mode.md` (percent tiers T1-T12). Read it first. Nothing there changes for percent products.

**How to read the steps.**
- ✅ = this must be true. Tick it when you see it.
- ❌ = this must NOT happen. Tick it when you confirm it is absent.
- ⏳ = the owner has not decided yet. Both outcomes are written. Do not mark either as failed until the decision is recorded (see E1).

**Money on screen.** Android writes rupees as `₹1127` (no comma); paise show only when not whole (`₹1092.50`). The admin writes `Rs 1,127`. This guide uses `Rs` in prose and quotes the real screen text in steps.

---

## 1. What this is (a real example)

Until now a bulk tier was a percent: "10+ packs = 2% off". The super admin can now also set a tier in rupees: "10+ packs = Rs 23 off **each pack**".

Example. "Maggi Pack of 100" sells at Rs 1,150 a pack in the store.

| Packs in one cart line | Percent tiers (old) | Flat tiers (new) | Price per pack |
|---|---|---|---|
| 1 to 9 | none | none | Rs 1,150 |
| 10 to 14 | 2% off | Rs 23 off each | Rs 1,127 |
| 15 or more | 5% off | Rs 30 off each | Rs 1,120 |

12 packs: Rs 23 x 12 = Rs 276 off. Line = 12 x Rs 1,127 = **Rs 13,524** (without the tier: Rs 13,800).
15 packs: Rs 30 x 15 = Rs 450 off. Line = 15 x Rs 1,120 = **Rs 16,800**.

Rules to remember:
- "Rs off" is **per pack**, not off the whole line. 10 packs at Rs 23 off = Rs 230 off.
- One product uses **all percent or all flat** rows. Never mixed.
- The flat amount can be at most **half the lowest store price** of that product (Rs 575 when the lowest price is Rs 1,150).
- Packs have their own product, so "per pack" means per pack of 100, not per piece.

## 2. What is built (2026-12-17)

| Part | State |
|---|---|
| Backend: rule, storage, cart, checkout, order line, invoice, admin save and preview | Built, uncommitted |
| Admin: "% off \| Rs off per pack" switch in the Bulk discounts block | Built, uncommitted |
| Android: item page row, cart chip, nudge, set-quantity helper | Built, uncommitted, not device-tested |
| iOS, web | No Business mode yet. Nothing to test. See `client-followups.md` |

## 3. Deploy order

| Order | Part | Why |
|---|---|---|
| 1 | **Backend** (`user` and `admin` services; both ship `packages/shared`) | Inert alone. Nobody can create a flat tier until the admin ships. |
| 2 | **Admin** (`haper-admin`) | Only now can a super admin create flat tiers. |
| 3 | **Android build** | Until it ships, an old Android shows the approximate "2% off" with the exact rupee price (section 8). |

No migration, no data script, no new env var. Prod is a separate, user-run step. Nothing here changes prod.

## 4. Setup (fictional data only, on dev)

| Thing | Value |
|---|---|
| Store | "Sample Store Test" (dev), wholesale ON, retailer program ON |
| Retailer | Test Retailer One, shop "Sample Kirana", status APPROVED (same account as `test-b2b-business-mode.md` section 4) |
| Wholesale pack | "Maggi Pack of 100", wholesale-only, selling price Rs 1,150, stock 40, cost Rs 1,000 (set cost Rs 1,140 only for F3) |
| Second pack for the old-percent check | "Biscuit Pack of 24", wholesale-only, tiers 10 = 2%, 15 = 5% |
| Admin | A super admin login on `damin.haper.in`. Flat tiers are super admin only. |
| Android | A build with this feature, Test Retailer One logged in, Business mode on |

Steps to start: admin > Products > "Maggi Pack of 100" > edit > Bulk discounts. Remove any old rows first.

---

## 5. Walkthrough F1-F8 (the plan's acceptance criteria)

### F1. Admin: the type switch
- ✅ **F1.1** The Bulk discounts block has a switch labelled "Discount type" with two options: "% off" and "Rs off per pack". (On a non-pack wholesale item the second option reads "Rs off per unit".)
- ✅ **F1.2** A new product, and any product with no tiers, opens on "% off".
- ✅ **F1.3** Every existing percent product opens on "% off" with its rows unchanged: "From [10] packs -> [2] % off". Save without touching anything: the request body has the same `{ minQty, percent }` rows as before.
- ✅ **F1.4** Pick "Rs off per pack". Rows read "From [ ] packs -> Rs [ ] off each". The amount box takes decimals.
- ✅ **F1.5** Enter 10 / 23 and 15 / 30. Under each row a grey line reads: `10 packs → ₹1,127 each (₹23 off)` and `15 packs → ₹1,120 each (₹30 off)` (uses the store picked in the preview select).
- ✅ **F1.6** Save. Toast "Product updated - synced N store item(s)". Reopen: switch is on "Rs off per pack", rows 10 / 23 and 15 / 30 are prefilled.
- ✅ **F1.7** Keyboard: Tab reaches the switch; arrow keys move between the two options; Space or Enter selects.

### F2. Admin: what the form refuses
Each error shows under its row and Save is disabled. The footer reads "Fix the errors above to save."

| Enter (flat) | Message |
|---|---|
| Amount blank or 0 | "Enter an amount above Rs 0" |
| Amount 23.505 (3 decimals) | "Use at most 2 decimals" |
| Row 2 amount 23 after row 1 amount 23 (or lower) | "Discount must be higher than the row above" |
| Amount 100001 | "Use an amount up to Rs 100000" |
| Quantity 1, 10.5 or blank | "Whole number from 2 to 100000" |
| Two rows at quantity 10 | "Two tiers can't start at the same quantity" |

- ✅ **F2.1** Each row of the table above shows exactly that message.
- ✅ **F2.2** **Cap, form side.** Lowest store price is Rs 1,150. Amount `575` is accepted. Amount `575.01` shows "Must be at most Rs 575 (half the lowest store price Rs 1,150)." and Save is disabled.
- ✅ **F2.3** **Cap, server side.** Send the same save by API (section 9) with `575.01`. Answer is 400, `reason: "TIERS_FLAT_TOO_HIGH"`, message "Rs off must be at most Rs 575 (half the lowest store price Rs 1,150).", `data: { maxFlatOff: 575, lowestPrice: 1150 }`. With `575` it saves.
- ❌ **F2.4** The "I understand" tick (`acknowledgeBelowCost: true`) does **not** bypass the cap. Repeat F2.3 with `575.01` and `"acknowledgeBelowCost": true`: still 400 `TIERS_FLAT_TOO_HIGH`. The cap is checked before the below-cost check.
- ✅ **F2.5** A product with several stores: the cap uses the **lowest** store selling price above 0. Set one store to Rs 1,000 and another to Rs 1,150: the cap is Rs 500.
- ✅ **F2.6** A brand-new (unsaved) product has no store price yet, so the form cannot show the cap error. Save is allowed by the form. Once the product exists, the next save is checked (and the checkout guard in E1 still protects money). Mark "not testable" if you cannot create this case.
- ❌ **F2.7** **Mixed rows.** By API, send `[{"minQty":10,"percent":2},{"minQty":15,"flatOff":30}]`: 400 `TIERS_INVALID`. A single row with both `percent` and `flatOff` is also 400 `TIERS_INVALID`. The form cannot produce either (the switch clears the rows).
- ✅ **F2.8** More than 5 rows: the "+ Add tier" button is disabled at 5. By API, 6 rows is 400 `TIERS_INVALID`.

**Switching type with rows present.**
- ✅ **F2.9** With 2 percent rows, click "Rs off per pack". A dialog "Switch to Rs off?" opens: "Your 2 tiers use a different kind of discount. Switching clears them so you can enter new ones. Nothing is saved until you press Save." Buttons: "Keep % off" (default focus) and "Switch and clear".
- ✅ **F2.10** "Switch and clear": the rows are gone, the switch is on "Rs off per pack", the below-cost tick is cleared. Close the product without saving and reopen: the old percent rows are still there.
- ✅ **F2.11** "Keep % off" or Esc: type and rows are unchanged.
- ✅ **F2.12** With 0 rows, switching is instant. No dialog.
- ✅ **F2.13** Switch and clear, enter flat rows, Save. The audit log has a `product.wholesale_tiers.update` entry with the old (percent) and new (flat) rows.

### F3. Below-cost warning for flat
Setup: the store's cost for the pack is Rs 1,140.
- ✅ **F3.1** Enter 10 / 23 (-> Rs 1,127, below cost by Rs 13) and 15 / 30 (-> Rs 1,120, below cost by Rs 20). The warning "Some stores would sell below cost" shows. Table: Store | Tier | Tier price | Cost | Short by. Row 1: `10+ (₹23 off)`, ₹1,127, ₹1,140, ₹13. Row 2: `15+ (₹30 off)`, ₹1,120, ₹1,140, ₹20.
- ✅ **F3.2** Save is disabled until "I understand these tiers sell below cost in the stores above" is ticked. Footer: "Tick the box above to save."
- ✅ **F3.3** Tick and Save: it saves. The request body has `acknowledgeBelowCost: true`.
- ✅ **F3.4** Edit any row after ticking: the tick clears.
- ✅ **F3.5** By API, save without the flag: 409 `TIERS_BELOW_COST`. Each row in `data.rows` has `type: "FLAT"` and `flatOff` (23, 30). `percent` is null on those rows. Repeat with `"acknowledgeBelowCost": true`: saves.
- ✅ **F3.6** Cost Rs 1,000 (below every tier price): no warning.
- ✅ **F3.7** Percent products still warn the same way (`test-b2b-business-mode.md` T3). Their rows have `type: "PERCENT"` and `percent`.
- ✅ **F3.8** It is a warning only. The tier still applies in the cart even below cost.

### F4. Item page "Bulk price" (Android, Business)
Setup: flat tiers 10 / Rs 23 and 15 / Rs 30 saved, cost back at Rs 1,000. Open "Maggi Pack of 100" in Business.
- ✅ **F4.1** The card has two rows. Row 1: "10+ packs", "₹23 off", "₹1127 each", an "Add 10" button. Row 2: "15+ packs", "₹30 off", "₹1120 each", "Add 15".
- ✅ **F4.2** "Add 10" sets the cart to 10. "In cart" replaces the button on row 1. "Add 15" sets it to 15; the marker moves to row 2. With 20 in the cart both rows read "In cart".
- ✅ **F4.3** Everything else on the card behaves as in `test-b2b-business-mode.md` T4.2-T4.9.
- ✅ **F4.4** TalkBack row: "10 or more packs, ₹23 off, ₹1127 each, button Add 10".
- ✅ **F4.5** API: `GET /user/item/<pack id>` with `x-shop-mode: business` returns each `wholesale.tiers[]` row with `type: "FLAT"`, `flatOff`, `perUnitOff`, `offLabel` and `unitPrice`. Example row 1:
  ```json
  {"minQty":10,"type":"FLAT","flatOff":23,"perUnitOff":23,"offLabel":"₹23 off","percent":2,"unitPrice":1127}
  ```
  `percent` on a flat row is only for old apps (section 8). It is 2 here because 23 of 1,150 rounds to 2.
- ❌ **F4.6** A normal customer's item JSON still has no `wholesale` key.

### F5. Cart (Android, Business)
Put the pack in the Business cart and set the quantity with the Set-quantity sheet.

| Qty | Unit price | Chip | Line total | Nudge |
|---|---|---|---|---|
| 9 | `₹1150` (no strike, no chip) | none | none | "Add 1 more to save ₹23 per pack" |
| 10 | struck `₹1150`, `₹1127 each` | "₹23 OFF bulk" | `₹11270` | "Add 5 more to save ₹30 per pack" |
| 12 | struck `₹1150`, `₹1127 each` | "₹23 OFF bulk" | `₹13524` | "Add 3 more to save ₹30 per pack" |
| 15 | struck `₹1150`, `₹1120 each` | "₹30 OFF bulk" | `₹16800` | none; text "Best bulk price applied" |

- ✅ **F5.1** Each row of the table shows exactly that on the cart line.
- ✅ **F5.2** Tap the nudge at qty 12: the quantity becomes 15.
- ✅ **F5.3** The bill "Discount" row at qty 12 (no coupon) shows `-₹276`. At qty 15 it shows `-₹450`. "To pay" = Item total - Discount + delivery + platform fee.
- ✅ **F5.4** Set-quantity sheet, type 20: helper reads "15+ packs: ₹30 off, ₹1120 each." (the flat form of the percent helper). Summary `20 packs`, total `₹22400`.
- ✅ **F5.5** API: the cart line at qty 12 has `discountedPrice` 1127, `discountAmount` 23, `discountTotal` 276, `discountLabel` "₹23 OFF bulk". Cart `discount.total` 276. `totalPrice` 13800.
- ✅ **F5.6** The same line in Haper mode (a retail item) is unchanged: no chip, no nudge.

### F6. Checkout charges the cart number
- ✅ **F6.1** Place the 12-pack order (online). The amount charged equals the cart's `finalPrice`.
- ✅ **F6.2** The stored order line (admin or database view) has: `salePrice` 1127, `originalSalePrice` 1150, `discountAmount` 23, and one `appliedDiscounts` entry `{"kind":"WHOLESALE_TIER","minQty":10,"type":"FLAT","value":23,"amount":23}`.
- ✅ **F6.3** The order's `discountTotal` includes 276.
- ❌ **F6.4** The stored line has no `tierSource` key.
- ✅ **F6.5** Repeat F6.1 with a scheduled order (slot). Same numbers.
- ✅ **F6.6** Repeat at qty 15: `salePrice` 1120, `discountAmount` 30, `value` 30, `minQty` 15, `discountTotal` includes 450.
- ✅ **F6.7** Customer order detail (the app, or the customer API): the line shows the label "₹23 OFF" and amount 23. It has no `type`, `value`, `minQty`, `wholesaleTiers` or `tierSource` (customers get `{label, amount}` only).
- ✅ **F6.8** A refused checkout (suspended retailer) creates no order and takes no stock. Same as percent.

### F7. Invoice, refund, order edit
- ✅ **F7.1** The B2B GST invoice for the 12-pack order shows rate Rs 1,127 a pack and line amount Rs 13,524 (12 x 1,127), not Rs 13,800. Check the tax lines against your own calculation.
- ✅ **F7.2** Refund one pack: the refund is Rs 1,127, not Rs 1,150.
- ✅ **F7.3** Edit the order from 12 to 9 packs (admin order edit): the line keeps Rs 1,127 a pack. The tier is not re-worked. Same rule as percent (`test-b2b-business-mode.md` note 1).
- ✅ **F7.4** Add a new line during an order edit: sold at the live price with no tier.
- ✅ **F7.5** Partial cancel: the cancelled packs are credited at the paid price (Rs 1,127).

### F8. Old percent products are unchanged
- ✅ **F8.1** Open "Biscuit Pack of 24" (percent tiers 10 = 2%, 15 = 5%). The Bulk price card, cart chip ("2% OFF bulk"), nudge ("Add 3 more for 5% off") and bill are exactly as in `test-b2b-business-mode.md` T4 and T5.
- ✅ **F8.2** Its stored order line still has `appliedDiscounts` `[{"kind":"WHOLESALE_TIER","minQty":10,"type":"PERCENT","value":2,"amount":...}]`.
- ✅ **F8.3** Run the percent walkthrough T1-T9 in `test-b2b-business-mode.md`. Every step still passes.
- ✅ **F8.4** Automated: section 10. The percent golden test passes unchanged.

---

## 6. Edge cases

| # | Situation | Expected |
|---|---|---|
| E1 | **Store price cut after the tier was saved.** The tier is Rs 23 off. The store later sells the pack at Rs 40. Rs 23 is now 57% of the price, over the 50% cap. | ⏳ **See D5 outcome.** The owner has not decided. Write the decision here when made: `______`. Expected result A (the plan's v1 default, "no discount"): the retailer pays the full Rs 40 at any quantity, and the server logs an error. Expected result B ("next lower tier"): the retailer gets the next lower tier that is still within the cap; if none is, full price. ⏳ A: [ ] ⏳ B: [ ] |
| E2 | Flat amount leaves a unit price under Rs 1 | No tier. Full price. (Same sanity floor as percent.) |
| E3 | Pack item | "Rs off" is per pack of 100, not per piece. The `perUnitPrice` in the wholesale block is unchanged (price / units). |
| E4 | Store price has more than 2 decimals (1150.555) | No tiers at all, as for percent (`test-b2b-business-mode.md` note 6). |
| E5 | Switch a live product from percent to flat | The next save replaces all rows. Carts already holding the pack price at the new rule on the next cart load. Placed orders are unchanged. |
| E6 | Cached old admin tab opens a flat product | The percent box may show "undefined". Do not save from it. Reload the tab. Low risk (admin deploys with the backend). |
| E7 | Flat row survives to every store item | Open a store item of the pack (admin item edit or the item JSON for each store): its rows have `flatOff`. If a store item has only `minQty`, that store silently gets no discount. This is the plan's risk R1; check at least two stores. |
| E8 | Tiny flat discount on a high price (Rs 0.01 off Rs 5,000) | The old-app percent is floored at 0.01 so the row is not hidden. The new app shows "₹0.01 off". |
| E9 | Fresh checkout vs cart, qty 9, 10, 12, 15 | Cart price and charged price agree to the paisa. Expected unit price: Rs 1,150, 1,127, 1,127, 1,120. |

Do not test E1 on prod. Use a dev store and set the item's selling price lower by hand.

## 7. Rollback

- Revert the backend commit(s). A stored flat row then fails the old rule (no `percent`). The server fails open: **no tier, full price, nobody is undercharged**. The item page shows no Bulk price card for that product.
- To roll back cleanly, a super admin re-enters those products as percent tiers, or removes the tiers.
- Nothing is irreversible. There is no data script to undo.
- Old orders keep their `appliedDiscounts` with `type: "FLAT"`. Customer order history already labels FLAT as "₹23 OFF".

## 8. Old Android build (no flat support)

Use an Android build from before this feature (Business mode installed, flat tiers saved).
- ✅ **8.1** The item page row reads "10+ packs  2% off  ₹1127 each". The percent is approximate (23 of 1,150 = 2). The rupee price is exact.
- ✅ **8.2** The cart line shows `₹1127 each`, the chip "₹23 OFF bulk" (the server writes it, the old app prints it as it is) and the correct line total.
- ✅ **8.3** The nudge at qty 12 reads "Add 3 more for 2.61% off" (the derived percent: 30 of 1,150 = 2.61). It is approximate; the charge is exact.
- ✅ **8.4** Checkout charges Rs 1,127 a pack, the same as the new build.
- ❌ **8.5** The old app does not crash. A flat tier without a `percent` would be silently hidden (row and nudge) by the old app. That is why the server also sends a derived, display-only `percent`. A hidden row is a sign the server stopped sending it.

## 9. API checks (curl)

Placeholders only. Never paste a real token into a doc or chat. The save and preview calls are on **dev** (`dapi.haper.in`).

```bash
A="<super admin JWT>"
PID="<Maggi Pack of 100 product id>"

# Preview what each store would charge (read only, writes nothing)
curl -s -X POST "https://dapi.haper.in/admin/product/$PID/wholesale-tiers/preview" \
  -H "Authorization: Bearer $A" -H "Content-Type: application/json" \
  -d '{"wholesaleTiers":[{"minQty":10,"flatOff":23},{"minQty":15,"flatOff":30}]}'
```
Each row in the answer has `type`, `flatOff`, `perUnitOff` and `unitPrice` (1127, 1120 at a Rs 1,150 store).

```bash
# Save (this WRITES to the dev product). Cap check: 575.01 must be refused at price 1150
curl -s -X PATCH "https://dapi.haper.in/admin/product/$PID" \
  -H "Authorization: Bearer $A" -H "Content-Type: application/json" \
  -d '{"wholesaleTiers":[{"minQty":10,"flatOff":575.01}],"acknowledgeBelowCost":true}'
```
Expected: 400, `errorType: "WHOLESALE_TIERS"`, `reason: "TIERS_FLAT_TOO_HIGH"`, `data.maxFlatOff` 575.

New 400/409 reasons: `TIERS_INVALID` (mixed rows, flat rules, qty rules), `TIERS_FLAT_TOO_HIGH`, 409 `TIERS_BELOW_COST` (rows now carry `type` and `flatOff`). Auth is unchanged: super admin only.

## 10. Automated tests

Backend tests use in-memory Mongo only. Run from the package folder.

```bash
cd /Users/office/Documents/haper/haper-backend/packages/user
NODE_ENV=test npx jest --coverage=false \
  __tests__/wholesale-tier-utils.test.js __tests__/wholesale-tier-presenter.test.js \
  __tests__/wholesale-cart.test.js __tests__/wholesale-tier-checkout.test.js \
  __tests__/wholesale-tier-edge.test.js

cd /Users/office/Documents/haper/haper-backend/packages/admin
NODE_ENV=test npx jest --coverage=false __tests__/product-wholesale-tiers.test.js __tests__/variant-product-sync.test.js
```

Admin web app (Node 24 required; the default Node 26 breaks localStorage suites):
```bash
cd /Users/office/Documents/haper/haper-admin
PATH=/opt/homebrew/opt/node@24/bin:$PATH npx vitest run src/pages/Products
```
Android (JVM, no device): `BulkTiersTest`, `WholesaleBlockGsonTest`.
```bash
cd /Users/office/Documents/haper/haper-android
./gradlew :app:testDebugUnitTest --tests "com.bheldi.util.BulkTiersTest" --tests "com.bheldi.data.model.WholesaleBlockGsonTest"
```
Counts and results were **not** re-run for this guide. Run them before sign-off and record the numbers here: `______`.

## 11. Sign-off checklist (dev)

| ID | Check | Done |
|---|---|---|
| F1 | Type switch, default % off, flat rows save and reload | [ ] |
| F2 | Form and server refusals, cap 575 / 575.01, tick does not bypass cap, switch dialog | [ ] |
| F3 | Below-cost warning and tick work for flat | [ ] |
| F4 | Item page rows "₹23 off, ₹1127 each" | [ ] |
| F5 | Cart at 9 / 10 / 12 / 15, chip, nudge, bill row | [ ] |
| F6 | Checkout equals cart; order line `type: "FLAT"` | [ ] |
| F7 | Invoice, refund, order edit use the paid price | [ ] |
| F8 | Percent products unchanged | [ ] |
| E1 | Store price cut: D5 outcome recorded and tested | [ ] |
| E7 | Flat rows present on at least two store items | [ ] |
| 8 | Old Android: approximate percent, exact price, no crash | [ ] |

## 12. Changelog for this guide

- 2026-12-17: First version. Covers F1-F8, edge cases E1-E9 (E1 waits for the owner's D5 decision), rollback, old Android.
