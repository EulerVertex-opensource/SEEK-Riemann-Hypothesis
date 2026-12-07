---
type: definition
title: "Gaussian theta series with complex coefficients"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gaussianTheta"
  module: "Lib.Analytic.DirichletTheta.MellinTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/DirichletTheta/MellinTheta.lean"
  lines: "19-19"
  statement_hash: "fba45cb77759"
  proof_hash: "e38eb9b2efb8"
---

## Statement

For $`j\in\{0,1\}`$, a coefficient function $`c\colon\mathbb N\to\mathbb C`$, and $`t\in\mathbb R`$, we write $`\theta_{j,c}(t)`$ for the Gaussian theta series

```math
\theta_{j,c}(t)=\sum_{n=1}^{\infty}c(n)\,(nt)^j\exp\!\bigl(-\pi(nt)^2\bigr).
```

The index $`n`$ ranges over the positive natural numbers and is viewed as a real number in $`nt`$. The Gaussian factor $`(nt)^j\exp(-\pi(nt)^2)=g_j(nt)`$, with $`g_j`$ the Gaussian monomial, is computed in $`\mathbb R`$ and embedded in $`\mathbb C`$ before multiplication by $`c(n)`$. The exponent is the natural-number value of $`j`$, with $`x^0=1`$ also at $`x=0`$. The series is assigned the value $`0`$ when the family of summands is not summable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/DirichletTheta/MellinTheta.lean#L19-L19)

```lean
/-- The theta series ∑_{n ≥ 1} c(n) g(nt) with coefficients c, where g(x) = x^j e^{−πx²}. -/
noncomputable def gaussianTheta j (c : ℕ → ℂ) t := ∑' n : ℕ+, c n * gaussianMonomial j (n * t)
```
