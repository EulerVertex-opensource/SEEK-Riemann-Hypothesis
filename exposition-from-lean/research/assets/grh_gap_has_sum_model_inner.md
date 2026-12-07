---
type: lemma
title: "Fourier expansion of a product of two rationally invariant functionals"
status: draft
source:
  kind: note
depends_on: [grh_gap_quot_mean_eq, grh_is_dual_family_beta_sq, grh_summable_model_inner]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_adelic_heis, grh_is_vacuum_model, grh_is_vacuum_heis_op, grh_is_vacuum_vac_elem, grh_is_rat_invariant, grh_quot_mean, grh_space_rat_vectors, grh_model_inner, grh_vec_at_point]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.IsRatInvariant.hasSum_modelInner"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "240-244"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, and let $`\mathcal S(\mathsf H_{\mathbb A,s})`$ be the [vacuum model](../definitions/grh_is_vacuum_model.md) of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, with [Heisenberg operators](../definitions/grh_is_vacuum_heis_op.md) $`\varrho(x)`$ and [vacuum element](../definitions/grh_is_vacuum_vac_elem.md) $`\varphi^\circ`$. Let $`\ell,\ell'`$ be continuous complex-linear functionals on $`\mathcal S(\mathsf H_{\mathbb A,s})`$ that are [invariant under the rational vectors](../definitions/grh_is_rat_invariant.md) of $`V`$, and let $`c\in\mathbb C`$ be the [Haar mean](../definitions/grh_quot_mean.md) over $`\mathbb A_E^n/R_V`$, with $`R_V`$ the group of [rational vectors](../definitions/grh_space_rat_vectors.md):

```math
c=\int_{\mathbb A_E^n/R_V}\ell\bigl(\varrho(\tilde x)\varphi^\circ\bigr)\,\overline{\ell'\bigl(\varrho(\tilde x)\varphi^\circ\bigr)}\,dx .
```

Then for all $`f,f'\in\mathcal S(\mathsf H_{\mathbb A,s})`$ the family

```math
\gamma\longmapsto c\,\bigl\langle f',\varrho(x_V^{-1}\gamma)f\bigr\rangle_H,\qquad\gamma\in E^n,
```

is summable with sum $`\ell(f)\,\overline{\ell'(f')}`$. Here $`\langle\cdot,\cdot\rangle_H`$ is the [sesquilinear form](../definitions/grh_model_inner.md) of the model and $`\gamma\mapsto x_V^{-1}\gamma`$ is the map to [adelic coordinates at the chosen point](../definitions/grh_vec_at_point.md).

## Proof

Write $`\beta`$ for the bicharacter of $`\mathsf H_{\mathbb A,s}`$, so that $`\varrho(x)\varrho(y)=\beta(x,y)\varrho(x+y)`$ and $`\beta(x,y)\beta(y,x)=1`$, and put $`v(\gamma)=x_V^{-1}\gamma`$. Fix $`f,f'`$ and let $`F(x)=\ell(\varrho(x)f)\,\overline{\ell'(\varrho(x)f')}`$. By joint continuity of the Heisenberg action $`(x,g)\mapsto\varrho(x)g`$ in the model norm of $`\mathcal S(\mathsf H_{\mathbb A,s})`$ and continuity of $`\ell`$ and $`\ell'`$, both $`x\mapsto\ell(\varrho(x)f)`$ and $`x\mapsto\ell'(\varrho(x)f')`$ are continuous on $`\mathbb A_E^n`$, so $`F`$ is continuous. For any $`\gamma\in R_V`$ and $`x\in\mathbb A_E^n`$, the Heisenberg multiplication law $`\varrho(\gamma)\varrho(x)=\beta(\gamma,x)\varrho(\gamma+x)`$ and rational invariance of $`\ell`$ and $`\ell'`$ give $`\ell(\varrho(x+\gamma)f)=\beta(\gamma,x)^{-1}\ell(\varrho(\gamma)\varrho(x)f)=\beta(\gamma,x)^{-1}\ell(\varrho(x)f)`$ and likewise $`\ell'(\varrho(x+\gamma)f')=\beta(\gamma,x)^{-1}\ell'(\varrho(x)f')`$. Since the second factor in $`F`$ is conjugated and $`|\beta(\gamma,x)|=1`$, the two phases cancel: $`\beta(\gamma,x)^{-1}\overline{\beta(\gamma,x)^{-1}}=1`$, so $`F(x+\gamma)=F(x)`$. Thus $`F`$ is continuous and $`R_V`$-periodic, so by the quotient topology it defines a continuous function on the compact group $`Q=\mathbb A_E^n/R_V`$, with $`F(0)=\ell(f)\overline{\ell'(f')}`$ since $`\varrho(0)=\mathrm{id}`$.

Put $`\chi_\gamma(x)=\beta(x,v(\gamma))^2`$. By [the dual family of the rational vectors](grh_is_dual_family_beta_sq.md), the $`\chi_\gamma`$ are characters of $`Q`$, $`\gamma\mapsto\chi_\gamma`$ is an injective homomorphism, and they separate the points of $`Q`$. By Pontryagin duality a subgroup of the dual of a compact abelian group whose annihilator is trivial is the whole dual, so $`(\chi_\gamma)_{\gamma\in E^n}`$ is the full character group of $`Q`$, each character occurring once.

We compute the Fourier coefficients of $`F`$. For $`\gamma\in E^n`$, put $`\gamma'=v(\gamma)\in R_V`$. Then $`\varrho(x)\varrho(\gamma')=\beta(x,\gamma')\varrho(x+\gamma')=\beta(x,\gamma')\beta(\gamma',x)^{-1}\varrho(\gamma')\varrho(x)`$, and rational invariance of $`\ell`$ gives $`\ell(\varrho(x)\varrho(\gamma')f)=\chi_\gamma(x)\,\ell(\varrho(x)f)`$. Applying [the mean formula](grh_gap_quot_mean_eq.md) to the vectors $`\varrho(\gamma')f`$ and $`f'`$,

```math
\int_Q\chi_\gamma(\tilde q)\,F(\tilde q)\,dq=c\,\bigl\langle f',\varrho(x_V^{-1}\gamma)f\bigr\rangle_H .
```

These are the Fourier coefficients of $`F`$ against the characters $`\overline{\chi_\gamma}`$, and they are summable over $`\gamma\in E^n`$ by [summability of the vacuum-model coefficients](grh_summable_model_inner.md). A continuous function on a compact abelian group with absolutely summable Fourier coefficients equals its Fourier series everywhere, the series converging uniformly. Evaluating at $`x=0`$, where every character equals $`1`$, gives

```math
\sum_{\gamma\in E^n}c\,\bigl\langle f',\varrho(x_V^{-1}\gamma)f\bigr\rangle_H=F(0)=\ell(f)\,\overline{\ell'(f')}.
```

## Formalization

```lean
lemma hasSum_modelInner : HasSum (fun γ ↦ c * modelInner f' (heisOp (V.vecAtPoint γ) f)) (ℓ f * conj
  (ℓ' f')) :=
```
