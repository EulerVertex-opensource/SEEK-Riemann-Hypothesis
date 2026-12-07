---
type: definition
title: "Uniform bound on the floor mass over near translates"
status: draft
depends_on: [grh_is_near, grh_floor_measure, grh_place_2, grh_split_gram, grh_level_2, grh_weyl_law, grh_heisenberg_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.FloorMassLe"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "238-239"
  statement_hash: "11998cd433cc"
  proof_hash: "7eda6a44e6bb"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Fix a finite index set $`\iota`$, a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, a matrix $`T`$ over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$, and $`m\in\mathbb N`$. Assume the [split Gram matrix](grh_split_gram.md) $`J_T`$ is Hermitian and invertible, and write $`G=U(J_T)`$ for its unitary group. Fix a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, $`j\in\mathbb N`$, $`K\in[0,\infty]`$, and an arbitrary function $`c\colon G\to[0,\infty]`$.

Write $`B_{\mathrm{box}}`$ for the box of $`F`$ and $`Q_l`$, for each $`l\in\mathbb N`$, for the subgroup of $`G`$ given by the identity-entry conditions in the definition of nearness. For $`l>\varrho+1`$, these conditions require block upper triangularity with identity diagonal blocks in the basis levels. An element $`h\in G`$ is [near](grh_is_near.md) at $`l`$ when $`Q_lh\cap B_{\mathrm{box}}\ne\varnothing`$. Write $`\theta_j`$ for the [floor measure](grh_floor_measure.md) of $`F`$ at $`j`$. For $`j<\varrho`$, this is the convolution of the [Weyl law](grh_weyl_law.md) $`\omega_j`$ with the [Heisenberg measure](grh_heisenberg_measure.md) $`\eta_j`$, in that order. At $`j=\varrho`$ it is the measure $`\theta`$ of $`F`$, at $`j=\varrho+1`$ it is the measure $`\mu_H`$ of $`F`$, and at larger indices it is the Dirac measure at the identity of $`G`$.

We say that $`c`$ has floor-$`j`$ mass at most $`K`$ (over near translates) if, for every $`g\in G`$,

```math
\int_{\{\sigma\in G:\,Q_{j+1}(\sigma g)\cap B_{\mathrm{box}}\ne\varnothing\}}^{-}
 c(\sigma g)\,d\theta_j(\sigma)\le K.
```

For any set $`E\subseteq G`$, the restriction of $`\theta_j`$ to $`E`$ is the measure that assigns $`\theta_j^*(B\cap E)`$ to each measurable $`B\subseteq G`$, where $`\theta_j^*`$ is the outer measure induced by $`\theta_j`$. The set integral is the lower Lebesgue integral of $`\sigma\mapsto c(\sigma g)`$ against this restricted measure for the displayed set $`E`$. In the stated level and place setting, the [near set](../assets/grh_measurable_set_is_near.md) at $`j+1`$ is measurable. Its preimage under the measurable right translation by $`g`$ is the displayed set, so this restriction agrees with ordinary measurable-set restriction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L238-L239)

```lean
/-- For every g, the integral of c(σg) against θ_j, over the σ with σg near at j+1, is at most
K. -/
def FloorMassLe (c : _ → _) := ∀ g, ∫⁻ σ in {σ | F.IsNear (j + 1) (σ * g)},
  c (σ * g) ∂F.floorMeasure j ≤ K
```
