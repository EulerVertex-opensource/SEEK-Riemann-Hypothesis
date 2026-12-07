---
type: lemma
title: "Valuation criterion for integral units in a finite product of local completions"
status: draft
source:
  kind: note
depends_on: [grh_is_unit_iff_residue_at_ne_zero, grh_residue_eq_iff_valuation_sub_lt_one, grh_is_integral_unit_iff_is_unit, grh_mem_o_loc_prod]
uses_definitions: [grh_fin_place, grh_loc_prod_2, grh_residue_at_2, grh_cm_type_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isIntegralUnit_iff_v_eq_one"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "100-102"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md), let $`P`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$, and let $`t \in`$ $`\mathrm{LocProd}(P)`$ [↗](../definitions/grh_loc_prod_2.md). Then $`t`$ is an integral unit (`IsIntegralUnit t`, meaning $`t`$ lies in the integral subring $`O = \prod_{w \in P} \mathcal{O}_{E,w}`$ and is a unit there) if and only if $`v_i(t_i) = 1`$ for every $`i \in P`$, where $`v_i`$ is the [canonical multiplicative valuation](../definitions/grh_loc_int_2.md) on the completion $`E_i`$ of $`E`$ at $`i`$.

## Proof

By the [integral-unit reformulation](../assets/grh_is_integral_unit_iff_is_unit.md), an element $`t \in \mathrm{LocProd}(P)`$ is an integral unit if and only if $`t \in O`$ and $`t`$ is a unit in $`O`$. By the [coordinatewise integrality criterion](../assets/grh_mem_o_loc_prod.md), $`t \in O`$ if and only if $`v_i(t_i) \le 1`$ for all $`i \in P`$. By the [residue criterion for units](../assets/grh_is_unit_iff_residue_at_ne_zero.md) in $`O`$, $`t \in O`$ is a unit if and only if its [residue](../definitions/grh_residue_at_2.md) at every $`i \in P`$ is nonzero, which by the [valuation criterion for residue equality](../assets/grh_residue_eq_iff_valuation_sub_lt_one.md) means $`\neg(v_i(t_i) < 1)`$, i.e., $`v_i(t_i) \ge 1`$. Combining $`v_i(t_i) \le 1`$ and $`v_i(t_i) \ge 1`$ gives $`v_i(t_i) = 1`$ for all $`i \in P`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L100-L102)

```lean
lemma isIntegralUnit_iff_v_eq_one {t : LocProd P} : IsIntegralUnit t ↔ ∀ i, Valued.v (t i) = 1 := by
  simpa [le_antisymm_iff, ← isIntegralUnit_iff_isUnit] using
    exists_congr (isUnit_iff_residueAt_ne_zero (u := ⟨t, ·⟩))
```
