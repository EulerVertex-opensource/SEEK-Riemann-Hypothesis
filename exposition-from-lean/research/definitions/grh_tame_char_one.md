---
type: definition
title: "Trivial tame character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_data_tame_char, grh_inst_one_twist]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.TameChar.one"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "206-206"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$, the trivial [tame character](../definitions/grh_data_tame_char.md) is obtained as the underlying tame character of the [trivial twist](../definitions/grh_inst_one_twist.md) $`1 \in D.\mathrm{Twist}`$ (with trivial automorphic character $`1`$, empty place set $`Q = \emptyset`$, and trivial tame part $`1`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L206-L206)

```lean
abbrev TameChar.one {D} : @TameChar P D := Twist.toTameChar 1
```
