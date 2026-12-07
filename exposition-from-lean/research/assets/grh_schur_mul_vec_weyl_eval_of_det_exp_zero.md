---
type: lemma
title: "Schur matrix action on Weyl evaluations when the determinant exponents vanish"
status: draft
source:
  kind: note
depends_on: [grh_schur_mul_vec_weyl_eval]
uses_definitions: [grh_fits_ranks, grh_schur_det_exp, grh_schur_2, grh_weyl_eval, grh_weyl_index_fam, grh_nabla_basis, grh_det_pow_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schur_mulVec_weylEval_of_detExp_zero"
  module: "Lib.GLn.SchurModule.Hook"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Hook.lean"
  lines: "52-54"
  statement_hash: "493dd72b3d31"
  proof_hash: "161908e32461"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`n_\tau`$ and $`n'_\tau`$ be finite row sets for each $`\tau\in\Phi`$. Let $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$. Write $`r_\tau=|n_\tau|`$ and $`r'_\tau=|n'_\tau|`$. Assume that for every $`\tau`$, $`r_\tau\le r'_\tau`$ and $`\kappa(\tau,h)=0`$ for every $`h\in\mathbb N`$ with $`r_\tau< h< r'_\tau`$. Assume also that the [Schur determinant exponent](../definitions/grh_schur_det_exp.md) $`e^{\mathrm{sch}}\colon\Phi\to\mathbb N`$ is identically zero, where $`e^{\mathrm{sch}}_\tau=\kappa(\tau,r_\tau)`$ if $`r_\tau< r'_\tau`$ and $`e^{\mathrm{sch}}_\tau=0`$ otherwise.

For a row family $`m=n`$ or $`m=n'`$, the Weyl index set $`I_{m,\kappa}`$ consists of the [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md), choosing, for each $`\tau`$, a filling from the project's chosen standard tableau set for rows $`m_\tau`$, heights $`h<|m_\tau|`$, and multiplicities $`\kappa(\tau,h)`$. For $`i\in I_{m,\kappa}`$, let $`b_i^{R,m,\kappa}`$ be the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md) over all blocks and tableau columns. A height-$`h`$ column supplies the ordered row tuple of a minor in the first $`h`$ array columns. Write $`b^{m,\kappa}(u)=(b_i^{R,m,\kappa}(u))_{i\in I_{m,\kappa}}`$ for the [Weyl evaluation vector](../definitions/grh_weyl_eval.md). Let $`S_\kappa(z)`$ be the [Schur matrix](../definitions/grh_schur_2.md), with rows indexed by $`I_{n',\kappa}`$ and columns by $`I_{n,\kappa}`$. Its row at $`i\in I_{n',\kappa}`$ is the coefficient vector given by a chosen section of the linear-combination map with polynomial family $`(b_j^{R,n,\kappa}\,\Delta_n^{e^{\mathrm{sch}}})_{j\in I_{n,\kappa}}`$ (a preimage when one exists, an arbitrary vector otherwise), applied to the row substitution of $`b_i^{R,n',\kappa}`$ along $`z`$. Here $`\Delta_n^{e^{\mathrm{sch}}}`$ is the [product of powers of block determinants](../definitions/grh_det_pow_2.md).

For every family of matrices $`z_\tau\in R^{n'_\tau\times n_\tau}`$ and every array $`y\colon(\bigsqcup_{\tau\in\Phi}n_\tau)\times\mathbb N\to R`$, define $`y'\colon(\bigsqcup_{\tau\in\Phi}n'_\tau)\times\mathbb N\to R`$ by
```math
y'((\tau,b),q)=\sum_{a\in n_\tau}z_\tau(b,a)\,y((\tau,a),q)
\qquad(\tau\in\Phi,\ b\in n'_\tau,\ q\in\mathbb N).
```
Then, with ordinary matrix–vector multiplication,
```math
S_\kappa(z)\,b^{n,\kappa}(y)=b^{n',\kappa}(y').
```

## Proof

The [Schur matrix action on Weyl evaluation vectors with a determinant factor](./grh_schur_mul_vec_weyl_eval.md) gives $`S_\kappa(z)\,b^{n,\kappa}(y)=b^{n',\kappa}(y')`$ up to a scalar factor, a product of block determinants of $`y`$ raised to the exponents $`e^{\mathrm{sch}}_\tau`$; this factor is $`1`$ because all the exponents vanish.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Hook.lean#L52-L54)

```lean
lemma schur_mulVec_weylEval_of_detExp_zero (h : FitsRanks n n' κ) (d :
  schurDetExp n n' κ = 0) z (y : _ → R) : schur κ z *ᵥ weylEval n κ y = weylEval n'
  κ fun x ↦ ∑ a, z _ x.1.2 a * y (⟨_, a⟩, x.2) := by simp [← schur_mulVec_weylEval, *]
```
