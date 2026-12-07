---
type: lemma
title: "The Sum of Diagram Weights Equals the Number of Boxes"
status: draft
source:
  kind: note
depends_on: [grh_diagram_weight_apply]
uses_definitions: [grh_fits_ranks, grh_diagram_weight, grh_rank_at, grh_boxes]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "FitsRanks.sum_diagramWeight_eq_boxes"
  module: "New.Rows.MemberKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MemberKernels.lean"
  lines: "31-35"
---

## Statement

Let $`n`$, $`n'`$ and $`\Phi`$ be finite sets, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. Suppose that $`n'`$ [fits](../definitions/grh_fits_ranks.md) $`n`$ for $`\kappa`$ (with the same sets $`n`$ and $`n'`$ at every $`\tau\in\Phi`$): for every $`\tau\in\Phi`$, $`|n|\le|n'|`$ and $`\kappa(\tau,h)=0`$ for every $`h\in\mathbb N`$ with $`|n|< h<|n'|`$. Let $`\lambda_{N,\kappa}`$ be the [diagram weight](../definitions/grh_diagram_weight.md) for the constant function $`N=|n'|`$ (the [cardinality](../definitions/grh_rank_at.md) of $`n'`$ at every place). Then

```math
\sum_{\tau\in\Phi}\ \sum_{0\le i<|n|}\lambda_{N,\kappa}(\tau,i)=|\kappa|_{<|n'|},
```

where $`|\kappa|_{<|n'|}=\sum_{\tau\in\Phi}\sum_{h<|n'|}h\,\kappa(\tau,h)`$ is the [number of boxes](../definitions/grh_boxes.md) in the columns of height below $`|n'|`$.

## Proof

Fix $`\tau\in\Phi`$. By the definition of the [diagram weight](../definitions/grh_diagram_weight.md), exchanging the order of summation gives

```math
\sum_{0\le i<|n|}\lambda_{N,\kappa}(\tau,i)=\sum_{0\le i<|n|}\ \sum_{i< h<|n'|}\kappa(\tau,h)=\sum_{0\le h<|n'|}\#\{i:\ i<|n|,\ i< h\}\,\kappa(\tau,h).
```

For $`h\le|n|`$ the count is $`h`$, and for $`|n|< h<|n'|`$ the term vanishes because $`\kappa(\tau,h)=0`$. So the inner sum is $`\sum_{h<|n'|}h\,\kappa(\tau,h)`$, and summing over $`\tau`$ gives $`|\kappa|_{<|n'|}`$.

## Formalization

```lean
/-- If at every τ in Φ one has |n| ≤ |n'| and κ_τ(h) = 0 for |n| < h < |n'|, then ∑_τ
∑_{0≤i<|n|} ∑_{i<h<|n'|} κ_τ(h) equals the number of boxes ∑_τ ∑_{h<|n'|} h·κ_τ(h). -/
lemma FitsRanks.sum_diagramWeight_eq_boxes {n n' Φ} [Fintype n] [Fintype n'] [Fintype Φ] {κ} (h :
  FitsRanks n n' κ) : ∑ x :
  Φ × Fin (card n), diagramWeight (rankAt n') κ (x.1, x.2) = boxes κ (card n')
```
