---
type: definition
title: "Upper or Lower Bound on a Logarithmic Scale"
status: draft
depends_on: [grh_data_2, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.HasLogBound"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "18-19"
  statement_hash: "4f2942f10273"
  proof_hash: "a9fcd6987435"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), let $`D`$ be [admissible data](grh_data_2.md) for $`P`$, let $`u`$ be a Boolean value (true or false), and let $`F,\ell\in\mathbb R`$. We say that $`F`$ has a logarithmic bound $`\ell`$ of type $`u`$ (for $`D`$) if the following inequality holds according to the value of $`u`$:

```math
\begin{cases}
|F|\le e^{\ell} & \text{if }u=\mathrm{true},\\
e^{\ell}\le F & \text{if }u=\mathrm{false}.
\end{cases}
```

This property has a single requirement: it is required that the displayed inequality holds. The inequality is independent of $`D`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L18-L19)

```lean
/-- A bound on the size of the real F on a logarithmic scale: |F| ≤ exp(l) if u is true, and
exp(l) ≤ F if u is false. -/
class HasLogBound (D : Data P) (u : Bool) F (l :
  outParam ℝ) where out : ite u (|F| ≤ exp l) (exp l ≤ F)
```
