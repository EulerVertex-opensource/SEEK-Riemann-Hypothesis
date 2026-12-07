---
type: definition
title: "Place structure on a commutative ring with involution"
status: draft
depends_on: [grh_trace_one_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place"
  module: "Lib.General.Measure.Place"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/Place.lean"
  lines: "21-36"
  statement_hash: "339638fa303e"
  proof_hash: "b4bbd36a44b3"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto x^*`$, a topology, and a measure-space structure with volume measure $`\mu`$. Write $`A^-=\{x\in A:x^*=-x\}`$ for the skew-adjoint elements, with the induced topology and measurable structure. A place structure on $`A`$ requires that the given topology make $`A`$ a locally compact Polish topological ring, that the involution be continuous, that the given measurable structure be the Borel $`\sigma`$-algebra, and that $`\mu`$ be an additive Haar measure on the additive group of $`A`$.

Its data are a [trace-one element](grh_trace_one_2.md) $`\tau\in A`$ with $`\tau+\tau^*=1`$, a unit $`\delta\in A^\times`$ with $`\delta^*=-\delta`$ as elements of $`A`$ (the skew unit), and an additive Haar measure $`\mathrm{vol}_{A^-}`$ on the additive group $`A^-`$. They also include a measurable multiplicative monoid homomorphism $`\mathrm{mod}_A\colon A\to[0,\infty]`$ with $`\mathrm{mod}_A(1)=1`$ (the modulus), a continuous additive character $`\psi\colon A\to\mathbb C`$ with $`\psi(0)=1`$, $`\psi(x+y)=\psi(x)\psi(y)`$ and $`|\psi(x)|=1`$ for all $`x,y\in A`$, and a constant $`c\in[0,\infty]`$.

It is required that the map $`F\colon A^-\times A^-\to A`$ given by $`F(s,t)=\tau\delta^{-1}s+t`$ be measurable and push $`\mathrm{vol}_{A^-}\otimes\mathrm{vol}_{A^-}`$ forward to $`\mu`$, and that for every $`x\in A`$ both $`\mathrm{mod}_A(x^*)=\mathrm{mod}_A(x)`$ and $`\mathrm{mod}_A(-x)=\mathrm{mod}_A(x)`$ hold.

It is also required that, for every finite index set $`I`$ and every matrix $`M\in A^{I\times I}`$ whose determinant is a unit, writing $`\mu_I`$ for the product volume on $`A^I`$, one has

```math
(x\mapsto Mx)_*\mu_I=\mathrm{mod}_A(\det M)^{-1}\,\mu_I.
```

It is required that the element $`t`$ be a unit for $`\mu`$-almost every $`t\in A`$, and that there exist a real-valued function $`g\colon A\to\mathbb R`$ that is locally integrable with respect to $`\mu`$ and satisfies, for every $`u\in A^\times`$ viewed as an element of $`A`$,

```math
\mathrm{mod}_A(u)^{-1}\le \lVert g(u)\rVert_{\mathrm{en}}^2.
```

Finally, it is required that there exist a continuous, $`\mu`$-integrable function $`G\colon A\to\mathbb R`$ with $`G(v)\ge 0`$ for every $`v\in A`$ and $`G(0)=1`$, such that

```math
\int_A \left\lVert \int_A G(v)\,\psi(v^*z)\,d\mu(v) \right\rVert_{\mathrm{en}}\,d\mu(z)\le c.
```

Here $`\lVert\cdot\rVert_{\mathrm{en}}`$ denotes the norm valued in $`[0,\infty]`$. The inner integral is complex-valued, with $`G(v)`$ viewed as a complex scalar, and the outer integral is the extended nonnegative integral. The inverse of $`\delta`$ is its group inverse in $`A^\times`$. Reciprocals of values of $`\mathrm{mod}_A`$ are taken in $`[0,\infty]`$, with $`0^{-1}=\infty`$ and $`\infty^{-1}=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/Place.lean#L21-L36)

```lean
/-- A place: a locally compact Polish commutative ring with involution and Haar measure, with τ
+ τ̄ = 1, a skew unit δ, a Haar measure ν on skew elements, a modulus md, a unitary
character ψ and a Plancherel constant c. -/
class Place extends IsTopologicalRing A, ContinuousStar A, LocallyCompactSpace A, PolishSpace A,
    BorelSpace A, (@volume A _).IsAddHaarMeasure, TraceOne A where
  (skewUnit : Aˣ) (skewMeasure : Measure (skewAdjoint A)) (md : A →* ℝ≥0∞) (ψ : AddChar A ℂ) (c)
  [haar : IsAddHaarMeasure skewMeasure] (continuous_psi : Continuous ψ) (measurable_md :
    Measurable md) star_skewUnit : star skewUnit.1 = -skewUnit
  measurePreserving_split :
    MeasurePreserving (fun p ↦ τ * skewUnit⁻¹ * p.1 + p.2) (skewMeasure.prod skewMeasure)
  md_star_and_neg x : md (star x) = md x ∧ md (-x) = md x
  map_mulVec_volume (n : Type) [Fintype n] (M : Matrix n n A) : IsUnit M.det →
    volume.map (M *ᵥ ·) = (md M.det)⁻¹ • volume
  ae_isUnit : ∀ᵐ t : A, IsUnit t
  exists_locallyIntegrable_bound : ∃ g : A → ℝ, LocallyIntegrable g ∧ ∀ u : Aˣ,
    (md u)⁻¹ ≤ ‖g u‖ₑ ^ 2
  norm_psi x : ‖ψ x‖ = 1
  exists_plancherel_kernel : ∃ G : A → ℝ, Continuous G ∧ Integrable G ∧ 0 ≤ G ∧ G 0 = 1 ∧
    ∫⁻ z, ‖∫ v, G v * ψ (star v * z)‖ₑ ≤ c
```
