---
type: lemma
title: "Vanishing of a tensor product when one coordinate product is zero"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_pi_tensor_elem]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "piTensorElem_mul_eq_zero"
  module: "Lib.General.Groups.CentralProjections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CentralProjections.lean"
  lines: "41-42"
---

## Statement

Let $`\iota`$ be a finite index type and $`(G_i)_{i \in \iota}`$ a family of finite groups. Let $`x, y \in \prod_{i \in \iota} \mathbb{C}[G_i]`$, and suppose there exists $`i \in \iota`$ such that $`x_i y_i = 0`$ in $`\mathbb{C}[G_i]`$. Write $`\mathrm{piTensorElem}`$ for the [tensor product map](../definitions/grh_pi_tensor_elem.md). Then the product of the tensor elements satisfies
```math
\mathrm{piTensorElem}(x) \cdot \mathrm{piTensorElem}(y) = 0 \quad \text{in } \mathbb{C}\!\left[\prod_{j \in \iota} G_j\right].
```

## Proof

Since the tensor product map is a multiplicative homomorphism, $`\mathrm{piTensorElem}(x) \cdot \mathrm{piTensorElem}(y) = \mathrm{piTensorElem}(xy)`$. At every tuple $`s \in \prod_j G_j`$, its coefficient is $`\prod_{j \in \iota} (x_j y_j)(s_j)`$, which vanishes because the $`i`$-th factor $`(x_i y_i)(s_i) = 0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CentralProjections.lean#L41-L42)

```lean
lemma piTensorElem_mul_eq_zero {y} i (h : x i * y i = 0) : piTensorElem x * piTensorElem
  y = 0 := by ext; simp [← map_mul, ↓Finset.prod_eq_zero (Finset.mem_univ i), *]
```
