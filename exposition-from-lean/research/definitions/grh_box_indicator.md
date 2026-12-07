---
type: definition
title: "Indicator of the finite adelic vectors integral at a set of places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "boxIndicator"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "32-32"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be an arbitrary index type, and let $`S`$ be any set of [finite places](../definitions/grh_fin_place.md) of $`E`$. The function $`\mathrm{boxIndicator}_{n, S} : \mathbb{A}_f(E)^n \to \mathbb{C}`$ is the complex-valued indicator function of the subgroup $`\mathrm{integralBox}(n, S)`$ of finite adelic $`n`$-vectors that are integral at every place $`w \in S`$:

```math
\mathrm{boxIndicator}_{n, S}(x) = \begin{cases} 1 & \text{if } x \in \mathrm{integralBox}(n, S), \\ 0 & \text{otherwise.} \end{cases}
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L32-L32)

```lean
def boxIndicator x := ite (x ∈ integralBox n S) (1 : ℂ) 0
```
