---
type: lemma
title: "Symmetry of the tuple projection on algebraic forms"
status: draft
source:
  kind: note
depends_on: [grh_inner_at_group_alg_action, grh_tuple_idem_orthogonal]
uses_definitions: [grh_tuple_proj, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_form_v, grh_aux_level, grh_aux_level_char, grh_aux_pair_det_exp, grh_inner_at, grh_chosen_gl, grh_label_idem, grh_tuple_idem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsApt.isSymmetric_tupleProj"
  module: "New.Selmer.AptTuples"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTuples.lean"
  lines: "67-68"
  statement_hash: "2f04fdb8afcd"
  proof_hash: "ed41a4c637ef"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`E`$ be the CM field of $`D`$. Let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) over $`E`$ indexed by $`r`$ and $`n`$. Let $`I_{\mathrm{ch}}`$ be the index set of the chosen places of $`O`$ and let $`k_i`$ be the residue field of the completion of $`E`$ at the chosen place $`w^{\mathrm{ch}}_i`$. For each $`i\in I_{\mathrm{ch}}`$, choose an arbitrary polynomial $`c_i\in k_i[X]`$.

Let $`\mathcal F_V`$ be the [complex space of algebraic forms](../definitions/grh_form_v.md) on $`I_n`$ with level given by the [auxiliary level subgroup](../definitions/grh_aux_level.md) $`\bar K_{S_O,u_O}`$ of the level places of $`O`$ and the injection $`u_O\colon r\hookrightarrow n`$, character the [residue level character](../definitions/grh_aux_level_char.md) $`\bar\chi_O`$, and weight $`(\kappa_O,e_O)`$, where $`e_O`$ is the [determinant exponent](../definitions/grh_aux_pair_det_exp.md) of $`O`$. Equip $`\mathcal F_V`$ with its [inner product](../definitions/grh_inner_at.md) $`\langle\cdot,\cdot\rangle_{\mathrm{id}}`$ for the identity automorphism of $`\mathbb C`$. Let $`T_c=e_c^O`$ be the [endomorphism associated with the tuple of labels](../definitions/grh_tuple_proj.md) $`c`$: the complex-linear action on $`\mathcal F_V`$ of the tensor product of the label idempotents attached to the $`c_i`$ in $`\mathbb C[\prod_{i\in I_{\mathrm{ch}}}\mathrm{GL}_r(k_i)]`$. Here $`\mathrm{GL}_r(k_i)`$ uses $`r`$ as its matrix index set, and the label idempotent is defined to be zero when $`c_i`$ fails the label condition of degree $`|r|`$. Then $`T_c`$ is symmetric, so for every $`x,y\in \mathcal F_V`$,
```math
\langle T_c x,y\rangle=\langle x,T_c y\rangle.
```

## Proof

The auxiliary pair supplies a finite chosen index set $`I_{\mathrm{ch}}`$. Each $`k_i`$ is a finite field, since the residue field of the completion identifies with the quotient of the ring of integers of $`E`$ by the prime ideal of the chosen place. The matrix index set $`r`$ is finite by hypothesis, so [orthogonality of tuple idempotents](grh_tuple_idem_orthogonal.md) gives $`e_c^2=e_c`$ for the given polynomial tuple, including tuples with invalid labels and the empty tuple. By the [local label idempotent formula](../definitions/grh_label_idem.md), each local coefficient function is zero for an invalid label and otherwise depends only on the similarity class of the matrix. Conjugate matrices have the same similarity class, so every local coefficient function is invariant under conjugation. The [tuple idempotent formula](../definitions/grh_tuple_idem.md) multiplies these coefficients, and conjugation in the product group is componentwise. Thus $`e_c`$ has a class function as its coefficient function. These are the two conditions for a central projection in the complex group algebra of the [product of general linear groups at the chosen places](../definitions/grh_chosen_gl.md) $`\mathcal G^{\mathrm{ch}}_{O,r}=\prod_{i\in I_{\mathrm{ch}}}\mathrm{GL}_r(k_i)`$.

Fix $`x,y\in \mathcal F_V`$. Apply [the self-adjointness of central idempotents on auxiliary level forms](grh_inner_at_group_alg_action.md) to $`e_c`$ with the identity ring automorphism of $`\mathbb C`$. This gives
```math
\bigl\langle \rho_O(e_c)x,y\bigr\rangle_{\mathrm{id}}
=
\bigl\langle x,\rho_O(e_c)y\bigr\rangle_{\mathrm{id}},
```
where $`\rho_O`$ is the group algebra action on $`\mathcal F_V`$. By the definition of $`e_c^O`$, $`\rho_O(e_c)=T_c`$. The inner product on the space of level forms is exactly $`\langle\cdot,\cdot\rangle_{\mathrm{id}}`$. Substituting these identifications gives the required equality for the arbitrary pair $`x,y`$, which says that $`T_c`$ is symmetric.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTuples.lean#L67-L68)

```lean
lemma isSymmetric_tupleProj : (tupleProj O c).IsSymmetric :=
  O.innerAt_groupAlgAction (isCentralProj_tupleIdem _) _
```
