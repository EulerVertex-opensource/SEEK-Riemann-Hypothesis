---
type: lemma
title: "Determinant of a block triangular matrix with injective integer labels"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "det_eq_prod_diag_of_blockTriangular"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "82-84"
---

## Statement

Let $`n`$ be a finite index type, $`o : n \to \mathbb{Z}`$ an injective labeling, and $`b \in M_n(\mathbb{C})`$ a matrix that is block upper triangular with respect to $`o`$ (meaning $`b_{ij} = 0`$ whenever $`o(j) < o(i)`$). Then
```math
\det(b) = \prod_{i \in n} b_{ii}.
```

## Proof

Since $`o : n \to \mathbb{Z}`$ is injective, pulling back the linear order on $`\mathbb{Z}`$ along $`o`$ (`LinearOrder.lift'`) makes $`n`$ a linearly ordered type with respect to which $`b`$ is upper triangular. The determinant of an upper triangular matrix equals the product of its diagonal entries (`Matrix.det_of_isUpperTriangular`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L82-L84)

```lean
lemma det_eq_prod_diag_of_blockTriangular : b.BlockTriangular o → b.det = ∏ i,
  b i i := let := LinearOrder.lift' o ho
  det_of_isUpperTriangular
```
