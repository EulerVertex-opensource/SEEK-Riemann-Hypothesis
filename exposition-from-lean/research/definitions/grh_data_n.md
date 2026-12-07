---
type: definition
title: "The rank n_j = k + j(t+1)"
status: draft
depends_on: [grh_data_k, grh_data_t, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.n"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "116-116"
  statement_hash: "adbb767a185e"
  proof_hash: "06fb92c83043"
uses_definitions: []
---

## Statement

For an [admissible datum](grh_data_2.md) $`D`$ over an admissible parameter pair $`P`$ and a natural number $`j`$, the rank $`n_j`$ is the natural number $`k + j\,(t+1)`$, where $`k = r + 1 - m`$ (truncated subtraction) and $`t = 5r`$ are formed from $`D`$.

**Definition.** Let $`P`$ be an admissible parameter pair, $`D`$ an admissible datum over $`P`$, and $`j\in\mathbb N`$. We write $`n_j`$ for the rank at stage $`j`$:

```math
n_j \;:=\; k + j\,(t + 1) \in \mathbb{N},
```

where $`k`$ is the [rank](grh_data_k.md) $`k`$ of $`D`$ and $`t`$ is the [natural number](grh_data_t.md) $`t`$ of $`D`$, given by

```math
k = (r + 1) - m \quad (\text{truncated subtraction in } \mathbb{N}),\qquad t = 5\,r.
```

Hence $`n_j = ((r+1) - m) + j\,(5r+1)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L116-L116)

```lean
def n := D.k + j * (D.t + 1)
```
