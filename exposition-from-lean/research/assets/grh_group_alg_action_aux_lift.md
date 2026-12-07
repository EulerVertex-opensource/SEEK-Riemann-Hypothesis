---
type: lemma
title: "The auxiliary lift intertwines the group algebra actions"
status: draft
source:
  kind: note
depends_on: [grh_aux_lift_principal_rep, grh_as_algebra_hom_eq_sum]
uses_definitions: [grh_lift_index, grh_aux_lift, grh_principal_rep, grh_aux_pair, grh_parameters_2, grh_data_2, grh_data_g, grh_row_index, grh_data_tame_char, grh_principal_forms, grh_space_w, grh_form_v, grh_form_action, grh_data_level_places, grh_data_chosen, grh_chosen_gl, grh_group_alg_action]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.groupAlgAction_auxLift"
  module: "New.Rows.RowVolume"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/RowVolume.lean"
  lines: "67-70"
  statement_hash: "775c0820fc3a"
  proof_hash: "31fd454a3f03"
---

## Statement

Let $`P`$ be a [parameter object](../definitions/grh_parameters_2.md) and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`\mathsf G`$ be the [product](../definitions/grh_data_g.md) of $`\mathrm{GL}_{I_Y}(k_w)`$ over the pairs $`(i,w)`$ with $`i\in\{0,1\}`$ and $`w`$ a finite place of the field $`E`$ of $`D`$ whose prime ideal contains both $`g_i`$ and $`\overline{\pi_G}`$. Here $`I_Y`$ is the set of [row indices](../definitions/grh_row_index.md) and $`k_w`$ is the residue field at $`w`$.

Take a [tame character](../definitions/grh_data_tame_char.md) $`\vartheta`$ of $`D`$ and $`j`$ in the [set of lift indices](../definitions/grh_lift_index.md) $`J_{\mathrm{lift}}=\{1,\ldots,m\}\subseteq\mathbb N`$. Let $`H_j=\mathcal F_D(W_j)`$ be the space of [principal-level forms](../definitions/grh_principal_forms.md) on the [signed diagonal space](../definitions/grh_space_w.md) $`W_j`$, and let $`\mathcal F_V`$ be the space of [algebraic forms at auxiliary level](../definitions/grh_form_v.md) of the [auxiliary pair](../definitions/grh_aux_pair.md) $`O=O_{\vartheta,j}`$. Write $`\theta^*_{\vartheta,j}\colon H_j\to \mathcal F_V`$ for the complex-linear [auxiliary lift](../definitions/grh_aux_lift.md). Let $`\widetilde\rho_j`$ be the extension of the [principal-level representation](../definitions/grh_principal_rep.md) $`\rho_{D,W_j}`$ to $`\mathbb C[\mathsf G]`$, and write $`\rho_O(x)`$ for the operator on $`\mathcal F_V`$ obtained by extending the [determinant-twisted right translation](../definitions/grh_form_action.md) $`\rho_O`$ to $`\mathbb C[\mathsf G]`$. Then for every $`x\in\mathbb C[\mathsf G]`$ and every $`y\in H_j`$,

```math
\theta^*_{\vartheta,j}\bigl(\widetilde\rho_j(x)y\bigr)=\rho_O(x)\bigl(\theta^*_{\vartheta,j}(y)\bigr).
```

## Proof

Write $`\rho_j=\rho_{D,W_j}`$ for the principal representation on $`H_j`$, and $`\rho_O`$ for the action on $`\mathcal F_V`$. Both are representations of $`\mathsf G`$. Indeed, the auxiliary pair $`O_{\vartheta,j}`$ uses the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_\vartheta`$, whose chosen-place family is exactly the family of [underlying chosen places](../definitions/grh_data_chosen.md) $`(i,w)\mapsto w`$. By the definition of the [product of general linear groups at the chosen places](../definitions/grh_chosen_gl.md) $`\mathcal G^{\mathrm{ch}}_{\mathsf P_\vartheta,I_Y}`$, the group of $`\rho_O`$ is the product over that family with matrix index set $`I_Y`$, which is the defining product for $`\mathsf G`$. This product is finite because the chosen-place index set and the residue fields are finite.

For $`g\in\mathsf G`$, let $`a_g`$ be the coefficient of $`g`$ in $`x`$. The expansion of a group-algebra element acting through a representation writes each extended action as the sum of the corresponding group operators with coefficients $`a_g`$. Also, [the equivariance of the auxiliary lift](grh_aux_lift_principal_rep.md) gives $`\theta^*_{\vartheta,j}(\rho_j(g)y)=\rho_O(g)\theta^*_{\vartheta,j}(y)`$ for each $`g\in\mathsf G`$. Evaluating the operator sums on the indicated vectors and using the complex linearity of $`\theta^*_{\vartheta,j}`$ gives

```math
\begin{aligned}
\theta^*_{\vartheta,j}\bigl(\widetilde\rho_j(x)y\bigr)
&=\theta^*_{\vartheta,j}\left(\sum_{g\in\mathsf G}a_g\,\rho_j(g)y\right)\\
&=\sum_{g\in\mathsf G}a_g\,\theta^*_{\vartheta,j}\bigl(\rho_j(g)y\bigr)\\
&=\sum_{g\in\mathsf G}a_g\,\rho_O(g)\theta^*_{\vartheta,j}(y)\\
&=\rho_O(x)\bigl(\theta^*_{\vartheta,j}(y)\bigr).
\end{aligned}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/RowVolume.lean#L67-L70)

```lean
lemma Data.groupAlgAction_auxLift {ϑ} {j : D.LiftIndex} {x} y :
  D.auxLift ϑ j ((D.principalRep _).asAlgebraHom x y) = (D.auxPair ϑ j).groupAlgAction x (D.auxLift
  ϑ j y) := by erw [AuxPair.groupAlgAction, asAlgebraHom_eq_sum,
  asAlgebraHom_eq_sum]; simp [auxLift_principalRep]; rfl
```
