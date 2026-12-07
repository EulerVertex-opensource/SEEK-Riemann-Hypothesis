---
type: definition
title: "Kernel pairing averaged over the upper floors"
status: draft
depends_on: [grh_upper_measure, grh_place_2, grh_split_gram, grh_level_2, grh_floor_measure, grh_weyl_law, grh_heisenberg_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.upperPairing"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "243-243"
  statement_hash: "053991be4f4e"
  proof_hash: "95aefe056d76"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$, and let $`m\in\mathbb N`$. Assume that the [split Gram matrix](grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic planes to $`T`$, is Hermitian and invertible. Write $`G=U(J_T)`$ for the group of invertible matrices $`u`$ satisfying $`u^*J_Tu=J_T`$, where $`u^*`$ is conjugate transpose.

Given a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$ with measures $`\theta`$ and $`\mu_H`$, a natural number $`j`$, an arbitrary kernel $`k:G\times G\to\mathbb C`$, and elements $`g,y\in G`$, we write $`(\mathrm{av}_{\ge j}k)(g,y)`$ for the kernel pairing averaged over the upper floors,

```math
(\mathrm{av}_{\ge j}k)(g,y)
=\int_G k(xg,xy)\,d\theta_{\ge j}(x).
```

Here $`\theta_{\ge j}`$ is the [upper measure](grh_upper_measure.md) of $`F`$, the descending convolution of the [floor measures](grh_floor_measure.md) $`\theta_\ell`$ from floor $`\varrho+1`$ down to floor $`j`$. Precisely, writing $`\ast`$ for measure convolution on $`G`$ and $`\delta_1`$ for the Dirac mass at the group identity, set

```math
D_F(a,0)=\delta_1,\qquad D_F(a,r+1)=D_F(a+1,r)\ast\theta_a,\qquad
\theta_{\ge j}=D_F\bigl(j,\max(\varrho+2-j,0)\bigr)
```

for natural numbers $`a,r`$. Thus $`\theta_{\ge j}=\delta_1`$ when $`j>\varrho+1`$. For $`\ell<\varrho`$, the floor measure is the convolution of the [Weyl law](grh_weyl_law.md) $`\omega_\ell`$ with the [Heisenberg measure](grh_heisenberg_measure.md) $`\eta_\ell`$ in that order. At $`\ell=\varrho`$ it is $`\theta`$, at $`\ell=\varrho+1`$ it is $`\mu_H`$, and above $`\varrho+1`$ it is $`\delta_1`$.

The integral is the complex-valued Bochner integral. It is defined to be $`0`$ if $`x\mapsto k(xg,xy)`$ is non-integrable with respect to $`\theta_{\ge j}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L243-L243)

```lean
/-- The averaged kernel k_j(g, y) = ∫ k(σg, σy) dθ_{[j,ϱ+1]}(σ), where θ_{[j,ϱ+1]} = θ_{ϱ+1} ∗ ⋯
∗ θ_j. -/
def upperPairing := ∫ x, k (x * g) (x * y) ∂F.upperMeasure j
```
