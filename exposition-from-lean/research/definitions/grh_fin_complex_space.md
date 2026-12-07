---
type: definition
title: "Finite-dimensional complex normed space"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FinComplexSpace"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "27-27"
  statement_hash: "1ef323ac8efc"
  proof_hash: "1ef323ac8efc"
---

## Statement

A finite-dimensional complex normed space is a set $`V`$ equipped with a norm making it a normed abelian group and with a structure of normed complex vector space compatible with that norm; it is required that $`V`$ be finitely generated as a $`\mathbb C`$-module. Equivalently, the last condition asserts that some finite subset of $`V`$ spans $`V`$ over $`\mathbb C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L27-L27)

```lean
/-- A finite-dimensional complex normed space. -/
class FinComplexSpace V extends NormedAddCommGroup V, NormedSpace ℂ V, Module.Finite ℂ V
```
