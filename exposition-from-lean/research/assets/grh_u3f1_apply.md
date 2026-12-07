---
type: lemma
title: "Pointwise formula for the adelic Heisenberg action in the theta realization"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_u3f1, grh_adelic_heis, grh_raw_theta, grh_weil_data, grh_std_form_2, grh_heis_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ϱ_apply"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "159-159"
  statement_hash: "ee13606efce4"
  proof_hash: "d82ae2491846"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and write $`W=(\mathbb A_E)^n`$ for the adelic vector space. Let $`J_{s,\mathbb A}`$ be the [standard form](../definitions/grh_std_form_2.md), the diagonal adelic matrix whose component at each infinite place is $`\mathrm{diag}(s)`$ and whose finite component is the identity. Let $`V=(J,P)`$ consist of an $`n\times n`$ matrix $`J`$ over $`E`$ and an adelic frame $`P\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`P^*\iota(J)P=J_{s,\mathbb A}`$, where $`\iota`$ is the diagonal embedding into the adeles, applied entrywise, and $`P^*`$ denotes conjugate transpose.

Write $`\beta`$ for the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, $`\varrho_V`$ for its [Heisenberg representation](../definitions/grh_heis_rep.md) on the complex Banach space $`\mathcal S(V)`$, and $`\theta^{\mathrm{raw}}_V`$ for the continuous complex-linear [raw theta functional](../definitions/grh_raw_theta.md). Use the theta evaluation $`h(z)=\theta^{\mathrm{raw}}_V(\varrho_V(z)h)`$ for $`h\in\mathcal S(V)`$ and $`z\in W`$. Then for every $`x,y\in W`$ and every $`f\in\mathcal S(V)`$,

```math
(\varrho_V(y)f)(x)=\beta(x,y)f(x+y).
```

## Proof

By the composition law $`\varrho_V(x)\varrho_V(y)=\beta(x,y)\,\varrho_V(x+y)`$ and the linearity of $`\theta^{\mathrm{raw}}_V`$, we get $`(\varrho_V(y)f)(x)=\theta^{\mathrm{raw}}_V(\varrho_V(x)\varrho_V(y)f)=\beta(x,y)\,\theta^{\mathrm{raw}}_V(\varrho_V(x+y)f)=\beta(x,y)f(x+y)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L159-L159)

```lean
lemma ϱ_apply : V.ϱ y f x = (adelicHeis E s).β x y * f (x + y) := (by aesop : V.rawTheta _ = _)
```
