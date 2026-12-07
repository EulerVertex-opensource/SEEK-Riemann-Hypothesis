---
type: lemma
title: "Rational-coordinate matrix of the definite-factor inclusion is the reindexed block diagonal of the input adelic matrix and the string identity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rat_coord_matrix, grh_graded_blocks, grh_graded_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.ratCoordMatrix_inclX"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "63-64"
  statement_hash: "13f248f24664"
  proof_hash: "c6d7f1451b1e"
---

## Statement

Let $`E`$ be a CM field with a CM type, let $`V`$ be a Hermitian space with a chosen adelic point for $`(E,\iota,\varepsilon)`$ with $`\iota`$ finite, and let $`Y`$ be a grading of $`V`$ with parameters $`(N,X,s)`$. Here $`Y`$ consists of the grading bijection $`e=e_Y\colon X\sqcup\{0,\dots,s-1\}\xrightarrow{\sim}\iota`$, the required equality $`J_V=J_{e,N}`$ with the [graded Gram matrix](../definitions/grh_graded_gram.md), the required conditions $`N\ne0`$ and $`\overline N=N`$, and a constant $`c\ne0`$ with $`\overline c=c`$. For every $`h`$ in the adelic unitary group $`G(E,\mathbf 1_X)`$, where $`\mathbf 1_X\colon X\to\mathbb Z^\times`$ is the constant sign $`1`$,

```math
M_V(i_Y(h))=h\oplus_{e,e}I_s,
```

where $`M_V`$ is the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md), $`i_Y`$ is the inclusion of the definite factor, $`h`$ on the right stands for the adelic matrix of $`h`$, $`I_s`$ is the identity matrix on $`\{0,\dots,s-1\}`$, and $`\oplus_{e,e}`$ is the [reindexed block-diagonal matrix](../definitions/grh_graded_blocks.md). Both sides are matrices over $`\mathbb A_E`$ indexed by $`\iota\times\iota`$. The right side is the matrix whose $`(i,j)`$ entry is the $`(e^{-1}(i),e^{-1}(j))`$ entry of the block matrix $`\begin{pmatrix}h&0\\0&I_s\end{pmatrix}`$.

## Proof

By definition, $`i_Y(h)`$ is the element whose image under the change to rational coordinates is the relabelling along $`e`$ of the block-diagonal element with blocks $`h`$ and $`1`$. Since $`M_V`$ takes the underlying matrix of that image, $`M_V(i_Y(h))`$ is the relabelling along $`e`$ of $`\begin{pmatrix}h&0\\ 0&I_s\end{pmatrix}`$, which is $`h\oplus_{e,e}I_s`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L63-L64)

```lean
lemma ratCoordMatrix_inclX h : V.ratCoordMatrix (Y.inclX h) =
  gradedBlocks Y.indexEquiv Y.indexEquiv h.mat 1 := by simp [Space.ratCoordMatrix, inclX]; rfl
```
