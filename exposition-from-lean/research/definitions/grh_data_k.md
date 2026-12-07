---
type: definition
title: "The rank k = r − m + 1 of admissible data"
status: draft
depends_on: [grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.k"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "82-82"
  statement_hash: "4cd59a0f0a53"
  proof_hash: "4f0f080484dc"
uses_definitions: []
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md) and $`D`$ an [admissible datum](grh_data_2.md) over $`P`$, with row rank $`r\in\mathbb N`$ and number of theta lifts $`m\in\mathbb N`$. We write $`k`$ for the rank of $`D`$, the natural number

```math
k := (r + 1) - m,
```

where $`r+1`$ is computed in $`\mathbb{N}`$ and the subtraction is truncated natural-number subtraction, so $`k = r + 1 - m`$ if $`m \le r + 1`$ and $`k = 0`$ otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L82-L82)

```lean
def k := D.r + 1 - D.m
```
