---
type: definition
title: "Cayley Density in Real Matrix Coordinates"
status: draft
depends_on: [grh_cayley_denom, grh_skew_of_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cayleyDensity"
  module: "Lib.DiscreteSeries.Haar.CompactDualMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/CompactDualMeasure.lean"
  lines: "35-35"
  statement_hash: "6d6962ff8861"
  proof_hash: "082dda23e701"
uses_definitions: []
---

## Statement

Let $`n`$ be a finite index set with cardinality $`m`$, let $`J\in\mathbb C^{n\times n}`$, and let $`y\in\mathbb R^{n\times n}`$. Regard the entries of $`y`$ as complex numbers and let $`\mathrm{sk}(y)`$ be the [skew-Hermitian matrix](grh_skew_of_real.md) of $`y`$:

```math
\mathrm{sk}(y)_{ab}=\begin{cases}
i\,y_{aa}, & a=b,\\[2pt]
\dfrac{(1+i)y_{ab}-(1-i)y_{ba}}{\sqrt{2}}, & a\ne b.
\end{cases}
```

With $`I`$ the identity matrix, let $`I-\tfrac12 J^{-1}\mathrm{sk}(y)`$ be the [Cayley denominator](grh_cayley_denom.md), where $`J^{-1}`$ is the matrix inverse with the convention that a singular matrix has inverse zero. We write $`D_J(y)`$ for the Cayley density, the real number

```math
D_J(y)=\Bigl(\bigl(|\det J|\,\bigl|\det\bigl(I-\tfrac12 J^{-1}\mathrm{sk}(y)\bigr)\bigr|^2\bigr)^m\Bigr)^{-1}.
```

The determinant absolute values are complex moduli, $`m`$ is a natural-number exponent, and the outer inverse is the real reciprocal with $`0^{-1}=0`$. If $`n`$ is empty, the zeroth power gives density $`1`$. If $`m>0`$ and $`J`$ is singular, the factor $`|\det J|=0`$ gives density $`0`$ regardless of the value of the matrix inverse.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/CompactDualMeasure.lean#L35-L35)

```lean
/-- For J and a real matrix y, the real number (|det J|·|det(1−½J⁻¹S)|²)^(−n), S the
skew-hermitian matrix with coordinates y. -/
abbrev cayleyDensity := ((‖J.det‖ * ‖(cayleyDenom J y).det‖ ^ 2) ^ card n)⁻¹
```
