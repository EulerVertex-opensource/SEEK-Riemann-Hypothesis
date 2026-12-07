---
type: lemma
title: "Column selection by right matrix multiplication"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_incl_matrix]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "mul_inclMatrix"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "123-124"
---

## Statement

Let $`R`$ be a commutative ring, $`n`$ a finite index type, $`l`$ and $`m`$ index types, $`M \in M_{l \times n}(R)`$, and $`u : m \to n`$ a map of index sets. Then multiplying $`M`$ on the right by the [inclusion matrix](../definitions/grh_incl_matrix.md) $`\mathrm{inclMatrix}_R(u)`$ selects the columns of $`M`$ according to $`u`$:
```math
M \cdot \mathrm{inclMatrix}_R(u) = M.\mathrm{submatrix}(\mathrm{id}, u).
```

## Proof

Since $`\mathrm{inclMatrix}_R(u) = I_n.\mathrm{submatrix}(\mathrm{id}, u)`$, this is the standard matrix identity $`M \cdot (I_n.\mathrm{submatrix}(\mathrm{id}, u)) = M.\mathrm{submatrix}(\mathrm{id}, u)`$ (`Matrix.mul_submatrix_one`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L123-L124)

```lean
lemma mul_inclMatrix {l} (M : Matrix l n R) (u : m → n) : M * inclMatrix R u = M.submatrix id u :=
  mul_submatrix_one 1 ..
```
