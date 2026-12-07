---
type: lemma
title: "Finite prime divisors of the tame level modulus"
status: draft
source:
  kind: note
depends_on: [grh_places_level_modulus, grh_range_chosen]
uses_definitions: [grh_data_u1d52a, grh_is_chosen, grh_data_level_places, grh_data_tame_char, grh_data_chosen, grh_chosen_place, grh_is_conj_apart, grh_level_modulus]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.places_modulus_eq_union"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "102-103"
  statement_hash: "c93f3bc098d1"
  proof_hash: "7d81d1aac3c9"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`E`$ be the CM field of $`D`$. Let $`c\in\mathbb N`$ satisfy $`c\ne 0`$, and let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$ with specified finite set of places $`Q_\vartheta`$. For a finite place $`w`$ of $`E`$, write $`\mathfrak p_w`$ for its prime ideal in $`\mathcal O_E`$. Let $`C_D`$ be the set of finite places $`w`$ such that $`\mathfrak p_w`$ contains the complex conjugate $`\overline{\pi_G}`$ of the image of the level element $`\pi_G`$ of $`D`$ in $`\mathcal O_E`$, that is, the set of [chosen places](../definitions/grh_is_chosen.md). The [level modulus](../definitions/grh_data_u1d52a.md) $`\mathfrak m_{\mathsf P_\vartheta}(c)`$ has ideal $`M^c\prod_{w\in Q_\vartheta}\mathfrak p_w`$, where $`M=\prod_{w\in C_D}\mathfrak p_w`$. Then, with $`\Sigma_f`$ the set of finite places of $`E`$,
```math
\{w\in\Sigma_f:\mathfrak m_{\mathsf P_\vartheta}(c)\subseteq\mathfrak p_w\}=C_D\cup Q_\vartheta,
```
where $`\mathfrak m_{\mathsf P_\vartheta}(c)`$ on the left stands for its ideal and $`Q_\vartheta`$ on the right is viewed as a set.

## Proof

Set $`S=\mathsf P_\vartheta`$, the [level places](../definitions/grh_data_level_places.md) of $`\vartheta`$. Its chosen-place map is the [projection](../definitions/grh_data_chosen.md) $`(i,w)\mapsto w`$, which sends a pair $`(i,w)`$ with $`i\in\{0,1\}`$ and $`w\in\mathcal P_i`$, a [chosen place above](../definitions/grh_chosen_place.md) $`g_i`$, to the underlying finite place $`w`$. By [the range of the chosen-place projection](grh_range_chosen.md) and the definition of a chosen place, its image is $`C_D`$. The map is injective, by the injectivity part of the fact that the chosen places are [apart](../definitions/grh_is_conj_apart.md). Its index set is finite, so $`C_D`$ is finite and the chosen-place product has one factor for each $`w\in C_D`$. The twist-place map sends each element of the finite index set given by $`Q_\vartheta`$ to its underlying place. Its image is $`Q_\vartheta`$ and its product likewise has one factor per member. The definitions of $`\mathfrak m_{\mathsf P_\vartheta}(c)`$ and of the [level modulus](../definitions/grh_level_modulus.md) $`\mathfrak m_S(c)`$ therefore give the stated ideal, since the flag has default value true, which includes the twist-place product.

Because $`c\ne 0`$, [the description of the finite places of the level modulus](grh_places_level_modulus.md) identifies the finite places dividing this modulus with the image of the map on the disjoint union of the two index sets that applies the chosen-place map on the first summand and the twist-place map on the second. Any place in that image has a preimage in one of the two summands and thus belongs to $`C_D`$ or $`Q_\vartheta`$. Conversely, a preimage under either individual map gives a preimage under the combined map by inclusion into the corresponding summand. Hence the image is $`C_D\cup Q_\vartheta`$. By the definition of the set of places dividing a modulus, $`w\in\mathrm{places}(\mathfrak m)`$ means precisely that the modulus ideal is contained in $`\mathfrak p_w`$. This gives the displayed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L102-L103)

```lean
/-- For c ≠ 0 and a tame character ϑ, the finite places of E dividing the modulus M^c·Q attached
to ϑ are exactly the chosen places (`Data.IsChosen`) together with the places in the set Q of
ϑ. -/
lemma places_modulus_eq_union ϑ : (D.𝔪 ϑ c).places =
  {w | D.IsChosen w} ∪ ϑ.Q := by simp [places_levelModulus, levelPlaces, range_chosen]
```
