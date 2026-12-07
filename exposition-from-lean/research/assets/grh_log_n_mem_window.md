---
type: lemma
title: "The logarithm of the chosen level lies in the target window"
status: draft
source:
  kind: note
depends_on: [grh_log_level_target_mem_icc, grh_le_of_has_log_bound, grh_has_log_bound_rules, grh_has_log_bound_scales]
uses_definitions: [grh_data_n_2, grh_log_level_target, grh_parameters_2, grh_data_2, grh_parameters_c, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.log_N_mem_window"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "157-158"
  statement_hash: "d06c050ea56b"
  proof_hash: "e4546cc50882"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, let $`\log b`$ be the stored logarithm of the scale $`b`$, let $`\lambda_N`$ be the [logarithmic level target](../definitions/grh_log_level_target.md), and let $`N\in\mathbb N`$ be the [chosen prime level](../definitions/grh_data_n_2.md). Then

```math
\lambda_N\le \log(N)\le \lambda_N+\sqrt{\log b}.
```

Here $`N`$ is viewed as a real number inside the logarithm. The logarithm and square root use items 3 and 5 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Fix $`P`$ and $`D`$. The [interval bounds](grh_log_level_target_mem_icc.md) for the [logarithmic level target](../definitions/grh_log_level_target.md) give $`\lambda_N\in[m\log b,29m\log b]`$, where $`m`$ is viewed as a real number.

Put $`L=\log b`$, $`X=\log x`$, and $`T=\log L`$. The power condition gives $`s\ge22`$, so $`s\le32X`$ and the scale inequalities give $`L\ge10^{12}X>0`$. The [parameter constant](../definitions/grh_parameters_c.md) $`c`$ is at least $`1`$, since its defining sum contains $`2d+6`$ and all its other terms are nonnegative. Hence the scale inequalities give $`T\ge10^{12}c\ge10^{12}`$ and $`X\ge100T`$.

The bounds for the datum give exponent $`T`$ in both directions for $`L`$ ([part 1](grh_has_log_bound_scales.md)) and upper and lower exponents $`X/2+2`$ and $`X/2`$ for $`m`$ ([part 4](grh_has_log_bound_scales.md)). The [numeral rule, part 2](grh_has_log_bound_rules.md), gives upper exponents $`100`$ and $`29`$ for the respective constants. The [product rule, part 5](grh_has_log_bound_rules.md), then gives upper exponent $`100+T`$ for $`100L`$, lower exponent $`X/2+T`$ for $`mL`$, and upper exponent $`29+(X/2+2)+T=31+X/2+T`$ for $`29mL`$. The [power rule, part 10](grh_has_log_bound_rules.md), gives lower exponent $`22(X/2)=11X`$ for $`m^{22}`$. Since $`m=2^{e+1}`$ and $`s=22(e+1)`$ for some $`e\in\mathbb N`$, we have $`m^{22}=2^s`$, so the lower exponent $`11X`$ transfers to $`2^s`$ by [part 9 of the scale bounds](grh_has_log_bound_scales.md).

Since $`X/2>100`$ and $`T\le X/100`$, the exponents satisfy

```math
100+T< X/2+T,\qquad 31+X/2+T< X+X/100<11X.
```

Applying [the comparison by logarithmic bounds](grh_le_of_has_log_bound.md) to these two pairs gives $`100L\le mL`$ and $`29mL\le2^s`$, respectively. These comparisons give $`[mL,29mL]\subseteq[100L,2^s]`$. Thus $`\lambda_N\in[100L,2^s]`$.

Apply the requirement of $`D`$ that every real $`U\in[100\log b,2^s]`$ admits a prime in the logarithmic window, at $`U=\lambda_N`$ with this membership. It asserts the existence of a natural prime $`p`$ congruent to $`1`$ modulo $`M_\omega(s)^2`$ and satisfying $`\log p\in[\lambda_N,\lambda_N+\sqrt{\log b}]`$. By definition, $`N`$ is the witness selected from this very existential statement. Since the condition supplies a witness, $`N`$ satisfies the defining conjunction by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Its final conjunct is $`\log N\in[\lambda_N,\lambda_N+\sqrt{\log b}]`$. Membership in this closed interval gives both claimed inequalities.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L157-L158)

```lean
/-- The level N satisfies λ ≤ log N ≤ λ + √(log b), where λ = `Data.logLevelTarget`.

Choice of the level prime. -/
lemma log_N_mem_window :
  .log D.N ∈ Set.Icc D.logLevelTarget (D.logLevelTarget + √D.logB) := by grind [N]
```
