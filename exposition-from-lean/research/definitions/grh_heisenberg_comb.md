---
type: definition
title: "Heisenberg operator combinations over a set of finite places"
status: draft
depends_on: [grh_space_u3f1, grh_fin_vec_2, grh_proj_on, grh_weil_data, grh_space_2, grh_std_form_2, grh_is_vacuum_model, grh_adelic_heis, grh_fin_heis_op, grh_semichar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.heisenbergComb"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "19-20"
  statement_hash: "4a44e9aa3597"
  proof_hash: "7c372a9d67d1"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`\alpha\in\mathbb A_{E,f}^\times`$ for the finite idele in those data. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$, an invertible adelic matrix $`x`$, and the identity $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the diagonal adelic image of $`J`$ and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Let $`\mathcal S(V)`$ denote the complex Banach [vacuum model](grh_is_vacuum_model.md) of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, with its $`L^1`$ norm.

For any subset $`S`$ of the finite places of $`E`$, put $`T=S\cup\overline S`$, the conjugation closure, where $`\overline S=\{v:\overline v\in S\}`$. Let $`e_T`$ be the idempotent finite adele whose component is $`1`$ at places in $`T`$ and $`0`$ elsewhere. For a finite adelic vector $`y\in\mathbb A_{E,f}^n`$, set $`y_T=e_Ty`$ coordinatewise. The adelic vector $`\lambda_f(y_T)`$, given by the [finite-place vector embedding](grh_fin_vec_2.md), has zero infinite part and finite part $`\alpha y_T`$.

Write $`\varrho_V(a)`$ for the [Heisenberg operator](grh_space_u3f1.md) on $`\mathcal S(V)`$ associated to an adelic vector $`a`$, acting by $`(\varrho_V(a)f)(z)=\beta(a,z)f(z-a)`$ for the bicharacter $`\beta`$ of $`\mathsf H_{\mathbb A,s}`$. Write $`P_V^S`$ for the [finite-place averaging operator](grh_proj_on.md), the strong integral of $`u\mapsto\varrho_f(u_T)`$ against the additive Haar measure on $`\mathbb A_{E,f}^n`$ normalized to give $`\widehat{\mathcal O}_E^{\,n}`$ mass one and restricted to that lattice. Here the [finite Heisenberg operator](grh_fin_heis_op.md) $`\varrho_f(b)`$ is $`\varrho_V(\lambda_f(b))`$ multiplied by the value at $`b`$ of the [semicharacter on finite adelic vectors](grh_semichar.md). The strong integral is the continuous linear operator given by integrating the action on each vector when that action defines a continuous linear map, with an unspecified continuous linear operator as the fallback. The vector-valued integral is taken to be zero for nonintegrable functions.

We write $`C^{\mathrm{H}}_{V,S}`$ for the complex-linear map from finitely supported functions $`c:\mathbb A_{E,f}^n\to\mathbb C`$ to the continuous complex-linear endomorphisms of $`\mathcal S(V)`$ defined by

```math
C^{\mathrm{H}}_{V,S}(c)
=\sum_{y\in\mathrm{supp}(c)} c(y)\,\bigl(\varrho_V(\lambda_f(y_T))\circ P_V^S\bigr).
```

In each summand $`P_V^S`$ acts first. The sum is finite and is zero when the support is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L19-L20)

```lean
/-- The linear map sending finitely supported c on finite adelic vectors to ∑ c(y) ϱ(αy₊) P^S on
𝒮(V), y₊ the part above S ∪ S̄, P^S = `Space.projOn` S. -/
def heisenbergComb S := Finsupp.lift _ ℂ _ fun y ↦
  V.ϱ (finVec (idem S.conjClosure • y)) ∘L V.projOn S
```
