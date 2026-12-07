---
type: definition
title: "Decreasing rank $\\mathrm{pos}^{\\downarrow}$, given by the number of strictly larger entries"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "decrPosition"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "29-29"
---

## Statement

Let $`n`$ be a finite index type and $`l : n \to \mathbb{Z}`$ an integer vector. For each $`i \in n`$, the *decreasing position* $`\mathrm{decrPosition}(l, i) \in \mathbb{N}`$ is the number of indices $`j \in n`$ with $`l_j > l_i`$:
```math
\mathrm{decrPosition}(l, i) = \#\{j \in n : l_i < l_j\}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L29-L29)

```lean
def decrPosition (l : n → ℤ) i := #{j | l i < l j}
```
