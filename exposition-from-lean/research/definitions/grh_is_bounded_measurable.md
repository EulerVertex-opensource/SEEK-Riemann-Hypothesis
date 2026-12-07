---
type: definition
title: "Bounded strong measurability"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsBoundedMeasurable"
  module: "Lib.DiscreteSeries.CuspKernel.CircleMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/CircleMean.lean"
  lines: "22-24"
  statement_hash: "3edbc6ae46d1"
  proof_hash: "844aa5683ee1"
---

## Statement

Let $`Z`$ be a measurable space, let $`X`$ be a normed additive commutative group, and let $`F\colon Z\to X`$. We say that $`F`$ is boundedly strongly measurable if the following two conditions hold.

- $`F`$ is strongly measurable.
- A single real constant bounds the norm of $`F`$ at every point of $`Z`$:

```math
\exists C\in\mathbb R\;\forall y\in Z,\quad \|F(y)\|\le C.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/CircleMean.lean#L22-L24)

```lean
/-- Property of F : Z → X: it is strongly measurable and its norm is bounded by one constant on all
of Z. -/
structure IsBoundedMeasurable (F : Z → X) where
  stronglyMeasurable : StronglyMeasurable F
  bounded : ∃ C, ∀ y, ‖F y‖ ≤ C
```
