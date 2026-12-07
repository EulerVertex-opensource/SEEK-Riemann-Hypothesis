---
type: definition
title: "Coercion from twists to tame characters"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_data_twist, grh_data_tame_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "instance at New/Seesaw/IndexTypes.lean:203"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "203-203"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$, the canonical coercion sends a [twist](../definitions/grh_data_twist.md) to its underlying [weight-zero tame character](../definitions/grh_data_tame_char.md), forgetting the requirement that the tame part be nontrivial at every place in $`Q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L203-L203)

```lean
instance : Coe D.Twist D.TameChar := ⟨Twist.toTameChar⟩
```
