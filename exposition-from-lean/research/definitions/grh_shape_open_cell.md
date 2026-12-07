---
type: definition
title: "Open cell of complex frame matrices"
status: draft
depends_on: [grh_shape_frame_mat, grh_inv_corner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.openCell"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "22-22"
  statement_hash: "b4e083049d85"
  proof_hash: "6421cacd3965"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Put $`n=\varrho+1`$ and index the rows and columns of the matrices in $`M_{\varrho+1}(\mathbb C)`$, the [complex frame matrices](grh_shape_frame_mat.md), by $`\{0,\ldots,n-1\}`$. We write $`\mathbb D_{\mathfrak s}`$ for the open cell, the subset of complex $`n\times n`$ matrices defined by
```math
\mathbb D_{\mathfrak s}
=\bigl\{Z\in\mathbb C^{n\times n}:\det Z\ne 0\ \text{and}\ \bigl|(Z^{-1})_{n-1,n-1}\bigr|<1\bigr\}.
```
The determinant condition ensures that $`Z^{-1}`$ is the ordinary matrix inverse. The absolute value is the complex modulus of its last diagonal entry $`\xi(Z)=(Z^{-1})_{n-1,n-1}`$, the [corner entry](grh_inv_corner.md) of $`Z^{-1}`$. The matrix size and the membership conditions depend only on $`\varrho`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L22-L22)

```lean
/-- The set Ω of invertible complex (ϱ+1)×(ϱ+1) matrices Z such that the last diagonal entry ξ
of Z⁻¹ satisfies |ξ| < 1. -/
def Shape.openCell := {Z : 𝔰.FrameMat | det Z ≠ 0 ∧ ‖invCorner Z‖ < 1}
```
