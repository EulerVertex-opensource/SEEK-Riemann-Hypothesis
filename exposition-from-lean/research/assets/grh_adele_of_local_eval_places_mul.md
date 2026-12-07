---
type: lemma
title: "Extension by zero commutes with multiplication by a finite adele"
status: draft
source:
  kind: note
depends_on: [grh_adele_of_local_eval_places]
uses_definitions: [grh_adele_of_local, grh_af, grh_eval_places, grh_fin_place, grh_loc_prod_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "adeleOfLocal_evalPlaces_mul"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "43-44"
---

## Statement

Let $`E`$ be a number field and let $`S`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$. For every $`a \in \mathrm{LocProd}(S)`$ and every $`b \in \mathbb{A}_{E,f}`$,

```math
\mathrm{adeleOfLocal}_S(\mathrm{evalPlaces}_S(b) \cdot a) = b \cdot \mathrm{adeleOfLocal}_S(a).
```

## Proof

Because [extension by zero](../definitions/grh_adele_of_local.md) is multiplicative and satisfies $`\mathrm{adeleOfLocal}_S(\mathrm{evalPlaces}_S(b)) = 1_S \cdot b`$ ([restriction and extension by zero](../assets/grh_adele_of_local_eval_places.md)), the left-hand side equals $`(1_S \cdot b) \cdot \mathrm{adeleOfLocal}_S(a)`$. Since $`\mathrm{adeleOfLocal}_S(a)`$ already vanishes outside $`S`$, multiplying by $`1_S`$ has no effect, giving $`b \cdot \mathrm{adeleOfLocal}_S(a)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L43-L44)

```lean
lemma adeleOfLocal_evalPlaces_mul a b : adeleOfLocal S (evalPlaces S b * a) =
  b * adeleOfLocal S a := by grind [adeleOfLocal_evalPlaces, evalPlaces_adeleOfLocal]
```
