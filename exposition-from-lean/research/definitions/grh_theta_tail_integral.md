---
type: definition
title: "Weighted tail integral of a Gaussian theta series"
status: draft
depends_on: [grh_gaussian_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaTailIntegral"
  module: "Lib.Analytic.DirichletTheta.MellinTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/DirichletTheta/MellinTheta.lean"
  lines: "23-23"
  statement_hash: "4829cc34537d"
  proof_hash: "924d95ecd0e0"
uses_definitions: []
---

## Statement

Let $`j\in\{0,1\}`$, let $`c\colon\mathbb N\to\mathbb C`$, and let $`r\in\mathbb R`$. For $`x,t\in\mathbb R`$, define the real Gaussian monomial $`g_j`$ and the complex [theta series](grh_gaussian_theta.md) $`\theta_{j,c}`$ by

```math
g_j(x)=x^j e^{-\pi x^2},\qquad
\theta_{j,c}(t)=\sum_{n=1}^{\infty}c(n)g_j(nt).
```

Here $`j`$ is used as a natural-number exponent, and each positive integer $`n`$ is viewed as a natural number in $`c(n)`$ and as a real number in $`nt`$. The real value $`g_j(nt)`$ is embedded in $`\mathbb C`$ in the product. The series is assigned the value $`0`$ at any $`t`$ for which its summands are not summable.

We write $`I_{j,c}(r)`$ for the real number

```math
I_{j,c}(r)
=\int_{(r,\infty)}\frac{|\theta_{j,c}(t)|}{\sqrt t}\,dt.
```

The integral is with respect to Lebesgue measure restricted to the open ray $`(r,\infty)`$, and $`|\cdot|`$ denotes the complex modulus. With the conventions $`\sqrt t=0`$ for $`t\le 0`$ and division by $`0`$ giving $`0`$, the integrand is $`0`$ there. If the integrand is not integrable with respect to the restricted measure, the integral is assigned the value $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/DirichletTheta/MellinTheta.lean#L23-L23)

```lean
/-- The integral ∫_r^∞ |θ(t)| dt/√t, where θ(t) = ∑_{n ≥ 1} c(n) g(nt), g(x) = x^j e^{−πx²}, is
the theta series `gaussianTheta` j c. -/
noncomputable abbrev thetaTailIntegral j c r := ∫ t in Ioi r, ‖gaussianTheta j c t‖ / √t
```
