---
type: definition
title: "Cyclotomic conductor of admissible data"
status: draft
depends_on: [grh_data_n1, grh_parameters_2, grh_data_2, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.cycloConductor"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "75-75"
  statement_hash: "d53f54e67156"
  proof_hash: "3494c64079a5"
uses_definitions: []
---

## Statement

For any [admissible parameter pair](grh_parameters_2.md) $`P`$ and any [admissible datum](grh_data_2.md) $`D`$ over $`P`$, let $`s\in\mathbb N`$ be the exponent of $`D`$, and let $`N_0`$ and $`d`$ be the natural-number parameters of $`P`$. Write $`N_1`$ for the [natural number](grh_data_n1.md) $`N_1`$ attached to $`D`$, so that $`N_1=N_0\,3^{\lfloor\log_3s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](grh_tower_deg.md). We write $`N_1d`$ for the cyclotomic conductor of $`D`$, the natural number

```math
N_1d=N_0\,3^{\lfloor\log_3s\rfloor+5}2^s\,d.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L75-L75)

```lean
/-- The natural number N₁d; the field E embeds in the cyclotomic field of that order. -/
protected abbrev cycloConductor := D.N₁ * P.d
```
