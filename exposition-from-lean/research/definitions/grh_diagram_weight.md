---
type: definition
title: "Diagram weight from column multiplicities"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "diagramWeight"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "28-28"
  statement_hash: "00d0a0abeb3d"
  proof_hash: "235ed5f96a3e"
---

## Statement

Let $`\Phi`$ be a finite set, let $`N\colon\Phi\to\mathbb N`$, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. The diagram weight $`\lambda_{N,\kappa}`$ is the finitely supported function from $`\Phi\times\mathbb N`$ to $`\mathbb N`$ whose value, for every $`\tau\in\Phi`$ and $`i\in\mathbb N`$, is

```math
\lambda_{N,\kappa}(\tau,i)
=\sum_{\substack{h\in\mathbb N\\ i< h< N(\tau)}}\kappa(\tau,h).
```

Indices start at zero. Each $`h< N(\tau)`$ contributes $`\kappa(\tau,h)`$ to every coordinate $`(\tau,i)`$ with $`0\le i< h`$. Empty sums are zero, so the support is contained in the finite set of pairs $`(\tau,i)`$ with $`i+1< N(\tau)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L28-L28)

```lean
/-- For bounds N and column multiplicities κ, the finitely supported weight whose value at
(τ,i), columns numbered from 0, is the sum of κ_τ(h) over i<h<N_τ. -/
def diagramWeight := ∑ τ, ∑ h ∈ range (N τ), κ τ h • ∑ i ∈ range h, single (τ, i) 1
```
