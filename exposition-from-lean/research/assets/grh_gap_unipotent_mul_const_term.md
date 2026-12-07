---
type: lemma
title: "A unipotent translate multiplies the constant term by a bicharacter ratio"
status: draft
source:
  kind: note
depends_on: [grh_form_adjoint_string_map_mul_string_map, grh_hom_bicharacter_eq, grh_const_term_mul, grh_const_term_eq_hom_bicharacter_mul]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_grading_2, grh_aut_char, grh_space_hom, grh_g, grh_string_reversal, grh_grading_is_generic, grh_unipotent, grh_rat_coord_matrix, grh_grade_of, grh_grading_const_term, grh_twisted_pair_weil, grh_hom_bicharacter, grh_string_map]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Grading.IsGeneric.unipotent_mul_constTerm"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "254-261"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Let $`\iota,\iota',X,X'`$ be finite index sets, $`s\in\mathbb N`$, $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$ sign vectors, $`N\in E`$, and let $`V`$ and $`V'`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,\iota,\varepsilon)`$ and $`(E,\iota',\varepsilon')`$. Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with data $`(N,X,s)`$ and $`Y'`$ a grading of $`V'`$ with data $`(N,X',s-1)`$. Let $`d\colon\iota'\to\mathbb Z`$ satisfy $`d(\mathrm{rev}_{Y'}(b))=-d(b)`$ for every $`b\in\iota'`$, where $`\mathrm{rev}_{Y'}`$ is the [string reversal](../definitions/grh_string_reversal.md). Let $`\alpha`$ assign to every finite set a [character](../definitions/grh_aut_char.md) in $`\widehat{[U(1)]}`$, let $`\omega_\alpha`$ be the [twisted Weil representation](../definitions/grh_twisted_pair_weil.md) of $`G(E,\varepsilon)\times G(E,\varepsilon')`$ on $`\mathcal S(\mathrm{Hom}(V,V'))`$, for the [Hom space](../definitions/grh_space_hom.md), and let $`f\in\mathcal S(\mathrm{Hom}(V,V'))`$.

Let $`P\colon G(E,\varepsilon)\to\mathbb C`$ be [generic](../definitions/grh_grading_is_generic.md) for $`Y`$, where $`G(E,\varepsilon)`$ is the [adelic unitary group](../definitions/grh_g.md). Let $`u\in N_Y`$ be in the [unipotent subgroup](../definitions/grh_unipotent.md) of $`Y`$ and let $`w\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$. Write $`M_V(u)`$ for the [matrix](../definitions/grh_rat_coord_matrix.md) of $`u`$ in rational coordinates and $`\mathrm{gr}_Y`$ for the [grade](../definitions/grh_grade_of.md), and assume that $`M_V(u)-1`$ has degree at least $`2`$ for the weights $`(\mathrm{gr}_Y,\mathrm{gr}_Y)`$ and that $`w(M_V(u)-1)`$ has degree at least $`1`$ for the weights $`(d,\mathrm{gr}_Y)`$. Then for all $`x,g\in G(E,\varepsilon)`$ and $`h\in G(E,\varepsilon')`$,
```math
P(ux)\,C_{Y,d}\bigl(\omega_\alpha(ug,h)f;w\bigr)=\frac{\beta_{V,V'}\bigl(\mathsf T_{Y,Y'}M_V(u),\,\mathsf T_{Y,Y'}\bigr)}{\beta_{V,V'}\bigl(wM_V(u),\,w\bigr)}\,P(x)\,C_{Y,d}\bigl(\omega_\alpha(g,h)f;w\bigr),
```
where $`C_{Y,d}`$ is the [constant term along maps of positive degree](../definitions/grh_grading_const_term.md), $`\beta_{V,V'}`$ the [bicharacter on the Hom space](../definitions/grh_hom_bicharacter.md), and $`\mathsf T_{Y,Y'}`$ the [adelic matrix of the string map](../definitions/grh_string_map.md).

## Proof

Put $`M=M_V(u)`$ and $`\mathsf T=\mathsf T_{Y,Y'}`$. Since $`M-1`$ has degree at least $`2`$ for $`(\mathrm{gr}_Y,\mathrm{gr}_Y)`$, the third condition of [genericity](../definitions/grh_grading_is_generic.md) gives

```math
P(ux)=\psi_E\bigl(\iota_E(j/2)\mathrm{tr}(\mathsf L_YM)\bigr)P(x).
```

By [the form adjoint of the string map](grh_form_adjoint_string_map_mul_string_map.md), $`\mathsf T^{\#}\mathsf T=\mathsf L_Y`$, so $`\mathrm{tr}(\mathsf L_YM)=\mathrm{tr}(\mathsf T^{\#}\mathsf TM)`$, and by [the trace formula for the Hom bicharacter](grh_hom_bicharacter_eq.md) the factor above is $`\beta_{V,V'}(\mathsf TM,\mathsf T)`$.

For the constant term, apply [the transformation law of the constant term](grh_const_term_mul.md) in its second case, with $`\gamma=u\in N_Y`$ and $`\delta=1`$ (for which $`M_{V'}(\delta)-I=0`$ has every degree). It gives

```math
C_{Y,d}\bigl(\omega_\alpha(ug,h)f;w\bigr)=C_{Y,d}\bigl(\omega_\alpha(g,h)f;wM\bigr).
```

The difference $`wM-w=w(M-1)`$ has degree at least $`1`$ for $`(d,\mathrm{gr}_Y)`$, so [the dependence of the constant term on its matrix argument](grh_const_term_eq_hom_bicharacter_mul.md), applied to the pair $`(wM,w)`$, gives $`C_{Y,d}(\omega_\alpha(g,h)f;w)=\beta_{V,V'}(wM,w)\,C_{Y,d}(\omega_\alpha(g,h)f;wM)`$. The bicharacter takes values on the unit circle, so we may divide by it. Multiplying the two identities gives the claim.

## Formalization

```lean
lemma IsGeneric.unipotent_mul_constTerm (hP : Y.IsGeneric P) {u w} (hu : u ∈ Y.unipotent) (h₁ :
  HasDegreeGe Y.gradeOf Y.gradeOf 2 (V.ratCoordMatrix u - 1)) (h₂ : HasDegreeGe d Y.gradeOf 1 (w *
  (V.ratCoordMatrix u - 1))) x g h : P (u * x) * Y.constTerm d (twistedPairWeil α (u * g, h) f) w
  = V.homBicharacter V' (Y.stringMap Y' * V.ratCoordMatrix u) (Y.stringMap Y') / V.homBicharacter V'
  (w * V.ratCoordMatrix u) w * (P x * Y.constTerm d (twistedPairWeil α (g, h)
  f) w) :=
```
