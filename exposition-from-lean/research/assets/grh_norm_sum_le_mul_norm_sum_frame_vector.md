---
type: lemma
title: "Operator-norm bound for a coordinate of a Bessel frame sum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_frame, grh_frame_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_sum_le_mul_norm_sum_frameVector"
  module: "New.RealPlace.FrameNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FrameNorm.lean"
  lines: "28-31"
  statement_hash: "faef427d26e3"
  proof_hash: "9fe45ddf01ee"
---

## Statement

Let $`\mathfrak s`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Its full basis index set is $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$. Let $`G_1`$ be the complex unitary group of the Hermitian form with $`\varrho`$ hyperbolic planes, the identity on the summand indexed by $`\kappa`$, and Gram entry $`-1`$ at $`z`$. Write $`f_{\mathfrak s}`$ for the [Bessel frame](../definitions/grh_bessel_frame.md), the map from $`\{0,\ldots,\varrho\}`$ to $`I`$ that sends $`j<\varrho`$ to index $`j`$ in the first summand and sends $`\varrho`$ to $`z`$.

For $`y,s\in G_1`$, identify each group element with its underlying matrix and write $`y^{-1}f_j\in\mathbb C^I`$ for the [moved frame vector](../definitions/grh_frame_vector.md), the column of $`y^{-1}`$ indexed by $`f_{\mathfrak s}(j)`$. For every finite set $`\iota`$, every pair of maps $`e:\iota\to\{0,\ldots,\varrho\}`$ and $`c:\iota\to\mathbb C`$, and every $`i\in I`$,

```math
\left|\sum_{a\in\iota}c(a)s_{i,f_{\mathfrak s}(e(a))}\right|
\le \|sy\|_{2\to2}\left\|\sum_{a\in\iota}c(a)\,y^{-1}f_{e(a)}\right\|_2.
```

Here $`\|\cdot\|_2`$ is the standard Euclidean norm on $`\mathbb C^I`$, and $`\|\cdot\|_{2\to2}`$ is its induced matrix operator norm.

## Proof

For $`k\in I`$, let $`u_k`$ be the standard coordinate vector at $`k`$. By definition, $`y^{-1}f_j=y^{-1}u_{f_{\mathfrak s}(j)}`$, since multiplying by $`u_{f_{\mathfrak s}(j)}`$ selects that column. Set $`w=\sum_{a\in\iota}c(a)\,y^{-1}f_{e(a)}`$. By linearity of matrix multiplication on vectors and by $`yy^{-1}=1`$,

```math
(sy)w=\sum_{a\in\iota}c(a)(sy)y^{-1}u_{f_{\mathfrak s}(e(a))}
=\sum_{a\in\iota}c(a)s u_{f_{\mathfrak s}(e(a))}.
```

Taking coordinate $`i`$ gives $`((sy)w)_i=\sum_{a\in\iota}c(a)s_{i,f_{\mathfrak s}(e(a))}`$. The absolute value of this coordinate is at most $`\|(sy)w\|_2`$, because its square is one of the nonnegative terms in the squared Euclidean norm. The operator-norm bound for matrix–vector multiplication gives $`\|(sy)w\|_2\le\|sy\|_{2\to2}\|w\|_2`$. Combining the two bounds and substituting the definition of $`w`$ proves the inequality, including when $`w=0`$ or the sum is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FrameNorm.lean#L28-L31)

```lean
lemma norm_sum_le_mul_norm_sum_frameVector {ι} [Fintype ι] (e c : ι → _) i :
  ‖∑ a, c a * s.1 i (𝔰.besselFrame (e a))‖ ≤ ‖(s * y).1.1‖ * ‖∑ a, c a • frameVector y (e a)‖ := by
  grw [← l2_opNorm_mulVec, ← PiLp.norm_apply_le _ i]
  simp [frameVector, mulVec_sum, ← mul_apply, mulVec_apply_eq_sum]
```
