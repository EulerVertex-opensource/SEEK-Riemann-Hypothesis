---
type: definition
title: "Index set of the definite space"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.FlatIndex"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "36-36"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$ with lift count $`m`$, the flat index set $`F`$ is the finite index set $`\mathrm{Fin}(6m + 1)`$ of the definite Hermitian space $`I^\flat = I_{6m+1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L36-L36)

```lean
abbrev FlatIndex {P : Parameters} (D : Data P) := Fin (6 * D.m + 1)
```
