---
type: definition
title: "Reindexed block-diagonal matrix"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gradedBlocks"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "18-18"
  statement_hash: "37a4347b6dca"
  proof_hash: "231075f17188"
---

## Statement

Let $`R`$ be a commutative ring, let $`X,X',\iota,\iota'`$ be sets, and let $`s,s'\in\mathbb N`$. Fix bijections $`e'\colon X'\sqcup\{0,\dots,s'-1\}\to\iota'`$ and $`e\colon X\sqcup\{0,\dots,s-1\}\to\iota`$; we identify $`X`$ and $`\{0,\dots,s-1\}`$ with the two summands of the disjoint union, and similarly for the primed sets. Let $`A`$ be an $`R`$-valued matrix with rows indexed by $`X'`$ and columns by $`X`$, and let $`B`$ be an $`R`$-valued matrix with rows indexed by $`\{0,\dots,s'-1\}`$ and columns by $`\{0,\dots,s-1\}`$. We write $`A\oplus_{e',e}B`$ for the reindexed block-diagonal matrix: the $`R`$-valued matrix with rows indexed by $`\iota'`$ and columns by $`\iota`$ whose entry at $`i'\in\iota'`$ and $`i\in\iota`$ is

```math
\bigl[A\oplus_{e',e}B\bigr]_{i',i}
=\begin{cases}
A_{x',x}, & e'^{-1}(i')=x'\in X',\ e^{-1}(i)=x\in X,\\
B_{j',j}, & e'^{-1}(i')=j'\in\{0,\dots,s'-1\},\ e^{-1}(i)=j\in\{0,\dots,s-1\},\\
0_R, & e'^{-1}(i')\text{ and }e^{-1}(i)\text{ belong to opposite summands}.
\end{cases}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L18-L18)

```lean
/-- The block diagonal matrix with block A from X to X' and block B from string to string,
reindexed along e and e'. -/
abbrev gradedBlocks A B := (fromBlocks (α := R) A 0 0 B).submatrix e'.symm e.symm
```
