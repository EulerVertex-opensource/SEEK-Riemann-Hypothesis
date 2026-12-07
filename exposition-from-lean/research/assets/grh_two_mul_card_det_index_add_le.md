---
type: lemma
title: "Upper bound for the combined determinant and enlarged index counts"
status: draft
source:
  kind: note
depends_on: [grh_card_det_index_add_big_char_exp, grh_w_le_two_mul_b, grh_rank_bounds_card_big_index]
uses_definitions: [grh_data_2, grh_big_index, grh_data_b, grh_data_w]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.two_mul_card_detIndex_add_le"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "63-65"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over its parameter pair, $`m`$ its number of lifts, $`j`$ a lift index ($`1\le j\le m`$), and $`\tau`$ any infinite place of its field $`E`$. Write $`\mathrm{DetIndex}(j,\tau)`$ for the [determinant index set](../assets/grh_card_det_index_add_big_char_exp.md). Then
```math
2\bigl(|\mathrm{DetIndex}(j,\tau)| + |\mathrm{BigIndex}(j)| + m\bigr) \le 5b,
```
where $`\mathrm{BigIndex}(j)`$ is the [enlarged index set](../definitions/grh_big_index.md), $`b`$ is the [weight scale](../definitions/grh_data_b.md) of $`D`$, and the inequality is in $`\mathbb R`$.

## Proof

The [rank and cardinality bounds](../assets/grh_rank_bounds_card_big_index.md) give $`|\mathrm{BigIndex}(j)|=r+9m+1`$, $`t=5r`$, $`r+1=k+m`$, and $`k>100m+9`$, where $`r`$ is the row rank, $`k`$ the column rank, and $`t`$ the auxiliary parameter of $`D`$. Therefore $`k\ge100m+10\ge1`$ and $`r=k+m-1\ge101m+9\ge10m+1`$. Also $`t+k-1=5r+k-1\ge4r`$. By the formula for the [character exponent](../assets/grh_card_det_index_add_big_char_exp.md) $`\mathrm{bigCharExp}(j)`$,
```math
|\mathrm{BigIndex}(j)|+m=r+10m+1\le2r\le j+\left\lfloor\frac{t+k-1}{2}\right\rfloor=\mathrm{bigCharExp}(j).
```

The [determinant identity](../assets/grh_card_det_index_add_big_char_exp.md) gives $`|\mathrm{DetIndex}(j,\tau)|+\mathrm{bigCharExp}(j)=w_j(\tau)`$, where $`w_j(\tau)`$ is the [weight](../definitions/grh_data_w.md) at $`\tau`$. Hence $`|\mathrm{DetIndex}(j,\tau)|+|\mathrm{BigIndex}(j)|+m\le w_j(\tau)`$. Since $`j\le m\le2m`$, the [weight bound](../assets/grh_w_le_two_mul_b.md) gives $`w_j(\tau)\le2b`$. Using $`b>0`$, we obtain
```math
2\bigl(|\mathrm{DetIndex}(j,\tau)|+|\mathrm{BigIndex}(j)|+m\bigr)\le2w_j(\tau)\le4b\le5b.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L63-L65)

```lean
lemma two_mul_card_detIndex_add_le τ :
  (2 * (Fintype.card (DetIndex j τ) + Fintype.card (BigIndex j) + D.m) : ℕ) ≤ 5 * D.b := by
  grw [(?_ : _ + D.m ≤ D.w j τ)] <;> grind [card_detIndex_add_bigCharExp, w_le_two_mul_b]
```
