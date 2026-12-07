---
type: definition
title: "Linear Form as a Multivariate Formal Power Series"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "linearSeries"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "72-73"
  statement_hash: "a06f093da681"
  proof_hash: "69e7325c6458"
---

## Statement

Let $`\iota`$ be a finite index set, let $`R`$ be a commutative semiring, and let $`c\colon\iota\to R`$, $`i\mapsto c_i`$. We write $`\sum_i c_iX_i`$ for the linear form with coefficients $`c`$, regarded as an element of the multivariate formal power series semiring:

```math
\sum_{i\in\iota}c_iX_i\in R[[X_i]]_{i\in\iota}.
```

Here $`X_i`$ is the formal variable indexed by $`i`$, and multiplication by $`c_i`$ scales its coefficients. Thus the coefficient of $`X_i`$ is $`c_i`$, and the coefficient of every other monomial is zero. If $`\iota`$ is empty, the sum is the zero series.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L72-L73)

```lean
/-- The linear form ∑ c_i z_i, as a power series in the variables z_i. -/
def linearSeries {ι R} [Fintype ι] [CommSemiring R] (c : ι → R) : MvPowerSeries ι R := ∑ i,
  c i • .X i
```
