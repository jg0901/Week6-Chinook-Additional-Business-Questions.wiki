# Catalogue Bundling Challenge

A theme beyond revenue: turning dead stock into order value.

**The starting fact:** 1,519 of 3,503 tracks — 43% of the catalogue — have
never been purchased, while average order value sits at roughly $5.65.
Bundling a proven seller with unsold tracks from the same album is a way to
move dead stock and raise order value at the same time.

| | Question |
|---|---|
| **GROW** | Which top-selling tracks can we pair with unsold album tracks to create demand for dead catalogue? |
| **OPTIMIZE** | How should we size and price those bundles to increase order value? |
| **PROTECT** | At what discount does a bundle stop being worth doing? |

## Data constraint, stated up front

Chinook holds no cost data, so true profit margin cannot be computed, and
there are no existing bundles or discounts to learn from. PROTECT is
therefore answered as a break-even on list price: the point at which a
discounted bundle earns less than the tracks inside it would have earned
anyway. That is a revenue-protection floor, not a margin calculation — with
cost data the same query would swap list price for contribution margin and
nothing else changes.

## Price derivation

`dim_track` carries `media_type_name` but not list price, so price is
derived: video media types are $1.99, everything else $0.99 — the only two
price points in the dataset, confirmed in pre-cleaning analysis.

