---
type: definition
title: "One-half as a finite adele"
status: draft
depends_on: []
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLattice.half"
  module: "Lib.Weil.Construction.FiniteHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteHeisenberg.lean"
  lines: "30-30"
  statement_hash: "bd9ae7a20953"
  proof_hash: "b105185eae88"
---

## Statement

Let $`E`$ be a number field, and let $`\mathbb A_{E,f}`$ be its ring of finite adeles, taken with respect to the ring of integers $`\mathcal O_E`$. We write $`\tfrac12\in\mathbb A_{E,f}`$ for the image of $`(2\cdot 1_E)^{-1}\in E`$ under the canonical diagonal embedding $`E\to\mathbb A_{E,f}`$. Its component at each finite place $`v`$ is the image of $`(2\cdot 1_E)^{-1}`$ in the completion $`E_v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteHeisenberg.lean#L30-L30)

```lean
/-- The number ½, viewed as a finite adele of E. -/
def half {E : Type _} [Field E] [NumberField E] : 𝔸f E := (2⁻¹ : E)
```
