---
type: definition
title: "The Bessel Frame and Its Unitary Image Side by Side"
status: draft
depends_on: [grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "framePair"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "52-52"
  statement_hash: "db148a1258db"
  proof_hash: "ef5d76592a90"
---

## Statement

Let $`R`$ be a commutative ring with involution. A shape $`\mathfrak{s}`$ consists of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Set $`M=\kappa\sqcup\{\ast\}`$ and $`B=\{0,\ldots,\varrho-1\}\sqcup(M\sqcup\{0,\ldots,\varrho-1\})`$, where $`\{0,\ldots,\varrho-1\}`$ is empty when $`\varrho=0`$. Let $`z\in B`$ be the index of $`\ast`$ in the middle summand.

Let $`T`$ be any $`M\times M`$ matrix over $`R`$. Its split Gram matrix $`J`$ on $`B`$ has middle block $`T`$, identity blocks pairing the first and last summands in both directions, and zero blocks elsewhere. Let $`\gamma`$ be an element of the unitary group of $`J`$, so its underlying matrix $`G`$ is an invertible $`B\times B`$ matrix over $`R`$ satisfying $`G^{\mathrm H}JG=J`$, where $`G^{\mathrm H}`$ is the conjugate transpose.

Put $`F=\{0,\ldots,\varrho\}`$. The frame index map $`b:F\to B`$ sends $`j<\varrho`$ to the index $`j`$ in the first summand and sends $`\varrho`$ to $`z`$. For $`j\in F`$, write $`(1,j)`$ and $`(2,j)`$ for $`j`$ in the first and second copy of the disjoint union $`F\sqcup F`$. We write $`(f\mid\gamma f)`$ for the matrix with rows indexed by $`B`$ and columns indexed by $`F\sqcup F`$, with the original frame on the left and its image under $`G`$ on the right; the two blocks are the [frame images](grh_frame_image.md) $`I_B[\ast,b]`$ and $`G[\ast,b]`$. For $`i\in B`$ and $`j\in F`$, its entries are

```math
\begin{aligned}
(f\mid\gamma f)_{i,(1,j)} &= (I_B)_{i,b(j)},\\
(f\mid\gamma f)_{i,(2,j)} &= G_{i,b(j)}.
\end{aligned}
```

Here $`(I_B)_{i,b(j)}`$ is $`1_R`$ if $`i=b(j)`$ and $`0_R`$ otherwise. When $`\varrho=0`$, each block consists of the single column selected at $`z`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L52-L52)

```lean
/-- For k in the unitary group, the matrix (f | kf) of the frame f and its image under k, side
by side. -/
abbrev framePair := (frameImage 1).fromCols (frameImage γ.1.1)
```
