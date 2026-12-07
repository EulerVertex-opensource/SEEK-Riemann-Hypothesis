---
type: definition
title: "Complex matrices indexed by frame positions"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.FrameMat"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "25-25"
  statement_hash: "431b0f94f01b"
  proof_hash: "9e6dea9c3e50"
---

## Statement

Let $`\mathfrak{s}`$ be a shape, consisting of a natural number $`\varrho`$ counting hyperbolic planes, a finite index set $`\kappa`$ that indexes the summand $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Set $`n=\varrho+1`$, the length of a frame. We write $`M_{\varrho+1}(\mathbb C)`$ for the set of all complex $`n\times n`$ matrices, with both rows and columns indexed by $`\{0,\ldots,n-1\}`$. Each matrix is a function assigning a complex entry to every ordered pair of these indices. The set depends on the shape only through $`\varrho`$. When $`\varrho=0`$, it is the set of complex $`1\times1`$ matrices.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L25-L25)

```lean
/-- The space of complex n×n matrices, where n = ϱ + 1 is the length of a frame. -/
abbrev Shape.FrameMat := Matrix (Fin (𝔰.ϱ + 1)) (Fin (𝔰.ϱ + 1)) ℂ
```
