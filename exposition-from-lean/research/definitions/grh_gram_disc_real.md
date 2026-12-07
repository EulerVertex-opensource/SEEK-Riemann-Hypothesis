---
type: definition
title: "Real Gram discriminant of a complex frame matrix"
status: draft
depends_on: [grh_shape_frame_mat, grh_frame_disc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gramDiscReal"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "40-40"
  statement_hash: "18aaa29d10db"
  proof_hash: "2f8daa14bfa1"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. For a [complex matrix](grh_shape_frame_mat.md) $`Z\in M_{\varrho+1}(\mathbb C)`$, whose rows and columns are indexed by $`\{0,\ldots,\varrho\}`$, let $`D_\varrho`$ be the determinant of the upper-left $`\varrho\times\varrho`$ submatrix. When $`\varrho=0`$, use the empty determinant $`D_0=1`$. The real Gram discriminant of $`Z`$, denoted $`\mathfrak d_1(Z)`$, is defined by

```math
\mathfrak d_1(Z)
=\mathrm{Re}\!\left((\det Z)\overline{\det Z}-D_\varrho\overline{D_\varrho}\right)
=|\det Z|^2-|D_\varrho|^2.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L40-L40)

```lean
/-- For a (ϱ+1)×(ϱ+1) complex matrix Z, the real number 𝗀(Z) = |det Z|² − |D_ϱ|², D_ϱ the
leading principal minor of order ϱ. -/
def gramDiscReal (Z : 𝔰.FrameMat) := (frameDisc 1 Z).re
```
