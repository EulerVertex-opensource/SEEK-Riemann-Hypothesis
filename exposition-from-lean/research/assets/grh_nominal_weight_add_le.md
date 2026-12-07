---
type: lemma
title: "Upper bound for the nominal weight plus the forty-second power of the scale"
status: draft
source:
  kind: note
depends_on: [grh_nominal_weight_mem_icc, grh_round_up_mem_icc, grh_le_of_has_log_bound, grh_has_log_bound_scales, grh_has_log_bound_rules]
uses_definitions: [grh_nominal_weight, grh_data_x_2, grh_data_b, grh_parameters_2, grh_data_2, grh_data_n1, grh_data_e, grh_parameters_c, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.nominalWeight_add_le"
  module: "New.Data.Weights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Weights.lean"
  lines: "25-27"
  statement_hash: "5e0da0f16500"
  proof_hash: "3f52109477a8"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, write $`x=\exp(\log x)`$ for the [scale](../definitions/grh_data_x_2.md) $`x`$, $`x_1=\exp(\log x_1)`$, and $`b=\exp(\log b)`$ for the [scale](../definitions/grh_data_b.md) $`b`$. Let $`a`$ be the least natural multiple of the [natural number](../definitions/grh_data_n1.md) $`N_1`$ attached to $`D`$ at least $`xb`$. For every infinite place $`\sigma\in\Phi`$ of the [cyclotomic field](../definitions/grh_data_e.md) $`E`$ of $`D`$, the [nominal weight](../definitions/grh_nominal_weight.md) $`w^{\mathrm{nom}}(\sigma)`$, which equals $`a/x`$ at a thick place and $`a/x_1`$ otherwise, satisfies

```math
w^{\mathrm{nom}}(\sigma)+x^{42}\le 2b.
```

## Proof

Put $`X=\log x`$, $`B=\log b`$, $`X_1=\log x_1`$, and $`L=\log B`$, with the real logarithm. The divisibility $`N_0\mid 2(d+1)`$ gives $`N_0\ge 1`$, since $`2(d+1)>0`$. In the definition of the [parameter constant](../definitions/grh_parameters_c.md) $`c`$, the witness $`C_P`$ chosen from the jet-conjugate generator theorem is a natural number, so it is nonnegative as a real number. The term $`2d+6`$ and each absolute-value summand are also nonnegative. Consequently $`c\ge N_0`$.

The scale inequalities give $`L\ge 10^{12}N_0`$, $`X\ge 100L`$, $`X_1\ge 10^6X`$, and $`B\ge 10^6X_1`$. In particular $`B\ge 10^{12}X>2`$, so $`L`$ is the ordinary logarithm of a positive number and $`L\le B`$ by $`\log B\le B-1`$. Thus

```math
N_0\le 10^{-12}B,\qquad X\le 10^{-12}B.
```

The upper endpoint in the [closed-interval bounds for the nominal weight](grh_nominal_weight_mem_icc.md) gives $`w^{\mathrm{nom}}(\sigma)\le a/x`$. Since $`xb=\exp(X+B)`$, it has a logarithmic lower bound with exponent $`X+B`$, as required to apply the [interval bound for rounding up to a multiple](grh_round_up_mem_icc.md) of $`N_1`$. Its upper endpoint gives $`a\le xb+N_1`$. Dividing by $`x>0`$ yields

```math
w^{\mathrm{nom}}(\sigma)+x^{42}\le b+\frac{N_1}{x}+x^{42}.
```

For the admissible datum $`D`$ with tower exponent $`s`$, [part 10 of the logarithmic scale bounds](grh_has_log_bound_scales.md) gives the [tower degree](../definitions/grh_tower_deg.md) $`T=3^{\lfloor\log_3s\rfloor+5}2^s`$ the upper exponent $`11X+L/5`$. Since $`N_0\ne0`$ and $`N_1=N_0T`$, [parts 1, 5 and 12 of the arithmetic rules](grh_has_log_bound_rules.md) give $`N_0`$ upper exponent $`N_0`$ and the real cast of $`N_1`$ upper exponent $`N_0+11X+L/5`$. As $`x=e^X`$, [part 4](grh_has_log_bound_rules.md) gives $`x`$ both lower and upper exponent $`X`$. By [parts 7 and 9](grh_has_log_bound_rules.md), the lower bound for $`x`$ gives upper exponent $`-X`$ for $`1/x`$ and hence $`N_0+10X+L/5`$ for $`N_1/x`$. By [part 10](grh_has_log_bound_rules.md), the upper exponent for $`x^{42}`$ is $`42X`$. Thus

```math
\frac{N_1}{x}\le \exp(N_0+10X+L/5),\qquad x^{42}=\exp(42X).
```

Set $`M=\max\{N_0+10X+L/5,42X\}`$. Both terms are at most $`B/2`$, since

```math
N_0+10X+L/5\le (11\cdot 10^{-12}+1/5)B< B/2,
\qquad 42X\le 42\cdot 10^{-12}B< B/2.
```

It follows from $`B>2`$ that $`M+1\le B/2+1< B`$. By the [sum rule, part 6](grh_has_log_bound_rules.md), the upper exponent for $`N_1/x+x^{42}`$ is $`M+1`$. Since $`b=e^B`$, the [exponential rule, part 4](grh_has_log_bound_rules.md), gives $`b`$ lower exponent $`B`$. The strict inequality $`M+1< B`$ therefore gives $`N_1/x+x^{42}\le b`$ by the [weak logarithmic comparison](grh_le_of_has_log_bound.md).

Substituting this bound into the estimate for $`w^{\mathrm{nom}}(\sigma)+x^{42}`$ proves the claimed inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Weights.lean#L25-L27)

```lean
/-- At every infinite place σ of E, the nominal weight w(σ) = `Data.nominalWeight` σ satisfies w(σ)
+ x⁴² ≤ 2b. -/
lemma nominalWeight_add_le : D.nominalWeight σ + D.x ^ 42 ≤ 2 * D.b := by
  grw [(nominalWeight_mem_Icc ..).2, a, D.roundUp_mem_Icc.2, two_mul, add_div,
    add_assoc]; simpa using D.le_of_hasLogBound
```
