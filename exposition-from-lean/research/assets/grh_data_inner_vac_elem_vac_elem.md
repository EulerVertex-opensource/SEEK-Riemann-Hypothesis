---
type: lemma
title: "Normalization of the adelic vacuum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_inner, grh_vac_elem, grh_vacuum_fn, grh_weil_data, grh_space_2, grh_vacuum_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner_vacElem_vacElem"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "199-200"
  statement_hash: "488c6bd535dc"
  proof_hash: "ffa74c3e5967"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be any finite index set, let $`s\colon I\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`I`$ and $`s`$. Thus $`V`$ consists of an $`I\times I`$ matrix $`J`$ over $`E`$ and an invertible adelic matrix $`X`$ such that $`X^*J_{\mathbb A}X`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$. Let $`\varphi^\circ_V\in\mathcal S(V)`$ be the [adelic vacuum vector](../definitions/grh_vac_elem.md), represented by the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ on $`\mathbb A_E^I`$. For the [sesquilinear form](../definitions/grh_data_inner.md) $`\langle f,g\rangle_V=\int_{\mathbb A_E^I}\overline{f(x)}g(x)\,d\mu(x)`$ on $`\mathcal S(V)`$, with $`\mu=\mu_{\mathbb A}`$ the [vacuum Haar measure](../definitions/grh_vacuum_measure.md), one has
```math
\langle \varphi^\circ_V,\varphi^\circ_V\rangle_V=1\quad\text{in }\mathbb C.
```

## Proof

Since $`\varphi^\circ_{\mathbb A}`$ is real and even and the Heisenberg bicharacter is $`1`$ when one argument is $`0`$, the reproducing identity at $`0`$ gives $`\langle\varphi^\circ_V,v\rangle_V=\int\varphi^\circ_{\mathbb A}(y)v(y)\,d\mu(y)=v(0)`$ for every $`v\in\mathcal S(V)`$. Taking $`v=\varphi^\circ_V`$ gives $`\varphi^\circ_{\mathbb A}(0)=1`$, as every factor of the vacuum function equals $`1`$ at the zero vector.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L199-L200)

```lean
lemma dataInner_vacElem_vacElem : V.dataInner V.vacElem V.vacElem = 1 :=
  (modelInner_vacElem ..).trans (by simp [vacElem, vacuumFn])
```
