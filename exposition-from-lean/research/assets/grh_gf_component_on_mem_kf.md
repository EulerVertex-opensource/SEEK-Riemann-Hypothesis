---
type: lemma
title: "Component truncation preserves the integral subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_kf_iff]
uses_definitions: [grh_component_on, grh_fin_place, grh_gf, grh_kf, grh_kw]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Gf.componentOn_mem_Kf"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "105-106"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, let $`S`$ be a set of [finite places](../definitions/grh_fin_place.md) of $`E`$, and let $`g \in`$ $`G_f(E, n)`$ [↗](../definitions/grh_gf.md). If $`g \in`$ $`K_f(E, n)`$ [↗](../definitions/grh_kf.md), then the [component truncation](../definitions/grh_component_on.md) $`\mathrm{componentOn}(n, S)(g)`$ also lies in $`K_f(E, n)`$.

## Proof

By the [local characterization](../assets/grh_mem_kf_iff.md) of $`K_f`$, we must check that $`(\mathrm{componentOn}(n, S)(g))_{w'} \in`$ $`K_{w'}`$ [↗](../definitions/grh_kw.md) for every finite place $`w'`$. If $`w' \in S \cup \bar{S}`$, this component equals $`g_{w'} \in K_{w'}`$; otherwise it equals $`1 \in K_{w'}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L105-L106)

```lean
lemma Gf.componentOn_mem_Kf : g ∈ Kf .. →
  componentOn n S g ∈ Kf .. := by grind [atPlace_componentOn]
```
