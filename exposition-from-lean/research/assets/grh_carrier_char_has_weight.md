---
type: lemma
title: "Weight and trivial tame part of the carrier character"
status: draft
source:
  kind: note
depends_on: [grh_mu_flat_has_weight, grh_star_mem_ohat, grh_splitting_char_u1_weights]
uses_definitions: [grh_data_2, grh_lift_index, grh_carrier_char, grh_data_w, grh_mu_flat, grh_upsilon_u1, grh_has_weight, grh_data_h, grh_splitting_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.carrierChar_hasWeight"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "117-118"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) and $`j`$ a [lift index](../definitions/grh_lift_index.md) ($`1\le j\le m`$). The [carrier character](../definitions/grh_carrier_char.md) at stage $`j`$ [has integer weight](../definitions/grh_has_weight.md) $`m+b_j-w_j(\tau)`$ at each infinite place $`\tau`$ and trivial tame part $`1`$. Here $`w_j(\tau)`$ is the [stage weight](../definitions/grh_data_w.md) and $`b_j=j+\lfloor(t+k-1)/2\rfloor`$, with $`t=5r`$ and $`k=\max(r+1-m,0)`$ for the row rank $`r`$ of $`D`$.

## Proof

Let $`h`$ be the [gap](../definitions/grh_data_h.md) of $`D`$ and set $`z=m+b_j-jh`$ in $`\mathbb Z`$. By definition, the carrier character is $`\mu^\flat\upsilon^z`$, where $`\mu^\flat`$ is the [flat character](../definitions/grh_mu_flat.md) and $`\upsilon`$ is the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md).

The [weight lemma](../assets/grh_mu_flat_has_weight.md) for $`\mu^\flat`$ gives weight $`-w_0(\tau)`$ and trivial tame part $`1`$. In the definition of the stage weight, the base weight at $`\tau`$ and the half-gap are independent of $`j`$, and the term $`jh`$ vanishes at stage $`0`$. Thus $`w_j(\tau)=w_0(\tau)+jh`$, so $`-w_0(\tau)=jh-w_j(\tau)`$ in $`\mathbb Z`$.

Let $`u`$ be a norm-one adele with integral finite part $`u_f`$. Since [conjugation preserves integral finite adeles](grh_star_mem_ohat.md), $`u_f^{-1}=\bar u_f`$ is integral. Thus $`u_f`$ is a unit of the integral subring and has nonzero reduction at every finite place. At each infinite place $`u_\tau\bar u_\tau=1`$, so $`|u_\tau|=1`$. The [unit formula for the splitting character](../definitions/grh_splitting_char.md) therefore gives $`\upsilon(u)=\prod_\tau u_\tau`$. Raising to the integer power $`z`$ gives $`\upsilon^z(u)=\prod_\tau u_\tau^z`$. The trivial tame family has empty ramification set, and each of its characters takes value $`1`$ on the corresponding nonzero reduction. This gives weight $`z`$ and trivial tame part for $`\upsilon^z`$, as in [parts 1–2 of the splitting-character weight lemma](grh_splitting_char_u1_weights.md). The weights add under multiplication, giving
```math
(jh-w_j(\tau))+z=m+b_j-w_j(\tau).
```
The tame parts multiply pointwise to $`1\cdot 1=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L117-L118)

```lean
lemma carrierChar_hasWeight : (carrierChar j).HasWeight (↑(D.m + bigCharExp j) - D.w j ·) 1 := by
  convert! D.muFlat_hasWeight.mul (hasWeight_upsilonU1_zpow _) <;> grind [Pi.add_def]
```
