---
type: lemma
title: "Coordinate formula for the diagram weight"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_diagram_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "diagramWeight_apply"
  module: "Lib.GLn.SchurModule.Nabla"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Nabla.lean"
  lines: "75-76"
  statement_hash: "fd1c0def73cd"
  proof_hash: "d90e2f482a3d"
---

## Statement

Let $`\Phi`$ be a finite set, $`N\colon\Phi\to\mathbb N`$, and $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. For every $`\tau\in\Phi`$ and every $`i\in\mathbb N`$, the finitely supported [diagram weight](../definitions/grh_diagram_weight.md) $`\lambda_{N,\kappa}`$ satisfies

```math
\lambda_{N,\kappa}(\tau,i)
=\sum_{\substack{h\in\mathbb N\\ i< h< N(\tau)}}\kappa(\tau)(h).
```

An empty sum is zero.

## Proof

By definition $`\lambda_{N,\kappa}=\sum_{s\in\Phi}\sum_{h< N(s)}\kappa(s)(h)\sum_{j< h}\delta_{(s,j)}`$, with $`\delta_{(s,j)}`$ the indicator of $`(s,j)`$. Evaluating at $`(\tau,i)`$ keeps only $`s=\tau`$ and $`j=i`$, so the term for $`h`$ contributes $`\kappa(\tau)(h)`$ exactly when $`i< h`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Nabla.lean#L75-L76)

```lean
/-- The value at (τ, i) of the weight `diagramWeight` attached to N and κ is the sum of κ_τ(h) over
i < h < N_τ. -/
lemma diagramWeight_apply τ i : diagramWeight N κ (τ, i) = (Ioo i (N τ)).sum (κ τ) := by
  simp [Finsupp.single_apply]; grind [sum_congr_of_eq_on_inter]
```
