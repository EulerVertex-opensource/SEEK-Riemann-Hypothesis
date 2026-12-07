---
type: lemma
title: "Size bound for grid index sets"
status: draft
source:
  kind: note
depends_on: [grh_block_index_card, grh_card_grid_index]
uses_definitions: [grh_grid_index, grh_data_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_gridIndex_le"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "146-147"
  statement_hash: "5f31fe0025c3"
  proof_hash: "4cf24494ebed"
---

## Statement

For every $`j\in\mathbb N`$, every parameter record $`P`$, every admissible data record $`D`$ for $`P`$, every Boolean $`z`$ and every $`i\in\mathbb N`$: if $`i\le m`$ and $`j\le m`$, where $`m`$ is the number of theta lifts of $`D`$, then the [index set of the grid node](../definitions/grh_grid_index.md) satisfies $`|I_z(i,j)|\le 2n_m`$. Here $`r`$ is the natural number $`r`$ of $`D`$, $`t=5r`$, $`k=(r+1)\mathbin{\dot-}m`$ with truncated subtraction, and the [rank at stage](../definitions/grh_data_n.md) $`j'`$ is $`n_{j'}=k+j'(t+1)`$, so $`n_m=k+m(t+1)`$.

## Proof

Write $`t=5r`$, $`k=(r+1)\mathbin{\dot-}m`$, and let $`\varepsilon\in\{0,1\}`$ be $`0`$ for $`z`$ false and $`1`$ for $`z`$ true. Here $`\mathbin{\dot-}`$ is truncated subtraction, $`a\mathbin{\dot-}b=\max(a-b,0)`$.

Step 1. By the [cardinality of a grid node's index set](grh_card_grid_index.md), $`|I_z(i,j)|=r+\varepsilon+i(t+\varepsilon)+j(t\mathbin{\dot-}\varepsilon)`$.

Step 2. Since $`i\le m`$ and $`j\le m`$, and the coefficients $`t+\varepsilon`$ and $`t\mathbin{\dot-}\varepsilon`$ are natural numbers, monotonicity gives $`|I_z(i,j)|\le r+\varepsilon+m(t+\varepsilon)+m(t\mathbin{\dot-}\varepsilon)`$.

Step 3. By the definition of $`n_m`$, $`2n_m=2k+2m(t+1)=2(k+m)+2mt`$. Moreover $`k+m\ge r+1`$. If $`m\le r+1`$ then $`k+m=r+1`$. Otherwise $`k=0`$ and $`k+m=m>r+1`$.

Step 4 (case $`t\ge\varepsilon`$). Then $`(t+\varepsilon)+(t\mathbin{\dot-}\varepsilon)=2t`$. So the bound from Step 2 equals $`r+\varepsilon+2mt`$. Since $`\varepsilon\le1`$, we get $`r+\varepsilon\le r+1\le2(r+1)\le2(k+m)`$. Hence the bound is at most $`2(k+m)+2mt=2n_m`$.

Step 5 (case $`t<\varepsilon`$). Then $`t=0`$ and $`\varepsilon=1`$, so $`r=0`$. Also $`t+\varepsilon=1`$ and $`t\mathbin{\dot-}\varepsilon=0`$. The bound from Step 2 becomes $`1+m`$.

Here $`k=1\mathbin{\dot-}m`$, so $`2n_m=2(k+m)=2\max(1,m)`$. If $`m=0`$ this is $`2\ge1=m+1`$. If $`m\ge1`$ this is $`2m\ge m+1`$.

No size or admissibility hypotheses on the data are used.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L146-L147)

```lean
lemma card_gridIndex_le (h : i ≤ D.m ∧ j ≤ D.m) : card (D.GridIndex z i j) ≤ 2 * D.n D.m := by
  grw [card_gridIndex, h.1, h.2, n]; grind [mul_tsub]
```
