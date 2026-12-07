---
type: lemma
title: "Local valuations of the chosen finite idele"
status: draft
source:
  kind: note
depends_on: [grh_valued_generator, grh_pi_g_bar_ne_zero, grh_not_star]
uses_definitions: [grh_chosen_idele, grh_pi_g_bar, grh_data_w, grh_parameters_2, grh_data_2, grh_modulus_generator, grh_is_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.v_chosenIdele"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "191-193"
  statement_hash: "712e834e2a60"
  proof_hash: "19049c3838f7"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E`$ be the CM field of $`D`$, let $`a=\overline{\pi_G}\in\mathcal O_E`$ be the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$ in $`\mathcal O_E`$, and put $`t=\varpi_{\bar G}`$, the [chosen finite idele](../definitions/grh_chosen_idele.md) attached to $`\overline{\pi_G}`$. Let $`\iota\colon\mathcal O_E\to\widehat{\mathcal O}_E`$ be the diagonal map into the ring of everywhere-integral finite adeles. For every height-one prime ideal $`w`$ of $`\mathcal O_E`$, write $`v_w`$ for the multiplicative valuation on the completion $`E_w`$ and use a subscript $`w`$ for the component at $`w`$. Then
```math
v_w(t_w)=v_w\bigl(\iota(a)_w\bigr).
```

## Proof

Fix $`w`$. By definition, $`t=t_{\mathfrak m}`$ is the [idele generator](../definitions/grh_modulus_generator.md) of the modulus $`\mathfrak m`$ whose underlying ideal is $`(a)`$. The ideal is nonzero by [the nonvanishing](grh_pi_g_bar_ne_zero.md) of $`\overline{\pi_G}`$. If $`(a)\subseteq w`$, then $`a\in w`$, so $`w`$ is [chosen](../definitions/grh_is_chosen.md). [The conjugate of a chosen place is not chosen](grh_not_star.md), so $`a\notin\overline w`$ and $`(a)\nsubseteq\overline w`$. Thus $`(a)`$ satisfies the conditions for this modulus.

Let $`m`$ be the multiplicity of $`w`$ in $`(a)`$, with $`m=0`$ when $`w`$ does not divide $`(a)`$. Write $`\mathrm{exp}(n)`$ for the nonzero element of the multiplicative value group $`\mathbb Z^{\times 0}`$ that corresponds to the integer exponent $`n`$. The [local valuation of the idele generator of a modulus](grh_valued_generator.md) gives
```math
v_w(t_w)=\mathrm{exp}(-m).
```
The map $`\iota`$ is the diagonal finite-adele map with its codomain restricted to the integral subring. Therefore $`\iota(a)_w`$ is the image of $`a`$ under $`\mathcal O_E\hookrightarrow E\to E_w`$. By the completion valuation on algebraic integers, its valuation is the integral valuation $`\lvert a\rvert_w`$ of $`a`$ at $`w`$. Since $`a\ne 0`$, this integral valuation equals $`\mathrm{exp}(-m)`$, with the same multiplicity in the principal ideal $`(a)`$. Hence both sides have the same value, including at primes where $`m=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L191-L193)

```lean
lemma v_chosenIdele w : Valued.v (D.chosenIdele.1 w) = Valued.v ((algebraMap _ (Ô _) D.piGBar).1
  w) := (Modulus.valued_generator ..).trans ((v_algebraMap_eq_intValuation _).trans
  (w.intValuation_eq_exp_neg_multiplicity D.piGBar_ne_zero)).symm
```
