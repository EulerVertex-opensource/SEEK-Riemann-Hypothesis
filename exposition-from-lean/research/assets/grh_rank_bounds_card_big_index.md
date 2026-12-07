---
type: lemma
title: "Rank bounds and cardinalities of the row and enlarged index sets"
status: draft
source:
  kind: note
depends_on: [grh_nat_le_of_has_log_bound, grh_nat_lt_of_has_log_bound, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_le_of_has_log_bound, grh_le_m, grh_card_row_index]
uses_definitions: [grh_data_n, grh_data_k, grh_data_t, grh_row_index, grh_big_index, grh_data_2, grh_data_shape, grh_data_x, grh_has_log_lower, grh_has_log_upper, grh_parameters_2, grh_formalization_conventions, grh_init_index, grh_bessel_index, grh_middle_index]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.rank_bounds_card_bigIndex"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "59-61"
  statement_hash: "ca29b6fc7578"
  proof_hash: "3c46a204541f"
---

## Statement

Fix an [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ for $`P`$. Write $`m`$ for the number of lifts, $`r`$ for the row rank, $`k=\max(r+1-m,0)`$ for the [column rank](../definitions/grh_data_k.md), and $`t`$ for the [auxiliary parameter](../definitions/grh_data_t.md) of $`D`$. For $`\ell\in\mathbb N`$, the [rank at stage](../definitions/grh_data_n.md) $`\ell`$ is $`n_\ell=k+\ell(t+1)`$. Let $`R`$ be the [row index set](../definitions/grh_row_index.md) of $`D`$. For every $`j\in\mathbb N`$ with $`1\le j\le m`$, let $`B_j`$ be its [enlarged index set](../definitions/grh_big_index.md) at $`j`$. Then all six assertions hold.

```math
\begin{aligned}
6r&\le n_m, & 100m+9&< k, & r+1&=k+m,\\
t&=5r, & |R|&=r, & |B_j|&=r+9m+1.
\end{aligned}
```

## Proof

Write $`L=\log x`$, $`L_1=\log x_1`$, and $`L_b=\log b`$ for the three logarithmic scales stored in $`D`$. The power-of-two condition linking the lift count to the tower exponent $`s`$ gives a natural number $`e`$ with $`m=2^{e+1}`$ and $`s=22(e+1)`$. Thus $`m`$ is even and $`m\ge2`$. The upper bound $`s\le32L`$ gives $`L\ge22/32=11/16`$. From the logarithmic scale inequalities we have $`L_1\ge10^6L`$ and $`L_b\ge10^6L_1`$, so $`L_b\ge10^{12}(11/16)>\exp(1)`$. Since the real logarithm is strictly increasing on positive arguments, the scale inequality $`L\ge100\log L_b`$ gives $`L>100`$.

View natural numbers as real numbers in the exponential comparisons. For the admissible datum $`D`$, the [rank bound, part 5](grh_has_log_bound_scales.md) gives the [logarithmic upper bound](../definitions/grh_has_log_upper.md) $`r\le\exp(5L+3)`$. The [numeral rule, part 2](grh_has_log_bound_rules.md) gives upper exponent $`6`$ for $`6`$, so the [product rule, part 5](grh_has_log_bound_rules.md) gives upper exponent $`5L+9`$ for $`6r`$.

The [last-stage rank bound, part 13](grh_has_log_bound_scales.md) gives the [logarithmic lower bound](../definitions/grh_has_log_lower.md) for $`n_m`$. Indeed, $`n_m=k+m(t+1)\ge mt`$ since $`k,m\ge0`$. The [lift-count and block-size bounds, parts 4 and 8](grh_has_log_bound_scales.md) give lower exponents $`L/2`$ for $`m`$ and $`5L`$ for $`t`$. Their product has lower exponent $`11L/2`$ by the [product rule, part 5](grh_has_log_bound_rules.md), and hence $`\exp(11L/2)\le n_m`$. Since $`L>100`$ gives $`5L+9<11L/2`$, we obtain

```math
6r\le\exp(5L+9)<\exp(11L/2)\le n_m.
```

The two exponents are strictly ordered, so the [weak inequality on natural numbers](grh_nat_le_of_has_log_bound.md) gives $`6r\le n_m`$. For the second comparison, the [lift-count bound, part 4](grh_has_log_bound_scales.md) gives upper exponent $`L/2+2`$ for $`m`$. The [numeral rule, part 2](grh_has_log_bound_rules.md) gives upper exponents $`100`$ and $`9`$ for the two constants. The [product rule, part 5](grh_has_log_bound_rules.md) gives upper exponent $`L/2+102`$ for $`100m`$, and the [sum rule, part 6](grh_has_log_bound_rules.md) then gives

```math
100m+9\le\exp\bigl(\max(L/2+102,9)+1\bigr)=\exp(L/2+103).
```

Here the addition rule increases the larger exponent by $`1`$, which absorbs the sum of two terms bounded by the same exponential since $`2\le\exp(1)`$.

For the lower bound on $`k`$, use the [column-rank bound, part 7](grh_has_log_bound_scales.md). The [rank bound, part 5](grh_has_log_bound_scales.md) gives lower exponent $`5L`$ for $`r`$. The [numeral rule, part 2](grh_has_log_bound_rules.md) gives upper and lower exponents $`2`$ and $`0`$ for the denominator $`2`$, so the [lower reciprocal and quotient rules, parts 8 and 9](grh_has_log_bound_rules.md) give lower exponent $`5L-2`$ for $`r/2`$. Since $`L>100`$ gives $`L/2+2<5L-2`$, the [weak comparison from logarithmic bounds](grh_le_of_has_log_bound.md) gives $`m\le r/2`$. In particular $`m\le r+1`$, so the subtraction in $`k`$ is exact by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The [lift-count lower bound](grh_le_m.md) applies to the same admissible datum and gives $`m\ge1`$. Thus $`r/2\le k=r+1-m\le r`$, so the lower bound for $`r/2`$ yields $`\exp(5L-2)\le k`$.

Since $`L>100`$ implies $`L/2+103<5L-2`$, the [strict comparison of natural numbers from logarithmic bounds](grh_nat_lt_of_has_log_bound.md) gives $`100m+9< k`$. In particular $`k>0`$. The exact subtraction gives $`r+1=k+m`$, and the definition of $`t`$ gives $`t=5r`$.

For the [row-cardinality calculation for an admissible datum](grh_card_row_index.md), the [Bessel shape](../definitions/grh_data_shape.md) uses $`\rho=\max(\lfloor m/2\rfloor-1,0)`$ and the [basis indices](../definitions/grh_data_x.md) of $`X_0`$. Since $`m`$ is even and $`m\ge2`$, the natural quotient is exact and its value is at least $`1`$, so $`2\rho=m-2`$ by items 7 and 8 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The indices of $`X_0`$ consist of the [initial basis indices](../definitions/grh_init_index.md) at stage zero and one last index. The initial block has $`n_0-1=k-1`$ elements because $`n_0=k>0`$, so $`X_0`$ has $`k`$ basis indices. In the [Bessel basis index set](../definitions/grh_bessel_index.md) $`R`$, the two outer blocks each have $`\rho`$ elements. The [middle block](../definitions/grh_middle_index.md) consists of the $`X_0`$ indices and one additional index. Therefore

```math
|R|=2\rho+k+1=(m-2)+k+1=r,
```

where the last equality uses $`r+1=k+m`$.

Finally, $`B_j`$ is the disjoint union of $`R`$, the padding indices at $`j`$, and the flat indices. The padding blocks have $`j`$ and $`2m+(m-j)`$ elements. Since $`j\le m`$, item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md) makes this subtraction exact, so the total is $`3m`$. The flat block is the set of natural numbers less than $`6m+1`$ and has $`6m+1`$ elements. Adding the cardinalities of the disjoint blocks gives

```math
|B_j|=r+3m+(6m+1)=r+9m+1.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L59-L61)

```lean
lemma rank_bounds_card_bigIndex : 6 * D.r ≤ D.n D.m ∧ 100 * D.m + 9 < D.k ∧ D.r + 1 = D.k + D.m ∧
  D.t = 5 * D.r ∧ Fintype.card D.RowIndex = D.r ∧ Fintype.card (BigIndex j) = D.r + 9 * D.m + 1 :=
  ⟨D.nat_le_of_hasLogBound, D.nat_lt_of_hasLogBound, by grind⟩
```
