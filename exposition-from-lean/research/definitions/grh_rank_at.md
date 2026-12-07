---
type: definition
title: "Cardinality of the row type at a place"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "rankAt"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "86-86"
  statement_hash: "259d334503e2"
  proof_hash: "46a256f3f02a"
---

## Statement

Let $`\Phi`$ be a set of places, and let $`n`$ assign to each $`\tau\in\Phi`$ a finite row set $`n_\tau`$. We write $`|n_\tau|`$ for the natural number counting the elements of the row set at $`\tau`$. It is $`0`$ when $`n_\tau`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L86-L86)

```lean
/-- The number of elements of the finite row type n_τ at the place τ. -/
abbrev rankAt := card (n τ)
```
