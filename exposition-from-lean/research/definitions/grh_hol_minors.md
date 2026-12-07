---
type: definition
title: "Quotient of shifted weight products of principal minors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weight_minors]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "holMinors"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "178-179"
---

## Statement

Let $`n`$ be a finite index type, $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment, $`o : n \to \mathbb{Z}`$ an integer weight vector, and $`b \in M_n(\mathbb{C})`$. Define the shift vector $`c : n \to \mathbb{Z}`$ by
```math
c_i = \begin{cases} 2 \sum_{j \in n} |o_j| & \text{if } \varepsilon_i = 1, \\ 0 & \text{otherwise.} \end{cases}
```
The *holomorphic minor quotient* $`\mathrm{holMinors}(\varepsilon, o, b) \in \mathbb{C}`$ is the quotient of [weight minor products](../definitions/grh_weight_minors.md)
```math
\mathrm{holMinors}(\varepsilon, o, b) = \frac{m_{o + c}(b)}{m_c(b)}.
```
In Lean's complex division, this outer quotient is zero whenever $`m_c(b)=0`$, including the case $`0/0=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L178-L179)

```lean
def holMinors := letI c i := ite (ε i = 1) (2 * ∑ j, |o j|) 0
         weightMinors (fun i ↦ o i + c i) b / weightMinors c b
```
