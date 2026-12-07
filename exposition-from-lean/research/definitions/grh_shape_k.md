---
type: definition
title: "Number of indices of a shape"
status: draft
depends_on: [grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Shape.k"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "69-69"
  statement_hash: "596ce0bb613c"
  proof_hash: "4e248d050168"
uses_definitions: []
---

## Statement

The number $`k`$ of a [shape](grh_shape_2.md) $`\mathfrak{s}`$ is the cardinality of its finite index set $`\kappa`$.

Scope and conventions: $`\mathfrak{s}`$ is a shape and $`\kappa`$ is its finite index set. We write

```math
k := \#\kappa \in \mathbb{N}.
```

The value is a natural number, and it depends only on the finite set $`\kappa`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L69-L69)

```lean
abbrev Shape.k := Fintype.card 𝔰.κ
```
