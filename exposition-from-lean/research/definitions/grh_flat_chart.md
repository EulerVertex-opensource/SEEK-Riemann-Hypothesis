---
type: definition
title: "Flat chart for a hyperbolic plane with a complementary matrix"
status: draft
depends_on: [grh_place_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place.flatChart"
  module: "Lib.General.Measure.Place"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/Place.lean"
  lines: "118-119"
  statement_hash: "fb2f7eef95e5"
  proof_hash: "2b47250483e3"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$, equipped with a topology, a measure space structure, and a [place structure](grh_place_2.md). Write $`\tau\in A`$ and $`\delta\in A^\times`$ for the distinguished elements of this structure, which satisfy $`\tau+\bar\tau=1`$ and $`\bar\delta=-\delta`$. Put $`A^- = \{x\in A\mid \bar x=-x\}`$. Let $`\iota`$ be a finite index set, let $`T\in A^{\iota\times\iota}`$, and let $`b\in A^-`$. Set $`\Gamma=\delta^{-1}b`$, using the inverse of the unit $`\delta`$ in $`A`$.

We write $`\varphi_{T,b}`$ for the flat chart, which maps $`((t,w),a)\in (A\times A^\iota)\times A^-`$ to an $`A`$-valued function on $`\{0,1\}\sqcup\iota`$. Writing $`0,1`$ for the two indices of the first summand and $`i\in\iota`$ for the indices of the second, its coordinates are

```math
\begin{aligned}
\varphi_{T,b}((t,w),a)(0)
  &= (\bar t)^{-1}_{\mathrm r}\,\tau
     \left(\Gamma-\sum_{i\in\iota}\bar w_i\sum_{j\in\iota}T_{ij}w_j\right)+ta,\\
\varphi_{T,b}((t,w),a)(1)
  &= t,\\
\varphi_{T,b}((t,w),a)(i)
  &= w_i \qquad (i\in\iota).
\end{aligned}
```

Here $`x^{-1}_{\mathrm r}`$ is the ring inverse extended by zero: it equals the ordinary inverse when $`x`$ is a unit and equals $`0`$ otherwise. The formula applies to every $`t\in A`$, including nonunits, for which the first coordinate reduces to $`ta`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/Place.lean#L118-L119)

```lean
/-- Flat chart of the quadric h(v, v) = Γ := δ⁻¹b in a hyperbolic plane e, e' plus T: (t, w,
a) ↦ (t̄⁻¹τ(Γ − h(w, w)) + ta)e + te' + w, a skew. -/
noncomputable def flatChart : (A × (ι → A)) × skewAdjoint A → Fin 2 ⊕ ι → A
  | ((t, w), a) => ![(star t)⁻¹ʳ * τ * (skewUnit⁻¹.1 * b - star w ⬝ᵥ T *ᵥ w) + t * a, t] ⊕ᵥ w
```
