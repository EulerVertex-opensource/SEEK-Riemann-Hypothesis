---
type: lemma
title: "Lower bound of 10,000 for the admissible parameter m"
status: draft
source:
  kind: note
depends_on: [grh_nat_le_of_has_log_bound]
uses_definitions: [grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.le_m"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "137-137"
  statement_hash: "4148f10a441d"
  proof_hash: "6be47f0c9d11"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, the number of theta lifts $`m\in\mathbb N`$ of $`D`$ satisfies $`10000\le m`$.

## Proof

Write $`L_X=\log x`$, $`L_{X_1}=\log x_1`$, and $`L_B=\log b`$ for the stored logarithmic scales of $`D`$. The power condition on $`m`$ gives $`s=22(k+1)`$ for some $`k\in\mathbb N`$, so $`s\ge22`$. The bound $`s\le32\log x`$ gives $`s\le32L_X`$, with $`s`$ viewed as a real number. Thus $`L_X\ge11/16`$. The scale inequalities $`10^6L_X\le L_{X_1}`$ and $`10^6L_{X_1}\le L_B`$ now give $`L_B\ge 10^{12}(11/16)>27`$.

The exponential series gives $`\exp(1)<3`$. Indeed, $`n!\ge2^{n-1}`$ for $`n\ge2`$, with strict inequality for $`n\ge3`$, so the sum of the terms from $`n=2`$ onward is strictly less than $`\sum_{n=2}^{\infty}2^{1-n}=1`$. Consequently,

```math
\exp(\exp(1))<\exp(3)=\exp(1)^3<27< L_B.
```

Taking logarithms gives $`\log L_B>\exp(1)>0`$. Taking logarithms again gives $`\log(\log L_B)>1`$. The scale inequality $`100\log(\log L_B)\le L_X`$ therefore yields $`L_X>100`$.

The lower endpoint of the size interval $`m\in[\exp(L_X/2),\,2\exp(L_X/2)]`$ gives $`m\ge\exp(L_X/2)`$ as real numbers. By strict monotonicity of the exponential and the nonnegative terms of its series at $`50`$,

```math
m\ge\exp(L_X/2)>\exp(50)\ge\frac{50^3}{3!}>10000.
```

Since the inequality holds for $`m`$ viewed as a real number, $`10000\le m`$ in $`\mathbb N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L137-L137)

```lean
lemma le_m : 10000 ≤ D.m := D.nat_le_of_hasLogBound
```
