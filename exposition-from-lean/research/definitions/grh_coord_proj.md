---
type: definition
title: "Coordinate projection matrix for a decidable predicate"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "coordProj"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "77-77"
---

## Statement

Let $`n`$ be an arbitrary index type and let $`p : n \to \mathrm{Prop}`$ be a decidable predicate. The coordinate projection matrix $`\mathrm{coordProj}(p) \in M_n(\mathbb{C})`$ is the diagonal matrix whose $`(i, i)`$-entry is $`1`$ if $`p(i)`$ holds and $`0`$ otherwise:

```math
\mathrm{coordProj}(p) = \mathrm{diag}\bigl(i \mapsto \mathbf{1}_{p(i)}\bigr).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L77-L77)

```lean
def coordProj : Matrix n n ℂ := diagonal (if p · then 1 else 0)
```
