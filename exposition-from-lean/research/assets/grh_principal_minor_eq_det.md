---
type: lemma
title: "A determinant formula for a principal minor"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_principal_minor]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "principalMinor_eq_det"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "125-127"
---

## Statement

Let $`n`$ be a finite index set, let $`x \in M_n(\mathbb{C})`$, and let $`p : n \to \mathrm{Prop}`$ be a decidable predicate. Let $`P = \mathrm{diag}(i \mapsto \mathbf{1}_{p(i)}) \in M_n(\mathbb{C})`$. Then the [principal minor](../definitions/grh_principal_minor.md) of $`x`$ on $`p`$ equals

```math
\mathrm{principalMinor}(x, p) = \det\bigl(I - P(I - x)\bigr).
```

## Proof

Consider the $`2 \times 2`$ block decomposition of $`M = I - P(I - x)`$ according to $`p`$ and $`\neg p`$. For $`i`$ with $`\neg p(i)`$, the $`i`$-th row of $`P(I - x)`$ vanishes, so the $`(\neg p, p)`$-block of $`M`$ is $`0`$ and the $`(\neg p, \neg p)`$-block is the identity matrix $`I`$. Meanwhile, for $`i, j`$ with $`p(i)`$ and $`p(j)`$, the $`(i, j)`$-entry of $`M`$ is $`x_{i,j}`$, so the $`(p, p)`$-block is the principal submatrix of $`x`$ on $`p`$. Since $`M`$ is block upper triangular, its determinant equals the product of the determinants of its diagonal blocks, which is $`\det(x|_{p \times p}) \cdot \det(I) = \mathrm{principalMinor}(x, p)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L125-L127)

```lean
@[local simp low] lemma principalMinor_eq_det : principalMinor x p =
  (1 - diagonal (if p · then 1 else 0) * (1 - x)).det := by rw [twoBlockTriangular_det₀ _ p,
  principalMinor, (_ : toSquareBlockProp _ (¬p ·) = 1)] <;> aesop
```
