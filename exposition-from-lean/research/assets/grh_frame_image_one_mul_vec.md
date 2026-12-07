---
type: lemma
title: "Action of the identity matrix restricted to the frame columns"
status: draft
source:
  kind: note
depends_on: [grh_bessel_frame_cast_succ]
uses_definitions: [grh_frame_image, grh_shape_top]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameImage_one_mulVec"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "152-153"
  statement_hash: "89bf5dc3889f"
  proof_hash: "b90add9b929d"
---

## Statement

Let $`A`$ be a commutative ring, let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$, and let $`i'\colon\{0,\ldots,\varrho\}\to A`$. Write $`B=\{0,\ldots,\varrho-1\}\sqcup((\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\})`$ for the Bessel index set. The frame map $`f\colon\{0,\ldots,\varrho\}\to B`$ sends the first $`\varrho`$ positions to their corresponding indices in the first block and the last position, $`\varrho`$, to the singleton index $`z`$ in the middle block. Let $`M=I_B[\ast,f]`$ be the [frame image](../definitions/grh_frame_image.md) of $`I_B`$, the matrix obtained by taking the columns of the identity matrix $`I_B`$ in frame order, so $`M_{b,j}=(I_B)_{b,f(j)}`$. Then $`Mi'`$ has value $`i'(a)`$ at the first-block index $`a\in\{0,\ldots,\varrho-1\}`$, value $`i'(\varrho)`$ at $`z`$, and value zero on the $`\kappa`$ block and the final block.

## Proof

Fix $`b\in B`$. By the definitions of the matrix–vector product and of the frame image, the $`b`$-coordinate is

```math
(Mi')(b)=\sum_{j=0}^{\varrho}(I_B)_{b,f(j)}\,i'(j).
```

This sum splits into the terms indexed by $`a\in\{0,\ldots,\varrho-1\}`$ and the single term at the last position $`\varrho`$. [The description of the Bessel frame on the first](grh_bessel_frame_cast_succ.md) $`\varrho`$ positions and the definition of $`f`$ at $`\varrho`$ identify the column indices of these terms as the first-block indices $`a`$ and the singleton index $`z`$, respectively. Each identity-matrix entry is $`1`$ when its row and column indices agree and $`0`$ otherwise.

If $`b`$ is the first-block index corresponding to $`a_0`$, injectivity of the first-block inclusion makes the coefficient of $`i'(a_0)`$ equal to $`1`$ and all other coefficients zero. If $`b=z`$, the last term has coefficient $`1`$ and every first-block term has coefficient zero. If $`b`$ belongs to the $`\kappa`$ block or the final block, disjointness of the summands makes every coefficient zero. When $`\varrho=0`$, the first-block sum is empty and the last term is still present. These coordinate equalities give the asserted vector equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L152-L153)

```lean
lemma frameImage_one_mulVec : @frameImage A 𝔰 1 *ᵥ i' = init i' ⊕ᵥ ((0 ⊕ᵥ fun _ ↦ i' 𝔰.top) ⊕ᵥ 0) :=
  funext (by simp [init, mulVec_eq_sum, sum_univ_castSucc])
```
