---
type: definition
title: "Principal minor of a complex square matrix indexed by a predicate"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "principalMinor"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "111-111"
  statement_hash: "9e9d2e3f34e7"
  proof_hash: "1ea58659a13e"
---

## Statement

The principal minor of a complex square matrix $`y`$ on the index set $`p`$ is the determinant of the square submatrix of $`y`$ with rows and columns indexed by the elements satisfying $`p`$.

Scope and conventions: $`n`$ is a finite set, $`p`$ is a decidable predicate on $`n`$, and $`y`$ is a complex square matrix with rows and columns indexed by $`n`$. The determinant is taken in $`\mathbb{C}`$, so the value is a complex number.

Definition: we write $`\Delta_p(y)`$ for

```math
\Delta_p(y) := \det\big(y|_{\{a\in n \,:\, p(a)\}\times\{a\in n \,:\, p(a)\}}\big)\in\mathbb{C},
```

where the submatrix is $`y_p=\big(y_{ij}\big)_{i,j\in\{a \,:\, p(a)\}}`$, the square diagonal block of $`y`$ cut out by $`p`$, that is, the block $`y_{p,p}`$ with rows and columns both cut out by $`p`$. For the empty subset, the determinant is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L111-L111)

```lean
def principalMinor p [@DecidablePred n p] : ℂ := (toSquareBlockProp y p).det
```
