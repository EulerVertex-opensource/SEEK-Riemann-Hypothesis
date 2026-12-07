---
type: lemma
title: "Expansion of an Inverse-Transformed Bessel Frame Vector"
status: draft
source:
  kind: note
depends_on: [grh_submatrix_mul_bessel_frame]
uses_definitions: [grh_frame_vector, grh_frame_matrix, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameVector_eq_sum"
  module: "New.RealPlace.FrameNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FrameNorm.lean"
  lines: "19-23"
  statement_hash: "91b5f28334c9"
  proof_hash: "1f2411f7c023"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ and $`A=\{0,\ldots,\varrho\}`$. The [Bessel frame](../definitions/grh_bessel_frame.md) $`f_{\mathfrak s}:A\to I`$ sends $`a<\varrho`$ to index $`a`$ in the first copy of $`\{0,\ldots,\varrho-1\}`$ and sends $`\varrho`$ to $`z`$ in the middle block. With the outer, middle, and outer blocks in that order, let
```math
J=\begin{pmatrix}0&0&I_{\varrho}\\0&\mathrm{diag}(I_\kappa,-1)&0\\I_{\varrho}&0&0\end{pmatrix},\qquad G_1=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\},
```
where $`g^*`$ is the conjugate transpose. Give index $`j`$ in the first block level $`j`$, every middle index level $`\varrho`$, and index $`j`$ in the last block level $`2\varrho-j`$. Let $`\mathsf U\subseteq G_1`$ be the subgroup of matrices that are block upper triangular by increasing level and have identity diagonal blocks. Write $`f_a`$ for the coordinate vector at $`f_{\mathfrak s}(a)`$. For $`g\in G_1`$ and $`a,b\in A`$, the [moved frame vector](../definitions/grh_frame_vector.md) $`g^{-1}f_a`$ is the column of $`g^{-1}`$ at $`f_{\mathfrak s}(a)`$, viewed in the standard complex Euclidean space indexed by $`I`$, and we set $`F(g)_{b,a}=g_{f_{\mathfrak s}(b),f_{\mathfrak s}(a)}`$. For every $`a\in A`$ and every $`y,s\in G_1`$ with $`s\in \mathsf U`$,
```math
y^{-1}f_a=\sum_{b\in A}F(s)_{b,a}\,(sy)^{-1}f_b.
```

## Proof

For a matrix $`M`$ with rows and columns indexed by $`I`$, write $`M_{I,f}`$ for the matrix with entries $`(M_{I,f})_{i,b}=M_{i,f_{\mathfrak s}(b)}`$. Since $`s\in \mathsf U`$, [the restriction of a matrix product to the Bessel frame](grh_submatrix_mul_bessel_frame.md), applied with the identity row map and $`M=y^{-1}s^{-1}`$, gives
```math
(Ms)_{I,f}=M_{I,f}F(s).
```
Here $`M=(sy)^{-1}`$ by the inverse-of-a-product identity, and $`Ms=y^{-1}`$ by associativity and $`s^{-1}s=1`$. Fix $`i\in I`$. Taking entry $`(i,a)`$ of the displayed matrix identity and expanding the matrix product gives
```math
(y^{-1})_{i,f_{\mathfrak s}(a)}=\sum_{b\in A}((sy)^{-1})_{i,f_{\mathfrak s}(b)}F(s)_{b,a}.
```
By definition, the left side is the $`i`$-th coordinate of $`y^{-1}f_a`$ and each factor $`((sy)^{-1})_{i,f_{\mathfrak s}(b)}`$ is the $`i`$-th coordinate of $`(sy)^{-1}f_b`$. Complex multiplication is commutative, so the right side is the $`i`$-th coordinate of the stated sum, using coordinatewise addition and scalar multiplication. The two vectors therefore agree at every coordinate.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FrameNorm.lean#L19-L23)

```lean
lemma frameVector_eq_sum (hs : s ∈ besselU) : frameVector y a = ∑ b,
  frameMatrix s b a • frameVector (s * y) b := by
  ext i
  simpa [mul_comm (frameMatrix ..), frameVector, mul_apply] using!
    congrFun₂ (submatrix_mul_besselFrame hs (y⁻¹ * s⁻¹) id) i a
```
