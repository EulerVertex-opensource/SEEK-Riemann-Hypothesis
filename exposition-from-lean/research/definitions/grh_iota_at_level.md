---
type: definition
title: "The theta-lift chain with its target restricted to the prescribed level and character"
status: draft
depends_on: [grh_principal_forms, grh_space_y, grh_level_form, grh_last_level_char, grh_columns_y, grh_last_entry, grh_data_tame_char, grh_data_level_places, grh_last_res_level, grh_place_at, grh_block_number, grh_lift_tame, grh_level_of_2, grh_alg_form, grh_type_kernel, grh_param_w, grh_signs_y, grh_data_chosen, grh_lift_chain_y, grh_to_alg_form, grh_data_iota, grh_principal_rep, grh_data_g, grh_first_block, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.iotaAtLevel"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "141-145"
  statement_hash: "793c0c08dfc5"
  proof_hash: "8e13eef81e33"
uses_definitions: []
---

## Statement

For parameters $`P`$, admissible data $`D`$ for $`P`$ and a [tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$, this definition regards the complex-linear lift chain $`\iota_\vartheta`$ as a map into its prescribed character eigenspace of algebraic forms.

Let $`m`$ be the number of theta lifts, $`I_m`$ the basis index set of $`Y_m`$, $`\mathsf P_\vartheta`$ the [level places](grh_data_level_places.md), $`L_\vartheta`$ the [final residue-level subgroup](grh_last_res_level.md), $`\chi_\vartheta`$ the [last-level character](grh_last_level_char.md), and
```math
\kappa=c_Y,\qquad e=e_m,
```
the [column multiplicities](grh_columns_y.md) of the final weight and the [determinant exponent](grh_last_entry.md) at stage $`m`$. Here $`L_\vartheta`$ consists of families $`g_x\in\mathrm{GL}_{I_m}(k_{w_x})`$, with $`k_{w_x}`$ the residue field at the [level place](grh_place_at.md) $`w_x`$, that are block upper triangular for the [block number](grh_block_number.md) $`\mathrm{blk}_m`$ at every index $`x`$ and are the identity at every chosen index $`x\in I_{\mathrm{ch}}`$. Its character is
```math
\chi_\vartheta(g)=\prod_x\prod_{l=0}^{m-1}\psi^Y_{\vartheta,l,w_x}\bigl(\det(g_{x,l+1,l+1})\bigr),
```
where $`\psi^Y_{\vartheta,l}`$ are the [tame residue-field characters](grh_lift_tame.md) of the $`(l+1)`$st lift and $`g_{x,l+1,l+1}`$ is the diagonal block numbered $`l+1`$; products over an empty index set equal $`1`$.

Let $`K`$ be the [congruence level subgroup](grh_level_of_2.md) for the places $`w_x`$ and the subgroup $`L_\vartheta`$, consisting of the finite adelic elements lying in the standard compact subgroup whose reductions belong to $`L_\vartheta`$, and let $`r:K\to L_\vartheta`$ be the reduction map. The target is the complex vector space $`\mathcal A_{\kappa,e}`$ of [algebraic forms with level character](grh_level_form.md) $`\chi_\vartheta`$:
```math
\mathcal A_{\kappa,e}=\left\{F\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(I_m):\ \forall k\in K,\ R_{\kappa,e}(k)F=\chi_\vartheta(r(k))F\right\},
```
where $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(I_m)`$ is the space of [smooth algebraic forms](grh_alg_form.md) and $`R_{\kappa,e}`$ is right translation. The source $`A=\mathcal F_D`$ is the [subspace of principal-level forms](grh_principal_forms.md) on the [chosen space](grh_space_y.md) $`Y_0`$, of type $`e_{l_W,\epsilon_{Y_0}}`$, the [product kernel](grh_type_kernel.md) for the [doubled row parameter](grh_param_w.md) $`l_W`$ and the [signs](grh_signs_y.md) $`\epsilon_{Y_0}`$, fixed under the congruence level subgroup cut out by the trivial subgroup at the [underlying chosen places](grh_data_chosen.md) for the right translation representation on forms. The space $`Y_0`$ is the fixed choice provided by [the existence of a Hermitian space](../assets/grh_exists_space_y.md) for $`Y_j`$ at $`j=0`$.

Consider the complex-linear [chain of theta lifts into algebraic forms](grh_data_iota.md)
```math
\iota_\vartheta:A\longrightarrow_{\mathbb C}\mathcal A^{\mathrm{sm}}_{\kappa,e}(I_m),\qquad \iota_\vartheta(y)=\phi_{\Theta^Y_{\vartheta,m}(y)},
```
where $`\Theta^Y_{\vartheta,m}`$ is the [composite of the first](grh_lift_chain_y.md) $`m`$ lifts and $`F\mapsto\phi_F`$ is the [identification of forms of Harish–Chandra type with algebraic forms](grh_to_alg_form.md), using that $`Y_m`$ is standard and that, by [the doubled Harish–Chandra parameter](../assets/grh_is_hc_param_y.md) on $`Y_m`$, its doubled parameter is twice the Harish–Chandra parameter of $`(\kappa,e)`$ up to reindexing at each infinite place.

To see that $`\iota_\vartheta(y)\in\mathcal A_{\kappa,e}`$ for every $`y\in A`$, let $`k\in K`$ and set $`g=r(k)\in L_\vartheta`$. By definition of $`K`$ and $`L_\vartheta`$, the element $`k`$ lies in the standard integral compact subgroup, its simultaneous reduction at the level places $`w_x`$ is $`g=(g_x)_x`$, every matrix $`g_x\in\mathrm{GL}_{I_m}(k_{w_x})`$ is block upper triangular for $`\mathrm{blk}_m`$, and $`g_x=1`$ for every chosen index $`x\in I_{\mathrm{ch}}`$. At each chosen index $`x\in I_{\mathrm{ch}}`$, the injective [first-block embedding](grh_first_block.md) $`u:I_Y\hookrightarrow I_m`$ (where $`I_Y`$ is the set of [row indices](grh_row_index.md)) satisfies $`(g_x)_{u(a),u(b)}=\delta_{u(a),u(b)}=\delta_{a,b}`$ for all $`a,b\in I_Y`$, so the submatrix of $`g_x=1`$ on the first block $`u(I_Y)`$ is the identity matrix $`1\in\mathrm{GL}_{I_Y}(k_{w_x})`$, which is the $`x`$-component of the identity element $`s=1`$ in the [product of general linear groups at the chosen places](grh_data_g.md) $`\mathsf G=\prod_{x\in I_{\mathrm{ch}}}\mathrm{GL}_{I_Y}(k_{w_x})`$. Applying [the block upper triangular action on the lifted algebraic form](../assets/grh_alg_form_rep_iota.md) with $`s=1`$, $`y`$, $`k`$, and $`g=r(k)`$ therefore yields
```math
R_{\kappa,e}(k)\bigl(\iota_\vartheta(y)\bigr)=\Bigl(\prod_x\prod_{l=0}^{m-1}\psi^Y_{\vartheta,l,w_x}\bigl(\det(g_{x,l+1,l+1})\bigr)\Bigr)\,\iota_\vartheta\bigl(\rho_{D,Y_0}(1)\,y\bigr),
```
where $`\rho_{D,Y_0}`$ is the [residue-group representation on principal-level forms](grh_principal_rep.md) on $`Y_0`$. Since $`\rho_{D,Y_0}`$ is a monoid homomorphism on $`\mathsf G`$, we have $`\rho_{D,Y_0}(1)\,y=y`$, and by the definition of the [last-level character](grh_last_level_char.md) $`\chi_\vartheta`$, the double product equals $`\chi_\vartheta(g)=\chi_\vartheta(r(k))`$. Hence
```math
R_{\kappa,e}(k)\bigl(\iota_\vartheta(y)\bigr)=\chi_\vartheta(r(k))\,\iota_\vartheta(y)
```
for all $`k\in K`$, proving that $`\iota_\vartheta(y)\in\mathcal A_{\kappa,e}`$.

We write $`\iota^{\mathrm{lev}}_\vartheta`$ for the resulting codomain restriction of $`\iota_\vartheta`$ to the $`\mathbb C`$-linear subspace $`\mathcal A_{\kappa,e}`$:
```math
\iota^{\mathrm{lev}}_\vartheta:A\longrightarrow_{\mathbb C}\mathcal A_{\kappa,e},\qquad y\longmapsto\iota_\vartheta(y).
```
Thus only the codomain is restricted; the underlying algebraic form $`\iota_\vartheta(y)`$ is unchanged, and $`\iota^{\mathrm{lev}}_\vartheta`$ is $`\mathbb C`$-linear because $`\iota_\vartheta`$ is $`\mathbb C`$-linear.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L141-L145)

```lean
def Data.iotaAtLevel : D.principalForms (D.spaceY 0) →ₗ[ℂ] LevelPlaces.LevelForm _ _ (lastLevelChar
  ϑ) D.columnsY (D.lastEntry D.m) :=
  (ι ϑ).codRestrict _ fun y ↦ mem_levelSpace.2 fun k ↦ have h := (mem_levelOf.1 k.2).2
  by simpa [lastLevelChar] using! algFormRep_iota ϑ 1 y _ _ rfl (h · ⟨⟩ |>.1) fun x ↦
    (h (.inl x) ⟨⟩).2 ▸ submatrix_one_embedding _
```
