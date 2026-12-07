---
type: lemma
title: "Euclidean norm bound for an entry of the real frame Gram matrix"
status: draft
source:
  kind: note
depends_on: [grh_real_frame_gram_eq_inner]
uses_definitions: [grh_real_frame_gram, grh_frame_vector, grh_shape_j1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_realFrameGram_le_mul"
  module: "New.RealPlace.FrameNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FrameNorm.lean"
  lines: "92-93"
  statement_hash: "15656d1d0c7e"
  proof_hash: "d4eb3c963b36"
---

## Statement

Let $`\mathfrak s`$ be a shape consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`I`$ be the basis index set $`\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$. On $`\mathbb C^I`$, let $`J_{T_1}`$ be the [Hermitian Gram matrix](../definitions/grh_shape_j1.md) that pairs each $`e_j`$ in the first block with the corresponding $`e_j^*`$ in the last block by identity blocks, has the identity on the $`\kappa`$ block, and has entry $`-1`$ at $`z`$. Write $`G_1`$ for its complex unitary group. For $`a\in\{0,\ldots,\varrho\}`$, let $`f_a=e_a`$ if $`a<\varrho`$, and let $`f_\varrho`$ be the basis vector at $`z`$. For $`g\in G_1`$ write $`g^{-1}f_a`$ for the [moved frame vector](../definitions/grh_frame_vector.md) in the standard Euclidean space $`\mathbb C^I`$, and let $`Z_{\mathfrak s}(x)`$ be the [frame Gram matrix](../definitions/grh_real_frame_gram.md), the submatrix of $`J_{T_1}x`$ with rows and columns indexed by the frame. Then for every $`x,y'\in G_1`$ and every $`a',b\in\{0,\ldots,\varrho\}`$,

```math
|Z_{\mathfrak s}(x)_{a'b}|\le \|y'^{-1}f_{a'}\|_2\,\|(x^{-1}y')^{-1}f_b\|_2.
```

## Proof

Since $`G_1`$ is a group, $`x^{-1}y'\in G_1`$. Set $`v=y'^{-1}f_{a'}`$ and $`w=(x^{-1}y')^{-1}f_b`$. The [expression of frame Gram entries as inner products](grh_real_frame_gram_eq_inner.md), applied to $`x,y',a',b`$, gives

```math
Z_{\mathfrak s}(x)_{a'b}=\langle v,J_{T_1}w\rangle_2,
```

where $`J_{T_1}`$ acts by matrix multiplication and the inner product is the standard complex Euclidean inner product. The real symmetric block matrix $`J_{T_1}`$ is Hermitian. Its square is the identity because it swaps the two outer blocks, fixes the $`\kappa`$ block, and negates the $`z`$ coordinate. Thus $`J_{T_1}^*J_{T_1}=\mathrm{Id}_{\mathbb C^I}`$, so $`J_{T_1}`$ is unitary for the standard Euclidean inner product and has Euclidean operator norm one. By Cauchy–Schwarz and the operator-norm bound for matrix-vector multiplication,

```math
|\langle v,J_{T_1}w\rangle_2|
\le \|v\|_2\|J_{T_1}w\|_2
\le \|v\|_2\|w\|_2.
```

Substituting the two frame vectors gives the stated bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FrameNorm.lean#L92-L93)

```lean
lemma norm_realFrameGram_le_mul : ‖realFrameGram x a' b‖ ≤ ‖frameVector y' a'‖ * ‖frameVector
  (x⁻¹ * y') b‖ := by grw [realFrameGram_eq_inner, norm_inner_J₁_le]
```
