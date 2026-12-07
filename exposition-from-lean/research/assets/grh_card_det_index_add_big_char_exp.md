---
type: lemma
title: "The determinant index count plus the character exponent equals the lift weight"
status: draft
source:
  kind: note
depends_on: [grh_varsigma_add_w_gap, grh_varsigma_strict_anti, grh_k_add_t_add_one_le_h2, grh_k_pos, grh_k_even, grh_t_odd]
uses_definitions: [grh_data_2, grh_lift_index, grh_data_phi, grh_data_w, grh_row_parameter, grh_reduced_half_gap, grh_aux_pair, grh_untwisted_aux_pair, grh_pos_rank, grh_data_t, grh_data_k, grh_data_h2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.card_detIndex_add_bigCharExp"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "136-138"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md), $`j`$ a [lift index](../definitions/grh_lift_index.md) ($`1\le j\le m`$), and $`\tau`$ [an infinite place](../definitions/grh_data_phi.md) of $`E`$, where $`E`$ is the field attached to $`D`$. Write $`n=\mathrm{posRank}_D(j)=k+j-1`$ for the [positive rank at index](../definitions/grh_pos_rank.md) $`j`$, where $`k`$ is the [rank](../definitions/grh_data_k.md) of $`D`$. Let $`k^+_j(\tau,l)`$ be the positive column count at $`(\tau,l)`$ of the [untwisted auxiliary pair](../definitions/grh_untwisted_aux_pair.md) at $`j`$, and let $`h'`$ be the [reduced half-gap](../definitions/grh_reduced_half_gap.md).

The determinant index set $`\mathrm{DetIndex}(j,\tau)`$ is the disjoint union of the pairs $`(l,a)`$ with $`0\le l< n`$ and $`0\le a< k^+_j(\tau,l)`$ and a block of $`h'`$ further indices. Then
```math
|\mathrm{DetIndex}(j, \tau)| + \mathrm{bigCharExp}(j) = w_j(\tau),
```
where $`\mathrm{bigCharExp}(j) = j + \lfloor (t+k-1)/2\rfloor`$, $`t`$ is the [parameter](../definitions/grh_data_t.md) $`t`$ of $`D`$, and $`w_j(\tau)`$ is the [stage weight](../definitions/grh_data_w.md) of $`D`$.

## Proof

By definition, $`|\mathrm{DetIndex}(j,\tau)|=\sum_{l=0}^{n-1}k^+_j(\tau,l)+h'`$. Write $`R(l)=\mathrm{rowParameter}_D(\tau,l)`$ for the [row parameter](../definitions/grh_row_parameter.md), $`l\mathbin{\dot{-}}1=\max(l-1,0)`$ for truncated subtraction in $`\mathbb N`$, and $`[x]_+=\max(x,0)`$ for the positive part of an integer. The [auxiliary pair](../definitions/grh_aux_pair.md) gives
```math
k^+_j(\tau,l)=\bigl[R(l\mathbin{\dot{-}}1)-\max\{R(l),\lfloor t/2\rfloor-w_j(\tau)\}-1\bigr]_+.
```
For $`l< n`$, the [row-parameter gap bound](../assets/grh_varsigma_add_w_gap.md) gives $`R(l)+w_j(\tau)\ge h_2`$, where $`h_2`$ is the [half-gap](../definitions/grh_data_h2.md). Since [the half-gap bounds the rank sum](../assets/grh_k_add_t_add_one_le_h2.md), $`h_2\ge k+t+1\ge\lfloor t/2\rfloor`$, so the maximum equals $`R(l)`$. At $`l=0`$ the expression inside the positive part is $`-1`$, giving $`k^+_j(\tau,0)=0`$. For $`0< l< n`$, [strict decrease of the row parameter](../assets/grh_varsigma_strict_anti.md) gives $`R(l-1)-R(l)\ge1`$ in $`\mathbb Z`$, so the positive part equals $`R(l-1)-R(l)-1`$.

Set $`F(l)=R(l\mathbin{\dot{-}}1)+\max(l,1)`$. Then $`F(0)-F(1)=0`$, and for $`0< l< n`$ the difference is $`F(l)-F(l+1)=R(l-1)-R(l)-1`$. Thus $`k^+_j(\tau,l)=F(l)-F(l+1)`$ for all $`0\le l< n`$, and the sum telescopes to $`F(0)-F(n)`$.

The [positivity](../assets/grh_k_pos.md) and [evenness](../assets/grh_k_even.md) of $`k`$ give $`k\ge2`$, so the first branch of the row parameter gives $`F(0)=\lfloor k/2\rfloor`$. Since $`n=k+j-1\ge k`$, the second branch at row $`n-1`$ uses weight index $`n+1-k=j`$, giving $`F(n)=h_2-w_j(\tau)+n`$. The bound $`h_2\ge k+t+1`$ also gives $`h_2\ge\lfloor(t+1)/2\rfloor`$, so the subtraction in $`h'`$ yields $`h'=h_2-\lfloor(t+1)/2\rfloor`$ in $`\mathbb Z`$.

Since $`k`$ is even and $`t`$ [is odd](../assets/grh_t_odd.md), we have
```math
\left\lfloor\frac{k}{2}\right\rfloor
+\left\lfloor\frac{t+k-1}{2}\right\rfloor
-\left\lfloor\frac{t+1}{2}\right\rfloor
=\frac{k}{2}+\frac{t+k-1}{2}-\frac{t+1}{2}=k-1.
```
Adding $`h'`$ and $`\mathrm{bigCharExp}(j)`$ to $`F(0)-F(n)`$ therefore gives $`w_j(\tau)+k-1+j-n=w_j(\tau)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L136-L138)

```lean
lemma card_detIndex_add_bigCharExp τ : Fintype.card (DetIndex j τ) + bigCharExp j = D.w j τ := by
    open Finset in simp [← sum_range]; zify; rw [Finset.sum_congr rfl, sum_range_sub'
  fun l ↦ D.rowParameter τ (l - 1) + l ⊔ 1] <;> grind [rowParameter, reducedHalfGap, auxPair]
```
