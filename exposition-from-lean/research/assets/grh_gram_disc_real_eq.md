---
type: lemma
title: "Factorization of the real Gram discriminant by the inverse corner"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_gram_disc_real, grh_corner_defect, grh_frame_disc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gramDiscReal_eq"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "57-58"
  statement_hash: "71c2613f4781"
  proof_hash: "110a07ad5767"
---

## Statement

Let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`Z`$ be a complex square matrix with rows and columns indexed by $`\{0,\ldots,\rho\}`$, and assume $`\det Z\ne 0`$. Write $`D_\rho(Z)`$ for the determinant of its upper-left $`\rho\times\rho`$ submatrix, with $`D_0(Z)=1`$. Let $`\mathfrak d_1(Z)=|\det Z|^2-|D_\rho(Z)|^2`$ be the [real Gram discriminant](../definitions/grh_gram_disc_real.md) and $`1-|\xi(Z)|^2=1-|(Z^{-1})_{\rho,\rho}|^2`$ the [corner defect](../definitions/grh_corner_defect.md). Then
```math
\mathfrak d_1(Z)=|\det Z|^2\bigl(1-|\xi(Z)|^2\bigr).
```

## Proof

Set $`d=\det Z`$ and $`m=D_\rho(Z)`$. Since $`d\ne 0`$, the formula for the inverse of a nonsingular matrix gives $`Z^{-1}=d^{-1}\mathrm{adj}(Z)`$. By the expression of adjugate entries as signed minors, its adjugate has last diagonal entry $`(-1)^{\rho+\rho}m`$. Indeed, deleting the last row and last column leaves exactly the upper-left $`\rho\times\rho`$ submatrix, and the exponent $`2\rho`$ is even. This also covers $`\rho=0`$, when the submatrix is empty and has determinant $`1`$. Thus $`d(Z^{-1})_{\rho,\rho}=m`$. By multiplicativity of the complex modulus and squaring,
```math
|d|^2 |(Z^{-1})_{\rho,\rho}|^2=|m|^2.
```
Multiplying out the corner defect therefore gives
```math
|d|^2\bigl(1-|\xi(Z)|^2\bigr)=|d|^2-|m|^2.
```
By definition, $`\mathfrak d_1(Z)`$ is the real part of the [frame discriminant](../definitions/grh_frame_disc.md) $`\mathfrak d_N(Z)`$ with parameter $`N=1`$, which is $`d\overline d-m\overline m`$. For every complex number $`w`$, the product $`w\overline w`$ is real and equals $`|w|^2`$. Hence the last difference is exactly $`\mathfrak d_1(Z)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L57-L58)

```lean
lemma gramDiscReal_eq (h : det Z ≠ 0) : gramDiscReal Z = ‖det Z‖ ^ 2 * cornerDefect Z := by
  simp [Z.inv_def, adjugate_fin_succ_eq_det_submatrix', field]; rfl
```
