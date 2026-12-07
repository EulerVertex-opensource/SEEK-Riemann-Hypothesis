---
type: definition
title: "Rank difference of an auxiliary pair"
status: draft
depends_on: [grh_aux_pair_2, grh_cm_type_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "AuxPair.rankDiff"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "178-178"
  statement_hash: "65cdd2d3570e"
  proof_hash: "4c9c403fb763"
uses_definitions: []
---

## Statement

For a CM number field $`E`$ with a [CM type](grh_cm_type_2.md), finite index sets $`r`$ and $`n`$, and an [auxiliary pair](grh_aux_pair_2.md) $`O`$ for $`E`$, $`r`$, $`n`$, we write $`\Delta_O`$ for its natural-number rank difference:
```math
\Delta_O:=|n|-_{\mathbb N}|r|=\max\{|n|-|r|,0\}\in\mathbb N,
```
where $`|r|`$ and $`|n|`$ are the finite cardinalities and $`-_{\mathbb N}`$ denotes subtraction truncated at zero (the auxiliary pair is required to satisfy $`|r|<|n|`$, so this is the ordinary positive difference).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L178-L178)

```lean
abbrev rankDiff (_ : AuxPair E r n) := card n - card r
```
