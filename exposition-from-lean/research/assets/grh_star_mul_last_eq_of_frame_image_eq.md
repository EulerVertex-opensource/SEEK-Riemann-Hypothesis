---
type: lemma
title: "Equality of frame images forces equality of the last coordinate norms"
status: draft
source:
  kind: note
depends_on: [grh_frame_image_one_mul_vec, grh_frame_image_mul_vec]
uses_definitions: [grh_frame_image, grh_shape_top, grh_filling_2, grh_rat_middle, grh_middle_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.star_mul_last_eq_of_frameImage_eq"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "201-203"
  statement_hash: "72a12d06b023"
  proof_hash: "0aec33ee3ded"
---

## Statement

Let $`\mathfrak{s}`$ be a shape of hyperbolic rank $`\varrho`$, let $`E`$ be a CM number field equipped with a CM type, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak{s})`$, with prime $`N`$. Write $`\bar a`$ for the CM involution on $`E`$. In the ambient basis of $`\varrho`$ hyperbolic pairs $`e_i,e_i^*`$ and middle summand $`X_0\oplus Ez`$, write $`A[\ast,f]`$ for the [frame image](../definitions/grh_frame_image.md) of $`A`$: the submatrix consisting of all rows and the columns indexed, in order, by $`(e_0,\ldots,e_{\varrho-1},z)`$. Let $`\gamma\in G_S(E)`$, the unitary group of the split Gram form with middle block $`\mathrm{diag}(I_{X_0},-N)`$, and identify $`\gamma`$ with its underlying matrix. For $`x,y\in E^{\{0,\ldots,\varrho\}}`$, if

```math
I[\ast,f]\,x=\gamma[\ast,f]\,y,
```

then $`\overline{x_\varrho}\,x_\varrho=\overline{y_\varrho}\,y_\varrho`$, where $`\varrho`$ denotes the [last index](../definitions/grh_shape_top.md) in $`\{0,\ldots,\varrho\}`$.

## Proof

Write $`J`$ for the split Gram matrix defining $`G_S(E)`$. Its middle block is $`\mathrm{diag}(I_{X_0},-N)`$ by the definitions of the [standard Gram matrix of the middle summand](../definitions/grh_rat_middle.md) and the [block-diagonal middle Gram matrix](../definitions/grh_middle_gram.md) $`T_N`$. Its hyperbolic blocks pair $`e_i`$ with $`e_j^*`$ by $`\delta_{ij}`$, and all pairings among the $`e_i`$ vanish. The hyperbolic summands are orthogonal to the middle summand.

For a frame coordinate vector $`a`$, set $`\iota(a)=I[\ast,f]\,a`$. By the [action of the identity matrix restricted to the frame columns](grh_frame_image_one_mul_vec.md), this is the ambient vector $`\sum_{i=0}^{\varrho-1}a_i e_i+a_\varrho z`$, with zero coordinates in $`X_0`$ and in the span of the $`e_i^*`$. Thus the hyperbolic blocks contribute zero to its self-pairing, since each term in those blocks requires a coordinate in the span of the $`e_i^*`$. The identity block on $`X_0`$ also contributes zero. The only remaining contribution is the $`z`$ entry, so

```math
\iota(a)^*J\iota(a)=-N\,\overline{a_\varrho}\,a_\varrho,
```

where $`^*`$ denotes conjugate transpose.

By [matrix–vector multiplication using the frame columns](grh_frame_image_mul_vec.md), the hypothesis gives $`\iota(x)=\gamma\iota(y)`$. Since $`\gamma`$ belongs to the unitary group of $`J`$, it satisfies $`\gamma^*J\gamma=J`$. Applying preservation of the sesquilinear form by the unitary group to the pair $`(\iota(y),\iota(y))`$ gives

```math
\iota(x)^*J\iota(x)=(\gamma\iota(y))^*J(\gamma\iota(y))=\iota(y)^*J\iota(y).
```

The self-pairing formula therefore gives $`-N\,\overline{x_\varrho}x_\varrho=-N\,\overline{y_\varrho}y_\varrho`$. The field $`E`$ has characteristic zero because it is a number field. Since $`N`$ is prime by the defining properties of $`S`$, its image in $`E`$ is nonzero. Cancelling $`-N`$ proves the stated equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L201-L203)

```lean
lemma star_mul_last_eq_of_frameImage_eq (e : frameImage 1 *ᵥ x = frameImage γ.1.1 *ᵥ y) :
  star (x 𝔰.top) * x 𝔰.top = star (y 𝔰.top) * y 𝔰.top := by simpa [↓frameImage_one_mulVec,
  middleGram, field] using (e ▸ frameImage_mulVec γ y ▸ U.form_mulVec_mulVec ..:)
```
