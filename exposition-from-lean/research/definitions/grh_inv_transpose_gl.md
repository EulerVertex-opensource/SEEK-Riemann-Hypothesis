---
type: definition
title: "Inverse-transpose automorphism of the general linear group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "invTransposeGL"
  module: "Lib.General.LinearAlgebra.ColumnLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ColumnLattices.lean"
  lines: "109-110"
---

## Statement

Let $`R`$ be a commutative ring and $`n`$ a finite index type. The *inverse-transpose automorphism* $`\mathrm{invTransposeGL} : \mathrm{GL}_n(R) \xrightarrow{\sim} \mathrm{GL}_n(R)`$ is the involutive group automorphism
```math
g \longmapsto (g^{-1})^T = (g^T)^{-1}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ColumnLattices.lean#L109-L110)

```lean
noncomputable def invTransposeGL :=
  (⟨.mk (transposeGL ·⁻¹) (transposeGL ·⁻¹), by simp [← val_inj]⟩ : GL n R ≃* _)
```
