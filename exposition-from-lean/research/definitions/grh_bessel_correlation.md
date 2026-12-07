---
type: definition
title: "Bessel correlation"
status: draft
depends_on: [grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselCorrelation"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "49-50"
  statement_hash: "abf78effc31b"
  proof_hash: "a5e990000678"
---

## Statement

Let $`G`$ be a group equipped with a measurable structure, and let $`I`$ be an arbitrary index set. Write $`\mathbb C^I`$ for the space of all functions from $`I`$ to $`\mathbb C`$. When $`I`$ is finite, the coordinate spaces $`\mathbb C^I`$ and $`\mathbb C^{I\times I}`$ carry their usual Hermitian inner products. Given a measure $`\mu`$ on $`G`$, a function $`W\colon G\to\mathbb C^I`$, and an element $`\gamma\in G`$, the Bessel correlation, denoted $`\mathcal C_\mu(W,\gamma)`$, is the element of $`\mathbb C^{I\times I}`$ with coordinates

```math
[\mathcal C_\mu(W,\gamma)]_{(i,j)}=\int_G W_i(y)\,\overline{W_j(\gamma^{-1}y)}\,d\mu(y)\qquad ((i,j)\in I\times I).
```

Here $`W_i(y)`$ is the $`i`$th coordinate of $`W(y)`$, and the bar denotes complex conjugation. The definition applies to every $`W`$, with any coordinate integral whose integrand is not integrable defined to be zero by item 16 of the [total-function conventions](grh_formalization_conventions.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L49-L50)

```lean
/-- The tensor J(γ) = ∫ W(y) ⊗ W(γ⁻¹y)^* dμ(y), with coordinates ∫ W_i(y) conj(W_j(γ⁻¹y)) dμ(y),
for a vector-valued function W on a group G. -/
def besselCorrelation {G I} [Group G] [MeasurableSpace G] (μ : Measure G) (W : G → EuclideanSpace ℂ
  I) (γ : G) : EuclideanSpace ℂ (I × I) := .toLp 2 fun x ↦ ∫ y, W y x.1 * conj (W (γ⁻¹ * y) x.2) ∂μ
```
