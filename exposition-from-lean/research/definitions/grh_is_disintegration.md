---
type: definition
title: "Disintegration of a Measure Along a Quadratic Map"
status: draft
depends_on: [grh_place_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place.IsDisintegration"
  module: "Lib.General.Measure.Place"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/Place.lean"
  lines: "127-131"
  statement_hash: "d05e1e8d86db"
  proof_hash: "a14dc2924c88"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto a^*`$, a topology, a measure space structure, and a fixed [place structure](grh_place_2.md). Write $`A^-=\{b\in A:b^*=-b\}`$ for the set of skew-adjoint elements, $`\delta\in A^\times`$ for the skew unit of the place, and $`\mathrm{vol}_{A^-}`$ for its measure on $`A^-`$. Let $`\iota`$ be a finite index set, put $`X=A^\iota`$ with its product topology and measurable structure, and fix a measure $`\mu`$ on $`X`$, a matrix $`J\in A^{\iota\times\iota}`$, and a family of measures $`(\ell_b)_{b\in A^-}`$ on $`X`$. Define

```math
q_J(x)=\sum_{i\in\iota}x_i^*\left(\sum_{j\in\iota}J_{ij}x_j\right).
```

We say that $`\ell`$ is a disintegration of $`\mu`$ along $`q_J`$ if the following two conditions hold.

1. For every continuous, compactly supported function $`f:X\to\mathbb R_{\ge 0}`$, the map

   $`\displaystyle b\longmapsto\int_X f(x)\,d\ell_b(x)`$

   is continuous on $`A^-`$ with values in $`[0,+\infty]`$, and the integral is strictly less than $`+\infty`$ for every $`b\in A^-`$.

2. For every measurable function $`f:A\times X\to[0,+\infty]`$,

```math
\int_X f\bigl(q_J(x),x\bigr)\,d\mu(x)
=
\int_{A^-}\left(\int_X f\bigl(\delta^{-1}b,x\bigr)\,d\ell_b(x)\right)\,d\mathrm{vol}_{A^-}(b).
```

All integrals are extended nonnegative Lebesgue integrals. In the first condition, $`f`$ is viewed as a $`[0,+\infty]`$-valued function before integration. In the second, $`\delta^{-1}b`$ is the product in $`A`$ of the inverse of $`\delta`$ and $`b`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/Place.lean#L127-L131)

```lean
/-- The measures l_β (β skew) disintegrate μ along h(x, x) = x*Jx: finite on compact sets,
weakly continuous in β, ∫ f(h(x, x), x) dμ = ∬ f(δ⁻¹β, x) dl_β dν(β) for measurable f ≥ 0. -/
structure IsDisintegration J (l : skewAdjoint A → Measure (ι → A)) where
  continuousOn_lintegral {f : _ → NNReal} : Continuous f → HasCompactSupport f →
    Continuous (∫⁻ x, f x ∂l ·) ∧ ∀ b, ∫⁻ x, f x ∂l b < ∞
  lintegral_eq f : Measurable f → ∫⁻ x, f (star x ⬝ᵥ J *ᵥ x, x) ∂μ = ∫⁻ b, ∫⁻ x,
    f (skewUnit⁻¹.1 * b, x) ∂l b ∂skewMeasure
```
