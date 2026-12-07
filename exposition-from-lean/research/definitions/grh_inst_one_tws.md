---
type: definition
title: "Trivial m-fold twist"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_m_fold_twist, grh_data_twist, grh_inst_one_twist]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.instOneTws"
  module: "New.Exchange.LValueRatio"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LValueRatio.lean"
  lines: "34-34"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$, the distinguished element $`1`$ among the $`m`$-fold [twists](../definitions/grh_m_fold_twist.md) has the [trivial twist](grh_inst_one_twist.md) as its underlying [twist](../definitions/grh_data_twist.md). Its automorphic character is trivial, its place set is $`Q=\varnothing`$, and its tame character $`\psi_w`$ is trivial at every finite place $`w`$. For each integer $`1\le n\le m`$, the condition $`\psi_w^n\ne 1`$ for every $`w\in Q`$ holds because $`Q`$ is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LValueRatio.lean#L34-L34)

```lean
noncomputable instance Data.instOneTws (D : Data P) : One D.MFoldTwist := ⟨1, nofun⟩
```
