---
type: lemma
title: "Inner product of the algebraic images of the weighted theta-lift chain"
status: draft
source:
  kind: note
depends_on: [grh_level_form_inner_eq_petersson, grh_is_hc_param_y, grh_of_alg_form_to_alg_form, grh_modulus_residue_reduction, grh_std_level_index_level_of_subgroup, grh_principal_forms_finite_dim]
uses_definitions: [grh_weighted_chain, grh_triangle_order, grh_tri_lift, grh_iota_at_level, grh_std_level_index, grh_level_of_2, grh_last_res_level, grh_weyl_index, grh_data_y, grh_columns_y, grh_space_y, grh_triangle_modulus, grh_param_w, grh_param_y, grh_signs_y, grh_data_level_places, grh_level_modulus, grh_place_at, grh_last_entry, grh_last_level_char, grh_grid_space, grh_grid_index, grh_data_lift_y, grh_grid_char, grh_theta_kernel_y, grh_rank_twist, grh_chain_char, grh_grid_harmonic, grh_incl_y, grh_upsilon_y, grh_inclusion_datum, grh_vacuum_datum, grh_mod_datum, grh_datum_y, grh_mod_lift, grh_form_lift, grh_level_y, grh_lift_chain_y, grh_data_iota, grh_to_alg_form, grh_of_alg_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.inner_iotaAtLevel"
  module: "New.Exchange.ChainNorms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/ChainNorms.lean"
  lines: "42-47"
  statement_hash: "31940d51bcf5"
  proof_hash: "9116e53af121"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data for $`P`$, and let $`\vartheta`$ be an $`m`$-fold twist for $`D`$, where $`m`$ is the number of theta lifts of $`D`$. Thus $`\vartheta`$ is a twist whose tame characters satisfy $`\psi_w^n\ne 1`$ for every $`n\in\{1,\ldots,m\}`$ and every $`w\in Q`$. Write $`\eta`$ for its underlying tame character. Let $`x,y`$ be any forms of [doubled parameter](../definitions/grh_param_w.md) $`l_W`$ on $`U(Y_0)`$ fixed by the principal congruence subgroup at the chosen places above $`g_0,g_1`$. Write $`x_{\mathrm{amb}},y_{\mathrm{amb}}`$ for their images in the ambient form space at $`Y_0`$.

Write $`I_j=I_{Y_j}`$ for the [basis index set](../definitions/grh_data_y.md) of $`Y_j`$, and let $`F_j`$ be the space of forms on $`U(Y_j)`$ of type given by the [doubled parameter](../definitions/grh_param_y.md) $`l_{Y_j}`$ and the [signs](../definitions/grh_signs_y.md) $`\epsilon_{Y_j}`$, with its Petersson inner product. Let $`S=\mathsf P_\eta`$ be the [level places](../definitions/grh_data_level_places.md), the system consisting of the chosen places above $`g_0,g_1`$ and the places in $`Q`$, and let $`\mathfrak m=\mathfrak m_S(1)`$ be the [level modulus](../definitions/grh_level_modulus.md), the product of the prime ideals in those two families. For $`0\le j< m`$, let $`A_j=\theta^{\triangle}_{\mathrm{false},0,j}:F_j\to F_{j+1}`$ be the [triangle theta lift](../definitions/grh_tri_lift.md) for $`\vartheta`$, and set $`a_j=\#\mathrm{GL}(I_j,\mathcal O_E/\mathfrak m)`$. Let $`u:F_0\to F_m`$ be the composite of the maps $`a_jA_j`$ in increasing order of application, with the identity as the empty composite.

Let $`H=L_\eta`$ be the [final residue-level subgroup](../definitions/grh_last_res_level.md). Its components are the identity at the chosen places above $`g_0,g_1`$ and block upper triangular at the places in $`Q`$, for the ordered blocks of $`I_m`$. Let $`K_0`$ be the standard lattice stabilizer at $`Y_m`$ and let $`J_m`$ be the [congruence level subgroup](../definitions/grh_level_of_2.md) for the [places](../definitions/grh_place_at.md) $`w_i`$ of $`S`$ and the subgroup $`H`$, the preimage of $`H`$ under reduction on $`K_0`$. Write $`\iota^{\mathrm{lev}}_\eta`$ for the [lift chain with target restricted to the prescribed level and character](../definitions/grh_iota_at_level.md), with values in the algebraic level-form space of weight $`(c_Y,e_m)`$, where $`c_Y`$ are the [column multiplicities](../definitions/grh_columns_y.md) and $`e_m`$ is the [determinant exponent](../definitions/grh_last_entry.md) at stage $`m`$, level $`J_m`$, and character the [last-level character](../definitions/grh_last_level_char.md) $`\chi_\eta`$ pulled back by reduction. Put $`d_m=\#I_{I_m,c_Y}`$, the number of elements of the [Weyl index set](../definitions/grh_weyl_index.md), which is the dimension of the weight representation. Then

```math
\big\langle\iota^{\mathrm{lev}}_\eta(x),\iota^{\mathrm{lev}}_\eta(y)\big\rangle_{\mathrm{level}}
=[K_0:J_m] \, d_m\,\big\langle u(x_{\mathrm{amb}}),u(y_{\mathrm{amb}})\big\rangle_{\mathrm{Pet},Y_m}.
```

The pairing on the left is the algebraic level-form inner product, and the two natural-number factors on the right are viewed in $`\mathbb C`$.

## Proof

At offset zero, the node $`(0,j)`$ of the false grid has space $`Y_j`$ by the definition of the [Hermitian space at a grid node](../definitions/grh_grid_space.md) $`V^{(0)}_{\mathrm{false}}(0,j)`$. Its basis index set reduces to $`I_j`$, since the first two block extensions in the [index set](../definitions/grh_grid_index.md) $`I_{\mathrm{false}}(0,j)`$ have zero blocks and the last extension adds $`j`$ blocks of size $`t`$. The grid parameter and signs there are $`l_{Y_j}`$ and $`\epsilon_{Y_j}`$ by definition. Thus the source and target of $`A_j`$ are the same form spaces as those of the $`j`$th [lift](../definitions/grh_data_lift_y.md) of the $`Y`$-chain $`\theta^Y_{\eta,j}`$.

For the false triangle, the [triangle modulus](../definitions/grh_triangle_modulus.md) $`\mathfrak m^{\triangle}_{\mathrm{false},\eta}`$ is $`\mathfrak m_{\eta,1}=\mathfrak m`$. The two unscaled theta lifts have the same kernel because their characters agree. For each index set $`I`$ of the pair, namely $`I_j`$ or $`I_{j+1}`$, the [grid character](../definitions/grh_grid_char.md) at the true flag and index $`j`$ gives

```math
\mu^0_{j+1}\eta^{j+1}\,\upsilon^{\lfloor |I|/2\rfloor}.
```

This is also the character in the [theta kernel](../definitions/grh_theta_kernel_y.md) $`\mathcal K^Y_{\eta,j}`$, which applies the [rank twist](../definitions/grh_rank_twist.md) to the [chain character](../definitions/grh_chain_char.md) $`\mu^0_{j+1}\eta^{j+1}`$. The archimedean polynomial on both sides is the joint harmonic [grid polynomial](../definitions/grh_grid_harmonic.md) $`P^{\mathrm{grid}}_{0,\mathrm{false},\mathrm{true},j}\bigl((\mathrm{false},0,j),(\mathrm{false},0,j+1)\bigr)`$. At the finite places, the [inclusion of index sets](../definitions/grh_incl_y.md) is the first-summand inclusion $`I_j\hookrightarrow I_{j+1}`$. Hence the function used in the [vacuum datum](../definitions/grh_upsilon_y.md) $`\Upsilon^Y_{\eta,j}`$ is the same as the [indicator](../definitions/grh_inclusion_datum.md) $`\mathbf 1_{\binom{1}{0}}`$ of the block inclusion matrix $`\binom{1}{0}`$ over $`\mathcal O_E/\mathfrak m`$. Both the [vacuum datum](../definitions/grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$ and the [modulus datum](../definitions/grh_mod_datum.md) $`v\otimes\Psi\otimes\varphi^\circ`$ pull that function back by matrix reduction and use it to name the same vacuum at the places dividing $`\mathfrak m`$, with the vacuum elsewhere. Integrating this finite datum with the polynomial vector gives the same Schwartz datum in the [adelic datum](../definitions/grh_datum_y.md) $`\varphi^Y_{\eta,j}`$ and in the [theta lift with polynomial and residue data](../definitions/grh_mod_lift.md) $`\Theta^{Y_j\to Y_{j+1}}_{H_j,\Psi}`$, where $`H_j`$ is the grid polynomial above. Consequently the unscaled [form lift](../definitions/grh_form_lift.md) $`\Theta^{\mathrm{form}}_K`$ in $`\theta^Y_{\eta,j}`$ is exactly $`A_j`$.

The scalar in $`\theta^Y_{\eta,j}`$ is the standard level index for the [congruence level](../definitions/grh_level_y.md) $`K^Y_{\eta,j}`$. This is the kernel of simultaneous reduction at $`S`$, viewed inside the standard finite adelic lattice stabilizer for the index set $`I_j`$. The modulus $`\mathfrak m`$ is a product of distinct primes, since the level-place family is injective. By [compatibility of modulus reduction with local reduction](grh_modulus_residue_reduction.md), reducing a matrix modulo $`\mathfrak m`$ and then at any $`w\in S`$ gives its local reduction at $`w`$. The Chinese remainder theorem applied entrywise shows that a matrix reduces to the identity modulo $`\mathfrak m`$ exactly when all those local reductions are the identity. The two reduction kernels therefore give the same level. The ideal $`\mathfrak m`$ is nonzero and its support contains no conjugate pair, by the defining properties of $`S`$. Applying [the modulus index formula](grh_std_level_index_level_of_subgroup.md) with the trivial subgroup of $`\mathrm{GL}(I_j,\mathcal O_E/\mathfrak m)`$ gives the order of this finite group as the standard level index. This order is $`a_j`$, the [order of the general linear group at the triangle node](../definitions/grh_triangle_order.md) used for the false triangle. Therefore $`\theta^Y_{\eta,j}`$ equals $`a_jA_j`$ as a complex-linear map. At stage zero the [chain lift](../definitions/grh_lift_chain_y.md) $`\Theta^Y_{\eta,0}`$ is the inclusion of principal-level forms into $`F_0`$. At each successor stage, the initial composite postcomposes the preceding composite with the corresponding one-step map. The one-step equality therefore gives, by induction, $`\Theta^Y_{\eta,m}(z)=u(z_{\mathrm{amb}})`$ for any principal-level form $`z`$.

For the admissible datum $`D`$, $`Y_m`$ is standard by [standardness of the terminal space, part 1](grh_principal_forms_finite_dim.md). By [the doubled Harish–Chandra parameter](grh_is_hc_param_y.md) on $`Y_m`$, $`l_{Y_m}`$ is twice the Harish–Chandra parameter of $`(c_Y,e_m)`$. These are the standardness and parameter hypotheses of the algebraic-form comparison. The definition of $`\iota^{\mathrm{lev}}_\eta`$ restricts the codomain of the [chain of theta lifts into algebraic forms](../definitions/grh_data_iota.md) $`\iota_\eta`$, so the underlying algebraic form of $`\iota^{\mathrm{lev}}_\eta(z)`$ is the [algebraic form](../definitions/grh_to_alg_form.md) $`\phi_F`$ attached to $`F=\Theta^Y_{\eta,m}(z)`$. By [recovery of the automorphic form from its algebraic matrix coefficient](grh_of_alg_form_to_alg_form.md), the coefficient $`F_{\phi_F}`$ is the underlying automorphic function of that image. By the chain comparison, it is the function underlying $`u(z_{\mathrm{amb}})`$.

Apply [the level-form inner product as a normalized Petersson product](grh_level_form_inner_eq_petersson.md) to $`\iota^{\mathrm{lev}}_\eta(x)`$ and $`\iota^{\mathrm{lev}}_\eta(y)`$. It expresses their algebraic inner product as the standard level index of $`J_m`$ times $`d_m`$ times the Petersson pairing of the two [highest-vector coefficients](../definitions/grh_of_alg_form.md) $`F_\phi`$. Since $`J_m`$ is the preimage of a subgroup of a finite residue group under reduction on $`K_0`$, it lies in $`K_0`$ and has finite index there. Thus its standard level index is $`[K_0:J_m]`$. Substituting the recovered functions gives the asserted pairing, since the inner product on $`F_m`$ is the Petersson product for $`Y_m`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/ChainNorms.lean#L42-L47)

```lean
/-- For forms x, y of level g on U(Y₀), ⟨ι_ϑx, ι_ϑy⟩ = [K₀ : J_m]·d·⟨ux, uy⟩, where J_m = the level
of `Data.lastResLevel` ϑ, d the dimension of the weight on Y_m, u the chain of m weighted lifts
Y₀ → Y_m of the triangle. -/
lemma inner_iotaAtLevel x y : let u := weightedChain (D.triangleOrder false) (D.triLift _) ϑ 0 D.m;
    inner ℂ (D.iotaAtLevel ϑ x) (D.iotaAtLevel ϑ y) = stdLevelIndex (levelOf _ (D.lastResLevel ϑ)) *
    card (WeylIndex (D.Y D.m) D.columnsY) * inner ℂ (u x.1) (u y.1) := by
  rw [LevelForm.inner_eq_petersson (D.spaceY _) D.isHCParam_Y]
  congr <;> simpa [weightedChain, triangleOrder, triangleModulus,
    LevelPlaces.card_GL_levelModulus] using! (D.spaceY _).ofAlgForm_toAlgForm D.isHCParam_Y _
```
