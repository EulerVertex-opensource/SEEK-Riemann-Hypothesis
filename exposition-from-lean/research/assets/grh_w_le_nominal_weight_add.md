---
type: lemma
title: "Upper bound for the excess over the nominal weight"
status: draft
source:
  kind: note
depends_on: [grh_round_up_mem_icc, grh_le_of_has_log_bound, grh_has_log_bound_scales, grh_has_log_bound_rules]
uses_definitions: [grh_data_w, grh_nominal_weight, grh_data_x_2, grh_parameters_2, grh_data_2, grh_data_e, grh_data_n1, grh_parameters_c, grh_tower_deg, grh_data_a, grh_data_b1, grh_data_b2, grh_data_h, grh_data_h2, grh_round_up, grh_has_log_lower]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.w_le_nominalWeight_add"
  module: "New.Data.Weights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Weights.lean"
  lines: "36-37"
  statement_hash: "34fb5b33003f"
  proof_hash: "5d29eeb2c332"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with [cyclotomic field](../definitions/grh_data_e.md) $`E`$, [scale](../definitions/grh_data_x_2.md) $`x`$, and number of theta lifts $`m\in\mathbb N`$. For every $`j\in\mathbb N`$ with $`j\le 2m`$ and every infinite place $`\sigma`$ of $`E`$, the natural-number [weight](../definitions/grh_data_w.md) $`w_j(\sigma)`$, viewed as a real number, satisfies

```math
w_j(\sigma)\le w^{\mathrm{nom}}(\sigma)+x^{42},
```

where $`w^{\mathrm{nom}}(\sigma)`$ is the real [nominal weight](../definitions/grh_nominal_weight.md).

## Proof

Write $`L=\log x`$, $`L_1=\log x_1`$, $`B=\log b`$, and $`T=\log B`$, using the real logarithm (with $`\log 0=0`$ and $`\log(-u)=\log u`$). In the real inequalities below, natural numbers are viewed as real numbers. Let $`N_0`$ be the modulus of $`P`$, let $`s`$ be the tower exponent of $`D`$, and put $`N_1=N_0\cdot3^{\lfloor\log_3s\rfloor+5}2^s`$, the [natural number](../definitions/grh_data_n1.md) $`N_1`$ attached to $`D`$.

The witness $`C_P`$ chosen from the jet-conjugate generator theorem in the definition of the [parameter constant](../definitions/grh_parameters_c.md) $`c`$ is a natural number, so it is nonnegative as a real number. The term $`2d+6`$ is also nonnegative, as are the absolute value of the Chowla–Selberg constant and every summand involving a cyclotomic derivative. Thus $`c\ge N_0`$. Since $`N_0\mid 2(d+1)`$ and $`2(d+1)>0`$, we have $`N_0\ne0`$ and hence $`N_0\ge1`$. The first two scale inequalities of $`D`$ therefore give

```math
L\ge100T\ge10^{14}c\ge10^{14}N_0\ge10^{14}.
```

In particular, $`N_0\le L`$. By the [natural-number bound, part 1](grh_has_log_bound_rules.md), the nonzero modulus has upper exponent $`N_0\le L`$. For the [tower degree](../definitions/grh_tower_deg.md), apply the [scale bounds, part 10](grh_has_log_bound_scales.md), to the admissible datum $`D`$. Indeed, $`2^s=m^{22}`$, and parts 4 and 9 together with the [power rule, part 10](grh_has_log_bound_rules.md), give this factor upper exponent $`22(L/2+2)=11L+44`$. The integer logarithm gives $`3^{\lfloor\log_3s\rfloor+5}\le243(s+1)`$. Admissibility gives $`s\le32L`$ and $`10^6L\le L_1`$, so $`s+1\le L_1`$. Since $`6\log L_1\le T`$ and $`44+\log 243\le T/30`$ by $`T\ge10^{12}`$, multiplication gives

```math
3^{\lfloor\log_3s\rfloor+5}2^s\le e^{11L+T/5}\le e^{(11+1/500)L},
```

where the second inequality uses $`T\le L/100`$. The [product and natural-cast rules, parts 5 and 12](grh_has_log_bound_rules.md), add the upper exponents of $`N_0`$ and the tower degree, giving $`N_1\le e^{(12+1/500)L}\le e^{41L}`$.

Fix $`j\le 2m`$ and an infinite place $`\sigma`$. Take $`U=L`$ if $`\sigma`$ is thick and $`U=L_1`$ otherwise. With $`a`$ the [natural number](../definitions/grh_data_a.md) $`a`$ of $`D`$ and $`y=a/e^U`$, the definitions of the nominal weight, of the base weights $`b_1`$ [↗](../definitions/grh_data_b1.md) and $`b_2`$ [↗](../definitions/grh_data_b2.md), and of $`w_j`$ give

```math
w^{\mathrm{nom}}(\sigma)=y,\qquad w_j(\sigma)=N_1\lceil y/N_1\rceil+jh+h_2,
```

where $`h`$ is the [gap](../definitions/grh_data_h.md), $`h_2`$ is the [half-gap](../definitions/grh_data_h2.md), and $`N_1\lceil y/N_1\rceil`$ is [rounding up](../definitions/grh_round_up.md) to a multiple of $`N_1`$. Since $`a`$ is $`xb`$ rounded up, the [scale bounds, part 18](grh_has_log_bound_scales.md), give $`a\ge e^{B+L}`$. The [exponential, reciprocal and quotient rules, parts 4, 8 and 9](grh_has_log_bound_rules.md), give $`e^U`$ both bounds with exponent $`U`$, then its reciprocal the lower exponent $`-U`$. Thus $`y=a/e^U\ge e^{B+L-U}`$, which supplies the [logarithmic lower bound](../definitions/grh_has_log_lower.md) hypothesis of the [interval bound for rounding up to a multiple](grh_round_up_mem_icc.md) of $`N_1`$. Its upper endpoint gives $`N_1\lceil y/N_1\rceil\le y+N_1`$. Since $`h\ge0`$ and $`j\le 2m`$, we obtain

```math
w_j(\sigma)\le w^{\mathrm{nom}}(\sigma)+N_1+2mh+h_2.
```

For the lift count, gap and half-gap of $`D`$, the [scale bounds, parts 4, 17 and 16](grh_has_log_bound_scales.md), respectively, give $`m\le e^{L/2+2}`$, $`h\le e^{40L+27}`$, and $`h_2\le e^{40L+25}`$. Using the upper exponent $`2`$ for the numeral $`2`$ and adding the exponents of the three factors by the [numeral, product and natural-cast rules, parts 2, 5 and 12](grh_has_log_bound_rules.md), gives $`2mh\le e^{(81/2)L+31}`$. Because $`L\ge10^{14}`$, both $`(81/2)L+31`$ and $`40L+25`$ are at most $`41L`$. Thus $`N_1`$, $`2mh`$, and $`h_2`$ are nonnegative and each has an upper logarithmic bound with exponent $`41L`$. Applying the [addition rule, part 6](grh_has_log_bound_rules.md), twice gives successive upper exponents $`41L+1`$ and $`41L+2`$. Since $`x=e^L`$, the [exponential and power rules, parts 4 and 10](grh_has_log_bound_rules.md), give $`x^{42}`$ lower exponent $`42L`$. As $`L\ge10^{14}`$ gives $`41L+2<42L`$, the [comparison from an upper and a lower logarithmic bound](grh_le_of_has_log_bound.md) gives $`N_1+2mh+h_2\le x^{42}`$. Substitution proves the claimed inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Weights.lean#L36-L37)

```lean
/-- For j ≤ 2m and every infinite place σ of E, the weight w_j(σ) exceeds the nominal weight
w(σ) by at most x^42. -/
lemma w_le_nominalWeight_add : D.w j σ ≤ D.nominalWeight σ + D.x ^ 42 := by
  simp; split <;> grw [hj, D.roundUp_mem_Icc.2] <;> simpa [add_assoc] using D.le_of_hasLogBound
```
