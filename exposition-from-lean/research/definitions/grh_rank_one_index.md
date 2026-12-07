---
type: definition
title: "The Rank-One Index Type"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.RankOneIndex"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "231-231"
  statement_hash: "5dc7fe9ac468"
  proof_hash: "ee6bbb5f835d"
---

## Statement

For each natural number $`z`$, we write $`\mathcal I^{(1)}_z`$ for the rank-one index set

```math
\mathcal I^{(1)}_z=\bigl(\{0,\ldots,11\}\sqcup(\{0,\ldots,3\}\sqcup\{0,\ldots,3\})\bigr)\sqcup\{0,\ldots,\max(2z-20,0)-1\}.
```

Here $`\{0,\ldots,n-1\}`$ is empty for $`n=0`$, and $`\sqcup`$ denotes a tagged disjoint sum. Each element specifies one of the four blocks and an index within that block. The final block is empty for $`z\le 10`$ because subtraction is truncated at zero. The set has $`20+\max(2z-20,0)`$ elements, which equals $`2z`$ when $`z\ge 10`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L231-L231)

```lean
/-- An index set for U(2z): blocks of 12, 4, 4 and 2z − 20 indices, so of 2z elements when z ≥
10. -/
abbrev Data.RankOneIndex z := (Fin 12 ⊕ Fin 4 ⊕ Fin 4) ⊕ Fin (2 * z - 20)
```
