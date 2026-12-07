---
type: lemma
title: "Primality of the level"
status: draft
source:
  kind: note
depends_on: [grh_log_level_target_mem_icc, grh_le_of_has_log_bound]
uses_definitions: [grh_data_n_2, grh_parameters_2, grh_data_2, grh_log_level_target]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.N_prime"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "149-149"
  statement_hash: "56d577f758e0"
  proof_hash: "12d0d104ec51"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, the [chosen level](../definitions/grh_data_n_2.md) $`N\in\mathbb N`$ is prime.

## Proof

Fix $`P`$ and $`D`$. Let $`\lambda_N`$ be the [logarithmic level target](../definitions/grh_log_level_target.md) and $`\log b`$ the stored logarithm of the scale $`b`$. [The interval bounds for the logarithmic level target](grh_log_level_target_mem_icc.md) give $`\lambda_N\in[m\log b,29m\log b]`$, with $`m`$ viewed in $`\mathbb R`$. The two applications of [the comparison by logarithmic bounds](grh_le_of_has_log_bound.md) in the definition of $`N`$ give $`100\log b\le m\log b`$ and $`29m\log b\le 2^{s}`$. Thus $`\lambda_N\in[100\log b,2^{s}]`$.

Apply the requirement of $`D`$ that every real $`U\in[100\log b,2^s]`$ admits a prime in the logarithmic window, at $`U=\lambda_N`$. It supplies a natural number $`p`$ that is prime, is congruent to $`1`$ modulo $`M_\omega(s)^2`$, and satisfies $`\log p\in[\lambda_N,\lambda_N+\sqrt{\log b}]`$, with the real square root taking the value $`0`$ for negative inputs. By definition, $`N`$ is the witness chosen from this very existence statement. Therefore $`N`$ has all three properties. The first of them is that $`N`$ is prime.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L149-L149)

```lean
/-- The level N of the data is a prime number. -/
lemma N_prime : D.N.Prime := by grind [N]
```
