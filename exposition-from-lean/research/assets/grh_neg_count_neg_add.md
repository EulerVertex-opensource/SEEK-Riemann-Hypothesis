---
type: lemma
title: "Negative-sign counts before and after negation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_neg_count]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "negCount_neg_add"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "129-130"
---

## Statement

Let $`\alpha`$ be a finite type and $`a : \alpha \to \mathbb{Z}^\times`$ a sign assignment. Then the [negative-sign counts](../definitions/grh_neg_count.md) of $`-a`$ and $`a`$ satisfy
```math
\mathrm{negCount}(-a) + \mathrm{negCount}(a) = |\alpha|.
```

## Proof

Every unit in $`\mathbb{Z}^\times`$ is either $`1`$ or $`-1`$, so for each $`x \in \alpha`$ we have $`(-a)(x) = -1`$ if and only if $`a(x) \neq -1`$. Thus the sets $`\{x \in \alpha : (-a)(x) = -1\}`$ and $`\{x \in \alpha : a(x) = -1\}`$ are complementary subsets of $`\alpha`$, and their cardinalities sum to $`|\alpha|`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L129-L130)

```lean
lemma negCount_neg_add : negCount (-a) + negCount a =
  card α := by simp [← units_ne_iff_eq_neg, card_subtype_le]
```
