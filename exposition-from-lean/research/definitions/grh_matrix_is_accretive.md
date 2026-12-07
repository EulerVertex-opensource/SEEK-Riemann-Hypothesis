---
type: definition
title: "Accretivity of a complex matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Matrix.IsAccretive"
  module: "Lib.General.LinearAlgebra.HaarUnique"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HaarUnique.lean"
  lines: "18-18"
---

## Statement

Let $`\iota`$ be an arbitrary index type and let $`A \in M_\iota(\mathbb{C})`$ be a square complex matrix. Write $`A^*`$ for the conjugate transpose of $`A`$. The matrix $`A`$ is *accretive* if and only if $`H=A+A^*`$ is positive definite. Since $`H^*=H`$, this means that for every nonzero finitely supported family $`x:\iota\to\mathbb C`$ with support $`S`$, the sum

```math
\sum_{i\in S}\sum_{j\in S}\overline{x_i}\,H_{ij}\,x_j
```

is a strictly positive real number.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HaarUnique.lean#L18-L18)

```lean
def Matrix.IsAccretive (A : Matrix ι ι ℂ) := (A + Aᴴ).PosDef
```
