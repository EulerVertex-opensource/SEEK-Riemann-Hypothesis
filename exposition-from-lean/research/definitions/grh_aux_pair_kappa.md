---
type: definition
title: "Mixed weight of an auxiliary pair"
status: draft
depends_on: [grh_mixed_weight, grh_aux_pair_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.κ"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "84-84"
  statement_hash: "87dd99a5f03b"
  proof_hash: "88163607bb10"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`V_E^\infty`$ for its set of infinite places. Let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, $`n`$. Its column multiplicities are the functions $`k_O^+,k_O^-\colon V_E^\infty\times\mathbb N\to\mathbb N`$ counting the plus and minus columns, respectively, at each infinite place and height.

We write $`\kappa_O\colon V_E^\infty\times\mathbb N\to\mathbb N`$ for the mixed weight of $`O`$, the [mixed column multiplicity](grh_mixed_weight.md) $`\kappa_O=\mathrm{mix}(k_O^+,k_O^-)`$; explicitly, for every infinite place $`\tau`$ and every $`i\in\mathbb N`$,

```math
\kappa_O(\tau,i)=k_O^+(\tau,i)+k_O^-\bigl(\tau,\max\{|n|-i,0\}\bigr).
```

Here $`|n|`$ is the cardinality of $`n`$. The subtraction in the second index is truncated at zero, so for $`i>|n|`$ the second term is $`k_O^-(\tau,0)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L84-L84)

```lean
/-- The weight datum (τ, i) ↦ k⁺(τ, i) + k⁻(τ, n − i) of forms on V = I_n, with n the rank of V. -/
abbrev κ := mixedWeight n O.colsPlus O.colsMinus
```
