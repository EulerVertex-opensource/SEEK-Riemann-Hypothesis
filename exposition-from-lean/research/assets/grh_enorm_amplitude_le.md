---
type: lemma
title: "The extended norm of the Bessel amplitude is bounded by its absolute integral"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_amplitude, grh_amplitude_abs, grh_shape_2, grh_filling_2, grh_filling_g_2, grh_filling_classes, grh_haar_u, grh_rat_to_inf, grh_class_cutoff, grh_bessel_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.enorm_amplitude_le"
  module: "New.Filling.LatticeChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LatticeChart.lean"
  lines: "24-25"
  statement_hash: "6f7d791a0c86"
  proof_hash: "4ce037e108d3"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md) with $`\rho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak s`$, with level $`N`$. Fix a side $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$. For every $`\gamma\in G_S(E)`$ and every $`c,c'\in \mathcal C_S`$,

```math
\bigl\|A_{S,\sigma}(c,c',\gamma)\bigr\|_{\mathrm e}
\le A^{\mathrm{abs}}_{S,\sigma}(c,c',\gamma).
```

Here $`A_{S,\sigma}`$ is the [Bessel amplitude](../definitions/grh_amplitude.md), $`A^{\mathrm{abs}}_{S,\sigma}`$ is the [absolute Bessel amplitude](../definitions/grh_amplitude_abs.md), and $`G_S(E)`$ is the [unitary group](../definitions/grh_filling_g_2.md) over $`E`$ of the form with $`\rho`$ hyperbolic planes and middle block $`\mathrm{diag}(I_\kappa,-N)`$. The [class set](../definitions/grh_filling_classes.md) is $`\mathcal C_S=\Gamma_f\backslash G_f/K_c`$, where $`G_f`$ is the finite adelic unitary group of the identity form on $`\kappa`$, $`\Gamma_f`$ is the image of the rational unitary group of that form, and $`K_c`$ is the column level of $`S`$. Both sides of the inequality lie in $`[0,\infty]`$, and $`\|\cdot\|_{\mathrm e}`$ denotes the Euclidean norm viewed in that space.

## Proof

Write $`G_\infty=\prod_{v\mid\infty}G_1`$ and let $`\mu`$ be its product measure, with each factor carrying the [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_{J_1}`$ for the Gram matrix $`J_1`$ with $`\rho`$ hyperbolic planes and middle block $`\mathrm{diag}(I_\kappa,-1)`$. Put $`g_\gamma=\gamma_\infty`$, the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) of $`\gamma`$, and let $`\beta_c`$ be the [archimedean class cutoff](../definitions/grh_class_cutoff.md) of $`c`$. For $`y\in G_\infty`$, set

```math
a(y)=\beta_c(y)\,\beta_{c'}(g_\gamma^{-1}y),\qquad K(y)=\mathcal K_{S,\sigma}(\gamma,y).
```

Here $`\mathcal K_{S,\sigma}`$ is the [Bessel kernel](../definitions/grh_bessel_kernel.md). The weight $`a(y)`$ lies in $`[0,\infty]`$; write $`a_{\mathbb R}(y)`$ for the underlying real number, with the convention $`a_{\mathbb R}(y)=0`$ when $`a(y)=\infty`$. The kernel $`K(y)`$ lies in the complex Euclidean space indexed by pairs of tuples of local Bessel coordinates, viewed as a real normed space for scalar multiplication by $`a_{\mathbb R}(y)`$. By the two amplitude definitions,

```math
A_{S,\sigma}(c,c',\gamma)=\int_{G_\infty}a_{\mathbb R}(y)K(y)\,d\mu(y),\qquad
A^{\mathrm{abs}}_{S,\sigma}(c,c',\gamma)=\int_{G_\infty}^{-}a(y)\|K(y)\|_{\mathrm e}\,d\mu(y).
```

The first integral is the Bochner integral, with the convention that it is zero when the integrand is nonintegrable. The second is the extended nonnegative integral. Set $`F(y)=a_{\mathbb R}(y)K(y)`$. We claim that $`\bigl\|\int_{G_\infty}F(y)\,d\mu(y)\bigr\|_{\mathrm e}\le\int_{G_\infty}^{-}\|F(y)\|_{\mathrm e}\,d\mu(y)`$. In the nonintegrable case this holds immediately because the left side is zero. When $`F`$ is Bochner integrable, its norm $`\|F\|`$ is almost everywhere measurable and integrable, and the Bochner norm inequality bounds $`\bigl\|\int_{G_\infty}F(y)\,d\mu(y)\bigr\|`$ by the usual integral of $`\|F\|`$. Choose a nonnegative measurable function $`h`$ equal to $`\|F\|`$ almost everywhere, and set $`h`$ to zero on a measurable null set containing all points where $`h\ne\|F\|`$. Then $`h\le\|F\|`$ pointwise, and the usual integral of $`h`$ equals the usual integral of $`\|F\|`$. Since $`h`$ is measurable, its lower Lebesgue integral equals its usual integral, and by monotonicity of the lower integral it is at most $`\int_{G_\infty}^{-}\|F(y)\|_{\mathrm e}\,d\mu(y)`$.

For each $`y`$, the extended norm bound for scalar multiplication by a real conversion gives

```math
\|a_{\mathbb R}(y)K(y)\|_{\mathrm e}\le a(y)\|K(y)\|_{\mathrm e}.
```

For finite $`a(y)`$ this is equality by homogeneity of the norm and the identification of finite extended nonnegative reals with nonnegative reals. For $`a(y)=\infty`$, $`a_{\mathbb R}(y)=0`$, so the left side is zero and the right side is nonnegative, including when $`K(y)=0`$. Monotonicity of the extended nonnegative integral now bounds the intermediate integral by $`A^{\mathrm{abs}}_{S,\sigma}(c,c',\gamma)`$, proving the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LatticeChart.lean#L24-L25)

```lean
lemma enorm_amplitude_le c c' : ‖S.amplitude c c' γ‖ₑ ≤ S.amplitudeAbs c c' γ := by grw [amplitude,
  MeasureTheory.enorm_integral_le_lintegral_enorm, enorm_toReal_smul_le, amplitudeAbs]
```
