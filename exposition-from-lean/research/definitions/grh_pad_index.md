---
type: definition
title: "Index set for the two padding blocks"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_lift_index]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.PadIndex"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "74-74"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$ with lift count $`m`$ and a [lift index](../definitions/grh_lift_index.md) $`j`$ ($`1\le j\le m`$), the padding index set at $`j`$ is the disjoint union
```math
\mathrm{Fin}(j) \oplus \mathrm{Fin}\bigl(2m + (m - j)\bigr),
```
of total cardinality $`3m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L74-L74)

```lean
abbrev PadIndex := Fin j ⊕ Fin (2 * D.m + (D.m - j))
```
