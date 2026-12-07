---
type: lemma
title: "Subring entries of the frame pair"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_pair, grh_split_gram, grh_bessel_frame, grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.isIntMatrix_framePair"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "145-146"
  statement_hash: "f21e2242dc3c"
  proof_hash: "06873cfdcd57"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\varrho-1\}\sqcup(M\sqcup\{0,\ldots,\varrho-1\})`$, where $`\{0,\ldots,\varrho-1\}=\varnothing`$ if $`\varrho=0`$. Let $`R`$ be a commutative ring with involution, and let $`T`$ be an $`M\times M`$ matrix over $`R`$. Write $`J=J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$, identity blocks pairing the first and last summands, and all other blocks zero. For every $`k\in U(J)=\{K\in\mathrm{GL}_I(R):K^*JK=J\}`$, where $`K^*`$ denotes conjugate transpose, and every subring $`O\subseteq R`$, if every entry of the underlying matrix $`K`$ of $`k`$ belongs to $`O`$, then the [frame pair](../definitions/grh_frame_pair.md) $`(f\mid kf)`$ has entries in $`O`$. Here $`(f\mid kf)`$ has row set $`I`$ and column set $`\{0,\ldots,\varrho\}\sqcup\{0,\ldots,\varrho\}`$. Its first block consists of the columns of the identity matrix at the frame indices, and its second block consists of the columns of $`K`$ at those same indices. The frame lists the first $`\varrho`$ basis indices in order, followed by the middle index $`z`$.

## Proof

Assume every entry of $`K`$ lies in $`O`$. Let $`b\colon\{0,\ldots,\varrho\}\to I`$ be the frame index map, the [Bessel frame](../definitions/grh_bessel_frame.md). By the definition of the [frame image](../definitions/grh_frame_image.md), selecting the frame columns of a matrix $`A`$ gives the matrix with entry $`A_{i,b(j)}`$ in row $`i`$ and column $`j`$. By the definition of the frame pair as the block matrix $`\begin{pmatrix}1_I[\ast,f] & K[\ast,f]\end{pmatrix}`$, a column $`j`$ in the first summand has entry $`(1_I)_{i,b(j)}`$ in row $`i`$, and a column $`j`$ in the second summand has entry $`K_{i,b(j)}`$, where $`1_I`$ is the identity matrix. In the first case the entry is $`1_R`$ if $`i=b(j)`$ and $`0_R`$ otherwise. Both belong to $`O`$, since $`O`$ is a subring. In the second case the entry belongs to $`O`$ by hypothesis, applied at row $`i`$ and column $`b(j)`$. These cases cover every column, including when $`\varrho=0`$ and each block has only the column indexed by the frame element $`z`$. Thus every entry lies in $`O`$, which is exactly the statement that $`(f\mid kf)`$ has entries in $`O`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L145-L146)

```lean
lemma isIntMatrix_framePair {k : T.G} {O} : IsIntMatrix O k.1.1 → IsIntMatrix O (framePair k) :=
  (by simp [IsIntMatrix, ite_mem, · _])
```
