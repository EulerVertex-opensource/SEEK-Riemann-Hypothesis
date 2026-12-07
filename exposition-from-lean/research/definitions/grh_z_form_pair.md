---
type: definition
title: "Block-diagonal pair of the row indexed by $z$"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.zFormPair"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "45-45"
  statement_hash: "aee7b9a1f9af"
  proof_hash: "5822637ee50c"
---

## Statement

Let $`R`$ be a commutative ring and let $`\mathfrak{s}`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Write $`I=\kappa\sqcup\{\ast\}`$ for its middle index set and $`z\in I`$ for the index from the singleton summand. For an element $`j`$ of a disjoint union $`X\sqcup X`$ of two copies of a set, write $`(1,j)`$ if $`j`$ lies in the first copy and $`(2,j)`$ if it lies in the second. For any square matrix $`T`$ over $`R`$ with rows and columns indexed by $`I`$, let $`T_{z\bullet}`$ be its row indexed by $`z`$, and write $`\mathrm{diag}(T_{z\bullet},T_{z\bullet})`$ for the matrix with row index set $`\{\ast\}\sqcup\{\ast\}`$ and column index set $`I\sqcup I`$ whose entries, for every $`j\in I`$, are

```math
\begin{aligned}
\mathrm{diag}(T_{z\bullet},T_{z\bullet})_{(1,\ast),(1,j)} &= T_{z,j},\\
\mathrm{diag}(T_{z\bullet},T_{z\bullet})_{(1,\ast),(2,j)} &= 0_R,\\
\mathrm{diag}(T_{z\bullet},T_{z\bullet})_{(2,\ast),(1,j)} &= 0_R,\\
\mathrm{diag}(T_{z\bullet},T_{z\bullet})_{(2,\ast),(2,j)} &= T_{z,j}.
\end{aligned}
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L45-L45)

```lean
/-- For a square matrix T on the middle coordinates, the two-row block diagonal matrix with two
copies of the row of T indexed by z. -/
abbrev Filling.zFormPair := T.toRows₂.fromBlocks 0 0 T.toRows₂
```
