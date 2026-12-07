---
type: lemma
title: "Vanishing self-pairing in the adelic vacuum model"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_inner, grh_weil_data, grh_space_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.eq_zero_of_dataInner_self"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "197-197"
  statement_hash: "1fec90345dda"
  proof_hash: "0b5c1474f31c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{1,-1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`a`$ such that $`a^*J_{\mathbb A}a`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, where $`J_{\mathbb A}`$ is the image of $`J`$ under the diagonal embedding.

Put $`W=\mathbb A_E^n`$. Let $`\beta_s`$ be the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, let $`e=\varphi^\circ_{\mathbb A}`$ be the [adelic vacuum function](../definitions/grh_vacuum_fn.md), and let $`\mu=\mu_{\mathbb A}`$ be the [vacuum Haar measure](../definitions/grh_vacuum_measure.md). The model $`\mathcal S(V)`$ consists of the $`\mu`$-integrable functions $`f:W\to\mathbb C`$ satisfying the pointwise reproducing identity

```math
f(x)=\int_W f(y)\,\beta_s(y,x)\,e(x-y)\,d\mu(y)\qquad(x\in W).
```

For every $`f\in\mathcal S(V)`$, if the [self-pairing](../definitions/grh_data_inner.md) $`\langle f,f\rangle_V=\int_W\overline{f(x)}f(x)\,d\mu(x)`$ is zero, then $`f`$ is the zero element of $`\mathcal S(V)`$, so $`f(x)=0`$ for every $`x\in W`$.

## Proof

Functions in $`\mathcal S(V)`$ are integrable and bounded, so $`|f|^2`$ is integrable and $`\langle f,f\rangle_V=\int_W|f|^2\,d\mu=0`$ forces $`f=0`$ almost everywhere. The reproducing identity then gives $`f(x)=\int_W f(y)\,\beta_s(y,x)\,e(x-y)\,d\mu(y)=0`$ for every $`x\in W`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L197-L197)

```lean
lemma eq_zero_of_dataInner_self {f} : V.dataInner f f = 0 → f = 0 := eq_zero_of_modelInner_self
```
