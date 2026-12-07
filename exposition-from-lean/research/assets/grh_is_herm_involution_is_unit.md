---
type: lemma
title: "A Hermitian involution is a unit"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsHermInvolution.isUnit"
  module: "Lib.DiscreteSeries.Haar.UnitaryNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/UnitaryNorm.lean"
  lines: "36-36"
---

## Statement

Let $`n`$ be a finite index type and $`J \in M_n(\mathbb{C})`$ a Hermitian involution (meaning $`J^* = J`$ and $`J^2 = I`$). Then $`J`$ is a unit in the matrix ring $`M_n(\mathbb{C})`$.

## Proof

Since $`J^2 = J \cdot J = 1`$, $`J`$ has a two-sided inverse (itself), hence is a unit in $`M_n(\mathbb{C})`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/UnitaryNorm.lean#L36-L36)

```lean
lemma IsHermInvolution.isUnit : IsUnit J := .of_mul_eq_one _ mul_self
```
