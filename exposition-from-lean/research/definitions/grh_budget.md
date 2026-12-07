---
type: definition
title: "Error budget of admissible data"
status: draft
depends_on: [grh_data_a, grh_data_f, grh_parameters_2, grh_data_2, grh_round_up]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.budget"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "143-143"
  statement_hash: "8986e1436ae2"
  proof_hash: "bacbc84b7422"
uses_definitions: []
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md) and $`D`$ an [admissible datum](grh_data_2.md) over $`P`$. Write $`\log x`$ and $`\log b`$ for its stored real logarithms, and set $`x=e^{\log x}`$ and $`b=e^{\log b}`$. Let $`f\in\mathbb N`$ be the [number of infinite places](grh_data_f.md) of the number field $`E`$ attached to $`D`$, that is, $`f=\#V_E^\infty`$.

Let $`N_1\in\mathbb N`$ be the modulus of $`D`$ used in [rounding up](grh_round_up.md). The natural number $`a`$ of $`D`$ ([definition](grh_data_a.md)) is

```math
a=N_1\lceil xb/N_1\rceil=N_1\max\!\left\{0,\left\lceil\frac{xb}{N_1}\right\rceil\right\}.
```

The quotient is real and has value zero when $`N_1=0`$. The maximum gives the ceiling truncated at zero and viewed as a natural number. We write $`f\,a\,(\log b)^3`$ for the error budget of $`D`$, the real number

```math
f\,a\,(\log b)^3,
```

where the natural numbers $`f`$ and $`a`$ are viewed as real numbers.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L143-L143)

```lean
/-- The error budget f·a·(log b)³, with f the number of infinite places of E, b a scale of the
data and a = `Data.a`. -/
abbrev budget := D.f * D.a * D.logB ^ 3
```
