---
type: definition
title: "Trivial twist"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_data_twist]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "instance at New/Seesaw/IndexTypes.lean:201"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "201-201"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$, the trivial [twist](../definitions/grh_data_twist.md) $`1`$ has trivial automorphic character $`1`$, empty finite place set $`Q = \emptyset`$, and trivial tame part $`\psi = 1`$ (so all support, conjugation-disjointness, coprimality, and nontriviality-on-$`Q`$ conditions hold trivially).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L201-L201)

```lean
instance : One D.Twist := by use! 1, ∅, 1, .one <;> simp
```
