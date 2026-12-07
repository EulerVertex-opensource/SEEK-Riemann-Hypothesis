---
type: lemma
title: "Closed interval bound for rounding up to a multiple of $N_1$"
status: draft
source:
  kind: note
depends_on: [grh_has_log_bound_pos]
uses_definitions: [grh_has_log_lower, grh_round_up, grh_data_n1, grh_parameters_2, grh_data_2, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.roundUp_mem_Icc"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "169-171"
  statement_hash: "d928b22018bf"
  proof_hash: "0ddc2f20bce1"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, and all $`F,\ell\in\mathbb R`$, assume $`e^\ell\le F`$, that is, $`F`$ has the [logarithmic lower bound](../definitions/grh_has_log_lower.md) $`\ell`$. Let $`N_1=N_1(P,s)\in\mathbb N`$ be the [natural number](../definitions/grh_data_n1.md) $`N_1`$ attached to $`D`$, where $`s`$ is the tower exponent of $`D`$. [Rounding up](../definitions/grh_round_up.md) sends $`F`$ to $`N_1\lceil F/N_1\rceil`$, the product of $`N_1`$ and $`\lceil F/N_1\rceil_+`$, where the quotient is real and $`\lceil t\rceil_+`$ is the least natural number at least $`t`$. Then $`N_1\lceil F/N_1\rceil`$, viewed as a real number, belongs to the closed interval $`[F,F+N_1]`$, with $`N_1`$ viewed as a real number in the endpoint.

## Proof

Since $`0< e^\ell\le F`$, we have $`F>0`$, as recorded by [positivity under a logarithmic lower bound](grh_has_log_bound_pos.md). By definition, $`N_1=N_0\cdot 3^{\lfloor\log_3s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](../definitions/grh_tower_deg.md). Both factors are nonzero natural numbers, so $`N_1`$, viewed as a real number $`n`$, is positive.

Set $`t=F/n`$ and $`k=\lceil t\rceil_+`$. Then $`t>0`$. By the defining property of the natural ceiling, $`t\le k`$. Also $`k\ge 1`$, since $`k=0`$ would contradict $`t>0`$. The natural number $`k-1`$ is smaller than $`k`$, so minimality gives $`k-1< t`$, hence $`k< t+1`$.

Multiplying by $`n>0`$ preserves the inequalities. Since $`n\ne 0`$, we obtain
```math
F=nt\le nk< n(t+1)=F+n.
```
Here $`nk`$ is $`N_1\lceil F/N_1\rceil`$ viewed as a real number. Weakening the strict upper bound gives membership in $`[F,F+n]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L169-L171)

```lean
/-- If the real number F satisfies exp(l) ≤ F for some real l, so that F > 0, then the rounded
value N₁⌈F/N₁⌉ (`Data.roundUp`) lies in the closed interval [F, F + N₁]. -/
lemma roundUp_mem_Icc [D.HasLogLower F l] : ↑(D.roundUp F) ∈ Icc F (F + D.N₁) := by
  simp [roundUp]; grw [ceil_lt_add_one (HasLogBound.pos D).le, ← le_ceil]
  simp [mul_add, mul_div_cancel₀, ne]
```
