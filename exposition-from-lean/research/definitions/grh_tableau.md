---
type: definition
title: "Tableaux with prescribed column counts by height"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Tableau"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "37-37"
  statement_hash: "7ea1946fcd06"
  proof_hash: "3e394bf14631"
---

## Statement

Let $`m`$ be a set, let $`N\in\mathbb N`$, and let $`k\colon\mathbb N\to\mathbb N`$. Define $`\mathrm{Fin}(n)=\{i\in\mathbb N:i< n\}`$. We write $`\mathcal T(m,N,k)`$ for the set of tableaux,

```math
\mathcal T(m,N,k)=\prod_{h\in\mathrm{Fin}(N)}\bigl(\mathrm{Fin}(k(h))\to(\mathrm{Fin}(h)\to m)\bigr),
```

where $`h`$ is viewed as a natural number in $`k(h)`$ and $`\mathrm{Fin}(h)`$. A tableau assigns an entry of $`m`$ to each row index $`i< h`$ of each column index $`j< k(h)`$ at each height $`h< N`$. Entries may repeat and are subject to no ordering condition. A column of height zero is an empty tuple, and a height with $`k(h)=0`$ has no columns. When $`N=0`$, there is exactly one tableau, the empty assignment.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L37-L37)

```lean
/-- The type of fillings assigning, for each height h<N, to each of k(h) columns an h-tuple of
elements of m, with no ordering condition. -/
abbrev Tableau N (k : ℕ → ℕ) := ∀ h : Fin N, Fin (k h) → Fin h → m
```
