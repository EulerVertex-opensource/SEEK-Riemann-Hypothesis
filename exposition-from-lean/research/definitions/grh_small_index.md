---
type: definition
title: "Index set of $V^\\circ$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_row_index, grh_data_t]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.SmallIndex"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "39-39"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$ with [row index set](../definitions/grh_row_index.md) $`I_Y`$ of size $`r`$, lift count $`m`$, and [auxiliary rank parameter](../definitions/grh_data_t.md) $`t=5r`$, the small index set $`S`$ is the disjoint-union index set

```math
I_Y \sqcup \mathrm{Fin}(t - 9m - 1 - r)
```

(with truncated natural-number subtraction), indexing the Hermitian space $`V^\circ`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L39-L39)

```lean
abbrev SmallIndex {P : Parameters} (D : Data P) := D.RowIndex ⊕ Fin (D.t - 9 * D.m - 1 - D.r)
```
