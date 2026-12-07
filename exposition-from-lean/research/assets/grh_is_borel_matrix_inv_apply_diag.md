---
type: lemma
title: "Diagonal entries of the inverse of a Borel matrix"
status: draft
source:
  kind: note
depends_on: [grh_is_borel_matrix_inv]
uses_definitions: [grh_is_borel_matrix]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsBorelMatrix.inv_apply_diag"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "102-103"
---

## Statement

Let $`n`$ be a finite index type, $`o : n \to \mathbb{Z}`$ an injective integer labeling, and $`b \in M_n(\mathbb{C})`$ a [Borel matrix](../definitions/grh_is_borel_matrix.md) for $`o`$. Then for every $`i \in n`$,
```math
(b^{-1})_{ii} = (b_{ii})^{-1}.
```

## Proof

By [closure of Borel matrices under inversion](grh_is_borel_matrix_inv.md), $`b^{-1}`$ is a Borel matrix for $`o`$. Since $`o`$ is injective, the diagonal entries of a product of two Borel matrices multiply (`IsBorelMatrix.mul_apply_diag`), so
```math
(b^{-1})_{ii} \cdot b_{ii} = (b^{-1} b)_{ii} = (I_n)_{ii} = 1,
```
whence $`(b^{-1})_{ii} = (b_{ii})^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L102-L103)

```lean
lemma IsBorelMatrix.inv_apply_diag i : b⁻¹ i i =
  (b i i)⁻¹ := eq_inv_of_mul_eq_one_left (by simp [← hb.inv.mul_apply_diag, *, hb.2])
```
