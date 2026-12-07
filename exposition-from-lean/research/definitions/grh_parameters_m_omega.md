---
type: definition
title: "The residue-character order parameter"
status: draft
depends_on: [grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.Mω"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "68-68"
  statement_hash: "4995bac47c9d"
  proof_hash: "98fa25c698c1"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) with natural numbers $`N_0`$ and $`d`$ such that $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, we write $`M_\omega=M_\omega(P,s)`$ for the natural number
```math
M_\omega(P,s)=(N_0d)^{s+6}.
```
The definition also records that $`M_\omega(P,s)\neq 0`$. Indeed, $`N_0\mid 2(d+1)`$ with $`2(d+1)>0`$ forces $`N_0>0`$, and $`d>0`$ by primality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L68-L68)

```lean
/-- The natural number M_ω = (N₀d)^(s+6); it is the order of the residue characters ω_w at the
chosen places. -/
def Mω := (P.N₀ * P.d) ^ (s + 6) deriving NeZero
```
