---
type: definition
title: "Unipotent matrix parameters for a shape"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.UnipotentParams"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "54-54"
  statement_hash: "9a19be9e8376"
  proof_hash: "23e7bb37aa49"
---

## Statement

Let $`\mathfrak{s}`$ be a shape consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Set $`I=\{i\in\mathbb N:i<\varrho\}`$. We write $`\mathbb C^{\varrho\times\kappa}\times\mathbb R^{\varrho\times\varrho}`$ for the set

```math
\mathbb C^{\varrho\times\kappa}\times\mathbb R^{\varrho\times\varrho}=\mathrm{Mat}_{I\times\kappa}(\mathbb C)\times\mathrm{Mat}_{I\times I}(\mathbb R).
```

Its elements are ordered pairs $`(a,b)`$, where $`a`$ is a complex matrix with rows indexed by $`I`$ and columns indexed by $`\kappa`$, and $`b`$ is a real matrix with both rows and columns indexed by $`I`$. The entries of both matrices are unrestricted. The set is independent of $`k_0`$ and uses the empty index set $`I`$ when $`\varrho=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L54-L54)

```lean
/-- The space of pairs (a, b) with a a complex ϱ×κ matrix and b a real ϱ×ϱ matrix: the
parameters of the isometries `unipotentOf`. -/
abbrev Shape.UnipotentParams := Matrix (Fin 𝔰.ϱ) 𝔰.κ ℂ × Matrix (Fin 𝔰.ϱ) (Fin 𝔰.ϱ) ℝ
```
