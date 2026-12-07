---
type: definition
title: "Formal degree of a doubled Harish–Chandra parameter"
status: draft
depends_on: [grh_ds_coeff, lib_unitary_group_volume, grh_hc_param_2, grh_haar_u, grh_cayley_density, grh_cayley_denom, grh_cayley_chart, grh_flensted_jensen, grh_lowest_k_type, grh_k_type_norm_sq, grh_weight_minors, grh_haar_k]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.formalDegree"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "118-118"
  statement_hash: "97b960cc19d2"
  proof_hash: "8e06bed2bcf3"
uses_definitions: [grh_u_sign]
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times=\{-1,1\}`$ be a sign vector, and let $`l\in\mathbb Z^n`$ be an arbitrary integer vector, a [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$, written $`l=2\lambda`$. Put $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$ over $`\mathbb C`$ and $`U(J)=\{g\in\mathrm{GL}_n(\mathbb C)\mid g^*Jg=J\}`$, where $`g^*`$ is the conjugate transpose. We write $`\deg_\lambda`$ for the formal degree, the real number

```math
\deg_\lambda=\left(\int_{U(J)}|\psi_\lambda(g)|^2\,d\mu_J(g)\right)^{-1}.
```

Here $`d\mu_J`$ is the [Cayley-chart measure](grh_haar_u.md), the measure with which $`U(J)`$ is regarded as a measure space. It is obtained by giving Lebesgue measure on the real $`n\times n`$ matrices the density $`\max\{0,D_J(y)/\mathrm{vol}U(|n|)\}`$, where $`D_J`$ is the [Cayley density](grh_cayley_density.md) and $`\mathrm{vol}U(|n|)`$ is the [volume of the compact unitary group](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md), pulling that measure back along the inclusion of the locus $`\det\bigl(I-\tfrac12J^{-1}\mathrm{sk}(y)\bigr)\ne0`$ where the [Cayley denominator](grh_cayley_denom.md) is invertible, and pushing it forward along the [Cayley chart](grh_cayley_chart.md) $`C_J`$ on that locus.

For $`g\in U(J)`$, let $`A`$ be the matrix with entries $`A_{ij}=g_{ij}`$ when $`\varepsilon_i=\varepsilon_j`$ and $`A_{ij}=0`$ otherwise. The [coefficient](grh_ds_coeff.md) is $`\psi_\lambda(g)=\mathrm{FJ}_\lambda(A,A^{-1}g)`$, where the inverse of a singular matrix is taken to be zero. To write the [normalized Flensted–Jensen integral](grh_flensted_jensen.md) $`\mathrm{FJ}_\lambda`$, let $`\Lambda`$ be the [lowest](grh_lowest_k_type.md) $`K`$-type of $`l`$, let $`\lambda+\rho`$ be the shifted parameter (rounded down), let $`\|m_\Lambda\|^2_{L^2(K_\varepsilon)}`$ be the [squared](grh_k_type_norm_sq.md) $`K`$-type norm of $`\Lambda`$, and let $`m_w(x)`$ be the [weight minors](grh_weight_minors.md) of $`x`$ with weight $`w`$. For complex $`n\times n`$ matrices $`x,z`$, it is

```math
\mathrm{FJ}_\lambda(x,z)=\frac{\displaystyle\int_{K_\varepsilon}\frac{m_\Lambda(xk)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}(k^*zk)}\,dk_\varepsilon(k)}{\|m_\Lambda\|^2_{L^2(K_\varepsilon)}},
```

where $`dk_\varepsilon`$ is the [normalized Haar measure](grh_haar_k.md) on the compact group $`K_\varepsilon`$ and $`k`$ is viewed as a matrix in the integrand. A nonintegrable integral, a division by zero, and the reciprocal of zero are all taken to be zero. In particular, the formal degree is zero if the outer integrand is nonintegrable or its integral is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L118-L118)

```lean
/-- The degree deg_λ: the inverse of the integral of |ψ_λ(g)|² over U(diag ε), for l = 2λ. -/
def HCParam.formalDegree := (∫ g : USign ε, ‖l.dsCoeff g‖ ^ 2)⁻¹
```
