---
type: definition
title: "Diagonal complex matrix with integer entries"
status: draft
source:
  kind: note
  location: "Appendix A, item A.61 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "intDiagonal"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "15-15"
---

## Statement

For a finite index type $`n`$ and an integer weight vector $`w : n \to \mathbb{Z}`$, $`\mathrm{diag}_{\mathbb{C}}(w)`$ is the $`n \times n`$ complex diagonal matrix whose $`i`$-th diagonal entry is the integer $`w_i`$ viewed in $`\mathbb{C}`$.

Precisely, with $`n`$ a finite type, for every $`w : n \to \mathbb{Z}`$,

```math
\mathrm{diag}_{\mathbb{C}}(w) := \mathrm{diag}(w_i)_{i \in n} \in M_n(\mathbb{C}),
```

that is, for all $`i, j \in n`$,

```math
\mathrm{diag}_{\mathbb{C}}(w)_{ij} = \begin{cases} w_i & i = j, \\ 0 & i \neq j. \end{cases}
```

Conventions: it is defined as the diagonal matrix with entries $`w_i`$ viewed in $`\mathbb{C}`$. The other section variables (such as $`\varepsilon`$, $`h`$, $`l`$, $`P`$, $`X`$, $`Y`$, $`\rho`$, $`\sigma`$) do not occur in the body.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L15-L15)

```lean
@[simp] abbrev intDiagonal (w : n → ℤ) := diagonal (w · : n → ℂ)
```
