---
type: definition
title: "Top index of a shape"
status: draft
depends_on: [grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Shape.top"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "63-63"
  statement_hash: "ce636ac79c7c"
  proof_hash: "6765f261ff16"
uses_definitions: []
---

## Statement

For a [shape](grh_shape_2.md) $`\mathfrak{s}`$ with $`\varrho`$ hyperbolic planes, the top index of $`\mathfrak{s}`$ is the largest element $`\varrho`$ of the finite index set $`\{0,1,\dots,\varrho\}`$.

**Definition.** The top index is

```math
\max\{0,1,\dots,\varrho\}\;=\;\varrho\;\in\;\{0,1,\dots,\varrho\}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L63-L63)

```lean
abbrev Shape.top := last 𝔰.ϱ
```
