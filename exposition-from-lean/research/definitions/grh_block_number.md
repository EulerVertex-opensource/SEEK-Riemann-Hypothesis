---
type: definition
title: "Block number in an iterated disjoint union"
status: draft
depends_on: [grh_block_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "blockNumber"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "66-67"
  statement_hash: "fb6b0539d194"
  proof_hash: "1bb6729b4c86"
---

## Statement

For any sets $`R`$ and $`T`$ and any $`j\in\mathbb N`$, we write $`\mathrm{blk}_j\colon R\sqcup T^{\sqcup j}\to\{0,\ldots,j\}`$ for the block number on the [iterated disjoint union](grh_block_index.md) $`R\sqcup T^{\sqcup j}`$. This index set is defined by $`R\sqcup T^{\sqcup 0}=R`$ and $`R\sqcup T^{\sqcup (j+1)}=(R\sqcup T^{\sqcup j})\sqcup T`$, with the new copy of $`T`$ in the right summand. At $`j=0`$, every $`r\in R`$ maps to $`0`$. At the successor step the defining equations are

```math
\begin{aligned}
\mathrm{blk}_{j+1}(x) &= \mathrm{blk}_j(x), && x\in R\sqcup T^{\sqcup j}\text{ (left summand)},\\
\mathrm{blk}_{j+1}(t) &= j+1, && t\in T\text{ (right summand)}.
\end{aligned}
```

Here the value $`\mathrm{blk}_j(x)\in\{0,\ldots,j\}`$ is regarded as an element of $`\{0,\ldots,j+1\}`$ with the same numerical value, and $`j+1`$ is the last element of $`\{0,\ldots,j+1\}`$. Thus the $`R`$ summand has label $`0`$ and the $`\ell`$-th copy of $`T`$ has label $`\ell`$ for $`1\le\ell\le j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L66-L67)

```lean
/-- The number, from 0 to j, of the block containing an index: 0 on R and l on the l-th copy of
T. -/
def blockNumber {R T} : ∀ j, BlockIndex R T j →
  Fin (j + 1) | 0 => 0 | j + 1 => castSucc ∘ blockNumber j ⊕ᵥ fun _ ↦ last _
```
