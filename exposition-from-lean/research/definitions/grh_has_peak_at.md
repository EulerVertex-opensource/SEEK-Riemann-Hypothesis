---
type: definition
title: "Bessel function with a peak at a specified point"
status: draft
depends_on: [grh_hc_param_2, grh_is_bessel_function, grh_formal_degree, grh_psi_in_frame, grh_bessel_graph_measure, grh_frame_equiv_2, grh_shape_r, grh_ds_coeff, grh_bessel_u, grh_bessel_haar, grh_haar_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasPeakAt"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "98-103"
  statement_hash: "0c40c03fb733"
  proof_hash: "31d7ebcf1989"
uses_definitions: []
---

## Statement

Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`B=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ be the basis index set and let $`r=|B|`$ be the [rank of the whole space](grh_shape_r.md). Let $`J_1`$ be the Gram matrix of the form with $`\varrho`$ hyperbolic planes, identity on $`X_0`$ indexed by $`\kappa`$, and entry $`-1`$ at $`z`$. Write $`G_1=U(J_1)`$ and $`H=U(1_\kappa)`$. Fix signs $`\varepsilon:B\to\{1,-1\}`$ and a unitary frame matrix $`p`$ satisfying $`p^*J_1p=\mathrm{diag}(\varepsilon)`$. The [frame isomorphism](grh_frame_equiv_2.md) is $`g\mapsto p^{-1}gp`$ from $`G_1`$ to $`U(\mathrm{diag}(\varepsilon))`$.

Let $`I`$ be a finite index set, $`l:B\to\mathbb Z`$ a doubled [Harish–Chandra parameter](grh_hc_param_2.md), written $`l=2\lambda`$, $`\rho:H\to U(1_I)`$ a monoid homomorphism, $`W:G_1\to\mathbb C^I`$ a function with Euclidean target, $`x\in G_1`$, and $`P\in\mathbb R`$. Write $`\psi_\lambda`$ for the [normalized Flensted–Jensen coefficient](grh_ds_coeff.md). Set $`\psi_l^p(g)=\psi_\lambda(p^{-1}gp)`$, the [coefficient in the frame](grh_psi_in_frame.md) $`p`$, and let $`\deg_\lambda`$ be the [formal degree](grh_formal_degree.md), the reciprocal of the integral of $`|\psi_\lambda(g)|^2`$ over $`U(\mathrm{diag}(\varepsilon))`$ with its prescribed measure. Write $`\mathsf U`$ for the [Bessel unipotent subgroup](grh_bessel_u.md) of $`G_1`$, and $`\iota:H\to G_1`$ for the embedding acting by $`h`$ on $`X_0`$ and by the identity on the other basis vectors. The Bessel graph is $`\mathrm{Gr}_{\mathfrak s}=\{(g,h)\in G_1\times H:\iota(h)^{-1}g\in\mathsf U\}`$. Its [measure](grh_bessel_graph_measure.md) $`\nu_{\mathfrak s}`$ is the pushforward of the product of the [measure](grh_bessel_haar.md) $`du_{\mathfrak s}`$ on $`\mathsf U`$ and the compact dual measure on $`H`$ under $`(u,h)\mapsto(\iota(h)u,h)`$. For $`s=(g,h)\in \mathrm{Gr}_{\mathfrak s}`$, put $`g_s=g`$.

We say that $`W`$ has a peak at $`x`$ with constant $`P`$ if the following conditions hold.

1. $`W`$ is a [Bessel function](grh_is_bessel_function.md) for $`\rho`$. It is strongly measurable, and there exists $`C\in\mathbb R`$ such that $`\|W(y)\|\le C`$ for every $`y\in G_1`$. For every $`n\in\mathsf U`$ and every $`y\in G_1`$, one has $`W(ny)=\exp(\sigma(n)-\overline{\sigma(n)})W(y)`$, where $`\sigma(n)`$ is the sum of the entries just above the diagonal in the block on the ordered frame indices $`e_1,\ldots,e_\varrho,z`$. For every $`h\in H`$ and every $`y\in G_1`$, one has $`W(\iota(h)y)=\rho(h)W(y)`$, with $`\rho(h)`$ acting by matrix multiplication on $`\mathbb C^I`$.
2. The convolution of $`W`$ with $`\deg_\lambda\psi_l^p`$ equals $`W`$ as a function, with $`\deg_\lambda`$ regarded as a complex scalar. Thus for every $`y\in G_1`$,

   $`\displaystyle \int_{G_1} \deg_\lambda\,\psi_l^p(a^{-1})\,W(ya)\,d\mu_{J_1}(a)=W(y),`$

   where $`d\mu_{J_1}`$ is the prescribed [Cayley-chart measure](grh_haar_u.md) on $`G_1`$.
3. $`W(x)\ne 0`$.
4. For every $`y\in G_1`$,

   $`\displaystyle \|W(y)\|_{\mathrm e}\le\int_{\mathrm{Gr}_{\mathfrak s}}^{\!-}\|\psi_l^p(x^{-1}(g_s y))\|_{\mathrm e}\,d\nu_{\mathfrak s}(s).`$

5. For every $`y\in G_1`$,

   $`\displaystyle \int_{\mathrm{Gr}_{\mathfrak s}}^{\!-}\max\!\left[\left(\frac{2}{\|p^{-1}x^{-1}(g_s y)p\|_{\mathrm{op},2}}\right)^{8r^2+1},0\right]d\nu_{\mathfrak s}(s) \le \max(P,0)\,\|W(x)\|_{\mathrm e}.`$

Here $`\|\cdot\|_{\mathrm e}`$ is the extended nonnegative norm, using the Euclidean norm for $`W`$ and the complex modulus for $`\psi_l^p`$. The two graph integrals are extended nonnegative Lebesgue integrals. The denominator in condition 5 is the Euclidean $`\ell^2`$ operator norm of the underlying complex matrix of the framed group element. The quotient and its power are evaluated in $`\mathbb R`$ before taking $`\max(t,0)`$, viewed in $`[0,\infty]`$. The scalar and vector integrals defining $`\deg_\lambda`$ and the convolution are Bochner integrals, with value zero for a nonintegrable integrand. Real inversion and division use $`0^{-1}=0`$ and $`a/0=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L98-L103)

```lean
/-- W is a Bessel function for rep with W∗(deg_λ ψ) = W, W(x) ≠ 0, and for all y: ‖W(y)‖ ≤ ∫_S
|ψ(x⁻¹sy)| dν, ∫_S (2/‖p⁻¹x⁻¹syp‖)^{8r²+1} dν ≤ P‖W(x)‖, ψ = `HCParam.psiInFrame`,
ν = `Shape.besselGraphMeasure`. -/
structure HasPeakAt {I} [Fintype I] (l : HCParam ε) rep W x P extends IsBesselFunction (I :=
  I) rep W where
  (convolve_eq : convolve W (l.formalDegree * l.psiInFrame ·) = W) (apply_ne_zero : W x ≠ 0)
  enorm_le y : ‖W y‖ₑ ≤ ∫⁻ s, ‖l.psiInFrame (x⁻¹ * (s.1.1 * y))‖ₑ ∂𝔰.besselGraphMeasure
  lintegral_le y : ∫⁻ s, .ofReal ((2 / ‖(frameEquiv (x⁻¹ * (s.1.1 * y))).1.1‖) ^
    (8 * 𝔰.r ^ 2 + 1)) ∂𝔰.besselGraphMeasure ≤ .ofReal P * ‖W x‖ₑ
```
