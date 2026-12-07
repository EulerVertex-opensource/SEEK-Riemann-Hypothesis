---
type: definition
title: "Index set for the lifts"
status: draft
depends_on: [grh_data_2, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.LiftIndex"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "228-228"
  statement_hash: "2ab9de1b78c0"
  proof_hash: "e95bf37204e5"
uses_definitions: []
---

## Statement

For fixed [admissible data](grh_data_2.md) $`D`$ for [admissible parameters](grh_parameters_2.md) $`P`$, with number of theta lifts $`m`$, the lift indices are the natural numbers between $`1`$ and $`m`$, inclusive. We write
```math
J_{\mathrm{lift}} := \{j\in\mathbb N\mid 1\le j\ \text{and}\ j\le m\}.
```
Here $`\mathbb N`$ includes $`0`$; the set is empty if $`m=0`$. An element is a natural number $`j`$ satisfying these two inequalities.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L228-L228)

```lean
abbrev LiftIndex := Set.Icc 1 D.m
```
