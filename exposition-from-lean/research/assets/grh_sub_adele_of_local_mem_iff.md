---
type: lemma
title: "Integrality of a finite adele after removing its components at selected places"
status: draft
source:
  kind: note
depends_on: [grh_mem_ohat_iff]
uses_definitions: [grh_adele_of_local, grh_af, grh_eval_places, grh_fin_place, grh_integral_off]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "sub_adeleOfLocal_mem_iff"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "52-53"
---

## Statement

Let $`E`$ be a number field, let $`S`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$, and let $`x \in \mathbb{A}_{E,f}`$. Write $`\widehat{\mathcal{O}}_E`$ for the subring of finite adeles integral at every finite place. Then

```math
x - \mathrm{adeleOfLocal}_S(\mathrm{evalPlaces}_S(x)) \in \widehat{\mathcal{O}}_E \iff x \in \mathrm{integralOff}(S).
```

## Proof

By [integrality on and off](../assets/grh_mem_ohat_iff.md) $`S`$, $`x - \mathrm{adeleOfLocal}_S(\mathrm{evalPlaces}_S(x)) \in \widehat{\mathcal{O}}_E`$ holds if and only if its components lie in $`\mathcal{O}_{E,w}`$ for $`w \in S`$ and for $`w \notin S`$. At every $`w \in S`$ the component is $`x_w - x_w = 0 \in \mathcal{O}_{E,w}`$, while at every $`w \notin S`$ the component is $`x_w - 0 = x_w`$. Thus the condition is equivalent to $`x \in \mathrm{integralOff}(S)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L52-L53)

```lean
lemma sub_adeleOfLocal_mem_iff {x} : x - adeleOfLocal S (evalPlaces S x) ∈ Ô E ↔ x ∈ integralOff
  S := by simp_all [mem_Ô_iff S, integralOff, evalAt_adeleOfLocal_of_notMem, -evalAt_apply]
```
