---
type: definition
title: "Chosen prime level"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_parameters_m_omega, grh_log_level_target]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.N"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "145-146"
  statement_hash: "7777e1b45822"
  proof_hash: "c2fd5b34728b"
uses_definitions: [grh_parameters_c, grh_formalization_conventions]
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$, we write $`N\in\mathbb N`$ for a fixed chosen prime in the prescribed congruence class and logarithmic window:
```math
N\in\left\{p\in\mathbb N:\ p\text{ is prime},\quad p\equiv1\pmod{M_\omega^2},\quad \lambda_N\le\log p\le\lambda_N+\sqrt{\log b}\right\},
```
where $`M_\omega=(N_0d)^{s+6}`$ is the [residue-character order parameter](grh_parameters_m_omega.md), $`\log b`$ is the stored logarithm of the scale $`b`$, and $`\lambda_N`$ is the [logarithmic level target](grh_log_level_target.md).
Write $`X=\log x`$, $`B=\log b`$, and $`L=\log B`$. In the [parameter constant](grh_parameters_c.md) $`c`$, the term supplied by the [jet-conjugate generator theorem](../assets/grh_exists_is_jet_conjugate_generator.md) is a natural number for the given admissible parameters $`P`$, and the remaining terms added to $`N_0`$ are nonnegative. Thus $`c\ge N_0\ge18480`$, since $`N_0`$ is a positive multiple of $`18480`$. The datum's scale inequalities give $`X\ge100L\ge10^{14}c`$ and $`B\ge10^{12}X>0`$.

The [scale bounds, parts 1 and 4](../assets/grh_has_log_bound_scales.md) give exponent $`L`$ for $`B`$ in both directions and upper and lower exponents $`X/2+2`$ and $`X/2`$ for $`m`$, respectively. The [numeral bound, part 2](../assets/grh_has_log_bound_rules.md) gives upper exponents $`100`$ and $`29`$ for the corresponding constants. Using the [product rule, part 5](../assets/grh_has_log_bound_rules.md), the upper exponent for $`100B`$ is $`100+L`$, the lower exponent for $`mB`$ is $`X/2+L`$, and the upper exponent for $`29mB`$ is $`29+(X/2+2)+L`$. The [power rule, part 10](../assets/grh_has_log_bound_rules.md) gives lower exponent $`22(X/2)=11X`$ for $`m^{22}`$. The datum has $`m=2^{e+1}`$ and $`s=22(e+1)`$ for some $`e\in\mathbb N`$, so this is also a lower exponent for $`2^s`$ by the [scale bounds, part 9](../assets/grh_has_log_bound_scales.md).

Since $`X\ge10^{14}c`$ and $`L\le X/100`$, the required strict exponent comparisons are
```math
100+L< X/2+L,\qquad 31+X/2+L\le31+51X/100<11X.
```
The [weak logarithmic comparison](../assets/grh_le_of_has_log_bound.md) yields $`100B\le mB`$ and $`29mB\le2^s`$. For the admissible datum $`D`$, [the interval bounds for the logarithmic level target](../assets/grh_log_level_target_mem_icc.md) then give
```math
\lambda_N\in[mB,29mB]\subseteq[100B,2^s].
```
Thus the short-window prime condition of admissible data supplies a witness at $`U=\lambda_N`$, and the selected $`N`$ satisfies the displayed prime, congruence, and window conditions by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The logarithm is the real logarithm of the natural number viewed in $`\mathbb R`$, both interval endpoints are included, and the square root is the real square root of item 5 of the [total-function conventions](../definitions/grh_formalization_conventions.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L145-L146)

```lean
def N := (D.exists_prime_window _
  (Set.Icc_subset_Icc D.le_of_hasLogBound D.le_of_hasLogBound D.logLevelTarget_mem_Icc)).choose
```
