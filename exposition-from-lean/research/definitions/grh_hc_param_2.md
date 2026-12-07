---
type: definition
title: "Harish-Chandra parameter type indexed by a sign family"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HCParam"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "72-72"
  statement_hash: "801b699aa1f2"
  proof_hash: "5bbc46bc0988"
---

## Statement

A Harish-Chandra parameter for a sign family $`\varepsilon`$ is an integer-valued function $`l`$ on the index set $`n`$; the definition does not otherwise depend on $`\varepsilon`$.

**Definition.** Let $`n`$ be a set and let $`\varepsilon : n \to \mathbb{Z}^{\times}`$ be a function into the units of $`\mathbb{Z}`$, i.e. into $`\{1,-1\}`$. A Harish-Chandra parameter for $`\varepsilon`$ is an element $`l`$ of

```math
(n \to \mathbb{Z}) = \mathbb{Z}^{n}.
```

**Conventions.** The sign family $`\varepsilon`$ does not occur in the definition. It only fixes the signature $`\varepsilon`$ with which the parameter is associated. No condition such as regularity, dominance or compatibility with $`\varepsilon`$ is imposed. No finiteness of $`n`$ is assumed in the definition itself.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L72-L72)

```lean
abbrev HCParam {n : Type*} (_ : n → ℤˣ) := n → ℤ
```
