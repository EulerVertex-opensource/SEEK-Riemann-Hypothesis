---
type: definition
title: "Truncated half-count of lifts"
status: draft
depends_on: [grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.ϱ"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "252-252"
  statement_hash: "2c7692036680"
  proof_hash: "d404208cd221"
uses_definitions: []
---

## Statement

For any [admissible parameters](grh_parameters_2.md) $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$, we write $`\varrho`$ for the natural number obtained from the number of lifts $`m\in\mathbb N`$ of $`D`$ by natural-number division and subtraction, so division rounds down and subtraction is truncated at zero:
```math
\varrho:=\max\left\{\left\lfloor\frac{m}{2}\right\rfloor-1,\,0\right\}\in\mathbb N.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L252-L252)

```lean
def ϱ := D.m / 2 - 1
```
