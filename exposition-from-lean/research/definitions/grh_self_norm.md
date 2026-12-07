---
type: definition
title: "Self-norm from descending convolution of the floor measures"
status: draft
depends_on: [grh_weighted_square_sum, grh_desc_conv, grh_floor_measure, grh_place_2, grh_split_gram, grh_level_2, grh_weyl_law, grh_heisenberg_measure, grh_weighted_square, grh_floor_weight, grh_upper_pairing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.selfNorm"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "276-276"
  statement_hash: "a4a55a008252"
  proof_hash: "6b7831e3c59a"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Assume that the [split Gram matrix](grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic pairs to $`T`$, is Hermitian and invertible. Write $`G=U(J_T)`$ for the group of invertible matrices $`u`$ satisfying $`u^*J_Tu=J_T`$, where $`u^*`$ is the conjugate transpose.

Fix $`m\in\mathbb N`$, a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$ with measures $`\theta`$ and $`\mu_H`$, a floor index $`j\in\mathbb N`$, a function $`k\colon G\times G\to\mathbb C`$, and a position $`x\in G`$. Put $`n=\varrho+1`$. For $`\ell\in\mathbb N`$, write $`\theta_\ell`$ for the [floor measure](grh_floor_measure.md) of $`F`$ at $`\ell`$. These measures on $`G`$ are given by

```math
\theta_\ell=\begin{cases}
\omega_\ell * \eta_\ell,&\ell<\varrho,\\
\theta,&\ell=\varrho,\\
\mu_H,&\ell=n,\\
\delta_1,&\ell>n,
\end{cases}
```

where $`\omega_\ell`$ is the [Weyl law](grh_weyl_law.md), $`\eta_\ell`$ is the [Heisenberg measure](grh_heisenberg_measure.md), $`*`$ is group convolution in the displayed order, and $`\delta_1`$ is the Dirac measure at the group identity. Define the [descending convolution](grh_desc_conv.md) $`D(a,r)`$ for $`a,r\in\mathbb N`$ by

```math
D(a,0)=\delta_1,\qquad D(a,r+1)=D(a+1,r)*\theta_a.
```

Thus $`D(0,j)=\theta_{j-1}*\cdots*\theta_0`$ uses the floors $`j-1,\ldots,0`$ in descending order when $`j>0`$, and is $`\delta_1`$ when $`j=0`$.

With $`F,k,x`$ fixed, write $`\mathsf b_i(g)`$, for $`i\in\mathbb N`$ and $`g\in G`$, for the [weighted square sum](grh_weighted_square_sum.md). Its defining recursion is

```math
\mathsf b_i(g)=\begin{cases}
\displaystyle\int_G^{\!-}\bigl(\mathsf A_i(\sigma g)+\mathsf b_{i+1}(\sigma g)\bigr)\,d\theta_i(\sigma),&i< n,\\
0,&i\ge n,
\end{cases}
```

where the [weighted square](grh_weighted_square.md) is

```math
\mathsf A_i(h)=\wp_i(h,hx)\,\bigl|(\mathrm{av}_{\ge i+1}k)(h,hx)\bigr|^2,
```

with $`\wp_i`$ the [floor weight](grh_floor_weight.md) and $`\mathrm{av}_{\ge i+1}k`$ the [averaged kernel](grh_upper_pairing.md). We write $`\mathsf Z_j(k;x)`$ for the self-norm, the extended nonnegative real number

```math
\mathsf Z_j(k;x)=\int_G^{\!-} \mathsf b_j(g)\,dD(0,j)(g).
```

All integrals marked $`\int^{\!-}`$ are nonnegative lower Lebesgue integrals, defined using the supremum of the integrals of nonnegative measurable simple functions bounded above by the integrand. The definition takes arbitrary $`j`$, $`k`$, and $`x`$ in the stated domains, and the value may be $`+\infty`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L276-L276)

```lean
/-- The integral 𝖹_j(x) = ∫ 𝖻_j dθ_{[0,j−1]} of `Level.weightedSquareSum` at the position x, where
θ_{[0,j−1]} = θ_{j−1} ∗ ⋯ ∗ θ₀. -/
def selfNorm := ∫⁻ g, F.weightedSquareSum k x j g ∂descConv F.floorMeasure 0 j
```
