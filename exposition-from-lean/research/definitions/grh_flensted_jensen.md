---
type: definition
title: "Normalized Flensted–Jensen integral"
status: draft
depends_on: [grh_hc_param_2, grh_weight_minors, grh_lowest_k_type, grh_haar_k, grh_k_type_norm_sq]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.flenstedJensen"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "106-108"
  statement_hash: "d68871dfcd14"
  proof_hash: "25b5adbc6d74"
uses_definitions: []
---

## Statement

Let $`I`$ be a finite index set and let $`\varepsilon:I\to\mathbb Z^\times=\{-1,1\}`$ be a choice of signs. Let $`l:I\to\mathbb Z`$ be an integer vector, a [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$, and write $`\lambda=l/2`$, so that $`l=2\lambda`$. For every pair of complex matrices $`g,z\in\mathbb C^{I\times I}`$, we define a complex number $`\mathrm{FJ}_\lambda(g,z)`$, the normalized Flensted–Jensen integral. Set $`D_\varepsilon=\mathrm{diag}(\varepsilon_i)`$ and

```math
K_\varepsilon=\{k\in\mathrm{GL}_I(\mathbb C):k^*D_\varepsilon k=D_\varepsilon,\ k^*k=1\},
```

where $`k^*`$ is conjugate transpose. Write $`dk_\varepsilon`$ for the [Haar measure](grh_haar_k.md) on $`K_\varepsilon`$, normalized to total mass one.

For a relation $`R`$ on $`I`$, let $`2\rho_R`$ be the integer vector

```math
2\rho_R(i)=\#\{j\in I:R(i,j),\ l_j< l_i\}-\#\{j\in I:R(i,j),\ l_i< l_j\}.
```

Let $`R_{\mathrm{all}}`$ hold for every pair and let $`R_\varepsilon(i,j)`$ mean $`\varepsilon_i=\varepsilon_j`$. Define the integer vectors $`\lambda+\rho`$, rounded down, and the [lowest](grh_lowest_k_type.md) $`K`$-type $`\Lambda`$ by

```math
(\lambda+\rho)_i=\left\lfloor\frac{l_i+2\rho_{R_{\mathrm{all}}}(i)}2\right\rfloor,
\qquad \Lambda_i=(\lambda+\rho)_i-2\rho_{R_\varepsilon}(i).
```

For any integer vector $`a:I\to\mathbb Z`$ and complex matrix $`A`$, write $`S_t=\{i\in I:a_i\ge t\}`$ and let $`m_a(A)`$ be the [weight minor](grh_weight_minors.md)

```math
m_a(A)=\prod_{t\in\mathbb Z}^{\mathrm{fin}}
\frac{\det A[S_t,S_t]}{\begin{cases}\det A,&t\le 0,\\1,&t>0.\end{cases}}
```

Here $`A[S_t,S_t]`$ is the principal submatrix, with determinant $`1`$ for the empty submatrix. The finite product multiplies the factors unequal to $`1`$ when there are finitely many such factors, and takes the value $`1`$ when there are infinitely many. In particular, it gives $`m_a(A)=1`$ for singular $`A`$, since every sufficiently small $`t\le 0`$ then contributes a factor $`0`$ under the convention $`x/0=0`$.

With the real normalization constant $`\|m_\Lambda\|^2_{L^2(K_\varepsilon)}=\int_{K_\varepsilon} |m_\Lambda(k)|^2\,dk_\varepsilon`$, the [squared](grh_k_type_norm_sq.md) $`K`$-type norm, we write

```math
\mathrm{FJ}_\lambda(g,z)=\frac{\displaystyle\int_{K_\varepsilon}
\frac{m_\Lambda(gk)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}(k^*zk)}\,dk_\varepsilon}{\|m_\Lambda\|^2_{L^2(K_\varepsilon)}}.
```

The vector $`-(\lambda+\rho)`$ is the pointwise negative of $`\lambda+\rho`$, the bar denotes complex conjugation, and $`\|m_\Lambda\|^2_{L^2(K_\varepsilon)}`$ is viewed as a complex scalar in the final quotient. Every complex quotient with denominator zero has value zero. Each integral has value zero if its integrand is nonintegrable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L106-L108)

```lean
/-- Flensted-Jensen's integral, normalised: c_Λ⁻¹ ∫_K m_Λ(gk) conj(m_Λ(k)) / m_{−μ}(k*zk) dk for
matrices g, z, with μ = λ + ρ, c_Λ = ∫_K |m_Λ|², l = 2λ. -/
def HCParam.flenstedJensen (l : HCParam ε) (g z : Matrix n n ℂ) :=
    (∫ k, weightMinors l.lowestKType (g * k) * conj (weightMinors l.lowestKType k) / weightMinors
  (-paramAddRho l) (k.1.1.1ᴴ * z * k) ∂haarK ε) / l.lowestKType.kTypeNormSq
```
