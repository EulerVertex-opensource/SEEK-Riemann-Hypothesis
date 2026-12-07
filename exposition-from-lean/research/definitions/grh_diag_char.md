---
type: definition
title: "Diagonal character of a complex square matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "diagChar"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "144-144"
---

## Statement

Let $`n`$ be a finite index type, $`w : n \to \mathbb{Z}`$ an integer weight vector, and $`b \in M_n(\mathbb{C})`$ a complex square matrix. The *diagonal character* $`\mathrm{diagChar}(w, b) \in \mathbb{C}`$ is the product
```math
\mathrm{diagChar}(w, b) = \prod_{i \in n} b_{ii}^{w_i}.
```

If $`b_{ii}=0`$, its factor is $`1`$ when $`w_i=0`$ and $`0`$ for every nonzero integer $`w_i`$, including negative weights. Thus the product is defined for every complex square matrix $`b`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L144-L144)

```lean
def diagChar (w : n → ℤ) (b : Matrix n n ℂ) := ∏ i, b i i ^ w i
```
