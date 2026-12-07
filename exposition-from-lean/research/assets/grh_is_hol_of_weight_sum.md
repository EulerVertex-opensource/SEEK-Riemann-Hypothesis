---
type: lemma
title: "Finite complex linear combinations of holomorphic functions of a fixed weight"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_hol_of_weight]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsHolOfWeight.sum"
  module: "Lib.DiscreteSeries.Holomorphic.MinorEquivariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/MinorEquivariance.lean"
  lines: "14-16"
---

## Statement

Let $`n`$ and $`\Phi`$ be finite index types, $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment, $`o : n \to \mathbb{Z}`$ an integer labeling, and $`u : \Phi \to (n \to \mathbb{Z})`$ a family of weights. Let $`T`$ be a finite subset of an index type $`\iota`$, let $`c : \iota \to \mathbb{C}`$, and let $`f_i : U(\mathrm{diag}(\varepsilon))^\Phi \to \mathbb{C}`$ be [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`u`$ for every $`i \in \iota`$. Then the finite linear combination $`h \mapsto \sum_{i \in T} c_i f_i(h)`$ is also [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`u`$.

## Proof

Choose for each $`i \in \iota`$ an analytic extension $`F'_i`$ witnessing that $`f_i`$ is holomorphic of weight $`u`$ for $`(\varepsilon,o)`$. Write $`\mathrm{diagChar}`$ for the [diagonal character](../definitions/grh_diag_char.md). Then $`\sum_{i \in T} c_i F'_i`$ is a finite complex linear combination of functions analytic at each point $`z = hb`$, hence is analytic at $`z`$, and evaluates to $`\sum_{i \in T} c_i \bigl(\prod_\tau \mathrm{diagChar}(u_\tau, b_\tau)\bigr) f_i(h) = \bigl(\prod_\tau \mathrm{diagChar}(u_\tau, b_\tau)\bigr) \sum_{i \in T} c_i f_i(h)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/MinorEquivariance.lean#L14-L16)

```lean
lemma IsHolOfWeight.sum {ι T} {f : ι → _} (c : ι → ℂ) (h : ∀ i, IsHolOfWeight ε o u (f i)) :
  IsHolOfWeight ε o u (∑ i ∈ T, c i * f i ·) := (Classical.skolem.1 h).imp' (T.sum <| c • ·)
  (by simp_all [Finset.mul_sum, Finset.analyticAt_sum _ fun _ _ ↦ .const_smul _, mul_left_comm])
```
