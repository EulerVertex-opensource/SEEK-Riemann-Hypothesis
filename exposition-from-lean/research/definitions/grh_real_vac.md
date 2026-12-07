---
type: definition
title: "Gaussian Vacuum Function on a Finite Complex Coordinate Space"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "realVac"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "30-30"
---

## Statement

Let $`\iota`$ be a finite index set. The Gaussian vacuum function $`\mathrm{realVac} : \mathbb{C}^\iota \to \mathbb{C}`$ sends a vector $`x \in \mathbb{C}^\iota`$ to

```math
\mathrm{realVac}(x) = \exp\!\left(-\frac{x^* \cdot x}{2}\right) = \exp\!\left(-\frac{1}{2}\sum_{i \in \iota} |x_i|^2\right).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L30-L30)

```lean
def realVac := (-(star x ⬝ᵥ x) / 2).exp
```
