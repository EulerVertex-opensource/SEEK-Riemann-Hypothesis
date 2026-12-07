---
type: definition
title: "Coercion from m-fold twists to twists"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_m_fold_twist, grh_data_twist]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.instCoeTwsTwist"
  module: "New.Exchange.LValueRatio"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LValueRatio.lean"
  lines: "36-36"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$, the canonical map from the set $`\mathrm{Twist}^{(m)}`$ of $`m`$-fold [twists](../definitions/grh_m_fold_twist.md) to the set $`\mathrm{Twist}`$ of [twists](../definitions/grh_data_twist.md) sends each $`m`$-fold twist to its underlying twist, forgetting the additional power condition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LValueRatio.lean#L36-L36)

```lean
instance Data.instCoeTwsTwist (D : Data P) : Coe D.MFoldTwist D.Twist := ⟨MFoldTwist.toTwist⟩
```
