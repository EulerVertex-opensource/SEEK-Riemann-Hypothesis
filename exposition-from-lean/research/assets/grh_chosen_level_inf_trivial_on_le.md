---
type: lemma
title: "The chosen level intersected with local triviality lies in the combined congruence subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_level_of]
uses_definitions: [grh_chosen_level, grh_level_of_2, grh_data_level_places, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_pi_g_bar, grh_place_at, grh_trivial_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.chosenLevel_inf_trivialOn_le"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "207-209"
  statement_hash: "c639cdabefbb"
  proof_hash: "0697408c1802"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$. Let $`n`$ be any finite index set, let $`E`$ be the CM field of $`D`$, and write $`Q`$ for the finite set of places recorded in $`\vartheta`$. Work in the finite adelic unitary group $`G_f(E,n)`$ for the identity Hermitian form. Write $`K_f(E,n)`$ for its subgroup of matrices integral and invertible over the ring of integral finite adeles. For $`g\in G_f(E,n)`$, let $`g_w\in\mathrm{GL}_n(E_w)`$ be its component at $`w`$. For $`g\in K_f(E,n)`$, write $`\mathrm{red}_w(g)\in\mathrm{GL}_n(k_w)`$ for its reduction, where $`k_w`$ is the residue field of $`E_w`$.

The chosen places are indexed by pairs $`(i,w)`$ with $`i\in\{0,1\}`$ and $`w`$ a finite place whose prime ideal contains both $`\overline{\pi_G}`$, the [complex conjugate of the image of the level element](../definitions/grh_pi_g_bar.md), and the image of the $`i`$-th level prime of $`D`$. The [combined family](../definitions/grh_place_at.md) $`(w_u)_u`$ of the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_\vartheta`$ is indexed by the disjoint union of these pairs and the elements of $`Q`$, with each index sent to its underlying place. Let $`K_{\mathrm{chosen}}`$ be the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md), the subgroup of $`K_f(E,n)`$ whose reductions at all chosen places are the identity. Let $`L_{D,\vartheta}`$ be the subgroup of $`K_f(E,n)`$ whose reductions at all indices of the combined family are the identity. Then

```math
K_{\mathrm{chosen}}\cap\{g\in G_f(E,n):\forall w\in Q,\ g_w=I_n\}\ \subseteq\ L_{D,\vartheta}.
```

## Proof

Take $`g`$ in the intersection. By the [membership criterion for a level subgroup](grh_mem_level_of.md) applied to the definition of $`K_{\mathrm{chosen}}`$, $`g`$ belongs to $`K_f(E,n)`$ and its family of reductions at the chosen places lies in the trivial subgroup of the product of the corresponding residue-field general linear groups. The identity of this product is the family of identity matrices. Thus, at each chosen index $`(i,w)`$, the $`w`$-reduction of $`g`$ is $`I_n`$. By the definitions of $`\mathsf P_\vartheta`$ and of the combined family $`(w_u)_u`$, this gives the required reduction at every index in the chosen summand of the combined family.

At an index in the other summand, the underlying place is some $`w\in Q`$. By the membership criterion for the subgroup trivial on a set of places, the local component $`g_w`$ is $`I_n`$. Since $`g`$ belongs to $`K_f(E,n)`$, the fact that an identity local component reduces to the identity gives $`\mathrm{red}_w(g)=I_n`$. This supplies the identity reduction at every index in the $`Q`$ summand.

The two summands exhaust the combined index set. By the definition of the simultaneous reduction $`\mathrm{red}_{\mathbf w}`$, the combined reduction has precisely these reductions as its coordinates. Equality at every index gives equality of the family with the identity family, so the combined reduction lies in the trivial subgroup. Applying the membership criterion for a level subgroup with the same membership $`g\in K_f(E,n)`$ now gives $`g\in L_{D,\vartheta}`$, proving the inclusion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L207-L209)

```lean
lemma chosenLevel_inf_trivialOn_le {n} [Fintype n] : chosenLevel ⊓ Gf.trivialOn n ϑ.Q ≤
  levelOf (D.levelPlaces ϑ).placeAt ⊥ := fun _ ⟨h, k⟩ ↦ mem_levelOf.2 ⟨_, funext (Sum.rec
  (congrFun (mem_levelOf.1 h).2) (Kf.reduceAt_eq_one_of_atPlace <| Gf.mem_trivialOn.1 k _ ·.2))⟩
```
