# Design review: flat-rupee bulk tiers, built core (6.1 + 6.2)

Reviewer: Rajit (backend arch). Date: 2026-12-17. Scope: uncommitted dev diff in haper-backend:
`shared/utils/wholesale-tier.utils.js`, `shared/models/{products,items}.schema.js`,
`shared/repositories/product.repository.js`, tests `user/__tests__/wholesale-tier-utils.test.js` (33/33 pass),
golden fixture, `admin/__tests__/variant-product-sync.test.js`. Plan: `plan-wholesale-flat-tiers.md`.

## Verdict: APPROVE WITH CHANGES

The core is sound. Money maths is exact to the paisa (proof below), type inference has no live ambiguity,
every order-snapshot reader handles FLAT, and fan-out plus the nightly reconcile converge. One real
change (H1): with D5 as built, buying MORE packs can cost MORE per pack, and the "add N more" nudge
points the customer straight at that.

## Findings

### High
**H1. Over-cap tier gives no discount at all, and the nudge still recommends it.**
`wholesale-tier.utils.js:104-111` picks the highest tier the qty reaches, then returns `null` if that
tier is over the 50% cap for this store. `nextTier` (`:120-128`) has no price input, so it never checks the cap.
Example: tiers `[{10, ₹20 off}, {20, ₹30 off}]`, saved when the cheapest store sold at ₹80 (cap ₹40). Later
one store cuts the price to ₹50 (cap ₹25):
- qty 12: ₹30 each. The nudge says "Add 8 more to save ₹30 per pack".
- qty 20: tier 2 is over the cap, so the line is NOT discounted: ₹50 each. 20 packs cost ₹1,000, when
  19 packs at ₹30 = ₹570 would have been charged.
The cart shows this before payment, so no wrong money is charged. But the price goes UP as the retailer
adds packs, and the nudge sent them there. The percent path never hits this: 50% max means MIN_SANE only fires below ₹2.
Fix (about 6 lines, money-safe, which is the D5 alternative the plan already priced): in `resolveTier`,
use the highest qualifying tier that passes the guards. flatOff rises strictly, so scan down from `hit`
and take the first row that passes the cap and MIN_SANE. Give `nextTier` an optional `unitPrice`. When
it is given, return `null` if the next tier would fail the cap. The cart (6.3) passes the price. Add
tests: qty 20 above gives ₹20 off, not ₹0; nudge at qty 12 is `null`.
Simplest alternative if the owner keeps D5 as "no discount": at minimum, make `nextTier` cap-aware so
the nudge never points at a tier that will give nothing.

### Medium
**M1. The current cart label breaks on flat rows. Ship 6.1–6.4 together.** `user/src/routes/cart/controller.js:110`
still builds `` `${Number(resolved.percent)}% OFF bulk` ``. A FLAT result has no `percent`, so the label reads
"NaN% OFF bulk", and that text reaches old apps unchanged. Task 6.3 fixes this. Nothing is broken today:
a flat row can only exist after admin 6.4 ships. Rule: never push 6.4 (admin can save flat) to dev without 6.3 in the same push.

**M2. Never put a default on the tier subdoc keys.** Type inference (`:31`) uses `typeof row.flatOff === "number"`.
If anyone ever adds `default: 0` (or `default: null`, then a later `Number()` coerce) to `percent`/`flatOff` in
`products.schema.js:75` or `items.schema.js:117`, every row gets both keys. `validateTiers` then rejects every
row, `usableTiers` fails open, and every product silently loses its bulk discount, with only a
console.error to show for it. Fix: one short comment on both schema lines ("no defaults: type is
inferred from key presence"). Also one test that loads a HYDRATED (non-lean) product with a percent row and
asserts `tierType(doc.wholesaleTiers[0]) === "PERCENT"` and `flatOff === undefined`. The current tests use `.lean()` only.

### Low
**L1. Runtime cap log can flood.** `:109` runs `console.error` on every resolve. The presenter (`variant-present.utils.js`
`tiersBlock`) resolves each tier on every item render, so one store with a price cut floods the
logs on every browse. Suggest logging once per (iId, price) per process with a small Set, or accept the noise.

**L2. Label formats differ for paisa amounts.** The cart chip from `tierLabels` shows "₹2.50 OFF bulk". Order history
(`discount.utils.js:530`, `` `₹${round2(d.amount)} OFF` ``) shows "₹2.5 OFF". This is cosmetic, and discount-rule labels
already show it today. Align only if the designer cares.

## (1) Money correctness: proof, no paisa-drift counterexample found
- Both cart (`cart/controller.js:98`, `itemId.sellingPrice`) and checkout (`order/controller.js:354`,
  `salePrice: item.sellingPrice`) resolve from the same price. Both go through `resolveTier`. `is2dp(price)`
  is enforced (`:100`), and `validateTiers` enforces 2dp flatOff.
- FLAT: `price − flatOff` is a true 2dp value, off by at most about 1e-11 of float noise, nowhere near a half paisa.
  `round2` gives the exact 2dp value. Then `perUnitOff = round2(price − finalUnit)` equals flatOff exactly.
- PERCENT: unchanged. `perUnitOff` comes from the ROUNDED `finalUnit`, so `finalUnit + perUnitOff = price`
  exactly in paise, whatever the percent rounding did.
- So for each line, cart `price×q − perUnitOff×q` equals checkout `finalUnit×q` in paise. The largest value is
  1e5 qty × 1e5 ₹ = 1e12 paise, below 2^53, so float sums stay exact well past paisa precision.
- Pack items: the pack's own `sellingPrice` is the unit, so flatOff is per pack. The same 2dp guard applies, with no unit
  conversion in the money path. Correct.
- Cap: runtime `toPaise(flatOff) > toPaise(price) × 0.5` (`:108`). The save-time cap in the admin controller
  (6.4, in progress) uses `floor(paise × 0.5)` with `>`. Both agree on odd-paisa prices: at ₹1,149.99, ₹574.99
  passes both and ₹575.00 fails both.
- MIN_SANE (₹1): with the 50% cap, `finalUnit ≥ price/2`, so it only fires when price < ₹2. It is tested (`:278`).

## (2) Type inference by key (D4)
- Absent key: lean and hydrated docs both return `undefined`, so it reads as PERCENT. `null`: `hasKey` treats it as absent,
  so `{percent:null, flatOff:23}` is FLAT and valid. The fan-out drops the null (`product.repository.js:85-87`, tested).
- `flatOff: 0`: FLAT, rejected (`<= 0`). Stored, it would fail open. String "23" from JSON: `typeof` is not a number,
  so it reads as PERCENT, the percent check fails, it is rejected (`:67`). The Joi validator has no element schema (`validator.js:59`),
  so strings do reach `validateTiers`, which fails closed. Good. NaN/Infinity are typed FLAT, then rejected by `isFinite`.
- A row with both keys is rejected (`:52`). Mixed rows are rejected (`:55`). Strict mode: both schemas carry `flatOff`. The fan-out
  copies only present keys. The integration test checks the ITEM doc in 2 stores, plus a percent→flat→percent switch.
  That closes R1.

## (3) Backward compatibility: every `appliedDiscounts` / `WHOLESALE_TIER` reader
- `discount.utils.toCustomerDiscounts`/`buildDiscountLabel` (`:525-533,647`): non-PERCENT uses `amount`, giving "₹23 OFF". OK.
- `order-edit.utils.js:258-286,465`: carries the snapshot and never re-resolves. Type-agnostic. OK.
- `rawRuleDiscount` (`discount.utils.js:296`) reads RULE docs, never order snapshots. Not affected.
- `orders.schema.js:213-218`: `type` is a free String, already documented PERCENT|FLAT. OK.
- Invoice, refund, profit read paid `salePrice`/`costPrice` only. Zero hits for `appliedDiscounts` in haper-admin src
  (product files only). Android `OrderModels.kt:455` and iOS `HomeModels.swift:132` decode the customer
  `{label, amount}` projection only. Nothing assumes `type:"PERCENT"` for WHOLESALE_TIER.
- Old stored rows `{minQty, percent}`: same expression (golden fixture). `resolveTier` gained `type`/`value` keys, an additive change.

## (4) Fan-out / reconcile
`cron/jobs/product-master-reconcile.js:79` → `syncFromPrimary` → `fanOutToItems` (`product.repository.js:182`)
`$set`s the WHOLE array from the master, and `$unset`s it when the master has none (`:216`). Keys always come out
in `TIER_ROW_KEYS` order, so a clean item is byte-equal. The nightly run reports 0 fixed, with no endless "re-synced"
noise. No other writer of item `wholesaleTiers` exists (grep). Store-clone paths copy whole docs. Items converge.

## (5) Malformed stored tiers
They are consistent: any invalid stored row means no tiers for that item, and cart, checkout and presenter all agree,
because all three call `usableTiers`/`validateTiers`. Over-cap is a per-store guard, not "malformed". See H1 on what it should fall back to.

## (6) Over-engineering / missing
Nothing over-built. `MAX_FLAT_ABS` is a cheap sanity bound. Missing: H1 (cap-aware fallback/nudge) and M2 (hydrated test + schema comment).

## Do-not-break checklist (6.3 / 6.4 / 6.5 implementers)
- [ ] Cart and presenter read `resolved.type/value` through `tierLabels`, never `resolved.percent` (absent on FLAT).
- [ ] Admin `checkedTiers` stores only the row's own key (`normalisedTier`). Never `Number(t.percent)` on a flat row (NaN counts as a "number", so the row would read as having both keys).
- [ ] No defaults on `percent`/`flatOff` in either schema (M2).
- [ ] Save-time cap is never bypassed by `acknowledgeBelowCost`.
- [ ] 6.5 parity tests: flat AND percent, qty 9/10/12/15, `placeOrder` and `placeScheduledOrder`, plus the H1 store-price-cut case.
- [ ] Push 6.3 with or before 6.4.
