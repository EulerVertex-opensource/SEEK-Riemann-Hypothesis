---
type: definition
title: "Embedding of a finite adelic vector, scaled by α, into the adelic vectors"
status: draft
depends_on: [grh_a, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finVec"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "40-40"
  statement_hash: "2ea543e75220"
  proof_hash: "fff5af1d4eb2"
uses_definitions: []
---

## Statement

Let $`E`$ be a field equipped with a CM type and [Weil data](grh_weil_data.md) $`\mathcal W_E`$, and let $`\alpha\in\mathbb A_{E,f}^\times`$ be the finite idele of the Weil data. Let $`n`$ be any index set, with no finiteness assumption. Here $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ is the [ring attached](grh_a.md) to $`E`$. For $`x\colon n\to\mathbb A_{E,f}`$ and $`i\in n`$, we write $`\lambda_f(x)\in\mathbb A_E^n`$ for the vector with coordinates $`\lambda_f(x)_i=(0,\alpha x_i)\in\mathbb A_E`$. The first component is the zero function on the infinite places. The second component is the product in $`\mathbb A_{E,f}`$ of the finite adele underlying the unit $`\alpha`$ with $`x_i`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L40-L40)

```lean
/-- The adelic vector with finite part αx and zero real part, for a finite adelic vector x. -/
def finVec (x : n → _) i := ((0, α.1 * x i) : 𝔸 E)
```
