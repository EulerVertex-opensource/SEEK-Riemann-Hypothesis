---
type: definition
title: "Shifted parameter $\\lambda + \\rho$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "paramAddRho"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "44-44"
---

## Statement

Let $`n`$ be a finite index type and $`l : n \to \mathbb{Z}`$ an integer vector. Let $`2\rho_l : n \to \mathbb{Z}`$ be the vector whose $`i`$-th coordinate is $`\#\{j \in n : l_j < l_i\} - \#\{j \in n : l_i < l_j\}`$. The *shifted parameter* $`\mathrm{paramAddRho}(l) : n \to \mathbb{Z}`$ is defined coordinatewise by
```math
\mathrm{paramAddRho}(l)_i = \left\lfloor \frac{l_i + (2\rho_l)_i}{2} \right\rfloor
```
(integer division by $`2`$ in $`\mathbb{Z}`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L44-L44)

```lean
def paramAddRho i := (l i + twoRho l ⊤ i) / 2
```
