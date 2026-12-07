---
type: definition
title: "Small-form value space (complex-valued functions on chosen standard fillings for $V^\\circ$)."
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_lift_index, grh_weyl_index, grh_small_index, grh_untwisted_aux_pair]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "SmallFormValues"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "21-22"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$ and $`j`$ a [lift index](../definitions/grh_lift_index.md) ($`1\le j\le D.m`$). The small-form value space at $`j`$ consists of all functions
```math
\mathrm{WeylIndex}\bigl(D.\mathrm{SmallIndex},\,(\mathrm{untwistedAuxPair}_D(j)).\mathrm{colsMinus}\bigr) \longrightarrow \mathbb C,
```
where $`\mathrm{WeylIndex}`$ is the [Weyl index set](../definitions/grh_weyl_index.md) of chosen standard fillings, $`D.\mathrm{SmallIndex}`$ is the [index set](../definitions/grh_small_index.md) of $`V^\circ`$, and $`(\mathrm{untwistedAuxPair}_D(j)).\mathrm{colsMinus}`$ is the negative-sign column-count weight of the [untwisted auxiliary pair](../definitions/grh_untwisted_aux_pair.md) at $`j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/ComparisonForms.lean#L21-L22)

```lean
@[implicit_reducible] def SmallFormValues :=
  WeylIndex D.SmallIndex (untwistedAuxPair j).colsMinus → ℂ
```
