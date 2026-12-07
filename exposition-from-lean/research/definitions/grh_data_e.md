---
type: definition
title: "The CM field attached to admissible data D"
status: draft
depends_on: [grh_data_2, grh_parameters_e]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.E"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "62-62"
  statement_hash: "e054a9bb28e0"
  proof_hash: "512b968e1798"
uses_definitions: []
---

## Statement

For an [admissible datum](grh_data_2.md) $`D`$ over an admissible parameter pair $`P`$, with exponent $`s`$, we write $`E`$ for the field $`E_s`$ that $`P`$ attaches to $`s`$, the [cyclotomic splitting field over the parameter quadratic field](grh_parameters_e.md).

Scope and conventions: $`P`$ is fixed and $`D`$ is an admissible datum over $`P`$. By definition,

```math
E := E_s .
```

The definition also records that $`E`$ is a number field, has characteristic zero, and is a CM field. Spelled out:

```math
[E:\mathbb{Q}]<\infty,\qquad \mathrm{char}\,E=0,\qquad E\ \text{is totally complex and is a quadratic extension of its maximal real subfield}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L62-L62)

```lean
@[reducible] def E := P.E D.s deriving NumberField, CharZero, IsCMField
```
