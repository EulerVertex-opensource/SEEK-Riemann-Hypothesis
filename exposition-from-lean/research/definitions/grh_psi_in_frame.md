---
type: definition
title: "Discrete-series coefficient in a sign frame"
status: draft
depends_on: [grh_hc_param_2, grh_ds_coeff, grh_frame_equiv_2, grh_sign_frame, grh_flensted_jensen, grh_lowest_k_type, grh_weight_minors, grh_haar_k, grh_k_type_norm_sq]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.psiInFrame"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "126-126"
  statement_hash: "173135802956"
  proof_hash: "dd3f3ee52d84"
uses_definitions: []
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times=\{1,-1\}`$, and let $`J`$ be a complex $`n\times n`$ matrix. A [sign frame](grh_sign_frame.md) for $`J`$ with signs $`\varepsilon`$ is an invertible complex matrix $`p`$ with $`p^*Jp=J_\varepsilon`$, where $`*`$ denotes conjugate transpose and $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ with the signs viewed as complex numbers. Fix such a frame. For a [Harish-Chandra parameter](grh_hc_param_2.md) $`l:n\to\mathbb Z`$, written $`l=2\lambda`$, and any $`g\in U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$, set $`h=p^{-1}gp`$. This is the image of $`g`$ under the [frame isomorphism](grh_frame_equiv_2.md) $`p^{-1}(\cdot)\,p\colon U(J)\to U(J_\varepsilon)`$. We write $`\psi_l^p`$ for the complex-valued coefficient

```math
\psi_l^p(g)=\psi_\lambda(h)=\mathrm{FJ}_\lambda(a,a^{-1}h),
```

where $`\psi_\lambda`$ is the [normalized Flensted–Jensen coefficient](grh_ds_coeff.md), $`\mathrm{FJ}_\lambda`$ is the [normalized Flensted–Jensen integral](grh_flensted_jensen.md), and $`a_{ij}=h_{ij}`$ if $`\varepsilon_i=\varepsilon_j`$ and $`a_{ij}=0`$ otherwise. The inverse of $`a`$ is the ordinary inverse when $`a`$ is invertible and the zero matrix when $`a`$ is singular.

In the normalized Flensted–Jensen formula below, $`\Lambda`$ denotes the [lowest](grh_lowest_k_type.md) $`K`$-type of $`l`$, $`m_\eta`$ denotes the [weight minor](grh_weight_minors.md) with parameter $`\eta`$, $`K_\varepsilon`$ is the maximal compact subgroup of $`U(J_\varepsilon)`$, and $`dk_\varepsilon`$ is its [Haar probability measure](grh_haar_k.md). The integration variable $`k`$ is viewed as a matrix in the integrand. For complex matrices $`x,z`$ the defining formula is

```math
\mathrm{FJ}_\lambda(x,z)=\frac{\displaystyle\int_{K_\varepsilon} \frac{m_\Lambda(xk)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}(k^*zk)}\,dk_\varepsilon(k)}{\|m_\Lambda\|^2_{L^2(K_\varepsilon)}}.
```

Here $`\lambda+\rho`$ is the rounded shift of $`l`$, and the normalizing denominator is the [squared](grh_k_type_norm_sq.md) $`K`$-type norm $`\|m_\Lambda\|^2_{L^2(K_\varepsilon)}`$. Both divisions are complex division, with division by zero giving zero. The integral of a non-integrable integrand is zero by convention.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L126-L126)

```lean
/-- The function g ↦ ψ_λ(p⁻¹gp) on U(J), for l = 2λ and a frame p with p*Jp = diag(ε). -/
def HCParam.psiInFrame (l : HCParam ε) (g : U J) := l.dsCoeff (frameEquiv g)
```
