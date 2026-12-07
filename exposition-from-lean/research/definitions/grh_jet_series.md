---
type: definition
title: "Scaled formal theta Taylor series"
status: draft
depends_on: [grh_u1d4ae, grh_space_theta, grh_integrated, grh_poly_vector, grh_weil_data, grh_std_form_2, grh_raw_theta, grh_adelic_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.jetSeries"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "32-34"
  statement_hash: "6be15f803def"
  proof_hash: "d5a0b6802b37"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{1,-1\}`$, and let $`V`$ be a space over $`E`$ with index set $`n`$ and signs $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$, $`x^*`$ is the conjugate transpose, and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at the infinite places and the identity at the finite places. Write $`\mathcal S(V)`$ for the [adelic Heisenberg vacuum model](grh_u1d4ae.md) and $`\theta_V`$ for the bounded [theta functional](grh_space_theta.md), defined as the [raw theta functional](grh_raw_theta.md) $`\theta^{\mathrm{raw}}_V`$ composed with the Heisenberg operator $`\varrho_V(0)`$.

Put $`\Lambda=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. For any $`a\in\mathbb C`$, we write $`T_{V,a}`$ for the scaled formal theta Taylor series: it is the complex-linear map $`T_{V,a}\colon\mathcal S(V)\to\mathbb C[[z_\lambda\mid \lambda\in\Lambda]]`$ given by the following coefficient formula for every $`f\in\mathcal S(V)`$ and every finitely supported multi-index $`\alpha\colon\Lambda\to\mathbb N`$.

```math
[z^\alpha]T_{V,a}(f)=\frac{a^{|\alpha|}}{\alpha!}\,\theta_V\bigl(I_V(v_\alpha)f\bigr).
```

Here $`z^\alpha=\prod_{\lambda\in\mathrm{supp}\alpha}z_\lambda^{\alpha_\lambda}`$, $`|\alpha|=\sum_{\lambda\in\mathrm{supp}\alpha}\alpha_\lambda`$, and $`\alpha!=\prod_{\lambda\in\mathrm{supp}\alpha}(\alpha_\lambda!)`$, with the factorials viewed in $`\mathbb C`$. The Fock vector $`v_\alpha`$ is the image of the monomial $`z^\alpha`$ with coefficient $`1`$ under the [polynomial vector map](grh_poly_vector.md) $`v`$ for the signs $`\varepsilon_{(w,k)}=s(k)`$. Explicitly, $`v_\alpha(y)=\zeta(y)^\alpha\exp(-\sum_{\lambda\in\Lambda}|y_\lambda|^2/2)`$, where $`\zeta_\lambda(y)=\overline{y_\lambda}`$ for $`\varepsilon_\lambda=1`$ and $`\zeta_\lambda(y)=y_\lambda`$ for $`\varepsilon_\lambda=-1`$.

The operator $`I_V`$ in the coefficient formula is the [integrated Heisenberg action](grh_integrated.md)

```math
I_V(v_\alpha)f=\int_{\mathbb C^\Lambda}v_\alpha(y)\,\varrho_V(\Sigma_s(y,0))f\,d\mu(y),
```

where $`\Sigma_s(y,0)`$ is the image of $`(y,0)`$ under the [orthogonal-sum coordinates](grh_adelic_sum.md) $`\Sigma_s`$, and $`\mu`$ is Lebesgue measure on $`\mathbb C^\Lambda`$ divided by $`\pi^{|\Lambda|}`$. Each coefficient is complex-linear in $`f`$, and the coefficients specify a formal power series. For $`\alpha=0`$ the scalar factor is $`1`$, including when $`a=0`$. At $`a=0`$ every positive-degree coefficient vanishes.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L32-L34)

```lean
/-- The scaled Taylor series T_a f: its coefficient at z^α is a^{|α|}/α! times the theta
functional of v_α ⊗ f, v_α the Fock vector of the monomial z^α. -/
@[simps! -isSimp apply] def Space.jetSeries (a : ℂ) :
  𝒮 V →ₗ[ℂ] MvPowerSeries (InfinitePlace E × n) ℂ := .pi fun α ↦ (a ^ α.degree / α.prod fun _ ↦
  (↑·!)) • (V.θ ∘L V.integrated (polyVector _ (monomial α 1))).1
```
