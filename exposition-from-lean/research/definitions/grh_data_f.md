---
type: definition
title: "Number of infinite places of the field attached to admissible data"
status: draft
depends_on: [grh_data_e, grh_parameters_2, grh_data_2, grh_parameters_n1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.f"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "72-72"
  statement_hash: "627bc3357093"
  proof_hash: "eef13d1a9922"
uses_definitions: [grh_num_inf_places]
---

## Statement

For any [admissible parameter pair](grh_parameters_2.md) $`P`$ and any [admissible datum](grh_data_2.md) $`D`$ over $`P`$, let $`s\in\mathbb N`$ be the exponent of $`D`$. The [attached field](grh_data_e.md) $`E=E_s`$ is obtained from $`K=\mathbb Q(i\sqrt d)`$ by adjoining a primitive root of unity of order $`N_1`$, the [cyclotomic order](grh_parameters_n1.md) of $`P`$ at stage $`s`$. We write $`f`$ for the number of infinite places of $`E`$, the natural number

```math
f=\bigl|V_E^\infty\bigr|.
```

This counts each real embedding once and each conjugate pair of nonreal embeddings once.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L72-L72)

```lean
/-- The number of infinite places of the field E attached to the data. -/
abbrev f := numInfPlaces D.E
```
