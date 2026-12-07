---
type: definition
title: "Multiplicative order modulo $N_0$ of the class attached to $-p$"
status: draft
depends_on: [grh_data_place_of_int]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.o₀"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "53-53"
  statement_hash: "83ff8991fbd1"
  proof_hash: "7820b9b3a396"
---

## Statement

Let $`P`$ be a parameter structure, let $`D`$ be admissible data for $`P`$, and let $`p\in\mathbb N`$ be arbitrary. Write $`s`$ for the exponent of $`D`$, $`N_0`$ for the base cyclotomic parameter of $`P`$, and $`N_1=N_1(s)`$. We write $`o_0(p)`$ for the following natural number: take the [infinite place](grh_data_place_of_int.md) $`\sigma_{-p}`$ attached to the integer $`-p`$, apply the class map from the group of infinite places to $`(\mathbb Z/N_0\mathbb Z)^\times`$, and take the multiplicative order of the resulting unit.

Under the identification of the group of infinite places with $`(\mathbb Z/N_1\mathbb Z)^\times`$, the place $`\sigma_{-p}`$ corresponds to the residue class of $`-p`$ if that class is a unit, and is the identity otherwise. The class map is reduction modulo $`N_0`$, using $`N_0\mid N_1`$. Thus

```math
o_0(p)=\begin{cases}
\mathrm{ord}_{(\mathbb Z/N_0\mathbb Z)^\times}([-p]_{N_0}), & \gcd(p,N_1)=1,\\
1, & \gcd(p,N_1)\ne 1.
\end{cases}
```

Here $`\mathrm{ord}(u)`$ is the least positive integer $`k`$ such that $`u^k=1`$, with the convention $`\mathrm{ord}(u)=0`$ if no such integer exists.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L53-L53)

```lean
/-- The order o₀ of the class modulo N₀ of the infinite place named by −p; for p prime to N₁,
the order of −p in (ℤ/N₀)^×. -/
def o₀ := orderOf (P.placeClass ⟨_, rfl⟩ (D.placeOfInt (-p)))
```
