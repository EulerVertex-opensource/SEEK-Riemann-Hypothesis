---
type: definition
title: "The short-prime predicate"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsShortPrime"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "35-35"
  statement_hash: "ebb4856e02c6"
  proof_hash: "9149bf85a65c"
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), and let $`\mathrm{Data}(P)`$ be the set of [admissible data records](grh_data_2.md) over $`P`$. For $`D\in\mathrm{Data}(P)`$, write $`m\in\mathbb N`$ for the number of theta lifts stored in $`D`$. For any $`p\in\mathbb N`$, we say that $`p`$ is short if

```math
m\mid\max\{p-1,0\}\ \lor\ m\mid(p+1).
```

Here $`p-1`$ inside the maximum is computed in $`\mathbb Z`$, so the first dividend is the natural-number difference by item 7 of the [total-function conventions](grh_formalization_conventions.md). Both divisibility conditions are in $`\mathbb N`$. The condition has no primality requirement. The number $`p=0`$ is short because the first dividend is zero. For $`p\ge 1`$, being short is equivalent to $`p\equiv 1\pmod m`$ or $`p\equiv -1\pmod m`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L35-L35)

```lean
/-- p is short if p ≡ ±1 modulo m. -/
def IsShortPrime := D.m ∣ p - 1 ∨ D.m ∣ p + 1
```
