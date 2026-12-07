---
type: lemma
title: "Rational vectors in the adelic Hom space"
status: draft
source:
  kind: note
depends_on: [grh_mem_rat_vectors_iff]
uses_definitions: [grh_space_hom, grh_vec_to_mat, grh_mat_to_vec, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.mem_ratVectors_hom"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "172-174"
  statement_hash: "c0e30d79a2eb"
  proof_hash: "16dc3e507e01"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_E`$ for its adele ring and $`\iota:E\to\mathbb A_E`$ for the diagonal embedding using these choices. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$, with adelic frames $`X_S`$ and $`X_T`$, respectively. Put $`H=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md) indexed by $`n'\times n`$ with signs $`(i,j)\mapsto s'(i)s(j)`$. For every $`x:n'\times n\to\mathbb A_E`$, write $`\mathrm{vec}^{-1}(x)`$ for the [matrix](../definitions/grh_vec_to_mat.md) with entries $`\mathrm{vec}^{-1}(x)_{ij}=x(i,j)`$. Then

```math
x\in R_H
\quad\Longleftrightarrow\quad
X_T \mathrm{vec}^{-1}(x) X_S^{-1}\in\iota\bigl(\mathrm{Mat}_{n'\times n}(E)\bigr),
```

where $`R_H`$ is the [group of rational vectors](../definitions/grh_space_rat_vectors.md) of $`H`$ and $`\iota`$ acts entrywise on matrices.

## Proof

The frame of $`H`$ is $`X_T\otimes(X_S^{-1})^{\mathsf T}`$, so $`x\in R_H`$ exactly when every coordinate of $`(X_T\otimes(X_S^{-1})^{\mathsf T})x`$ lies in $`\iota(E)`$. By the identity $`(A\otimes B^{\mathsf T})x=\mathrm{vec}(A\mathrm{vec}^{-1}(x)B)`$, checked entrywise over the commutative ring $`\mathbb A_E`$, these coordinates are the entries of $`X_T\mathrm{vec}^{-1}(x)X_S^{-1}`$, and a matrix lies in $`\iota(\mathrm{Mat}_{n'\times n}(E))`$ exactly when all its entries lie in $`\iota(E)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L172-L174)

```lean
lemma Space.mem_ratVectors_hom {x} : x ∈ (S.hom T).ratVectors ↔
  T.x.1 * vecToMat x * S.x⁻¹.1 ∈ ratMatrices .. := by simp [mem_ratVectors_iff, hom,
  kronecker_mulVec_eq_matToVec, mem_ratVectors, mem_ratMatrices, matToVec]
```
