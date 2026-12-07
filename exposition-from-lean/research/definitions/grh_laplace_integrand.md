---
type: definition
title: "Two-factor Laplace integrand for discrete-series coefficients"
status: draft
depends_on: [grh_ds_coeff, grh_flensted_jensen, grh_lowest_k_type, grh_weight_minors, grh_k_type_norm_sq, grh_haar_k]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.laplaceIntegrand"
  module: "New.DiscreteSeries.TwoFactorSetup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/TwoFactorSetup.lean"
  lines: "37-37"
  statement_hash: "67053f879e00"
  proof_hash: "00950be59848"
uses_definitions: []
---

## Statement

Let $`n`$ and $`m`$ be finite index sets, and let $`S`$ be a group. Take a sign vector $`\varepsilon:n\to\{\pm1\}`$ and an integer vector $`l:n\to\mathbb Z`$ attached to it, then a sign vector $`\eta:m\to\{\pm1\}`$ and an integer vector $`k:m\to\mathbb Z`$ attached to it. The vectors $`l`$ and $`k`$ are the doubled Harish–Chandra parameters. Let $`j:S\to U_\varepsilon\times U_\eta`$ be a group homomorphism and let $`\varphi:S\to\mathbb C`$ be any function. For a sign vector $`\sigma`$ on an index set $`I`$, set $`D_\sigma=\mathrm{diag}(\sigma_i)_{i\in I}`$, with entries viewed in $`\mathbb C`$. The group $`U_\sigma`$ consists of the invertible complex $`I\times I`$ matrices $`h`$ satisfying $`h^*D_\sigma h=D_\sigma`$, where $`h^*`$ denotes conjugate transpose.

For an integer vector $`p=2\lambda`$ attached to $`\sigma`$ and a complex $`I\times I`$ matrix $`h`$, let $`A_\sigma(h)`$ keep the entries $`h_{ab}`$ for which $`\sigma_a=\sigma_b`$ and set all other entries to zero. Write $`\psi_\lambda(h)=\mathrm{FJ}_\lambda(A_\sigma(h),A_\sigma(h)^{-1}h)`$ for the [normalized Flensted–Jensen coefficient](grh_ds_coeff.md), where $`\mathrm{FJ}_\lambda`$ is the [normalized Flensted–Jensen integral](grh_flensted_jensen.md). In the formula below, $`\Lambda`$ is the [lowest](grh_lowest_k_type.md) $`K`$-type of $`p`$, $`\lambda+\rho`$ is the shifted parameter of $`p`$, $`m_\nu`$ is the [weight minor](grh_weight_minors.md) for weight $`\nu`$, and $`\|m_\Lambda\|^2_{L^2(K_\sigma)}`$ is the [squared](grh_k_type_norm_sq.md) $`K`$-type norm. Write $`K_\sigma`$ for the compact group of integration, with [normalized Haar measure](grh_haar_k.md) $`dk_\sigma`$, and use $`q`$ also for the matrix underlying an element of that group. Then

```math
\mathrm{FJ}_\lambda(a,z)=\frac{1}{\|m_\Lambda\|^2_{L^2(K_\sigma)}}\int_{K_\sigma}\frac{m_{\Lambda}(aq)\,\overline{m_{\Lambda}(q)}}{m_{-(\lambda+\rho)}(q^*zq)}\,dk_\sigma(q).
```

The matrix inverse is the total matrix inverse, which assigns the zero matrix to a singular matrix. Complex division by zero is zero, and the integral is zero for a nonintegrable integrand.

We write $`\Theta_{j,\varphi}:S\to\mathbb C`$ for the Laplace integrand, defined for each $`s\in S`$ by writing $`j(s)=(g,g')`$, viewing both components as matrices, and setting

```math
\Theta_{j,\varphi}(s)=\psi_{l/2}(g)\,\overline{\psi_{k/2}(g')}\,\exp(-\varphi(s)).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/TwoFactorSetup.lean#L37-L37)

```lean
/-- For parameters l = 2λ, k = 2λ', j(s) = (g, g') and any function φ on S, the function θ(s) =
ψ_λ(g) conj(ψ_λ'(g')) e^{−φ(s)}. -/
def HCParam.laplaceIntegrand s := l.dsCoeff (j s).1 * conj (k.dsCoeff (j s).2) * cexp (-φ s)
```
