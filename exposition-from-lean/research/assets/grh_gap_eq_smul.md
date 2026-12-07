---
type: lemma
title: "Uniqueness of the theta functional up to scalars"
status: draft
source:
  kind: note
depends_on: [grh_gap_has_sum_model_inner]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_adelic_heis, grh_is_vacuum_heis_op, grh_space_rat_vectors, grh_is_rat_invariant, grh_is_theta_functional]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.IsThetaFunctional.eq_smul"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "277-278"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, $`s\colon n\to\mathbb Z^\times`$ a sign vector, and $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$. Write $`M`$ for the vacuum model of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, with [Heisenberg operators](../definitions/grh_is_vacuum_heis_op.md) $`\varrho(x)`$, and $`R_V`$ for the [rational vectors](../definitions/grh_space_rat_vectors.md) of $`V`$. Let $`\theta\colon M\to\mathbb C`$ be a [theta functional](../definitions/grh_is_theta_functional.md) for $`V`$, and let $`\ell\colon M\to\mathbb C`$ be a continuous complex-linear functional that is [invariant under the rational vectors](../definitions/grh_is_rat_invariant.md): $`\ell(\varrho(\gamma)v)=\ell(v)`$ for all $`\gamma\in R_V`$ and $`v\in M`$. Then there is $`c\in\mathbb C`$ with

```math
\ell=c\,\theta.
```

## Proof

Since the mean of $`|\theta(\varrho(\tilde q)\varphi^\circ)|^2`$ is $`1`$, $`\theta\ne0`$; choose $`u\in M`$ with $`\theta(u)=1`$. Let $`c`$ be the mean of $`\ell(\varrho(\tilde q)\varphi^\circ)\,\overline{\theta(\varrho(\tilde q)\varphi^\circ)}`$ over $`\mathbb A_E^n/R_V`$. Both $`\ell`$ and $`\theta`$ are invariant under the rational vectors, so [the Fourier expansion of invariant functionals](grh_gap_has_sum_model_inner.md), applied once to the pair $`(\ell,\theta)`$ and once to the pair $`(\theta,\theta)`$, where the mean is $`1`$ because $`\theta`$ is a [theta functional](../definitions/grh_is_theta_functional.md), gives for every $`f\in M`$

```math
\ell(f)=\ell(f)\overline{\theta(u)}=\sum_{\gamma\in E^n}c\,\bigl\langle u,\varrho(x_V^{-1}\gamma)f\bigr\rangle_H,\qquad
\theta(f)=\theta(f)\overline{\theta(u)}=\sum_{\gamma\in E^n}\bigl\langle u,\varrho(x_V^{-1}\gamma)f\bigr\rangle_H .
```

Hence $`\ell(f)=c\,\theta(f)`$ for every $`f`$.

## Formalization

```lean
lemma eq_smul (hℓ : V.IsRatInvariant ℓ) : ∃ c : ℂ, ℓ = c • θ :=
```
