---
type: definition
title: "K-highest vectors of integral weight"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hc_param_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "HCParam.IsKHighest"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "229-229"
---

## Statement

Let $`n`$ be a finite index type, $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment, $`l`$ a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$, and $`\rho`$ a $`\mathfrak{gl}_n(\mathbb{C})`$-module structure on a complex vector space $`M`$, with $`E_{ab} = \rho(e_{ab})`$ denoting the action of the elementary matrix $`e_{ab}`$. A vector $`x \in M`$ is *$`K`$-highest of integral weight $`\nu : n \to \mathbb{Z}`$&#8203;* (with respect to $`l`$) if:
1. $`E_{aa} x = \nu_a x`$ for every $`a \in n`$;
2. $`x`$ is compact-primitive for $`l`$, meaning $`E_{ab} x = 0`$ whenever $`\varepsilon_a = \varepsilon_b`$ and $`l_b < l_a`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L229-L229)

```lean
def HCParam.IsKHighest (ν : n → ℤ) x := (∀ a, ρ.E a a x = (ν a : ℂ) • x) ∧ ρ.IsCompactPrimitive l x
```
