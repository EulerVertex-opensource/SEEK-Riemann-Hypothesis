---
type: definition
title: "Sign function for the padded space"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_lift_index, grh_signs_w, grh_pad_index, grh_row_index]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.padSigns"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "81-81"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$ and a [lift index](../definitions/grh_lift_index.md) $`j`$ ($`1\le j\le m`$), the padded sign function at $`j`$ is the map on the disjoint union of the [row index set](../definitions/grh_row_index.md) $`I_Y`$ and $`\mathrm{PadIndex}(j)`$ (where $`\mathrm{PadIndex}(j)`$ is the [padding index set](../definitions/grh_pad_index.md)) given by the [signs](../definitions/grh_signs_w.md) of $`W_j`$ on $`I_Y`$, $`-1`$ on the first padding block $`\mathrm{Fin}(j)`$, and $`+1`$ on the second padding block $`\mathrm{Fin}(2m + (m - j))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L81-L81)

```lean
abbrev padSigns := (D.signsW j ⊕ᵥ (-1 ⊕ᵥ 1) : _ ⊕ PadIndex j → _)
```
