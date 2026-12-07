---
type: definition
title: "Lift weight condition"
status: draft
depends_on: [grh_fits_ranks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLiftWeight"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "20-21"
  statement_hash: "2b86d9a6cb92"
  proof_hash: "02bb05a92434"
---

## Statement

Let $`\Phi`$ be a set and let $`n`$ and $`n'`$ be finite sets of cardinalities $`r=|n|`$ and $`r'=|n'|`$. Let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$, where $`\kappa(\tau,h)`$ counts the columns of height $`h`$ at $`\tau`$, and let $`e_b,e\colon\Phi\to\mathbb Z`$. We say that $`(\kappa,e_b,e)`$ is a lift weight from $`n`$ to $`n'`$ when all three conditions hold.

1. At every $`\tau\in\Phi`$, $`r\le r'`$ and $`\kappa(\tau,h)=0`$ for every $`h\in\mathbb N`$ with $`r< h< r'`$. That is, $`n'`$ [fits](grh_fits_ranks.md) $`n`$ for $`\kappa`$, with the same two row sets at every $`\tau`$.
2. The cardinalities satisfy $`r< r'`$.
3. The functions $`e`$ and $`\tau\mapsto e_b(\tau)+\kappa(\tau,r)`$ are equal. In this formula the natural number $`\kappa(\tau,r)`$ is viewed as an integer.

The strict inequality in the second condition applies even when $`\Phi`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L20-L21)

```lean
/-- The ranks satisfy |n| < |n′|, κ has no column of height strictly between them, and e_τ =
eb_τ + κ_τ(|n|), with κ_τ(h) the number of columns of height h at τ. -/
def IsLiftWeight {Φ} n n' [Fintype n] [Fintype n'] κ (eb e : Φ → ℤ) :=
  FitsRanks n n' κ ∧ card n < card n' ∧ e = fun τ ↦ eb τ + κ τ (card n)
```
