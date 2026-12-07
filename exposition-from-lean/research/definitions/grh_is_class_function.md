---
type: definition
title: "Complex-valued class function on a group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsClassFunction"
  module: "Lib.General.Combinatorics.Average"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Combinatorics/Average.lean"
  lines: "89-89"
---

## Statement

Let $`G`$ be a group and $`f : G \to \mathbb{C}`$ a complex-valued function. The function is a class function exactly when it is invariant under conjugation.
```math
f(x g x^{-1}) = f(g) \qquad \text{for all } g, x \in G.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Combinatorics/Average.lean#L89-L89)

```lean
@[simp] abbrev IsClassFunction := ∀ g x, f (x * g * x⁻¹) = f g
```
