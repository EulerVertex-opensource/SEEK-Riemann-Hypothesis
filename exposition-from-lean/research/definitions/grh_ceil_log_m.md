---
type: definition
title: "Natural-number ceiling logarithm of the admissible parameter $m$"
status: draft
depends_on: [grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.ceilLogM"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "42-42"
  statement_hash: "56984a58bf80"
  proof_hash: "79469ae6bddd"
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), let $`D`$ be an [admissible datum](grh_data_2.md) over $`P`$, and let $`m\in\mathbb N`$ be the natural-number component $`m`$ of $`D`$. For $`p\in\mathbb N`$, we define the natural-number ceiling logarithm $`r_p=\mathrm{clog}_p(m)\in\mathbb N`$ by

```math
r_p=
\begin{cases}
0, & p=0\text{ or }p=1,\\
\min\{\ell\in\mathbb N : m\le p^\ell\}, & p>1.
\end{cases}
```

For $`p>1`$, the set $`\{\ell\in\mathbb N : m\le p^\ell\}`$ is nonempty (since $`p\ge 2`$ implies $`p^m>m`$), so its minimum in $`\mathbb N`$ exists and is unique.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L42-L42)

```lean
/-- The least natural number 𝔯 with m ≤ p^𝔯 (for p > 1). -/
def ceilLogM := p.clog D.m
```
