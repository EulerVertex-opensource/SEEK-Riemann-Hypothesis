---
type: definition
title: "Regarding an integer vector as a Harish-Chandra parameter for the signs ε"
status: draft
depends_on: [grh_hc_param_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "toHCParam"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "75-75"
  statement_hash: "c9183748eed2"
  proof_hash: "25f9c8e29466"
---

## Statement

An integer vector $`l`$ is regarded as a Harish-Chandra parameter for a sign vector $`\varepsilon`$, without changing it.

**Setting.** Let $`n`$ be a set; no finiteness is required.

For $`\varepsilon : n \to \mathbb{Z}^\times`$ (units of $`\mathbb{Z}`$, i.e. signs $`\pm 1`$), a [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$ is an element of

```math
(n \to \mathbb{Z}),
```

with no constraints, and this set does not depend on $`\varepsilon`$ beyond notation. The map that regards an integer vector as a Harish-Chandra parameter for $`\varepsilon`$ is

```math
\mathbb{Z}^n \longrightarrow \{\text{Harish-Chandra parameters for } \varepsilon\},
```

```math
l \longmapsto l.
```

By definition it is the identity on $`n \to \mathbb{Z}`$, and it is left silent in the notation.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L75-L75)

```lean
abbrev toHCParam (ε : n → ℤˣ) (l : n → ℤ) : HCParam ε := l
```
