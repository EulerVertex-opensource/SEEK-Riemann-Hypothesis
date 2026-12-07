---
type: lemma
title: "Signed half-gap between a row parameter and the negative weight"
status: draft
source:
  kind: note
depends_on: [grh_w_add_gap_le, grh_nat_le_of_has_log_bound, grh_k_add_t_add_one_le_h2, grh_has_log_bound_scales, grh_has_log_bound_weights]
uses_definitions: [grh_data_2, grh_pos_rank, grh_data_h2, grh_row_parameter, grh_data_w, grh_data_h]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.varsigma_add_w_gap"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "138-141"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md), $`j\in\mathbb N`$, $`\tau`$ an infinite place of the [CM field](../definitions/grh_data_e.md) of $`D`$, and $`p\in\mathbb N`$. Write $`\varsigma(\tau, p)`$ for the [row parameter](../definitions/grh_row_parameter.md), $`w_j(\tau)`$ for the [stage weight](../definitions/grh_data_w.md), $`h_2 = r^8`$ for the [half-gap](../definitions/grh_data_h2.md), and $`\mathrm{posRank}_D(j) = \max\{k + j - 1,0\}`$ for the [positive rank](../definitions/grh_pos_rank.md). Then
```math
\begin{cases}
\varsigma(\tau, p) + w_j(\tau) \ge h_2 & \text{if } p < \mathrm{posRank}_D(j), \\
\varsigma(\tau, p) + w_j(\tau) \le -h_2 & \text{if } p \ge \mathrm{posRank}_D(j).
\end{cases}
```

## Proof

The inequality $`p < \mathrm{posRank}_D(j)`$ is equivalent to $`p+1< k+j`$. Write $`X=\log x`$, $`X_1=\log x_1`$, and $`B=\log b`$. By [the scale bounds, part 17](grh_has_log_bound_scales.md), the [gap](../definitions/grh_data_h.md) $`h=2h_2`$ has upper exponent $`40X+27`$. At $`\tau`$ the nominal weight has lower exponent $`B-X_1`$ by [the weight bounds, part 1](grh_has_log_bound_weights.md), and part 3 gives the same lower exponent for $`w_j(\tau)`$ for every $`j\in\mathbb N`$. Admissibility gives $`22\le s\le32X`$, so $`X\ge11/16`$ and $`40X+27\le80X`$. Since $`X_1\ge10^6 X`$ and $`B\ge10^6 X_1`$, we have $`B-X_1\ge(10^6-1)X_1>80X`$. The [natural-number comparison from logarithmic size bounds](../assets/grh_nat_le_of_has_log_bound.md) therefore gives $`h\le w_j(\tau)`$.

If $`p+1< k`$, then $`p+1< k+j`$, so it suffices to prove the lower bound. Let $`t=5r`$ be the [parameter attached](../definitions/grh_data_t.md) to $`D`$, where $`r`$ is its row rank. The [rank-sum bound](../assets/grh_k_add_t_add_one_le_h2.md) gives $`k\le k+t+1\le h_2`$. The first branch of the [row parameter](../definitions/grh_row_parameter.md) therefore gives $`\varsigma(\tau,p)=\lfloor k/2\rfloor-1-p\ge -(p+1)\ge -h_2`$. Adding $`w_j(\tau)\ge 2h_2`$ gives $`\varsigma(\tau,p)+w_j(\tau)\ge h_2`$.

If $`p+1\ge k`$, put $`q=p+2-k`$. The second branch gives $`\varsigma(\tau,p)=h_2-w_q(\tau)`$. If $`p+1< k+j`$, then $`q\le j`$. For $`q=j`$ the weights are equal, and for $`q< j`$ the [stage-weight gap inequality](../assets/grh_w_add_gap_le.md) gives $`w_q(\tau)\le w_j(\tau)`$. Thus $`\varsigma(\tau,p)+w_j(\tau)\ge h_2`$. If $`p+1\ge k+j`$, then $`j< q`$ and the same inequality gives $`w_j(\tau)+h\le w_q(\tau)`$. Hence $`\varsigma(\tau,p)+w_j(\tau)\le h_2-h=-h_2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L138-L141)

```lean
lemma varsigma_add_w_gap τ p : ite (p < D.posRank j) (D.h₂ ≤
  D.rowParameter τ p + D.w j τ) (D.rowParameter τ p + D.w j τ ≤ -D.h₂) := by
    obtain _ := D.w_add_gap_le τ j,
      (D.w_add_gap_le τ · j); grind [rowParameter, (D.nat_le_of_hasLogBound : D.h ≤ D.w j τ)]
```
