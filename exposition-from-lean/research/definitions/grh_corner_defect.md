---
type: definition
title: "Inverse corner defect"
status: draft
depends_on: [grh_inv_corner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cornerDefect"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "26-26"
  statement_hash: "d1a081836ada"
  proof_hash: "431d0accdc73"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Its frame matrices are complex $`(\varrho+1)\times(\varrho+1)`$ matrices with rows and columns indexed by $`\{0,\ldots,\varrho\}`$. For every frame matrix $`Z`$, we write $`1-|\xi(Z)|^2`$ for the real-valued corner defect, defined by

```math
1-|\xi(Z)|^2=1-\left|\bigl(Z^{-1}\bigr)_{\varrho,\varrho}\right|^2,
```

where $`\xi(Z)=(Z^{-1})_{\varrho,\varrho}`$ is the [last diagonal entry](grh_inv_corner.md) of $`Z^{-1}`$ and $`|\cdot|`$ is the complex modulus. The matrix inverse in this formula is the usual inverse when $`\det Z\ne 0`$ and the zero matrix when $`\det Z=0`$, giving a defining value of $`1`$ in the singular case.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L26-L26)

```lean
/-- For a (ϱ+1)×(ϱ+1) complex matrix Z, the real number 1 − |ξ|², ξ the last diagonal entry of
Z⁻¹. -/
def cornerDefect := 1 - ‖invCorner Z‖ ^ 2
```
