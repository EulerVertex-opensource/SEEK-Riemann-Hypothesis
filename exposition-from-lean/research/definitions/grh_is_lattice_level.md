---
type: definition
title: "Lattice level at an integral place"
status: draft
depends_on: [grh_integral_place_int_units, grh_integral_place_r, grh_bessel_index, grh_bessel_frame, grh_shape_top, grh_semilocal_field, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IntegralPlace.IsLatticeLevel"
  module: "New.Filling.StandardLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StandardLevel.lean"
  lines: "75-82"
  statement_hash: "a8f0da6e4601"
  proof_hash: "e2034c09af14"
uses_definitions: []
---

## Statement

Let $`A`$ be a [semilocal field](grh_semilocal_field.md), with involution $`a\mapsto\bar a`$ and an integral place structure $`P`$. Write $`R`$ for its [compact open ring of integers](grh_integral_place_r.md) and $`\mathrm{vol}_A`$ for the additive Haar measure on $`A`$, normalized by $`\mathrm{vol}_A(R)=1`$. Let $`\iota`$ be a finite index set, let $`m\in\mathbb N`$, and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Set $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$, where $`z`$ denotes the distinguished extra index in the middle block. Take $`T\in\mathrm{Mat}_{M\times M}(A)`$ and assume that its [split Gram matrix](grh_split_gram.md) $`J=J_T`$ on $`I`$ is Hermitian and invertible. The middle block of $`J`$ is $`T`$, the two outer blocks are paired by identity matrices, and all other blocks are zero. Write $`X^*`$ for conjugate transpose and let $`G=\{a\in\mathrm{GL}_I(A)\mid a^*Ja=J\}`$. Let $`\mathsf U`$ be the Bessel unipotent subgroup of $`G`$, consisting of block upper triangular matrices with identity diagonal blocks for the index levels $`i`$, $`\varrho`$, and $`2\varrho-i`$ on the first, middle, and last blocks, respectively, with $`0\le i<\varrho`$.

Fix a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m)`$. Write $`B`$ for its basis matrix, $`g\in A^\times`$ for its unit, $`\theta`$ and $`\mu_H`$ for its two measures on $`G`$, $`B_{\mathrm{box}}`$ for its box, $`\mathcal B\subseteq A^I`$ for its ball, and $`C_{\mathrm{pos}}`$ for its set of positions. For $`a\in A^\times`$, let $`\Gamma_J(a)`$ be the principal congruence subgroup
```math
\Gamma_J(a)=\{k\in G\cap\mathrm{GL}_I(R)\mid a^{-1}(k-1)\text{ has all entries in }R\}.
```
Here $`\mathrm{GL}_I(R)`$ is viewed inside $`\mathrm{GL}_I(A)`$, so both a matrix in this subgroup and its inverse have entries in $`R`$. In particular, $`\Gamma_J(1)=G\cap\mathrm{GL}_I(R)`$, and $`\Gamma_J(g)`$ is the level's congruence subgroup $`K_F(g)`$. Let $`R^\times`$ denote the [units](grh_integral_place_int_units.md) of $`R`$ as a subset of $`A`$, and let $`e_z`$ be the coordinate vector with value $`1`$ at $`z`$ and $`0`$ at every other index.

We say that $`F`$ is a lattice level (at $`P`$) if the following three conditions hold.

- Integrality: $`J`$ is Hermitian unimodular over $`R`$, meaning $`J^*=J`$ and $`J\in\mathrm{GL}_I(R)`$. Also, $`B`$ has entries in $`R`$, and the underlying scalar of $`g`$ lies in $`R`$ and satisfies $`\bar g=g`$.
- Box, ball and positions: all of the following equalities and the measure bound hold, with $`R^I=\{v\in A^I\mid v_i\in R\text{ for every }i\in I\}`$:

  $`\displaystyle \mathrm{vol}_A(R^\times)\le\theta(B_{\mathrm{box}}),\qquad B_{\mathrm{box}}=\Gamma_J(1),\qquad \mu_H(B_{\mathrm{box}})=1,\qquad \mathcal B=R^I,`$

  $`\displaystyle C_{\mathrm{pos}}=\{y^{-1}uy\mid y\in G,\ u\in\mathsf U\}\,\Gamma_J(g)=\{y^{-1}uyk\mid y\in G,\ u\in\mathsf U,\ k\in\Gamma_J(g)\}.`$

- Isotropic vector: there is a vector $`v\in A^I`$ such that

  $`\displaystyle v^*J=e_z^{\mathsf T}\qquad\text{and}\qquad v_z=0.`$

  Thus the functional $`w\mapsto v^*Jw`$ is the $`z`$-coordinate functional, and $`v^*Jv=v_z=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StandardLevel.lean#L75-L82)

```lean
/-- F is the level of the lattice R^r: unimodular form, integral basis and g, box K, ball R^r,
positions y⁻¹uy·K(g) with u in 𝖴, μH(K) = 1, θ(K) ≥ vol R^×, and an isotropic u with h(u, ·)
the z-coordinate. -/
structure IntegralPlace.IsLatticeLevel where
  integral_data : IsUnimodular R T.splitGram ∧ IsIntMatrix R F.basisMatrix ∧ F.g.1 ∈ R ∧
    star F.g.1 = F.g
  box_eq : volume P.intUnits ≤ F.θ F.boxSet ∧ F.boxSet = unitaryLevel R 1 T.splitGram ∧
    F.measureH F.boxSet = 1 ∧ F.𝔅 = intVectors P.R 𝔰.BesselIndex ∧ F.positions =
    {y⁻¹ * u * y | (y) (u ∈ T.besselU)} * F.congGroup
  exists_isotropic : ∃ u, star u ᵥ* T.splitGram = Pi.single (𝔰.besselFrame 𝔰.top) 1 ∧
    u (𝔰.besselFrame 𝔰.top) = 0
```
