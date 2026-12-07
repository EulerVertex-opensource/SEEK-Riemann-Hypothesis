---
type: definition
title: "Disjoint union of a type with repeated copies of another type"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BlockIndex"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "231-231"
  statement_hash: "1e6f5365d13b"
  proof_hash: "1e6f5365d13b"
---

## Statement

For sets $`S,T`$ and a natural number $`j`$, we write $`S\sqcup T^{\sqcup j}`$ for the set defined by recursion on $`j`$:

```math
\begin{aligned}
S\sqcup T^{\sqcup 0} &= S,\\
S\sqcup T^{\sqcup (j+1)} &= \bigl(S\sqcup T^{\sqcup j}\bigr) \sqcup T.
\end{aligned}
```

Here $`\sqcup`$ is the tagged disjoint sum. At each successor step, the left injection carries an index from the preceding step and the right injection adds a fresh copy of $`T`$. Thus the set consists of one copy of $`S`$ and $`j`$ distinct copies of $`T`$. With zero copies of $`T`$, the set is equal to $`S`$ by definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L231-L231)

```lean
/-- The disjoint union of S and j copies of T, the index type of Y_j. -/
@[instance_reducible] def _root_.BlockIndex (S T : Type) | 0 => S | j + 1 => BlockIndex S T j ⊕ T
```
