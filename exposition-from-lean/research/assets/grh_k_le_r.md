---
type: lemma
title: "The rank is at most r"
status: draft
source:
  kind: note
depends_on: [grh_le_m]
uses_definitions: [grh_data_k, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.k_le_r"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "141-141"
  statement_hash: "f5321a736f6e"
  proof_hash: "6d49e8d77049"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, let $`m`$ (the number of theta lifts) and $`r`$ (the row rank) be its natural-number components. Then the [rank](../definitions/grh_data_k.md) $`k`$ of $`D`$ satisfies $`k\le r`$, where $`k=\max\{r+1-m,0\}`$ by the convention for subtraction in $`\mathbb N`$.

## Proof

The [lower bound](grh_le_m.md) $`m\ge10^4`$ gives $`m\ge 1`$. Thus $`r+1-m\le r`$ in integer arithmetic. Since $`r`$ is a natural number, we also have $`0\le r`$. Taking the maximum of the two quantities bounded by $`r`$ gives
```math
k=\max\{r+1-m,0\}\le r.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L141-L141)

```lean
lemma k_le_r : D.k ≤ D.r := by grind [le_m]
```
