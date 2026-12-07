---
type: lemma
title: "A finite place above the level prime and its conjugate are both unchosen"
status: draft
source:
  kind: note
depends_on: [grh_is_chosen_iff, grh_nat_lt_of_has_log_bound, grh_q_eq_g, grh_n_mod_eq_one, grh_q_eq_of_mod_eq_one]
uses_definitions: [grh_data_n_2, grh_is_chosen, grh_parameters_2, grh_data_2, grh_log_level_target]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.not_isChosen_of_N_mem"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "157-159"
  statement_hash: "bbc81ab968c0"
  proof_hash: "c32e76524058"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`N\in\mathbb N`$ be its [level prime](../definitions/grh_data_n_2.md). Let $`E`$ be the CM field of $`D`$, and let $`w`$ be a finite place of $`E`$, viewed as a nonzero prime ideal $`\mathfrak p_w`$ of $`\mathcal O_E`$. Write $`w^*`$ for the place obtained by pulling back $`\mathfrak p_w`$ under complex conjugation. A place is [chosen](../definitions/grh_is_chosen.md) if its ideal contains the complex conjugate of the image of the level element $`\pi_G`$ of $`D`$ under $`\mathcal O_K\to\mathcal O_E`$, where $`K`$ is the quadratic field of $`P`$. If the natural-number image of $`N`$ in $`\mathcal O_E`$ belongs to $`\mathfrak p_w`$, then neither $`w`$ nor $`w^*`$ is chosen.

## Proof

Write $`L_X=\log x`$, $`L_1=\log x_1`$, and $`L_B=\log b`$ for the stored logarithms of the scales of $`D`$, and let $`m`$ be its number of theta lifts and $`s`$ its exponent. First we show that $`g_i< N`$ for every $`i\in\{0,1\}`$, where $`g_0,g_1`$ are the two auxiliary primes of $`D`$. The power condition on $`m`$ in the definition of admissible data gives $`s=22(e+1)`$ for some $`e\in\mathbb N`$, so $`s\ge 22`$. The bound $`s\le32\log x`$ and the scale inequalities give

```math
L_X\ge 22/32,\qquad L_1\ge 10^6L_X\ge 687500,\qquad L_B\ge 10^6L_1>0.
```

In particular $`L_1>\exp(1)`$, so $`\log L_1>1`$. Using the scale inequalities again gives

```math
L_X\ge 100\log L_B\ge 600\log L_1>600.
```

The lower endpoint of the size interval for $`m`$ now yields $`m\ge \exp(L_X/2)>11`$, since $`\exp(300)\ge 1+300`$.

Let $`\lambda=\lambda_N`$ be the [logarithmic level target](../definitions/grh_log_level_target.md). By definition, $`N`$ is the witness of the existence of a prime in a logarithmic window at $`U=\lambda`$, with membership in the required interval certified in the definition. Thus $`N`$ is prime and $`\log N\ge\lambda`$. The lower endpoint in the bounds $`m\log b\le\lambda_N\le 29\,m\log b`$ for the [logarithmic level target](../definitions/grh_log_level_target.md) gives $`\lambda\ge mL_B`$. By the upper endpoint of the size interval $`b^{10}\le g_i\le b^{11}`$ and positivity of $`L_B`$, we obtain, for every $`i\in\{0,1\}`$,

```math
g_i\le \exp(11L_B)<\exp(mL_B)\le\exp(\log N)=N.
```

Here the comparisons are in $`\mathbb R`$ and imply the same strict inequality in $`\mathbb N`$. The last equality uses the positivity of the prime $`N`$.

For a finite place $`v`$, write $`q(v)`$ for the cardinality of its residue field. The [congruence of the chosen level modulo the cyclotomic conductor](grh_n_mod_eq_one.md) is $`N\equiv 1\pmod{N_1(s)d}`$. Since $`N`$ is prime and its image belongs to $`\mathfrak p_w`$, the [residue field size at primes congruent to one modulo](grh_q_eq_of_mod_eq_one.md) $`N_1d`$ gives $`q(w)=N`$. Since complex conjugation preserves the norm of a finite place, $`q(w^*)=q(w)=N`$.

Take $`v`$ to be either $`w`$ or $`w^*`$. If $`v`$ were chosen, then, since [every chosen finite place lies above one of the two specified primes](grh_is_chosen_iff.md), there would be an index $`i\in\{0,1\}`$ such that the image of $`g_i`$ belongs to $`\mathfrak p_v`$. By the [absolute norm of a finite place above a designated prime](grh_q_eq_g.md), this gives $`q(v)=g_i`$, contradicting $`q(v)=N`$ and $`g_i< N`$. Applying this argument to both places proves the conjunction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L157-L159)

```lean
lemma not_isChosen_of_N_mem {w} : ↑D.N ∈ w.1 → ¬D.IsChosen w ∧ ¬D.IsChosen (star w) := by
  grind [isChosen_iff, (D.nat_lt_of_hasLogBound.ne : D.g _ ≠ D.N), q_eq_g,
    P.q_eq_of_modEq_one D.N_modEq_one, q_star]
```
