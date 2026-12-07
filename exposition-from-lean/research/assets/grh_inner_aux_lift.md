---
type: lemma
title: "Adjointness of the auxiliary theta lift"
status: draft
source:
  kind: note
depends_on: [grh_exists_theta_to_principal_forms]
uses_definitions: [grh_aux_lift, grh_space_w, grh_aux_pair, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_principal_forms, grh_type_kernel, grh_param_w, grh_signs_w, grh_form_v, grh_aux_pair_det_exp, grh_aux_pair_level_group, grh_aux_level_char, grh_aux_pair_theta, grh_space_petersson, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.inner_auxLift"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "105-106"
  statement_hash: "61f188521f69"
  proof_hash: "5ab6c937ed11"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$. Let $`j\in\mathbb N`$ satisfy $`1\le j\le m`$, where $`m`$ is the number of theta lifts of $`D`$. Write $`W_j`$ for the [signed diagonal space](../definitions/grh_space_w.md) and $`O_j=O_{\vartheta,j}`$ for the [auxiliary pair](../definitions/grh_aux_pair.md), and let $`V_j=I_{r+t}`$ be the definite member of this pair, where $`r`$ is the row rank of $`D`$ and $`t=5r`$.

Let $`\mathcal P_j=\mathcal F_D(W_j)`$ be the complex subspace of [principal-level forms](../definitions/grh_principal_forms.md): forms of type $`e_{l_W,\varepsilon_j}`$, the [product kernel](../definitions/grh_type_kernel.md) for the [doubled row parameter](../definitions/grh_param_w.md) $`l_W`$ and the [signs](../definitions/grh_signs_w.md) $`\varepsilon_j`$, fixed by the principal congruence level at the chosen places above $`g_0`$ and $`g_1`$. Let $`\mathcal A_j=\mathcal F_V`$ be the space of [algebraic forms at auxiliary level](../definitions/grh_form_v.md) of $`O_j`$, on $`V_j`$, of weight $`(\kappa_{O_j},e_{O_j})`$, with $`e_{O_j}`$ the [determinant exponent](../definitions/grh_aux_pair_det_exp.md), and level the [congruence subgroup](../definitions/grh_aux_pair_level_group.md) $`K_{O_j}`$, acting through the [auxiliary level character](../definitions/grh_aux_level_char.md) $`\bar\chi_{O_j}`$ pulled back by reduction. Equip $`\mathcal A_j`$ with its complex class-sum inner product, conjugate-linear in the first argument.

For every $`y\in\mathcal P_j`$ and every $`\Xi\in\mathcal A_j`$, the [auxiliary lift](../definitions/grh_aux_lift.md) $`\theta_j^*=\theta^*_{\vartheta,j}`$ satisfies
```math
\bigl\langle\theta_j^*y,\Xi\bigr\rangle_{\mathcal A_j}
=\bigl\langle y,\theta_{O_j}(\Xi)\bigr\rangle.
```
On the right, $`y`$ is viewed as its underlying function, and $`\theta_{O_j}(\Xi)`$ is the [theta transform](../definitions/grh_aux_pair_theta.md) as a function on the adelic group of $`W_j`$, obtained from the standard class sum at the level of $`O_j`$. The [Petersson pairing](../definitions/grh_space_petersson.md) integrates $`\overline{y(g)}\,\theta_{O_j}(\Xi)(g)`$ against the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) $`\mu_{W_j}`$.

## Proof

Let $`L_j\colon\mathcal A_j\to\mathcal P_j`$ be the complex-linear map chosen in the definition of $`\theta^*_{\vartheta,j}`$ from the [realization of the auxiliary theta lift in the space of principal-level forms](grh_exists_theta_to_principal_forms.md). Since $`j`$ belongs to the inclusive interval $`[1,m]\cap\mathbb N`$, the specification of this witness gives equality of the underlying function of $`L_j\Xi`$ with $`\theta_{O_j}(\Xi)`$ for every $`\Xi\in\mathcal A_j`$.

By definition, $`\theta_j^*=L_j^*`$. The defining property of the adjoint gives
```math
\bigl\langle\theta_j^*y,\Xi\bigr\rangle_{\mathcal A_j}
=\bigl\langle y,L_j\Xi\bigr\rangle_{\mathcal P_j}.
```
The inner product on $`\mathcal P_j`$ is inherited from the ambient space of forms, whose inner product is the Petersson product by definition. Thus the last expression is the Petersson pairing of the underlying functions of $`y`$ and $`L_j\Xi`$. Substituting the witness equality for the second function gives the asserted identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L105-L106)

```lean
/-- Adjointness for 1 ≤ j ≤ m: the class sum inner product of θ_j^* y with a form Ξ on V_j
equals the Petersson product on W_j of y with the theta lift θΞ for the pair (W_j, V_j). -/
lemma Data.inner_auxLift y Ξ : inner ℂ (D.auxLift ϑ j y) Ξ = (D.spaceW j).petersson y ((D.auxPair ϑ
  j).θ Ξ) := (exists_theta_to_principalForms ..).choose_spec j.2 Ξ ▸ LinearMap.adjoint_inner_left ..
```
