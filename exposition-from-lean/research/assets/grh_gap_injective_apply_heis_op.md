---
type: lemma
title: "A theta functional separates vectors of the vacuum model"
status: draft
source:
  kind: note
depends_on: [grh_gap_quot_mean_eq]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_adelic_heis, grh_is_vacuum_model, grh_is_vacuum_heis_op, grh_is_theta_functional]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.IsThetaFunctional.injective_apply_heisOp"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "280-282"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, let $`\mathcal S(\mathsf H_{\mathbb A,s})`$ be the [vacuum model](../definitions/grh_is_vacuum_model.md) of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ with [Heisenberg operators](../definitions/grh_is_vacuum_heis_op.md) $`\varrho(x)`$, and let $`\theta`$ be a [theta functional](../definitions/grh_is_theta_functional.md) for $`V`$. Then the map

```math
f\longmapsto\bigl(x\mapsto\theta(\varrho(x)f)\bigr)
```

from $`\mathcal S(\mathsf H_{\mathbb A,s})`$ to the functions $`\mathbb A_E^n\to\mathbb C`$ is injective.

## Proof

The map is linear, so it suffices to show that $`\theta(\varrho(x)f)=0`$ for all $`x`$ implies $`f=0`$. Since $`\theta`$ is a [theta functional](../definitions/grh_is_theta_functional.md), it is invariant under the rational vectors and the mean of $`|\theta(\varrho(\tilde q)\varphi^\circ)|^2`$ is $`1`$. [The mean formula](grh_gap_quot_mean_eq.md) with $`\ell=\ell'=\theta`$ and $`f'=f`$ gives

```math
\langle f,f\rangle_H=\int_{\mathbb A_E^n/R_V}\bigl|\theta(\varrho(\tilde q)f)\bigr|^2\,dq=0 .
```

As $`\langle f,f\rangle_H=\int|f|^2\,d\mu_{\mathbb A}`$, $`f`$ vanishes almost everywhere, and then the reproducing identity $`f(x)=\int f(y)\beta(y,x)\varphi^\circ_{\mathbb A}(x-y)\,d\mu_{\mathbb A}(y)`$ gives $`f(x)=0`$ for every $`x`$.

## Formalization

```lean
lemma injective_apply_heisOp : Injective fun f x ↦ θ (heisOp x f) :=
```
