---
type: definition
title: "Discrete-series kernel for a sign unitary group"
status: draft
depends_on: [grh_formal_degree, grh_ds_coeff, grh_hc_param_2, grh_k_type_norm_sq, grh_hc_param_has_gap, grh_lowest_k_type, grh_flensted_jensen, grh_haar_u, grh_weight_minors, grh_haar_k]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.dsKernel"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "122-124"
  statement_hash: "f4641493a2c5"
  proof_hash: "475a360c21b0"
uses_definitions: [grh_u_sign]
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon\colon I\to\mathbb Z^\times=\{\pm1\}`$, and let $`l\colon I\to\mathbb Z`$ be a [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$. Write $`\lambda=l/2`$, put $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$ as a complex matrix, and set $`U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$, where $`g^*`$ is the conjugate transpose. Let $`d\mu_J`$ be the [Cayley-chart measure](grh_haar_u.md) on $`U(J)`$. We write $`e_\lambda\colon U(J)\to\mathbb C`$ for the discrete-series kernel, given by

```math
e_\lambda(g)=\deg_\lambda\,\overline{\psi_\lambda(g)},\qquad
\deg_\lambda=\left(\int_{U(J)}|\psi_\lambda(h)|^2\,d\mu_J(h)\right)^{-1},
```

where $`\deg_\lambda`$ is the [formal degree](grh_formal_degree.md). The real scalar $`\deg_\lambda`$ is viewed as complex in the product. To define the [coefficient](grh_ds_coeff.md) $`\psi_\lambda`$ on any complex $`I\times I`$ matrix $`x`$, let $`\mathrm{pr}_{\mathfrak k_{\mathbb C}}(x)`$, the block-diagonal part of $`x`$, have entry $`x_{ij}`$ when $`\varepsilon_i=\varepsilon_j`$ and entry $`0`$ otherwise. Then

```math
\psi_\lambda(x)=\mathrm{FJ}_\lambda\bigl(\mathrm{pr}_{\mathfrak k_{\mathbb C}}(x),\mathrm{pr}_{\mathfrak k_{\mathbb C}}(x)^{-1}x\bigr),
```

where $`\mathrm{FJ}_\lambda`$ is the [normalized Flensted–Jensen integral](grh_flensted_jensen.md). Write $`\Lambda`$ for the [lowest](grh_lowest_k_type.md) $`K`$-type of $`l`$, $`\lambda+\rho`$ for the shifted parameter (rounded down), $`\|m_\Lambda\|^2_{L^2(K_\varepsilon)}`$ for the [squared](grh_k_type_norm_sq.md) $`K`$-type norm of $`\Lambda`$, and $`m_w(x)`$ for the [weight minors](grh_weight_minors.md) of $`x`$ with weight $`w`$. Write $`dk_\varepsilon`$ for the [normalized Haar measure](grh_haar_k.md) on the compact group $`K_\varepsilon`$. For complex $`I\times I`$ matrices $`a,z`$, the defining formula is

```math
\mathrm{FJ}_\lambda(a,z)=\frac{1}{\|m_\Lambda\|^2_{L^2(K_\varepsilon)}}\int_{K_\varepsilon}
\frac{m_{\Lambda}(ak)\,\overline{m_{\Lambda}(k)}}{m_{-(\lambda+\rho)}(k^*zk)}\,dk_\varepsilon(k).
```

Group elements inside matrix expressions are identified with their underlying matrices. The inverse of a singular matrix is taken to be the zero matrix. Scalar inversion and division are totalized by $`0^{-1}=0`$ and $`u/0=0`$, and the integrals take value $`0`$ for nonintegrable integrands.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L122-L124)

```lean
/-- The function e_λ on U(diag ε) given by e_λ(g) = deg_λ times the complex conjugate of ψ_λ(g),
for l = 2λ. -/
def HCParam.dsKernel (g : USign ε) := l.formalDegree * conj (l.dsCoeff g)
```
