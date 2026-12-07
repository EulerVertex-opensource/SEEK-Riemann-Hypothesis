---
type: lemma
title: "Divisibility of $M_\\omega$ by $N_1d$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_n1, grh_parameters_m_omega, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.N₁_mul_d_dvd_M_omega"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "71-72"
  statement_hash: "c6023c87fe5f"
  proof_hash: "e196f98d4924"
---

## Statement

Let $`N_0,d\in\mathbb N`$ satisfy $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, define
```math
N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s,
\qquad M_\omega=(N_0d)^{s+6},
```
where $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ for $`s=0`$; these are $`N_1`$ [↗](../definitions/grh_parameters_n1.md) and $`M_\omega`$ [↗](../definitions/grh_parameters_m_omega.md). Then $`N_1d\mid M_\omega`$ in $`\mathbb N`$.

## Proof

Set $`k=s+5`$. Since $`\lfloor\log_3 s\rfloor\le s`$, we have $`\lfloor\log_3 s\rfloor+5\le k`$. Since $`s\le k`$ as well, $`3^{\lfloor\log_3 s\rfloor+5}`$ divides $`3^k`$ and $`2^s`$ divides $`2^k`$. In each case the quotient is the same base raised to the difference of the exponents. Multiplying these divisibilities gives
```math
3^{\lfloor\log_3 s\rfloor+5}2^s\mid 3^k2^k=6^k.
```
Since $`18480=6\cdot3080`$ and $`18480\mid N_0`$, we have $`6\mid N_0d`$. Raising the corresponding factorization to the $`k`$th power gives $`6^k\mid (N_0d)^k`$. By transitivity and multiplication of both sides by $`N_0d`$, we obtain
```math
N_1d=(N_0d)3^{\lfloor\log_3 s\rfloor+5}2^s
\mid (N_0d)(N_0d)^k=(N_0d)^{s+6}=M_\omega.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L71-L72)

```lean
/-- The number N₁d divides M_ω = `Parameters.Mω`, for every exponent s. -/
lemma N₁_mul_d_dvd_M_omega {P s} : N₁ P s * P.d ∣ P.Mω s := by grw [mul_right_comm, towerDeg,
  Nat.log_le_self, Mω, s.le_add_right, ← mul_pow, (by grind : 3 * 2 ∣ P.N₀ * _), ← pow_succ']
```
