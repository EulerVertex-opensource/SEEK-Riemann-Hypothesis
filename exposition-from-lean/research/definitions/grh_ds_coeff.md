---
type: definition
title: "Normalized Flensted–Jensen coefficient of a complex matrix"
status: draft
depends_on: [grh_hc_param_2, grh_flensted_jensen, grh_haar_k, grh_weight_minors]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.dsCoeff"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "112-113"
  statement_hash: "6871428184b0"
  proof_hash: "2a8a9b6b01c6"
uses_definitions: []
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon\colon I\to\mathbb Z^\times=\{-1,1\}`$, and let $`l\colon I\to\mathbb Z`$ be an integer vector, a [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$; write $`\lambda=l/2`$. For any $`g\in\mathrm{Mat}_{I\times I}(\mathbb C)`$, let $`a=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)`$ be its block-diagonal part, given by

```math
a_{ij}=\begin{cases}g_{ij}&\text{if }\varepsilon_i=\varepsilon_j,\\0&\text{otherwise.}\end{cases}
```

We write $`\psi_\lambda(g)=\mathrm{FJ}_\lambda(a,a^{-1}g)`$ for the coefficient, where $`\mathrm{FJ}_\lambda`$ is the [normalized Flensted–Jensen integral](grh_flensted_jensen.md). Explicitly, put $`D_\varepsilon=\mathrm{diag}(\varepsilon)`$ and let $`dk_\varepsilon`$ be the [Haar probability measure](grh_haar_k.md) on $`K_\varepsilon=\{k\in\mathrm{GL}_I(\mathbb C)\mid k^*D_\varepsilon k=D_\varepsilon,\ k^*k=1\}`$, where $`k^*`$ denotes conjugate transpose. Let $`R_{ij}`$ mean $`\varepsilon_i=\varepsilon_j`$ and let $`\top`$ denote the relation that holds for every pair. In terms of the integer vectors $`2\rho_r`$ for a relation $`r`$, the weights used in the integral are

```math
(\lambda+\rho)_i=\left\lfloor\frac{l_i+2\rho_\top(i)}{2}\right\rfloor,\qquad
\Lambda_i=(\lambda+\rho)_i-2\rho_R(i).
```

For an integer weight $`w\colon I\to\mathbb Z`$, set $`S_t=\{i\in I\mid w_i\ge t\}`$ and define the [weight minor](grh_weight_minors.md)

```math
m_w(x)=\prod_{t\in\mathbb Z}^{\mathrm f}\frac{\det(x_{S_t,S_t})}{\begin{cases}\det x& t\le 0,\\1& t>0.\end{cases}}
```

The empty principal minor is $`1`$. The finite product multiplies the factors that differ from $`1`$ when there are finitely many such factors and is $`1`$ otherwise. With $`\|m_\Lambda\|^2_{L^2(K_\varepsilon)}=\int_{K_\varepsilon} |m_\Lambda(k)|^2\,dk_\varepsilon`$, the defining formula is

```math
\psi_\lambda(g)=\frac{\displaystyle\int_{K_\varepsilon}\frac{m_\Lambda(ak)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}\bigl(k^*(a^{-1}g)k\bigr)}\,dk_\varepsilon}{\|m_\Lambda\|^2_{L^2(K_\varepsilon)}}.
```

The matrix inverse is the ordinary inverse for invertible $`a`$ and the zero matrix for singular $`a`$. Complex division by zero gives zero, including in the outer division where $`\|m_\Lambda\|^2_{L^2(K_\varepsilon)}`$ is viewed as a complex number. Each Bochner integral has value zero if its integrand is nonintegrable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L112-L113)

```lean
/-- The function ψ_λ on matrices: the normalised Flensted-Jensen integral `HCParam.flenstedJensen`
at (a, a⁻¹g), with a the block diagonal part of g for the signs ε. -/
def HCParam.dsCoeff (l : HCParam ε) (g : Matrix n n ℂ) :=
  l.flenstedJensen (blockDiagPart ε g) ((blockDiagPart ε g)⁻¹ * g)
```
