---
type: lemma
title: "Logarithmic upper bounds for the residue-character order and the chosen group order"
status: draft
source:
  kind: note
depends_on: [grh_has_log_bound_rules, grh_le_of_has_log_bound, grh_prod_q_chosen_place, grh_has_log_bound_scales]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_bound, grh_has_log_upper, grh_has_log_lower, grh_data_t, grh_data_x_2, grh_data_b, grh_chosen_place, grh_data_e, grh_parameters_m_omega, grh_chosen_group_order, grh_parameters_c, grh_data_x1, grh_g_prod, grh_data_f]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "HasLogBound instances"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "92-98"
---

## Statement

**Setting.** Fix a [parameter record](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. A [logarithmic bound of type](../definitions/grh_has_log_bound.md) $`u`$ for a real quantity $`F`$ with exponent $`\ell`$ means the [upper bound](../definitions/grh_has_log_upper.md) $`|F|\le e^\ell`$ when $`u`$ is true and the [lower bound](../definitions/grh_has_log_lower.md) $`e^\ell\le F`$ when $`u`$ is false. Let $`s`$ be the tower exponent, $`r`$ the rank and $`t=5r`$ the [block size](../definitions/grh_data_t.md) of $`D`$. Write $`\xi=\log x`$ and $`\beta=\log b`$ for its [first](../definitions/grh_data_x_2.md) and [weight](../definitions/grh_data_b.md) scales in logarithmic coordinates. The [chosen places](../definitions/grh_chosen_place.md) above $`g_0,g_1`$ are finite places of the [field](../definitions/grh_data_e.md) $`E`$ of $`D`$. Write $`\mathbb F_w`$ for the residue field at $`w`$.

1. The [residue-character order](../definitions/grh_parameters_m_omega.md) $`M_\omega=(N_0d)^{s+6}`$ associated to the parameters $`N_0,d`$ of $`P`$ has upper exponent $`\beta/9`$.

2. Let $`H`$ be the [order of the product group](../definitions/grh_chosen_group_order.md) $`\prod_w\mathrm{GL}_{rt}(\mathbb F_w)`$ over all chosen places. The real number $`\log H`$ has upper exponent $`32\xi`$.

## Proof

1. Expand the defining power. The [cast, product and power rules](grh_has_log_bound_rules.md) give $`M_\omega`$ upper exponent $`(s+6)(N_0+d)`$. To compare this exponent with $`\beta/9`$, put $`L=\log\beta`$ and $`\xi_1=\log x_1`$ for the [second scale](../definitions/grh_data_x1.md). The [bound](grh_has_log_bound_scales.md) for $`s`$, the sum rule and the product rule give $`(s+6)(N_0+d)`$ upper exponent $`\max(\log\xi_1,6)+1+\max(N_0,d)+1`$. The quotient rule gives $`\beta/9`$ lower exponent $`L-9`$. For the [parameter constant](../definitions/grh_parameters_c.md) $`c`$, we have $`N_0,d\le c`$, $`64\le c`$, $`10^{12}c\le L`$ and $`6\log\xi_1\le L`$. Thus the upper exponent is at most $`L/6+c+2< L-9`$. The [comparison lemma](grh_le_of_has_log_bound.md) gives $`(s+6)(N_0+d)\le\beta/9`$, as required.

2. Put $`q_w=|\mathbb F_w|`$. Counting all matrices gives $`|\mathrm{GL}_{rt}(\mathbb F_w)|\le q_w^{(rt)^2}`$. Multiply over $`w`$ and use the [product of residue field sizes](grh_prod_q_chosen_place.md), which equals $`g^f`$ for the [prime product](../definitions/grh_g_prod.md) $`g=g_0g_1`$ and the [number of infinite places](../definitions/grh_data_f.md) $`f`$. Thus $`|\log H|\le(rt)^2 f|\log g|`$. The [scale bounds](grh_has_log_bound_scales.md) give $`g`$ upper exponent $`22\beta`$ and lower exponent $`20\beta`$. Part 18 of the [arithmetic rules](grh_has_log_bound_rules.md) gives $`\log g`$ upper exponent $`\max(99+L,\max(22\beta,-20\beta)-99\beta)+1=100+L`$. Absolute value preserves it. For $`(rt)^2`$, the upper exponent is $`2[(5\xi+3)+(5\xi+8)]=20\xi+22`$. Adding the upper exponents $`11\xi+L/5+c`$ for $`f`$ and $`100+L`$ for $`|\log g|`$ gives $`31\xi+122+6L/5+c`$. Since $`100L\le\xi`$ and $`64\cdot10^{12}\le10^{12}c\le L`$, this is strictly less than $`32\xi`$, the lower exponent of $`e^{32\xi}`$. The comparison lemma now gives $`|\log H|\le e^{32\xi}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L92-L98)

```lean
instance : D.HasLogUpper (P.Mω D.s) (D.logB / 9) :=
  Parameters.Mω.eq_1 .. ▸ .of_mem_Icc (a := by simpa using D.le_of_hasLogBound)

instance : D.HasLogUpper (.log D.chosenGroupOrder) (32 * D.logX) := ⟨by
  simp; grw [chosenGroupOrder, Nat.card_pi, card_GL_le _] <;> simp [card_ResField, Finset.prod_pow,
    prod_q_chosenPlace, Finset.prod_pos]
  use D.le_of_hasLogBound⟩
```
