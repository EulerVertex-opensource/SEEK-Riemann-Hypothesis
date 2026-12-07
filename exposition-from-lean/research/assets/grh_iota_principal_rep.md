---
type: lemma
title: "The chain of lifts ι_ϑ intertwines the principal-level action of 𝖦 with right translation by the chosen adelic lift $\\widetilde s_\\vartheta$"
status: draft
source:
  kind: note
depends_on: [grh_block_number_eq_zero, grh_alg_form_rep_iota, grh_reduce_family_lift_residue]
uses_definitions: [grh_principal_rep, grh_group_lift, grh_first_block_hom, grh_data_level_places, grh_first_block, grh_data_t, grh_block_number, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_data_g, grh_row_index, grh_principal_forms, grh_space_y, grh_data_iota, grh_columns_y, grh_last_entry, grh_alg_form, grh_data_y, grh_lift_residue, grh_lift_tame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.iota_principalRep"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "154-161"
  statement_hash: "5b39c6469d32"
  proof_hash: "154f9d350325"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$ with number of theta lifts $`m`$, and let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$. Let $`s=(s_x)_x`$ be an element of the [product of general linear groups at the chosen places](../definitions/grh_data_g.md)
```math
\mathsf G=\prod_x\mathrm{GL}_{I_Y}(k_{w_x}),
```
where $`x`$ runs over the chosen indices, $`w_x`$ is the underlying place of $`x`$, $`I_Y`$ is the set of [row indices](../definitions/grh_row_index.md) and $`k_{w_x}`$ is the residue field. Let $`y\in\mathcal F_D`$ be a [principal-level form](../definitions/grh_principal_forms.md) on the [chosen space](../definitions/grh_space_y.md) $`Y_0`$. Then
```math
\iota_\vartheta\bigl(\rho_{D,Y_0}(s)\,y\bigr)=R_{c_Y,e_m}\bigl(\widetilde s_\vartheta\bigr)\bigl(\iota_\vartheta(y)\bigr)
```
as elements of $`\mathcal A^{\mathrm{sm}}_{c_Y,e_m}(I_{Y_m})`$. Here $`\iota_\vartheta`$ is the [chain of lifts followed by the algebraic-form identification](../definitions/grh_data_iota.md), $`\rho_{D,Y_0}`$ is the [residue-group representation on principal-level forms](../definitions/grh_principal_rep.md), $`R_{c_Y,e_m}`$ is the right translation on algebraic forms of weight given by the [column multiplicities](../definitions/grh_columns_y.md) $`c_Y`$ and the [determinant exponent](../definitions/grh_last_entry.md) $`e_m`$, and $`\mathcal A^{\mathrm{sm}}_{c_Y,e_m}(I_{Y_m})`$ is the space of [algebraic forms](../definitions/grh_alg_form.md) on the [basis index set](../definitions/grh_data_y.md) $`I_{Y_m}`$ of $`Y_m`$. The element $`\widetilde s_\vartheta`$ is the [chosen adelic lift of the first-block residue family](../definitions/grh_group_lift.md): $`\widetilde s_\vartheta=\widetilde g_{\mathbf w}`$ is the [chosen lift](../definitions/grh_lift_residue.md) of the family $`g=\mathrm{diag}_u(s,1)`$ given by the [first-block homomorphism](../definitions/grh_first_block_hom.md) for the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_\vartheta`$, where $`\mathbf w`$ is their combined family and $`u\colon I_Y\hookrightarrow I_{Y_m}`$ is the [first-block embedding](../definitions/grh_first_block.md). Thus $`g_x=\mathrm{diag}(s_x,1)`$, the extension of $`s_x`$ along $`u`$ by the identity, at each chosen index $`x`$, and $`g_t=1`$ at each twist index $`t`$.

## Proof

Set $`g=\mathrm{diag}_u(s,1)`$ and $`k=\widetilde s_\vartheta=\widetilde g_{\mathbf w}`$. We apply the [block upper triangular action on the lifted algebraic form](grh_alg_form_rep_iota.md) to $`(\vartheta,s,y,k,g)`$. It needs three hypotheses and returns an identity with a scalar factor.

(H1) Reduction: $`\mathrm{red}_{\mathbf w}(k)=g`$, where $`\mathrm{red}_{\mathbf w}`$ is the simultaneous reduction. This is the [reduction of the chosen residue lift](grh_reduce_family_lift_residue.md).

(H2) Entries. For a chosen index $`x`$, $`g_x=\mathrm{diag}(s_x,1)`$. For a twist index, $`g_t=1`$. Let $`a`$ be an index with $`\mathrm{blk}_m(a)\ne0`$, where $`\mathrm{blk}_m`$ is the [block number](../definitions/grh_block_number.md). By the fact that [block number zero characterizes the first block](grh_block_number_eq_zero.md), $`a`$ is not in the image of $`u`$. Then the description of the complementary rows of the extension gives $`(g_x)_{ab}=\delta_{ab}`$ for all $`b`$. At twist indices this is trivial.

(H3) Block triangularity with respect to $`\mathrm{blk}_m`$. Take indices $`a,b`$ with $`\mathrm{blk}_m(b)<\mathrm{blk}_m(a)`$. Then $`\mathrm{blk}_m(a)\ne0`$, so row $`a`$ is an identity row by (H2). Thus $`(g_x)_{ab}=\delta_{ab}`$. Since $`\mathrm{blk}_m(b)\ne\mathrm{blk}_m(a)`$, we get $`a\ne b`$, so $`(g_x)_{ab}=0`$. Hence $`g_x`$ is block upper triangular. No explicit form of the extension is needed here; the step follows directly from (H2).

(H4) First-block compatibility. By the restriction property of the extension, the submatrix of $`g_x`$ on $`u(I_Y)\times u(I_Y)`$ is $`s_x`$ at each chosen index $`x`$. This is exactly the hypothesis of the cited result stated for the chosen indices.

The conclusion of the cited result is
```math
R_{c_Y,e_m}(k)\bigl(\iota_\vartheta(y)\bigr)=\Bigl(\prod_x\prod_{l=0}^{m-1}\psi^Y_{\vartheta,l,w_x}\bigl(\det g_x^{(l+1)}\bigr)\Bigr)\,\iota_\vartheta\bigl(\rho_{D,Y_0}(s)\,y\bigr),
```
where $`x`$ runs over all chosen and twist indices, $`g_x^{(l+1)}`$ is the diagonal block of $`g_x`$ with block number $`l+1`$, and $`\psi^Y_{\vartheta,l}`$ are the [tame residue-field characters](../definitions/grh_lift_tame.md) of the $`(l+1)`$st lift.

Every block with block number $`l+1`$ is an identity block by (H2), since $`\mathrm{blk}_m\ne0`$ there. Its determinant is $`1`$. A multiplicative character sends $`1`$ to $`1`$, so each factor equals $`1`$ and the whole product is $`1`$. The scalar is therefore trivial, and $`R_{c_Y,e_m}(k)(\iota_\vartheta(y))=\iota_\vartheta(\rho_{D,Y_0}(s)\,y)`$. The claim is this equation read from right to left.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L154-L161)

```lean
/-- The chain of lifts ι_μ commutes with the group 𝖦: ι_μ(s·y) is the right translate of ι_μ(y)
by the finite element `Data.groupLift` attached to s. -/
lemma Data.iota_principalRep y : ι ϑ (D.principalRep _ s y) =
  algFormRep _ _ (groupLift ϑ s) (ι ϑ y) := by
  let g := firstBlockHom (D.levelPlaces ϑ) (@BlockIndex.firstBlock _ (Fin D.t) D.m) s
  have e {x a b} (h : blockNumber .. ≠ 0) : g x a b = ite _ 1 0 :=
    x.rec (fun _ ↦ (extendGL_spec ..).2 a (by rwa [← blockNumber_eq_zero]) b) (by tauto)
  simpa [show ∀ x l, (g x).1.toSquareBlock (blockNumber _) (.succ l) = 1 by simp_all [← ext_iff,
            toSquareBlock_def]] using! (algFormRep_iota ϑ s y _ _ (reduceFamily_liftResidue g) (by
    grind only [BlockTriangular]) fun _ ↦ (extendGL_spec ..).1).symm
```
