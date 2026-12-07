---
type: definition
title: "Mixed column multiplicity"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mixedWeight"
  module: "Lib.GLn.Dual.MixedCartan"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Dual/MixedCartan.lean"
  lines: "15-15"
  statement_hash: "83c79c33fe08"
  proof_hash: "1a1a00367722"
---

## Statement

Let $`\Phi`$ be a set, let $`n`$ be a finite set with cardinality $`|n|`$, and let $`k_p,k_m\colon\Phi\to\mathbb N\to\mathbb N`$. For each $`\tau\in\Phi`$ and each $`i\in\mathbb N`$, we write $`\mathrm{mix}(k_p,k_m)(\tau,i)`$ for the mixed column multiplicity, defined by

```math
\mathrm{mix}(k_p,k_m)(\tau,i)=k_p(\tau,i)+k_m\bigl(\tau,\max\{|n|-i,0\}\bigr).
```

The subtraction in the second index is truncated at zero, so $`k_m`$ is evaluated at index $`0`$ whenever $`i\ge |n|`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Dual/MixedCartan.lean#L15-L15)

```lean
/-- The column multiplicity function sending (τ,i) to kp_τ(i) + km_τ(|n|−i), with truncated
subtraction of natural numbers. -/
abbrev mixedWeight τ i := kp τ i + km τ (card n - i)
```
