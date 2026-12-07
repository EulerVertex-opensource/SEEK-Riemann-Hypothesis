---
type: definition
title: "Denominator in the Cayley chart"
status: draft
depends_on: [grh_skew_of_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cayleyDenom"
  module: "Lib.DiscreteSeries.Haar.CompactDualMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/CompactDualMeasure.lean"
  lines: "21-21"
  statement_hash: "d0e1ca310a0e"
  proof_hash: "b4e946704bf1"
---

## Statement

Let $`n`$ be a finite index set. For any $`J\in\mathbb C^{n\times n}`$ and $`y\in\mathbb R^{n\times n}`$, the Cayley denominator is the matrix

```math
I-\tfrac12 J^{-1}\mathrm{sk}(y),
```

denoted by this expression, where $`I`$ is the identity matrix and $`\mathrm{sk}(y)`$ is the [skew-Hermitian matrix](grh_skew_of_real.md) of $`y`$, with entries

```math
\mathrm{sk}(y)_{ab}=\begin{cases}
\mathrm i\,y_{aa}, & a=b,\\
\dfrac{(1+\mathrm i)y_{ab}-(1-\mathrm i)y_{ba}}{\sqrt{2}}, & a\ne b.
\end{cases}
```

Here $`J^{-1}`$ is the usual matrix inverse for nonsingular $`J`$ and the zero matrix for singular $`J`$. In the singular case the Cayley denominator is therefore $`I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/CompactDualMeasure.lean#L21-L21)

```lean
/-- The matrix 1 − ½J⁻¹Y, where Y is the skew-hermitian matrix `skewOfReal` y attached to the real
matrix y; the denominator in Cayley's chart. -/
def cayleyDenom := 1 - (2⁻¹ : ℂ) • (J⁻¹ * skewOfReal y)
```
