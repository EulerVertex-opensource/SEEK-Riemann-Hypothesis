---
type: lemma
title: "Evenness of the admissible data parameter m"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.m_even"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "30-30"
---

## Statement

For any [admissible datum](../definitions/grh_data_2.md) $`D`$, the lift-count parameter $`m`$ of $`D`$ is even.

## Proof

By the power condition in the definition of admissible data, $`m = 2^{\nu+1}`$ for some $`\nu\in\mathbb N`$, so $`2\mid m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L30-L30)

```lean
lemma m_even : Even D.m := by grind [D.m_pow]
```
