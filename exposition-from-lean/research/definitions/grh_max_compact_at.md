---
type: definition
title: "Integral adelic unitary subgroup supported at a finite place and its conjugate"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_kf, grh_supported_on]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "maxCompactAt"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "22-22"
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite index set, and $`w`$ a finite place of $`E`$. The integral subgroup supported at $`w`$ and its conjugate in the finite adelic unitary group $`G_f(E,n)`$ is the intersection
```math
K_f(E,n) \cap G_f(E,n)_{\{w\}},
```
where $`K_f(E,n)`$ is the [standard integral subgroup](grh_kf.md) and $`G_f(E,n)_{\{w\}}`$ is the [subgroup of elements supported](grh_supported_on.md) at $`\{w\}`$ (that is, elements whose components away from $`w`$ and its conjugate $`\bar w`$ are equal to $`1`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L22-L22)

```lean
noncomputable abbrev maxCompactAt := Kf .. ⊓ supportedOn n {w}
```
