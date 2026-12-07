---
type: definition
title: "Additive denominator index"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "denomIndex"
  module: "Lib.General.LinearAlgebra.AdelicRingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/AdelicRingDefs.lean"
  lines: "94-94"
  statement_hash: "2634727d1f7e"
  proof_hash: "8de825524ca6"
---

## Statement

Let $`A`$ be a commutative ring, let $`R'`$ be a subring of $`A`$, and let $`a\in A`$. Define the additive subgroup

```math
H_a=\{r\in R'\mid ar\in R'\}
```

of the additive group of $`R'`$; we write $`H_a=R'\cap a^{-1}R'`$, where $`a^{-1}R'=\{x\in A\mid ax\in R'\}`$ (so $`a`$ need not be invertible). We write $`[R':R'\cap a^{-1}R']\in\mathbb N`$ for the denominator index of $`a`$: the number of cosets in the additive quotient $`R'/H_a`$ if that quotient is finite, and $`0`$ if the quotient is infinite.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/AdelicRingDefs.lean#L94-L94)

```lean
/-- The denominator of a: the index [R : R ∩ a⁻¹R] in R of the additive group of the r ∈ R with
ar ∈ R. -/
noncomputable def denomIndex a := (R'.toAddSubgroup.comap (.mulLeft a)).relIndex R'.toAddSubgroup
```
