---
type: definition
title: "Frame discriminant from leading principal minors"
status: draft
depends_on: [grh_shape_top, grh_leading_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameDisc"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "43-43"
  statement_hash: "17b6470c60bd"
  proof_hash: "84f18767e5f6"
---

## Statement

Let $`R`$ be a commutative ring with involution $`x\mapsto x^\star`$. Let $`\mathfrak{s}`$ be a shape with fields $`\varrho\in\mathbb{N}`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Only $`\varrho`$ enters the formula. For $`N\in R`$ and a matrix $`Z`$ over $`R`$ whose rows and columns are indexed by $`\{0,\ldots,\varrho\}`$, let $`D_\ell=\Delta_{<\ell}(Z)`$ be the leading principal minor, the determinant of the upper-left $`\ell\times\ell`$ submatrix, for $`0\leq\ell\leq\varrho+1`$. In particular, $`D_0=1`$ and $`D_{\varrho+1}=\det Z`$. The last frame index, the [top index](grh_shape_top.md) of $`\mathfrak{s}`$, has value $`\varrho`$, and it is used with that value as an index of the leading minors. We write $`\mathfrak d_N(Z)`$ for the frame discriminant, the element of $`R`$ given by

```math
\mathfrak d_N(Z)
= D_{\varrho+1}D_{\varrho+1}^{\star}
  -N^2D_\varrho D_\varrho^{\star}.
```

Here the squared-modulus notation $`|x|^2`$, if used, means the ring product $`xx^\star`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L43-L43)

```lean
/-- For Z of size ϱ+1 with leading minors D_l, the quantity |D_{ϱ+1}|² − N²|D_ϱ|², where |x|²
means x x̄. -/
def frameDisc Z := let d := leadingMinor Z 𝔰.top.castSucc; Z.det * star Z.det - N ^ 2 * (d * star d)
```
