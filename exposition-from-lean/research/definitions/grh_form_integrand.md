---
type: definition
title: "Weighted double integral of averaged pairing kernels"
status: draft
depends_on: [grh_form_integrand_one, grh_weyl_ratio, grh_weyl_elem, grh_floor_measure, grh_place_2, grh_split_gram, grh_level_2, grh_weyl_law, grh_heisenberg_measure, grh_upper_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.formIntegrand"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "59-60"
  statement_hash: "10898f926341"
  proof_hash: "e60bd94e663f"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, and $`\mathfrak s`$ a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`j\in\mathbb N`$. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and assume its [split Gram matrix](grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Here $`J_T`$ has middle block $`T`$ and identity blocks pairing the two sets of hyperbolic basis vectors. Write $`G=\{h\in\mathrm{GL}(A):h^*J_Th=J_T\}`$ for the unitary group on this full basis, and fix a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m)`$.

Take $`p,q\colon\mathbb N\to A^\times`$, a finite index set $`I`$, a function $`W\colon G\to\mathbb C^I`$, an element $`x\in G`$, a weight $`\omega\colon G\to\mathbb C`$, and an element $`g\in G`$. Use the Euclidean inner product on $`\mathbb C^I`$, conjugate-linear in its first argument. For $`r=p,q`$, let $`w_r=w_{T,j}(r)`$ be the [Weyl element](grh_weyl_elem.md) of length $`j`$. On each hyperbolic pair with zero-based index $`a<\min(j,\varrho)`$, it sends $`e_a`$ to $`r(a)e_a^*`$ and $`e_a^*`$ to $`(\overline{r(a)})^{-1}e_a`$, where the bar on $`A`$ denotes its involution. It fixes every other basis vector. Set $`d=w_q^{-1}w_p`$, the [ratio of the two Weyl elements](grh_weyl_ratio.md).

Write $`\theta_j`$ for the [floor measure](grh_floor_measure.md) of $`F`$ at floor $`j`$, a measure on $`G`$. For $`j<\varrho`$ it is the convolution of the [Weyl law](grh_weyl_law.md) at floor $`j`$ with the [Heisenberg measure](grh_heisenberg_measure.md) $`\eta_j`$, in that order. At $`j=\varrho`$ it is the measure $`\theta`$ of $`F`$, at $`j=\varrho+1`$ it is the measure $`\mu_H`$ of $`F`$, and for $`j>\varrho+1`$ it is the Dirac measure at the identity. For $`b,u,v\in G`$ and $`\ell\in\mathbb N`$, define the averaged pairing using the [upper measure](grh_upper_measure.md) $`\theta_{\ge\ell}`$ on $`G`$ by

```math
K_{\ell,b}(u,v)=\int_G \big\langle W(hu),W(bhv)\big\rangle\,d\theta_{\ge\ell}(h).
```

We write $`\mathcal Q^\circ_j(x,\omega;g)`$ for the complex number

```math
\mathcal Q^\circ_j(x,\omega;g)=\int_G\left(\int_G \omega(\sigma\tau^{-1})\,K_{j+1,1}(\sigma g,\sigma gx)\,\overline{K_{j+1,d}(\tau w_p^{-1}g,\tau w_p^{-1}gx)}\,d\theta_j(\tau)\right)d\theta_j(\sigma).
```

The second kernel is evaluated at these arguments because $`(\sigma w_p\tau^{-1})^{-1}(\sigma g)=\tau w_p^{-1}g`$. All integrals are Bochner integrals, with the convention that an integral whose integrand is non-integrable for the corresponding measure is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L59-L60)

```lean
/-- The double integral ∬ ω(στ⁻¹) k_{j+1}(σg, σgx) conj(k'_{j+1}(τw_p⁻¹g, τw_p⁻¹gx)) dθ_j(τ)
dθ_j(σ), with k_{j+1}, k'_{j+1} the averages (`Level.upperPairing`) of ⟨Wy, Wy'⟩ and ⟨Wy,
W(w_q⁻¹w_p y')⟩. -/
def Level.formIntegrand (ω : _ → ℂ) g := ∫ σ, ∫ τ, ω (σ * τ⁻¹) * F.formIntegrandOne (j + 1) W x
  (weylRatio j p q) (σ * weylElem j p * τ⁻¹) (σ * g) ∂F.floorMeasure j ∂F.floorMeasure j
```
