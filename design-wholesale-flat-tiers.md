# Design: flat-rupee bulk tiers (Haper Business)

Extends `design-retailer-wholesale.md` (section 12, bulk tiers) and `plan-b2b-business-mode.md` (T1-T9, D8-D12).
Status: DRAFT, decisions below are assumed and flip-able. Fictional values only: Maggi Pack of 100, price Rs 1,150 a pack.

## 0. Decisions assumed
- D-A. One product = ONE tier type: all "% off" or all "Rs off per unit". Never mixed in one product.
- D-B. Flat amount is "Rs off per selling unit" (per pack for a pack). It is never "Rs off the whole line".
- D-C. Server computes every label and price. Apps never format a tier from raw numbers if a ready-made label is sent.
- D-D. Same limits as today: up to 5 tiers, qty rules unchanged (whole number 2 to 100000, strictly rising), highest matching tier wins, wholesale lines get no coupons or sale discounts.
- D-E. Discount money is still written to the existing line fields (`salePrice` = paid unit, `originalSalePrice`, `discountAmount` per unit). Only the `appliedDiscounts` entry changes: `{kind:"WHOLESALE_TIER", minQty:10, type:"FLAT", value:23, amount:23}`.

## 1. Admin form (reuse `haper-admin/src/pages/Products/WholesaleTiersField.tsx`; tokens `--bg-secondary`, `--border-color`, `--danger`, `--text-secondary`, `numInput`, `errText`)
User flow: super admin ticks Wholesale-only -> "Bulk discounts" panel -> picks type -> adds rows -> sees live preview -> Save.

Layout of the panel (unchanged header "Bulk discounts" + "{n} of 5 tiers"):
```
Bulk discounts                                   2 of 5 tiers
Discount type  [ % off | Rs off per pack ]        <- new segmented control
Retailers pay Rs {amount} less on every pack when they buy at least this many.
From [ 10 ] packs ->  Rs [ 23 ] off each      (x)
   12 packs -> Rs 1,127 each (Rs 23 off)          <- live preview, under the row
From [ 15 ] packs ->  Rs [ 30 ] off each      (x)
   15 packs -> Rs 1,120 each (Rs 30 off)
[+ Add tier]
```
- Segmented control: two buttons, `role=radiogroup` label "Discount type", each `role=radio`; selected = `--accent` fill (same look as the existing form pill toggles), min height 36px, full width on mobile admin (<640px), natural width above. Labels follow the item's unit: "% off | Rs off per pack" for a pack, "% off | Rs off per unit" otherwise.
- Default for a NEW product and for a product with no tiers = "% off" (today's behaviour, no surprise).
- Row text per type. Percent (unchanged): "From [ ] units -> [ ] % off". Flat: "From [ ] packs -> Rs [ ] off each". Amount input: `inputmode=decimal`, right-aligned, 90px, max 2dp, "Rs" prefix as static text (not inside the input), label "Rupees off each pack, tier N".
- Live preview line per row: grey `--text-secondary` 0.75rem, uses the store chosen in the existing preview select (default first store). Format "{minQty} packs -> Rs {price} each (Rs {off} off)". For percent rows show the same line with "(2% off)" so both types read alike. Hidden for a blank/invalid row; on a new product (no price yet) shows "Save the product to see store prices".
- Switching type with rows present: `ConfirmDialog` (default variant, not danger) title "Switch to {Rs off | % off}?", body "Your {n} tiers use a different kind of discount. Switching clears them so you can enter new ones. Nothing is saved until you press Save." Buttons "Keep {current}" (default focus) / "Switch and clear". With 0 rows: switches instantly, no dialog. Cancel/Esc keeps the current type and rows.
- Validation (inline under row, `--danger` 0.75rem, `role=alert`, `aria-invalid`; Save disabled + footer "Fix the errors above to save."):
  - Amount blank/0: "Enter an amount above Rs 0"
  - Amount not above row above: "Discount must be higher than the row above"
  - Amount at/above price: "Must be less than the price (Rs 1,150)". Uses the LOWEST store selling price in the preview; if no price known (new product) the server still enforces it on save and returns the same words via `saveError`.
  - Percent copy and qty copy stay exactly as today.
- Below-cost warning (same banner, table and tick as today). Flat wording: banner "Some stores would sell below cost"; sub-line "A Rs {off} discount takes the pack to Rs {price}, which is under cost in these stores." Columns: Store | Tier | Tier price | Cost | Short by. Tick text unchanged. Editing any tier clears the tick.
- States: no tiers = "No bulk discounts yet. Retailers pay the full price at any quantity." + type control still visible; loading = 4 skeleton bars; save error = "Couldn't save the product. Your discounts are still here. Retry"; saved = existing product-saved toast, rows keep their type on reopen; disabled (not super admin) = read-only incl. the segmented control, lock + "Only a super admin can change bulk discounts".
- Keyboard: tab order type control (arrow keys move between the two options) -> rows (qty -> amount -> remove) -> Add tier -> preview store -> acknowledge -> Save.

## 2. Customer item page "Bulk price" card (Android `ui/screens/itemdetail/BulkPriceCard.kt`)
Card, title, "Per pack" caption, "Add N" / "In cart" buttons, loading/error rules: all unchanged (design doc 12.5).
Row text, flat: left "10+ packs" (13sp bold WholesaleInk); under it "Rs 23 off" (12sp InkSecondary); right "Rs 1,127 each" (13sp bold GreenPrice, white card only). Percent row today: "2% off" in the same slot. Row sentence for TalkBack: "10 or more packs, Rs 23 off, Rs 1,127 each. Add 10 button."
Subtitle for flat: "Buy more, save on every pack."
Unit variant: if the item is not a pack, "units" and "per unit" replace "packs"/"pack" (server sends the words, see 5).

## 3. Cart line (Android `ui/screens/cart/CartScreen.kt`, `util/BulkTiers.kt`)
- Right block unchanged: line total, struck "Rs 1,150", "Rs 1,127 each".
- Label chip (WarningSurface / WarningText): "Rs 23 OFF bulk" (percent: "2% OFF bulk"). Source = `discountLabel` already on the cart line.
- Nudge (InkSecondary 12sp, 48dp tap, sets quantity to next tier): "Add 3 more packs to save Rs 30 per pack". Percent nudge stays "Add 3 more for 5% off". Top tier: "Best bulk price applied" (unchanged). No tier yet: "Add 5 more packs to save Rs 23 per pack".
- "Set quantity" helper: "{tierMin}+ packs: Rs {off} off, Rs {unit} each."
- Bill: "Bulk discount" row stays one row, amount = sum of per-unit off x qty (Rs 23 x 12 = Rs 276). No new bill rows, no copy change.
- Wholesale-only rule: flat tier amount is capped server-side so a unit never goes below the existing MIN_SANE_UNIT_PRICE floor (then no tier, price shown in full).

## 4. Order detail / invoice
- Order line keeps "Rs 1,150" struck + "Rs 1,127" paid, as for percent. Discount sub-line: "Bulk discount: Rs 23 off each" (percent: "Bulk discount: 2% off"). Invoice Discount row total = Rs 276 either way. No other wording differs. Admin order view reads `appliedDiscounts[].type` to pick the sentence; unknown type falls back to "Bulk discount: Rs {amount} off each".

## 5. Old app builds (percent-only)
Today: `WholesaleTier` has `minQty`, `percent`, `unitPrice`; Android nudge builds "Add N more for {percent}% off" from `percent!!`. A flat tier with no percent does NOT crash an old build: its `usableTiers` silently drops any row whose `percent` is null or 0, so the row and the nudge simply disappear (checked in code 2026-12-17). Retailers on old builds would never see the offer. That is why the server also sends a derived, display-only percent (below).
Proposal (additive, all new fields optional):
- Each served tier: `{minQty, type:"PERCENT"|"FLAT", percent, flatOff, unitPrice, label, rowLabel, nudgeLabel}`.
  - `label` = chip text ("Rs 23 OFF bulk"); `rowLabel` = card sub-line ("Rs 23 off"); `nudgeLabel` = "Add {n} more packs to save Rs 30 per pack" with n filled in by the client from `minQty`, or sent as template "Add {n} more packs to save Rs 30 per pack".
- For FLAT tiers the server ALSO sends `percent` = rounded effective percent (23/1150 = 2.0), so an old build never sees null and never shows "0% off". An old build then shows "2% off" - approximately right, price column (`unitPrice`) is exact, and the charge is always the server's. Accepted trade-off.
- Cart line `discountLabel` is already server-made; flat sends "Rs 23 OFF bulk", old apps print it as-is (safe).
- New apps: prefer `label`/`rowLabel`/`nudgeLabel`; fall back to percent formatting only when absent.
- iOS and haper-web render no tiers today (no tier model, no "Bulk price" or "OFF bulk" strings), so nothing breaks there; when built they must use the server labels from day one. Only Android needs a change now.
- Old admin builds: server rejects a tier payload without `type` as PERCENT-defaulted (missing type = PERCENT) so old admins keep working.

## 6. Accessibility
- Segmented control: radiogroup semantics, 36px min height (44px touch on mobile admin), selected state not by colour alone (check mark + filled), contrast >= 4.5:1 text, 3:1 border.
- Preview line and below-cost banner are `aria-live=polite` (preview) / `role=alert` (errors only), announced once per change, debounced 400ms.
- "Rs" shown as the rupee sign visually; screen readers read "rupees" (`aria-label` on amount input "Rupees off each pack, tier N").
- Customer card/cart: label chip and nudge never rely on colour; nudge tap target 48dp; 200% font: row stacks "10+ packs / Rs 23 off" above "Rs 1,127 each".
- Light/dark: admin via CSS vars; Android GreenPrice stays on white cards only (4.73:1).

## 7. Open design questions
1. Should the % and Rs options really be exclusive per product, or allow a mix per tier (more flexible, harder to read and preview)?
2. Flat = "off per unit" only, or also "off the whole line" (e.g. Rs 300 off 12 packs)? Per-unit assumed.
3. For old Android builds, is showing an approximate "2% off" acceptable, or should flat tiers be hidden from old builds (needs app-version check)?
4. Do we show retailers the "Rs 23 off" figure, or only the final "Rs 1,127 each" (simpler)?
5. Below-cost check for flat tiers uses each store's own price; a flat amount can be fine in one store and below cost in another. Keep the warn-and-tick, or block?
