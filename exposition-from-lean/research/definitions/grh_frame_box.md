---
type: definition
title: "Frame box defined by Euclidean norm bounds"
status: draft
depends_on: [grh_frame_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameBox"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "36-36"
  statement_hash: "47be7dd4e061"
  proof_hash: "19b19f6d687e"
---

## Statement

Let $`\mathfrak s`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`B=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ for the whole-space basis index set. The group $`G_1`$ is the complex unitary group of the Hermitian form with $`\varrho`$ hyperbolic planes, the identity Gram matrix on the $`\kappa`$-summand, and Gram entry $`-1`$ at $`z`$. For $`a\in\{0,\ldots,\varrho\}`$, let $`f_a`$ be the $`a`$-th coordinate basis vector from the first summand when $`a<\varrho`$, and the coordinate basis vector at $`z`$ when $`a=\varrho`$. For every $`\rho\in\mathbb R`$, the frame box $`\mathrm{Box}(\rho)`$ is
```math
\mathrm{Box}(\rho)=\left\{y\in G_1:\ \forall a\in\{0,\ldots,\varrho\},\ \left(\sum_{j\in B}\bigl|(y^{-1}f_a)_j\bigr|^2\right)^{1/2}\le\rho\right\}.
```
Here $`y^{-1}f_a`$ is the $`a`$-th [frame vector under the inverse action](grh_frame_vector.md), the column of the inverse matrix indexed by $`f_a`$, and the displayed norm is the standard Euclidean norm on $`\mathbb C^B`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L36-L36)

```lean
/-- For real ρ, the set of y in G₁ such that every vector y⁻¹f_a has Euclidean norm at most ρ. -/
def frameBox ρ := {y : 𝔰.G₁ | ∀ a, ‖frameVector y a‖ ≤ ρ}
```
