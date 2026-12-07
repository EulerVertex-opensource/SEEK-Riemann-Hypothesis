---
type: definition
title: "Finite coordinates of an adelic vector, rescaled by α⁻¹"
status: draft
depends_on: [grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finCoord"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "37-37"
  statement_hash: "bc491efcdf2b"
  proof_hash: "56a9d353103d"
uses_definitions: []
---

## Statement

Fix a CM field $`E`$ with a CM type and [Weil data](grh_weil_data.md) $`\mathcal W_E`$, and let $`\alpha\in\mathbb A_{E,f}^\times`$ be the finite idele of the Weil data. Let $`n`$ be an arbitrary index set, with no finiteness assumption. Here $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$. For $`y\colon n\to\mathbb A_E`$, we write $`c_f(y)\colon n\to\mathbb A_{E,f}`$ for the finite coordinates of $`y`$, defined by $`c_f(y)_i=\alpha^{-1}\,(y_i)_f`$. That is, the finite adele underlying the unit $`\alpha^{-1}`$ is multiplied by the finite component of $`y_i`$. The infinite components of the $`y_i`$ are discarded.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L37-L37)

```lean
/-- For an adelic vector y, the finite adelic vector with coordinates α⁻¹ times the finite part
of y_i, α the finite idele of the Weil data. -/
abbrev finCoord i := α⁻¹.1 * (y i).2
```
