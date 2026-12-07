---
type: lemma
title: "The level for $Y_j$ is contained in the chosen level"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_level_y, grh_chosen_level, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_data_e, grh_data_y, grh_row_index, grh_level_of_2, grh_data_level_places, grh_place_at, grh_data_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.levelY_le_chosenLevel"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "32-33"
  statement_hash: "86c3fcd83e26"
  proof_hash: "6da248222f3b"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$, and let $`j\in\mathbb N`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$ and let $`I=I_{Y_j}`$ be the [basis index set](../definitions/grh_data_y.md) of $`Y_j`$. The index set $`I`$ consists of the set $`I_Y`$ of [row indices](../definitions/grh_row_index.md) followed by $`j`$ disjoint copies of $`\{0,\ldots,t-1\}`$, where $`t=5r`$. Let $`G_f(E,I)`$ be the group of invertible $`I\times I`$ matrices over the finite adeles of $`E`$ satisfying $`u^*u=1`$, with $`u^*`$ the conjugate transpose. Let $`K_0`$ be its standard lattice stabilizer, the intersection of $`G_f(E,I)`$ with the general linear group over the integral finite adeles of $`E`$.

The chosen places are indexed by pairs $`(i,w)`$ with $`i\in\{0,1\}`$ and $`w`$ a finite place of $`E`$ whose prime ideal contains both $`g_i`$ and the conjugate of the image of $`\pi_G`$ in $`\mathcal O_E`$. Write $`C_D`$ for this index set and $`Q_\vartheta`$ for the finite set of places carried by $`\vartheta`$. The [level subgroup](../definitions/grh_level_y.md) of $`Y_j`$ $`K^Y_{\vartheta,j}`$ consists of the elements of $`K_0`$ whose reduction is the identity at every place indexed by $`C_D\sqcup Q_\vartheta`$. The [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md) $`K_{\mathrm{chosen}}`$ in the same ambient group consists of the elements of $`K_0`$ whose reduction is the identity at every place indexed by $`C_D`$. Then

```math
K^Y_{\vartheta,j}\subseteq K_{\mathrm{chosen}}.
```

## Proof

For a family of places $`\mathbf w=(w_a)_{a\in A}`$, let $`\mathrm{red}_A`$ be the simultaneous reduction $`\mathrm{red}_{\mathbf w}`$, which sends $`u\in K_0`$ to the tuple of its reductions in $`\prod_{a\in A}\mathrm{GL}_I(k_{w_a})`$, where $`k_w`$ is the residue field at $`w`$. By the definition of the [congruence level subgroup](../definitions/grh_level_of_2.md), the level defined using this family and the trivial subgroup is the image of $`\ker\mathrm{red}_A`$ under the inclusion $`K_0\hookrightarrow G_f(E,I)`$. Indeed, the preimage of the trivial subgroup under $`\mathrm{red}_A`$ consists exactly of the elements whose reduction tuple is the identity.

The definitions of the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_\vartheta`$ and of their [combined family](../definitions/grh_place_at.md) give the place $`w`$ at the left summand index $`(i,w)\in C_D`$ of $`C_D\sqcup Q_\vartheta`$. This is exactly the [underlying place](../definitions/grh_data_chosen.md) $`w`$ of $`(i,w)`$. If $`u\in\ker\mathrm{red}_{C_D\sqcup Q_\vartheta}`$, evaluate the equality $`\mathrm{red}_{C_D\sqcup Q_\vartheta}(u)=1`$ at the left summand index of each $`c\in C_D`$. The resulting equality says that the $`c`$-coordinate of $`\mathrm{red}_{C_D}(u)`$ is the identity. Thus $`\mathrm{red}_{C_D}(u)=1`$ by coordinatewise equality, so $`\ker\mathrm{red}_{C_D\sqcup Q_\vartheta}\subseteq\ker\mathrm{red}_{C_D}`$. Taking images under the same inclusion preserves this containment, giving the stated inclusion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L32-L33)

```lean
lemma Data.levelY_le_chosenLevel : levelY ϑ j ≤ chosenLevel :=
  Subgroup.map_mono fun _ e ↦ congr(($e <| .inl ·))
```
