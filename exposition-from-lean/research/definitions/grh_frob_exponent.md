---
type: definition
title: "Shifted exponent family"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.frobExponent"
  module: "New.Lift.HodgeExpansion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/HodgeExpansion.lean"
  lines: "96-98"
  statement_hash: "b65257e57188"
  proof_hash: "ad072018b9b2"
---

## Statement

Given a shift $`l\in\mathbb N`$, an integer $`n\in\mathbb Z`$, and an exponent family $`c\colon\mathbb N\to\mathbb Z\to\mathbb Z`$, we write $`c^{(l,n)}`$ for the shifted family, defined by the following formula for every level $`a\in\mathbb N`$ and every index $`u\in\mathbb Z`$.

```math
c^{(l,n)}(a,u)=
\begin{cases}
n & \text{if } a< l,\\
c(a-l,u) & \text{if } a\ge l.
\end{cases}
```

In the second branch, $`a-l`$ is an ordinary nonnegative difference. In particular, at level $`a=l`$ the value is $`c(0,u)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/HodgeExpansion.lean#L96-L98)

```lean
/-- The family of exponents c shifted by l levels: the value at (a, u) is n for a < l and c(a −
l, u) for a ≥ l. -/
@[simp] abbrev frobExponent l (n : ℤ) (c : ℕ → ℤ → ℤ) a u := ite (a < l) n (c (a - l) u)
```
