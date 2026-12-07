---
type: lemma
title: "Frame Gram matrix as conjugate-transpose product of frame images"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_form_frame_gram, grh_frame_image, grh_split_gram, grh_middle_index, grh_bessel_index, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameGram_eq_frameImage"
  module: "Lib.DiscreteSeries.Bruhat.EichlerMaps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/EichlerMaps.lean"
  lines: "44-45"
  statement_hash: "4c9c27647434"
  proof_hash: "2bacc031807a"
---

## Statement

Let $`A`$ be a commutative ring with a star-ring structure, $`\mathfrak s`$ a shape, and $`T`$ a Gram matrix of the shape $`\mathfrak s`$ over $`A`$, that is, a square matrix over $`A`$ indexed by the [middle index set](../definitions/grh_middle_index.md) $`I_{\mathrm{mid}}`$. Let $`B=I_{\mathrm{Bessel}}`$ be the [Bessel index set](../definitions/grh_bessel_index.md), let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) (the $`B\times B`$ matrix with the hyperbolic planes and $`T`$ as middle block), and let $`f=f_{\mathfrak s}\colon\{0,\ldots,\varrho\}\to B`$ be the [Bessel frame](../definitions/grh_bessel_frame.md). For a $`B\times B`$ matrix $`\gamma`$ over $`A`$, the [frame image](../definitions/grh_frame_image.md) $`\gamma[\ast,f]`$ is the $`B\times\{0,\ldots,\varrho\}`$ matrix of columns of $`\gamma`$ at the frame indices, so $`\gamma[\ast,f]_{k,j}=\gamma_{k,f(j)}`$. The [frame Gram matrix](../definitions/grh_form_frame_gram.md) $`Z_T(\gamma)`$ is the submatrix $`\bigl((J_T\gamma)_{f(i),f(j)}\bigr)_{i,j}`$. The theorem states that, as $`\{0,\ldots,\varrho\}\times\{0,\ldots,\varrho\}`$ matrices over $`A`$,

```math
Z_T(\gamma)=\bigl(1[\ast,f]\bigr)^{\mathsf H}\,\bigl(J_T\,\gamma[\ast,f]\bigr).
```

Here $`1`$ is the identity $`B\times B`$ matrix and $`{}^{\mathsf H}`$ is the conjugate transpose.

## Proof

Since the involution fixes $`0`$ and $`1`$, the $`(i,j)`$ entry of the right side is $`\sum_{k\in B}\delta_{k,f(i)}(J_T\gamma)_{k,f(j)}=(J_T\gamma)_{f(i),f(j)}`$, which is the $`(i,j)`$ entry of $`Z_T(\gamma)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/EichlerMaps.lean#L44-L45)

```lean
lemma Filling.frameGram_eq_frameImage γ : T.frameGram γ =
  (@frameImage A 𝔰 1)ᴴ * (T.splitGram * frameImage γ) := by simp [entrywise]
```
