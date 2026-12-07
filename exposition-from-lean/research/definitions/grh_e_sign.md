---
type: definition
title: "Sign-dependent endpoints for the signed line pairs"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.eSign"
  module: "New.Rows.Separation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Separation.lean"
  lines: "44-44"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$ with lift count $`m`$ and a sign $`s\in\mathbb Z^\times`$, the sign-dependent endpoint $`e_s`$ is the natural number
```math
e_s = \begin{cases} m & \text{if } s = +1, \\ \lfloor m/2 \rfloor & \text{if } s = -1. \end{cases}
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/Separation.lean#L44-L44)

```lean
def Data.eSign {P} (D : Data P) (s : ℤˣ) := ite (s = 1) D.m (D.m / 2)
```
