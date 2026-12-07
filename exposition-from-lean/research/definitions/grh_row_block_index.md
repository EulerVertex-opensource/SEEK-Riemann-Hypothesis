---
type: definition
title: "Index types for the row and character blocks"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RowBlockIndex"
  module: "New.Selmer.BlocksAndCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/BlocksAndCocycles.lean"
  lines: "41-41"
  statement_hash: "c93fb872eefa"
  proof_hash: "c93fb872eefa"
---

## Statement

Given a set $`r`$ and a natural number $`t`$, we define a family of index sets $`(I_i)_i`$ indexed by $`i\in\{\ast\}\sqcup\{0,\ldots,t-1\}`$. The index $`\ast`$ selects the row block, whose index set is $`I_\ast=r`$. For each $`e\in\{0,\ldots,t-1\}`$, the index $`e`$ selects the $`e`$th character block, whose index set is $`I_e=\mathbf 1`$, a set with exactly one element. When $`t=0`$, the row block is the only block.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/BlocksAndCocycles.lean#L41-L41)

```lean
/-- The index sets of the blocks of a row plus string: r for the row, one point for each of the
t characters. -/
def RowBlockIndex (r : Type) {t} : Option (Fin t) → Type | none => r | _ => Unit
```
