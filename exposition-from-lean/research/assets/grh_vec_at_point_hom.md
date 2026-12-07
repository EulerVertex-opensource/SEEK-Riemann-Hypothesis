---
type: lemma
title: "Adelic coordinates of a rational matrix in the Hom space"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_hom, grh_mat_to_vec, grh_rat_map, grh_space_2, grh_std_form_2, grh_vec_at_point]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.vecAtPoint_hom"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "146-147"
  statement_hash: "a327d4b745ca"
  proof_hash: "57acbf2f02d1"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`\iota\colon E\to\mathbb A_E`$ be the resulting diagonal adelic embedding. Let $`n,n'`$ be finite index sets and let $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$ be sign functions. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$, with adelic frames $`x_S`$ and $`x_T`$. Such a space for $`(E,I,\epsilon)`$ consists of a matrix $`J`$ over $`E`$ and a frame $`u\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`u^*\iota(J)u=J_{\epsilon,\mathbb A}`$, where the [standard form](../definitions/grh_std_form_2.md) $`J_{\epsilon,\mathbb A}`$ is $`\mathrm{diag}(\epsilon)`$ at every infinite place and the identity at the finite places.

Write $`\mathrm{vec}(X)(i,j)=X_{ij}`$ for the [identification](../definitions/grh_mat_to_vec.md) of matrices with functions on row–column pairs, and $`y\mapsto x_V^{-1}y`$ for the [adelic coordinates](../definitions/grh_vec_at_point.md) of a rational vector $`y`$ at the frame $`x_V`$ of a space $`V`$. For every $`X\in\mathrm{Mat}_{n'\times n}(E)`$, the following equality holds in $`\mathbb A_E^{n'\times n}`$, viewed as the space of functions on $`n'\times n`$:

```math
x_{\mathrm{Hom}(S,T)}^{-1}\mathrm{vec}(X)
=\mathrm{vec}\bigl(x_T^{-1}\iota(X)x_S\bigr).
```

Here $`\iota`$ acts entrywise on matrices. The [Hom space](../definitions/grh_space_hom.md) $`\mathrm{Hom}(S,T)`$ is indexed by $`n'\times n`$ with signs $`(i,j)\mapsto s'(i)s(j)`$.

## Proof

The inverse frame of $`\mathrm{Hom}(S,T)`$ is $`x_T^{-1}\otimes x_S^{\mathsf T}`$, and the adelic coordinates of $`\mathrm{vec}(X)`$ are this matrix applied to $`\mathrm{vec}(\iota(X))`$. The identity $`(A\otimes B^{\mathsf T})\mathrm{vec}(Y)=\mathrm{vec}(AYB)`$, checked entrywise from the definitions of the Kronecker and matrix products over the commutative ring $`\mathbb A_E`$, with $`A=x_T^{-1}`$, $`B=x_S`$ and $`Y=\iota(X)`$, gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L146-L147)

```lean
/-- For a rational n′ × n matrix x, the adelic vector attached to it in the space Hom(S,T) is
the matrix x_T⁻¹ x x_S, with x_S, x_T the points of S and T. -/
lemma Space.vecAtPoint_hom x : (S.hom T).vecAtPoint (matToVec x) = matToVec (T.ratMap S x) :=
  kronecker_mulVec_eq_matToVec ..
```
