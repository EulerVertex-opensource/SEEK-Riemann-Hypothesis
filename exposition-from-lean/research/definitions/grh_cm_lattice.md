---
type: definition
title: "Period pair with a point of order two and conditional complex multiplication"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "83-91"
  statement_hash: "edafff44149e"
  proof_hash: "28ceff83ff33"
---

## Statement

For each $`d\in\mathbb N`$, a CM lattice for $`d`$, denoted $`C=(L,t,a_1)`$, consists of a period pair $`L`$ (a pair of $`\mathbb R`$-linearly independent complex periods), two complex numbers $`t`$ and $`a_1`$, and the conditions below. Write $`\Lambda=\Lambda_L`$ for the period lattice of $`L`$, $`g_2(L)`$ for its Weierstrass invariant, and $`\wp_L`$ for the Weierstrass $`\wp`$ function associated with $`L`$.

- The invariant satisfies $`g_2(L)=12\wp_L(t)^2-4`$.
- The point satisfies $`t+t\in\Lambda`$ and $`t\notin\Lambda`$, so its class in $`\mathbb C/\Lambda`$ has exact order two.
- The parameter satisfies $`a_1^2=12\wp_L(t)`$.
- If $`d\ne0`$, then for every $`a\in\mathcal O_{K_d}`$ and every $`x\in\Lambda`$, one has $`ax\in\Lambda`$. Here $`\mathcal O_{K_d}`$ is the image in $`\mathbb C`$ of the ring of integers of $`K_d=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ under the canonical maps.
- If $`d\ne0`$, then $`\omega_dt\notin\Lambda`$ and $`\overline{\omega_d}\,t\notin\Lambda`$, where $`\omega_d=(1+i\sqrt d)/2`$ is the quadratic generator and the bar denotes complex conjugation. In both formulas involving $`\sqrt d`$, the square root is taken in $`\mathbb R`$ and then viewed in $`\mathbb C`$.

At $`d=0`$, only the period pair, the two complex numbers, and the first three conditions are required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L83-L91)

```lean
/-- A lattice Λ, a point t of order two with g₂ = 12℘(t)² − 4 (that is, ℘″(t) = 2), and a₁ with
a₁² = 12℘(t); if d ≠ 0, also 𝒪_K Λ ⊂ Λ and ωt, ω̄t ∉ Λ. -/
structure CMLattice (d) extends periodPair : PeriodPair where
  (t a₁) g₂_eq : periodPair.g₂ = 12 * ℘[periodPair] t ^ 2 - 4
  mul_mem_of_quadInt [NeZero d] {a} : a ∈ quadInt d → ∀ ⦃x⦄, x ∈ periodPair.lattice →
    a * x ∈ periodPair.lattice
  two_t_mem : t + t ∈ periodPair.lattice
  t_notMem : t ∉ periodPair.lattice
  quadGen_mul_t_notMem [NeZero d] :
    quadGen d * t ∉ periodPair.lattice ∧ conj (quadGen d) * t ∉ periodPair.lattice
  a₁_sq : a₁ ^ 2 = 12 * ℘[periodPair] t
```
