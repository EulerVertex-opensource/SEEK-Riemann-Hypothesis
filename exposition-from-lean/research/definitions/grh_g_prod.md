---
type: definition
title: "Product of the two primes in the admissible data"
status: draft
depends_on: [grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gProd"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "124-124"
  statement_hash: "41da3bdf1f79"
  proof_hash: "c2b923f59178"
uses_definitions: []
---

## Statement

For any [admissible parameter pair](grh_parameters_2.md) $`P`$ and any [admissible datum](grh_data_2.md) $`D`$ over $`P`$, let $`g_0,g_1\in\mathbb N`$ be the values at $`0`$ and $`1`$ of the prime-valued function $`\{0,1\}\to\mathbb N`$ of $`D`$. We write $`g`$ for the natural number

```math
g=g_0\,g_1.
```

The definition also records that $`g\ne 0`$. Both factors are prime and hence nonzero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L124-L124)

```lean
/-- The product g = g₀g₁ of the two primes of the data. -/
def gProd := D.g 0 * D.g 1 deriving NeZero
```
