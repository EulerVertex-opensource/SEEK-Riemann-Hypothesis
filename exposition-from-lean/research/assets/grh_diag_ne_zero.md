---
type: lemma
title: "Nonzero diagonal entries of a Borel matrix"
status: draft
source:
  kind: note
depends_on: [grh_det_eq_prod_diag_of_block_triangular]
uses_definitions: [grh_is_borel_matrix]
tags: [lean, lean-source-deps, grh-lean, native, kb-fill-promoted]
formal:
  system: lean4
  decl: "IsBorelMatrix.diag_ne_zero"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "96-97"
  statement_hash: "8249b7763631"
  proof_hash: "44b853d8d172"
---

## Statement

Let $`N`$ be a finite index set, let $`o:N\to\mathbb Z`$ be injective, and let $`b=(b_{ij})_{i,j\in N}`$ be a complex matrix. Suppose that $`b_{ij}=0`$ whenever $`o(j)< o(i)`$ and that $`\det b\ne 0`$. Then $`b_{ii}\ne 0`$ for every $`i\in N`$.

## Proof

The vanishing condition is precisely the block-triangularity of $`b`$ with respect to $`o`$. Since $`o`$ is injective, the [determinant formula for a block triangular matrix](grh_det_eq_prod_diag_of_block_triangular.md) gives

```math
\det b=\prod_{j\in N}b_{jj}.
```

Fix $`i\in N`$. If $`b_{ii}=0`$, then the product on the right has a zero factor at $`i`$ and therefore equals zero. The determinant identity would then imply $`\det b=0`$, contradicting the hypothesis. Thus $`b_{ii}\ne 0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L96-L97)

```lean
lemma IsBorelMatrix.diag_ne_zero i :
  b i i ≠ 0 := by grind [det_eq_prod_diag_of_blockTriangular, prod_eq_zero_iff, IsBorelMatrix]
```
