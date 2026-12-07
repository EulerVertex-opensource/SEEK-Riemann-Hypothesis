---
type: lemma
title: "Joint complex differentiability of the section matrix on the open cell"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_shape_open_cell, grh_section_matrix, grh_diag_last, grh_section_frame, grh_section_coeff, grh_inv_corner, grh_frame_cols, grh_dual_frame_cols]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "differentiableAt_sectionMatrix_uncurry"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "72-79"
  statement_hash: "563dc4840d81"
  proof_hash: "e3cbc2df0955"
---

## Statement

Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`J=\{0,\ldots,\varrho\}`$, $`M=\mathbb C^{J\times J}`$, and $`B=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$, the Bessel basis index set. Write $`\xi(A)=(A^{-1})_{\varrho,\varrho}`$ for the [last diagonal entry of the inverse](../definitions/grh_inv_corner.md), where $`A^{-1}`$ is the total matrix inverse, with value zero on singular matrices. Let

```math
\mathbb D_{\mathfrak s}=\{A\in M\mid \det A\ne 0\text{ and }|\xi(A)|<1\}
```

be the [open cell](../definitions/grh_shape_open_cell.md). For every $`Z\in M`$ and every $`W\in M`$, if $`Z\in\mathbb D_{\mathfrak s}`$ and $`W\in\mathbb D_{\mathfrak s}`$, then the map

```math
(A,C)\longmapsto \gamma_{A,C,s(A,C)},\qquad M\times M\longrightarrow\mathbb C^{B\times B},
```

is complex Fréchet differentiable at $`(Z,W)`$. Here $`\gamma_{A,C,s}`$ is the [section matrix](../definitions/grh_section_matrix.md), taken at its scalar default $`s(A,C)`$, the principal complex square root of $`1-\xi(A)\xi(C)`$. The second matrix argument, which defaults to the conjugate transpose of the first when omitted, is independently quantified here.

## Proof

The determinant and all entries of the adjugate are polynomials in the complex matrix entries. Since $`\det Z\ne 0`$ and $`\det W\ne 0`$, continuity of the determinant gives neighborhoods of $`Z`$ and $`W`$ on which the determinants stay nonzero. On these neighborhoods the total matrix inverse agrees with $`A\mapsto \mathrm{adj}(A)/\det A`$. Each entry of that quotient is complex differentiable by the quotient rule. Composing with the two coordinate projections from $`M\times M`$ gives differentiability of the entries of $`A^{-1}`$ and $`C^{-1}`$ at $`(Z,W)`$, including $`\xi(A)`$ and $`\xi(C)`$. These entries are also continuous on the product of the two neighborhoods.

Set $`\delta(A,C)=1-\xi(A)\xi(C)`$. This function is complex differentiable at $`(Z,W)`$ by the product and sum rules. The open-cell hypotheses imply

```math
|\xi(Z)\xi(W)|=|\xi(Z)|\,|\xi(W)|<1,
\qquad
\mathrm{Re}\delta(Z,W)\ge 1-|\xi(Z)\xi(W)|>0.
```

Thus $`\delta(Z,W)`$ lies in the right half-plane, which is contained in the principal slit plane. On the right half-plane the principal complex square root is $`u\mapsto\exp(\tfrac12\mathrm{Log}u)`$, with $`\mathrm{Log}`$ the holomorphic principal logarithm there. It is holomorphic and nonzero there, since the exponential never vanishes. Continuity of $`\delta`$ gives a neighborhood of $`(Z,W)`$ on which $`\mathrm{Re}\delta>0`$. It follows by the chain rule and the reciprocal rule that both $`s(A,C)=\sqrt{\delta(A,C)}`$ and $`s(A,C)^{-1}`$ are complex differentiable at $`(Z,W)`$.

Write $`D(t)=\mathrm{diag}(1,\ldots,1,t)`$ and let $`F=[e_1,\ldots,e_\varrho,z]`$ and $`F'=[e_1^*,\ldots,e_\varrho^*,x_{k_0}]`$ be the fixed [frame matrix](../definitions/grh_frame_cols.md) and [dual frame matrix](../definitions/grh_dual_frame_cols.md). Every entry of $`D(t)`$ is constant or equal to $`t`$. The defining formulas are

```math
\begin{aligned}
\Upsilon(A,C)&=D(0)-I-D(0)C^{-1}\bigl(I-D(1/2)\bigr)A^{-1}D(2),\\
S(A,C)&=\bigl(F\Upsilon(A,C)+F'D(s(A,C))\bigr)A,\\
\gamma_{A,C,s(A,C)}&=I+(S(A,C)-F)F^*\\
&\quad+\Bigl(\bigl(FC^{-1}-S(A,C)\Upsilon(C,A)\bigr)D(s(A,C)^{-1})-F'\Bigr)(F')^*.
\end{aligned}
```

Here $`\Upsilon`$ is the [section coefficient matrix](../definitions/grh_section_coeff.md) and $`S(A,C)=\gamma_{A,C,s(A,C)}\mathbf f`$ is the [section frame](../definitions/grh_section_frame.md) evaluated at its scalar default. Every entry of a matrix product is a finite sum of products of entries. Consequently the first formula gives entrywise differentiability of both $`\Upsilon(A,C)`$ and $`\Upsilon(C,A)`$ using the two differentiable inverses. The second gives entrywise differentiability of $`S(A,C)`$ using $`s(A,C)`$ and the entries of the projection onto $`A`$. In the last formula the adjoints $`F^*`$ and $`(F')^*`$ are constant, so the same sum and product rules, now using $`s(A,C)^{-1}`$, give differentiability of every entry of the section matrix. Since a map into a finite product of copies of $`\mathbb C`$ is differentiable when each coordinate is, these entrywise derivatives over the row and column indices combine into the claimed complex Fréchet derivative.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L72-L79)

```lean
lemma differentiableAt_sectionMatrix_uncurry (o : W ∈ openCell) :
  DifferentiableAt ℂ (sectionMatrix · ·).uncurry (Z, W) := by
  repeat erw [differentiableAt_pi] <;> intro
  have : ∀ i j, Differentiable ℂ (@diagLast 𝔰 · i j) := by simp [diagonal, eq_comm]
  have := mul_lt_mul'' h.2 o.2
  simp_all only [uncurry, sectionMatrix, sectionFrame, sectionCoeff, invCorner,
    nonsing_inv_eq_ringInverse, mul_apply,
    Matrix.add_apply, sub_eq_add_neg, Matrix.neg_apply]; fun_prop (disch := simp_all)
```
