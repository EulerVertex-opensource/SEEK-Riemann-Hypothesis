---
type: definition
title: "Matrices with entries in a subring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsIntMatrix"
  module: "Lib.General.LinearAlgebra.AdelicRingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/AdelicRingDefs.lean"
  lines: "53-53"
---

## Statement

Let $`A`$ be a commutative ring, $`R \subseteq A`$ a subring, $`m`$ and $`n`$ index types, and $`M \in M_{m \times n}(A)`$ a matrix. The predicate `IsIntMatrix R M` asserts that every entry of $`M`$ belongs to $`R`$:
```math
\mathrm{IsIntMatrix}(R, M) \iff \forall i \in m,\; \forall j \in n,\; M_{ij} \in R.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/AdelicRingDefs.lean#L53-L53)

```lean
def IsIntMatrix (R : Subring A) {m n} (M : Matrix m n A) := ∀ i j, M i j ∈ R
```
