---
type: definition
title: "Row indices for the basis of $Y_0$"
status: draft
depends_on: [grh_data_shape, grh_parameters_2, grh_data_2, grh_data_x]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.RowIndex"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "267-267"
  statement_hash: "680b43ea5274"
  proof_hash: "4f7b0fcfd586"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and let $`D`$ be [admissible data](grh_data_2.md) for $`P`$. Write $`m`$ for the number of theta lifts of $`D`$, $`n_0=k`$ for its rank at stage zero, and $`\varrho=\max\{\lfloor m/2\rfloor-1,0\}`$. For $`q\in\mathbb N`$, let $`\mathrm{Fin}(q)=\{i\in\mathbb N:i< q\}`$, and write $`\sqcup`$ for tagged disjoint union. The [basis index set](grh_data_x.md) of $`X_0`$ is $`I_{X_0}=\mathrm{Fin}(\max\{n_0-1,0\})\sqcup\{e\}`$, where the singleton tag $`e`$ is the distinguished last basis index of $`X_0`$. We write $`I_Y`$ for the set of row indices, defined by

```math
I_Y=\mathrm{Fin}(\varrho)\sqcup\bigl((I_{X_0}\sqcup\{z\})\sqcup\mathrm{Fin}(\varrho)\bigr).
```

The first and last copies of $`\mathrm{Fin}(\varrho)`$ label the basis vectors $`e_1,\ldots,e_\varrho`$ and $`e_1^*,\ldots,e_\varrho^*`$, respectively, with index $`i`$ labeling vector number $`i+1`$. The middle part contains the indices of $`X_0`$ and one additional tag for the vector $`z`$. The type is finite and has decidable equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L267-L267)

```lean
/-- The basis index set of Y₀: e₁, …, e_ϱ, the indices of X₀, the middle vector z, and e*₁, …,
e*_ϱ. -/
@[reducible] def RowIndex := D.shape.BesselIndex deriving DecidableEq, Fintype
```
