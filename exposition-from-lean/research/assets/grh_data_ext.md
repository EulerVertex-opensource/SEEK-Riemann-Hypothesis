---
type: lemma
title: "Extensionality by theta evaluation in the adelic Weil model"
status: draft
source:
  kind: note
depends_on: [grh_gap_injective_apply_heis_op, grh_is_theta_functional_raw_theta]
uses_definitions: [grh_u1d4ae, grh_weil_data, grh_space_2, grh_adelic_heis, grh_raw_theta, grh_is_theta_functional]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.data_ext"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "169-169"
  statement_hash: "2c60c6dc2aa7"
  proof_hash: "1f995dbf64af"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`X`$ such that $`X^*J_{\mathbb A}X`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is obtained by applying the diagonal adelic embedding entrywise, and $`\mathbb A_E`$ is the product of one copy of $`\mathbb C`$ for each infinite place and the ring of finite adeles.

Write $`\mathcal S(V)`$ for the [vacuum model](../definitions/grh_u1d4ae.md) of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$. For $`f\in\mathcal S(V)`$ and $`x\in\mathbb A_E^n`$, the evaluation in this statement is $`f(x)=\theta^{\mathrm{raw}}_V(\varrho_V(x)f)`$, where $`\varrho_V(x)`$ is the Heisenberg operator and $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md). For any $`f,f'\in\mathcal S(V)`$, if $`f(x)=f'(x)`$ for every $`x\in\mathbb A_E^n`$, then $`f=f'`$ in $`\mathcal S(V)`$.

## Proof

Since [the raw theta functional is invariant and normalized](grh_is_theta_functional_raw_theta.md), the continuous linear functional $`\theta^{\mathrm{raw}}_V`$ is a [theta functional](../definitions/grh_is_theta_functional.md) for $`V`$. For a theta functional, the map

```math
f\longmapsto \bigl(x\longmapsto \theta^{\mathrm{raw}}_V(\varrho_V(x)f)\bigr)
```

from $`\mathcal S(V)`$ to the complex-valued functions on $`\mathbb A_E^n`$ is [injective](grh_gap_injective_apply_heis_op.md). This is the map used to define evaluation on $`\mathcal S(V)`$. The hypothesis gives equality of the images of $`f`$ and $`f'`$ at every adelic vector $`x`$. Hence the two image functions are equal, and injectivity gives $`f=f'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L169-L169)

```lean
@[ext] lemma data_ext {f f' : 𝒮 V} : (∀ x, f x = f' x) → f = f' := DFunLike.ext _ _
```
