---
type: lemma
title: "The polynomial of a Schur-transformed vector is a row substitution"
status: draft
source:
  kind: note
depends_on: [grh_ext_weyl_eval, grh_schur_mul_vec_weyl_eval, grh_to_poly_weyl_eval]
uses_definitions: [grh_to_poly, grh_schur_2, grh_fits_ranks, grh_row_subst, grh_det_pow_2, grh_schur_det_exp, grh_weyl_kernel, grh_weyl_eval]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "toPoly_schur"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "120-129"
---

## Statement

Let $`R`$ be an integral domain of characteristic zero, let $`\Phi`$ be a finite set, let $`n_\tau`$ and $`n'_\tau`$ be finite sets for $`\tau\in\Phi`$, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. Assume that $`n'`$ [fits](../definitions/grh_fits_ranks.md) $`n`$ for $`\kappa`$: $`|n_\tau|\le|n'_\tau|`$ and $`\kappa_\tau(h)=0`$ for $`|n_\tau|< h<|n'_\tau|`$. Let $`z=(z_\tau)_\tau`$ with $`z_\tau\in R^{n'_\tau\times n_\tau}`$, and let $`\xi`$ be a vector of Weyl coordinates for $`(n,\kappa)`$. Write $`\mathrm{poly}_\kappa`$ for the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md) (for the families $`n`$ and $`n'`$ respectively), $`S_\kappa(z)`$ for the [Schur matrix](../definitions/grh_schur_2.md) of $`z`$, $`\Delta_n^{e}`$ for the [product of powers of block determinants](../definitions/grh_det_pow_2.md), and $`e^{\mathrm{sch}}`$ for the [Schur determinant exponent](../definitions/grh_schur_det_exp.md) of $`(n,n',\kappa)`$. Then
```math
\mathrm{poly}_\kappa\bigl(S_\kappa(z)\,\xi\bigr)=\bigl(\mathrm{poly}_\kappa(\xi)\cdot\Delta_n^{e^{\mathrm{sch}}}\bigr)(z^{\mathsf T}Y),
```
where $`f\mapsto f(z^{\mathsf T}Y)`$ is the [row substitution](../definitions/grh_row_subst.md) by the transposed matrices $`z_\tau^{\mathsf T}`$, from the polynomial ring on the family $`n`$ to the polynomial ring on the family $`n'`$.

## Proof

Write $`e=e^{\mathrm{sch}}`$, $`r_\tau=|n_\tau|`$, $`r'_\tau=|n'_\tau|`$, and $`K_y=f^+_\kappa(y^{\mathsf T}X)`$ for the [Weyl kernel](../definitions/grh_weyl_kernel.md) at an array $`y`$ (for either row family).

**Claim (kernels).** For both row families $`m\in\{n,n'\}`$ and every array $`y\colon(\bigsqcup_{\tau\in\Phi}m_\tau)\times\mathbb N\to R`$, write $`b^{m,\kappa}(y)`$ for its [Weyl evaluation vector](../definitions/grh_weyl_eval.md). Then $`\mathrm{poly}_\kappa(b^{m,\kappa}(y))=K_y`$.

*Proof of the claim.* Since $`R`$ is an integral domain (hence a commutative ring), $`\Phi`$ is finite, and each row set $`m_\tau`$ is finite, this identity follows directly from [the Gram polynomial of a Weyl evaluation vector is the Weyl kernel](grh_to_poly_weyl_eval.md).

**Reduction.** Both sides are $`R`$-linear in $`\xi`$. The left side composes matrix multiplication with the coordinate-to-polynomial map. The right side composes that polynomial map for $`n`$ with multiplication by a fixed polynomial and row substitution, an $`R`$-algebra homomorphism. The common target is the polynomial ring for $`n'`$, which is free over $`R`$ with the monomials as a basis. Because $`R`$ has characteristic zero it is infinite. By [Weyl evaluations with nonzero determinant product determine linear maps](grh_ext_weyl_eval.md), with entry set $`R`$ and exponent family $`e`$, it suffices to treat $`\xi=b^{n,\kappa}(y)`$ for arrays $`y`$ with $`c=\Delta_n^e(y)\ne0`$. The polynomial ring over the domain $`R`$ is torsion-free, so it suffices to prove the identity after multiplication by $`c`$.

**The computation.** Since $`n'`$ fits $`n`$ for $`\kappa`$ over the commutative ring $`R`$, [the Schur matrix action on Weyl evaluation vectors](grh_schur_mul_vec_weyl_eval.md) gives $`c\,S_\kappa(z)b^{n,\kappa}(y)=b^{n',\kappa}(zy)`$, so by the claim the left side times $`c`$ is $`K_{zy}`$. Put $`W=z^{\mathsf T}Y`$, that is, $`W_{(\tau,a),j}=\sum_{b\in n'_\tau}z_\tau(b,a)Y_{(\tau,b),j}`$, where $`Y`$ are the variables on the family $`n'`$. Then

```math
\sum_{b\in n'_\tau}(zy)((\tau,b),i)\,Y_{(\tau,b),j}=\sum_{a\in n_\tau}y((\tau,a),i)\,W_{(\tau,a),j},
```

so $`K_{zy}=\prod_\tau\prod_{h< r'_\tau}\det\bigl((y_\tau^{\mathsf T}W_\tau)_{< h}\bigr)^{\kappa_\tau(h)}`$, with $`(\cdot)_{< h}`$ the leading $`h\times h`$ block. Because $`n'`$ fits $`n`$, the factors with $`r_\tau< h< r'_\tau`$ are trivial. The factors with $`h< r_\tau`$ form $`K_y(W)`$. If $`r_\tau=r'_\tau`$, there is no factor at height $`r_\tau`$ and $`e_\tau=0`$. If $`r_\tau< r'_\tau`$, the factor with $`h=r_\tau`$ has exponent $`\kappa_\tau(r_\tau)=e_\tau`$. Let $`A_\tau`$ and $`B_\tau`$ be the square matrices formed from the first $`r_\tau`$ columns of $`y_\tau`$ and $`W_\tau`$, respectively, using the row enumeration in $`\Delta_n^e`$ for both. Then $`(y_\tau^{\mathsf T}W_\tau)_{< r_\tau}=A_\tau^{\mathsf T}B_\tau`$. By multiplicativity and invariance under transpose, its determinant is $`\det(A_\tau)\det(B_\tau)`$. Write $`\Delta_n(y)_\tau=\det(A_\tau)`$ and $`\Delta_n(W)_\tau=\det(B_\tau)`$ for these block determinants. Therefore

```math
K_{zy}=K_y(W)\prod_\tau\bigl(\Delta_n(y)_\tau\,\Delta_n(W)_\tau\bigr)^{e_\tau}=c\,\bigl(K_y\,\Delta_n^{e}\bigr)(z^{\mathsf T}Y).
```

By the claim, $`K_y=\mathrm{poly}_\kappa(b^{n,\kappa}(y))`$, so the right side is $`c`$ times $`\bigl(\mathrm{poly}_\kappa(\xi)\Delta_n^e\bigr)(z^{\mathsf T}Y)`$ at $`\xi=b^{n,\kappa}(y)`$, which completes the proof.

## Formalization

```lean
@[simp] lemma toPoly_schur z ξ : toPoly n' κ (schur κ z *ᵥ ξ) = rowSubst (fun τ ↦ (z τ)ᵀ) (toPoly n
  κ ξ * detPow R n (schurDetExp n n' κ)) :=
```
