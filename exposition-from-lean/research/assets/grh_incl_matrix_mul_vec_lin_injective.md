---
type: lemma
title: "Injectivity of matrix multiplication induced by an embedding"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_incl_matrix]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "inclMatrix_mulVecLin_injective"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "183-184"
---

## Statement

Let $`S`$ and $`n`$ be finite index sets, let $`\iota : S \hookrightarrow n`$ be an injection, and let $`k`$ be a field. Then the linear map $`v \mapsto \mathrm{inclMatrix}_k(\iota) v`$ induced by the [inclusion matrix](../definitions/grh_incl_matrix.md) $`\mathrm{inclMatrix}_k(\iota) \in M_{n \times S}(k)`$ is injective.

## Proof

Left multiplication by a matrix is injective if and only if its columns are linearly independent. The columns of $`\mathrm{inclMatrix}_k(\iota)`$ are the standard basis vectors indexed by $`\iota(s)`$ for $`s \in S`$, obtained by composing the linearly independent columns of the identity matrix $`I_n`$ with the injection $`\iota`$, hence they are linearly independent.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L183-L184)

```lean
lemma inclMatrix_mulVecLin_injective k [Field k] : (⇑(inclMatrix k ι).mulVecLin).Injective :=
  mulVec_injective_iff.2 ((linearIndependent_cols_of_isUnit isUnit_one).comp ι ι.2)
```
