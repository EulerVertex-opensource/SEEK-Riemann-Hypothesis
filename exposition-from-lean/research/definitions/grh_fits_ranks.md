---
type: definition
title: "Rank compatibility and vanishing between ranks"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FitsRanks"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "130-131"
  statement_hash: "c35fe827ce44"
  proof_hash: "14120d9205f3"
---

## Statement

Let $`\Phi`$ be any set. For each $`\tau\in\Phi`$, let $`n_\tau`$ and $`n'_\tau`$ be finite sets, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. We say that $`n'`$ fits $`n`$ for $`\kappa`$ if

```math
\forall\tau\in\Phi,\quad |n_\tau|\le |n'_\tau|\ \land\ \bigl(\forall h\in\mathbb N,\quad |n_\tau|< h<|n'_\tau|\ \Longrightarrow\ \kappa(\tau)(h)=0\bigr).
```

Here $`|n_\tau|`$ and $`|n'_\tau|`$ are the cardinalities of the two finite sets at $`\tau`$. The vanishing condition is vacuous when the cardinalities are equal or the second is exactly one greater than the first.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L130-L131)

```lean
/-- The condition, at every place τ, that |n_τ| ≤ |n'_τ| and κ_τ(h) = 0 for |n_τ| < h < |n'_τ|. -/
@[grind] def FitsRanks := ∀ τ, rankAt n τ ≤ rankAt n' τ ∧ ∀ h ∈ Ioo (rankAt n τ) (rankAt n' τ),
  κ τ h = 0
```
