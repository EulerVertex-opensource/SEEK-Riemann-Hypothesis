---
type: definition
title: "Level data for a Hermitian form"
status: draft
depends_on: [grh_hyperbolic_basis, grh_bessel_index, grh_orbit_point, grh_shape_top, grh_place_2, grh_bessel_u, grh_floor_basis, grh_quadric_measure, grh_floor_pairs, grh_flat_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "25-35"
  statement_hash: "0b772fc77da2"
  proof_hash: "b4533680d4a5"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure space structure, and a fixed [place structure](grh_place_2.md) $`P`$ for these choices, with modulus $`\mathrm{mod}_A`$, skew unit $`\delta`$, and Haar measure $`\mathrm{vol}_{A^-}`$ on the skew-adjoint elements $`A^-`$. Let $`\iota`$ be a finite index set, let $`m\in\mathbb N`$, and fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$ with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$. Put $`K=\kappa\sqcup\{z\}`$ and $`I=[\varrho]\sqcup K\sqcup[\varrho]`$, the [Bessel index set](grh_bessel_index.md), where $`[r]=\{0,\ldots,r-1\}`$. Let $`T`$ be a $`K\times K`$ matrix over $`A`$ whose split Gram matrix $`J_T=J_{[\varrho],T}`$, a hyperbolic Gram matrix, is Hermitian and invertible. Thus $`J_T`$ has middle block $`T`$ and pairs the two outer blocks by identity matrices. Write $`G=\{x\in\mathrm{GL}_I(A):x^*J_Tx=J_T\}`$, where $`*`$ on matrices denotes conjugate transpose.

Write $`e_1,\ldots,e_\varrho`$ and $`e_1^*,\ldots,e_\varrho^*`$ for the coordinate vectors of the two outer blocks, and write $`z`$ also for its coordinate vector. Let $`H_\varrho`$ be the subgroup of $`G`$ fixing all the $`e_j,e_j^*`$, and let $`H_{\varrho+1}=\mathsf H`$ be the Bessel middle subgroup fixing those vectors and $`z`$. Let $`\mathsf U`$ be the [subgroup](grh_bessel_u.md) of $`G`$ that is block upper triangular with identity diagonal blocks for the ordered index levels given by $`i`$ on the first block, $`\varrho`$ on $`K`$, and $`2\varrho-i`$ on the last block, using zero-based indices $`i`$ on the outer blocks.

We write $`\mathcal L(\iota,T,m)`$ for the set of levels for $`(\iota,T,m)`$. A level $`F\in\mathcal L(\iota,T,m)`$ consists of the following data, and the following properties are required.

- An underlying [hyperbolic basis](grh_hyperbolic_basis.md) $`F\in\mathrm{Hyp}(\iota,T,m)`$ with matrix $`B_F`$ over $`A`$, with row set $`K`$ and column set $`[2]\sqcup([m]\sqcup\iota\sqcup[m])`$. It is required that

  $`\displaystyle B_F^*TB_F=\begin{pmatrix}0&1\\1&0\end{pmatrix}\oplus J_{[m],I_\iota},\qquad |\kappa|+1=|\iota|+2m+2,\qquad \mathrm{mod}_A(\det T)=1.`$

  Here $`I_\iota`$ is the identity matrix, and the second Gram block pairs the two $`[m]`$ blocks by identity matrices and has middle block $`I_\iota`$.
- Measures $`\theta`$ and $`\mu_H`$ on $`G`$, both s-finite, meaning countable sums of finite measures, with $`\mu_H\ne0`$.
- A unit $`g\in A^\times`$ whose underlying element of $`A`$ is fixed by the involution.
- A set $`\mathcal B\subseteq A^I`$ that is open, contains $`0`$, and has compact closure. A set $`B_{\mathrm{box}}\subseteq G`$ that is compact, and a set $`C_{\mathrm{pos}}\subseteq G`$ that is measurable.
- For $`\theta`$-almost every $`x\in G`$, one has $`x\in H_\varrho`$, and the pushforward of $`\theta`$ by $`x\mapsto x^{-1}z`$ equals the floor quadric measure $`\mathsf q_\varrho`$ of $`F`$ at the [top index](grh_shape_top.md) $`\varrho`$, the last index of the frame $`(e_1,\ldots,e_\varrho,z)`$; this is the [inverse image](grh_orbit_point.md) $`x^{-1}f_\varrho`$ of the last frame vector. The quadric measure $`\mathsf q_\varrho`$ is the pushforward under $`v\mapsto B_{F,\varrho}v`$, where $`B_{F,\varrho}`$ is the [floor basis matrix](grh_floor_basis.md), of the [quadric measure](grh_quadric_measure.md) $`\delta_{T',\beta}`$ with Gram matrix $`T'=J_{\mathcal Q_{\varrho,m},I_\iota}`$ and skew parameter $`\beta=\delta\,(J_T)_{zz}`$. At the top, the [pair index set](grh_floor_pairs.md) $`\mathcal Q_{\varrho,m}`$ consists of the $`m`$ further pairs of $`F`$, with no outer pairs, and the floor basis matrix uses $`F`$ in the middle coordinates of $`A^I`$. The quadric measure $`\delta_{T',\beta}`$ is the pushforward of $`\mathrm{vol}\otimes\mathrm{vol}_{A^-}`$ by the [flat chart](grh_flat_chart.md) $`\varphi_{T',\beta}`$ for the stated Gram matrix and skew parameter, where $`\mathrm{vol}`$ is the product of the given volume measure on $`A`$ and its finite product over the row index set of $`T'`$. All pushforwards are taken with the convention that the pushforward by a map that is not almost everywhere measurable is the zero measure.
- For $`\mu_H`$-almost every $`h\in G`$, one has $`h\in H_{\varrho+1}`$. For every $`s\in H_{\varrho+1}`$, one has $`\mu_H\ast_m\delta_s=\mu_H`$, where $`\ast_m`$ is multiplicative convolution and $`\delta_s`$ is the Dirac measure at $`s`$. For every $`x\in G`$, one has

  $`\displaystyle \mu_H\bigl(\{h\in G:\exists u\in\mathsf U,\ u(hx)\in B_{\mathrm{box}}\}\bigr)\le 1.`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L25-L35)

```lean
/-- A level: a basis of V_ϱ, measures θ on H_ϱ and μH on H_{ϱ+1}, a hermitian unit g, an open
ball 𝔅 in V, a compact box Bx, measurable positions Cm. -/
structure Level extends HyperbolicBasis ι T m where
  (θ measureH : Measure T.G) (g : Aˣ) (𝔅 : Set (𝔰.BesselIndex → A))
  (boxSet positions : Set T.G) [sFinite_theta : SFinite θ] [sFinite_measureH :
    SFinite measureH] [neZero_measureH : NeZero measureH]
  theta_spec : (∀ᵐ x ∂θ, x ∈ GT 𝔰.ϱ) ∧ θ.map (orbitPoint 𝔰.top) =
    toHyperbolicBasis.floorQuadric 𝔰.top
  measureH_spec : (∀ᵐ x ∂measureH, x ∈ besselH) ∧ (∀ s ∈ besselH, measureH ∗ₘ dirac s = measureH) ∧
    ∀ g, measureH {h | ∃ u ∈ besselU, u * (h * g) ∈ boxSet} ≤ 1
  star_g : star g.1 = g
  ball_spec : IsOpen 𝔅 ∧ 0 ∈ 𝔅 ∧ IsCompact (closure 𝔅)
  box_spec : IsCompact boxSet ∧ MeasurableSet positions
```
