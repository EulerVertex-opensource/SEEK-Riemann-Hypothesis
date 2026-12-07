---
type: definition
title: "Carrier character of a lift"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_lift_index, grh_mu_flat, grh_upsilon_u1, grh_data_h, grh_data_e]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.carrierChar"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "115-115"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$ and a [lift index](../definitions/grh_lift_index.md) $`j`$ ($`1\le j\le m`$), the carrier character is the automorphic character of $`U(1)`$ given by
```math
\mu^\flat \cdot \upsilon^{\,m + j + \lfloor (t+k-1)/2\rfloor - j h},
```
where $`\mu^\flat`$ is the [flat character](../definitions/grh_mu_flat.md) and $`h`$ is the [gap parameter](../definitions/grh_data_h.md) of $`D`$. To specify $`\upsilon`$, let $`P`$ be the parameters of $`D`$ and $`s`$ its exponent. The [CM field attached](grh_data_e.md) to $`D`$ is $`E=E(P,s)`$, the field of $`\mu^\flat`$. Equip $`E`$ with the CM type used for $`\mu^\flat`$ and the [Weil datum fixed](../assets/grh_gap_inst_weil_data_e.md) for $`P`$ and $`s`$. Then $`\upsilon`$ is the [restriction of its splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md).
Here $`t=5r`$ and $`k=\max(r+1-m,0)`$, with $`r`$ the row rank of $`D`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L115-L115)

```lean
def carrierChar := D.muFlat * upsilonU1 ^ (↑(D.m + bigCharExp j) - j * D.h : ℤ)
```
