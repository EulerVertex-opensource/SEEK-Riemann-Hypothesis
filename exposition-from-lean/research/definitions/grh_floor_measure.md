---
type: definition
title: "The measure attached to a floor of a level"
status: draft
depends_on: [grh_weyl_law, grh_heisenberg_measure, grh_shape_n, grh_place_2, grh_split_gram, grh_level_2, grh_floor_weyl, grh_heisenberg_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.floorMeasure"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "46-47"
  statement_hash: "de26a8f4525c"
  proof_hash: "4bafa738c27e"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure with volume measure $`\mathrm{vol}_A`$, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be an $`A`$-valued square matrix indexed by $`\kappa\sqcup\{z\}`$. Assume that the [split Gram matrix](grh_split_gram.md) $`J_T`$, formed by adjoining $`\varrho`$ hyperbolic pairs to $`T`$, is Hermitian and invertible. Write $`G=U(J_T)`$ for the group of invertible matrices $`g`$ satisfying $`g^*J_Tg=J_T`$.

For $`m\in\mathbb N`$, let $`F\in\mathcal L(\iota,T,m)`$ be a [level](grh_level_2.md). Write $`\theta`$ and $`\mu_H`$ for its two measures on $`G`$. For every $`l\in\mathbb N`$, we write $`\theta_l`$ for the floor measure, the measure on $`G`$ given by

```math
\theta_l=\begin{cases}
\omega_l *_m \eta_l & l<\varrho,\\
\theta & l=\varrho,\\
\mu_H & l=\varrho+1,\\
\delta_{1_G} & l>\varrho+1.
\end{cases}
```

Here $`*_m`$ is multiplicative convolution, the pushforward of the product measure by $`(x,y)\mapsto xy`$, with the Weyl factor on the left. The measure $`\delta_{1_G}`$ is unit mass at the identity of $`G`$.

For $`l<\varrho`$, the [Weyl measure](grh_weyl_law.md) $`\omega_l`$ is the pushforward by $`c\mapsto s_l(c)^{-1}`$ of the measure on $`A`$ with density $`\mathrm{mod}_A(c)^{|\kappa|+1+2(\varrho-l-1)}`$ relative to $`\mathrm{vol}_A`$. Here $`\mathrm{mod}_A`$ is the place modulus, and $`\varrho-l-1`$ is nonnegative on this branch. For a unit $`c\in A^\times`$, the [Weyl element](grh_floor_weyl.md) $`s_l(c)`$ sends $`e_{l+1}`$ to $`c e^*_{l+1}`$ and $`e^*_{l+1}`$ to $`(\overline c)^{-1}e_{l+1}`$ and fixes the other basis vectors. For a nonunit $`c`$, $`s_l(c)=1_G`$.

On the same branch, let $`V_{l+1}`$ be the coordinate module on basis indices of floor at least $`l+1`$, equipped with $`\mathrm{vol}_{V_{l+1}}`$, the product of the given volume measure on $`A`$ over these coordinates. The floor of $`e_j`$ and $`e_j^*`$ is $`j-1`$, that of $`z`$ is $`\varrho`$, and that of each basis index in $`\kappa`$ is $`\varrho+1`$. Put $`A^- = \{\beta\in A\mid \overline\beta=-\beta\}`$. The [Heisenberg measure](grh_heisenberg_measure.md) $`\eta_l`$ is the pushforward of $`\mathrm{vol}_{V_{l+1}}\otimes\mathrm{vol}_{A^-}`$ on $`V_{l+1}\times A^-`$ by the floor-$`l`$ Eichler transformation map $`(v,\beta)\mapsto\nu_l(v,\beta)`$, the [Heisenberg element](grh_heisenberg_elem.md). This map uses the trace-one element $`\tau`$ from $`P`$ and sends $`e^*_{l+1}`$ to $`e^*_{l+1}+v+(\beta-\tau v^*J_Tv)e_{l+1}`$, with $`v`$ extended by zero to the full coordinate module. Thus the first branch uses the product map $`(c,v,\beta)\mapsto s_l(c)^{-1}\nu_l(v,\beta)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L46-L47)

```lean
/-- The measure θ_l of floor l: the law of w_l(c)⁻¹ν under `Place.weylLaw` and η_l for l < ϱ; θ,
μH for l = ϱ, ϱ+1; the unit mass at 1 beyond. -/
def floorMeasure l := if l < 𝔰.ϱ then weylLaw l ∗ₘ heisenbergMeasure l else if l =
  𝔰.ϱ then F.θ else if l = 𝔰.n then F.measureH else dirac 1
```
