**Business question:** How much can we discount a bundle before it earns less than selling its tracks individually—and how can we avoid discounting tracks that customers would have purchased at full price?

**Fact:** InvoiceLine (`line_amount`)
**Dimensions:** Track, Album

## Query walkthrough

**1. Break-even view (`vw_protect_bundle_breakeven`)**

This view divides each candidate bundle’s `bundle_list_value` into two parts:

* `revenue_at_risk`: the value of the anchor tracks. Because these tracks have sold before, discounting them could reduce revenue from purchases that might have occurred at full price.
* `incremental_upside`: the value of the unsold tracks. Since these tracks have no previous sales, their value represents the bundle’s potential additional revenue.

The break-even discount is the point at which the discounted bundle price equals the full list value of its anchor tracks:

```text
max_safe_discount = 1 - (anchor_value / bundle_list_value)
```

Discounting beyond this point would make the bundle earn less than the anchor tracks could have earned separately, even if it helps move unsold tracks.

A `CASE` statement then classifies each bundle’s discount headroom as **Wide**, **Moderate**, or **Discount cautiously**.

**2. Safest-bundles query**

This query ranks candidates by `max_safe_discount_pct DESC`. Bundles rank higher when anchor tracks make up a smaller share of their total value, meaning more of the discount is supported by tracks with no previous sales.

**3. Portfolio rollup**

This query totals `incremental_upside` and `revenue_at_risk` across all 256 candidate bundles and groups them by `discount_risk`. This shows how much potential bundle value comes from unsold tracks and how much comes from previously purchased tracks that could be cannibalized.

**4. Combined recommendation**

The final query joins the PROTECT results with the OPTIMIZE pricing view. It keeps only bundles that:

* Can support a 20–30% discount while remaining above the current AOV
* Have at least 20% break-even headroom before risking anchor-track revenue

The result is an actionable shortlist of bundles that satisfy both the AOV and revenue-protection requirements.

---

## Results 

**Safest bundles** (highest break-even discount, most dead-stock-heavy):

| Artist | Album | Size | Anchors | Dead | List value | Revenue at risk | Incremental upside | % Incremental | Max safe discount | Risk |
|---|---|---|---|---|---|---|---|---|---|---|
| Deep Purple | The Final Concerts (Disc 2) | 4 | 1 | 3 | $3.96 | $0.99 | $2.97 | 75.0 | 75.0% | Wide headroom |
| The Office | The Office, Season 2 | 22 | 6 | 16 | $43.78 | $11.94 | $31.84 | 72.7 | 72.7% | Wide headroom |
| Chris Cornell | Carry On | 14 | 4 | 10 | $13.86 | $3.96 | $9.90 | 71.4 | 71.4% | Wide headroom |
| Black Sabbath | Black Sabbath | 7 | 2 | 5 | $6.93 | $1.98 | $4.95 | 71.4 | 71.4% | Wide headroom |
| Audioslave | Revelations | 14 | 5 | 9 | $14.86 | $4.95 | $9.91 | 66.7 | 66.7% | Wide headroom |
| Led Zeppelin | Physical Graffiti [Disc 1] | 6 | 2 | 4 | $5.94 | $1.98 | $3.96 | 66.7 | 66.7% | Wide headroom |
| The Office | The Office, Season 1 | 6 | 2 | 4 | $11.94 | $3.98 | $7.96 | 66.7 | 66.7% | Wide headroom |
| Gilberto Gil | Quanta Gente Veio ver–Bônus De Carnaval | 3 | 1 | 2 | $2.97 | $0.99 | $1.98 | 66.7 | 66.7% | Wide headroom |
| Lulu Santos | Lulu Santos – RCA 100 Anos De Música... | 14 | 5 | 9 | $13.86 | $4.95 | $8.91 | 64.3 | 64.3% | Wide headroom |
| Gilberto Gil | As Canções de Eu Tu Eles | 14 | 5 | 9 | $13.86 | $4.95 | $8.91 | 64.3 | 64.3% | Wide headroom |
| Lost | Lost, Season 1 | 25 | 9 | 16 | $49.75 | $17.91 | $31.84 | 64.0 | 64.0% | Wide headroom |
| U2 | All That You Can't Leave Behind | 11 | 4 | 7 | $10.89 | $3.96 | $6.93 | 63.6 | 63.6% | Wide headroom |
| The Doors | The Doors | 11 | 4 | 7 | $10.89 | $3.96 | $6.93 | 63.6 | 63.6% | Wide headroom |
| Iron Maiden | A Real Live One | 11 | 4 | 7 | $10.89 | $3.96 | $6.93 | 63.6 | 63.6% | Wide headroom |
| Pearl Jam | Ten | 11 | 4 | 7 | $10.89 | $3.96 | $6.93 | 63.6 | 63.6% | Wide headroom |
| Jamiroquai | The Return Of The Space Cowboy | 11 | 4 | 7 | $10.89 | $3.96 | $6.93 | 63.6 | 63.6% | Wide headroom |
| Foo Fighters | One By One | 11 | 4 | 7 | $10.89 | $3.96 | $6.93 | 63.6 | 63.6% | Wide headroom |
| Skank | O Samba Poconé | 11 | 4 | 7 | $10.89 | $3.96 | $6.93 | 63.6 | 63.6% | Wide headroom |
| Apocalyptica | Plays Metallica By Four Cellos | 8 | 3 | 5 | $7.92 | $2.97 | $4.95 | 62.5 | 62.5% | Wide headroom |
| Santana | Santana – As Years Go By | 8 | 3 | 5 | $7.92 | $2.97 | $4.95 | 62.5 | 62.5% | Wide headroom |
| Pearl Jam | Pearl Jam | 13 | 5 | 8 | $12.87 | $4.95 | $7.92 | 61.5 | 61.5% | Wide headroom |
| Black Label Society | Alcohol Fueled Brewtality Live! [Disc 1] | 13 | 5 | 8 | $12.87 | $4.95 | $7.92 | 61.5 | 61.5% | Wide headroom |
| Vinícius De Moraes | Vinicius De Moraes | 15 | 6 | 9 | $14.85 | $5.94 | $8.91 | 60.0 | 60.0% | Wide headroom |
| Motörhead | Ace Of Spades | 15 | 6 | 9 | $14.85 | $5.94 | $8.91 | 60.0 | 60.0% | Wide headroom |
| Foo Fighters | In Your Honor [Disc 1] | 10 | 4 | 6 | $9.90 | $3.96 | $5.94 | 60.0 | 60.0% | Wide headroom |

**Portfolio view — how much of the programme is incremental vs. at risk:**

| Discount risk | Bundles | Dead tracks | Incremental upside | Revenue at risk | Avg. safe discount |
|---|---|---|---|---|---|
| Wide headroom | 174 | 1,192 | $1,284.08 | $1,130.43 | 53.1% |
| Moderate headroom | 59 | 237 | $240.63 | $570.42 | 29.7% |
| Discount cautiously | 23 | 45 | $44.55 | $272.25 | 13.8% |

The totals reconcile exactly with GROW: 174 + 59 + 23 = 256 bundles, while 1,192 + 237 + 45 = 1,474 unsold tracks. This is expected because PROTECT groups the same candidate set differently rather than applying an additional filter.

## Answer

**Most bundles have substantial discount headroom.** Of the 256 candidates, 174 (68%) fall under **Wide headroom**, meaning they can absorb a discount of at least 40% before their price drops below the value of their anchor tracks.

Across the portfolio’s $3,542 total list value:

* **$1,569** comes from previously unsold tracks and represents potential incremental upside.
* **$1,973** comes from anchor tracks and could be at risk if bundles are discounted too heavily.

However, **wide percentage headroom does not always make a bundle worth launching**. Deep Purple’s *The Final Concerts (Disc 2)*, for example, can theoretically support a 75% discount, but its full list value is only $3.96. Because that is already below the current $5.65 AOV, even a full-price offer would not raise AOV.

In contrast, *The Office, Season 2* combines both:

* **72.7% break-even headroom**
* **16 unsold tracks**
* **$43.78 in total list value**

This is the type of bundle worth prioritizing: large enough to raise AOV and flexible enough to discount safely.

* The discounted price remains above the current AOV.
* The discount stays within the bundle’s break-even limit.

The intersection of GROW, OPTIMIZE, and PROTECT—not any single metric—is the true launch list.

**Recommendation:**

1. Use the combined **GROW ∩ OPTIMIZE ∩ PROTECT** results as the launch list. Each bundle should have evidence of demand, enough value to raise AOV, and sufficient protection.

2. Start qualifying bundles at **20% off**. This provides a meaningful customer incentive while staying within both the AOV and break-even limits of the combined shortlist.

3. Keep the 23 **Discount cautiously** bundles at full or near-full price. Their average safe discount is only 13.8%, so deeper discounts could reduce revenue from tracks that might otherwise sell at full price.

4. Monitor large TV and soundtrack bundles such as *The Office* and *Lost*. Although they have wide percentage headroom, they also contain the highest absolute `revenue_at_risk` values—between $11.94 and $17.91—so exceeding their discount limits could be costly.

