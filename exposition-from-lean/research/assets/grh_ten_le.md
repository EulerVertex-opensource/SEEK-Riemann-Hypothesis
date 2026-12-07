---
type: lemma
title: "The Real-Place Scale Is at Least Four"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_shape_2, grh_split_index, grh_real_place_sizes]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "RealPlaceSizes.ten_le"
  module: "New.RealPlace.ComplexGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexGauge.lean"
  lines: "154-155"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), put $`n=\varrho+1`$ and $`k=|\kappa|`$, and let $`r`$ be the cardinality of its [split index set](../definitions/grh_split_index.md). Let $`\rho\in\mathbb R`$, $`s\in\mathbb N`$ and $`b\in\mathbb R`$ satisfy the [real-place size conditions](../definitions/grh_real_place_sizes.md) for $`\mathfrak s`$:

```math
\rho=b^{6n+2},\qquad 8r\le\rho,\qquad k=s+3n+2,\qquad 10^9n^3< s,\qquad n^7\le k,\qquad 10^8\le\varrho,\qquad 2\le b.
```

Then $`4\le\rho`$.

## Proof

The split index set of $`\mathfrak s`$ contains the middle index $`z`$, so $`r\ge1`$. Hence $`4\le8\le8r\le\rho`$.

## Formalization

```lean
lemma RealPlaceSizes.ten_le (hF : RealPlaceSizes 𝔰 ρ s b) : 4 ≤ ρ
```
