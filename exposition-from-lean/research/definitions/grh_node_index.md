---
type: definition
title: "Basis Index Type of a Grid Node"
status: draft
depends_on: [grh_data_node, grh_grid_index, grh_parameters_2, grh_data_2, grh_row_index, grh_bessel_index, grh_block_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.NodeIndex"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "99-99"
  statement_hash: "4b78fc72fa61"
  proof_hash: "069dec5f3ab6"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) and $`D`$ an [admissible data record](grh_data_2.md) for $`P`$. A [node](grh_data_node.md) is a triple $`p=(z,i,j)\in\mathcal N`$ with $`z\in\{\mathsf{false},\mathsf{true}\}`$ and $`i,j\in\mathbb N`$. It denotes $`V_{i,j}`$ when $`z=\mathsf{false}`$ and $`Z_{j,i}`$ when $`z=\mathsf{true}`$. We write $`I_p=I_z(i,j)`$ for the basis index set of $`p`$; it is the [index set of the grid node](grh_grid_index.md) $`(z,i,j)`$, with no bounds on $`i`$ or $`j`$.

Write $`\epsilon`$ for $`0`$ when $`z=\mathsf{false}`$ and $`1`$ when $`z=\mathsf{true}`$, and set $`t=5r`$, where $`r`$ is the row rank of $`D`$. Let $`I_Y`$ be the [row index set](grh_row_index.md), the basis index set of $`Y_0`$, defined as the [Bessel basis index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ of the shape of $`D`$. Write $`S\sqcup T^{\sqcup k}`$ for the [set obtained](grh_block_index.md) from $`S`$ by adjoining $`k`$ disjoint copies of $`T`$. Its recursion is $`S\sqcup T^{\sqcup 0}=S`$ and $`S\sqcup T^{\sqcup(k+1)}=(S\sqcup T^{\sqcup k})\sqcup T`$, where $`\sqcup`$ is the tagged disjoint union. With $`[q]=\{0,\ldots,q-1\}`$, the defining formula is

```math
I_z(i,j)
= \Bigl(\bigl(I_Y\sqcup\mathbf 1^{\sqcup\epsilon}\bigr)\sqcup[t+\epsilon]^{\sqcup i}\Bigr)\sqcup[\max\{t-\epsilon,0\}]^{\sqcup j}.
```

Here $`\mathbf 1`$ is the one-element set, and $`[q]`$ consists of the natural numbers strictly less than $`q`$. The maximum expresses subtraction in $`\mathbb N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L99-L99)

```lean
/-- The basis index set `Data.GridIndex` of the grid node p = (z, i, j). -/
abbrev NodeIndex (p : Node) := D.GridIndex p.1 p.2.1 p.2.2
```
