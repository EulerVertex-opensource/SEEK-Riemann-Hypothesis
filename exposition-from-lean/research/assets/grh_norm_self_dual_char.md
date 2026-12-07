---
type: lemma
title: "The self-dual additive character has unit complex norm"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_filling_2, grh_self_dual_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Filling.norm_selfDualChar"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "80-80"
---

## Statement

Let $`E`$ be a CM field, $`S`$ a [filling](../definitions/grh_filling_2.md) over $`E`$, and $`x\in\mathbb A_{E,f}`$ a finite adele. Then the [self-dual additive character](../definitions/grh_self_dual_char.md) $`\psi_S`$ of $`S`$ satisfies
```math
|\psi_S(x)| = 1.
```

## Proof

By construction, $`\psi_S`$ takes values in the unit circle $`S^1 \subset \mathbb C`$, so every value has complex norm $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L80-L80)

```lean
@[simp] lemma norm_selfDualChar : ‖S.selfDualChar x‖ = 1 := norm_coe _
```
