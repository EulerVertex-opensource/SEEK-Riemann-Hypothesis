---
type: definition
title: "Gaussian normalization of volume"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasGaussianIntegral"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "68-69"
  statement_hash: "53c746d898c8"
  proof_hash: "bed2b74fa544"
---

## Statement

Let $`V`$ be a measure space with its designated measure $`\mathrm{vol}`$, let $`a\in\mathbb R`$, and let $`q\colon V\to\mathbb R`$. We say that the volume on $`V`$ is Gaussian-normalized for $`q`$ with exponent $`a`$ if, for every real $`t>0`$,

```math
\int_V \exp\bigl(-t\,q(x)\bigr)\,d\mathrm{vol}(x)
=\left(\frac{\pi}{t}\right)^a.
```

The power on the right is real exponentiation with positive base. The integral is the Bochner integral, which is zero for a nonintegrable integrand.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L68-L69)

```lean
/-- The volume on V is Gaussian-normalised for the real function q with exponent a: ∫ exp(−t
q(x)) dx = (π/t)^a for all t > 0. -/
class HasGaussianIntegral (a : outParam ℝ) (q : outParam (V → ℝ)) where
  integral_exp_eq {t} : 0 < t → ∫ x, Real.exp (-t * q x) = (π / t) ^ a
```
