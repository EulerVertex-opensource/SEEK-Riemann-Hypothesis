---
type: definition
title: "Weighted Composition Along a Row"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightedChain"
  module: "New.Exchange.TriangleNorms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleNorms.lean"
  lines: "31-31"
  statement_hash: "50a92089f50f"
  proof_hash: "7f4cf6db2303"
---

## Statement

Let $`I`$ be a set, let $`F(i,n)`$ be a complex inner product space for each $`i,n\in\mathbb N`$, and let $`w\colon I\to\mathbb N\to\mathbb N`$ be a family of weights. Suppose that for each $`t\in I`$ and $`i,n\in\mathbb N`$ we are given a complex-linear map $`a(t,i,n)\colon F(i,n)\to F(i,n+1)`$. For each $`t\in I`$ and $`i,n\in\mathbb N`$, we write $`C_{t,i,n}\colon F(i,0)\to F(i,n)`$ for the complex-linear map defined recursively by

```math
C_{t,i,0}=\mathrm{id}_{F(i,0)},\qquad
C_{t,i,n+1}=\bigl(w(t,n)\,a(t,i,n)\bigr)\circ C_{t,i,n}.
```

Here the natural-number weight $`w(t,n)`$ acts as a complex scalar, and scalar multiplication of an arrow multiplies its output by that scalar. Thus $`C_{t,i,n}`$ is the initial composite of the weighted arrows: the first $`n`$ weighted arrows are applied in increasing order of their indices $`0,\ldots,n-1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/TriangleNorms.lean#L31-L31)

```lean
/-- The composite F(i,0) → F(i,n) of the first n arrows a in row i, the k-th multiplied by its
weight w(t,k). -/
noncomputable abbrev weightedChain t i := compUpTo fun n ↦ (w t n : ℂ) • a t i n
```
