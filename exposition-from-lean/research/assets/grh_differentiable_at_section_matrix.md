---
type: lemma
title: "Real differentiability of the section matrix on the open cell"
status: draft
source:
  kind: note
depends_on: [grh_differentiable_at_section_matrix_uncurry]
uses_definitions: [grh_section_matrix, grh_inv_corner, grh_shape_open_cell, grh_section_coeff, grh_section_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "differentiableAt_sectionMatrix"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "89-91"
  statement_hash: "d99c9d8e488e"
  proof_hash: "8e56538c306b"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be any shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`J=\{0,\ldots,\varrho\}`$, $`t=\varrho`$, and $`B=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$, where $`\{z\}`$ is the additional singleton in the middle index set. Write $`M=\mathbb C^{J\times J}`$ and $`\xi(X)=(X^{-1})_{tt}`$ for the [last diagonal entry of the inverse](../definitions/grh_inv_corner.md). The [open cell](../definitions/grh_shape_open_cell.md) is

```math
\mathbb D_{\mathfrak s}=\{X\in M:\det X\ne 0,\ |\xi(X)|<1\}.
```

For independent $`X,W\in M`$, let $`D(a)=\mathrm{diag}(1,\ldots,1,a)`$ on $`J`$, and set

```math
\begin{aligned}
\Upsilon(X,W)&=D(0)-I_J-D(0)W^{-1}\bigl(I_J-D(1/2)\bigr)X^{-1}D(2),\\
s(X,W)&=\sqrt{1-\xi(X)\xi(W)},\\
S(X,W)&=\bigl(F\Upsilon(X,W)+F'D(s(X,W))\bigr)X.
\end{aligned}
```

Here $`\Upsilon`$ is the [section coefficient matrix](../definitions/grh_section_coeff.md), $`S(X,W)`$ is the [section frame](../definitions/grh_section_frame.md), and $`F`$ and $`F'`$ are the fixed $`B\times J`$ coordinate matrices with columns $`(e_1,\ldots,e_{\varrho},z)`$ and $`(e_1^*,\ldots,e_{\varrho}^*,x_{k_0})`$, respectively. With $`H`$ denoting conjugate transpose, the two-argument [section matrix](../definitions/grh_section_matrix.md) $`A(X,W)=\gamma_{X,W,s(X,W)}`$ is

```math
A(X,W)=I_B+\bigl(S(X,W)-F\bigr)F^H+\Bigl(\bigl(FW^{-1}-S(X,W)\Upsilon(W,X)\bigr)D(s(X,W)^{-1})-F'\Bigr)(F')^H.
```

The formulas use the principal complex square root, the zero matrix as the inverse of a singular matrix, and $`0^{-1}=0`$ for a complex scalar. For every $`Z\in M`$ with $`Z\in\mathbb D_{\mathfrak s}`$, the map $`X\mapsto A(X,X^H)`$ from $`M`$ to $`\mathbb C^{B\times B}`$ is Fréchet differentiable at $`Z`$ over $`\mathbb R`$.

## Proof

Fix $`Z\in\mathbb D_{\mathfrak s}`$. Since $`\det(Z^H)=\overline{\det Z}`$, the matrix $`Z^H`$ is invertible. Taking conjugate transposes in $`ZZ^{-1}=Z^{-1}Z=I_J`$ shows that $`(Z^{-1})^H`$ is the inverse of $`Z^H`$. The $`tt`$ entry of this identity gives $`\xi(Z^H)=\overline{\xi(Z)}`$. Thus $`|\xi(Z^H)|=|\xi(Z)|<1`$, so $`Z^H\in\mathbb D_{\mathfrak s}`$.

Apply the [joint complex differentiability of the section matrix on the open cell](grh_differentiable_at_section_matrix_uncurry.md) to $`Z`$ and $`W=Z^H`$, using these two open-cell memberships. It gives complex Fréchet differentiability of $`(X,W)\mapsto A(X,W)`$ at $`(Z,Z^H)`$. Its complex derivative is also a continuous real-linear map after restriction of scalars. The same first-order remainder estimate holds over $`\mathbb R`$, so the map is real differentiable there.

The map $`G(X)=(X,X^H)`$ is real-linear because conjugate transpose is additive and commutes with real scalar multiplication. Both its domain and codomain are finite-dimensional real normed spaces, so $`G`$ is continuous. Its real Fréchet derivative at $`Z`$ is $`U\mapsto(U,U^H)`$, since $`G(Z+U)-G(Z)=G(U)`$ exactly. Now $`G(Z)=(Z,Z^H)`$, so the real Fréchet chain rule gives differentiability at $`Z`$ of $`A\circ G`$. Substituting $`W=X^H`$ in $`A`$ also substitutes $`s(X,X^H)`$ for the square-root parameter, which gives precisely the section matrix with its default arguments, the map in the statement.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L89-L91)

```lean
/-- For Z in the open set Ω (Z invertible, with last diagonal entry of Z⁻¹ of absolute value
less than 1), the matrix-valued map `sectionMatrix`, as a function of its matrix argument,
is real-differentiable at Z. -/
lemma differentiableAt_sectionMatrix : DifferentiableAt ℝ sectionMatrix Z :=
  .comp Z (f := fun Z ↦ (Z, star Z))
  ((differentiableAt_sectionMatrix_uncurry Zᴴ h (by simpa)).restrictScalars ℝ) (by fun_prop)
```
