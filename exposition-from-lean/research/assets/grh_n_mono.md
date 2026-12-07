---
type: lemma
title: "Monotonicity of the rank sequence"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_n, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.n_mono"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "199-199"
  statement_hash: "feb0baff30c1"
  proof_hash: "14b304d68ac7"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, let $`k=\max\{r+1-m,0\}`$ and $`t=5r`$, where $`r,m\in\mathbb N`$ are the row rank and the number of theta lifts of $`D`$ and the subtraction inside the maximum is taken in $`\mathbb Z`$. Define $`n_j=k+j(t+1)`$ [↗](../definitions/grh_data_n.md) for $`j\in\mathbb N`$. Then $`j\mapsto n_j`$ is nondecreasing on $`\mathbb N`$, meaning that $`n_i\le n_j`$ whenever $`i,j\in\mathbb N`$ and $`i\le j`$.

## Proof

Fix $`P`$ and $`D`$, and let $`i,j\in\mathbb N`$ satisfy $`i\le j`$. Multiplication by the fixed natural number $`t+1`$ preserves order, so $`i(t+1)\le j(t+1)`$. Adding the same natural number $`k`$ to both sides preserves this inequality, giving $`k+i(t+1)\le k+j(t+1)`$. By the definition of $`n`$, this is $`n_i\le n_j`$. The argument also covers the case where truncated subtraction gives $`k=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L199-L199)

```lean
lemma n_mono : Monotone D.n := mul_left_mono.const_add _
```
