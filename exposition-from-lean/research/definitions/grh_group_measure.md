---
type: definition
title: "The group measure of a level"
status: draft
depends_on: [grh_stack_measure, grh_place_2, grh_split_gram, grh_level_2, grh_hyperbolic_basis, grh_bessel_u, grh_heisenberg_elem, grh_weyl_law]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.groupMeasure"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "57-57"
  statement_hash: "3624ac1f893b"
  proof_hash: "6bfbeae2da08"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and let $`m\in\mathbb N`$. Put $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$. Assume that the [split Gram matrix](grh_split_gram.md) $`J_T`$ is Hermitian and invertible, where $`J_T`$ has middle block $`T`$ and identity blocks pairing the two copies of $`\{0,\ldots,\varrho-1\}`$. Let $`G=U(J_T)=\{x\in\mathrm{GL}_{I}(A):x^*J_Tx=J_T\}`$, where $`x^*`$ is the conjugate transpose, with its given measurable structure.

Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](grh_level_2.md). Its underlying [hyperbolic basis](grh_hyperbolic_basis.md) supplies a coordinate matrix $`B_F`$ for the middle space, with columns arranged in $`m+1`$ hyperbolic pairs and an orthonormal part indexed by $`\iota`$. It is required that $`B_F^*TB_F`$ equal the model Gram matrix $`\begin{pmatrix}0&1\\1&0\end{pmatrix}\oplus J_{\{0,\ldots,m-1\},I_\iota}`$, the sum of a hyperbolic plane and a hyperbolic Gram matrix, that $`|\kappa|+1=|\iota|+2m+2`$, and that $`\mathrm{mod}_A(\det T)=1`$.

The level has two $`s`$-finite measures $`\theta`$ and $`\mu_H`$ on $`G`$, with $`\mu_H\ne 0`$. Almost every point for $`\theta`$ belongs to the subgroup $`H_\varrho`$ fixing the basis vectors of floor below $`\varrho`$, and the pushforward of $`\theta`$ by $`x\mapsto x^{-1}z`$ is the floor quadric measure $`\mathsf q_\varrho`$ of the underlying hyperbolic basis at the top frame index, the index of $`z`$, as described in the [level](grh_level_2.md) definition. Almost every point for $`\mu_H`$ belongs to the Bessel middle subgroup $`\mathsf H`$, and $`\mu_H*\delta_s=\mu_H`$ for every $`s\in\mathsf H`$. For every $`x\in G`$, the measure $`\mu_H`$ assigns mass at most $`1`$ to $`\{h\in G:\exists u\in\mathsf U,\ u(hx)\in B_{\mathrm{box}}\}`$, where $`\mathsf U`$ is the [block unitriangular subgroup](grh_bessel_u.md). The remaining data are a unit $`g\in A^\times`$ fixed by the involution, an open subset $`\mathcal B\subseteq A^I`$ containing $`0`$ and having compact closure, a compact subset $`B_{\mathrm{box}}\subseteq G`$, and a measurable subset $`C_{\mathrm{pos}}\subseteq G`$.

Write $`*`$ for measure convolution induced by multiplication in the written order and $`\delta_s`$ for the Dirac measure at $`s`$. For each $`l\in\mathbb N`$ with $`l<\varrho`$, let $`\eta_l`$ be the pushforward by the floor-$`l`$ [Heisenberg element map](grh_heisenberg_elem.md) $`(v,\beta)\mapsto\nu_l(v,\beta)`$ of the product of the volume measure on $`V_{l+1}`$ and $`\mathrm{vol}_{A^-}`$ on $`A^-=\{\beta\in A:\beta^*=-\beta\}`$. Set $`\eta_l=\delta_1`$ for $`l\ge\varrho`$. Using the [Weyl law](grh_weyl_law.md) $`\omega_l`$ at floor $`l`$, define

```math
\theta_l=\begin{cases}
\omega_l*\eta_l & l<\varrho,\\
\theta & l=\varrho,\\
\mu_H & l=\varrho+1,\\
\delta_1 & l>\varrho+1.
\end{cases}
```

For $`a,i\in\mathbb N`$, define the [descending convolution](grh_stack_measure.md) $`\mathsf m_{a,i}`$ by

```math
\mathsf m_{a,0}=\delta_1,\qquad \mathsf m_{a,i+1}=\mathsf m_{a+1,i}*(\eta_a*\theta_a).
```

We write $`\mathsf M=\mathsf m_{0,\varrho+2}`$ for the group measure of $`F`$, a measure on $`G`$. Starting with $`\delta_1`$, the recursion convolves on the right by the factors $`\eta_l*\theta_l`$ in descending order from $`l=\varrho+1`$ through $`l=0`$, inclusive. When $`\varrho=0`$, it includes both floors $`1`$ and $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L57-L57)

```lean
/-- The measure 𝖬 = (η_{ϱ+1}∗θ_{ϱ+1}) ∗ ⋯ ∗ (η₀∗θ₀) on the unitary group, the product over all
floors. -/
abbrev groupMeasure := F.stackMeasure 0 (𝔰.ϱ + 2)
```
