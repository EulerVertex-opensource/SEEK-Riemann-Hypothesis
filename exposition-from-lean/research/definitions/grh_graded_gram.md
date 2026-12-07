---
type: definition
title: "Graded Gram matrix for a type and a finite string"
status: draft
depends_on: [grh_graded_blocks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gradedGram"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "22-22"
  statement_hash: "b1df36ccc4d6"
  proof_hash: "be79fde35e25"
---

## Statement

Let $`R`$ be a commutative ring, let $`X`$ and $`\iota`$ be sets, and let $`s\in\mathbb N`$. Given a bijection $`e\colon X\sqcup\{0,\dots,s-1\}\xrightarrow{\sim}\iota`$ and an element $`N\in R`$, we write $`J_{e,N}`$ for the graded Gram matrix: the $`R`$-valued matrix with rows and columns indexed by $`\iota`$ whose $`(i,j)`$ entry is the entry at $`(e^{-1}(i),e^{-1}(j))`$ of the block matrix

```math
\begin{pmatrix}
I_X & 0\\
0 & B
\end{pmatrix}.
```

Here $`I_X`$ has entry $`1_R`$ when the two $`X`$ indices are equal and $`0_R`$ otherwise. Both mixed blocks are zero. For $`a,b\in\{0,\dots,s-1\}`$, the string block is

```math
B_{a,b}=\begin{cases}
-N & \text{if }a+b+1=s\text{ and }a=b,\\
1_R & \text{if }a+b+1=s\text{ and }a\ne b,\\
0_R & \text{otherwise}.
\end{cases}
```

The condition $`a+b+1=s`$ says that $`a`$ is the reversal of $`b`$ in the string. When $`s=0`$, the string index set is empty. In the notation of the [reindexed block-diagonal matrix](grh_graded_blocks.md), $`J_{e,N}=I_X\oplus_{e,e}B`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L22-L22)

```lean
/-- The Gram matrix of X plus a string of length s: identity on X; string vectors a, b with a +
b = s − 1 pair to 1, or to −N if a = b. -/
def gradedGram (N : R) := gradedBlocks e e 1 (of fun a b ↦ ite (a = b.rev) (ite (a = b) (-N) 1) 0)
```
