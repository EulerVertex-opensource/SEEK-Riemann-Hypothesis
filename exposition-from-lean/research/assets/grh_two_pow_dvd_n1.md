---
type: lemma
title: "Divisibility of $N_1(s)$ by $2^{s+1}$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_n1, grh_parameters_2, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.two_pow_dvd_N₁"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "193-194"
  statement_hash: "7d548eacde04"
  proof_hash: "fe32eaf8b48e"
---

## Statement

Let $`P=(N_0,d)`$ be a pair of natural numbers such that $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, let $`c(s)=5`$ if $`s=0`$ and $`c(s)=\lfloor\log_3 s\rfloor+5`$ if $`s\ge 1`$. Then $`2^{s+1}\mid N_1(s)`$, where $`N_1(s)=N_0\bigl(3^{c(s)}2^s\bigr)`$.

## Proof

Fix $`P`$ and $`s`$ as above. Since $`18480\mid N_0`$, there is a natural number $`k`$ with $`N_0=18480k=2(9240k)`$. By associativity and commutativity of multiplication and the identity $`2^{s+1}=2^s\cdot 2`$,

```math
N_1(s)=2(9240k)\,3^{c(s)}2^s=2^{s+1}\bigl(9240k\,3^{c(s)}\bigr).
```

The factor in parentheses is a natural number, so it witnesses the claimed divisibility.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L193-L194)

```lean
/-- For every natural number s, the power 2^(s+1) divides N₁ = 3^c 2^s N₀. -/
lemma Parameters.two_pow_dvd_N₁ : 2 ^ (s + 1) ∣ P.N₁ s := by grind [Parameters, towerDeg,
  mul_dvd_mul, dvd_mul_left]
```
