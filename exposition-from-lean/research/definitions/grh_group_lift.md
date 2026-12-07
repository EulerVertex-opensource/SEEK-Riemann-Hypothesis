---
type: definition
title: "Chosen adelic lift of a first-block residue family"
status: draft
depends_on: [grh_lift_residue, grh_data_t, grh_first_block_hom, grh_data_level_places, grh_first_block, grh_data_tame_char, grh_row_index, grh_block_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.groupLift"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "149-150"
  statement_hash: "159b772434af"
  proof_hash: "3980f6431d88"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter datum, $`D`$ admissible data for $`P`$, and $`\vartheta`$ a [tame character](grh_data_tame_char.md) of $`D`$. Write $`E`$ for the associated CM field, $`I_Y`$ for the [row indices](grh_row_index.md), the basis index set of $`Y_0`$, and $`Q`$ for the finite set of twist places of $`\vartheta`$. Let $`m`$ be the number of theta lifts and $`t=5r`$ the [auxiliary rank](grh_data_t.md). The matrix index set is the [iterated disjoint union](grh_block_index.md) $`B=I_Y\sqcup\{0,\ldots,t-1\}^{\sqcup m}`$, formed by starting with $`I_Y`$ and adjoining $`m`$ disjoint copies of $`\{0,\ldots,t-1\}`$. The [first-block embedding](grh_first_block.md) $`u:I_Y\hookrightarrow B`$ is the identity at stage zero and follows the left inclusion at each successive stage.

For a finite place $`w`$ of $`E`$, let $`k_w`$ be the residue field of the ring of integers of the completion $`E_w`$. Let $`C`$ be the chosen index set of the [level places](grh_data_level_places.md) $`\mathsf P_\vartheta`$, consisting of pairs $`c=(i,w)`$ with $`i\in\{0,1\}`$ and $`w`$ a finite place whose prime ideal contains both $`g_i`$ and the image of $`\overline{\pi_G}`$. Write $`w_c=w`$. An input $`s`$ is an element of the group $`\mathsf G`$ of families $`(s_c)_{c\in C}`$ with $`s_c\in\mathrm{GL}_{I_Y}(k_{w_c})`$.

Index the full level family by $`C\sqcup Q`$, using $`w_c`$ at a chosen index $`c`$ and $`w`$ at a twist index $`w\in Q`$. Form the residue family $`a`$ by

```math
a_{c}=\mathrm{diag}_u(s_c,1)\quad(c\in C),\qquad a_{w}=I_B\quad(w\in Q).
```

Here $`\mathrm{diag}_u(s_c,1)`$ is the [first-block homomorphism](grh_first_block_hom.md): it acts by $`s_c`$ on the first block $`u(I_Y)`$ and by the identity on its complement, with both off-diagonal blocks zero. We write $`\widetilde s_\vartheta`$ for the element

```math
\widetilde s_\vartheta=\widetilde a\in K_0(E,B),\qquad K_0(E,B)=\{k\in\mathrm{GL}_B(\widehat{\mathcal O}_E):k^*k=I_B\},
```

where $`\widetilde a`$ is the [chosen lift](grh_lift_residue.md) of the residue family $`a`$. Here $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place, and $`k^*`$ is the conjugate transpose for the CM involution. The level family is finite and consists of distinct places, with no member conjugate to any member, including itself. For this family, the chosen lift is the fixed element provided by the lifting of residue matrices to integral unitary adeles. It reduces to $`a`$ at the indexed places and has identity local component outside those places and their conjugates.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L149-L150)

```lean
/-- For s in 𝖦, a chosen element of K₀ on Y_m reducing to diag(s, 1) at the places above g and
to 1 at Q. -/
def Data.groupLift :=
  liftResidue (firstBlockHom (D.levelPlaces ϑ) (@BlockIndex.firstBlock _ (Fin D.t) D.m) s)
```
