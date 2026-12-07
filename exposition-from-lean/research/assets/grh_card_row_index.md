---
type: lemma
title: "Cardinality of the row index set"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_row_index, grh_parameters_2, grh_data_2, grh_data_k, grh_data_n, grh_data_u3f1, grh_data_shape, grh_bessel_index, grh_data_x, grh_init_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_rowIndex"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "274-274"
  statement_hash: "4c203be0779d"
  proof_hash: "cdfa44501061"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, the finite set $`I_Y`$ of [row indices](../definitions/grh_row_index.md) has cardinality $`r`$, the row rank of $`D`$.

## Proof

Write $`m`$, $`r`$, $`s`$ for the number of theta lifts, the row rank and the exponent of $`D`$, and $`\log x`$ for the stored logarithm of the scale $`x`$. By the requirements on $`D`$, there is an $`e\in\mathbb N`$ such that $`m=2^{e+1}`$ and $`s=22(e+1)`$. Thus $`m`$ is even and at least $`2`$. The bound $`s\le 32\log x`$ gives $`\log x\ge 11/16`$. The size intervals for $`m`$ and $`r`$ give $`m\le 2\exp((\log x)/2)`$ and $`\exp(5\log x)\le r`$, with $`m`$ and $`r`$ viewed as real numbers. Since $`9(\log x)/2\ge 99/32>1`$, the inequality $`\exp(u)\ge 1+u`$ gives $`\exp(9(\log x)/2)>2`$. Hence

```math
m\le 2\exp((\log x)/2)<\exp(9(\log x)/2)\exp((\log x)/2)=\exp(5\log x)\le r.
```

In particular, $`m\le r`$ as natural numbers. Thus the truncated subtraction defining the [rank](../definitions/grh_data_k.md) $`k`$ gives $`k=r+1-m\ge 1`$, and the [rank at stage zero](../definitions/grh_data_n.md) is $`n_0=k`$. Since $`m`$ is even and at least $`2`$, the natural-number quotient $`m/2`$ is exact and the subtraction defining the [truncated half-count of lifts](../definitions/grh_data_u3f1.md) gives $`\varrho=m/2-1`$.

By the definition of the [shape](../definitions/grh_data_shape.md) $`\mathrm{shape}`$ of $`D`$ and of its [Bessel basis index set](../definitions/grh_bessel_index.md), the row index set consists of two disjoint blocks of $`\varrho`$ indices and the middle block. The middle block is the disjoint union of the [basis index set](../definitions/grh_data_x.md) $`I_{X_0}`$ and a singleton for $`z`$. By definition, $`I_{X_0}`$ is the disjoint union of the [initial basis indices](../definitions/grh_init_index.md) $`\mathrm{Fin}(n_0-1)`$ and a singleton. Since $`n_0\ge 1`$, the subtraction in this index set agrees with ordinary subtraction. Counting the two summands, $`I_{X_0}`$ therefore has $`(n_0-1)+1=n_0=k`$ elements. The total is

```math
|I_Y|=2\varrho+k+1=(m-2)+(r+1-m)+1=r.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L274-L274)

```lean
/-- The basis index set `Data.RowIndex` of Y₀ has exactly r elements, r the rank parameter of the
data. -/
lemma card_rowIndex : Fintype.card D.RowIndex = D.r := by simp; grind [ϱ, n]
```
