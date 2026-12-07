---
type: lemma
title: "Evenness of the rank of admissible data"
status: draft
source:
  kind: note
depends_on: [grh_r_odd, grh_m_even, grh_k_pos]
uses_definitions: [grh_data_2, grh_data_k]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.k_even"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "201-201"
---

## Statement

For any [admissible datum](../definitions/grh_data_2.md) $`D`$, the [rank parameter](../definitions/grh_data_k.md) $`k = (r + 1) - m`$ of $`D`$ is even.

## Proof

Since $`r`$ is [odd](grh_r_odd.md), $`r+1`$ is even; since $`m`$ is [even](grh_m_even.md) and $`k > 0`$ [↗](grh_k_pos.md) (so $`m \le r+1`$ and the natural-number subtraction is exact), $`k = r + 1 - m`$ is even.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L201-L201)

```lean
lemma k_even : Even D.k := by grind
```
