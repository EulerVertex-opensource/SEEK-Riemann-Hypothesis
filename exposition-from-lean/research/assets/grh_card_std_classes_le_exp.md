---
type: lemma
title: "Exponential bound for the number of standard unitary double cosets"
status: draft
source:
  kind: note
depends_on: [grh_nat_le_of_has_log_bound, grh_card_std_classes_le_exp_mul_log, grh_pi_g_bar_mul_star, grh_pi_mul_star, grh_le_of_has_log_bound, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_log_level_target_mem_icc, grh_log_n_mem_window, grh_has_log_bound_index_types]
uses_definitions: [grh_pi_g_bar, grh_data_pi, grh_data_n, grh_data_x_2, grh_g_prod, grh_data_n_2, grh_parameters_2, grh_data_2, grh_has_log_bound, grh_principal_level, grh_std_classes, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_stdClasses_le_exp"
  module: "New.Columns.SizeEstimates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/SizeEstimates.lean"
  lines: "75-79"
  statement_hash: "9fe063254fa9"
  proof_hash: "68db161a8300"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible data record](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for its CM field, $`x=\exp(\log x)`$ for its [scale](../definitions/grh_data_x_2.md), and $`n_m`$ for the [rank](../definitions/grh_data_n.md) at stage $`m`$. Let $`J`$ be a finite index set and let $`K`$ be a subgroup of the finite adelic unitary group $`G_f=G_f(E,J)`$ of the identity Hermitian form on $`E^J`$. Let $`a=\overline{\pi_G}\in\mathcal O_E`$ be the [conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$ in $`\mathcal O_E`$, and let $`\pi\in\mathcal O_E`$ be the [chosen algebraic integer](../definitions/grh_data_pi.md) with $`\pi\overline\pi=N`$, the [chosen level prime](../definitions/grh_data_n_2.md) viewed in $`\mathcal O_E`$.

For $`c\in\mathcal O_E`$, write $`K(c)`$ for the principal congruence subgroup of $`G_f\cap\mathrm{GL}_J(\widehat{\mathcal O}_E)`$ consisting of matrices whose difference from the identity has all entries in $`c\widehat{\mathcal O}_E`$. Here $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. Assume $`K(a\pi)\subseteq K`$ and $`|J|\le n_m`$. Then

```math
\#\bigl(\Gamma_{I_J,f}\backslash G_f/K\bigr)\le \exp(x^{30}),
```

where $`\Gamma_{I_J,f}`$ is the image of the $`E`$-rational unitary group of the identity form in $`G_f`$, and $`\Gamma_{I_J,f}\backslash G_f/K`$ is the set of standard classes at level $`K`$. The cardinality on the left uses item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md). It is viewed as a real number in the inequality.

## Proof

Let $`g`$ be the [product of the two primes](../definitions/grh_g_prod.md) of $`D`$, and put $`G=gN\in\mathbb N`$. The two factors of $`g`$ and the level $`N`$ are prime, so $`G>0`$. The [conjugate-product identity for the image](grh_pi_g_bar_mul_star.md) of $`\pi_G`$ and the [identity](grh_pi_mul_star.md) $`\pi\overline\pi=N`$ give $`a\overline a=g`$ and $`\pi\overline\pi=N`$ in $`\mathcal O_E`$. Hence $`(a\pi)(\overline a\,\overline\pi)=G`$ in $`\mathcal O_E`$. Thus $`a\pi`$ divides the image of $`G`$ in $`\mathcal O_E`$. Since principal congruence subgroups reverse divisibility, this gives $`K(G)\subseteq K(a\pi)\subseteq K`$, with $`G`$ viewed in $`\mathcal O_E`$ when used as a level. Also $`|J|\le n_m\le 2n_m`$. Applying the [exponential bound for standard unitary classes above a principal congruence level](grh_card_std_classes_le_exp_mul_log.md) at the positive integer $`G`$ yields

```math
\#\bigl(\Gamma_{I_J,f}\backslash G_f/K\bigr)
\le \exp\bigl(x^{29}(1+\log G)\bigr).
```

Write $`L=\log x`$, $`L_1=\log x_1`$, and $`B=\log b`$. The exponent satisfies $`s=22(e+1)`$ for some $`e\in\mathbb N`$, so $`s\ge 22`$, and the bound $`s\le32\log x`$ gives $`L\ge 22/32`$. The scale inequalities $`10^6L\le L_1`$ and $`10^6L_1\le B`$ give $`B\ge 10^{12}L>3`$. In particular $`\log B>1`$, since $`\exp(1)<3`$. The scale inequality $`100\log B\le L`$ therefore gives $`L\ge 100`$ and $`\log B\le L/100`$.

The [logarithmic bounds](../definitions/grh_has_log_bound.md) for the admissible datum $`D`$ give $`e^{10B}\le g_i\le e^{11B}`$ for $`i=0,1`$ by the [prime bounds, part 14](grh_has_log_bound_scales.md). Multiplying the bounds for these positive primes gives $`e^{20B}\le g\le e^{22B}`$, the [product bound, part 15](grh_has_log_bound_scales.md). By the [logarithm rule, part 18](grh_has_log_bound_rules.md), $`\log g`$ has upper exponent $`\max(99+\log B,-77B)+1=100+\log B`$, since $`B>3`$.

Let $`m`$ be the number of lifts of $`D`$. The [interval for the target](grh_log_level_target_mem_icc.md) $`\lambda_N`$ and the [prime window](grh_log_n_mem_window.md) for this same datum give

```math
mB\le \lambda_N\le \log N\le \lambda_N+\sqrt B\le 29mB+\sqrt B.
```

The [scale bounds, parts 1 and 4](grh_has_log_bound_scales.md) give exponents $`\log B`$ in both directions for $`B`$, and $`L/2`$ and $`L/2+2`$ for the lower and upper bounds on $`m`$. By the [square-root and product rules, parts 11 and 5](grh_has_log_bound_rules.md), the upper exponent of $`\sqrt B`$ is $`(\log B)/2`$ and the lower exponent of $`mB`$ is $`L/2+\log B`$. The former is strictly smaller since $`L>0`$ and $`\log B>0`$. The [weak comparison](grh_le_of_has_log_bound.md) therefore gives $`\sqrt B\le mB`$. Thus $`0< mB\le\log N\le 30mB`$. The [numeral and product rules, parts 2 and 5](grh_has_log_bound_rules.md) give $`30mB`$ upper exponent $`30+(L/2+2)+\log B`$. This yields the upper exponent $`L/2+\log B+32`$ for $`\log N`$ in the [bound for the logarithm of the level prime, part 4](grh_has_log_bound_index_types.md).

Put $`M=\max(100+\log B,L/2+\log B+32)`$. By the [absolute-value, addition and logarithm-of-a-product rules, parts 16, 6 and 21](grh_has_log_bound_rules.md), the upper exponent of $`\log G=\log(gN)`$ is $`M+1`$. By the [bound for one and the addition rule, parts 3 and 6](grh_has_log_bound_rules.md), the upper exponent of $`1+\log G`$ is $`M+2`$, since $`M>0`$. The [exponential, power and product rules, parts 4, 10 and 5](grh_has_log_bound_rules.md) give upper exponent $`29L+M+2`$ for $`x^{29}(1+\log G)`$ and lower exponent $`30L`$ for $`x^{30}`$, since $`x=\exp(L)`$.

The scale inequalities give $`B\ge 10^{12}(22/32)>9>\exp(2)`$, so $`L\ge100\log B>200`$. With $`\log B\le L/100`$, this gives $`102+\log B< L`$ and $`L/2+\log B+34< L`$. Hence $`M+2< L`$, so $`29L+M+2<30L`$. The [weak comparison](grh_le_of_has_log_bound.md) bounds $`x^{29}(1+\log G)`$ by $`x^{30}`$. Monotonicity of the exponential in the double-coset bound gives the result.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/SizeEstimates.lean#L75-L79)

```lean
lemma card_stdClasses_le_exp (h : principalLevel n (D.piGBar * D.π) ≤ K) (hn : Fintype.card n ≤
  D.n D.m := by simpa using D.nat_le_of_hasLogBound) : Nat.card (StdClasses K) ≤ exp (D.x ^ 30) :=
  (D.card_stdClasses_le_exp_mul_log (D.gProd * D.N) (by lia) (by
  grw [← h, principalLevel_le_of_dvd]; simp [← piGBar_mul_star, ← π_mul_star, mul_dvd_mul])).trans
  (by simpa using D.le_of_hasLogBound)
```
