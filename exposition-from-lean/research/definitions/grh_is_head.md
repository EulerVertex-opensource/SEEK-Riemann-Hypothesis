---
type: definition
title: "Head of a sequence of units relative to a size"
status: draft
depends_on: [grh_middle_index, grh_size_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.IsHead"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "54-54"
  statement_hash: "926913422b73"
  proof_hash: "c14aec2bfdcf"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak{s}`$ be a shape, and let $`T`$ be a square matrix over $`A`$ indexed by the [middle index set](grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{*\}`$, where $`\kappa`$ is the finite index set of the shape. Fix a [size](grh_size_2.md) $`S`$ for $`T`$ and write $`B_i\subseteq A`$ for its set at index $`i`$. Given $`j\in\mathbb N`$ and $`p\colon\mathbb N\to A^\times`$, we say that $`p`$ is a head of length $`j`$ if

```math
\forall \ell\in\mathbb N,\quad \ell\le j\ \Longrightarrow\ \left(\prod_{a\in\{0,\ldots,\ell-1\}}p(a)\right)^{-1}\in B_1.
```

Here the product and inverse are taken in the group of units $`A^\times`$, and the resulting unit is viewed as an element of $`A`$. For $`\ell=0`$ the product is the identity unit, so the condition includes $`1\in B_1`$, which is part of the data of $`S`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L54-L54)

```lean
/-- The units p form a head of length j for the size S: the inverse of every product D_l =
p₁⋯p_l, l ≤ j, has size 1. -/
def IsHead j (p : ℕ → Aˣ) := ∀ l ≤ j, (∏ a ∈ .range l, p a)⁻¹.1 ∈ S.ofSize 1
```
