---
type: lemma
title: "Extension by zero is integral outside the chosen finite places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_adele_of_local, grh_fin_place, grh_integral_off, grh_loc_prod_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "adeleOfLocal_mem_integralOff"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "40-41"
---

## Statement

Let $`E`$ be a number field, let $`S`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$, and let $`x \in \mathrm{LocProd}(S)`$ be an element of the [finite local product](../definitions/grh_loc_prod_2.md). Then its [extension by zero](../definitions/grh_adele_of_local.md) $`\mathrm{adeleOfLocal}_S(x)`$ lies in $`\mathrm{integralOff}(S)`$ [↗](../definitions/grh_integral_off.md).

## Proof

For every finite place $`w \notin S`$, the $`w`$-component of $`\mathrm{adeleOfLocal}_S(x)`$ is $`0`$, which belongs to the local ring of integers $`\mathcal{O}_{E,w}`$. Hence $`\mathrm{adeleOfLocal}_S(x) \in \mathrm{integralOff}(S)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L40-L41)

```lean
@[simp] lemma adeleOfLocal_mem_integralOff x :
  adeleOfLocal S x ∈ integralOff S := by simp_all [integralOff, ↓evalAt_adeleOfLocal_of_notMem]
```
