---
type: definition
title: "Recursive weighted square sum over the floors"
status: draft
depends_on: [grh_shape_n, grh_weighted_square, grh_floor_measure, grh_place_2, grh_split_gram, grh_level_2, grh_weyl_law, grh_heisenberg_measure, grh_floor_weight, grh_upper_pairing, grh_upper_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.weightedSquareSum"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "271-272"
  statement_hash: "ca814156c822"
  proof_hash: "0111bfe36eaf"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md). Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, and let $`T`$ be a matrix over $`A`$ indexed by the middle index set of $`\mathfrak s`$. Assume the [split Gram matrix](grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)`$ for the group of invertible matrices $`u`$ satisfying $`u^*J_Tu=J_T`$. Set $`n=\varrho+1`$. For $`m\in\mathbb N`$, take a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m)`$, an arbitrary kernel $`k\colon G\times G\to\mathbb C`$, and a position $`x\in G`$.

Write $`\theta_j`$ for the [floor measure](grh_floor_measure.md) of $`F`$ at floor $`j`$. For $`j<\varrho`$ this is the convolution $`\omega_j\ast_m\eta_j`$ of the [Weyl law](grh_weyl_law.md) $`\omega_j`$ with the [Heisenberg measure](grh_heisenberg_measure.md) $`\eta_j`$, in that order. At $`j=\varrho`$ it is the measure $`\theta`$ of $`F`$, at $`j=n`$ it is the measure $`\mu_H`$ of $`F`$, and for $`j>n`$ it is the unit point mass at the identity. Write $`\wp_j(h,hx)`$ for the [floor weight](grh_floor_weight.md) of $`F`$, and $`\mathrm{av}_{\ge r}k`$ for the [average](grh_upper_pairing.md) of $`k`$ over the upper floors from $`r`$ on. Thus $`(\mathrm{av}_{\ge r}k)(h,y)`$ is the complex Bochner integral of $`\sigma\mapsto k(\sigma h,\sigma y)`$ against the [upper measure](grh_upper_measure.md) $`\theta_{\ge r}`$, with value zero when that integrand is nonintegrable. The [weighted square](grh_weighted_square.md) at $`h\in G`$ is
```math
\mathsf A_j(h)=\wp_j(h,hx)\,\bigl|(\mathrm{av}_{\ge j+1}k)(h,hx)\bigr|^2,
```
where the absolute value is the complex modulus and the product is taken in $`[0,\infty]`$ with $`0\cdot\infty=0`$.

For $`j\in\mathbb N`$ and $`g\in G`$, we write $`\mathsf b_j(g)\in[0,\infty]`$ for the weighted square sum, defined by downward recursion from $`\mathsf b_j\equiv 0`$ for every $`j\ge n`$:
```math
\mathsf b_j(g)=
\begin{cases}
\displaystyle\int_G^- \bigl(\mathsf A_j(\sigma g)+\mathsf b_{j+1}(\sigma g)\bigr)\,d\theta_j(\sigma),&j< n,\\
0,&j\ge n.
\end{cases}
```
Here $`\int^-`$ is the lower Lebesgue integral, defined for arbitrary extended nonnegative functions as the supremum of the integrals of nonnegative measurable simple functions bounded above by the integrand. In both terms of the integrand, $`\sigma`$ multiplies the group argument on the left, and the position $`x`$ stays fixed throughout the recursion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L271-L272)

```lean
/-- The function 𝖻_j(g) = ∫ (𝖠_j + 𝖻_{j+1})(σg) dθ_j(σ) for j ≤ ϱ, and 0 for j > ϱ, where 𝖠_j is
`Level.weightedSquare` at the position x. -/
def weightedSquareSum x j g := if j < 𝔰.n then ∫⁻ σ,
  F.weightedSquare j k x (σ * g) + weightedSquareSum x (j + 1) (σ * g) ∂F.floorMeasure j else 0
```
