---
type: definition
title: "The enlarged index set"
status: draft
depends_on: [grh_row_index, grh_data_2, grh_lift_index, grh_parameters_2]
uses_definitions: [grh_row_index, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.BigIndex"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "77-77"
  statement_hash: "cb5cca73f8b0"
  proof_hash: "289c268b78dd"
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P`$, [admissible data](grh_data_2.md) $`D`$ for $`P`$, and a [lift index](grh_lift_index.md) $`j\in J_{\mathrm{lift}}`$, write $`m=m_D`$ for the number of theta lifts of $`D`$. The enlarged index set is the tagged disjoint union of the [row index set](grh_row_index.md) $`I_Y`$, the two padding blocks, and the index set of the definite space, with the indicated parenthesization.

```math
\mathcal I''_D(j)
:=\left(I_Y\sqcup
\left(\mathrm{Fin}(j)\sqcup\mathrm{Fin}\bigl(2m+\max(m-j,0)\bigr)\right)\right)
\sqcup\mathrm{Fin}(6m+1).
```

Here $`j`$ in numerical expressions denotes its natural-number value, $`\mathrm{Fin}(n)=\{k\in\mathbb N:k< n\}`$, and $`\sqcup`$ retains distinct tags for its two summands. The term $`\max(m-j,0)`$ uses natural-number subtraction as in item 7 of the [total-function conventions](grh_formalization_conventions.md). The inclusion of $`I_Y`$ is the composite of the two left injections.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L77-L77)

```lean
abbrev BigIndex := (D.RowIndex ⊕ PadIndex j) ⊕ D.FlatIndex
```
