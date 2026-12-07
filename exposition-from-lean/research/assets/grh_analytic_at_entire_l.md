---
type: lemma
title: "Analyticity of the modified Dirichlet L-function"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_entire_l]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "analyticAt_entireL"
  module: "Lib.Analytic.Landau.PolarLandau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Landau/PolarLandau.lean"
  lines: "52-53"
---

## Statement

Let $`N > 0`$ be a natural number, let $`\chi`$ be a complex Dirichlet character modulo $`N`$, and let $`s \in \mathbb{C}`$. Then the [regularized Dirichlet](../definitions/grh_entire_l.md) $`L`$-function $`\widetilde{L}(\cdot, \chi)`$ is complex-analytic at $`s`$.

## Proof

For $`\chi \ne 1`$, $`\widetilde{L}(\cdot, \chi)`$ is the ordinary Dirichlet $`L`$-function, which is complex-differentiable on $`\mathbb{C}`$ by `differentiable_LFunction`. For $`\chi = 1`$, it is the pole-removed function $`L_1^{(N)}`$, which agrees with $`(s - 1)L(s, 1)`$ for $`s \ne 1`$ and takes the nonzero value $`\prod_{p\mid N}(1 - 1/p)`$ at $`s = 1`$, with the product over primes dividing $`N`$. The extended function is complex-differentiable on $`\mathbb{C}`$ by `differentiable_LFunctionTrivChar₁`. In both cases, `Differentiable.analyticAt` gives analyticity at $`s`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Landau/PolarLandau.lean#L52-L53)

```lean
@[fun_prop] lemma analyticAt_entireL s : AnalyticAt ℂ (entireL χ) s := Differentiable.analyticAt (by
  grind [entireL, differentiable_LFunctionTrivChar₁, differentiable_LFunction]) s
```
