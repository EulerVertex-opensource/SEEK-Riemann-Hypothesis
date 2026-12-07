---
type: lemma
title: "Evaluation of a Weyl polynomial in Gram matrix coordinates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_to_poly, grh_weyl_eval, grh_weyl_gram_over, grh_weyl_index_fam, grh_std_tableau, grh_nabla_basis, grh_weyl_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.eval_toPoly"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "59-60"
  statement_hash: "c69f82e65c51"
  proof_hash: "b19df043e119"
---

## Statement

Let $`\Phi`$ be a finite set, let $`R`$ be a commutative ring, and let $`n_\tau`$ be a finite row set for each $`\tau\in\Phi`$. Let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ be arbitrary. Put $`A=\bigl(\coprod_{\tau\in\Phi} n_\tau\bigr)\times\mathbb N`$ and let $`I_{n,\kappa}`$ be the set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md). An index $`i\in I_{n,\kappa}`$ chooses, at each $`\tau`$, a filling from the finite set defining the set $`\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa(\tau))`$ of [chosen standard tableaux](../definitions/grh_std_tableau.md). The fillings have $`\kappa(\tau)(h)`$ columns of height $`h`$ for each $`0\le h<|n_\tau|`$. Write $`b_i=b_i^{R,n,\kappa}\in R[X_a\mid a\in A]`$ for the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md) over all blocks, with rows in block $`\tau`$ included by $`r\mapsto(\tau,r)`$. Let $`G_{n,\kappa}`$ be the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) with its entries mapped into $`R`$. For every $`\xi\colon I_{n,\kappa}\to R`$ and every $`y\colon A\to R`$, let $`\mathrm{ev}_y`$ be polynomial evaluation at $`y`$ and let $`v_y(i)=\mathrm{ev}_y(b_i)`$. Then
```math
\mathrm{ev}_y\bigl(\mathrm{poly}_\kappa(\xi)\bigr)
=v_y^{\mathsf T}G_{n,\kappa}\xi
=\sum_{i\in I_{n,\kappa}} b_i(y)\left(\sum_{j\in I_{n,\kappa}}(G_{n,\kappa})_{ij}\xi(j)\right),
```
where $`\mathrm{poly}_\kappa`$ is the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md).

## Proof

By definition $`\mathrm{poly}_\kappa(\xi)=\sum_{i\in I_{n,\kappa}}(G_{n,\kappa}\xi)_i\,b_i`$, and evaluation at $`y`$ is a ring homomorphism fixing constants, so $`\mathrm{ev}_y(\mathrm{poly}_\kappa(\xi))=\sum_i b_i(y)(G_{n,\kappa}\xi)_i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L59-L60)

```lean
/-- Over any commutative ring, the value at an array y of the polynomial Σ_i (Gξ)_i b_i attached
to ξ equals ev_yᵀ G ξ, where G is the Gram matrix and ev_y the vector of values b_i(y). -/
@[simp ←] lemma eval_toPoly : eval y (toPoly n κ ξ) = weylEval n κ y ⬝ᵥ weylGramOver *ᵥ ξ := by
  simp [toPoly, mul_comm]
```
