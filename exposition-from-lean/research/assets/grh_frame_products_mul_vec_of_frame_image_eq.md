---
type: lemma
title: "The frame-product vector for equal frame images"
status: draft
source:
  kind: note
depends_on: [grh_frame_gram_eq_frame_image, grh_frame_image_one_mul_vec]
uses_definitions: [grh_frame_image, grh_frame_products, grh_shape_top]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameProducts_mulVec_of_frameImage_eq"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "205-207"
  statement_hash: "4605b0f427d2"
  proof_hash: "c1ad31cde4a0"
---

## Statement

Let $`\mathfrak s`$ be a shape, let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding inducing that place, and let $`S`$ be a filling datum for $`E`$ and $`\mathfrak s`$. Write $`\rho`$ for the number of hyperbolic pairs of $`\mathfrak s`$, $`I=\{0,\ldots,\rho\}`$, and $`t=\rho`$ for the last frame index. Let $`N`$ also denote the image in $`E`$ of the prime $`N`$ of $`S`$.

Use the ambient basis ordered in blocks $`(e_0,\ldots,e_{\rho-1}), (X_0,z), (e_0^*,\ldots,e_{\rho-1}^*)`$, where the basis of $`X_0`$ is indexed by $`\kappa`$. Let $`J`$ be the split Gram matrix with identity pairings between the two hyperbolic blocks and middle block $`\mathrm{diag}(I_{\kappa},-N)`$. For an ambient square matrix $`A`$, let the [frame image](../definitions/grh_frame_image.md) $`A[\ast,f]`$ be its columns at the frame indices, in the order $`(e_0,\ldots,e_{\rho-1},z)`$. For $`\gamma\in G_S(E)`$, the unitary group of $`J`$ over $`E`$, write $`g`$ for its underlying matrix and $`Z=Z(\gamma)`$ for the [frame product matrix](../definitions/grh_frame_products.md), the submatrix of $`Jg`$ on the frame rows and columns.

Let $`x,y:I\to E`$. If $`1[\ast,f]\,x=g[\ast,f]\,y`$, where $`1`$ is the ambient identity matrix, then

```math
Zy=-N x(t)\,\delta_t,
```

where $`\delta_t\colon I\to E`$ has value $`1`$ at $`t`$ and zero at every other index.

## Proof

Put $`F=1[\ast,f]`$ and let $`F^*`$ denote its conjugate transpose. By the definition of $`Z(\gamma)`$ and [the expression of the frame Gram matrix through frame images](grh_frame_gram_eq_frame_image.md), we have $`Z=F^* J\, g[\ast,f]`$. Associativity of matrix and matrix–vector multiplication gives

```math
Zy=F^*\bigl(J(g[\ast,f]\,y)\bigr)=F^*\bigl(J(Fx)\bigr),
```

where the second equality uses the hypothesis.

The columns of $`F`$ are the standard coordinate vectors at the frame indices. Thus $`Fx`$ has coefficient $`x(j)`$ at $`e_j`$ for $`0\le j<\rho`$, coefficient $`x(t)`$ at $`z`$, and zero at the $`X_0`$ and $`e_j^*`$ coordinates. This is the coordinate description in [the action of the identity matrix restricted to the frame columns](grh_frame_image_one_mul_vec.md). Since the entries of $`F`$ are zeros and ones, $`F^*`$ extracts the coordinates at $`e_0,\ldots,e_{\rho-1},z`$. By the definition of the split Gram matrix, the $`e_j`$ coordinate of $`J(Fx)`$ equals the $`e_j^*`$ coordinate of $`Fx`$, which is zero. The $`z`$ row of $`J`$ has only the diagonal entry $`-N`$, so the $`z`$ coordinate of $`J(Fx)`$ is $`-N x(t)`$. These are exactly the coordinates of the asserted single-coordinate vector.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L205-L207)

```lean
lemma frameProducts_mulVec_of_frameImage_eq (e : frameImage 1 *ᵥ x = frameImage γ.1.1 *ᵥ y) :
  S.frameProducts γ *ᵥ y = Pi.single 𝔰.top (-S.N * x 𝔰.top) := by
  simp [frameGram_eq_frameImage, ← e, middleGram]
```
