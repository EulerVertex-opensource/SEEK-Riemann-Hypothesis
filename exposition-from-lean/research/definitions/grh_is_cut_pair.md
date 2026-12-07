---
type: definition
title: "Full and cut Bessel functions with a controlled majorant"
status: draft
depends_on: [grh_side_2, grh_is_bessel_function, grh_bessel_quot_measure, grh_in_cut, grh_shape_r, grh_bessel_u, grh_fi_level, grh_orbit_measure, grh_bessel_haar, grh_bessel_size, grh_simple_root_sum, grh_embed_h]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCutPair"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "85-96"
  statement_hash: "f21b565436f3"
  proof_hash: "f5ff973466dc"
uses_definitions: []
---

## Statement

Let $`\mathfrak s`$ be a shape with $`\varrho\in\mathbb N`$ hyperbolic planes, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Put $`n=\varrho+1`$ and let $`r=2\varrho+|\kappa|+1`$ be the [rank](grh_shape_r.md). Let $`G_1`$ be the complex unitary group of the form with these hyperbolic planes, Gram matrix $`I_\kappa`$ on $`X_0`$, and Gram entry $`-1`$ on the line spanned by $`z`$. Write $`\mathsf U`$ for the [Bessel unipotent subgroup](grh_bessel_u.md) of $`G_1`$, consisting of block upper triangular matrices with identity diagonal blocks for the ordering by [level](grh_fi_level.md) $`\mathrm{lev}`$. Let $`d\dot g_{\mathfrak s}`$ be the [Bessel quotient measure](grh_bessel_quot_measure.md), the measure on $`G_1`$ obtained by weighting its Haar measure by the cutoff selected in the [orbit measure](grh_orbit_measure.md) for the left action of $`\mathsf U`$ equipped with the [measure](grh_bessel_haar.md) $`du_{\mathfrak s}`$.

Let $`I`$ be a finite index set, $`b\in\mathbb R`$, $`f\in\mathbb N`$, and $`\pi\colon U(I_\kappa)\to U(\mathbb C^I)`$ a group homomorphism, where $`U(I_\kappa)`$ is the unitary group for the identity Gram matrix on $`X_0`$. Let $`W=(W_t)_{t\in\{\mathrm{full},\mathrm{cut}\}}`$ be a pair of continuous maps from $`G_1`$ to the Euclidean space $`\mathbb C^I`$, indexed by the [sides](grh_side_2.md). Define the cut region by

```math
C_b=\{y\in G_1:\lVert y\rVert_{\mathsf S}\le b^{6n+2}\},\qquad
\lVert y\rVert_{\mathsf S}=\inf_{s\in\mathsf S}\bigl(\|sy\|_{\mathrm{op}}+1\bigr),
```

where $`\mathsf S`$ is the Bessel subgroup and $`\lVert y\rVert_{\mathsf S}`$ is the [Bessel size](grh_bessel_size.md); thus $`y\in C_b`$ exactly when $`y`$ [lies in the cut](grh_in_cut.md) for $`b`$. Write $`\|v\|_e`$ for the Euclidean norm viewed in $`[0,\infty]`$, and write $`\max(x,0)`$ viewed in $`[0,\infty]`$ for the truncation of a real number $`x`$. All displayed integrals of nonnegative functions are extended nonnegative Lebesgue integrals. The real inverse is extended by $`0^{-1}=0`$, and multiplication in $`[0,\infty]`$ uses $`0\cdot\infty=\infty\cdot0=0`$.

We say that $`(W_{\mathrm{full}},W_{\mathrm{cut}})`$ is a cut pair for $`(b,f,\pi)`$ if the following conditions hold.

1. For each $`t\in\{\mathrm{full},\mathrm{cut}\}`$, $`W_t`$ is a [Bessel function](grh_is_bessel_function.md) for $`\pi`$: it is strongly measurable and there is a real constant $`M_t`$ such that $`\|W_t(y)\|\le M_t`$ for every $`y\in G_1`$. For every $`u\in\mathsf U`$ and every $`y\in G_1`$, it satisfies

   $`\displaystyle W_t(uy)=\exp\bigl(\sigma_{T_1}(u)-\overline{\sigma_{T_1}(u)}\bigr)W_t(y),`$

   where $`\sigma_{T_1}(u)`$ is the [sum of the entries immediately above the diagonal](grh_simple_root_sum.md) in the submatrix on the ordered frame $`(e_1,\ldots,e_\varrho,z)`$, and $`T_1=\mathrm{diag}(I_\kappa,-1)`$ is the middle Gram matrix. For every $`h\in U(I_\kappa)`$ and every $`y\in G_1`$, it also satisfies

   $`\displaystyle W_t(\iota_{\mathfrak s,1}(h)y)=\pi(h)W_t(y).`$

   Here the [embedding](grh_embed_h.md) $`\iota_{\mathfrak s,1}(h)`$ acts as $`h`$ on $`X_0`$ and as the identity on the other basis vectors, and $`\pi(h)`$ acts by its complex-linear map on $`\mathbb C^I`$.
2. $`W_{\mathrm{full}}`$ is Bochner integrable with respect to $`d\dot g_{\mathfrak s}`$.
3. The full function satisfies

   $`\displaystyle \int_{G_1}\|W_{\mathrm{full}}(y)\|_e^2\,d\dot g_{\mathfrak s}(y)=|I|.`$

4. The cut function satisfies

   $`\displaystyle \int_{G_1}\|W_{\mathrm{cut}}(y)\|_e^2\,d\dot g_{\mathfrak s}(y)\le |I|.`$

5. For every $`y\in G_1`$, if $`W_{\mathrm{cut}}(y)\ne 0`$, then $`y\in C_b`$.
6. The difference satisfies

   $`\displaystyle \int_{G_1}\|W_{\mathrm{cut}}(y)-W_{\mathrm{full}}(y)\|_e^2\,d\dot g_{\mathfrak s}(y) \le \bigl[\max((b^{-1})^{5r^2},0)\bigr]^2|I|.`$

7. There exist a measurable function $`A\colon G_1\to[0,\infty]`$ and a measure $`m`$ on $`G_1`$ with all of the following properties. For every $`u\in\mathsf U`$ and every $`y\in G_1`$, $`A(uy)=A(y)`$. For every $`t\in\{\mathrm{full},\mathrm{cut}\}`$ and every $`y\in G_1`$,

   $`\displaystyle \begin{cases} 1,& W_{\mathrm{full}}(y)=W_{\mathrm{cut}}(y),\\ \max(b^{3r^3 f},0),& W_{\mathrm{full}}(y)\ne W_{\mathrm{cut}}(y) \end{cases} \ \cdot\|W_t(y)\|_e\le A(y).`$

   For every $`y\in G_1`$,

   $`\displaystyle A(y)\le m\bigl(\{g\in G_1:yg\in C_b\}\bigr).`$

   The measure $`m`$ is finite and satisfies

   $`\displaystyle m(G_1)\int_{G_1}A(y)\,d\dot g_{\mathfrak s}(y)\le\max(b^{2r^3},0)\,|I|.`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L85-L96)

```lean
/-- Continuous Bessel functions, full and cut: squared L² norms |I| and ≤ |I|, the full one
integrable, the cut supported in `InCut`, L²-close, with a controlled 𝖴-invariant
majorant. -/
structure IsCutPair rep (W : Side → C(𝔰.G₁, EuclideanSpace ℂ I)) where
  isBesselFunction t : IsBesselFunction rep (W t)
  integrable : Integrable (W .full) besselQuotMeasure
  lintegral_sq_full_eq : ∫⁻ y, ‖W .full y‖ₑ ^ 2 ∂besselQuotMeasure = card I
  lintegral_sq_cut_le : ∫⁻ y, ‖W .cut y‖ₑ ^ 2 ∂besselQuotMeasure ≤ card I
  inCut_of_ne_zero y : W .cut y ≠ 0 → InCut y b
  lintegral_sq_sub_le : ∫⁻ y, ‖W .cut y - W .full y‖ₑ ^ 2 ∂besselQuotMeasure ≤
    .ofReal (b⁻¹ ^ (5 * 𝔰.r ^ 2)) ^ 2 * card I
  exists_majorant : ∃ A, ∃ m : Measure _, Measurable A ∧ besselU.FixesLeft A ∧ (∀ t y,
    ite (W .full y = W .cut y) 1
    (.ofReal (b ^ (3 * 𝔰.r ^ 3 * f))) * ‖W t y‖ₑ ≤ A y) ∧ (∀ y, A y ≤ m {g | InCut (y * g) b}) ∧
    IsFiniteMeasure m ∧ m univ * ∫⁻ y, A y ∂besselQuotMeasure ≤ .ofReal (b ^ (2 * 𝔰.r ^ 3)) * card I
```
