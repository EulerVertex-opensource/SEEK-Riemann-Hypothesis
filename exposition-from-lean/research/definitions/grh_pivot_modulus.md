---
type: definition
title: "Pivot modulus of an averaged kernel"
status: draft
depends_on: [grh_upper_pairing, grh_floor_measure, grh_place_2, grh_split_gram, grh_level_2, grh_weyl_law, grh_heisenberg_measure, grh_upper_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.pivotModulus"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "263-263"
  statement_hash: "e0f16d8bd2d8"
  proof_hash: "ad5bed5f1b8f"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](grh_place_2.md). Let $`\iota`$ be a finite index set, $`\mathfrak s`$ a shape with $`\varrho`$ hyperbolic pairs and middle index set $`\kappa\sqcup\{z\}`$, and $`T`$ a square matrix over $`A`$ indexed by that middle set. Assume the [split Gram matrix](grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)=\{a\in\mathrm{GL}(A^I):a^*J_Ta=J_T\}`$, where $`I`$ is the full basis index set of the shape and $`a^*`$ is conjugate transpose. Fix $`m\in\mathbb N`$ and a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, with measures $`\theta`$ and $`\mu_H`$.

For each $`\ell\in\mathbb N`$, the [floor measure](grh_floor_measure.md) $`\theta_\ell`$ on $`G`$ is

```math
\theta_\ell=\begin{cases}
\omega_\ell*\eta_\ell,&\ell<\varrho,\\
\theta,&\ell=\varrho,\\
\mu_H,&\ell=\varrho+1,\\
\delta_1,&\ell>\varrho+1,
\end{cases}
```

where $`\omega_\ell`$ is the [Weyl law](grh_weyl_law.md) and $`\eta_\ell`$ the [Heisenberg measure](grh_heisenberg_measure.md). Here $`*`$ is convolution in the displayed order and $`\delta_1`$ is the unit point mass at the identity of $`G`$. The [upper measure](grh_upper_measure.md) $`\theta_{\ge\ell}`$ is the descending convolution $`\theta_{\varrho+1}*\cdots*\theta_\ell`$ for $`\ell\le\varrho+1`$ and $`\delta_1`$ for $`\ell>\varrho+1`$.

For any kernel $`k:G\times G\to\mathbb C`$ and any $`u,v\in G`$, define the [averaged kernel](grh_upper_pairing.md) by

```math
(\mathrm{av}_{\ge\ell}k)(u,v)=\int_G k(xu,xv)\,d\theta_{\ge\ell}(x).
```

This is the complex-valued Bochner integral, with value $`0`$ whenever the integrand is not integrable for $`\theta_{\ge\ell}`$. For every $`j\in\mathbb N`$ and $`g,y\in G`$, we write $`\lvert k\rvert_j(g,y)`$ for the pivot modulus

```math
\lvert k\rvert_j(g,y)=\int_G^- \bigl|(\mathrm{av}_{\ge j+1}k)(\sigma g,\sigma y)\bigr|\,d\theta_j(\sigma)\in[0,\infty].
```

The outer integral is the extended nonnegative lower Lebesgue integral, defined for arbitrary nonnegative functions by taking the supremum of the integrals of measurable lower bounds. The complex modulus is viewed in $`[0,\infty]`$. The kernel is arbitrary, and $`j`$ ranges over all natural numbers.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L263-L263)

```lean
/-- The integral ∫ |k_{j+1}(σg, σy)| dθ_j(σ), with k_{j+1} the averaged kernel
`Level.upperPairing`. -/
def pivotModulus := ∫⁻ σ, ‖F.upperPairing (j + 1) k (σ * g) (σ * y)‖ₑ ∂F.floorMeasure j
```
