---
type: lemma
title: "The rank plus six is at most five times the rank"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_t, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.r_add_six_le_t"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "207-207"
  statement_hash: "2b0492fee43f"
  proof_hash: "8cd6e7028b5f"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, let $`r\in\mathbb N`$ be the row rank of $`D`$ and $`t=5r\in\mathbb N`$. Then $`r+6\le t`$.

## Proof

By the definition of admissible data, there is an $`e\in\mathbb N`$ such that $`r=3^{e+1}=3\cdot 3^e`$. Since $`3^e`$ is a positive integer, $`r\ge 3`$. Thus $`4r\ge 12\ge 6`$. Adding $`r`$ gives $`r+6\le r+4r=5r=t`$, where the last equality is the definition of $`t`$ [↗](../definitions/grh_data_t.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L207-L207)

```lean
lemma r_add_six_le_t : D.r + 6 ≤ D.t := by grind [D.r_pow]
```
