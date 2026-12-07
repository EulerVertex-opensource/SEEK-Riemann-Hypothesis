---
type: definition
title: "Number of boxes in columns of height below a cutoff"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "boxes"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "43-43"
  statement_hash: "fd3ed0e254b5"
  proof_hash: "d446fd7c2626"
---

## Statement

Let $`\Phi`$ be a finite type, let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$, and let $`N\in\mathbb N`$. For each $`\tau\in\Phi`$ and $`h\in\mathbb N`$, interpret $`\kappa(\tau,h)`$ as the number of columns of height $`h`$ at $`\tau`$. We write $`|\kappa|_{< N}`$ for the number of boxes in the columns of height below $`N`$, the natural number

```math
|\kappa|_{< N}=\sum_{\tau\in\Phi}\sum_{\substack{h\in\mathbb N\\h< N}} h\,\kappa(\tau,h).
```

The inner sum ranges over the natural numbers strictly below $`N`$. It is empty when $`N=0`$. Each column counted in the sum contributes its height in boxes.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L43-L43)

```lean
/-- The number ∑_τ ∑_{h<N} h·κ_τ(h) of boxes in columns of height below N, where κ_τ(h) counts
the columns of height h at τ. -/
abbrev boxes {Φ : Type} [Fintype Φ] (κ : Φ → ℕ → ℕ) N := ∑ τ, ∑ h ∈ .range N, h * κ τ h
```
