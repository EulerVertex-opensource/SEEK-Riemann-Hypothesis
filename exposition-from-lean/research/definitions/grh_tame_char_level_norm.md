---
type: definition
title: "Level norm of a tame character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_data_tame_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.TameChar.levelNorm"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "195-195"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$ and a [tame character](../definitions/grh_data_tame_char.md) $`\vartheta`$ of $`D`$ with finite place set $`Q`$, the level norm of $`\vartheta`$ is the product of the residue-field cardinalities of the places in $`Q`$:
```math
\prod_{w \in \vartheta.Q} q_w.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L195-L195)

```lean
abbrev TameChar.levelNorm {D} (ϑ : @TameChar P D) := ∏ w ∈ ϑ.Q, w.q
```
