---
type: lemma
title: "Theta functionals under a vacuum-preserving change of adelic coordinates"
status: draft
source:
  kind: note
depends_on: [grh_gap_comp, grh_is_theta_functional_raw_theta, grh_map_u3f1, grh_space_omega_u3f1, grh_map_vac_elem, grh_data_inner_omega, grh_data_inner_vac_elem_vac_elem, grh_gap_eq_smul, grh_theta_eq_raw_theta]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_std, grh_std_map, grh_space_2, grh_g, grh_space_rat_vectors, grh_space_theta, grh_space_omega]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Std.exists_theta_omega_map"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "115-122"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\sigma\colon\mathbb C\to\mathbb C`$ be a unital ring homomorphism that is isometric and satisfies $`\sigma\circ\sigma=\mathrm{id}`$. Let $`D\in\mathrm{Std}_\sigma(s_1,s)`$ be an [adelic coordinate change](../definitions/grh_std.md) with adelic map $`\phi\colon\mathbb A_E^n\to\mathbb A_E^{n_1}`$, and let $`\phi^*`$ be the [semilinear transport](../definitions/grh_std_map.md) under $`D`$. Let $`V`$ and $`V_1`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_1,s_1)`$. Let $`g\in G(E,s)`$ (the [adelic unitary group](../definitions/grh_g.md)) be such that for every $`x\in\mathbb A_E^n`$, if $`\phi(x)`$ lies in the group $`R_{V_1}`$ of [rational vectors](../definitions/grh_space_rat_vectors.md) of $`V_1`$, then $`gx\in R_V`$. Then there is $`c\in\mathbb C`$ with $`|c|=1`$ such that for every $`f\in\mathcal S(V_1)`$,

```math
\theta_{V_1}(f)=c\,\sigma\Bigl(\theta_V\bigl(\omega_V(g)(\phi^*f)\bigr)\Bigr),
```

where $`\theta_V,\theta_{V_1}`$ are the [theta functionals](../definitions/grh_space_theta.md) and $`\omega_V`$ is the [adelic Weil representation](../definitions/grh_space_omega.md).

## Proof

Let $`T=\omega_V(g)\circ\phi^*\colon\mathcal S(V_1)\to\mathcal S(V)`$, a continuous $`\sigma`$-semilinear map, and let $`\Phi\colon\mathbb A_E^{n_1}\to\mathbb A_E^n`$, $`\Phi(y)=g\,\phi^{-1}(y)`$, an additive homeomorphism. We check the three hypotheses of [composition of theta functionals](grh_gap_comp.md) for $`\theta^{\mathrm{raw}}_V`$, which is a theta functional for $`V`$ by [the properties of the raw theta functional](grh_is_theta_functional_raw_theta.md).

1. If $`y\in R_{V_1}`$, then $`x=\phi^{-1}(y)`$ satisfies $`\phi(x)\in R_{V_1}`$, so $`\Phi(y)=gx\in R_V`$ by hypothesis.
2. For $`y\in\mathbb A_E^{n_1}`$ and $`f\in\mathcal S(V_1)`$, [transport of Heisenberg operators](grh_map_u3f1.md) with $`x=\phi^{-1}(y)`$ and [the intertwining](grh_space_omega_u3f1.md) of $`\omega_V`$ with $`\varrho_V`$ give $`T(\varrho_{V_1}(y)f)=\omega_V(g)\varrho_V(x)\phi^*f=\varrho_V(\Phi(y))\,Tf`$.
3. By [transport of the vacuum](grh_map_vac_elem.md), $`T\varphi^\circ_{V_1}=\omega_V(g)\varphi^\circ_V`$, so $`\langle T\varphi^\circ_{V_1},T\varphi^\circ_{V_1}\rangle=\langle\varphi^\circ_V,\varphi^\circ_V\rangle_V=1`$ by [unitarity](grh_data_inner_omega.md) of $`\omega_V`$ and [the normalization of the vacuum](grh_data_inner_vac_elem_vac_elem.md).

Hence $`\theta'=\sigma\circ\theta^{\mathrm{raw}}_V\circ T`$ is a theta functional for $`V_1`$. The functional $`\theta^{\mathrm{raw}}_{V_1}`$ is invariant under $`R_{V_1}`$, so by [uniqueness of invariant functionals](grh_gap_eq_smul.md) there is $`c\in\mathbb C`$ with $`\theta^{\mathrm{raw}}_{V_1}=c\,\theta'`$. Comparing the normalizations of the two theta functionals, both means of squared moduli of vacuum coefficients equal $`1`$, so $`|c|^2=1`$. Finally $`\theta_V=\theta^{\mathrm{raw}}_V`$ and $`\theta_{V_1}=\theta^{\mathrm{raw}}_{V_1}`$ by [the identity](grh_theta_eq_raw_theta.md) $`\theta=\theta^{\mathrm{raw}}`$, which gives $`\theta_{V_1}(f)=c\,\sigma(\theta_V(\omega_V(g)(\phi^*f)))`$.

## Formalization

```lean
lemma Std.exists_theta_omega_map [RingHomInvPair σ σ] V g (hΓ : ∀ x, D.φ x ∈ Space.ratVectors V₁ →
  g • x ∈ Space.ratVectors V) : ∃ c, ‖c‖ = 1 ∧ ∀ f, V₁.θ f = c * σ (V.θ (V.ω g (D.map f))) :=
```
