---
type: definition
title: "The natural number $N_1$ attached to admissible data"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_parameters_n1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.N₁"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "69-69"
  statement_hash: "59259dfe0de7"
  proof_hash: "f20ce6c347da"
uses_definitions: []
---

## Statement

For each [admissible parameter pair](grh_parameters_2.md) $`P`$ and each [admissible datum](grh_data_2.md) $`D`$ over $`P`$, let $`N_0\in\mathbb N`$ be the base parameter of $`P`$ and let $`s\in\mathbb N`$ be the exponent stored in $`D`$. We write $`N_1`$ for the natural number given by the [cyclotomic order](grh_parameters_n1.md) of $`P`$ at stage $`s`$:

```math
N_1=N_0\,3^{\ell_3(s)+5}\,2^s,
```

where $`\ell_3(s)=\lfloor\log_3 s\rfloor`$ for $`s\ge 1`$. At $`s=0`$, the natural-number logarithm is $`\ell_3(0)=0`$, so the formula gives $`N_1=243N_0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L69-L69)

```lean
/-- The natural number N₁ = 3^c 2^s N₀ (`Parameters.N₁`) for the exponent s of the data. -/
abbrev N₁ := P.N₁ D.s
```
