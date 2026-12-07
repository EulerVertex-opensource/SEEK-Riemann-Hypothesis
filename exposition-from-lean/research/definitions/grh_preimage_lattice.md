---
type: definition
title: "Matrix preimage lattice"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "preimageLattice"
  module: "Lib.General.LinearAlgebra.AdelicRingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/AdelicRingDefs.lean"
  lines: "100-100"
---

## Statement

Let $`A`$ be a commutative ring, $`R' \subseteq A`$ a subring, $`m`$ and $`n`$ index types with $`n`$ finite, and $`M \in M_{m \times n}(A)`$ a matrix. The *preimage lattice* $`\mathrm{preimageLattice}(R', M) \subseteq A^n`$ is the $`R'`$-submodule
```math
\{v \in A^n : M v \in (R')^m\},
```
defined as the preimage of $`(R')^m`$ under the $`R'`$-linear map $`v \mapsto M v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/AdelicRingDefs.lean#L100-L100)

```lean
def preimageLattice := (intVectors ..).comap (M.mulVecLin.restrictScalars R')
```
