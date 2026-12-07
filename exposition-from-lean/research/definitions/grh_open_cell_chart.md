---
type: definition
title: "Open-cell coordinate map for the unitary group"
status: draft
depends_on: [grh_shape_2, grh_unipotent_of, grh_embed_h, grh_cayley_chart, grh_skew_column_equiv, grh_gram_section, grh_skew_of_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "openCellChart"
  module: "New.RealPlace.CellNeighbourhood"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/CellNeighbourhood.lean"
  lines: "15-17"
  statement_hash: "e5a18f3f2299"
  proof_hash: "d6c32f08e838"
uses_definitions: []
---

## Statement

Fix a [shape](grh_shape_2.md) $`\mathfrak s`$ consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`E=\{0,\ldots,\varrho-1\}`$, $`L=\{0,\ldots,\varrho\}`$, and $`K=\kappa\setminus\{k_0\}`$. Write $`\mathrm{Mat}_{A,B}(\mathbb F)`$ for matrices with row set $`A`$ and column set $`B`$, and $`\mathrm{Mat}_A(\mathbb F)`$ when both sets are $`A`$. The ambient basis consists of $`(e_j)_{j\in E}`$, $`(x_k)_{k\in\kappa}`$, $`z`$, and $`(e_j^*)_{j\in E}`$. Let $`J_1`$ be the Gram matrix pairing $`e_j`$ with $`e_j^*`$ by identity blocks, with the identity form on $`X_0=\mathrm{span}_{\mathbb C}\{x_k:k\in\kappa\}`$ and the form $`-1`$ on $`z`$. Let $`G_1`$ be the group of invertible complex matrices $`g`$ with $`g^*J_1g=J_1`$, where $`*`$ denotes conjugate transpose. Put $`P=\mathrm{Mat}_{E,\kappa}(\mathbb C)\times\mathrm{Mat}_E(\mathbb R)`$.

We write $`\varphi_{\mathfrak s}`$ for the open-cell chart, the map with values in $`G_1`$ defined on the full product

```math
\mathrm{Mat}_L(\mathbb C)\times\bigl(\mathbb R\times\mathbb C^K\bigr)\times P\times\mathrm{Mat}_\kappa(\mathbb R)\times P.
```

In the displayed order, its input is $`(Z,\theta,q,\eta,r)`$ and its value $`\varphi_{\mathfrak s}(Z,\theta,q,\eta,r)`$ is

```math
 u(q)\,\iota\bigl(c(T(\theta,0))\bigr)\,\gamma_Z\,\bigl(u(r)\,\iota(c(\eta))\bigr)^{-1}.
```

Here $`T=\sigma_{k_0}`$ is the [volume-preserving skew-column equivalence](grh_skew_column_equiv.md), the real linear equivalence inverse to the map sending a real $`\kappa\times\kappa`$ matrix $`y`$ to the pair consisting of $`(y_{k_0k_0},(\mathrm{sk}(y)_{ak_0})_{a\in K})`$ and the submatrix $`y_{K,K}`$. Thus the second argument of $`T`$ is the zero real $`K\times K`$ matrix. The [map](grh_skew_of_real.md) $`\mathrm{sk}`$ sends a square real matrix $`b`$ to the skew-Hermitian matrix with diagonal entries $`i b_{aa}`$ and off-diagonal entries $`((1+i)b_{ab}-(1-i)b_{ba})/\sqrt{2}`$.

The [Cayley chart](grh_cayley_chart.md) $`c=C_I`$ for the identity form sends a real $`\kappa\times\kappa`$ matrix $`y`$ to the element of $`H=U(X_0)`$ with matrix

```math
2\bigl(I-\tfrac12\mathrm{sk}(y)\bigr)^{-1}-I.
```

In the Cayley formula the inverse of a singular matrix is taken to be zero, which would give $`-I`$ for a singular denominator. For this identity form the denominator is always invertible, since a skew-Hermitian matrix has only purely imaginary eigenvalues. The [embedding](grh_embed_h.md) $`\iota=\iota_{\mathfrak s,1}`$ acts on $`X_0`$ by its argument and fixes the other basis vectors.

Let $`X`$, $`W`$, and $`D`$ be the column matrices of $`(e_j)_{j\in E}`$, $`(x_k)_{k\in\kappa}`$, and $`(e_j^*)_{j\in E}`$, respectively. For $`(a,b)\in P`$, the [unipotent element](grh_unipotent_of.md) $`u(a,b)`$ has matrix

```math
I+XaW^*-Wa^*D^*+X\bigl(\mathrm{sk}(b)-\tfrac12 aa^*\bigr)D^*.
```

The [Gram section](grh_gram_section.md) $`\gamma_Z`$ is the identity unless $`Z`$ is invertible and $`|\xi|<1`$, where $`\xi`$ is the last diagonal entry of $`Z^{-1}`$. On that open cell put $`B=Z^*`$ and $`s=\sqrt{1-|\xi|^2}`$, viewed as a positive real number in $`\mathbb C`$. For $`t\in\mathbb C`$, write $`\Delta(t)=\mathrm{diag}(1,\ldots,1,t)`$ on $`L`$. Let $`F`$ and $`F'`$ have columns $`((e_j)_{j\in E},z)`$ and $`((e_j^*)_{j\in E},x_{k_0})`$, respectively. For the two ordered pairs $`(A,C)=(Z,B)`$ and $`(B,Z)`$, set

```math
Y(A,C)=\Delta(0)-I-\Delta(0)C^{-1}\bigl(I-\Delta(1/2)\bigr)A^{-1}\Delta(2),
\qquad S=\bigl(FY(Z,B)+F'\Delta(s)\bigr)Z.
```

Then $`\gamma_Z`$ has matrix

```math
I+(S-F)F^*+\bigl((FB^{-1}-SY(B,Z))\Delta(s^{-1})-F'\bigr)F'^*.
```

The inverse in the defining product for $`\varphi_{\mathfrak s}`$ is the group inverse of the entire right-hand factor.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/CellNeighbourhood.lean#L15-L17)

```lean
/-- The chart (Z, η, q, y, q') ↦ u(q)·c(η)·γ_Z·(u(q')·c(y))⁻¹ of G₁, with u = `unipotentOf` and
c the Cayley chart of H = U(X₀), at η after the coordinate change `skewColumnEquiv`. -/
noncomputable def openCellChart {𝔰 : Shape} := fun (Z, θ, q, η, r) ↦ unipotentOf q * embedH
    (cayleyChart 1 (skewColumnEquiv 𝔰.k₀ (θ, 0))) * gramSection Z *
  (unipotentOf r * embedH (cayleyChart 1 η))⁻¹
```
