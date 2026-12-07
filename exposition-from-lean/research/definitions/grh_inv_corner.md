---
type: definition
title: "Last diagonal entry of the total matrix inverse"
status: draft
depends_on: [grh_shape_top]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "invCorner"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "18-18"
  statement_hash: "e9215ac90c45"
  proof_hash: "bd5fcae83a69"
---

## Statement

Let $`\mathfrak{s}`$ be a shape consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0 \in \kappa`$. Set $`I=\{0,\ldots,\varrho\}`$. For every complex matrix $`Z`$ with rows and columns indexed by $`I`$, we write $`\xi(Z)`$ for the complex number

```math
\xi(Z)=(Z^{-1})_{\varrho,\varrho}.
```

Here $`\varrho`$ is the [last index](grh_shape_top.md). The matrix $`Z^{-1}`$ is the ordinary inverse when $`\det Z\ne 0`$ and the zero matrix when $`\det Z=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L18-L18)

```lean
/-- For a complex n×n matrix Z, n = ϱ + 1 the length of the frame, the last diagonal entry ξ of
Z⁻¹. -/
def invCorner := Z⁻¹ 𝔰.top 𝔰.top
```
