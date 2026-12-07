---
type: lemma
title: "The mixed Gram matrix of the frame and its section image"
status: draft
source:
  kind: note
depends_on: [grh_section_matrix_mul_frame_cols]
uses_definitions: [grh_shape_j1, grh_section_matrix, grh_frame_cols, grh_section_frame, grh_section_coeff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameCols_gram_sectionMatrix"
  module: "New.RealPlace.GramSection"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSection.lean"
  lines: "20-21"
  statement_hash: "4ce429c8e055"
  proof_hash: "11063034a566"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`n=\rho+1`$. In the ambient complex coordinate space with basis ordered as $`(e_1,\ldots,e_\rho),(x_k)_{k\in\kappa},z,(e_1^*,\ldots,e_\rho^*)`$, let $`J_{T_1}`$ be the [Gram matrix](../definitions/grh_shape_j1.md) that pairs $`e_i`$ with $`e_j^*`$ in both orders by $`\delta_{ij}`$, has identity block on the $`x_k`$ coordinates and entry $`-1`$ at $`z`$, and has all other entries zero. Let $`F=[e_1,\ldots,e_\rho,z]`$ be the [frame matrix](../definitions/grh_frame_cols.md). For every $`Z\in M_n(\mathbb C)`$, let $`M=\gamma_{Z,W,s}`$ be the [section matrix](../definitions/grh_section_matrix.md) with the default arguments $`W=Z^*`$ and $`s=\sqrt{1-(Z^{-1})_{nn}(W^{-1})_{nn}}`$. Here $`*`$ denotes conjugate transpose, the square root is the complex square root, the inverse of a singular square matrix is the zero matrix, and the scalar inverse of zero is zero. Then

```math
F^*J_{T_1}(MF)=Z.
```

## Proof

Let $`F'`$ have columns $`(e_1^*,\ldots,e_\rho^*,x_{k_0})`$. Write $`D(t)=\mathrm{diag}(1,\ldots,1,t)`$, $`P=D(0)`$, and $`Q=I_n-P`$, the projection onto the last coordinate. The pairings encoded by $`J_{T_1}`$ give

```math
F^*J_{T_1}F=-Q,\qquad F^*J_{T_1}F'=P.
```

Indeed, among the columns of $`F`$ only $`z`$ has a nonzero pairing with a column of $`F`$, namely its self-pairing $`-1`$. Between the columns of $`F`$ and $`F'`$, the only nonzero pairings are those of $`e_i`$ with $`e_i^*`$, each equal to $`1`$.

By [the section matrix sending the frame columns to the section frame](grh_section_matrix_mul_frame_cols.md) and the definition of the [section frame](../definitions/grh_section_frame.md) $`\gamma_{Z,W,s}\mathbf f`$,

```math
MF=(F\Upsilon(Z,W)+F'D(s))Z,
```

where the definition of the [section coefficient matrix](../definitions/grh_section_coeff.md) gives

```math
\Upsilon(Z,W)=P-I_n-PW^{-1}(I_n-D(1/2))Z^{-1}D(2).
```

Since $`QP=0`$ and $`Q^2=Q`$, left multiplication of this formula by $`Q`$ gives $`Q\Upsilon(Z,W)=-Q`$. Also $`PD(s)=P`$, since $`P`$ retains the first $`\rho`$ coordinates and annihilates the last. Thus

```math
F^*J_{T_1}(MF)=\bigl(-Q\Upsilon(Z,W)+PD(s)\bigr)Z=(Q+P)Z=Z.
```

These calculations also cover $`\rho=0`$, when $`P=0`$ and $`Q=I_1`$, and use no cancellation of an inverse.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSection.lean#L20-L21)

```lean
lemma frameCols_gram_sectionMatrix : 𝔰.frameColsᴴ * 𝔰.J₁ * (sectionMatrix Z * 𝔰.frameCols) =
  Z := by simp [↓sectionMatrix_mul_frameCols, sectionFrame]; simp [sectionCoeff]
```
