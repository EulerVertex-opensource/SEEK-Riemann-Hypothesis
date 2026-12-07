---
type: lemma
title: "The vacuum matrix coefficient of the adelic Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_gap_integrated_eq_smul, grh_weil_model_complete_schwartz_bruhat, grh_map_integrated_eq_integral]
uses_definitions: [grh_weil_data, grh_space_2, grh_u1d4ae, grh_data_inner, grh_vac_elem, grh_g, grh_space_omega, grh_weil_multiplier, grh_adelic_heis, grh_weil_rep, grh_adelic_action, grh_gl_multiplier, grh_heisenberg_rep, grh_rep_integrated]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.dataInner_omega_of_vacElem"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "208-209"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, $`s\colon n\to\mathbb Z^\times`$ a sign vector, and $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$. Let $`\mathcal S(V)`$ be its [vacuum model](../definitions/grh_u1d4ae.md), with [inner product](../definitions/grh_data_inner.md) $`\langle\cdot,\cdot\rangle_V`$ (conjugate-linear in the first variable) and [vacuum element](../definitions/grh_vac_elem.md) $`\varphi^\circ_V`$. Then for every $`g`$ in the [adelic unitary group](../definitions/grh_g.md) $`G(E,s)`$,

```math
\langle\varphi^\circ_V,\omega_V(g)\varphi^\circ_V\rangle_V=\overline{\Delta_{\mathbb A}(g)}^{\,-1},
```

where $`\omega_V`$ is the [adelic Weil representation](../definitions/grh_space_omega.md) and $`\Delta_{\mathbb A}`$ is the [adelic Weil multiplier](../definitions/grh_weil_multiplier.md). The inverse is taken in $`\mathbb C`$, with the convention $`0^{-1}=0`$.

## Proof

Write $`\beta=\beta_s`$ for the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md), $`e=\varphi^\circ_{\mathbb A}`$, $`\mu=\mu_{\mathbb A}`$ and $`\varphi^\circ=\varphi^\circ_V`$. By definition $`\mathcal S(V)`$ is the vacuum model of $`(\beta,e,\mu)`$, where $`e`$ is a vacuum (continuous, integrable, real-valued and even, with $`e(0)=1`$) and $`\mu`$ is an additive Haar measure, and $`\langle\cdot,\cdot\rangle_V`$ is its model form. By the [definition](../definitions/grh_space_omega.md) of $`\omega_V`$, $`\omega_V`$ is the [Weil representation](../definitions/grh_weil_rep.md) of the [adelic multiplier action](../definitions/grh_adelic_action.md) $`\mathcal A_s`$: for $`g\in G(E,s)`$ and $`c\in\mathcal S(V)`$,

```math
\omega_V(g)c=\Delta(g)F_g(c),\qquad F_g(c)=\int_W c(y)\,\varrho_V(g\cdot y)\varphi^\circ\,d\mu(y),
```

where each $`g`$ preserves $`\beta`$ and $`\mu`$ and $`\Delta(g^{-1})=\overline{\Delta(g)}`$. The multiplier $`\Delta`$ of $`\mathcal A_s`$ is $`\Delta_{\mathbb A}`$: both have the archimedean factor $`\prod_w\overline{\det d_w}`$, and the finite factor of $`\Delta`$ is the [finite multiplier](../definitions/grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}(g_f)=\upsilon(a)\bigl(\sqrt{|a|_{\mathbb A}}\bigr)^{-1}`$ with $`a=(1,\det u_{g_f})`$, which is the finite factor in the [adelic Weil multiplier](../definitions/grh_weil_multiplier.md).

**Step 1.** For $`c\in\mathcal S(V)`$, $`\langle\varphi^\circ,c\rangle_V=c(0)`$. Since $`e`$ is real and even and $`\beta(y,0)=1`$,

```math
\langle\varphi^\circ,c\rangle_V=\int_W e(y)\,c(y)\,d\mu(y)=\int_W c(y)\,\beta(y,0)\,e(0-y)\,d\mu(y)=c(0)
```

by the reproducing identity of $`c`$ at $`0`$.

For each $`h\in G(E,s)`$, define $`\varrho_h(y)=\varrho_V(h\cdot y)`$ for $`y\in W=\mathbb A_E^n`$. By definition of the vacuum model $`\mathcal S(V)`$, $`W`$ is a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra, and $`\mathcal S(V)`$ is complete under its $`L^1(\mu)`$ norm by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md). Since $`\varrho_V`$ is a [Heisenberg representation](../definitions/grh_heisenberg_rep.md) on $`\mathcal S(V)`$ and $`h`$ acts continuously on $`W`$ by additive automorphisms preserving $`\beta`$, each $`\varrho_h(y)`$ is a continuous complex-linear map on $`\mathcal S(V)`$ preserving the norm, $`\varrho_h(x)(\varrho_h(y)u)=\beta(h\cdot x,h\cdot y)\varrho_V(h\cdot(x+y))u=\beta(x,y)\varrho_h(x+y)u`$, and $`(y,u)\mapsto\varrho_h(y)u`$ is jointly continuous; thus $`\varrho_h`$ is a [Heisenberg representation](../definitions/grh_heisenberg_rep.md) on $`\mathcal S(V)`$. By its [integrated form](../definitions/grh_rep_integrated.md), the map $`I_{\varrho_h}\colon\mathcal S(V)\to\mathcal L_{\mathbb C}(\mathcal S(V),\mathcal S(V))`$ given by $`(I_{\varrho_h}(c))(u)=\int_W c(y)\,\varrho_V(h\cdot y)u\,d\mu(y)`$ is bounded and complex-linear with $`\|(I_{\varrho_h}(c))(u)\|\le\|c\|\,\|u\|`$. Evaluating at $`u=\varphi^\circ`$ yields $`F_h(c)=(I_{\varrho_h}(c))(\varphi^\circ)`$, so the Bochner integral defining $`F_h(c)`$ exists in $`\mathcal S(V)`$ and $`F_h\colon\mathcal S(V)\to\mathcal S(V)`$ is a bounded complex-linear operator satisfying $`\|F_h(c)\|\le\|c\|\,\|\varphi^\circ\|`$.

**Step 2.** For $`z\in W`$ and $`c\in\mathcal S(V)`$, $`F_g(\varrho_V(z)c)=\varrho_V(g\cdot z)F_g(c)`$. Indeed, $`(\varrho_V(z)c)(y)=\beta(z,y)c(y-z)`$; substituting $`y=t+z`$ and using $`\beta(z,t+z)=\beta(z,t)=\beta(g\cdot z,g\cdot t)`$, the integrand becomes $`c(t)\,\beta(g\cdot z,g\cdot t)\varrho_V(g\cdot t+g\cdot z)\varphi^\circ=c(t)\,\varrho_V(g\cdot z)\varrho_V(g\cdot t)\varphi^\circ`$, and the bounded operator $`\varrho_V(g\cdot z)`$ commutes with the Bochner integral.

**Step 3.** Since $`F_g\colon\mathcal S(V)\to\mathcal S(V)`$ is continuous and complex-linear, $`\mathcal S(V)`$ is complete, $`\varrho_{g^{-1}}`$ is a Heisenberg representation on $`\mathcal S(V)`$, and $`F_{g^{-1}}\varphi^\circ=(I_{\varrho_{g^{-1}}}(\varphi^\circ))(\varphi^\circ)`$ with $`\varphi^\circ\in\mathcal S(V)`$, [continuous linear maps commute with the integrated Heisenberg action](grh_map_integrated_eq_integral.md), giving the first equality below. By Step 2 and [the integrated action on the vacuum model](grh_gap_integrated_eq_smul.md), which gives $`\int_W v(y)\varrho_V(y)w\,d\mu(y)=w(0)v`$,

```math
F_gF_{g^{-1}}\varphi^\circ=\int_W e(y)\,F_g\bigl(\varrho_V(g^{-1}\cdot y)\varphi^\circ\bigr)\,d\mu(y)=\int_W e(y)\,\varrho_V(y)\,F_g\varphi^\circ\,d\mu(y)=(F_g\varphi^\circ)(0)\,\varphi^\circ .
```

Since $`\omega_V`$ is a monoid homomorphism, $`\omega_V(g)\omega_V(g^{-1})=\mathrm{id}`$, hence

```math
\varphi^\circ=\Delta(g)\Delta(g^{-1})\,(F_g\varphi^\circ)(0)\,\varphi^\circ=\overline{\Delta(g)}\,\bigl(\omega_V(g)\varphi^\circ\bigr)(0)\,\varphi^\circ .
```

Evaluating at $`0`$, where $`\varphi^\circ(0)=e(0)=1`$, gives $`\overline{\Delta_{\mathbb A}(g)}\,\bigl(\omega_V(g)\varphi^\circ\bigr)(0)=1`$. In particular $`\overline{\Delta_{\mathbb A}(g)}\neq0`$, and with Step 1,

```math
\langle\varphi^\circ_V,\omega_V(g)\varphi^\circ_V\rangle_V=\bigl(\omega_V(g)\varphi^\circ_V\bigr)(0)=\overline{\Delta_{\mathbb A}(g)}^{\,-1}.
```

## Formalization

```lean
lemma dataInner_omega_of_vacElem : V.dataInner V.vacElem (V.ω g V.vacElem) =
  (conj (weilMultiplier g))⁻¹ :=
```
