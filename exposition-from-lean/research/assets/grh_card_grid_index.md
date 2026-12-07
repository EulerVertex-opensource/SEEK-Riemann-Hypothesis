---
type: lemma
title: "Cardinality of a grid node’s index type"
status: draft
source:
  kind: note
depends_on: [grh_block_index_card]
uses_definitions: [grh_grid_index, grh_data_t, grh_grid_block_equiv, grh_block_index, grh_grid_number, grh_row_index, grh_equiv_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_gridIndex"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "70-71"
  statement_hash: "29149dc75d24"
  proof_hash: "91a033a5b66e"
---

## Statement

Fix $`j\in\mathbb N`$ and a parameter record $`P`$. For all admissible data $`D`$ for $`P`$, every Boolean $`z`$, and every $`i\in\mathbb N`$, let $`r`$ be the natural number $`r`$ of $`D`$, let $`t=5r`$ be the [natural number](../definitions/grh_data_t.md) $`t`$ of $`D`$, and let $`\varepsilon`$ be $`0`$ for false and $`1`$ for true. Then the finite [index set of the grid node](../definitions/grh_grid_index.md) satisfies

```math
\bigl|I_z(i,j)\bigr|
=r+\varepsilon+i(t+\varepsilon)+j(t\mathbin{\dot-}\varepsilon),
```

where $`a\mathbin{\dot-}b=\max(a-b,0)`$ denotes subtraction in $`\mathbb N`$.

## Proof

Write $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$. By definition, the [iterated disjoint union](../definitions/grh_block_index.md) $`S\sqcup T^{\sqcup k}`$ adjoins $`k`$ disjoint copies of $`T`$ to $`S`$. The [grid numbering](../definitions/grh_grid_number.md) $`\beta_z`$ identifies the base block $`I_Y\sqcup\{*\}^{\sqcup\varepsilon}`$, where $`I_Y`$ is the [row index set](../definitions/grh_row_index.md) and $`\{*\}`$ is a one-point set, with $`\mathrm{Fin}(r+\varepsilon)`$. Given a bijection $`S\simeq A`$, the [chosen bijection for iterated disjoint unions](../definitions/grh_equiv_sum.md) identifies $`S\sqcup T^{\sqcup k}`$ with $`A\sqcup(\mathrm{Fin}(k)\times T)`$, where the first coordinate in the product labels the copy of $`T`$. Apply this first to the $`i`$ copies of $`\mathrm{Fin}(t+\varepsilon)`$ and then to the $`j`$ copies of $`\mathrm{Fin}(t\mathbin{\dot-}\varepsilon)`$. These are the two successive block extensions in the definition of $`I_z(i,j)`$, so the resulting bijection, the [block numbering](../definitions/grh_grid_block_equiv.md) $`\beta_{z,i,j}`$, has target

```math
\bigl(\mathrm{Fin}(r+\varepsilon)\sqcup(\mathrm{Fin}(i)\times\mathrm{Fin}(t+\varepsilon))\bigr)
\sqcup(\mathrm{Fin}(j)\times\mathrm{Fin}(t\mathbin{\dot-}\varepsilon)).
```

Being in bijection with it, this target has the same cardinality as the grid index set. The cardinalities of disjoint summands add, and a Cartesian product has one copy of its second factor for each element of its first factor. Since $`\mathrm{Fin}(n)`$ has $`n`$ elements, the three summands therefore contribute $`r+\varepsilon`$, $`i(t+\varepsilon)`$, and $`j(t\mathbin{\dot-}\varepsilon)`$, respectively. This gives the stated formula, including when either block count is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L70-L71)

```lean
/-- The index set of the node (i, j) has r + 1 + i(t+1) + j(t−1) elements in the grid Z (z true)
and r + jt + it elements in the grid V (z false). -/
lemma card_gridIndex : card (D.GridIndex z i j) =
  D.r + z.toNat + i * (D.t + z.toNat) + j * (D.t - z.toNat) := by simp [card_congr D.gridBlockEquiv]
```
