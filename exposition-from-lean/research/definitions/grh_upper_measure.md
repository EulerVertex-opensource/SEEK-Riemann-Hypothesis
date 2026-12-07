---
type: definition
title: "Descending convolution of the floor measures of a level"
status: draft
depends_on: [grh_desc_conv, grh_floor_measure, grh_place_2, grh_level_2, grh_hyperbolic_basis, grh_bessel_u, grh_weyl_law, grh_floor_weyl, grh_heisenberg_measure, grh_heisenberg_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.upperMeasure"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "61-61"
  statement_hash: "ecf1d4b85062"
  proof_hash: "78fa1e2b25b9"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$. Let $`T`$ be a matrix over $`A`$ indexed by $`M\times M`$. Form its split Gram matrix $`J_T`$ on $`I`$ by taking $`T`$ as the middle block, pairing the two outer blocks by identity matrices, and setting the remaining blocks to zero. Assume $`J_T^*=J_T`$ and that $`J_T`$ is invertible, where $`*`$ denotes conjugate transpose. Write $`G=U(J_T)=\{x\in\mathrm{GL}_I(A):x^*J_Tx=J_T\}`$.

Fix $`m\in\mathbb N`$ and a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$. Its underlying [hyperbolic basis](grh_hyperbolic_basis.md) consists of a basis matrix $`B_F`$ for the middle space, with columns indexed by $`m+1`$ hyperbolic pairs and the orthonormal part indexed by $`\iota`$. It is required that $`B_F^*TB_F`$ is the Gram matrix of one hyperbolic plane summed with the hyperbolic Gram matrix for $`m`$ planes and middle identity, that $`|\kappa|+1=|\iota|+2m+2`$, and that $`\mathrm{mod}_A(\det T)=1`$.

The other data of $`F`$ are measures $`\theta`$ and $`\mu_H`$ on $`G`$, a unit $`g\in A^\times`$, a set $`\mathcal B\subseteq A^I`$, and sets $`B_{\mathrm{box}},C_{\mathrm{pos}}\subseteq G`$ (the box and the positions). Both measures are s-finite, and $`\mu_H`$ is nonzero. The measure $`\theta`$ is almost everywhere in the subgroup $`H_\varrho`$ fixing the basis vectors of floor below $`\varrho`$, and its pushforward by the top orbit map $`x\mapsto x^{-1}z`$ is the floor quadric measure $`\mathsf q_\varrho`$ of the hyperbolic basis at the top index $`\varrho\in\{0,\ldots,\varrho\}`$, as described in the [level](grh_level_2.md) definition. Write $`\mathsf H=H_{\varrho+1}`$ for the Bessel middle subgroup and $`\mathsf U`$ for the [block unitriangular subgroup](grh_bessel_u.md). The measure $`\mu_H`$ is almost everywhere in $`\mathsf H`$, satisfies $`\mu_H*\delta_s=\mu_H`$ for every $`s\in\mathsf H`$, and satisfies $`\mu_H(\{h\in G:\exists u\in\mathsf U,\ u(hx)\in B_{\mathrm{box}}\})\le 1`$ for every $`x\in G`$. The unit satisfies $`\overline g=g`$. The set $`\mathcal B`$ is open, contains zero, and has compact closure. The set $`B_{\mathrm{box}}`$ is compact and $`C_{\mathrm{pos}}`$ is measurable.

For $`j\in\mathbb N`$, let $`\theta_j`$ be the [floor measure](grh_floor_measure.md) of $`F`$, the measure on $`G`$ given by

```math
\theta_j=\begin{cases}
\omega_j*\eta_j, & j<\varrho,\\
\theta, & j=\varrho,\\
\mu_H, & j=\varrho+1,\\
\delta_{1_G}, & j>\varrho+1.
\end{cases}
```

Here $`*`$ between measures is convolution, the pushforward of their product measure by group multiplication, and $`\delta_s`$ is the Dirac measure at $`s`$. In the first branch, the [Weyl law](grh_weyl_law.md) $`\omega_j`$ is the pushforward of $`\mathrm{mod}_A(c)^{|\kappa|+1+2(\varrho-j-1)}\,dc`$ by $`c\mapsto s_j(c)^{-1}`$, where $`s_j(c)`$ is the [Weyl element at floor](grh_floor_weyl.md) $`j`$ and $`dc`$ is the given volume measure on $`A`$. The [Heisenberg measure](grh_heisenberg_measure.md) $`\eta_j`$ is the pushforward of the product of volume on $`V_{j+1}`$ and $`\mathrm{vol}_{A^-}`$ on the skew-adjoint elements of $`A`$, by the [Heisenberg element map](grh_heisenberg_elem.md) $`(v,\beta)\mapsto\nu_j(v,\beta)`$ at floor $`j`$.

For $`a,i\in\mathbb N`$, define the [descending convolution](grh_desc_conv.md) by $`D(a,0)=\delta_{1_G}`$ and $`D(a,i+1)=D(a+1,i)*\theta_a`$. For every $`l\in\mathbb N`$, we write $`\theta_{\ge l}`$ for the upper measure, the measure on $`G`$ defined by

```math
\theta_{\ge l}=D\bigl(l,\max\{\varrho+2-l,0\}\bigr).
```

For $`l\le\varrho+1`$, this convolves the floor measures from $`\varrho+1`$ down to $`l`$, in that order, using the displayed recursion, so $`\theta_{\ge l}=\theta_{\varrho+1}*\cdots*\theta_l`$. For $`l>\varrho+1`$, it is the Dirac measure at $`1_G`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L61-L61)

```lean
/-- The convolution θ_{[l,ϱ+1]} = θ_{ϱ+1} ∗ ⋯ ∗ θ_l of the measures of the floors from l
upwards; the unit mass at 1 if l > ϱ + 1. -/
@[simp] abbrev upperMeasure l := descConv F.floorMeasure l (𝔰.ϱ + 2 - l)
```
