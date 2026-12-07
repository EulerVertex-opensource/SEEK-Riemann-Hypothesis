---
type: definition
title: "The floor-zero integral of a conjugated phase"
status: draft
depends_on: [grh_integral_place_phase, grh_group_measure, grh_semilocal_field, grh_integral_place, grh_split_gram, grh_level_2, grh_bessel_u, grh_fi_level, grh_stack_measure, grh_heisenberg_measure, grh_floor_measure, grh_hyperbolic_basis, grh_shape_top, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.floorZeroForm"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "78-79"
  statement_hash: "527b084148e1"
  proof_hash: "9c0c21b75078"
uses_definitions: []
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$. Let $`A`$ be a [semilocal field](grh_semilocal_field.md) and a ring with involution $`x\mapsto x^\star`$, with an [integral place structure](grh_integral_place.md) $`P`$, and let $`\iota`$ be finite. Let $`m\in\mathbb N`$ and let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`J=J_T`$ for the [split Gram matrix](grh_split_gram.md) on $`I=\{0,\ldots,\rho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\rho-1\}`$, with middle block $`T`$ and identity blocks pairing the two copies of $`\{0,\ldots,\rho-1\}`$. Assume $`J`$ is Hermitian and invertible. Set $`G=\{x\in\mathrm{GL}_I(A):x^*Jx=J\}`$, where $`x^*`$ is the conjugate transpose.

Given a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m+1)`$ and any subgroup $`Z\le G`$, let $`g\in A^\times`$ be the unit of $`F`$ and let $`\mathsf M`$ be the [group measure](grh_group_measure.md) of $`F`$. We write $`\mathcal Q^0_F(Z)`$ for the extended nonnegative real number

```math
\mathcal Q^0_F(Z)=\int_G^-\left\|\int_G \chi_g(yxy^{-1})\,d(\mathsf M\!\restriction_Z)(y)\right\|_e^2\,d\mathsf M(x)\in[0,+\infty].
```

For each Borel set $`B\subseteq G`$, define the restricted measure on $`G`$ by
```math
(\mathsf M\!\restriction_Z)(B)=\mathsf M^*(B\cap Z),
```
where $`\mathsf M^*`$ is the outer measure induced by $`\mathsf M`$. The Carathéodory measurability of Borel sets for $`\mathsf M^*`$ gives countable additivity on Borel sets for any $`Z`$. For Borel $`Z`$, this is the usual restriction. The inner integral is the complex Bochner integral. If at a given $`x`$ the integrand is nonintegrable against $`\mathsf M\!\restriction_Z`$, the inner integral is zero by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The symbol $`\|\cdot\|_e`$ is the complex absolute value viewed as an extended nonnegative real, and the outer integral is the lower Lebesgue integral. The definition applies to arbitrary subgroups $`Z`$ and allows the value $`+\infty`$.

For the [Bessel phase](grh_integral_place_phase.md) $`\chi_g:G\to\mathbb C`$, let $`R`$ be the compact open ring of integers of $`P`$ and $`\psi`$ its unitary additive character. Let $`\mathsf U`$ be the [block unitriangular subgroup](grh_bessel_u.md) of $`G`$, block upper triangular for the [levels of the indices](grh_fi_level.md) with identity diagonal blocks. Let $`\Gamma_J(g)`$ consist of the $`k\in G`$ whose matrices lie in $`\mathrm{GL}_I(R)`$ and for which every entry of $`g^{-1}(k-I_I)`$ lies in $`R`$, where $`I_I`$ is the identity matrix. Write $`f_1,\ldots,f_{\rho+1}`$ for the frame $`e_1,\ldots,e_\rho,z`$ and put $`\sigma(u)=\sum_{j=1}^{\rho}u_{f_j,f_{j+1}}`$, with the empty sum equal to zero. For $`w\in G`$, if there exists $`u\in\mathsf U`$ with $`u^{-1}w\in\Gamma_J(g)`$, then $`\chi_g(w)=\psi(g^{-1}\sigma(u))`$ for the chosen witness $`u`$ fixed in the definition of the phase. If there is no such witness, then $`\chi_g(w)=0`$.

The measure $`\mathsf M`$ is the [stack measure](grh_stack_measure.md) $`\mathsf m_{0,\rho+2}`$. It convolves the factors $`\eta_a*\theta_a`$ of the [Heisenberg measure](grh_heisenberg_measure.md) $`\eta_a`$ and the [floor measure](grh_floor_measure.md) $`\theta_a`$ in descending order from $`a=\rho+1`$ to $`a=0`$, using measure convolution on $`G`$.

The level $`F`$ extends a [hyperbolic basis](grh_hyperbolic_basis.md) in $`\mathrm{Hyp}(\iota,T,m+1)`$. Its inherited data are a basis matrix for $`m+2`$ hyperbolic pairs and an orthonormal part indexed by $`\iota`$, the Gram-matrix identity for that basis, the dimension equality $`|\kappa|+1=|\iota|+2(m+1)+2`$, and $`\mathrm{mod}_A(\det T)=1`$. The level also carries s-finite measures $`\theta`$ and $`\mu_H`$ on $`G`$, with $`\mu_H\ne0`$, the unit $`g`$ fixed by the involution, an open set $`\mathcal B\subseteq A^I`$ containing zero and having compact closure, a compact box $`B_{\mathrm{box}}\subseteq G`$, and a measurable set of positions $`C_{\mathrm{pos}}\subseteq G`$. The measure $`\theta`$ is concentrated almost everywhere on the subgroup $`H_\rho`$ fixing the basis below the floor $`\rho`$, and its pushforward by $`x\mapsto x^{-1}z`$ is the inherited floor quadric measure $`\mathsf q_\rho`$ at the [top index](grh_shape_top.md) $`\rho`$ of $`\mathfrak s`$. The measure $`\mu_H`$ is concentrated almost everywhere on the Bessel middle subgroup $`\mathsf H`$, satisfies $`\mu_H*\delta_s=\mu_H`$ for every $`s\in\mathsf H`$, and satisfies $`\mu_H(\{h\in G:\exists u\in\mathsf U,\ u(ht)\in B_{\mathrm{box}}\})\le1`$ for every $`t\in G`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/TopFloor.lean#L78-L79)

```lean
/-- The number ϰ(Z) = ∫|∫_Z χ_g(yxy⁻¹)dy|²dx, both integrals for the measure `Level.groupMeasure`,
with χ_g = `IntegralPlace.phase`. -/
def Level.floorZeroForm (Z : Subgroup T.G) := ∫⁻ x, ‖∫ y in Z,
  phase F.g (y * x * y⁻¹) ∂F.groupMeasure‖ₑ ^ 2 ∂F.groupMeasure
```
