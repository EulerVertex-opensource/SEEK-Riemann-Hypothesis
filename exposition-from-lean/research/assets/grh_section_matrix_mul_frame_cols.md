---
type: lemma
title: "The section matrix sends the frame columns to the section frame"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_section_matrix, grh_frame_cols, grh_section_frame, grh_section_coeff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sectionMatrix_mul_frameCols"
  module: "New.RealPlace.GramSection"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSection.lean"
  lines: "17-18"
  statement_hash: "7a964f69455c"
  proof_hash: "41a8877cfa8e"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Set $`J=\{0,\ldots,\rho\}`$ and $`B=\{0,\ldots,\rho-1\}\sqcup((\kappa\sqcup\{*\})\sqcup\{0,\ldots,\rho-1\})`$. In the coordinate basis of $`\mathbb C^B`$, let $`e_a`$ and $`e_a^*`$ denote the basis vectors from the first and last copies of $`\{0,\ldots,\rho-1\}`$, respectively. Let $`z`$ be the basis vector indexed by $`*`$ and let $`x_{k_0}`$ be the basis vector indexed by $`k_0`$. Let $`F`$ and $`F'`$ be the complex matrices with rows indexed by $`B`$ and columns indexed by $`J`$ whose ordered columns are $`(e_0,\ldots,e_{\rho-1},z)`$ and $`(e_0^*,\ldots,e_{\rho-1}^*,x_{k_0})`$, respectively.

For every complex matrix $`Z`$ indexed by $`J\times J`$, take $`W=Z^{\mathrm H}`$, write $`t=\rho`$ for the last index of $`J`$, and set $`s=\sqrt{1-(Z^{-1})_{tt}(W^{-1})_{tt}}`$ using the principal complex square root. Here $`\mathrm H`$ denotes conjugate transpose, the inverse of a singular square matrix is the zero matrix, and the scalar inverse of zero is zero. Let $`D(u)=\mathrm{diag}(1,\ldots,1,u)`$ on $`J`$. For complex matrices $`U,V`$ indexed by $`J\times J`$, let $`\Upsilon(U,V)`$ be the [section coefficient matrix](../definitions/grh_section_coeff.md)

```math
\Upsilon(U,V)=D(0)-I_J-D(0)V^{-1}(I_J-D(1/2))U^{-1}D(2).
```

The [section frame](../definitions/grh_section_frame.md) $`S=\gamma_{Z,W,s}\mathbf f`$ and the [section matrix](../definitions/grh_section_matrix.md) $`M=\gamma_{Z,W,s}`$ with these defaults are

```math
\begin{aligned}
S&=(F\Upsilon(Z,W)+F'D(s))Z,\\
M&=I_B+(S-F)F^{\mathrm H}+\bigl((FW^{-1}-S\Upsilon(W,Z))D(s^{-1})-F'\bigr)(F')^{\mathrm H}.
\end{aligned}
```

Then

```math
MF=S.
```

## Proof

Since $`F`$ and $`F'`$ are matrices associated with maps of index sets, each column of $`F`$ and $`F'`$ is the coordinate vector at its specified basis index. Write $`p_j`$ and $`q_j`$ for the indices of the $`j`$-th columns of $`F`$ and $`F'`$, respectively. The indices $`p_j`$ for $`j< t`$ lie in the first copy of $`\{0,\ldots,\rho-1\}`$ and are pairwise distinct. The last index $`p_t`$ is the singleton index in the middle block. The indices $`q_i`$ for $`i< t`$ lie in the last copy of $`\{0,\ldots,\rho-1\}`$, and $`q_t`$ lies in the $`\kappa`$ summand of the middle block. Thus $`p_i=p_j`$ holds exactly when $`i=j`$, and $`q_i\ne p_j`$ for every $`i,j\in J`$. This also covers $`\rho=0`$, when the only two column indices are the distinct middle-block indices for $`z`$ and $`x_{k_0}`$.

For $`b\in B`$, the entries $`F_{bj}`$ and $`F'_{bj}`$ are the indicators of $`b=p_j`$ and $`b=q_j`$, respectively. These entries are $`0`$ or $`1`$ and are fixed by complex conjugation. Hence

```math
\begin{aligned}
(F^{\mathrm H}F)_{ij}&=\sum_{b\in B}\mathbf 1_{b=p_i}\mathbf 1_{b=p_j}=\mathbf 1_{i=j},\\
((F')^{\mathrm H}F)_{ij}&=\sum_{b\in B}\mathbf 1_{b=q_i}\mathbf 1_{b=p_j}=0.
\end{aligned}
```

Write $`A=(FW^{-1}-S\Upsilon(W,Z))D(s^{-1})-F'`$. Distributing the right multiplication by $`F`$ and using associativity gives

```math
MF=I_BF+(S-F)(F^{\mathrm H}F)+A((F')^{\mathrm H}F)=F+(S-F)I_J+A0=S.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSection.lean#L17-L18)

```lean
lemma sectionMatrix_mul_frameCols : sectionMatrix Z * 𝔰.frameCols =
  sectionFrame Z := by simp [sectionMatrix]
```
