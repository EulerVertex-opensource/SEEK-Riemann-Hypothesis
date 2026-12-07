---
type: definition
title: "Box product of adelic Weil model spaces"
status: draft
depends_on: [grh_weil_data, grh_u1d4ae, grh_space_2, grh_std_add_char, grh_vacuum_measure, grh_adelic_sum, grh_real_measure, grh_lattice_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.boxProd"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "77-80"
  statement_hash: "665085670fff"
  proof_hash: "32e628cc55c7"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`n,n_2,n_1`$ be finite index sets with sign functions $`s,s_2,s_1`$, respectively, valued in $`\mathbb Z^\times=\{1,-1\}`$. Fix a bijection $`e:n_1\sqcup n_2\to n`$ with $`s(e(i))=s_1(i)`$ for $`i\in n_1`$ and $`s(e(i))=s_2(i)`$ for $`i\in n_2`$. Take [spaces](grh_space_2.md) $`V,V_1,V_2`$ for the respective index sets and signs, and fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ with parameters $`j`$ and finite idele $`\alpha`$. A space for indices $`I`$ and signs $`t`$ consists of a matrix $`J`$ over $`E`$ and an adelic invertible matrix $`X`$ satisfying $`X^*\iota(J)X=D_t`$. Here $`\iota`$ is the diagonal embedding of $`E`$ into its adeles, applied entrywise, and $`D_t`$ is $`\mathrm{diag}(t)`$ at every infinite place and the identity at the finite places.

For a space of this type, put $`W_I=\mathbb A_E^I`$. Use the bicharacter $`\beta_t(a,b)=\psi_E(\iota(j/2)b^*D_ta)`$, where $`\psi_E`$ is the [standard adelic additive character](grh_std_add_char.md) with values viewed in $`\mathbb C`$. Write $`x_{i,w}`$ and $`x_{i,f}`$ for the infinite and finite components of $`x_i`$, let $`c_0=(1-j^{-1})/2`$, and let $`\widehat{\mathcal O}_E`$ be the ring of everywhere integral finite adeles. The vacuum on $`W_I`$ is

```math
g_I(x)=\exp\!\left(-\sum_{i\in I}\sum_{w\mid\infty}\pi\,\mathrm{Im}(\Phi_w(j))|x_{i,w}|^2\right)
\begin{cases}
\displaystyle\psi_f\!\left(\frac{c_0j}{2}\sum_{i\in I}\overline{x_{i,f}}x_{i,f}\right),&x_{i,f}\in\alpha\widehat{\mathcal O}_E\text{ for every }i\in I,\\
0,&\text{otherwise},
\end{cases}
```

where $`\psi_f`$ is the standard finite additive character and conjugation on finite adeles is induced by the CM involution. The measure $`\mu_I`$ is the [vacuum Haar measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$ on $`W_I`$: the pushforward along the [orthogonal-sum coordinates](grh_adelic_sum.md) $`\Sigma_1`$, for the constant sign $`1`$, of the product of the [normalized Lebesgue measure](grh_real_measure.md) and the [lattice-normalized Haar measure](grh_lattice_measure.md) $`\mu_f`$ on $`\mathbb A_{E,f}^I`$. The first factor is Lebesgue measure divided by $`\pi`$ for each complex coordinate, and the second gives $`\widehat{\mathcal O}_E^I`$ mass one. For a space $`U`$ with indices $`I`$ and signs $`t`$, the [Banach space](grh_u1d4ae.md) $`\mathcal S(U)`$ consists of $`\mu_I`$-integrable functions $`c:W_I\to\mathbb C`$, with the $`L^1(\mu_I)`$ norm, satisfying

```math
c(x)=\int_{W_I}c(y)\beta_t(y,x)g_I(x-y)\,d\mu_I(y)\qquad(x\in W_I).
```

Let $`\phi:W_{n_1}\times W_{n_2}\to W_n`$ be the continuous additive isomorphism that joins the two coordinate families and reindexes them along $`e`$. In these coordinates the bicharacter is the product of $`\beta_{s_1}`$ and $`\beta_{s_2}`$, and $`g_n(\phi(y_1,y_2))=g_{n_1}(y_1)g_{n_2}(y_2)`$. Define $`\rho(a)c(x)=\beta_s(a,x)c(x-a)`$ on $`\mathcal S(V)`$ and view $`g_n`$ as its vacuum vector. We write $`\boxtimes`$ for the box product: it is the bounded complex bilinear map $`\mathcal S(V_1)\times\mathcal S(V_2)\to\mathcal S(V)`$, curried as a continuous linear map into the space of continuous linear maps, given by

```math
c_1\boxtimes c_2=
\int_{W_{n_1}} c_1(y_1)\,\rho(\phi(y_1,0))
\left(\int_{W_{n_2}} c_2(y_2)\,\rho(\phi(0,y_2))g_n\,d\mu_{n_2}(y_2)\right)d\mu_{n_1}(y_1).
```

Both integrals are Bochner integrals in $`\mathcal S(V)`$, with the second factor integrated first.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L77-L80)

```lean
/-- For a sign-compatible splitting of the coordinates, the bounded bilinear map 𝒮(V₁) × 𝒮(V₂) →
𝒮(V), c₁ ⊠ c₂ = ∬ c₁(y₁)c₂(y₂) ϱ(y₁,0)ϱ(0,y₂)vac dy₁dy₂, where ϱ(y)c(x) = β(y,x)c(x−y). -/
def Space.boxProd [WeilData E] : 𝒮 V₁ →L[ℂ] 𝒮 V₂ →L[ℂ] 𝒮 V := tmul (by
  use .trans (.symm (.mk' .sumArrowHomeomorphProdArrow ?_)) (.mk (by use! (· ∘ e.symm), (· ∘ e) <;>
    cat_disch)) <;> simp +singlePass [adelicHeis_beta_eq_prod,
    vacuumFn_eq_prod] <;> simp_all [funext_iff, reindex_equiv e] <;> tauto)
```
