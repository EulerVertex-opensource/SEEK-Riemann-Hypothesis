---
type: lemma
title: "Diagram weight recurrence at successive column indices"
status: draft
source:
  kind: note
depends_on: [grh_diagram_weight_apply]
uses_definitions: [grh_diagram_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.diagramWeight_eq_succ_add"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "69-71"
  statement_hash: "dfeb1030ca63"
  proof_hash: "1ff2c5cea762"
---

## Statement

Let $`\Phi`$ be a finite set, let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, and let $`N\colon\Phi\to\mathbb N`$. Write $`\lambda_{N,\kappa}`$ for the [diagram weight](../definitions/grh_diagram_weight.md), the finitely supported function on $`\Phi\times\mathbb N`$ whose value at $`(\tau,i)`$ is $`\sum_{i< h< N(\tau)}\kappa(\tau)(h)`$, with $`h`$ ranging over the natural numbers and empty sums equal to zero. For every $`\tau\in\Phi`$ and every $`i\in\mathbb N`$,
```math
\lambda_{N,\kappa}(\tau,i)=\lambda_{N,\kappa}(\tau,i+1)+\begin{cases}
\kappa(\tau)(i+1),&i+1< N(\tau),\\
0,&i+1\ge N(\tau).
\end{cases}
```

## Proof

By the coordinate formula, $`\lambda_{N,\kappa}(\tau,i)`$ is the sum of $`\kappa(\tau)(h)`$ over $`i< h< N(\tau)`$. If $`i+1< N(\tau)`$, splitting off the term $`h=i+1`$ leaves the sum over $`i+1< h< N(\tau)`$, which is $`\lambda_{N,\kappa}(\tau,i+1)`$; otherwise both ranges are empty and both sides are $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L69-L71)

```lean
@[grind] lemma diagramWeight_eq_succ_add τ i : diagramWeight N κ (τ, i) = diagramWeight N κ (τ,
  i + 1) + ite (i + 1 < N τ) (κ τ (i + 1)) 0 := by grind [diagramWeight_apply,
  sum_Ioo_add_eq_sum_Ico, =_ Ico_add_one_left_eq_Ioo, Ico_eq_empty]
```
