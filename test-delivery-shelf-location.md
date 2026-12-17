# Delivery app: shelf location on order detail

Rider order detail (Items card) shows a "Shelf AG72" chip under the product name. Data is
`items.itemId.location`, already returned by the rider order endpoints (no backend change).
Hidden when blank or the migration placeholder `DefaultShelf1` (case-insensitive).

Needs: delivery app build from dev (no backend deploy).

1. ✅ Open an order containing an item with a real shelf code (e.g. "AG72", "E5"): chip "Shelf AG72" appears under the name, above the price.
2. ✅ Item with location blank/missing: no chip, row looks as before.
3. ✅ Item with location `DefaultShelf1` (or `defaultshelf1`): no chip.
4. ✅ Location with stray spaces (" E5 "): shows "Shelf E5".
5. ✅ Free-gift line with a real shelf: chip plus FREE / FREE GIFT pill both show.
6. ✅ Long product name wrapping to 2 lines: layout intact, chip stays below the name/meta line.
7. ✅ Older backend/response without the `location` key: screen opens, no crash, no chip.
8. ❌ Order list/board rows do not show item lines or shelf (by design; detail only).

Unit tests: `./gradlew testDebugUnitTest --tests '*ShelfLocationTest*'`.
