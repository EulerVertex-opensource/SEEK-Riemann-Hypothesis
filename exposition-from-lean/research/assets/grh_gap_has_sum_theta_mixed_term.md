---
type: lemma
title: "Theta functional as a sum of mixed-model terms"
status: draft
source:
  kind: note
depends_on: [grh_gram_at_point_eq_map, grh_apply_vec_at_point_add, lib_adele_ring_self_dual, lib_adele_duality_any_character, grh_gap_tsum_enorm_mixed_term_le]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_u1d4ae, grh_space_theta, grh_splitting_zero_term, grh_space_u3f1, grh_k_adelic, grh_to_adele_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.hasSum_theta_mixedTerm"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "604-611"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`V`$ and $`V_0`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) with frame $`\ell`$, and let $`\tilde\ell=x_V^{-1}\ell_{\mathbb A}`$ be its adelic matrix in the chosen coordinates (as for the [isotropic frame](../definitions/grh_k_adelic.md) $`\tilde k`$). Let $`f\in\mathcal S(V)`$, the [adelic Banach space](../definitions/grh_u1d4ae.md). Then the family

```math
\xi\longmapsto\theta_{V_0}\Bigl(Z_D\bigl(\varrho_V(\tilde\ell\,\iota(\xi))f\bigr)\Bigr),\qquad\xi\in E^p,
```

is summable with sum $`\theta_V(f)`$. Here $`\iota`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md) applied coordinatewise, $`\varrho_V`$ is the [Heisenberg operator](../definitions/grh_space_u3f1.md), $`Z_D`$ is the [zero term](../definitions/grh_splitting_zero_term.md) of $`D`$, and $`\theta_V,\theta_{V_0}`$ are the [theta functionals](../definitions/grh_space_theta.md).

## Proof

Write $`J_{s,\mathbb A}`$ for the standard form, $`\beta`$ for the bicharacter on $`\mathbb A_E^n`$, $`j\in E`$ for the element of the Weil datum, and $`h(z)=\theta^{\mathrm{raw}}(\varrho(z)h)`$ for the evaluation of a model vector $`h`$. Since $`\varrho(0)`$ is the identity, the [theta functional](../definitions/grh_space_theta.md) is evaluation at the origin: $`\theta_V(h)=h(0)`$ and $`\theta_{V_0}(h)=h(0)`$. By [the Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md) and the [splitting](../definitions/grh_splitting.md) relations, $`\tilde k^*J_{s,\mathbb A}\tilde k=0`$ and $`\tilde\ell^*J_{s,\mathbb A}\tilde k=I_p`$.

**The function $`F`$.** Put $`F(b)=f(\tilde kb)`$ for $`b\in\mathbb A_E^p`$. It is continuous, since $`z\mapsto\varrho_V(z)f`$ and $`\theta^{\mathrm{raw}}_V`$ are continuous. By [quasi-periodicity under rational vectors](grh_apply_vec_at_point_add.md), $`f(\gamma+z)=\beta(\gamma,z)^{-1}f(z)`$ for every rational vector $`\gamma=x_V^{-1}\iota(v)`$, $`v\in E^n`$. For $`\gamma=\tilde k\iota(\xi)`$ and $`z=\tilde kb`$ we have $`\beta(\gamma,z)=1`$ because $`\tilde k^*J_{s,\mathbb A}\tilde k=0`$. So $`F`$ is invariant under $`E^p`$ and defines a continuous function $`\bar F`$ on the compact group $`Q=\mathbb A_E^p/E^p`$. By the formula defining the [zero term](../definitions/grh_splitting_zero_term.md), $`(Z_Dh)(0)=\int_Q h(\tilde k\,r(q))\,d\mu_Q(q)`$ for $`h\in\mathcal S(V)`$.

**The terms of the family are Fourier coefficients of $`F`$.** Fix $`\xi\in E^p`$ and put $`u=\tilde\ell\iota(\xi)`$, a rational vector. The multiplication law of the [Heisenberg operators](../definitions/grh_space_u3f1.md) gives $`(\varrho_V(u)f)(z)=\beta(z,u)f(z+u)`$, and quasi-periodicity gives $`f(z+u)=\beta(u,z)^{-1}f(z)`$. For $`z=\tilde kb`$,
```math
\beta(z,u)=\psi_E\bigl(\iota(j/2)\,\iota(\xi)^*\tilde\ell^*J_{s,\mathbb A}\tilde k\,b\bigr)=\psi_E\bigl(\iota(j/2)\,\iota(\xi)^*b\bigr).
```
Since $`\bar j=-j`$ and $`\psi_E(\bar a)=\psi_E(a)`$, we get $`\beta(u,z)=\beta(z,u)^{-1}`$. Hence
```math
(\varrho_V(u)f)(\tilde kb)=\chi_\xi(b)\,F(b),\qquad \chi_\xi(b)=\psi_E\Bigl(\sum_{i\in p}\iota(j\,\bar\xi_i)\,b_i\Bigr),
```
and $`\chi_\xi`$ is a character of $`\mathbb A_E^p`$ trivial on $`E^p`$. Therefore
```math
\theta_{V_0}\Bigl(Z_D\bigl(\varrho_V(\tilde\ell\iota(\xi))f\bigr)\Bigr)=\bigl(Z_D\varrho_V(u)f\bigr)(0)=\int_Q\chi_\xi\,\bar F\,d\mu_Q=\widehat{\bar F}\bigl(\chi_\xi^{-1}\bigr),
```
where $`\widehat{\bar F}(\chi)=\int_Q\bar F\,\bar\chi\,d\mu_Q`$ is the Fourier coefficient.

**Duality.** The character $`\psi_E`$ is the standard character of [the self-duality of the adeles](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md) (at a complex place $`\mathrm{Tr}_{\mathbb C/\mathbb R}a=2\mathrm{Re}a`$), so it is continuous, nontrivial and trivial on $`E`$. By [duality for the adeles modulo](../library/tate_fourier_analysis/assets/lib_adele_duality_any_character.md) $`E`$, applied coordinatewise, $`\eta\mapsto\bigl(b\mapsto\psi_E(\sum_i\eta_ib_i)\bigr)`$ is a bijection from $`E^p`$ onto the Pontryagin dual of $`Q`$. As $`j\ne0`$, the map $`\xi\mapsto(-j\bar\xi_i)_i`$ is a bijection of $`E^p`$, so $`\xi\mapsto\chi_\xi^{-1}`$ is a bijection from $`E^p`$ onto the dual of $`Q`$. Thus the family of the statement is the family of all Fourier coefficients of $`\bar F`$, reindexed.

**Summation.** By [the summability of the mixed terms](grh_gap_tsum_enorm_mixed_term_le.md) and $`|\theta_{V_0}(h)|\le\|\theta_{V_0}\|\,\|h\|`$, the Fourier coefficients of $`\bar F`$ are absolutely summable. Then $`\sum_\chi\widehat{\bar F}(\chi)\chi`$ converges uniformly on $`Q`$ to a continuous function with the same Fourier coefficients as $`\bar F`$, and by uniqueness of Fourier coefficients it equals $`\bar F`$. Evaluating at $`0`$,
```math
\sum_{\xi\in E^p}\theta_{V_0}\Bigl(Z_D\bigl(\varrho_V(\tilde\ell\iota(\xi))f\bigr)\Bigr)=\sum_{\chi}\widehat{\bar F}(\chi)=\bar F(0)=f(0)=\theta_V(f),
```
the sum converging absolutely, hence unconditionally.

## Formalization

```lean
lemma hasSum_theta_mixedTerm : HasSum (fun x ↦ V₀.θ (D.mixedTerm (toAdele ∘ x) f)) (V.θ f) :=
```
