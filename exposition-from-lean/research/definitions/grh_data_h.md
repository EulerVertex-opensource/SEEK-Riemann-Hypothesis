---
type: definition
title: "Gap of the admissible data"
status: draft
depends_on: [grh_data_h2, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.h"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "95-95"
  statement_hash: "56193cac0e57"
  proof_hash: "75aa10f519a6"
uses_definitions: []
---

## Statement

For each [admissible parameter pair](grh_parameters_2.md) $`P`$ and each [admissible datum](grh_data_2.md) $`D`$ over $`P`$, let $`r\in\mathbb N`$ be the row rank of $`D`$. We write $`h\in\mathbb N`$ for the gap, twice the [half-gap](grh_data_h2.md) $`h_2=r^8`$:

```math
h=2h_2=2\,r^8.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L95-L95)

```lean
/-- The gap h = 2h₂, twice the half-gap h₂ = r⁸ of the data. -/
def h := 2 * D.h₂
```
