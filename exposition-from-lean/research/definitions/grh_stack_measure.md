---
type: definition
title: "Descending convolution of the measures of a level"
status: draft
depends_on: [grh_desc_conv, grh_heisenberg_measure, grh_floor_measure, grh_place_2, grh_split_gram, grh_bessel_index, grh_level_2, grh_heisenberg_elem, grh_weyl_law, grh_floor_weyl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.stackMeasure"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "53-53"
  statement_hash: "31d6d6f31e02"
  proof_hash: "d925a17e9718"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes and finite middle-summand index set $`\kappa`$, and let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Assume that the full [split Gram matrix](grh_split_gram.md) $`J_T`$ is Hermitian and invertible, and write $`G=\{g\in\mathrm{GL}(A^{I_{\mathrm{Bessel}}}):g^*J_Tg=J_T\}`$, where $`I_{\mathrm{Bessel}}`$ is the [Bessel index set](grh_bessel_index.md) of $`\mathfrak s`$. Fix $`m\in\mathbb N`$ and a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, with measures $`\theta`$ and $`\mu_H`$.

For each $`a\in\mathbb N`$, let $`\eta_a`$ be the [Heisenberg measure](grh_heisenberg_measure.md) on $`G`$. For $`a<\varrho`$ it is the pushforward of the product of coordinate volume on $`V_{a+1}`$ and the skew-element measure $`\mathrm{vol}_{A^-}`$ under the floor-$`a`$ [Heisenberg element map](grh_heisenberg_elem.md) $`(v,\beta)\mapsto\nu_a(v,\beta)`$. Here $`V_{a+1}`$ is the coordinate space indexed by the basis indices of floor at least $`a+1`$. For $`a\ge\varrho`$, set $`\eta_a=\delta_{1_G}`$.

For $`a<\varrho`$, let $`\omega_a`$ be the [Weyl law](grh_weyl_law.md), the pushforward under $`c\mapsto s_a(c)^{-1}`$, where $`s_a(c)`$ is the [Weyl element at floor](grh_floor_weyl.md) $`a`$, of the measure on $`A`$ with density $`\mathrm{mod}_A(c)^{|\kappa|+1+2(\varrho-(a+1))}`$ with respect to the additive Haar volume of $`A`$. Define the [floor measure](grh_floor_measure.md) $`\theta_a`$ and the convolution factor $`\sigma_a`$ by

```math
\theta_a=\begin{cases}
\omega_a*\eta_a & a<\varrho,\\
\theta & a=\varrho,\\
\mu_H & a=\varrho+1,\\
\delta_{1_G} & a>\varrho+1,
\end{cases}
\qquad \sigma_a=\eta_a*\theta_a.
```

Here $`\mu*\nu`$ is measure convolution in the order given by $`(x,y)\mapsto xy`$, with $`x`$ from $`\mu`$ and $`y`$ from $`\nu`$. For every starting floor $`l\in\mathbb N`$ and number of factors $`i\in\mathbb N`$, we write $`\mathsf m_{l,i}`$ for the stack measure on $`G`$, defined by

```math
\mathsf m_{l,0}=\delta_{1_G},\qquad \mathsf m_{l,i+1}=\mathsf m_{l+1,i}*\sigma_l.
```

Thus for $`i>0`$ it is the [descending convolution](grh_desc_conv.md) $`\sigma_{l+i-1}*\cdots*\sigma_l`$: the factors have indices $`l+i-1,l+i-2,\ldots,l`$, in that order from left to right, with parentheses as specified by the recursion. We also write $`\mathsf m_i=\mathsf m_{0,i}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L53-L53)

```lean
/-- The convolution (η_{l+i−1}∗θ_{l+i−1}) ∗ ⋯ ∗ (η_l∗θ_l) of i factors; for l = 0 it is the
measure 𝗆_i. -/
abbrev stackMeasure := descConv fun a ↦ heisenbergMeasure a ∗ₘ F.floorMeasure a
```
