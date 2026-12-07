---
type: definition
title: "Two-block carrier index type"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.CarrierIndex"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "33-33"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$ with lift count $`m`$, the carrier index set is the disjoint-union index set
```math
\mathrm{Fin}(2m) \oplus \mathrm{Fin}(m),
```
of cardinality $`3m`$, indexing the Hermitian space of signature $`(2m,m)`$ on which the [carrier form](../definitions/grh_carrier_form.md) lives.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L33-L33)

```lean
abbrev CarrierIndex {P : Parameters} (D : Data P) := Fin (2 * D.m) ⊕ Fin D.m
```
