---
type: lemma
title: "Schur matrix action on Weyl evaluation vectors with a determinant factor"
status: draft
source:
  kind: note
depends_on: [grh_sum_schur_smul_nabla_basis]
uses_definitions: [grh_fits_ranks, grh_det_pow_2, grh_schur_det_exp, grh_schur_2, grh_weyl_eval, grh_weyl_index_fam, grh_is_std_tableau_set, grh_nabla_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schur_mulVec_weylEval"
  module: "Lib.GLn.SchurModule.Hook"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Hook.lean"
  lines: "47-50"
  statement_hash: "726d9eaba7d6"
  proof_hash: "0249c146412f"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`n=(n_\tau)_{\tau\in\Phi}`$ and $`n'=(n'_\tau)_{\tau\in\Phi}`$ be families of finite row sets. Let $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ for each $`\tau`$. Write $`r_\tau=|n_\tau|`$ and $`r'_\tau=|n'_\tau|`$. Assume that for every $`\tau`$,
```math
r_\tau\le r'_\tau
\quad\text{and}\quad
\kappa_\tau(h)=0\quad\text{for every }h\in\mathbb N\text{ with }r_\tau< h< r'_\tau.
```
Let $`e^{\mathrm{sch}}`$ be the [Schur determinant exponent](../definitions/grh_schur_det_exp.md): $`e^{\mathrm{sch}}_\tau=\kappa_\tau(r_\tau)`$ if $`r_\tau< r'_\tau`$, and $`e^{\mathrm{sch}}_\tau=0`$ otherwise.

For either row family $`m=n`$ or $`m=n'`$, let $`I_{m,\kappa}`$ be the set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md). An element of $`I_{m,\kappa}`$ chooses, at each $`\tau`$, a filling from the finite set selected by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md) with rows $`m_\tau`$, heights $`0\le h<|m_\tau|`$, and $`\kappa_\tau(h)`$ columns of height $`h`$. Write $`b_i^{R,m,\kappa}`$ for the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md) of a family $`i\in I_{m,\kappa}`$. It takes, for every column of height $`h`$ in each block, the determinant on the ordered rows specified by that column and the array columns $`0,\ldots,h-1`$, and multiplies these determinants over all columns and blocks. For an array $`u`$ with rows in $`\bigsqcup_{\tau\in\Phi}m_\tau`$ and columns in $`\mathbb N`$, let $`b^{m,\kappa}(u)=(b_i^{R,m,\kappa}(u))_{i\in I_{m,\kappa}}`$ be the [Weyl evaluation vector](../definitions/grh_weyl_eval.md).

For every family of matrices $`z_\tau\in R^{n'_\tau\times n_\tau}`$ and every array $`y\colon(\bigsqcup_{\tau\in\Phi}n_\tau)\times\mathbb N\to R`$, let $`Y_\tau`$ be the square matrix formed from the rows of block $`\tau`$ in a fixed enumeration of $`n_\tau`$ and the first $`r_\tau`$ columns of $`y`$. Define the array $`zy`$ by
```math
(zy)((\tau,b),c)=\sum_{a\in n_\tau}z_\tau(b,a)y((\tau,a),c)
\qquad(b\in n'_\tau,\ c\in\mathbb N).
```
Let $`S_\kappa(z)`$ be the [Schur matrix](../definitions/grh_schur_2.md), with rows indexed by $`I_{n',\kappa}`$ and columns indexed by $`I_{n,\kappa}`$. Its row at $`i`$ is the coefficient vector given by a chosen section of the linear-combination map on the polynomials $`b_j^{R,n,\kappa}\,\Delta_n^{e^{\mathrm{sch}}}`$ (a preimage when one exists, an arbitrary vector otherwise), applied to the [row substitution](../definitions/grh_row_subst.md) of $`b_i^{R,n',\kappa}`$ by $`z`$. Here $`\Delta_n^{e^{\mathrm{sch}}}`$ is the [product of powers of block determinants](../definitions/grh_det_pow_2.md). Then
```math
\left(\prod_{\tau\in\Phi}\det(Y_\tau)^{e^{\mathrm{sch}}_\tau}\right)
\bigl(S_\kappa(z)\,b^{n,\kappa}(y)\bigr)
=b^{n',\kappa}(zy),
```
where the matrix acts by matrix–vector multiplication and the determinant product acts by scalar multiplication.

## Proof

Since $`n'`$ fits $`n`$ for $`\kappa`$, the [Schur matrix expansion of a basis polynomial after row substitution](./grh_sum_schur_smul_nabla_basis.md) gives $`\sum_{j}S_\kappa(z)_{ij}\,b_j^{R,n,\kappa}\Delta_n^{e^{\mathrm{sch}}}=b_i^{R,n',\kappa}(zY)`$ for each $`i\in I_{n',\kappa}`$. Evaluating at $`y`$ turns the left side into $`\prod_{\tau}\det(Y_\tau)^{e^{\mathrm{sch}}_\tau}\bigl(S_\kappa(z)\,b^{n,\kappa}(y)\bigr)_i`$, and evaluation after row substitution turns the right side into $`b_i^{R,n',\kappa}(zy)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Hook.lean#L47-L50)

```lean
/-- If the sizes fit κ (`FitsRanks`), then ∏_τ det(y_τ)^{d_τ} · S_κ(z) ev_y = ev_{zy}, where ev
is the evaluation vector, y_τ the first |n_τ| columns of block τ, and d_τ is given by
`schurDetExp`. -/
lemma schur_mulVec_weylEval (h : FitsRanks n n' κ) z y :
  (detPow R n (schurDetExp n n' κ)).eval y • schur κ z *ᵥ weylEval n κ y = weylEval n' κ fun x ↦
  ∑ a, z _ x.1.2 a * y (⟨_, a⟩, x.2) := funext (by simpa [↓PolyRep.eval_rowSubst,
  mulVec_apply_eq_sum, mul_sum, mul_rotate'] using congr(eval y $(sum_schur_smul_nablaBasis h _ ·)))
```
