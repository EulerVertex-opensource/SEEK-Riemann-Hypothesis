---
type: definition
title: "Constant for short bases"
status: draft
depends_on: []
uses_definitions: [grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.shortBasisConst"
  module: "Lib.Adelic.Transference.MassBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Transference/MassBasic.lean"
  lines: "73-73"
  statement_hash: "ad98943ff1f5"
  proof_hash: "d08b9db4f2f3"
---

## Statement

Let $`E`$ be a number field and $`n`$ a finite index set. We write $`c_{E,n}\colon\mathbb N\to\mathbb N`$ for the constant for short bases, which sends a natural number $`N`$ to
```math
c_{E,n}(N)=6N(fr)^2,
```
where $`f=\#\mathrm{Inf}(E)`$ is the number of infinite places of $`E`$, that is, the cardinality of $`V_E^\infty`$, and $`r=\#n`$ is the cardinality of $`n`$ (the rank). It is the constant appearing in the bound for short bases.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Transference/MassBasic.lean#L73-L73)

```lean
/-- The natural number 6N(fn)², f the number of infinite places of E and n the rank: the
constant in the bound for short bases. -/
noncomputable abbrev shortBasisConst N := 6 * N * (numInfPlaces E * card n) ^ 2
```
