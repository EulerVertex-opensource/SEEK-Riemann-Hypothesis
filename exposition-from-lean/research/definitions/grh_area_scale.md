---
type: definition
title: "Area scale as a complex unit"
status: draft
depends_on: [grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.areaScale"
  module: "New.Curve.PeriodDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/PeriodDefs.lean"
  lines: "41-42"
  statement_hash: "67c69fbfacdd"
  proof_hash: "59295e033f65"
---

## Statement

Let $`P`$ be a parameter record with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. We write $`\sqrt{2\pi/\sqrt d}\in\mathbb C^\times`$ for the area scale, the unit whose underlying complex number is the real number
```math
\sqrt{\frac{2\pi}{\sqrt d}},
```
viewed in $`\mathbb C`$. Here $`d`$ is viewed as a real number, and both square roots are the nonnegative real square roots. Since $`d`$ is prime, $`d>0`$, so the displayed number is strictly positive. The unit has the reciprocal of this complex number as its inverse, with both products equal to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/PeriodDefs.lean#L41-L42)

```lean
/-- The number (2π/√d)^{1/2}, as a unit of ℂ. -/
noncomputable def Parameters.areaScale (P : Parameters) : ℂˣ :=
  .mk0 √(2 * π / √P.d) (by simp [pi_nonneg, NeZero.ne])
```
