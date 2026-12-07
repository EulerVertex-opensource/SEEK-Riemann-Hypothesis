---
type: definition
title: "Additive index of the intersection in the second submodule"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "submoduleIndex"
  module: "Lib.General.LinearAlgebra.AdelicRingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/AdelicRingDefs.lean"
  lines: "56-57"
---

## Statement

Let $`A`$ be a commutative ring, $`R \subseteq A`$ a subring, $`m`$ an index type, and $`M, M' \subseteq A^m`$ two $`R`$-submodules. The *submodule index* $`\mathrm{submoduleIndex}(M, M') \in \mathbb{N}`$ is the relative additive subgroup index
```math
[M' : M \cap M']
```
(`AddSubgroup.relIndex`), which is $`0`$ when the index is infinite.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/AdelicRingDefs.lean#L56-L57)

```lean
noncomputable abbrev submoduleIndex (M M' : Submodule R (m → A)) :=
  M.toAddSubgroup.relIndex M'.toAddSubgroup
```
