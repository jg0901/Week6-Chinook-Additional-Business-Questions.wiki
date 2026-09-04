**Business question:** How should bundles be sized and priced to increase average order value (AOV)?

**Fact:** InvoiceLine (`line_amount`, `quantity`)
**Dimensions:** Track, Album

---

## Query walkthrough

**1. Pricing view (`vw_optimize_bundle_pricing`)**

This view cross-joins each of the 256 candidate albums from GROW with the single-row baseline containing the current AOV of $5.65. It then calculates each bundle’s price at three discount levels: 10%, 20%, and 30% off its total list value.

A `CASE` statement assigns a `pricing_headroom` label based on the deepest discount the bundle can offer while keeping its price at or above the current AOV.

The calculation uses the live baseline view instead of hardcoding $5.65. This allows the recommended pricing tier to update automatically when the underlying sales data changes.

**2. Headroom summary**

This query groups all 256 candidates by `pricing_headroom`. It shows how many bundles—and how many unsold tracks—can support each discount level while still meeting or exceeding the current AOV.

**3. Minimum bundle size by discount tier**

This separate calculation determines the minimum number of $0.99 tracks needed for a bundle to remain above the current AOV at each discount level.

This acts as a simple pricing guardrail: choose a discount tier, then use the result to determine the minimum number of tracks the bundle should contain.

---

## Results

**Pricing headroom across all 256 GROW candidates:**

| Pricing headroom | Bundles | Avg bundle size | Avg list value | Dead tracks covered |
|---|---|---|---|---|
| Safe to 30% off | 223 | 14.2 | $15.01 | 1,389 |
| Too small to discount | 13 | 3.5 | $3.50 | 24 |
| Safe to 20% off | 12 | 8.0 | $7.92 | 34 |
| Safe to 10% off | 8 | 7.0 | $6.93 | 27 |

**Minimum bundle size to clear the $5.65 AOV, by discount tier:**

| Discount | Min. tracks to clear AOV |
|---|---|
| 10% off | 7 |
| 20% off | 8 |
| 30% off | 9 |
| 40% off | 10 |

---

## Answer

**Bundle size creates room for discounts.** Of the 256 candidate bundles, 223 (87%) can be discounted by 30% and still remain above the current $5.65 average order value.

These bundles contain an average of 14.2 tracks, with an average list value of $15.01. Even after a 30% discount, the average bundle price would be about $10.51—well above the current AOV. Together, they cover 1,389 of the 1,474 reachable unsold tracks (94%), meaning nearly the entire GROW opportunity has enough pricing flexibility.

At the other end, 13 bundles contain an average of only 3.5 tracks, with a list value of about $3.50. Their full price is already below the current AOV, so discounting cannot solve the problem. These are sizing problems, not pricing problems.

These smaller bundles should be:

* Offered at full price as add-ons
* Combined with another album by the same artist
* Excluded from the bundle campaign

**Recommendation—a simple sizing and pricing rule:**

* **9 or more tracks:** up to 30% off
* **8 tracks:** up to 20% off
* **7 tracks:** up to 10% off
* **6 tracks:** full price
* **5 or fewer tracks:** expand the bundle or exclude it

This rule ensures that each bundle remains at or above the current $5.65 AOV.


In practice: default new bundles to **20–30% off** since almost all GROW
candidates clear that bar comfortably, and only fall back to a smaller
discount (or none) for the minority of albums under ~8 tracks.
