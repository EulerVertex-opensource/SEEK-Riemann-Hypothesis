---
type: lemma
title: "The Flensted–Jensen coefficient is complex analytic at points of the unitary group"
status: draft
source:
  kind: note
depends_on: [grh_is_accretive_block_diag_part_inv_mul, grh_weight_minors_eq_det_zpow_mul_prod]
uses_definitions: [grh_hc_param_2, grh_ds_coeff, grh_haar_k, grh_lowest_k_type]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.analyticAt_dsCoeff"
  module: "Lib.DiscreteSeries.FlenstedJensen.FlenstedJensenInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/FlenstedJensenInvariance.lean"
  lines: "42-43"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be a sign vector, and let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$, with $`\lambda=l/2`$. For every $`g`$ in the indefinite unitary group $`U(J_\varepsilon)`$, the [Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) $`\psi_\lambda`$, viewed as a function on the ambient matrix space $`\mathrm{Mat}_{n\times n}(\mathbb C)`$, is complex analytic at the matrix underlying $`g`$.

## Proof

Fix $`g\in U(J_\varepsilon)`$. Write $`K=K_\varepsilon`$ with its [Haar probability measure](../definitions/grh_haar_k.md) $`dk`$, $`\Lambda`$ for the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$, $`\mu=-(\lambda+\rho)`$, $`c_\Lambda=\|m_\Lambda\|^2_{L^2(K)}`$, and, for a complex matrix $`x`$, $`a(x)=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(x)`$ for its block-diagonal part and $`z(x)=a(x)^{-1}x`$. The map $`a`$ is complex linear.

**Holomorphy of $`z`$ near $`g`$.** By the [accretivity](grh_is_accretive_block_diag_part_inv_mul.md) of $`a(g)^{-1}g`$, $`\det a(g)\neq0`$ and $`z(g)`$ is accretive. Since $`x\mapsto\det a(x)`$ is a polynomial, $`\det a(x)\neq0`$ on an open neighbourhood $`U_0`$ of $`g`$; on $`U_0`$ the inverse $`a(x)^{-1}`$ is given by Cramer's rule, so $`z`$ is holomorphic on $`U_0`$.

**Weight minors on invertible matrices.** For an integer weight $`w`$ choose integers $`p\le w_i\le q`$ for all $`i`$. By the [product formula for weight minors](grh_weight_minors_eq_det_zpow_mul_prod.md), on the open set $`\{y:\det y\neq0\}`$

```math
m_w(y)=(\det y)^{p}\prod_{p< t\le q}\Delta_{S_t}(y),
```

so $`m_w`$ is holomorphic there, and it is nonzero at $`y`$ as soon as $`\det y`$ and the principal minors $`\Delta_{S_t}(y)`$ are nonzero. Put $`P_w(y)=\det y\cdot\prod_{p< t\le q}\Delta_{S_t}(y)`$, a polynomial.

**The denominator does not vanish.** Let $`y`$ be accretive, i.e. $`y+y^*`$ is positive definite. For $`k\in K`$, which is unitary, $`k^*yk+(k^*yk)^*=k^*(y+y^*)k`$ is positive definite, so $`k^*yk`$ is accretive. Every principal submatrix $`y_{S}`$ of an accretive matrix is accretive (for $`v\in\mathbb C^{S}`$ extended by zero to $`\tilde v`$, $`v^*(y_S+y_S^*)v=\tilde v^*(y+y^*)\tilde v`$), and an accretive matrix is invertible (if $`yv=0`$ then $`v^*(y+y^*)v=2\mathrm{Re}(v^*yv)=0`$, so $`v=0`$). Hence $`P_\mu(k^*z(g)k)\neq0`$ for every $`k\in K`$. The function $`(x,k)\mapsto P_\mu(k^*z(x)k)`$ is continuous on $`U_0\times K`$ and nonzero on $`\{g\}\times K`$; since $`K`$ is compact, there is an open neighbourhood $`U_1\subseteq U_0`$ of $`g`$ with $`P_\mu(k^*z(x)k)\neq0`$ for all $`x\in U_1`$, $`k\in K`$. In particular $`m_\mu(k^*z(x)k)\neq0`$ there.

**The integrand.** For $`x\in U_1`$ and $`k\in K`$ put

```math
F(x,k)=\frac{m_\Lambda(a(x)k)\,\overline{m_\Lambda(k)}}{m_\mu\bigl(k^*z(x)k\bigr)}.
```

Since $`\det(a(x)k)=\det a(x)\det k\neq0`$, the numerator is holomorphic in $`x`$, and by the previous step so is the reciprocal of the denominator. Explicitly, $`F`$ is a polynomial in the entries of $`x`$, $`k`$ and $`\bar k`$ divided by a product of powers of $`\det a(x)`$, $`\det k`$ and $`P_\mu(k^*z(x)k)`$ with exponents independent of $`k`$; so $`F`$ is jointly continuous on $`U_1\times K`$ and holomorphic in $`x`$ for each fixed $`k`$. As $`K`$ is compact and $`dk`$ is finite, the parametric integral

```math
x\longmapsto\int_K F(x,k)\,dk
```

is holomorphic on $`U_1`$ (it is continuous, and holomorphic in each matrix entry separately by differentiation under the integral sign, the derivative being continuous on a compact neighbourhood times $`K`$).

**Conclusion.** For $`x\in U_1`$, the matrix $`a(x)`$ is invertible, so the zero-inverse convention plays no role, and the integrand defining $`\psi_\lambda(x)`$ in the [definition of the coefficient](../definitions/grh_ds_coeff.md) is the continuous, hence integrable, function $`F(x,\cdot)`$. Thus $`\psi_\lambda(x)=c_\Lambda^{-1}\int_KF(x,k)\,dk`$ on $`U_1`$, with $`c_\Lambda^{-1}=0`$ if $`c_\Lambda=0`$. Multiplication by a constant preserves holomorphy, so $`\psi_\lambda`$ is holomorphic, that is complex analytic, on the neighbourhood $`U_1`$ of the matrix underlying $`g`$.

## Formalization

```lean
lemma HCParam.analyticAt_dsCoeff : AnalyticAt ℂ l.dsCoeff g :=
```
