---
type: definition
title: "The character on the big space for the j-th lift"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_data_tame_char, grh_lift_char, grh_upsilon_u1, grh_data_t, grh_data_k, grh_aut_char, grh_lift_index]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.bigChar"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "121-121"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), $`D`$ an [admissible datum](grh_data_2.md) over $`P`$, $`\vartheta`$ a [tame character](grh_data_tame_char.md) of $`D`$ and $`j`$ a [lift index](grh_lift_index.md) of $`D`$, so $`j\in\mathbb N`$ and $`1\le j\le m`$, where $`m`$ is the number of lifts of $`D`$. Let $`t`$ be the [natural number](grh_data_t.md) $`t`$ and $`k`$ the [column rank](grh_data_k.md) of $`D`$, and put
```math
e_j=j+\Bigl\lfloor\frac{(t+k)\mathbin{\dot{-}} 1}{2}\Bigr\rfloor\in\mathbb N ,
```
with $`a\mathbin{\dot{-}} b=\max(a-b,0)`$. The big character of $`D`$ at $`(\vartheta,j)`$ is the [character of the norm-one adeles](grh_aut_char.md)
```math
\beta_{\vartheta,j}=\mu^0_{\vartheta,j}\,\upsilon_{U(1)}^{\,e_j},
```
where $`\mu^0_{\vartheta,j}`$ is the [lift character](grh_lift_char.md) of $`D`$ at $`(\vartheta,j)`$ and $`\upsilon_{U(1)}`$ is the [restricted splitting character](grh_upsilon_u1.md); products and powers are pointwise.

## Formalization

```lean
abbrev bigCharExp := j + (D.t + D.k - 1) / 2

abbrev bigChar := D.liftChar ϑ j * upsilonU1 ^ bigCharExp j
```
