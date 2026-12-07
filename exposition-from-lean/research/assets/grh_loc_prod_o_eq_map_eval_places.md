---
type: lemma
title: "The image of the integral finite adeles under projection to finitely many places"
status: draft
source:
  kind: note
depends_on: [grh_adele_of_local_mem_integral_off, grh_mem_ohat_iff]
uses_definitions: [grh_adele_of_local, grh_eval_places, grh_fin_place, grh_integral_off, grh_loc_int_2, grh_loc_prod_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "locProd_O_eq_map_evalPlaces"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "49-50"
---

## Statement

Let $`E`$ be a number field and let $`S`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$. Write $`\widehat{\mathcal{O}}_E`$ for the subring of finite adeles of $`E`$ that are integral at every finite place. The integral subring $`O = \prod_{w \in S} \mathcal{O}_{E,w}`$ of $`\mathrm{LocProd}(S)`$ [↗](../definitions/grh_loc_prod_2.md), where $`\mathcal{O}_{E,w}`$ [↗](../definitions/grh_loc_int_2.md) is the valuation ring of the completion of $`E`$ at $`w`$, equals the image of $`\widehat{\mathcal{O}}_E`$ under the projection $`\mathrm{evalPlaces}_S`$ [↗](../definitions/grh_eval_places.md).

## Proof

If $`y \in \widehat{\mathcal{O}}_E`$, then $`\mathrm{evalPlaces}_S(y) \in O`$ by [integrality on and off](../assets/grh_mem_ohat_iff.md) $`S`$. Conversely, given $`x \in O`$, its [extension by zero](../definitions/grh_adele_of_local.md) $`y = \mathrm{adeleOfLocal}_S(x)`$ satisfies $`\mathrm{evalPlaces}_S(y) = x \in O`$. By the off-$`S`$ [membership lemma](../assets/grh_adele_of_local_mem_integral_off.md), $`y`$ belongs to $`\mathrm{integralOff}(S)`$ [↗](../definitions/grh_integral_off.md). Hence $`y \in \widehat{\mathcal{O}}_E`$ and $`x`$ lies in the image.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L49-L50)

```lean
lemma locProd_O_eq_map_evalPlaces : O = (Ô E).map (evalPlaces S) := by ext x; simp; grind
  [mem_Ô_iff, adeleOfLocal_mem_integralOff S x, evalPlaces_adeleOfLocal]
```
