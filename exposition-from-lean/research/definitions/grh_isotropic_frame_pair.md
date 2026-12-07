---
type: definition
title: "Isotropic frame pair matrix (e₁,…,e_ϱ, γe₁,…,γe_ϱ)"
status: draft
depends_on: [grh_frame_pair, grh_middle_index, grh_bessel_index, grh_split_gram, grh_frame_image, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isotropicFramePair"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "55-55"
  statement_hash: "4e6be0979bdb"
  proof_hash: "26c10c82f1c1"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring with involution, let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes, a finite index set $`\kappa`$ and a base index $`k_0`$, and let $`T`$ be a Gram matrix on the [middle index set](grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$. Let $`G=U(J_T)`$ be the unitary subgroup of the general linear group over the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup I_{\mathrm{mid}}\sqcup\{0,\ldots,\varrho-1\}`$, where $`J_T`$ is the [split Gram matrix](grh_split_gram.md) with middle block $`T`$. For $`\gamma\in G`$, we write $`(f_X\mid\gamma f_X)`$ for the $`I_{\mathrm{Bessel}}\times(\{0,\ldots,\varrho-1\}\sqcup\{0,\ldots,\varrho-1\})`$ matrix over $`R`$ defined as follows.

Use one-based labels for the basis vectors: for $`0\le j<\varrho`$, $`e_{j+1}`$ is the identity column at index $`j`$ of the first Bessel block. Write $`z`$ also for the identity column at the distinguished middle index. Form the [frame pair](grh_frame_pair.md) $`(f\mid\gamma f)`$, the $`I_{\mathrm{Bessel}}\times(\{0,\ldots,\varrho\}\sqcup\{0,\ldots,\varrho\})`$ matrix whose left block is the [frame image](grh_frame_image.md) $`1[\ast,f]`$, with columns $`(e_1,\ldots,e_\varrho,z)`$, and whose right block is the frame image $`\gamma[\ast,f]`$, with columns $`(\gamma e_1,\ldots,\gamma e_\varrho,\gamma z)`$. Then $`(f_X\mid\gamma f_X)`$ is the submatrix of $`(f\mid\gamma f)`$ that keeps every row and, in each block, the columns $`0,\ldots,\varrho-1`$: the column $`j`$ of the left block of $`(f_X\mid\gamma f_X)`$ is the column $`j`$ of the left block of $`(f\mid\gamma f)`$, and likewise on the right. The left block drops $`z`$ and the right block drops $`\gamma z`$. The result has columns $`e_1,\ldots,e_\varrho,\gamma e_1,\ldots,\gamma e_\varrho`$ in that order.

Explicitly, write $`(1,j)`$ and $`(2,j)`$ for $`j`$ in the left and right copy of $`\{0,\ldots,\varrho-1\}`$, and let $`f_{\mathfrak s}`$ be the [Bessel frame map](grh_bessel_frame.md), which sends $`j`$ to index $`j`$ of the first Bessel block for $`0\le j<\varrho`$ and sends $`\varrho`$ to the distinguished middle index $`z`$. Then $`(f_X\mid\gamma f_X)_{i,(1,j)}=(1)_{i,f_{\mathfrak s}(j)}`$ and $`(f_X\mid\gamma f_X)_{i,(2,j)}=\gamma_{i,f_{\mathfrak s}(j)}`$, where $`(1)_{i,f_{\mathfrak s}(j)}`$ is the entry of the identity matrix and $`\gamma_{i,f_{\mathfrak s}(j)}`$ is the entry of the matrix of $`\gamma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L55-L55)

```lean
/-- The matrix with columns e₁, …, e_ϱ, ke₁, …, ke_ϱ. -/
abbrev isotropicFramePair := (framePair γ).submatrix id (.map castSucc castSucc)
```
