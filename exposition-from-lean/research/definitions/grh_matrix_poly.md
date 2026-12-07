---
type: definition
title: "Polynomial ring in row- and column-indexed variables"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "MatrixPoly"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "33-33"
---

## Statement

Let $`m`$ be a type of row indices and $`R`$ a commutative ring. The *matrix polynomial ring* $`\mathrm{MatrixPoly}(m, R)`$ is the multivariate polynomial ring
```math
\mathrm{MatrixPoly}(m, R) = R\bigl[\{y_{a, i} : a \in m,\; i \in \mathbb{N}\}\bigr]
```
in variables indexed by $`m \times \mathbb{N}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L33-L33)

```lean
abbrev MatrixPoly := MvPolynomial (m × ℕ) R
```
