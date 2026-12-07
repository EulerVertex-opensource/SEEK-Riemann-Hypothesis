---
type: definition
title: "Subring stability under the ambient involution"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsStarStable"
  module: "Lib.General.LinearAlgebra.AdelicRingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/AdelicRingDefs.lean"
  lines: "80-80"
---

## Statement

Let $`A`$ be a commutative ring with involution (`StarRing`), and let $`R \subseteq A`$ be a subring. The typeclass `IsStarStable R` asserts that $`R`$ is closed under the involution of $`A`$:
```math
\forall a \in A, \quad a \in R \implies a^* \in R.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/AdelicRingDefs.lean#L80-L80)

```lean
class IsStarStable (R : Subring A) [StarRing A] where star_mem {a} : a ∈ R → star a ∈ R
```
