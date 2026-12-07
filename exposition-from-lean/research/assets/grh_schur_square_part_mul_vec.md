---
type: lemma
title: "The Schur matrix of the square part sends the permutation-array evaluation to the original evaluation"
status: draft
source:
  kind: note
depends_on: [grh_schur_mul_vec_weyl_eval_of_det_exp_zero]
uses_definitions: [grh_schur_2, grh_square_part, grh_weyl_eval, grh_perm_array, grh_nabla_basis, grh_weyl_index_fam]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.schur_squarePart_mulVec"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "25-27"
  statement_hash: "918f8f001523"
  proof_hash: "cee2727db1d3"
---

## Statement

Let $`\Phi`$ be a finite set and $`R`$ a commutative ring with identity. Let $`(n_\tau)_{\tau\in\Phi}`$ be a family of finite sets, put $`r_\tau=|n_\tau|`$, and fix $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. For each $`\tau`$, let $`e_\tau\colon n_\tau\to\mathrm{Fin}(r_\tau)`$ be a bijection, where $`\mathrm{Fin}(r)=\{0,\ldots,r-1\}`$. Let $`y\colon(\coprod_{\tau\in\Phi}n_\tau)\times\mathbb N\to R`$ be any array. Let $`y^{\square}_\tau`$ be the [square part](../definitions/grh_square_part.md) of $`y`$ at $`\tau`$ and $`\delta_e`$ the [indicator array](../definitions/grh_perm_array.md) of $`e`$, so that

```math
\bigl(y^{\square}_\tau\bigr)_{b,a}=y((\tau,b),e_\tau(a)),\qquad
\delta_e((\tau,a),c)=\begin{cases}1_R & e_\tau(a)=c,\\0_R & e_\tau(a)\ne c.\end{cases}
```

Here the values of $`e_\tau`$ are viewed as natural numbers when used as column indices. Write $`S_\kappa(y^{\square})`$ for the [Schur matrix](../definitions/grh_schur_2.md) of the family $`(y^{\square}_\tau)_\tau`$ and $`b^{n,\kappa}(x)`$ for the [evaluation of the Weyl basis minor products](../definitions/grh_weyl_eval.md) at $`x`$, indexed by the set $`I_{n,\kappa}`$ of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md). Then

```math
S_\kappa(y^{\square})\,b^{n,\kappa}(\delta_e)=b^{n,\kappa}(y).
```

## Proof

Apply the [Schur matrix action on Weyl evaluations when the determinant exponents vanish](./grh_schur_mul_vec_weyl_eval_of_det_exp_zero.md) with $`n'=n`$, the family $`y^{\square}`$ and the array $`\delta_e`$: the rank-fit condition is reflexive, and the Schur determinant exponent of $`n`$ relative to itself is zero since $`r_\tau< r_\tau`$ never holds. This gives $`b^{n,\kappa}(u)`$ with $`u((\tau,b),c)=\sum_{a\in n_\tau}(y^{\square}_\tau)_{b,a}\,\delta_e((\tau,a),c)=y((\tau,b),c)`$ for $`c< r_\tau`$, and $`b^{n,\kappa}(u)=b^{n,\kappa}(y)`$ because the minors in the basis products use only the columns $`c< r_\tau`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L25-L27)

```lean
lemma schur_squarePart_mulVec : schur κ (squarePart e y) *ᵥ weylEval n κ (permArray e) =
  weylEval n κ y := by simp [funext_iff, ↓schur_mulVec_weylEval_of_detExp_zero, nablaBasis,
  squarePart, -Fin.val_castLE, ← Fin.val_castLE Fin.is_le', ← eq_symm_apply]
```
