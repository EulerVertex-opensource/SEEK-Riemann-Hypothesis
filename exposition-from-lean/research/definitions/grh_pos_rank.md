---
type: definition
title: "Positive rank at index $j$"
status: draft
depends_on: [grh_data_k, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.posRank"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "119-119"
  statement_hash: "452d3ca866ad"
  proof_hash: "ff24bcbf6dea"
uses_definitions: []
---

## Statement

For each [parameter record](grh_parameters_2.md) $`P`$, each [admissible datum](grh_data_2.md) $`D`$ for $`P`$, and each $`j\in\mathbb N`$, the positive rank at index $`j`$ is the natural number

```math
\max\{k+j-1,0\},\qquad k=\max\{r+1-m,0\}.
```

Here $`r`$ and $`m`$ are the natural numbers stored in $`D`$, and $`k`$ is the [rank](grh_data_k.md) of $`D`$. We write $`\max\{k+j-1,0\}`$ for this quantity. Each maximum expresses natural-number subtraction truncated at zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L119-L119)

```lean
/-- The natural number k + j − 1, the number of positive basis vectors of W_j. -/
abbrev posRank := D.k + j - 1
```
