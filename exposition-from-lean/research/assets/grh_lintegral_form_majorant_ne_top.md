---
type: lemma
title: "Finiteness of the complex-level form majorant for a cut Bessel function"
status: draft
source:
  kind: note
depends_on: [grh_exists_gauge_is_head, grh_form_const_mul_lintegral_le, grh_is_cut_complex_level, grh_haar_ratio_spec, grh_mem_unitri_group_of_mem_bessel_u]
uses_definitions: [lib_unitary_group_volume, grh_head_density, grh_form_const, grh_is_cut_pair, grh_group_measure, grh_stack_measure, grh_form_majorant, grh_pivot_modulus, grh_weyl_elem, grh_is_head, grh_is_bessel, grh_bessel_quot_measure, grh_band_const, grh_haar_ratio, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCutBessel.lintegral_formMajorant_ne_top"
  module: "New.RealPlace.ComplexShells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexShells.lean"
  lines: "106-110"
  statement_hash: "0d296932bf66"
  proof_hash: "b7cf9c729175"
---

## Statement

Let $`j,s\in\mathbb N`$, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`I`$ be a finite index set. Put $`k=|\kappa|`$, $`r=2\varrho+k+1`$, and $`N=\varrho+1`$. Let $`G_1`$ be the complex unitary group of the Hermitian form with $`\varrho`$ hyperbolic planes, the identity form on $`X_0=\mathbb C^\kappa`$, and Gram entry $`-1`$ on the remaining line. Let $`F\colon G_1\to\mathbb C^I`$ be continuous, with the Euclidean norm on $`\mathbb C^I`$. Let $`p,q\colon\mathbb N\to\mathbb C^\times`$, let $`\rho,b\in\mathbb R`$, let $`\mathrm{rep}\colon U(\kappa)\to U(I)`$ be a monoid homomorphism between the unitary groups of the identity forms, let $`F_0\colon G_1\to\mathbb C^I`$ be continuous, and let $`n\in\mathbb N`$.

Assume that $`h_F`$ witnesses that $`F`$ is a cut Bessel function for $`(\mathrm{rep},\rho,s,b,F_0,n)`$. This means that the family with full member $`F_0`$ and cut member $`F`$ is a [cut pair](../definitions/grh_is_cut_pair.md) for $`(b,n,\mathrm{rep})`$, and that the following size conditions hold:

```math
\rho=b^{6N+2},\qquad 8r\le\rho,\qquad k=s+3N+2,\qquad 10^9N^3< s,\qquad N^7\le k,\qquad 10^8\le\varrho,\qquad 2\le b.
```

Assume $`j\le\varrho`$ and that $`I`$ is nonempty. Let $`L_{\mathbb C}`$ be the complex level attached to these size conditions, and equip $`G_1`$ with its [group measure](../definitions/grh_group_measure.md) $`\mathsf M=\mathsf m_{0,\varrho+2}`$, the [stack measure](../definitions/grh_stack_measure.md). Then the extended nonnegative integral of the [form majorant](../definitions/grh_form_majorant.md) $`\mathcal Q^+_j`$ of $`L_{\mathbb C}`$, with both function arguments equal to $`F`$, is finite:

```math
\int_{G_1}^{-}\mathcal Q^+_j(p,q,F,F;x)\,d\mathsf M(x)<\infty.
```

Explicitly, writing $`\lvert K\rvert_j(u,v)`$ for the [pivot modulus](../definitions/grh_pivot_modulus.md) of $`L_{\mathbb C}`$, $`w_p`$ and $`w_q`$ for the [Weyl elements](../definitions/grh_weyl_elem.md) of length $`j`$ attached to $`p`$ and $`q`$, and $`K_d(u,v)=\langle F(u),F(dv)\rangle_{\mathbb C}`$ with the inner product conjugate-linear in the first argument, the integrand is

```math
\mathcal Q^+_j(p,q,F,F;x)
=\int_{G_1}^{-}\lvert K_1\rvert_j(g,gx)\,\lvert K_{w_q^{-1}w_p}\rvert_j(w_p^{-1}g,w_p^{-1}gx)\,d\mathsf m_j(g).
```

## Proof

Write $`f(x)=\mathcal Q^+_j(p,q,F,F;x)`$ and $`J=\int_{G_1}^{-} f\,d\mathsf M`$. Apply [the common complex gauge for two heads](grh_exists_gauge_is_head.md) with exponent parameter $`K=0`$. It gives a real $`Y\ge\rho`$ for which both $`p`$ and $`q`$ are [heads](../definitions/grh_is_head.md) of length $`j`$ for the size underlying the complex gauge $`\mathsf G_Y`$ with parameter $`Y`$. Thus each inverse partial product of either sequence, including the empty product and all products of length at most $`j`$, lies in the size-one set of that gauge.

Apply [the normalized integral bound for the cut Bessel form](grh_form_const_mul_lintegral_le.md) with $`W=F`$, $`\varepsilon=1`$, $`t=1`$, and the function $`f`$ just defined. By [the cut property at the complex level](grh_is_cut_complex_level.md), $`F`$ is cut for $`L_{\mathbb C}`$. Its Bessel part gives the required condition that $`F`$ is a [Bessel function of frequency](../definitions/grh_is_bessel.md) $`1`$, since the unit of the complex level is $`1`$. For every $`y\in G_1`$ with $`F(y)\ne0`$, the cut condition gives $`u\in\mathsf U`$, the Bessel unipotent subgroup of $`G_1`$, with $`uy`$ in the complex-level box. By [the inclusion of the Bessel unipotent subgroup in every](grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_l`$, applied to this $`u`$ and $`l=j`$, we have $`u\in Q_j`$. Thus the same $`uy`$ lies in the intersection of $`Q_jy`$ with the box, proving nearness at $`j`$. The cut member of the pair has the bound

```math
\int_{G_1}^{-}\|F(y)\|^2\,d\dot g_{\mathfrak s}(y)\le |I|,
```

where $`d\dot g_{\mathfrak s}`$ is the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md). This is part of the cut-pair condition and is the required squared-norm estimate at $`\varepsilon=1`$. The condition $`0\le\varepsilon`$ holds, $`1\le t`$ holds with equality, and the pointwise majorant bound holds with equality by the definition of $`f`$. The additional squared pointwise estimate is conditional on $`1< t`$, so its premise is false at $`t=1`$.

The resulting bound in $`[0,\infty]`$ is

```math
|c_{\mathrm{cut}}|\,\kappa_j\,J\le\max\!\left(\Theta_{\mathfrak s}\,Y^{10^9N^4}\rho^{24k},0\right),
```

where $`c_{\mathrm{cut}}`$ is the [normalization constant](../definitions/grh_form_const.md) of the cut Bessel pair, its absolute value is viewed in $`[0,\infty]`$, $`\kappa_j`$ is the [head density](../definitions/grh_head_density.md) of $`p`$ and $`q`$, $`\Theta_{\mathfrak s}`$ is the [band constant](../definitions/grh_band_const.md), and the right-hand side is a finite element of $`[0,\infty]`$. In particular the right-hand side is finite.

To see that the coefficient of $`J`$ is strictly positive, let $`\lambda_{\mathrm{Haar}}`$ be the [Haar ratio](../definitions/grh_haar_ratio.md) of the complex level. By [the Haar normalization of the complex level](grh_haar_ratio_spec.md), $`0<\lambda_{\mathrm{Haar}}<\infty`$, so its real value $`\lambda_{\mathbb R}`$ is positive by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), since the ratio is finite. The definition of $`c_{\mathrm{cut}}`$ gives

```math
c_{\mathrm{cut}}=\frac{\mathrm{vol}U(k)/\mathrm{vol}U(r)}{(\lambda_{\mathbb R}|I|)^2}>0,
```

using that the [volumes of the compact unitary groups](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md) are positive and $`|I|>0`$. Also, by definition, $`\kappa_j`$ is the product over $`0\le a< j`$ of $`(\mathrm{mod}_{\mathbb C}(p_aq_a)^{1/2})^{k+1+2(\varrho-(a+1))}`$. Here $`a+1\le\varrho`$, so the natural-number subtraction has its ordinary value. At the complex place $`\mathrm{mod}_{\mathbb C}(z)=|z|^2`$, and each $`p_aq_a`$ is nonzero. Each factor is therefore positive and finite, and the empty product at $`j=0`$ is $`1`$. Thus $`|c_{\mathrm{cut}}|\kappa_j>0`$. If $`J=\infty`$, the left-hand side of the bound is $`\infty`$, contradicting its finite right-hand side. Hence $`J<\infty`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexShells.lean#L106-L110)

```lean
/-- If F satisfies `IsCutBessel`, j ≤ ϱ and p, q are sequences in ℂ^×, the majorant 𝓘_j⁺
(`Level.formMajorant`, both functions equal to F) has finite integral over G₁ for the measure 𝖬
of the level. -/
lemma lintegral_formMajorant_ne_top [Nonempty I] : ∫⁻ x, hF.complexLevel.formMajorant j p q F F x
  ∂hF.complexLevel.groupMeasure ≠ ∞ := (hF.exists_gauge_isHead j p q 0).elim fun _ ⟨_, a, b, _⟩ z ↦
  (z ▸ hF.formConst_mul_lintegral_le hj hF.isCut_complexLevel.1 (by simp [hF.lintegral_sq_cut_le])
  zero_le_one a b hF.isCut_complexLevel.isNear_of_ne_zero le_rfl le_rfl (by simp)).not_gt
  (by simp [headDensity, formConst, prod_eq_zero_iff, toReal_ne_zero, ne_of_gt, haarRatio_spec])
```
