---
type: lemma
title: "Equivariance of the auxiliary lift θ_j^* for the finite group G = ∏ GL_r(𝔽_w)"
status: draft
source:
  kind: note
depends_on: [grh_inner_aux_lift, grh_theta_mul_eq_theta_form_action, grh_reduce_family_lift_residue, grh_exists_theta_to_principal_forms, grh_inner_at_form_action, grh_inner_form_rep]
uses_definitions: [grh_aux_lift, grh_principal_rep, grh_aux_pair, grh_form_action, grh_parameters_2, grh_data_2, grh_lift_index, grh_space_w, grh_principal_forms, grh_form_v, grh_lift_residue, grh_inner_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.auxLift_principalRep"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "152-158"
  statement_hash: "c4d62f557522"
  proof_hash: "807a5b6c4b66"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, $`\vartheta`$ a tame character of $`D`$, and $`j`$ a [lift index](../definitions/grh_lift_index.md) ($`1\le j\le m`$). Write $`W_j`$ for the rank-$`r`$ Hermitian [signed diagonal space](../definitions/grh_space_w.md), and let $`\mathcal F_D(W_j)`$ be the complex space of [principal-level forms](../definitions/grh_principal_forms.md) on $`W_j`$ of [doubled row parameter](../definitions/grh_param_w.md) $`l_W`$, those fixed by the principal level at the chosen places above $`g_0,g_1`$. Let $`\mathsf G=\prod_w\mathrm{GL}_r(\mathbb F_w)`$ over those chosen places $`w`$. The group $`\mathsf G`$ acts on $`\mathcal F_D(W_j)`$ by the [residue-group representation](../definitions/grh_principal_rep.md) $`\rho_{D,W_j}`$, which is the action of a lift of $`s`$ to $`K_0`$ through reduction at the chosen places. Let $`V_j=I_{r+t}`$ be the space of the [auxiliary pair](../definitions/grh_aux_pair.md) $`O=O_{\vartheta,j}`$. The group $`\mathsf G`$ acts on the space $`\mathcal F_V`$ of [algebraic forms at auxiliary level](../definitions/grh_form_v.md) on $`V_j`$ by the [determinant-twisted right translation](../definitions/grh_form_action.md) $`\rho_O`$, which is the character $`\prod_w\psi_w(\det s_w)`$ times translation by $`\mathrm{diag}(s,1)`$. Let $`\theta^*_{\vartheta,j}\colon\mathcal F_D(W_j)\to\mathcal F_V`$ be the $`\mathbb C`$-linear [auxiliary lift](../definitions/grh_aux_lift.md), defined as the Hilbert-space adjoint of a chosen linear map $`L_j\colon\mathcal F_V\to\mathcal F_D(W_j)`$ with $`L_j\Xi=\theta_O\Xi`$; its existence for $`j`$ a lift index is the [realization of the auxiliary theta lift in the space of principal-level forms](grh_exists_theta_to_principal_forms.md). Then for all $`s\in\mathsf G`$ and $`y\in\mathcal F_D(W_j)`$,
```math
\theta^*_{\vartheta,j}\bigl(\rho_{D,W_j}(s)y\bigr)=\rho_O(s)\bigl(\theta^*_{\vartheta,j}y\bigr).
```

## Proof

Write $`\theta^*=\theta^*_{\vartheta,j}`$. Both sides are elements of the finite-dimensional inner product space $`\mathcal F_V`$. Nondegeneracy of the inner product means it suffices to show $`\langle\mathrm{LHS},\Xi\rangle=\langle\mathrm{RHS},\Xi\rangle`$ for every $`\Xi\in\mathcal F_V`$.

The action $`\rho_O(s)`$ is bijective on $`\mathcal F_V`$, because it is a representation of a group. So $`\Xi`$ ranges over all of $`\mathcal F_V`$ exactly when $`\Xi=\rho_O(s)\Xi'`$ for $`\Xi'`$ ranging over $`\mathcal F_V`$. It therefore suffices to test against $`\rho_O(s)\Xi'`$.

LHS pairing. By the [adjointness of the auxiliary theta lift](grh_inner_aux_lift.md), $`\langle\theta^*y',\Xi\rangle=\langle y',\theta_O\Xi\rangle_{\mathrm{Pet}}`$ for any $`y'\in\mathcal F_D(W_j)`$, where $`\langle\cdot,\cdot\rangle_{\mathrm{Pet}}`$ is the Petersson product. Taking $`y'=\rho_{D,W_j}(s)y`$ and $`\Xi=\rho_O(s)\Xi'`$ gives
```math
\langle\mathrm{LHS},\rho_O(s)\Xi'\rangle=\bigl\langle\rho_{D,W_j}(s)y,\ \theta_O(\rho_O(s)\Xi')\bigr\rangle_{\mathrm{Pet}}.
```

Intertwining $`\theta_O`$. Let $`k=\widetilde s_{\mathbf w}`$ be the [chosen lift](../definitions/grh_lift_residue.md) of $`s`$ to $`K_0`$. By the [reduction of the chosen residue lift](grh_reduce_family_lift_residue.md), its reduction at the chosen places is $`s`$. Then the [finite adelic equivariance of the auxiliary theta lift](grh_theta_mul_eq_theta_form_action.md) states $`(\theta_O\Xi')(g\cdot(1,k))=\theta_O(\rho_O(s)\Xi')(g)`$ for every $`g`$. So $`\theta_O(\rho_O(s)\Xi')`$ is the right translate of $`\theta_O\Xi'`$ by $`(1,k)`$.

By definition of $`\rho_{D,W_j}`$, $`\rho_{D,W_j}(s)y`$ is the right translate of $`y`$ by $`k`$, restricted to the principal-level vectors.

Petersson invariance. The Petersson product is invariant under simultaneous right translation by $`(1,k)`$. This follows from the invariance of the Petersson product under finite-adelic right translation, which gives $`\langle R_{V,e}(k)a,R_{V,e}(k)b\rangle=\langle a,b\rangle`$ for the right translation $`R_{V,e}`$. So
```math
\bigl\langle\rho_{D,W_j}(s)y,\ \theta_O(\rho_O(s)\Xi')\bigr\rangle_{\mathrm{Pet}}=\langle y,\theta_O\Xi'\rangle_{\mathrm{Pet}}.
```

Back to the pairing. For $`j`$ a lift index, $`\theta_O\Xi'`$ equals $`L_j\Xi'`$ as a function, by the defining property of the choice. So $`\langle y,\theta_O\Xi'\rangle_{\mathrm{Pet}}=\langle y,L_j\Xi'\rangle`$ in $`\mathcal F_D(W_j)`$. By the defining property of the adjoint, this is $`\langle\theta^*y,\Xi'\rangle`$. Therefore $`\langle\mathrm{LHS},\rho_O(s)\Xi'\rangle=\langle\theta^*y,\Xi'\rangle`$.

RHS pairing. $`\langle\rho_O(s)(\theta^*y),\rho_O(s)\Xi'\rangle=\langle\theta^*y,\Xi'\rangle`$, by the unitarity of $`\rho_O`$, which is the [invariance of the twisted pairing under the residue-group action](grh_inner_at_form_action.md) specialised to $`\sigma=1`$, where the [twisted pairing](../definitions/grh_inner_at.md) $`\langle\cdot,\cdot\rangle_\sigma`$ is the inner product.

The two pairings agree for all $`\Xi'`$, hence $`\mathrm{LHS}=\mathrm{RHS}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L152-L158)

```lean
/-- For 1 ≤ j ≤ m, θ_j^* is equivariant for the product of the GL_r(𝔽_w) over the chosen w above
g: it intertwines `Data.principalRep` on forms on W_j with `AuxPair.formAction` on forms on V_j. -/
lemma Data.auxLift_principalRep s y : D.auxLift ϑ j (D.principalRep _ s y) =
  (D.auxPair ϑ j).formAction s (D.auxLift ϑ j y) := ext_inner_right ℂ
  (((formAction _).apply_bijective s).2.forall.2 fun Ξ ↦ by
  rw [inner_auxLift, ← funext (theta_mul_eq_theta_formAction _ _ (reduceFamily_liftResidue s) Ξ),
    ← (exists_theta_to_principalForms ..).choose_spec j.2]; exact
    (inner_formRep ..).trans ((innerAt_formAction ..).trans
    ((exists_theta_to_principalForms ..).choose.adjoint_inner_left ..)).symm)
```
