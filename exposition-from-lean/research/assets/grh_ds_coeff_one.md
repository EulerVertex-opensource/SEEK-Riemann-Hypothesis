---
type: lemma
title: "The Flensted–Jensen coefficient takes the value one at the identity"
status: draft
source:
  kind: note
depends_on: [grh_k_type_norm_sq_pos]
uses_definitions: [grh_hc_param_2, grh_ds_coeff, grh_flensted_jensen, grh_haar_k, grh_k_type_norm_sq, grh_weight_minors, grh_lowest_k_type]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "dsCoeff_one"
  module: "Lib.DiscreteSeries.FlenstedJensen.PsiBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/PsiBasic.lean"
  lines: "21-22"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times=\{1,-1\}`$, and let $`l\colon n\to\mathbb Z`$ be any [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$; write $`\lambda=l/2`$. Let $`\psi_\lambda`$ be the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) of $`l`$, a function on complex $`n\times n`$ matrices. Then, for the identity matrix $`I`$,

```math
\psi_\lambda(I)=1.
```

## Proof

Notation is as in the [definition of the coefficient](../definitions/grh_ds_coeff.md). $`K_\varepsilon=\{k\in\mathrm{GL}_n(\mathbb C): k^*D_\varepsilon k=D_\varepsilon,\ k^*k=I\}`$ carries its [Haar probability measure](../definitions/grh_haar_k.md) $`dk_\varepsilon`$. $`\Lambda`$ is the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type weight of $`l`$, and $`\lambda+\rho`$ is the integer vector from the definition. By definition,

```math
\psi_\lambda(I)=\frac{\displaystyle\int_{K_\varepsilon}\frac{m_\Lambda(ak)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}\bigl(k^*(a^{-1}I)k\bigr)}\,dk_\varepsilon}{\|m_\Lambda\|^2_{L^2(K_\varepsilon)}},
```

where $`a`$ is the block-diagonal part of $`I`$.

**Claim 1.** $`a=I`$, and therefore $`a^{-1}I=I`$.

*Proof.* We have $`a_{ij}=I_{ij}`$ when $`\varepsilon_i=\varepsilon_j`$ and $`a_{ij}=0`$ otherwise. If $`\varepsilon_i\ne\varepsilon_j`$ then $`i\ne j`$, so $`I_{ij}=0`$ already. Hence $`a_{ij}=I_{ij}`$ for all $`i,j`$, that is, $`a=I`$. The matrix $`I`$ is invertible with inverse $`I`$, so $`a^{-1}I=I`$. $`\square`$

**Claim 2.** For every integer weight $`w\colon n\to\mathbb Z`$ we have $`m_w(I)=1`$, where $`m_w`$ is the [weight minor](../definitions/grh_weight_minors.md).

*Proof.* Every principal submatrix $`I_{S_t,S_t}`$ is an identity matrix, so its determinant is $`1`$. This includes the empty submatrix, whose determinant is $`1`$ by convention. Also $`\det I=1`$. So every factor $`\det(I_{S_t,S_t})/\delta_t`$ equals $`1/1=1`$, whether $`\delta_t=\det I`$ (for $`t\le0`$) or $`\delta_t=1`$ (for $`t>0`$). The set of factors different from $`1`$ is empty, hence finite, and the finite product over it is the empty product $`1`$. $`\square`$

**Claim 3.** For every $`k\in K_\varepsilon`$ the integrand equals $`|m_\Lambda(k)|^2`$, viewed as a complex number.

*Proof.* By Claim 1 the integrand is $`m_\Lambda(Ik)\,\overline{m_\Lambda(k)}/m_{-(\lambda+\rho)}(k^*Ik)`$. We have $`Ik=k`$, and $`k^*Ik=k^*k=I`$ because $`k\in K_\varepsilon`$. By Claim 2 with $`w=-(\lambda+\rho)`$, the denominator is $`m_{-(\lambda+\rho)}(I)=1`$. The integrand is therefore $`m_\Lambda(k)\overline{m_\Lambda(k)}=|m_\Lambda(k)|^2`$. $`\square`$

**Claim 4.** The numerator equals the real number $`N:=\|m_\Lambda\|^2_{L^2(K_\varepsilon)}=\int_{K_\varepsilon}|m_\Lambda(k)|^2\,dk_\varepsilon`$, viewed in $`\mathbb C`$.

*Proof.* By Claim 3 the numerator is $`\int_{K_\varepsilon}\iota(f(k))\,dk_\varepsilon`$, where $`f(k)=|m_\Lambda(k)|^2`$ and $`\iota\colon\mathbb R\to\mathbb C`$ is the inclusion. Suppose first that $`f`$ is integrable. Then $`\iota`$ is a continuous $`\mathbb R`$-linear map, so it commutes with the Bochner integral and $`\int\iota\circ f=\iota(\int f)=\iota(N)`$. Suppose instead that $`f`$ is not integrable. Since $`|\iota(x)|=|x|`$, the function $`\iota\circ f`$ is not integrable either, so both integrals are $`0`$ under the totalized convention, and again $`\int\iota\circ f=0=\iota(N)`$. In fact $`f`$ is integrable here, since it is continuous on the compact group $`K_\varepsilon`$, but the argument does not need this. $`\square`$

**Conclusion.** By Claims 1 to 4, $`\psi_\lambda(I)=N/N`$ in $`\mathbb C`$. [Strict positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm, applied to the integer weight $`w=\Lambda`$ (it requires no hypothesis on the weight), gives $`N>0`$. In particular $`N\ne0`$ in $`\mathbb C`$, so $`N/N=1`$. Hence $`\psi_\lambda(I)=1`$. $`\blacksquare`$

## Formalization

```lean
/-- The function ψ_λ takes the value 1 at the identity matrix. -/
@[simp] lemma dsCoeff_one : l.dsCoeff 1 = 1 := by simp [RCLike.mul_conj, field]; norm_cast
```
