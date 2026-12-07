---
type: definition
title: "The block index type of Y_j"
status: draft
depends_on: [grh_row_index, grh_data_t, grh_block_index, grh_parameters_2, grh_data_2, grh_data_shape, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.Y"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "270-270"
  statement_hash: "b0519755102f"
  proof_hash: "3e777426318e"
uses_definitions: []
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P`$, [admissible data](grh_data_2.md) $`D`$ for $`P`$, and each $`j\in\mathbb N`$, we write $`I_{Y_j}`$ for the index set consisting of the row index set $`R=I_{\mathrm{Bessel}}`$ of the [shape](grh_data_shape.md) $`\mathrm{shape}`$ of $`D`$ (its [Bessel index set](grh_bessel_index.md), which is the set $`I_Y`$ of [row indices](grh_row_index.md)), followed by $`j`$ disjoint blocks, each indexed by $`\mathrm{Fin}(5r)`$, where $`r`$ is the row rank.

Precisely, put $`t=5r`$ (the [parameter](grh_data_t.md) $`t`$) and define
```math
I_{Y_0}=R,\qquad I_{Y_{j+1}}=I_{Y_j}\sqcup\mathrm{Fin}(t)\quad(j\in\mathbb N).
```
Here $`\sqcup`$ is the tagged disjoint union, and $`\mathrm{Fin}(t)=\{k\in\mathbb N:k< t\}`$, which is empty when $`t=0`$. Thus the unions are recursively left-associated; $`I_{Y_j}`$ is the [iterated disjoint union](grh_block_index.md) $`R\sqcup\mathrm{Fin}(t)^{\sqcup j}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L270-L270)

```lean
abbrev Y := BlockIndex D.RowIndex (Fin D.t) j
```
