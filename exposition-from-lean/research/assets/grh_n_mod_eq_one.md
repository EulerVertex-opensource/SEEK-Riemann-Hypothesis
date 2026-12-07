---
type: lemma
title: "The chosen level is congruent to one modulo the cyclotomic conductor"
status: draft
source:
  kind: note
depends_on: [grh_n1_mul_d_dvd_m_omega, grh_log_level_target_mem_icc, grh_le_of_has_log_bound]
uses_definitions: [grh_data_n_2, grh_cyclo_conductor, grh_parameters_2, grh_log_level_target, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.N_modEq_one"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "151-152"
  statement_hash: "61ec81064377"
  proof_hash: "55adc9dba590"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`s`$ be the tower exponent of $`D`$, let $`N\in\mathbb N`$ be the [chosen prime level](../definitions/grh_data_n_2.md), and let $`N_1d=N_1(s)\,d\in\mathbb N`$ be the [cyclotomic conductor](../definitions/grh_cyclo_conductor.md) of $`D`$. Then

```math
N\equiv 1\pmod {N_1d}.
```

Congruence means equality of natural-number remainders, with $`a\bmod 0=a`$.

## Proof

Let $`m`$ be the natural number $`m`$ of $`D`$, let $`\log b`$ be the stored logarithm of the scale $`b`$, let $`\lambda_N`$ be the [logarithmic level target](../definitions/grh_log_level_target.md), and write $`M=M_\omega(s)`$. The [interval bounds for the logarithmic level target](grh_log_level_target_mem_icc.md) give $`\lambda_N\in[m\log b,29m\log b]`$, with $`m`$ viewed as a real number. In the definition of $`N`$, the two applications of [the comparison of logarithmic bounds](grh_le_of_has_log_bound.md) give $`100\log b\le m\log b`$ and $`29m\log b\le 2^s`$, respectively. Thus $`\lambda_N\in[100\log b,2^s]`$. Applying the prime-window condition in the definition of the [admissible datum](../definitions/grh_data_2.md) $`D`$ at $`U=\lambda_N`$ gives a natural prime congruent to $`1`$ modulo $`M^2`$ whose logarithm lies in $`[\lambda_N,\lambda_N+\sqrt{\log b}]`$. By definition, $`N`$ is the witness chosen from this existence statement, so $`N\bmod M^2=1\bmod M^2`$.

By [the divisibility](grh_n1_mul_d_dvd_m_omega.md) $`N_1d\mid M_\omega`$, $`N_1d\mid M`$. Hence $`N_1d\mid M^2`$, since $`M=N_1d\,k`$ for some $`k\in\mathbb N`$ and $`M^2=N_1d\,(kM)`$. If $`N_1d=0`$, then $`M=0`$, and the equality of remainders modulo $`M^2`$ gives $`N=1`$ by the remainder convention. If $`N_1d>0`$, then $`M>0`$, since $`M=0`$ would force $`N=1`$, contrary to the primality of $`N`$. Let $`r`$ be the common remainder of $`N`$ and $`1`$ modulo $`M^2`$. The division algorithm gives $`N=M^2q_N+r`$ and $`1=M^2q_1+r`$ for natural numbers $`q_N,q_1`$. Both multiples of $`M^2`$ are multiples of $`N_1d`$, so both $`N`$ and $`1`$ have remainder $`r\bmod N_1d`$ modulo $`N_1d`$. This proves the congruence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L151-L152)

```lean
lemma N_modEq_one : D.N ≡ 1 [MOD D.cycloConductor] := by grind [N, ModEq.of_dvd,
  N₁_mul_d_dvd_M_omega, sq]
```
