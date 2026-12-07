---
type: definition
title: "The natural number $N_*$ associated with admissible data"
status: draft
depends_on: [grh_data_t]
uses_definitions: [grh_data_f, grh_data_t]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.nStar"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "33-33"
  statement_hash: "ad94eb819657"
  proof_hash: "8711f45e812f"
---

## Statement

For each [parameter record](grh_parameters_2.md) $`P`$ and each [admissible datum](grh_data_2.md) $`D`$ over $`P`$, let $`r\in\mathbb N`$ be the row rank of $`D`$ and set $`t=5r`$ [↗](grh_data_t.md). Let $`s\in\mathbb N`$ be the exponent of $`D`$. The [attached field](grh_data_e.md) $`E=E_s`$ is the cyclotomic extension of the [base field](grh_parameters_k.md) $`K_P`$ obtained by adjoining a primitive root of unity of order $`N_1(P,s)`$ [↗](grh_parameters_n1.md). Let $`f=\bigl|V_E^\infty\bigr|`$ be the [number of infinite places](grh_data_f.md) of $`E`$. Define

```math
N_*(D)=f\,(2t^3)\in\mathbb N.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L33-L33)

```lean
/-- The natural number N_* = 2ft³, where f is the number of infinite places of E and t = 5r. -/
noncomputable abbrev nStar := D.f * (2 * D.t ^ 3)
```
