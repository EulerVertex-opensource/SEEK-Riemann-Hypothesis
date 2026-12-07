---
type: lemma
title: "The identity matrix has entries in every subring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_int_matrix]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsIntMatrix.one"
  module: "Lib.General.LinearAlgebra.AdelicRingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/AdelicRingDefs.lean"
  lines: "69-69"
---

## Statement

Let $`A`$ be a commutative ring, $`R \subseteq A`$ a subring, and $`n`$ an index type. Then the identity matrix $`I_n \in M_n(A)`$ has all entries in $`R`$, i.e., [`IsIntMatrix R 1`](../definitions/grh_is_int_matrix.md) holds.

## Proof

Every entry of $`I_n`$ is either $`1`$ or $`0`$, both of which lie in the subring $`R`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/AdelicRingDefs.lean#L69-L69)

```lean
lemma IsIntMatrix.one : @IsIntMatrix A _ R n n 1 := by aesop
```
