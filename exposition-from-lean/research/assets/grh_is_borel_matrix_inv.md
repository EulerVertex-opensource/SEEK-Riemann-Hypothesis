---
type: lemma
title: "Inversion preserves block upper triangularity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_borel_matrix]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsBorelMatrix.inv"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "91-92"
---

## Statement

Let $`n`$ be a finite index type, $`o : n \to \mathbb{Z}`$ an integer labeling, and $`b \in M_n(\mathbb{C})`$ a [Borel matrix](../definitions/grh_is_borel_matrix.md) for $`o`$. Then $`b^{-1}`$ is also a [Borel matrix](../definitions/grh_is_borel_matrix.md) for $`o`$.

## Proof

Since $`\det(b) \neq 0`$, $`b`$ is invertible in $`M_n(\mathbb{C})`$ and $`\det(b^{-1}) = \det(b)^{-1} \neq 0`$. Moreover, the inverse of an invertible block upper triangular matrix is block upper triangular with respect to the same labeling (`Matrix.blockTriangular_inv_of_blockTriangular`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L91-L92)

```lean
lemma IsBorelMatrix.inv : IsBorelMatrix o b⁻¹ := have := b.invertibleOfIsUnitDet hb.2.isUnit
                      by simp_all [IsBorelMatrix, blockTriangular_inv_of_blockTriangular]
```
