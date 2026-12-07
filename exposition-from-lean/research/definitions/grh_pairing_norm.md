---
type: definition
title: "Squared pairing integral for a level"
status: draft
depends_on: [grh_upper_measure, grh_place_2, grh_split_gram, grh_level_2, grh_floor_measure, grh_weyl_law, grh_heisenberg_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.pairingNorm"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "50-50"
  statement_hash: "b787165d41ca"
  proof_hash: "7495832766f5"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite set, let $`m\in\mathbb N`$, and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite set, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`J_T`$ for the [split Gram matrix](grh_split_gram.md), which has middle block $`T`$ and pairs the two outer blocks of size $`\varrho`$ by identity matrices. Assume $`J_T`$ is Hermitian and invertible, and write $`G`$ for the group of invertible matrices $`g`$ satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose.

Let $`F`$ be a [level](grh_level_2.md) for $`(\iota,T,m)`$. Write $`\theta_l`$ for its [floor measures](grh_floor_measure.md) on $`G`$. For $`l<\varrho`$, $`\theta_l=\omega_l\ast_m\eta_l`$ is the multiplicative convolution of the [Weyl law](grh_weyl_law.md) $`\omega_l`$ with the [Heisenberg measure](grh_heisenberg_measure.md) $`\eta_l`$, in that order. At $`l=\varrho`$ it is the measure $`\theta`$ of $`F`$, at $`l=\varrho+1`$ it is the measure $`\mu_H`$ of $`F`$, and above that it is the Dirac measure at the identity. Let $`\theta_{\ge0}`$ be the [upper measure](grh_upper_measure.md) of $`F`$ from floor $`0`$ on, the descending convolution

```math
\theta_{\ge0}=\theta_{\varrho+1}*\theta_{\varrho}*\cdots*\theta_0.
```

The convolution is formed by starting with the Dirac measure at the identity and convolving on the right by each floor measure in descending order.

For a finite set $`I`$ and arbitrary functions $`W,W'\colon G\to\mathbb C^I`$, with the standard complex Euclidean inner product on $`\mathbb C^I`$, we write $`\mathcal N_F(W,W')`$ for the squared pairing integral, the value in $`[0,\infty]`$ given by

```math
\mathcal N_F(W,W')=
\int_G^-\left(\int_G^-\bigl|\langle W(x),W'(y)\rangle_{\mathbb C}\bigr|^2\,d\theta_{\ge0}(y)\right)d\theta_{\ge0}(x).
```

Here $`\int^-`$ denotes the lower Lebesgue integral, defined for an arbitrary extended nonnegative integrand as the supremum of the integrals of measurable simple functions bounded pointwise by that integrand. The inner integral is in $`y`$ and the outer integral is in $`x`$, both with respect to $`\theta_{\ge0}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L50-L50)

```lean
/-- The number 𝖭(W, W') = ∬ |⟨W(x), W'(y)⟩|², both variables integrated against θ_{ϱ+1} ∗ ⋯ ∗
θ₀. -/
def Level.pairingNorm := ∫⁻ x, ∫⁻ y, ‖⟪W x, W' y⟫_ℂ‖ₑ ^ 2 ∂F.upperMeasure 0 ∂F.upperMeasure 0
```
