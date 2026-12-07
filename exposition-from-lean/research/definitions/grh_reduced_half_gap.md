---
type: definition
title: "Reduced half-gap"
status: draft
depends_on: [grh_data_h2, grh_data_t, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.reducedHalfGap"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "98-98"
  statement_hash: "ee74940ea8cb"
  proof_hash: "0dafe5845f12"
uses_definitions: []
---

## Statement

For each [parameter record](grh_parameters_2.md) $`P`$ and each [admissible datum](grh_data_2.md) $`D`$ for $`P`$, let $`r\in\mathbb N`$ be the rank of $`D`$. Set $`h_2=r^8`$, the [eighth power](grh_data_h2.md) of $`r`$, and $`t=5r`$, the [natural number](grh_data_t.md) $`t`$ of $`D`$. The reduced half-gap is the natural number

```math
\max\!\left\{h_2-\left\lfloor\frac{t+1}{2}\right\rfloor,\,0\right\}
=\max\!\left\{r^8-\left\lfloor\frac{5r+1}{2}\right\rfloor,\,0\right\},
```

and we write $`\max\{h_2-\lfloor(t+1)/2\rfloor,0\}`$ for it. The floor expresses natural-number division by $`2`$, and the maximum with zero expresses truncated natural-number subtraction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L98-L98)

```lean
/-- The natural number h₂ − ⌊(t+1)/2⌋, with h₂ half the gap and truncated subtraction. -/
def reducedHalfGap := D.h₂ - (D.t + 1) / 2
```
