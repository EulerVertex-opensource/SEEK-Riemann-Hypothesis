---
type: definition
title: "Auxiliary adjoint lift restricted to good forms"
status: draft
depends_on: [grh_aux_lift, grh_good_forms, grh_data_tame_char, grh_space_w, grh_aux_pair, grh_principal_forms, grh_form_v, grh_principal_rep, grh_lift_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.goodLift"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "237-237"
  statement_hash: "230600f4cea8"
  proof_hash: "02a6bfff0634"
uses_definitions: []
---

## Statement

Let $`P`$ be parameters, $`D`$ admissible data for $`P`$, $`\vartheta`$ a [weight-zero automorphic character with prescribed tame support](grh_data_tame_char.md), and $`j\in\mathbb N`$. The good lift is the complex-linear auxiliary adjoint lift restricted to the subspace of good principal forms; we write it $`\theta_{\vartheta,j}^{*}\big|_{\mathcal F_D^{\mathrm{good}}(W_j)}`$.

Let $`W_j`$ be the [signed diagonal space](grh_space_w.md) at stage $`j`$, let $`O=O_{\vartheta,j}`$ be the [auxiliary pair](grh_aux_pair.md) of $`D`$ at $`(\vartheta,j)`$, and put
```math
H_j=\mathcal F_D(W_j),\qquad
A_{\vartheta,j}=\mathcal F_V(O),
```
```math
T_j=\rho_{D,W_j}(e_0),
\qquad G_j=\mathrm{im}(T_j)\subseteq H_j.
```
Here $`\mathcal F_D(W_j)`$ is the space of [forms fixed by the principal level at the chosen places](grh_principal_forms.md), $`\mathcal F_V(O)`$ is the space of [algebraic forms at auxiliary level](grh_form_v.md) of $`O`$, $`\rho_{D,W_j}`$ is the [residue-group representation on principal-level forms](grh_principal_rep.md), extended linearly to the group algebra, and $`e_0`$ is the sum of the good tuple idempotents. Thus $`G_j=\mathcal F_D^{\mathrm{good}}(W_j)`$, the [subspace of good forms](grh_good_forms.md). Let $`L_{\vartheta,j}:A_{\vartheta,j}\to H_j`$ be the complex-linear map chosen in the definition of the [adjoint auxiliary theta lift](grh_aux_lift.md), using the [realization of the auxiliary theta lift in the space of principal-level forms](../assets/grh_exists_theta_to_principal_forms.md); its defining specification is
```math
j\in J_{\mathrm{lift}}\ \Longrightarrow\
\forall\Xi\in A_{\vartheta,j},\quad
L_{\vartheta,j}\Xi=\theta_O\Xi\ \text{as functions},
```
where $`J_{\mathrm{lift}}`$ is the [index set for the lifts](grh_lift_index.md), $`\theta_O`$ is the auxiliary theta map of $`O`$, and the equality compares the underlying function of the principal form $`L_{\vartheta,j}\Xi`$ with $`\theta_O\Xi`$. With $`\iota_j:G_j\hookrightarrow H_j`$ the subspace inclusion, the definition is
```math
\theta_{\vartheta,j}^{*}\big|_{\mathcal F_D^{\mathrm{good}}(W_j)}
:=\theta_{\vartheta,j}^{*}\circ\iota_j
=L_{\vartheta,j}^{*}\circ\iota_j
:G_j\longrightarrow_{\mathbb C}A_{\vartheta,j}.
```
Here $`\theta_{\vartheta,j}^{*}=L_{\vartheta,j}^{*}`$ is the [adjoint auxiliary theta lift](./grh_aux_lift.md). The definition applies to every $`j\in\mathbb N`$; membership in $`J_{\mathrm{lift}}`$ is not a hypothesis. Outside that index set, the displayed specification imposes no theta-lift identity on the chosen map.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L237-L237)

```lean
noncomputable abbrev Data.goodLift ϑ j := D.auxLift ϑ j ∘ₗ (D.goodForms _).subtype
```
