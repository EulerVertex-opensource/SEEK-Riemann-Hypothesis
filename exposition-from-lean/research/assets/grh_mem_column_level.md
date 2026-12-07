---
type: lemma
title: "Local valuation criterion for membership in the column level"
status: draft
source:
  kind: note
depends_on: [grh_level_of_le_kf, grh_sub_one_mem_span_iff_at_place, grh_mem_pi_places, grh_int_valuation_pi]
uses_definitions: [grh_column_level, grh_chosen_level, grh_pi_places, grh_data_k, grh_data_chosen, grh_data_pi, grh_congruence_gl, grh_level_of_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.mem_columnLevel"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "161-164"
  statement_hash: "0620298f8ec0"
  proof_hash: "07f4ad38a9b1"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data over $`P`$, and let $`E`$ be its CM field. For $`j\in\mathbb N`$, write $`X_j=\{0,\ldots,\max(n_j-1,0)-1\}\sqcup\{e\}`$, where $`n_j`$ is the rank of $`D`$ at stage $`j`$ and $`e`$ is the distinguished last index. Write $`K^{\mathrm{col}}_j`$ for the [column congruence subgroup](../definitions/grh_column_level.md) at stage $`j`$, and let $`K_{\mathrm{chosen}}`$ be the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md) on $`X_j`$, the subgroup of the integral finite adelic unitary group whose reduction is the identity at each of the [chosen places](../definitions/grh_data_chosen.md). For $`k\in G_f(E,X_j)`$, let $`k_w\in\mathrm{GL}_{X_j}(E_w)`$ denote its component at a finite place $`w`$. Let $`v_w`$ be the multiplicative valuation on $`E_w`$, with value $`0`$ at zero and values in the multiplicative group $`\{\exp(t):t\in\mathbb Z\}`$ with zero adjoined, and write $`\exp(-1)`$ for the element of this value group corresponding to $`-1\in\mathbb Z`$. Let $`\mathcal P_\pi`$ be the set of [finite places dividing](../definitions/grh_pi_places.md) $`\pi`$. Then for every $`j\in\mathbb N`$ and every $`k\in G_f(E,X_j)`$,
```math
k\in K^{\mathrm{col}}_j\quad\Longleftrightarrow\quad k\in K_{\mathrm{chosen}}\ \text{and}\ \forall w\in \mathcal P_\pi,\ \forall b\in X_j,\quad v_w\bigl((k_w-I)_{e b}\bigr)\le\exp(-1).
```

## Proof

Fix $`j`$ and $`k`$. Let $`\widehat{\mathcal O}_E`$ be the subring of the finite adeles integral at every finite place, and let $`M`$ be the $`\widehat{\mathcal O}_E`$-span of the diagonal image of the [chosen algebraic integer](../definitions/grh_data_pi.md) $`\pi`$ in the finite adeles. By the definitions of $`K^{\mathrm{col}}_j`$ and of the [row congruence subgroup](../definitions/grh_congruence_gl.md) $`\Gamma_e(M)`$, membership in $`K^{\mathrm{col}}_j`$ is equivalent to membership in $`K_{\mathrm{chosen}}`$ together with two conditions on the underlying adelic matrix of $`k`$: it belongs to $`\mathrm{GL}_{X_j}(\widehat{\mathcal O}_E)`$, and $`(k-I)_{e b}\in M`$ for every $`b\in X_j`$. The row index is $`e`$ because the row selector is the inclusion of the one-point summand $`\{e\}`$.

Both sides of the desired equivalence require $`k\in K_{\mathrm{chosen}}`$, so assume this condition. Since $`K_{\mathrm{chosen}}`$ is defined as a [congruence level subgroup attached to a family of finite places](../definitions/grh_level_of_2.md), [such a level subgroup is contained](grh_level_of_le_kf.md) in $`K_0`$, so $`k\in K_0(E,X_j)`$. By definition of $`K_0`$, the underlying adelic matrix then belongs to $`\mathrm{GL}_{X_j}(\widehat{\mathcal O}_E)`$. For each $`b\in X_j`$, apply the [local valuation criterion for an entry of an integral unitary matrix minus the identity](grh_sub_one_mem_span_iff_at_place.md) to this integral adelic element, with generator $`\pi`$ and indices $`e,b`$. Writing $`\mathfrak p_w`$ for the prime ideal corresponding to $`w`$ and $`\lvert\cdot\rvert_w`$ for the $`w`$-adic valuation on $`\mathcal O_E`$, it gives
```math
(k-I)_{e b}\in M\quad\Longleftrightarrow\quad
\forall w\text{ with }\pi\in\mathfrak p_w,\quad v_w\bigl((k_w-I)_{e b}\bigr)\le \lvert\pi\rvert_w.
```
By the [description of membership](grh_mem_pi_places.md) in $`\mathcal P_\pi`$, the places quantified over here are exactly those in $`\mathcal P_\pi`$. At each of them, the [valuation of the chosen level element](grh_int_valuation_pi.md) gives $`\lvert\pi\rvert_w=\exp(-1)`$. Taking the equivalence for every $`b\in X_j`$ and commuting the universal quantifiers over $`b`$ and over these places gives the asserted local condition. Reinstating the common chosen-level condition proves the equivalence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L161-L164)

```lean
lemma mem_columnLevel {k} : k ∈ D.columnLevel j ↔ k ∈ chosenLevel ∧ ∀ w ∈ D.piPlaces, ∀ b,
  v (((k.atPlace w).1 - 1) (.inr ()) b) ≤ .exp
  (-1) := and_congr_right fun h ↦ (and_iff_right (levelOf_le_Kf h)).trans ((forall₂_congr fun _ _ ↦
  sub_one_mem_span_iff_atPlace (levelOf_le_Kf h)).trans (by grind [mem_piPlaces, intValuation_pi]))
```
