---
type: definition
title: "Cohomology as Ext of presheaves of abelian groups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "H"
  module: "Lib.Cohomology.Etale.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cohomology/Etale/Defs.lean"
  lines: "57-57"
---

## Statement

Let $`C`$ be a category (with objects in $`\mathrm{Type} 1`$ and morphisms in $`\mathrm{Type} 0`$), let $`N, F : C \to \mathbf{Ab}`$ be covariant functors from $`C`$ to the category of abelian groups (in universe $`1`$), and let $`n \in \mathbb{N}`$. The *cohomology group* $`H(N, F, n)`$ is defined as the $`\mathrm{Ext}`$-group
```math
\mathrm{Ext}^n_{\mathrm{Fun}(C, \mathbf{Ab})}(N, F)
```
in the functor category $`C \to \mathbf{Ab}`$ (valued in universe $`2`$). When $`N = \mathbb{Z}[Y]`$ is the free abelian group functor on a set-valued functor $`Y`$, this gives the cohomology $`H^n(Y, F)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cohomology/Etale/Defs.lean#L57-L57)

```lean
abbrev H := Ext N F n
```
