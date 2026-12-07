---
type: lemma
title: "Scalar multiplication under theta evaluation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weil_data, grh_space_2, grh_adelic_heis, grh_space_u3f1, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.smul_apply"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "165-165"
  statement_hash: "c24a6f4c85c2"
  proof_hash: "4f4ec5064fce"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s:I\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with an adelic frame](../definitions/grh_space_2.md) of type $`s`$. Write $`\mathbb A_E`$ for the adele ring of $`E`$ and $`\mathcal S(V)`$ for the complex Banach space given by the vacuum model of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$. Use the theta evaluation $`f(x)=\theta^{\mathrm{raw}}_V(\varrho_V(x)f)`$, where $`\varrho_V(x)`$ is the [Heisenberg operator](../definitions/grh_space_u3f1.md) at $`x`$ and $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md). Then for every $`c\in\mathbb C`$, every $`x\in\mathbb A_E^I`$, and every $`f\in\mathcal S(V)`$,
```math
(c\cdot f)(x)=c\,f(x).
```

## Proof

The map $`h\mapsto h(x)=\theta^{\mathrm{raw}}_V(\varrho_V(x)h)`$ is a composite of complex-linear maps, hence complex-linear.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L165-L165)

```lean
lemma smul_apply : (c • f) x = c * f x := map_smul (_ ∘L _) ..
```
