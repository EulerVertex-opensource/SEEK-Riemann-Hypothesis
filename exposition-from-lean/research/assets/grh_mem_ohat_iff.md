---
type: lemma
title: "Integrality of a finite adele on and off a finite set of places"
status: draft
source:
  kind: note
depends_on: [grh_mem_o_loc_prod]
uses_definitions: [grh_af, grh_eval_places, grh_fin_place, grh_integral_off]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "mem_Ô_iff"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "46-47"
---

## Statement

Let $`E`$ be a number field, let $`S`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$, and let $`x`$ belong to the [finite adele ring](../definitions/grh_af.md) $`\mathbb{A}_{E,f}`$. Write $`\widehat{\mathcal{O}}_E`$ for the subring of finite adeles integral at every finite place. Write $`\widehat{\mathcal{O}}_E`$ for the subring of finite adeles integral at every finite place. Then $`x \in \widehat{\mathcal{O}}_E`$ if and only if $`\mathrm{evalPlaces}_S(x)`$ [↗](../definitions/grh_eval_places.md) lies in the integral subring $`O = \prod_{w \in S} \mathcal{O}_{E,w}`$ and $`x \in`$ $`\mathrm{integralOff}(S)`$ [↗](../definitions/grh_integral_off.md).

## Proof

By the local characterizations of $`\widehat{\mathcal{O}}_E`$ and $`\mathrm{integralOff}(S)`$ and the [membership criterion](../assets/grh_mem_o_loc_prod.md) for $`O`$, the condition $`v_w(x_w) \le 1`$ for all finite places $`w`$ splits into $`v_w(x_w) \le 1`$ for all $`w \in S`$ and $`v_w(x_w) \le 1`$ for all $`w \notin S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L46-L47)

```lean
lemma mem_Ô_iff {x} : x ∈ Ô E ↔ evalPlaces S x ∈ O ∧
  x ∈ integralOff S := by simp [mem_O_locProd, mem_integralOff, mem_Ô]; grind
```
