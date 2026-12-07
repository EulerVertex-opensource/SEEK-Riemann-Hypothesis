---
type: definition
title: "Openness of a subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Subgroup.IsOpen"
  module: "Lib.General.Analysis.OstrowskiTaussky"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/OstrowskiTaussky.lean"
  lines: "45-46"
---

## Statement

Let $`G`$ be a group equipped with a topology, and let $`U \subseteq G`$ be a subgroup. Such a subgroup is open exactly when its underlying subset is open in the given topology.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/OstrowskiTaussky.lean#L45-L46)

```lean
@[to_additive] protected abbrev Subgroup.IsOpen {G} [Group G] [TopologicalSpace G]
  (U : Subgroup G) := @IsOpen G _ U
```
