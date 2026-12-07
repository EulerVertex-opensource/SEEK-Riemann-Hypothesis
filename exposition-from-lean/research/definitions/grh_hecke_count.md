---
type: definition
title: "Hecke count of admissible data"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_data_k]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.heckeCount"
  module: "New.Rows.Separation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Separation.lean"
  lines: "47-47"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$ with lift count $`m`$ and [rank parameter](../definitions/grh_data_k.md) $`k`$, the Hecke count is the natural number
```math
7\lfloor m/2 \rfloor + \lfloor k/2 \rfloor.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/Separation.lean#L47-L47)

```lean
def Data.heckeCount {P} (D : Data P) := 7 * (D.m / 2) + D.k / 2
```
