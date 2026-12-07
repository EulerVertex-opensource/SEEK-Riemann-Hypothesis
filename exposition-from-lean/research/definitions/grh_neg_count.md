---
type: definition
title: "Number of indices with sign $-1$"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "negCount"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "127-127"
  statement_hash: "5e470a4f921c"
  proof_hash: "53c6ed242fdf"
---

## Statement

The quantity $`\#\,\mathrm{fiber}_{-1}(a)`$ counts the indices at which a sign-valued function takes the value $`-1`$.

**Scope and conventions.** Let $`\alpha`$ be a finite set, and let $`a : \alpha \to \mathbb{Z}^\times`$ be a function into the unit group of $`\mathbb{Z}`$, so each $`a(x)\in\{1,-1\}`$. The value $`-1`$ denotes the unit $`-1\in\mathbb{Z}^\times`$. Here cardinality means the number of elements in the subset $`\{x\in\alpha \mid a(x) = -1\}`$. The subset is finite because $`\alpha`$ is finite, and equality in $`\mathbb{Z}^\times`$ is decidable.

```math
\#\,\mathrm{fiber}_{-1}(a) \;:=\; \#\{x\in\alpha \;:\; a(x) = -1\}\;\in\;\mathbb{N}.
```

Equivalently, $`\#\,\mathrm{fiber}_{-1}(a)=\left|a^{-1}(\{-1\})\right|`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L127-L127)

```lean
@[local simp] def negCount := card {x // a x = -1}
```
