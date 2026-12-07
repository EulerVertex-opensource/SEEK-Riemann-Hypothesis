---
type: lemma
title: "Cancellation of the finite base-change character on everywhere integral ideles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_tame_char_chi, grh_split_tame_char, grh_eval_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitTameChar.invOnUnits_mul_div_star"
  module: "Lib.Weil.MixedModel.EquivariantCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/EquivariantCoefficients.lean"
  lines: "154-158"
  statement_hash: "1bb20431596d"
  proof_hash: "7ff2839ed432"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mu`$ be an integer-valued function on the infinite places of $`E`$, and let $`\mathfrak c`$ be a [split tame character](../definitions/grh_split_tame_char.md) of weight $`\mu`$. Write $`S`$ for its finite set of places and $`\nu`$ for its character of the norm-one adeles. Let $`x\mapsto x_S`$ be the component projection $`\mathbb A_{E,f}\to\prod_{w\in S}E_w`$, and let $`\chi_{\mathfrak c}`$ be the [local multiplicative character](../definitions/grh_split_tame_char_chi.md) on this product. On an invertible tuple $`t`$, it is the value of $`\nu^{\mathrm{BC}}`$ on the idele with components $`t`$ on $`S`$ and $`1`$ elsewhere. On noninvertible tuples it is zero. Here $`\nu^{\mathrm{BC}}(a)=\nu(a/\bar a)`$, with the bar denoting CM conjugation. Let $`O=\prod_{w\in S}\mathcal O_{E_w}`$ and define the reciprocal on integral units by $`(\chi_{\mathfrak c}^{-1}\mathbf 1_{O^\times})(t)=\chi_{\mathfrak c}(t)^{-1}`$ for $`t\in O^\times`$ and $`(\chi_{\mathfrak c}^{-1}\mathbf 1_{O^\times})(t)=0`$ otherwise. Complex inversion and division are totalized by $`0^{-1}=0`$ and $`z/0=0`$.

For every finite idele $`u\in\mathbb A_{E,f}^\times`$ whose component at every finite place is a local integer unit,

```math
\frac{(\chi_{\mathfrak c}^{-1}\mathbf 1_{O^\times})(u_S)\,\nu^{\mathrm{BC}}_{\mathrm{fin}}(u)}{(\chi_{\mathfrak c}^{-1}\mathbf 1_{O^\times})(\bar u_S)}=1,
```

where $`\nu^{\mathrm{BC}}_{\mathrm{fin}}(u)=\nu^{\mathrm{BC}}((1,u))`$ is viewed as a complex number.

## Proof

Since $`u`$ and $`\bar u`$ are units of $`\widehat{\mathcal O}_E`$, the tuples $`x=u_S`$ and $`y=\bar u_S`$ are units of $`O`$, so the two reciprocal values are $`\chi_{\mathfrak c}(x)^{-1}`$ and $`\chi_{\mathfrak c}(y)^{-1}`$, both nonzero. The adele $`(1,u/\bar u)`$ has norm one, integral finite part and trivial archimedean components, so the evaluation of a split tame character on such adeles gives $`\nu^{\mathrm{BC}}_{\mathrm{fin}}(u)=\chi_{\mathfrak c}(x)\chi_{\mathfrak c}(y)^{-1}`$, and the quotient is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/EquivariantCoefficients.lean#L154-L158)

```lean
lemma SplitTameChar.invOnUnits_mul_div_star {u} (hu : u ∈ idelesUnitOff ∅) : invOnUnits 𝔠.χ
  (evalPlaces _ u) * 𝔠.ν.baseChange.finPart u / invOnUnits 𝔠.χ (evalPlaces _ (star u)) = 1 :=
  congr(_ * $(𝔠.nu_apply_of_integral _ ((coe_idelesUnitOff_empty.le hu).elim (mul_mem · <|
  star_mem_Ô ·))) / _).trans (by simp [coe_divStar, invOnUnits, isIntegralUnit_iff_v_eq_one,
  mem_idelesUnitOff.1 hu, mul_assoc, ← map_mul, ← star_mul, 𝔠.χ.apply_eq_zero_iff, IsUnit.map])
```
