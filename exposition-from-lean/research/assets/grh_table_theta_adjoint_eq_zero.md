---
type: lemma
title: "Table thetas of the adjoint comparison form vanish on tested-orthogonal forms"
status: draft
source:
  kind: note
depends_on: [grh_alg_form_coeff_alg_form_rep, grh_alg_form_rep_eq_self_of_mem, grh_card_v, grh_char_unramified_at_upsilon, grh_class_aut_eq_bot_of_le_chosen_level, grh_class_sum_delta_form, grh_eq_zero_of_real_vec, grh_exists_integral_stages_eq_mul, grh_exists_is_base_adapted_stage, grh_exists_is_jet_conjugate_generator, grh_exists_norm_name_le, grh_exists_short_basis_matrix, grh_exists_short_isotropic, grh_ext_integrated, grh_ext_weyl_eval, grh_fin_heis_op_proj_on, grh_fits_params_aux_pair, grh_gap_centre_coeff_eq_integral_stabilizer, grh_gap_exists_is_joint_harmonic, grh_gap_exists_is_primitive_matrix_mul, grh_gap_mixed_term_omega_vac_elem, grh_gap_source_term_levi, grh_gap_source_term_radical_elt, grh_gap_unique, grh_group_alg_action_aux_lift, grh_hecke_poly_op_adjoint, grh_hecke_poly_op_eq_sum, grh_hecke_transfer_of_equivariant, grh_highest_vector_cyclic, grh_ideal_untwisted_modulus_eq_span, grh_inner_at_group_alg_action, grh_inner_aux_lift, grh_is_adapted_hom_source, grh_is_automorphic_alg_form_coeff, grh_is_central_proj_e0, grh_is_edge_of_is_joint_harmonic, grh_is_form_of_alg_form, grh_is_hc_param_param_v, grh_is_theta_functional_raw_theta, grh_is_valuation_pair_ohat, grh_lift_equivariant, grh_map_proj_on_eq_const, grh_mem_of_cosets, grh_mem_rapid_functions, grh_name_schrodinger_act_box_indicator, grh_omega_proj_on, grh_pair_weil_box_prod_source, grh_pair_weil_box_prod_target, grh_pair_weil_eq_smul_of_proj_on_eq, grh_pair_weil_integrated, grh_pair_weil_integrated_fin, grh_pair_weil_integrated_right, grh_pair_weil_mod_datum_kf, grh_pair_weil_name_of_mem, grh_pair_weil_name_on, grh_principal_level_le_chosen_level, grh_proj_on_fin_heis_op, grh_proj_on_integrated, grh_proj_on_union, grh_proj_on_vac_elem, grh_q_binomial_submodule, grh_real_pair_weil_fock_letters, grh_real_pair_weil_poly_vector, grh_schur_conj_transpose_weyl_gram_schur, grh_schur_mul_vec_weyl_eval_of_det_exp_zero, grh_skew_green_tau_label_char_eq_zero, grh_space_witt, grh_staircase_harmonic_highest, grh_theta_box_prod_source, grh_theta_box_prod_target, grh_theta_eq_smul_star_lift_swap, grh_theta_kernel_exists_clm_lift, grh_theta_kernel_moderate_growth, grh_weighted_norm_poly_vector_ne_top, grh_weyl_gram_pos_def, grh_witt_2, grh_witt_ohat_of_orthonormal, grh_zero_term_apply, lib_stone_weierstrass_torus, grh_rank_bounds_card_big_index, grh_exists_theta_to_principal_forms, grh_level_norm_mem_and_not_mem_of_mem_q, grh_mod_kernel_bilin_apply, grh_omega_zpow_mul_pow_eq_one, grh_principal_level_le_level_of_subgroup, lib_integral_finite_adeles_compact_open, grh_exists_is_compact_finite_part, grh_adelic_cutoff_finite_volume_level, grh_space_theta_apply, grh_weil_model_complete_schwartz_bruhat, grh_sum_schur_smul_nabla_basis, grh_schur_map, grh_schur_mul_left]
uses_definitions: [grh_alg_form_coeff, grh_aux_datum, grh_aux_level_char, grh_aux_pair, grh_aux_pair_2, grh_aux_pair_a, grh_aux_pair_b, grh_box_prod, grh_char_name, grh_chosen_gl_rep, grh_comparison_form, grh_conj_weyl_rep, grh_data_2, grh_data_e0, grh_data_n, grh_data_twist, grh_delta_form, grh_divided_lattice, grh_divided_splitting, grh_fits_params, grh_fock_letters, grh_form_action, grh_form_v, grh_g, grh_good_forms, grh_good_lift, grh_good_tuple_families, grh_gram_form, grh_harmonic_poly, grh_hecke_poly_on_forms, grh_highest_vector, grh_integrated, grh_is_half_edge, grh_is_joint_harmonic, grh_is_std_tableau_set, grh_is_tested, grh_label_char, grh_letter_poly, grh_lift_index, grh_lift_tame_part, grh_lowest_k_type, grh_member_index, grh_mixed_cartan, grh_mixed_cartan_embedding, grh_mod_datum, grh_modulus_generator, grh_norm_neg_one, grh_of_alg_form, grh_pair_weil, grh_parameters_2, grh_parameters_c, grh_pi_g_bar, grh_poly_vector, grh_product_form, grh_proj_on, grh_remove_planes, grh_res_det_datum, grh_scale_idele, grh_signs_w, grh_small_classes, grh_space_char, grh_space_quot_measure, grh_space_w, grh_splitting_zero_term, grh_staircase_weight, grh_supported_on, grh_table_theta, grh_tables, grh_tensor_poly, grh_test_value, grh_theta_term, grh_to_poly, grh_trace_one, grh_type_kernel, grh_untwisted_modulus, grh_vacuum_fn, grh_weyl_kernel, grh_weyl_rep, grh_incl_matrix, grh_class_sum, grh_splitting_v, grh_upsilon_u1, grh_row_fixing_level, grh_k_adelic, grh_fin_heis_op, grh_semichar]
tags: [lean]
formal:
  system: lean4
  decl: "tableTheta_adjoint_eq_zero"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "170-192"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, $`j`$ in the [lift index set](../definitions/grh_lift_index.md) and $`\vartheta`$ a [twist](../definitions/grh_data_twist.md). Let $`O=O_{\vartheta,j}`$ be the [auxiliary pair](../definitions/grh_aux_pair.md) at the tame character of $`\vartheta`$, $`\mathcal F_V(O)`$ its space of [algebraic forms at auxiliary level](../definitions/grh_form_v.md), $`\rho_O(e_0)`$ the action on $`\mathcal F_V(O)`$ of the [idempotent](../definitions/grh_data_e0.md) $`e_0`$ of $`D`$ through the group algebra of the general linear groups at the chosen places (as in the definition of [tested forms](../definitions/grh_is_tested.md)), $`F_\vartheta:G_j\to\mathcal F_V(O)`$ the [good lift](../definitions/grh_good_lift.md), $`g_\vartheta:T_j\to\mathcal F_V(O)`$ the [comparison map](../definitions/grh_comparison_form.md) on the [space of tables](../definitions/grh_tables.md) and $`g_\vartheta^*`$ its adjoint, $`\mathcal M_j`$ the [member choices](../definitions/grh_member_index.md) and $`\theta^\circ_j`$ the [table theta](../definitions/grh_table_theta.md).

Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$ and $`w\notin S\cup\overline S`$, where $`S`$ is the set of level places of $`O`$. Let $`H_{O,w}(X_w)`$ be the [Hecke polynomial operator](../definitions/grh_hecke_poly_on_forms.md) on $`\mathcal F_V(O)`$ at $`w`$ evaluated at the [test value](../definitions/grh_test_value.md) $`X_w`$ of $`O`$ at $`w`$. Let
```math
\Xi\in\mathrm{im}\rho_O(e_0)\cap\ker H_{O,w}(X_w)\cap(\mathrm{im}F_\vartheta)^\perp .
```
Then for every $`i\in\mathcal M_j`$ and every $`g\in G(E,\varepsilon_j)`$ (the [adelic unitary group](../definitions/grh_g.md) of the [signs](../definitions/grh_signs_w.md) of $`W_j`$ [↗](../definitions/grh_space_w.md)),
```math
\theta^\circ_j\bigl((g_\vartheta^*\Xi)_{i,\bullet}\bigr)(g)=0 .
```

## Proof

We write $`\mathrm{coeff}`$ for the algebraic coefficient map, $`\mathrm{gram}`$ for its Gram functional and $`\mathcal K`$ for the indicated pair theta kernel; their indices specify the spaces and splitting characters.

### Zero auxiliary theta descent

Fix the data and the form $`\Xi`$ in the target. Write $`A=\mathcal F_V(O_{\vartheta,j})`$, $`H=\mathcal F_D(W_j)`$ and $`G=\mathcal F_D^{\mathrm{good}}(W_j)`$. Let $`E_A=\rho_O(e_0)`$ and $`E_H=\widetilde\rho_j(e_0)`$. The [definition of good forms](../definitions/grh_good_forms.md) is $`G=\mathrm{im}E_H`$. Let $`L:A\to H`$ be the principal-form realization in the [definition of the good lift](../definitions/grh_good_lift.md), so the auxiliary lift is $`L^*`$ and the good lift is its restriction to $`G`$. Because $`j`$ is a lift index, the underlying function of $`L\Xi`$ is $`\theta_O\Xi`$.

The existing statement [the good idempotent has conjugation-invariant coefficients](../assets/grh_is_central_proj_e0.md) gives $`e_0^2=e_0`$ and centrality. Applying the algebra representations gives $`E_A^2=E_A`$ and $`E_H^2=E_H`$. Since $`\Xi\in\mathrm{im}E_A`$, it follows that $`E_A\Xi=\Xi`$: if $`\Xi=E_Ax`$, then $`E_A\Xi=E_A^2x=E_Ax`$. By [self-adjointness of central idempotents on auxiliary level forms](../assets/grh_inner_at_group_alg_action.md), at the identity automorphism,

```math
\langle E_Aa,b\rangle_A=\langle a,E_Ab\rangle_A.
```

The existing [intertwining of the group-algebra actions](../assets/grh_group_alg_action_aux_lift.md) gives

```math
L^*E_Hy=E_AL^*y\qquad(y\in H).
```

For every $`y\in H`$, put $`y_0=E_Hy`$, viewed as an element of $`G`$. The orthogonality hypothesis on $`\Xi`$ gives $`\langle L^*y_0,\Xi\rangle_A=0`$. This assertion uses the convention conjugate-linear in the first argument: orthogonality is symmetric, so either usual ordering of the two vectors gives the same zero assertion. Combining it with the two preceding identities yields

```math
\begin{aligned}
0&=\langle L^*E_Hy,\Xi\rangle_A
=\langle E_AL^*y,\Xi\rangle_A\\
&=\langle L^*y,E_A\Xi\rangle_A
=\langle L^*y,\Xi\rangle_A
=\langle y,L\Xi\rangle_H.
\end{aligned}
```

The last equality is [adjointness of the auxiliary theta lift](../assets/grh_inner_aux_lift.md), or equivalently the defining adjoint identity for $`L^*`$. Its hypothesis $`1\le j\le m`$ is exactly lift-index membership. Take $`y=L\Xi`$. Positive definiteness of the inner product on the principal-form space gives $`L\Xi=0`$. Its defining function identity therefore gives

```math
\theta_O\Xi=0.
```

No assertion about integrability of a newly constructed product was used: $`L`$ and $`L^*`$ are the maps specified by these existing statements. This argument does not require self-adjointness of $`E_H`$ or that $`L\Xi`$ was already known to be good.

### An exact representing table for evaluation

Fix $`i\in\mathcal M_j`$ and $`g\in G(E,\varepsilon_j)`$. Use the [table definition](../definitions/grh_tables.md): $`T_j`$ is the finite orthogonal direct sum of copies of $`X_j=\mathbb C^{I_{S,\kappa^-}}`$, with Gram matrix $`G_S`$. To avoid confusing this matrix with the good-form space $`G`$, denote the matrix by $`B`$ in this paragraph. It is a real symmetric positive definite matrix with integer entries. Let $`b_J`$ be the minor-product basis in the [letter-polynomial definition](../definitions/grh_letter_poly.md), and let $`S_-`$ be its Fock substitution for the minus sign. For each small class $`c`$, define the vector $`q_c\in X_j`$ by the scalar kernel evaluations

```math
(q_c)_J=
\theta^{W_j,I_S}_{a_j,b_j}
\bigl[\mathbf 1_\iota,S_-(b_J)\bigr]
\bigl(g,(1,g_c)\bigr),
\qquad
b_j=\upsilon_{U(1)}^{\lfloor m/2\rfloor-j}.
```

All characters, modulus and chosen representatives here are exactly those of the [table-theta definition](../definitions/grh_table_theta.md). Each coordinate is a defined complex number. This construction uses only a finite index set and does not introduce a new convergence assertion.

For $`\eta\in X_j`$, that letter-polynomial definition says

```math
\mathrm{poly}_{\kappa^-}^{\varepsilon_j,-1}
(\overline\eta)=\sum_J\left(\sum_K B_{JK}\overline{\eta_K}\right)S_-(b_J).
```

The theta kernel is complex-linear in its polynomial argument, by the datum and theta-kernel definitions. Conjugating this finite expansion, and using that $`B_{JK}`$ is real, gives

```math
\overline{\theta
\bigl[\mathbf 1_\iota,
\mathrm{poly}_{\kappa^-}^{\varepsilon_j,-1}
(\overline\eta)\bigr](g,(1,g_c))}
=\sum_{J,K}\overline{(q_c)_J}B_{JK}\eta_K
=\langle q_c,\eta\rangle_{X_j}.
```

In particular the representative is $`q_c`$ itself; inserting another conjugation, a transpose inverse or a stabilizer factor would change this identity. Define $`v_{i,g}\in T_j`$ by

```math
(v_{i,g})_{(i',c)}=
\begin{cases}q_c,&i'=i,\\0,&i'\ne i.\end{cases}
```

The finite orthogonal-sum pairing and the preceding coordinate identity give, for every $`\zeta\in T_j`$,

```math
\theta_j^\circ(\zeta_{i,\bullet})(g)
=\langle v_{i,g},\zeta\rangle_{T_j}.
```

This remains true for empty Weyl index sets or empty small-class sets: both relevant coordinate sums are then zero. For the [comparison map](../definitions/grh_comparison_form.md) $`g_\vartheta:T_j\to A`$, its adjoint therefore satisfies

```math
\theta_j^\circ\bigl((g_\vartheta^*\Xi)_{i,\bullet}\bigr)(g)
=\langle v_{i,g},g_\vartheta^*\Xi\rangle_{T_j}
=\langle g_\vartheta v_{i,g},\Xi\rangle_A. \qquad\text{(R)}
```

Thus it suffices to show that the comparison-map image of this specific table is orthogonal to $`\Xi`$. This is an exact reduction, not an assumption that every comparison form lies in the range of the good lift.

### Reflection relations from the good idempotent

Let $`k`$ be one chosen residue field, let $`r>0`$, put $`J=\mathrm{GL}_r(k)`$, and let $`\chi:k^\times\to\mathbb C^\times`$ have $`\chi^M=1`$, where $`M=M_\omega`$. Take $`T=\omega_k`$ to be the chosen multiplicative character of the algebraic closure $`\bar k`$ of $`k`$ used in defining the labels of $`e_0`$. To verify that $`T`$ is injective on $`\bar k^\times`$ (by witnessing the choice predicate defining $`\omega_k`$), write $`q=|k|`$ and exhaust $`\bar k`$ by the ascending chain of finite subfields $`k_n=\mathbb F_{q^{n!}}`$ ($`n\ge 1`$). We construct compatible injective homomorphisms $`\theta_n\colon k_n^\times\to\mathbb C^\times`$ inductively. For $`n=1`$, send a generator of the cyclic group $`k_1^\times`$ of order $`q-1`$ to $`e^{2\pi i/(q-1)}`$. Given an injective homomorphism $`\theta_n\colon k_n^\times\to\mathbb C^\times`$, let $`N=|k_n^\times|=q^{n!}-1`$ and $`L=|k_{n+1}^\times|=q^{(n+1)!}-1`$, so $`N\mid L`$, and choose a generator $`g`$ of $`k_{n+1}^\times`$; then $`g^{L/N}`$ generates $`k_n^\times`$, so $`\theta_n(g^{L/N})=e^{2\pi i a/N}`$ for an integer $`a`$ with $`\gcd(a,N)=1`$. Let $`P`$ be the product of all primes dividing $`L`$ that do not divide $`N`$. Since $`\gcd(N,P)=1`$, the Chinese remainder theorem yields an integer $`b`$ with $`b\equiv a\pmod N`$ and $`b\equiv 1\pmod P`$; then $`\gcd(b,L)=1`$, and sending $`g^m\mapsto e^{2\pi i bm/L}`$ defines an injective homomorphism $`\theta_{n+1}\colon k_{n+1}^\times\to\mathbb C^\times`$ extending $`\theta_n`$. The compatible union of the $`\theta_n`$ on $`\bar k^\times=\bigcup_{n\ge 1}k_n^\times`$, extended by $`0`$ at $`0`$, is a multiplicative character injective on $`\bar k^\times`$, witnessing the choice predicate so that $`T=\omega_k`$ is injective on $`\bar k^\times`$. Write $`a=\mathrm{name}_T(\chi)`$ using [the multiplicative naming equivalence](../definitions/grh_char_name.md) for this faithful character $`T=\omega_k`$. Then $`a^M=1`$. Every factor $`c_x`$ of a [good tuple family](../definitions/grh_good_tuple_families.md) is a monic squarefree degree-$`r`$ polynomial, has nonzero constant term and satisfies $`c_x(a)\ne0`$. Consequently the degree-one polynomial $`P=X-a`$ does not divide $`c_x`$.

Apply [vanishing of the Green skew when the polynomial does not divide the label](../assets/grh_skew_green_tau_label_char_eq_zero.md) with $`d=e=1`$ and this $`P`$. It gives $`\tau_P{}^\perp_1\Xi_{c_x}=0`$. On $`\mathrm{GL}_1(k)`$ the function $`\tau_P`$ is $`\chi`$. Indeed, the unique root of $`P`$ is $`a`$; its chosen exponent gives the character named by $`a`$. In dimension one the inverse of the constant Hall function has value $`-1`$, since its product with the constant function is zero in that positive dimension. The Brauer root sum has value $`\chi(b)`$ on $`b\in k^\times`$ and value zero in dimension zero. Thus its product with the Hall inverse, followed by the constant Hall function, has value $`-\chi(b)`$ in dimension one; multiplication by the defining factor $`(-1)^1`$ gives $`\tau_P(b)=\chi(b)`$. This also checks the sign in the skew application.

Evaluate the zero skew at the identity class of dimension $`r-1`$. Its defining average, with the dimensions allowed to include zero, says

```math
\frac{1}{(q-1)q^{r-1}}
\sum_{b\in k^\times}\sum_{u\in k^{r-1}}
\chi(b)^{-1}\Xi_{c_x}\!\begin{pmatrix}I_{r-1}&u\\0&b\end{pmatrix}=0,
\qquad q=|k|. \qquad\text{(S)}
```

Let $`l`$ be a nonzero linear functional on $`k^r`$, and put

```math
H_l=\{h\in J:h=I+u l\text{ for some }u\in k^r\}.
```

Choose a basis in which $`l`$ is the last coordinate. Then $`H_l`$ consists precisely of the displayed block matrices in (S), with $`b\ne0`$; it is a subgroup of order $`(q-1)q^{r-1}`$, and its determinant is $`b`$. The map $`u\mapsto u l`$ is injective because $`l\ne0`$. Conjugacy invariance of the [label character](../definitions/grh_label_char.md) makes (S) independent of that choice of basis. We have therefore proved

```math
\sum_{h\in H_l}\chi(\det h)^{-1}\Xi_{c_x}(h)=0 \qquad\text{(S')}
```

for every good factor $`c_x`$ at this place. There is no positivity or character-realizability assumption hidden in this deduction: it uses the exact skew statement and its defining finite average.

We next turn (S') into an identity in the group algebra of the full product $`\mathsf G`$ of chosen general linear groups. At a chosen index $`x`$ define

```math
R_x=\sum_{h\in H_l}\chi(\det h)^{-1}[h_x],\qquad
P_x=|H_l|^{-1}R_x\in\mathbb C[\mathsf G],
```

where $`h_x`$ has coordinate $`h`$ at $`x`$ and identity at the other indices. The finite character $`\chi\circ\det`$ is unitary. Direct multiplication of the sums, and then inversion of the summation index, show that $`P_x^2=P_x`$ and $`P_x^*=P_x`$ for the usual group-algebra involution. Thus its left regular operator is an orthogonal projection.

The element $`e_0`$ is a central idempotent by [the existing good-idempotent statement](../assets/grh_is_central_proj_e0.md). Its left regular operator is also an orthogonal projection. To see the self-adjointness without assuming it, centrality implies that this operator commutes with its adjoint, so it is normal. For any normal operator $`E`$, the equality $`\|Ev\|^2=\|E^*v\|^2`$ implies $`\ker E=\ker E^*`$. If also $`E^2=E`$, its image is perpendicular to its kernel and it is the orthogonal projection onto its image. The left regular representation is on the finite-dimensional space with its group elements as an orthonormal basis, so all these assertions apply here.

The two projections commute since $`e_0`$ is central; hence left multiplication by $`P_xe_0`$ is an orthogonal projection. Its trace is zero, as follows directly from the coefficient definition of the tuple idempotents. For a label $`c`$ on a factor $`J_y`$ the coefficient of $`[h]`$ in its idempotent is

```math
\frac{\Xi_c(1)}{|J_y|}\overline{\Xi_c(h)}.
```

A tuple idempotent is the tensor product of those elements, and $`e_0`$ is their sum over good tuples. The trace of left multiplication by a group-algebra element $`z`$ is $`|\mathsf G|`$ times its identity coefficient. For each good tuple, its contribution to the identity coefficient of $`R_xe_0`$ is a constant independent of $`h`$ times

```math
\sum_{h\in H_l}\chi(\det h)^{-1}
\overline{\Xi_{c_x}(h^{-1})}
=\overline{\sum_{h\in H_l}\chi(\det h)^{-1}\Xi_{c_x}(h)}=0.
```

In this equality change $`h`$ to $`h^{-1}`$ and use the unit modulus of $`\chi`$. All other tensor factors are evaluated at the identity and enter only the constant. The last zero is (S'). Summing the finite good family and dividing by $`|H_l|`$ therefore gives zero trace for left multiplication by $`P_xe_0`$. An orthogonal projection on a finite-dimensional space has trace equal to its rank, so it must be zero. The regular representation is faithful (apply its operator to the identity basis vector), and hence

```math
R_xe_0=0. \qquad\text{(F)}
```

Every pure tensor of group-algebra elements whose $`x`$-th factor is the reflection sum $`R_x`$ can be factored as the product of $`R_x`$ and the elements supported on the other coordinates. Those other coordinates commute with $`R_x`$. Equation (F) thus proves that any such pure tensor annihilates $`e_0`$. Applying the algebra representation on $`A`$ and using $`\Xi=\rho_O(e_0)y`$ proves that it annihilates $`\Xi`$ as well. In particular the simultaneous pure tensor of reflection sums in the period argument kills $`\Xi`$ whenever at least one of the specified functionals is nonzero; the other factors may be arbitrary.

Finally check the characters at the actual places. The [auxiliary-pair specification](../definitions/grh_aux_pair.md) gives the residue family $`\omega^j\psi_\vartheta`$. Its chosen and twist families are disjoint, so at a chosen place $`\psi_\vartheta=1`$. By the [lifted tame-family specification](../definitions/grh_lift_tame_part.md), $`\omega_w=T_w^M`$ with $`T_w`$ of order $`M^2`$. Therefore $`(\omega_w^j)^M=1`$, as required for the argument above. At a twist place $`w\in Q`$, one has $`\omega_w=1`$ because it is unchosen, so the auxiliary character there is $`\psi_{\vartheta,w}\ne1`$ by the [exact-support twist specification](../definitions/grh_data_twist.md). This verifies both the reflection-character order and the nontrivial twist-character conditions used in the remaining period argument. The case $`l=0`$ has deliberately not been asserted: the required reflection hypothesis only asks for nonzero $`l`$.

### The bounded small-root argument, with the actual Hecke normalization

The following subclaim is now proved. It is a statement about a bounded scalar function; its application to a theta lift still requires the boundedness argument below.

Let $`d`$ be the rank of a unitary group, let $`w`$ be split with residue cardinality $`q\ge2`$, and let $`F`$ be a bounded complex function on its adelic group, spherical at $`w`$. Suppose

```math
\mathcal H_w(z)F=0,\qquad q^{d+1}|z|\le1.
```

Then $`F=0`$. Here the Hecke action is finite right translation and the coefficient normalization is the one in [Subspace-sum formulas for the Hecke polynomials at conjugate split places](../assets/grh_hecke_poly_op_eq_sum.md). It gives right multipliers $`a_U`$, indexed by subspaces $`U\le k_w^d`$, such that

```math
0=\sum_U(-z)^{\dim U}q^{\binom{\dim U}{2}}F(g a_U)
\qquad(g\in G).
```

The zero-subspace term has coefficient $`1`$. There is no need to assume that the chosen representative $`a_0`$ is the identity: right multiplication by it is a bijection of the group. Put $`M=\sup_g|F(g)|<\infty`$ and

```math
C_z=\sum_{U\ne0}|z|^{\dim U}q^{\binom{\dim U}{2}}.
```

The $`q`$-binomial [theorem for subspaces](../assets/grh_q_binomial_submodule.md) at $`X=-|z|`$ and the full ambient subspace gives

```math
C_z=\prod_{a=0}^{d-1}(1+q^a|z|)-1.
```

If $`d=0`$, this is zero. If $`d>0`$, set $`b_a=q^a|z|`$. The root bound gives

```math
\sum_{a=0}^{d-1}b_a
\le q^{-d-1}\frac{q^d-1}{q-1}
<\frac1{q(q-1)}\le\frac12.
```

Since $`1+b_a\le\exp(b_a)`$ and $`\exp(1/2)<2`$, it follows that $`C_z<1`$. Taking absolute values in the Hecke equation gives $`|F(g a_0)|\le C_z M`$ for every $`g`$. Taking the supremum, using bijectivity of translation by $`a_0`$, gives $`M\le C_zM`$. Thus $`M=0`$, proving the subclaim. This argument uses a supremum, not a maximum or a limiting maximum attained on a compact quotient.

### Transfer to a hyperbolic stage: the operator argument and every exponent

The application below verifies boundedness and the required datum invariances for the theta-lift functions.

Use $`r_0`$ for the rank of the initial space $`W`$, $`p\ge1`$ for a number of added hyperbolic planes, $`d=r_0+2p`$ for the resulting rank, and $`n_0`$ for the rank of the definite source. Suppose

```math
n_0>2r_0+2p+3.
```

Let $`\mathcal U`$ be an invariant complex vector space of source functions containing $`Y`$. Denote its finite right action by $`R_V`$, and the finite right action on scalar functions of the enlarged target by $`R_{W'}`$. Suppose a datum $`f`$ determines a linear descent map $`L_f:\mathcal U\to\mathrm{Fun}(G(W'),\mathbb C)`$, and suppose $`\Lambda:f\mapsto L_f`$ is complex-linear on the Weil model and satisfies

```math
\Lambda(\Omega(h,k)f)
=R_{W'}(h)\circ L_f\circ R_V(k^{-1}). \qquad\text{(T0)}
```

Assume that $`f`$ is fixed by the vacuum projection at $`\bar w`$, the two splitting characters are unramified there, $`Y`$ is spherical at $`w`$, and

```math
\mathcal H_{R_V,w}(X)Y=0,
\qquad |X|=q^{1-n_0+r_0/2}. \qquad\text{(T1)}
```

Finally assume that $`F=L_f(Y)`$ is bounded. Under these hypotheses $`F=0`$.

Here is the complete operator deduction. On

```math
\mathcal L=\mathrm{Hom}_{\mathbb C}
(\mathcal U,\mathrm{Fun}(G(W'),\mathbb C))
```

define commuting actions

```math
\pi(h)L=R_{W'}(h)\circ L,
\qquad \rho(k)L=L\circ R_V(k^{-1}).
```

The representations are complex-linear. The two factors commute because one acts on the output and the other on the input. Identity (T0) is precisely the equivariance hypothesis of [Spherical Hecke transfer under finite adelic equivariance](../assets/grh_hecke_transfer_of_equivariant.md), with the local place there equal to $`\bar w`$, source rank there $`d`$, target rank there $`n_0`$ and $`k_0=n_0-d>0`$. It yields sphericality of $`L_f`$ for both actions at $`\bar w`$ and

```math
\mathcal H_{\rho,\bar w}(X)L_f
=C(X)\,\mathcal H_{\pi,w}(X')L_f,
\quad
C(X)=\prod_{a=0}^{k_0-1}(1-q^a A X),
\quad
X'=q^{k_0}\frac A B X, \qquad\text{(T2)}
```

where $`A`$ and $`B`$ are exactly the two Frobenius values in that statement at $`\bar w`$. Their character factors have modulus $`1`$, so

```math
|A|=q^{d/2},\qquad |B|=q^{n_0/2}.
```

To justify using (T1) on the left side of (T2), take the evaluation pairing $`B_{\rm ev}(y,L)=L(y)`$ with values in the space of target functions. It is bilinear, and

```math
B_{\rm ev}(R_V(k)y,\rho(k)L)
=L(R_V(k^{-1})R_V(k)y)=L(y).
```

Apply [Adjoint identity for the Hecke polynomial at a split place](../assets/grh_hecke_poly_op_adjoint.md) with scalar endomorphism the identity, not complex conjugation. Its hypotheses are satisfied by the preceding invariance, by the sphericality of $`Y`$, and by the sphericality of $`L_f`$. The local spherical subgroups at $`w`$ and $`\bar w`$ are the same subgroup: both are supported on $`\{w,\bar w\}`$ and are integral there. Thus

```math
(\mathcal H_{\rho,\bar w}(X)L_f)(Y)
=L_f(\mathcal H_{R_V,w}(X)Y)=0.
```

Evaluation at $`Y`$ commutes with the $`\pi`$ action, so (T2) becomes

```math
0=C(X)\,\mathcal H_{R_{W'},w}(X')F. \qquad\text{(T3)}
```

For every factor $`0\le a< k_0`$, the exponent arithmetic is

```math
|q^aAX|=q^{a+r_0+p+1-n_0}
\le q^{-p}<1,
```

because $`a\le n_0-r_0-2p-1`$. Therefore each factor $`1-q^aAX`$ is nonzero and $`C(X)\ne0`$. Further,

```math
|X'|
=q^{n_0-d+d/2-n_0/2+1-n_0+r_0/2}
=q^{1-n_0/2-p},
```

and

```math
q^{d+1}|X'|=q^{r_0+p+2-n_0/2}\le1.
```

The last inequality follows from the integer form $`n_0\ge2r_0+2p+4`$ of the rank hypothesis. The function $`F`$ is spherical because $`L_f`$ is spherical for $`\pi`$. Divide (T3) by $`C(X)`$ and apply the bounded small-root subclaim to obtain $`F=0`$.

The phase in (T2) has deliberately been retained in $`A/B`$; replacing it by its norm in the operator equation would be unjustified. If $`Y`$ is the conjugate of an algebraic matrix coefficient, its inherited Hecke root is the corresponding conjugate root. This changes none of the modulus estimates above, but the semilinear coefficient map still has to be checked in the application. The [test-value definition](../definitions/grh_test_value.md) gives exactly the modulus in (T1), since $`|X_O(w)|=q^{1-n_0+r_0/2}`$.

### The actual order of the two finite class sums

The period over the complementary group is over the **small** block $`S`$, while the number of added hyperbolic planes is $`|B_j|`$. It is not enough to assert a vanishing big-block period for each fixed small class.

For fixed member $`i`$ let $`L_i`$ be its glued lattice, let

```math
y_i(h)=\overline{\beta_1y_{\vartheta,i}(h)},
\qquad
f_i(h,c)=
\left\langle
\Pi^{V_{\vartheta,j},L_i}_{(h,g_c),y_i(h)}(q_c),\Xi
\right\rangle_A.
```

Let $`\mathfrak m=M^2Q_\vartheta`$, where $`M`$ and $`Q_\vartheta`$ are the products of the chosen and twist primes, respectively. The [row-fixing level](../definitions/grh_row_fixing_level.md) $`K_{\vartheta,i}`$ is the preimage in $`K_0(B_j)`$ of the row stabilizer modulo $`\mathfrak m`$, so it contains the reduction kernel. The nonzero ideal $`\mathfrak m`$ contains its absolute norm $`a=|\mathcal O_E/\mathfrak m|>0`$, so the [principal-level inclusion](grh_principal_level_le_level_of_subgroup.md) gives $`K_{B_j}(a)\subseteq K_{\vartheta,i}`$. This principal level is open: its entrywise conditions on $`g-1`$ are membership in $`a\widehat{\mathcal O}_E`$, which is open since $`a`$ is a finite adelic unit and the [integral finite adeles are open](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md). Thus $`K_{\vartheta,i}`$ is open as a union of cosets of $`K_{B_j}(a)`$.

The space $`I_{B_j}`$ has all signs positive. By [finite adelic cocompactness](grh_exists_is_compact_finite_part.md), a compact subset of $`G_f(B_j)`$ meets every left $`\Gamma_{I_{B_j},f}`$-orbit. Its image in $`G_f(B_j)/K_{\vartheta,i}`$ is finite, since the quotient map is continuous and the open level makes the quotient discrete. This image surjects onto the big double-coset set. These are the hypotheses of [finite type at definite level, part 6](grh_adelic_cutoff_finite_volume_level.md), which also gives finite stabilizers. Both the big class set and the [small class set](../definitions/grh_small_classes.md) are therefore finite. Interchanging their sums in the comparison-map formula and using the representing table and conjugate-linearity in the first argument gives

```math
\langle g_\vartheta v_{i,g},\Xi\rangle_A
=G_0^{\ell(V_{\vartheta,j})}
\sum_{d\in\Gamma_{I_{B_j},f}\backslash G_f(B_j)/K_{\vartheta,i}}
\frac1{\#\Gamma_d}\sum_{c\in\mathcal C}f_i(h_d,c). \qquad\text{(C)}
```

Here $`G_0=g_0g_1`$ is the positive integer in the comparison-map definition. The scalar is unchanged by conjugation because it is a positive real power of that integer. This is a finite rearrangement of the comparison-map formula. The definitions [Product form of a divided splitting at a glued point](../definitions/grh_product_form.md) and [Classes of the small definite space](../definitions/grh_small_classes.md) specify which block is being summed and which point varies.

Consequently the needed period statement must imply $`\sum_c f_i(h,c)=0`$ for every fixed $`h`$ and its fixed vector $`y_i(h)`$. The source's product-form theorem indeed has that orientation: its $`N`$ is $`B_j`$, its $`l`$ is $`S`$, and it fixes the first block while summing the second. To turn its weighted standard class sum over $`S`$ into the unweighted inner sum in (C), one must also establish that the small-class stabilizers at $`K_S(\varpi^2)`$ are trivial. These stabilizers and the coordinate identification of $`q_c`$ with the conjugated kernel vector are checked below.

### Extension from polynomial auxiliary tests to every allowed datum

We first prove an implication from the polynomial-test assertion (A0); the following subsection proves (A0) from zero auxiliary theta descent.

Write $`M,Q`$ for the chosen and twist indices of $`O`$, $`S`$ for its level places, $`V=I_n`$, $`I=\mathrm{incl}_O`$ for the inclusion matrix, and $`a=\upsilon_{U(1)}^{r_-}`$. Fix a complex-linear coordinate functional $`u`$ on the Weyl space. For an auxiliary-level form $`y`$, set

```math
Y_y(h)=\overline{\mathrm{coeff}(1,u,y)(h)}.
```

Suppose $`y`$ satisfies the already established simultaneous reflection relations and $`\psi_{w_j}\ne1`$ at every $`j\in Q`$, and suppose

```math
\mathrm{lift}\left((\mathcal K_{W,V,a,1})^{\rm sw},
 I_{\mathrm{Hom}(W,V)}(v_P)\Upsilon_O,Y_y\right)=0
 \quad\text{for every polynomial }P. \qquad\text{(A0)}
```

Then the same lift is zero for **every** datum fixed by the vacuum projection off $`S\cup\overline S`$. This is a proved implication from (A0), not an additional assumption of the target.

First check analytic and representation preliminaries. [Automorphy of coefficients of algebraic forms on a standard unitary space](grh_is_automorphic_alg_form_coeff.md) and [Rapid decay of automorphic functions when all signs agree](grh_mem_rapid_functions.md) show that $`Y_y`$ is automorphic and rapidly decreasing: $`V`$ is standard definite, and complex conjugation preserves continuity, rational invariance, the open right stabilizer and every absolute-value decay bound. For each target point $`g`$, [Continuous linear dependence of theta lift values on the datum](grh_theta_kernel_exists_clm_lift.md) therefore realizes evaluation of the lift as a continuous linear functional of the datum. This permits the use of [Vanishing on projection-fixed vectors from polynomial vacuum tests](grh_ext_integrated.md).

Fix $`g`$ and $`P`$, and for a Schwartz–Bruhat function $`\Phi`$ above $`S`$ define

```math
D_P(\Phi,z)=\mathrm{lift}\left((\mathcal K_{W,V,a,1})^{\rm sw},
 I(v_P)\mathcal N_S(\Phi)\varphi^\circ,Y_z\right)(g).
```

It is linear in $`\Phi`$ and conjugate-linear in $`z`$. For an integral finite idele $`t`$ and a finite matrix $`Z`$, write

```math
\delta_{t,Z}(X)=\mathbf1_{\{t^{-1}(X-Z)\text{ integral on }S\}},
\qquad C_Z(z)=D_P(\delta_{t,Z},z).
```

We prove $`C_Z(y)=0`$ for every such $`t,Z`$.

**The level covariance used below.** Suppose $`k\in K_0(V)`$ and write $`\tau_j`$ for its reduction at the level places. Suppose $`s_j\in\mathrm{GL}_r(k_{w_j})`$, the $`I`$-by-$`I`$ block of $`\tau_j`$ is $`s_j`$, and the $`I`$-columns of $`\tau_j`$ vanish outside that block at $`M`$, while the $`I`$-rows vanish outside that block at $`Q`$. Then

```math
R_V(k)z=\lambda(s)\rho_O(s_M)z,
\qquad \lambda(s)=\prod_{j\in M\sqcup Q}\psi_{w_j}(\det s_j)^{-1}. \qquad\text{(A1)}
```

Indeed, divide $`k`$ on the left by a lift of the first-block family $`s_M`$. At $`M`$ the quotient fixes every $`I`$-column; at $`Q`$ it preserves the complementary span and induces $`s_j`$ on the quotient. Thus the quotient is in the auxiliary level. Its character is $`\prod_Q\psi(\det s_j)^{-1}`$ by the level definition. The defining determinant twist of [Determinant-twisted action of the chosen residue groups on the level space](../definitions/grh_chosen_gl_rep.md) supplies $`\prod_M\psi(\det s_j)^{-1}`$ when its action is solved for the translation. This proves (A1), including every character factor, from the definitions [Determinant-twisted action of the chosen residue groups on the level space](../definitions/grh_chosen_gl_rep.md), [Determinant-twisted right translation on algebraic forms](../definitions/grh_form_action.md), [Auxiliary level character from twist-place block determinants](../definitions/grh_aux_level_char.md) and [Algebraic forms on the definite unitary space at auxiliary level](../definitions/grh_form_v.md).

If $`Z'_j-k_jZ_j\in t_j\mathrm{Mat}_{n,r}(\mathcal O_{w_j})`$ at every level place, (A1) gives

```math
C_{Z'}\bigl(\lambda(s)\rho_O(s_M)z\bigr)=C_Z(z). \qquad\text{(A2)}
```

To check this identity, integral invertibility of $`k`$ gives $`\delta_{t,Z}(k^{-1}X)=\delta_{t,Z'}(X)`$. The exact draft statement [Equivariance of the mixed-model name operator under integral finite components](grh_pair_weil_name_of_mem.md), with the $`W`$ factor the identity, gives this substitution on the name. The exact statement [Finite adelic Weil operators commute with archimedean integration](grh_pair_weil_integrated_fin.md) moves it past $`I(v_P)`$. The remaining action on the vacuum is trivial: [Scalar action of the pair Weil representation on vectors fixed by the finite-place projection](grh_pair_weil_eq_smul_of_proj_on_eq.md) applies because the vacuum is projection-fixed and $`k`$ is supported at the level pairs; its scalar is $`a(\det_f k)=1`$. Here $`a`$ is a power of $`\upsilon_{U(1)}`$, and the finite unit determinant has splitting-character value $`1`$ by the Weil-data unit normalization. Finally [Right-translation equivariance of the theta lift](grh_lift_equivariant.md) with source translation $`(1,k)`$, together with [Algebraic-form coefficients commute with finite adelic right translation](grh_alg_form_coeff_alg_form_rep.md), moves $`R_V(k)`$ to the coefficient variable. In our uses $`k`$ is supported at the level pairs, so no unsupported vacuum-invariance assertion is needed. Local matrices at these split places assemble to such a $`k`$ by placing a matrix at $`w_j`$, its conjugate inverse transpose at $`\overline{w_j}`$, and the identity elsewhere; conjugate-apartness makes these assignments disjoint.

**An integral annihilator alternative, proved from primitivity.** At one level place put $`F=E_w`$, $`R=\mathcal O_w`$, and let $`X`$ be any left-invertible $`m`$-by-$`r`$ matrix over $`F`$, with a specified inclusion of $`r`$ rows. We first check that $`(R,F)`$ satisfies the idempotent valuation-pair hypothesis: for any $`a,b\in F`$, if $`a=0`$ then $`Ra\subseteq Rb`$ and if $`b=0`$ then $`Rb\subseteq Ra`$, while for nonzero $`a,b`$, writing $`\mathrm{ord}_w`$ for the additive valuation on $`E_w`$, if $`\mathrm{ord}_w(a)\le\mathrm{ord}_w(b)`$ then $`\mathrm{ord}_w(b/a)\ge 0`$ so $`b/a\in R`$ and $`Rb\subseteq Ra`$, and the reverse inequality gives $`Ra\subseteq Rb`$. Taking $`e=0`$ if $`Rb\subseteq Ra`$ and $`e=1`$ otherwise gives $`e\in R`$ with $`e^2=e`$ and $`R(a-e(a-b))=Ra+Rb`$. [Making a left-invertible matrix primitive by a block triangular change of basis](grh_gap_exists_is_primitive_matrix_mul.md) therefore applies and gives $`b\in\mathrm{GL}_r(F)`$ such that $`P=Xb`$ and an integral left inverse $`L`$ of $`P`$ are integral. Put $`\ell=PL-1_m`$. Then $`\ell X=0`$. If all entries of the specified columns of $`\ell`$ reduce to zero, the square row block $`P_I`$ satisfies $`\overline{P_I}\,\overline{L_I}=1_r`$. Thus $`P_I\in\mathrm{GL}_r(R)`$; set $`b'=bP_I^{-1}`$. The full specified-column identity $`\overline P\,\overline{L_I}=I`$ and $`\overline{L_I}=\overline{P_I}^{-1}`$ then give

```math
Xb'\equiv I\pmod{\mathfrak p}, \qquad\text{(A3)}
```

where the inclusion on the right has the specified rows in $`m`$. Otherwise some row of $`\ell`$ restricts to a nonzero residue functional on those rows. This proves the alternative.

For each level place $`w_j`$, choose a uniformizer $`\pi_j`$ of $`E_{w_j}`$. Apply this alternative at every level place to

```math
X_j=\begin{pmatrix}D_jZ_j\\t_j1_r\end{pmatrix},
\qquad
(D_j)_{bb}=\begin{cases}\pi_j,&j\in Q,\ b\notin\mathrm{im}I,\\1,&\text{otherwise}.
\end{cases} \qquad\text{(A4)}
```

This matrix has the left inverse $`(0,t_j^{-1}1_r)`$; hence the required hypothesis is verified, even if $`Z_j`$ has deficient rank. Obtain $`\ell_jX_j=0`$. Write a row of $`\ell_j`$ as $`(\alpha_{j,c},\beta_{j,c})`$ and let $`m_{j,c}`$ be the reduction of $`\alpha_{j,c}I`$.

**A nonzero row forces zero by reflections or the twist.** Fix a row $`c`$. If $`s_j=1+x_jm_{j,c}`$ is invertible, choose integral lifts $`\widetilde x_j`$ and form

```math
k_j=1_n+I\widetilde x_j\alpha_{j,c}D_j.
```

The determinant identity $`\det(1+AB)=\det(1+BA)`$ shows that $`k_j`$ is integral invertible, since its determinant reduces to $`\det s_j\ne0`$. At $`M`$, $`D_j=1`$ and $`\overline{k_j}I=Is_j`$. At $`Q`$, the complementary entries of $`D_j`$ are divisible by $`\pi_j`$, so $`\overline{k_j}^{\mathsf T}I=Is_j^{\mathsf T}`$. Thus (A1) applies. Also

```math
(k_j-1)Z_j=I\widetilde x_j\alpha_{j,c}D_jZ_j
=-t_jI\widetilde x_j\beta_{j,c},
```

which is divisible by $`t_j`$ with integral quotient. Equation (A2) therefore gives

```math
C_Z\bigl(\lambda(s)\rho_O(s_M)y\bigr)=C_Z(y). \qquad\text{(A5)}
```

If some $`m_{i,c}\ne0`$ at $`i\in M`$, let $`s_j`$ independently range over $`H_{m_{j,c}}=\{1+x m_{j,c}\}\cap\mathrm{GL}_r(k_{w_j})`$ at all chosen places and take $`s_Q=1`$. Summing (A5), and using additivity of $`C_Z`$ in the form argument, gives the positive integer $`\prod_{j\in M}|H_{m_{j,c}}|`$ times $`C_Z(y)`$. The sum of the vectors on the left is the action on $`y`$ of the simultaneous reflection tensor $`\bigotimes_{j\in M}\sum_{s_j\in H_{m_{j,c}}}\psi(\det s_j)^{-1}[s_j]`$. It is zero by the reflection relation already proved above, since the $`i`$-th row is nonzero. Every $`H_m`$ contains $`1`$, so the integer is nonzero. Hence $`C_Z(y)=0`$.

If instead some $`m_{i,c}\ne0`$ at $`i\in Q`$, choose $`b`$ with $`m_{i,c}(b)\ne0`$ and $`v\in k_{w_i}^{\times}`$ with $`\psi_{w_i}(v)\ne1`$. Put $`x=e_b(v-1)/m_{i,c}(b)`$. Then $`\det(1+x m_{i,c})=1+m_{i,c}x=v`$. Take this $`s_i`$ and all other $`s_j=1`$ in (A5). There is no chosen-group action, and conjugate-linearity gives

```math
\psi_{w_i}(v)C_Z(y)=C_Z(y),
```

since $`\overline{\psi(v)^{-1}}=\psi(v)`$. Consequently $`C_Z(y)=0`$ in this case as well. This proves the entire nonzero-row branch, including the existence of the detecting twist element.

**The zero-row branch reduces to (A0), with a nonzero finite multiplicity.** Suppose every $`m_{j,c}=0`$. By (A3) there are $`a_j\in\mathrm{GL}_r(E_{w_j})`$ such that $`X_ja_j`$ is integral and congruent to the inclusion in (A4). In particular $`t_ja_j\in\pi_j\mathrm{Mat}_r(\mathcal O_{w_j})`$. At $`M`$ this says $`Z_ja_j`$ is integral and reduces to $`I`$. At $`Q`$ its $`I`$-rows reduce to $`1_r`$, and its complementary rows are still integral: there $`D_j=\pi_j`$ and $`D_jZ_ja_j`$ reduces to zero, so division by $`\pi_j`$ is integral. Let $`A`$ be the source finite unitary element with component $`a_j`$ at $`w_j`$, conjugate inverse transpose at its conjugate, and identity elsewhere. Define $`\Phi_A(X)`$ to be the inflated auxiliary residue function evaluated at $`XA`$. By the preceding integrality statements,

```math
\Phi_A(Z)\ne0. \qquad\text{(A6)}
```

If $`t^{-1}(X-X')`$ is integral on $`S`$, then $`(X-X')a_j`$ has entries in $`\pi_j\mathcal O_{w_j}`$ because $`t_ja_j`$ does. Hence $`\Phi_A`$ is constant on every $`t`$-coset. Its support modulo these cosets is finite: above the finite set $`S`$, the auxiliary residue function has compact support, multiplication by the invertible $`a_j`$ preserves compactness, and $`t`$-cosets are open. Thus, choosing one point from each nonzero coset, there is a finite nonempty set $`F`$ with

```math
\Phi_A=\sum_{q\in F}\Phi_A(q)\delta_{t,q}.
```

Nonemptiness follows from (A6). Put $`Z^0=IA^{-1}`$. For each $`q`$ with $`\Phi_A(q)\ne0`$, set $`U_j=q_ja_j`$ and

```math
k_j=1_n+(U_j-I)I^{\mathsf T}.
```

At $`M`$, $`\overline U_j=I`$. At $`Q`$, let $`s_j`$ be the invertible $`I`$-row block of $`\overline U_j`$; put $`s_M=1`$. The determinant identity gives integral invertibility of $`k_j`$, and its residue has the columns/rows required in (A1). Moreover $`k_jI=U_j`$, so $`k_jZ_j^0=q_j`$. The scalar $`\lambda(s)`$ is $`\Phi_A(q)^{-1}`$. Applying (A2) and conjugate-linearity therefore gives the exact equality

```math
\Phi_A(q)C_q(y)=C_{Z^0}(y). \qquad\text{(A7)}
```

All nonzero character values have modulus one. In particular (A7) at $`q=Z`$ applies by (A6). On the other hand, (A0) evaluated at $`g(1,A)`$, theta right-equivariance and [Finite adelic action of the twisted Weil representation on a Schwartz–Bruhat name](grh_pair_weil_name_on.md) give $`D_P(\Phi_A,y)=0`$. Indeed, the finite $`W`$ action substitutes $`X\mapsto XA`$ in the auxiliary name, commutes with $`I(v_P)`$, and multiplies by a scalar formed from character values and positive idele norms. The scalar is nonzero, regardless of whether $`A`$ is integral. Expanding in the displayed finite sum and using (A7) now gives

```math
0=D_P(\Phi_A,y)=|F|C_{Z^0}(y).
```

Since $`|F|>0`$, $`C_{Z^0}(y)=0`$, and (A7) at $`Z`$ yields $`C_Z(y)=0`$. This finishes the zero-row branch.

Finally, [Subspace membership of a Schwartz–Bruhat function via local coset indicators](grh_mem_of_cosets.md) applies to the linear subspace $`\{\Phi:D_P(\Phi,y)=0\}`$, taking the neighborhood to be the whole finite-adelic space: we have just proved the required membership for every integral $`t`$ and every $`Z`$. Thus $`D_P(\Phi,y)=0`$ for every Schwartz–Bruhat $`\Phi`$ above $`S`$. Put $`T=(S\cup\overline S)^c`$ and let $`q`$ be a finite translation parameter vanishing on $`T`$. Write $`\Phi_q`$ for the Schrödinger translate by $`q`$ of the box indicator. The translated box is Schwartz–Bruhat above $`S`$ by [parts 2 and 3](grh_weil_model_complete_schwartz_bruhat.md), and the Schrödinger phase is locally constant, depends only on the coordinates in $`S`$, and preserves its support. Thus $`D_P(\Phi_q,y)=0`$.

The auxiliary level places satisfy $`S\cap\overline S=\varnothing`$, so the [box-indicator naming identity](grh_name_schrodinger_act_box_indicator.md) applies. The cutoff to $`S\cup\overline S`$ fixes $`q`$, and the [vacuum projection identity](grh_proj_on_vac_elem.md) gives $`P^S\varphi^\circ=\varphi^\circ`$. Hence $`\mathcal N_S(\Phi_q)\varphi^\circ=\varrho(\lambda_f(q))\varphi^\circ`$. By the [definition of the finite Heisenberg operator](../definitions/grh_fin_heis_op.md), $`\varrho_f(q)=\mathrm{sc}(q)\varrho(\lambda_f(q))`$, where $`\mathrm{sc}(q)`$ is the unit-modulus [semicharacter](../definitions/grh_semichar.md). Let $`L`$ be the bounded evaluation functional at $`g`$ for the coefficient $`Y_y`$. Complex linearity of $`I(v_P)`$ and $`L`$ gives
```math
L\bigl(I(v_P)\varrho_f(q)\varphi^\circ\bigr)
=\mathrm{sc}(q)L\bigl(I(v_P)\varrho(\lambda_f(q))\varphi^\circ\bigr)
=\mathrm{sc}(q)D_P(\Phi_q,y)=0.
```
Since $`T`$ is closed under conjugation, these are exactly the tests required for $`T`$ by [vanishing on projection-fixed vectors from polynomial vacuum tests](grh_ext_integrated.md). Thus $`L`$ vanishes on every $`P^T`$-fixed datum at the arbitrary point $`g`$. This proves the announced conditional implication.

No period, enlarged-descent boundedness, or archimedean edge conclusion has been used in this argument.

### The initial polynomial tests, including the edge identification

This subsection discharges (A0), rather than assuming it. Put $`r_\pm=\#\varepsilon_O^{-1}(\pm1)`$, $`n_0=|n|`$, $`l'=l_V(O)`$, the definite-side parameter of $`O`$, $`\gamma=r_-`$ and $`\gamma'_w=\lfloor n_0/2\rfloor+\mathrm{wt}_O(w)`$. By [Parameter compatibility for the auxiliary pair](grh_fits_params_aux_pair.md), with the target's $`1\le j\le m`$ and its tame twist, $`l=l_W`$ fits $`O`$. Thus $`(l'_w,-l_w)`$ are matched for $`T_w=\mathrm{std}(1,\varepsilon_O,\gamma,-\gamma'_w)`$, and both parameters are injective. Since the row rank is positive, both index sets are nonempty. The two sign fibers partition $`r`$, and the [auxiliary-pair specification](../definitions/grh_aux_pair_2.md) requires $`|r|<|n|`$, so $`r_++r_-=|r|< n_0`$.

We first identify the harmonic polynomial of the highest vector. For $`a\in n`$ let $`p(a)`$ be its standard zero-based numbering. The defining formula

```math
l'_w(a)=2\left(e_w+\sum_{p(a)< h< n_0}\kappa_w(h)\right)+n_0-1-2p(a)
```

is strictly decreasing in $`p(a)`$: successive differences are $`2\kappa_w(p+1)+2>0`$. Consequently the decreasing positions of $`l'_w`$ and $`-l'_w`$ are $`p(a)`$ and $`n_0-1-p(a)`$ respectively. Write $`k_w(1,h)=k^+_w(h)`$ and $`k_w(-1,h)=k^-_w(h)`$. The fit conditions give $`k_w(\eta,h)=0`$ for $`h>r_\eta`$. If $`k_w(1,i)`$ and $`k_w(-1,j)`$ are both nonzero, then $`i+j\le r_++r_-< n_0`$. This checks both size assumptions of [Staircase products of minors are joint harmonic highest-weight vectors](grh_staircase_harmonic_highest.md). Its ordering assumption is precisely the ordering condition in [When an integer parameter fits an auxiliary pair](../definitions/grh_fits_params.md).

Let $`P_w`$ be its staircase polynomial, with $`r`$ as column set, $`n`$ as row set, parameters $`l_w,l'_w`$, and shifts $`\gamma,-\gamma'_w`$. The row vacuum weight is $`\gamma-r_-=0`$. The row lowest weight of $`l'_w`$ is

```math
\begin{aligned}
\nu_w(a)
 &=e_w+\sum_{p(a)< h< n_0}\kappa_w(h)\\
 &=\sum_{p(a)< h< n_0}k^+_w(h)
   -\sum_{n_0-1-p(a)< h< n_0}k^-_w(h). \qquad\text{(E1)}
\end{aligned}
```

For the second equality substitute $`e_w=-\sum_{1\le h< n_0}k^-_w(h)`$ and $`\kappa_w(h)=k^+_w(h)+k^-_w(n_0-h)`$, and reindex the last sum by $`h\mapsto n_0-h`$. The terms with $`1\le h\le n_0-1-p(a)`$ cancel. For the first equality with the lowest weight, the signed count for the all-positive row parameter is $`n_0-1-2p(a)`$; substituting it in [Lowest K-type parameter of a Harish-Chandra parameter](../definitions/grh_lowest_k_type.md) gives $`(l'_w(a)-(n_0-1-2p(a)))/2`$. The numerator is even by the displayed formula for $`l'_w`$. Thus (E1) checks exactly the row-weight assumption of the staircase statement, including its rounding convention.

It follows that $`P_w\ne0`$, that it is harmonic for both actions and compact primitive for $`l'_w,-l_w`$, and that its row weight is the required lowest weight. Its column weight, supplied by the staircase statement, is

```math
\omega_w(c)=-\gamma'_w+n_0\mathbf1_{\{\varepsilon_O(c)=-1\}}
 -\varepsilon_O(c)\sum_{\mathrm{ord}_O(c)< h< n_0}k_w(\varepsilon_O(c),h).
```

To verify that this is the lowest weight of $`-l_w`$, use [Matched parameters admit a joint harmonic](grh_gap_exists_is_joint_harmonic.md) for the already checked matching: obtain a joint harmonic $`Q_w\ne0`$ of both required lowest weights. Both $`P_w`$ and $`Q_w`$ satisfy the pre-joint hypotheses of the exact statement [Uniqueness of pre-joint harmonics up to a scalar](grh_gap_unique.md). Indeed compact primitivity on the column side requires no prescribed column weight, and the individual second-derivative harmonicity just obtained implies each summed row-Laplacian condition in that statement. The row weight has been checked in (E1). Hence $`Q_w=c_wP_w`$. Since $`Q_w\ne0`$, $`c_w\ne0`$. Applying a diagonal column oscillator operator and cancelling $`c_w`$ gives both $`E_{cc}P_w=\Lambda(-l_w)_cP_w`$ and $`E_{cc}P_w=\omega_w(c)P_w`$. As $`P_w\ne0`$ over $`\mathbb C`$, $`\omega_w(c)=\Lambda(-l_w)_c`$. This proves all conjuncts of joint harmonicity of $`P_w`$, including the column lowest-weight equality.

Let $`v^+`$ be the highest vector of shape $`\kappa`$ for $`l'`$. We also need the exact polynomial, rather than merely some joint harmonic. Strict decrease of $`l'_w`$ proved above says that $`v^+`$ is the evaluation vector at the standard identity-position array. The top identity in the definition [Chosen integral mixed Cartan embedding](../definitions/grh_mixed_cartan.md) sends this vector to the outer product of the plus evaluation vector at that array and the minus evaluation vector at the reverse-position array. In [Tensor polynomial map for an auxiliary pair](../definitions/grh_tensor_poly.md) the polynomial of an outer product is the product of its two letter polynomials: expand the finite double sum and distribute multiplication. For either sign, the coefficient identity underlying [Linear map from Weyl coordinates to polynomials via the Gram matrix](../definitions/grh_to_poly.md) gives that the polynomial of the evaluation vector at an array $`Y`$ is $`f^+_k(Y^{\mathsf T}X)`$. To check this identity from the definitions, expand each leading minor of $`Y^{\mathsf T}X`$ by Cauchy–Binet and then multiply. Each resulting term is a product of row minors in $`Y`$ times the corresponding product in $`X`$. The standard-tableau spanning property puts both families in the chosen basis, and its linear independence makes the two successive coefficient extractions unique. By the definition of the Gram matrix the resulting expansion is $`\sum_{i,j}b_i(X)G_{ij}b_j(Y)`$. This is exactly $`\mathrm{poly}_k((b_j(Y))_j)`$. Apply this with the identity and reverse-position arrays and then make the letter substitution. A size-$`h`$ determinant becomes respectively the determinant on the first $`h`$ rows or the last $`h`$ rows, and on the first $`h`$ ordered columns of the relevant sign. These are precisely the matrices in [Staircase products of minors are joint harmonic highest-weight vectors](grh_staircase_harmonic_highest.md). Therefore, with variables renamed into their infinite-place blocks (if the fixed enumerations of $`n`$ used for $`l'`$ and for the mixed Cartan embedding are kept separate, let $`P\in\mathrm{GL}_n(\mathbb C)`$ be the row permutation matrix transporting the latter's indicator array to the former's; since $`(P^{-1})^{\mathsf T}=P`$, the intertwining axiom of the mixed Cartan embedding multiplies the product by $`\prod_w(\det P)^{e_w}`$ and the nonzero sign $`(\det P)^{e_w}\in\{\pm 1\}`$ is absorbed into each local joint harmonic $`P_w`$ without affecting nonvanishing or joint harmonicity),

```math
P_O^{\mathrm{harm}}(v^+)=\prod_w P_w. \qquad\text{(E2)}
```

This computation uses the Gram matrix in [Linear map from Weyl coordinates to polynomials via the Gram matrix](../definitions/grh_to_poly.md); replacing that map by an unweighted basis expansion would give the wrong identity. The highest-vector coordinates are real, since they are integer minor products evaluated on a $`0/1`$ array, so $`\overline{v^+}=v^+`$. Each $`P_w`$ is nonzero and the polynomial ring is a domain. In particular (E2) also proves $`v^+\ne0`$ and the Weyl-coordinate dimension is positive.

Now apply [Local joint harmonics give an edge for the archimedean Weil representation](grh_is_edge_of_is_joint_harmonic.md), with $`s=\varepsilon_O`$, $`t=1`$, parameters $`l,l'`$, shifts $`\gamma,\gamma'`$, and local polynomials $`P_w`$. Every matching and joint-harmonic hypothesis was checked above. It gives the edge with polynomial vector $`v_{P_O^{\mathrm{harm}}(v^+)}`$. Its swapped half is the half edge for $`\Omega^{\mathrm{sw}}`$ from $`\overline{e_{l',1}}`$ to $`\overline{e_{l,\varepsilon_O}}`$.

Write $`F_\Xi=\mathrm{form}_{l'}\Xi`$ for the adelic form attached to $`\Xi`$ and $`Y_{v^+}=\overline{F_\Xi}`$. By [Harish–Chandra parameter of an auxiliary pair on V](grh_is_hc_param_param_v.md) and [The adelic form of prescribed type attached to an algebraic form](grh_is_form_of_alg_form.md), $`F_\Xi`$ is a form of type $`e_{l',1}`$ on the standard definite space. Complex conjugation of its convolution identity and invariances makes $`Y_{v^+}`$ a form of the conjugate type. The scalar in [The auxiliary theta lift as a normalized conjugate theta integral](grh_theta_eq_smul_star_lift_swap.md) is nonzero: its Weyl dimension is positive by (E2), and the index of the auxiliary level in $`K_0`$ is a finite positive integer (the coset space contains the identity coset). The previously proved $`\theta_O\Xi=0`$ consequently gives

```math
\mathrm{lift}\left((\mathcal K_{W,V,a,b})^{\rm sw},
 I(v_{P_O^{\mathrm{harm}}(v^+)})\Upsilon_O,Y_{v^+}\right)=0. \qquad\text{(E3)}
```

The character weights needed by [Archimedean action of the adelic Weil representation on integrated vectors](grh_pair_weil_integrated.md) are exactly $`\gamma=r_-`$ for $`a`$ and $`\gamma'_w=\lfloor n_0/2\rfloor+\mathrm{wt}_O(w)`$ for $`b`$; these follow from [Auxiliary character determined by the negative signs](../definitions/grh_aux_pair_a.md), [Rank twist of the character of an auxiliary pair](../definitions/grh_aux_pair_b.md) and the auxiliary pair's weight specification. That statement checks the action identity required by the swapped half edge, for the swapped pair kernel and the finite datum $`\Upsilon_O`$. The convolution conclusion in [Half-edge condition for theta lifts](../definitions/grh_is_half_edge.md) now gives, for every polynomial $`P`$, a compactly supported real convolution of the zero function (E3). Hence

```math
\mathrm{lift}\left((\mathcal K_{W,V,a,b})^{\rm sw},
 I(v_P)\Upsilon_O,Y_{v^+}\right)=0
 \quad\text{for every }P. \qquad\text{(E4)}
```

The conclusion used is the convolution equality, which the half-edge definition makes independent of the open-level premise used for its separate form conclusion.

For any Weyl vector $`u`$ put $`Y_u(h)=\overline{\langle u,\overline\rho(h_\infty^{-1})\Xi(h_f)\rangle}`$. Fix $`g,P`$ and consider the scalar

```math
f_{g,P}(u)=\mathrm{lift}\left((\mathcal K_{W,V,a,b})^{\rm sw},
 I(v_P)\Upsilon_O,Y_u\right)(g).
```

It is complex-linear in $`u`$: the Gram form is conjugate-linear in $`u`$, and the displayed outer conjugation reverses that. All these coefficients are automorphic and rapid by [Automorphy of coefficients of algebraic forms on a standard unitary space](grh_is_automorphic_alg_form_coeff.md) and [Rapid decay of automorphic functions when all signs agree](grh_mem_rapid_functions.md), so the theta integrals are integrable and linearity can be passed through them. The Gram identity [Weyl Gram identity for rectangular Schur matrices](grh_schur_conj_transpose_weyl_gram_schur.md), specialized to equal row types and $`w=z`$ unitary, gives unitarity of its Schur matrix. The determinant twist has modulus one, so it also gives unitarity of $`\overline\rho`$. At $`x\in G_\infty(V)`$ this gives $`R_xY_u=Y_{\overline\rho(x)u}`$. The equivariance [Right-translation equivariance of the theta lift](grh_lift_equivariant.md) and [Archimedean action of the adelic Weil representation on integrated vectors](grh_pair_weil_integrated.md) therefore give

```math
f_{g,P}(\overline\rho(x)v^+)=
\mathrm{lift}\left((\mathcal K_{W,V,a,b})^{\rm sw},
 I\bigl(\Omega(1,x^{-1})v_P\bigr)\Upsilon_O,Y_{v^+}\right)(g)=0. \qquad\text{(E5)}
```

For the last equality, [Archimedean Weil action of a block-diagonal unitary pair on polynomial vectors](grh_real_pair_weil_poly_vector.md) applies: its first matrix is $`1`$, commuting with the sign matrix of $`W`$, and its second matrix is $`x^{-1}`$, commuting with the identity sign matrix of $`V`$. Thus $`\Omega(1,x^{-1})v_P`$ is a nonzero scalar times another polynomial vector, to which (E4) applies. The parameter $`l'`$ is injective by [Harish–Chandra parameter of an auxiliary pair on V](grh_is_hc_param_param_v.md). Apply [Cyclicity of the highest vector for the conjugate Weyl representation](grh_highest_vector_cyclic.md) to the linear functional $`f_{g,P}`$ and (E5). It gives $`f_{g,P}(u)=0`$ for all $`u`$, and $`g,P`$ were arbitrary.

Finally replacing the second character $`b`$ by $`1`$ only multiplies this lift, at the output point $`g\in G(W)`$, by $`b(\det g)`$: in the pair Weil formula the $`b`$-factor is $`b(\det g)^{-1}`$ and is independent of the integrated $`V`$ variable. This scalar is nonzero. We obtain exactly (A0) with the second character $`1`$ for every Gram functional. Positive definiteness from [Positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md) identifies the Weyl space conjugate-linearly with its full linear dual, so this covers every coordinate functional used in the preceding reflection argument. Apply that completed argument, with the already established reflection and twist hypotheses. The initial descent therefore vanishes on **every** datum fixed by the vacuum projection off the level.

### A uniform bound for the one-plane remainder

This subsection supplies the analytic remainder bound for the tower induction. Its integrated zero term is treated separately in the following subsection.

Let $`W'`$ be any enlarged source and let $`D':W'\rightsquigarrow W_0`$ be a one-plane splitting, whose existence at a positive stage is the exact statement [Two-stage factorization of a base-adapted splitting](grh_exists_is_base_adapted_stage.md). Write $`V=I_n`$, let $`\chi`$ be the source character at this stage, let $`\omega=\omega_{\chi,1}`$ on $`\mathcal S(\mathrm{Hom}(W',V))`$, and let $`Z`$ be the zero term for the induced source-Hom splitting. Put

```math
\ell=\theta_{\mathrm{Hom}(W',V)}-
 \theta_{\mathrm{Hom}(W_0,V)}\circ Z.
```

It is a continuous linear functional. The pointwise zero-term identity [Pointwise formula for the zero term of a splitting](grh_zero_term_apply.md) at zero gives the particularly useful formula

```math
\ell(\phi)=\int_{\mathbb A_E^{n\times\{\star\}}/E^{n\times\{\star\}}}
 \left(\theta(\phi)-\theta(\varrho(Kb)\phi)\right)\,db, \qquad\text{(B1)}
```

where $`K`$ is the isotropic frame of the Hom splitting in adelic coordinates, and the quotient mean is normalized to mass one. Identify $`b`$ with an $`n`$-by-one adelic matrix. Since $`V=I_n`$ has Gram matrix and frame both $`1`$, the source-Hom tensor frame gives $`Kb=\mathrm{vec}(b\,k_{\mathbb A}^*(J_{W'})_{\mathbb A}x_{W'})`$: insert its frame $`x_V\otimes(x_{W'}^{-1})^{\mathsf T}`$ and use $`x_{W'}^*(J_{W'})_{\mathbb A}x_{W'}=J_s`$. Thus the parameter is taken modulo the displayed rational matrix lattice. The integrand is continuous and rational-periodic: the frame is rational before the adelic coordinate change and [The raw theta functional is invariant and normalized](grh_is_theta_functional_raw_theta.md) makes the rational translations act trivially under $`\theta`$. It is therefore integrable on the compact quotient. In particular, a uniform bound on the differences in (B1) bounds $`|\ell(\phi)|`$ by the same number.

Translations along $`K`$ leave $`Z`$ unchanged. To see this directly, write the zero term at a residual vector $`y`$ as the mean of the raw theta function at $`\tilde\iota y+Kb`$. Pairings of $`K`$ with itself and with $`\tilde\iota`$ vanish by the splitting Gram identities. Translating by $`Kt`$ consequently just replaces $`b`$ by $`b+t`$, without a Heisenberg phase. Translation invariance of Haar probability on the compact quotient proves $`Z\varrho(Kt)=Z`$. More explicitly, apply [vanishing from archimedean theta evaluations](grh_eq_zero_of_real_vec.md) to the difference of these two residual vectors: their raw-theta evaluations agree at every residual argument, hence in particular at every archimedean argument in that statement, so their difference is zero in the Banach model. Combining this with rational invariance of $`\theta`$ proves

```math
\ell\bigl(\varrho(\mathrm{vec}(x_V^{-1}(z k^*J_{W'})_{\mathbb A}x_{W'}))\phi\bigr)
 =\ell(\phi)\qquad(z\in\mathrm{Mat}_{n\times\{\star\}}(E)), \qquad\text{(B2)}
```

where $`k`$ is the rational isotropic frame of $`D'`$. The displayed vectors are exactly the rational vectors of the Hom model in this isotropic direction. Equations (B1) and (B2) give the zero-term translation properties used here.

Every $`h\in G(V)`$ has $`\mathrm{ht}_V(h)=1`$. Indeed, for a nonzero vector in the moved lattice, its positive definite Hermitian norm is a nonzero algebraic integer in the totally real subfield: finite integrality follows because $`h_f`$ is unitary and the vector has integral coordinates in that frame. Its algebraic norm is a nonzero positive integer. The product of its positive archimedean conjugates is at least one, so their sum, the squared Euclidean length in the chosen archimedean coordinates, is at least one. Since the capped minimum also includes $`1`$, that minimum is exactly $`1`$.

By [Joint moderate growth of a theta kernel](grh_theta_kernel_moderate_growth.md) there are constants $`C\ge0`$ and $`A\in\mathbb N`$ bounding $`|\theta(\omega(g,h)\phi)|`$ by $`C\|\phi\|\mathrm{ht}_{W'}(g)^A`$. Heisenberg translations are isometries in the $`L^1`$ model and Weil covariance moves a translation through $`\omega(g,h)`$. The same bound therefore applies to each translated term in (B1). It follows that

```math
|\ell(\omega(g,h)\phi)|\le 2C\|\phi\|\mathrm{ht}_{W'}(g)^A. \qquad\text{(B3)}
```

Fix a polynomial $`P`$ and a finite Heisenberg translate $`f_0=\varrho_f(y)\varphi^\circ`$ of the vacuum. We claim that there is $`C_{P,y}`$, independent of $`g,h`$, with the following property: after a rational translate $`g_1=\gamma g`$ chosen below,

```math
\left|\ell\bigl(\omega(g_1,h)I(v_P)f_0\bigr)\right|\le C_{P,y}. \qquad\text{(B4)}
```

If $`H=\mathrm{ht}_{W'}(g)\le2`$, take $`\gamma=1`$ and use (B3), giving $`2C\|I(v_P)f_0\|2^A`$. If $`H>2`$, [A short nonzero isotropic vector at height greater than two](grh_exists_short_isotropic.md) supplies a nonzero isotropic column $`\xi`$ in the moved lattice with length at most $`2/H`$. Both $`\xi`$ and $`k`$ have left inverses over $`E`$: a nonzero one-column matrix does, and $`l^*J_{W'}`$ is a left inverse of $`k`$. Their Gram matrices are both zero. Apply [Witt’s extension theorem for frames in a Hermitian space with an adelic point](grh_space_witt.md) in the order $`X=\xi,Y=k`$ to obtain a rational isometry $`\gamma`$ with $`\gamma\xi=k`$. Use its adelic group embedding in $`g_1`$. Then

```math
g_1^{-1}x_{W'}^{-1}k_{\mathbb A}=g^{-1}x_{W'}^{-1}\xi_{\mathbb A}.
```

Thus the column $`k`$ at $`g_1`$ is integral at every finite place and has archimedean length at most $`2/H`$. Rational translation identifies the two moved lattices by $`u\mapsto\gamma u`$, preserving all their coordinate lengths, so $`\mathrm{ht}_{W'}(g_1)=H`$.

Apply [A weighted Fock moment bound for the adelic Weil kernel](grh_exists_norm_name_le.md) with source $`S=W'`$, target $`T=V`$, naming-place set empty, $`\Psi=\mathbf1_{\rm box}`$ for the empty set (so its name is the identity), finite vector $`f_0`$, $`N=0`$, $`\rho=1`$, and height variable $`H`$. Use (B3) as its functional bound, with constant $`Y=2C`$. Its polynomial-moment hypothesis is [Polynomial Fock vectors have finite weighted norms](grh_weighted_norm_poly_vector_ne_top.md) at exponent $`A`$. For its geometric hypotheses take $`c=k`$ and choose the rational invertible basis matrix $`d`$ of the moved definite lattice supplied by [A uniform height bound for short basis matrices](grh_exists_short_basis_matrix.md). Since $`\mathrm{ht}_V(h)=1`$, its columns have length at most a fixed constant $`c_V`$. Hence the two lattice radii may be $`x=c_V`$, $`y=2/H`$, with $`xy=c_V(2/H)`$. The source column is isotropic, giving its second geometric condition. Its third condition is exactly (B2).

For its final alternative use the implication about uniform differences, rather than the support-nonvanishing branch. In the notation of that statement, $`d'=h^{-1}x_V^{-1}d_{\mathbb A}`$ and $`c'=g_1^{-1}x_{W'}^{-1}k_{\mathbb A}`$. Weil covariance sends a translation by $`\mathrm{vec}(d'zc'^*J_{s,\mathbb A})`$ past $`\omega(g_1,h)`$ to a translation along $`K`$, and as $`z`$ varies these exhaust all $`Kt`$: indeed the transformed matrix is

```math
h\,(d'zc'^*J_s)\,g_1^{-1}
 =d_{\mathbb A}z\,k_{\mathbb A}^*(J_{W'})_{\mathbb A}x_{W'}.
```

Here $`x_V=1`$ because $`V`$ is standard. This is $`K(d_{\mathbb A}z)`$ in the preceding coordinate formula, and $`d_{\mathbb A}z`$ exhausts all parameter matrices because $`d`$ is invertible. The zero term of every such translate agrees with the original zero term, as proved before (B2). The differences for $`\ell`$ are consequently the differences for $`\theta`$. Their uniform bound therefore bounds $`|\ell(\omega(g_1,h)\phi)|`$ by (B1). This checks the final implication in the moment statement for every $`\phi`$ and every proposed bound. All its hypotheses now hold. Its conclusion with $`N=0`$ bounds the left side of (B4) by a fixed moment constant times $`\|v_P\|_{(A)}`$, because $`\rho^{2A}=1`$. Together with the $`H\le2`$ bound this proves (B4).

For clarity about what (B4) establishes, let $`Y`$ be an automorphic bounded coefficient on $`V`$ and suppose the lower-stage argument has established

```math
\int_{[G(V)]}\theta_{\mathrm{Hom}(W_0,V)}
 \bigl(Z\omega(g,h)f\bigr)Y(h)\,dh=0
 \quad\text{for every }g \text{ and every permitted }f. \qquad\text{(B0)}
```

For the fixed test $`f=I(v_P)f_0`$, rational left invariance of the full theta function gives $`\Theta(f,Y)(g)=\Theta(f,Y)(g_1)`$. Subtract (B0) at $`g_1`$ and apply (B4). This gives

```math
|\Theta(f,Y)(g)|\le C_{P,y}\int_{[G(V)]}|Y(h)|\,dh,
```

a bound independent of $`g`$. The integral is finite: continuity and rational invariance make $`Y`$ a continuous function on the compact standard definite quotient, so it is bounded there and absolutely integrable against its finite quotient measure. The original theta integral is integrable by the rapid-coefficient statement already used. The remainder integral is absolutely integrable by (B4), so their difference, the zero-term integral in (B0), is integrable too; this also justifies the subtraction when proving boundedness. Thus **(B0) implies boundedness for every polynomial finite-vacuum test**, with a complete analytic estimate. The continuous-functional extension [Vanishing on projection-fixed vectors from polynomial vacuum tests](grh_ext_integrated.md) can be applied after these test lifts have been killed by the Hecke argument. The estimate does not assume a uniform bound for every datum or interchange that extension with a supremum over $`g`$.

To use this bound in induction one needs (B0) from lower-stage descent vanishing for projection-fixed data. An arbitrary $`g`$ need not preserve the finite projection, so directly taking $`Z\omega(g,1)f`$ as the lower-stage datum is insufficient. The next subsection proves (B0) using a compact–parabolic decomposition and an adapted-projection calculation.

### The projected zero term at an arbitrary point

This subsection proves (B0) for a base-adapted one-plane splitting $`D:W'\rightsquigarrow W_0`$, provided the lift from $`W_0`$, with character $`a_0`$, vanishes for every $`P^S`$-fixed datum. The character on $`W'`$ is $`a_0\upsilon_{U(1)}`$.

First we construct the required decomposition of $`g\in G(W')`$. Write $`s`$ for the signs of $`W'`$ and use the [isotropic frame in standard adelic coordinates](../definitions/grh_k_adelic.md), $`K=x_{W'}^{-1}k_{D,\mathbb A}`$. In these coordinates $`J=J_{s,\mathbb A}=x_{W'}^*J_{W',\mathbb A}x_{W'}`$, so $`K^*JK=k_{D,\mathbb A}^*J_{W',\mathbb A}k_{D,\mathbb A}=0`$. The matrix of $`g`$ preserves $`J`$, whose archimedean components are $`\mathrm{diag}(s)`$ and whose finite component is the identity. At a real place, normalize the nonzero isotropic vector $`g^{-1}K`$ to have Euclidean length one. The vector $`K`$ already has length one by base adaptedness. If $`v`$ is either of these normalized isotropic vectors, its projections $`v_+,v_-`$ to the positive and negative coordinate spaces satisfy $`\|v_+\|^2=\|v_-\|^2=1/2`$: subtracting these two numbers gives $`v^*Jv=0`$, and adding gives $`\|v\|^2=1`$. There is therefore a unitary on each coordinate space taking the corresponding component of $`K`$ to that of $`g^{-1}K/\|g^{-1}K\|`$ at that place. For example, apply [Witt’s theorem for Hermitian frames with equal Gram matrices](grh_witt_2.md) with identity form to the one-column frames in each space, whose Gram matrices are $`1/2`$ and hence whose columns have left inverses. Their block sum $`\kappa_\infty`$ is Euclidean unitary and commutes with $`J`$, so it lies in the maximal compact subgroup. Thus $`g_\infty\kappa_\infty K=K t_\infty`$ for a nonzero scalar $`t_\infty`$ at each real place.

Here is the finite-place step with the integral hypotheses included. Put $`A=\mathbb A_{E,f}`$ and $`R=\widehat{\mathcal O}_E`$. The column $`g_f^{-1}K_f`$ has a left inverse, since $`\tilde\ell_D^*K_f=1`$ and $`g_f`$ is invertible. By [The everywhere-integral finite adeles form a valuation pair](grh_is_valuation_pair_ohat.md) and [Making a left-invertible matrix primitive by a block triangular change of basis](grh_gap_exists_is_primitive_matrix_mul.md), there is $`b_f\in A^\times`$ making $`x=g_f^{-1}K_fb_f`$ primitive over $`R`$. Its norm $`x^*x`$ is zero. The column $`y=K_f`$ is itself primitive: both $`K_f`$ and $`\tilde\ell_{D,f}`$ are integral and $`\tilde\ell_{D,f}^*K_f=1`$.

We prove the needed transitivity on such primitive isotropic columns from [Integral unitary transitivity on orthonormal frames over the finite adeles](grh_witt_ohat_of_orthonormal.md). The trace-one element $`\tau`$ of [The trace-one element of the Weil data](../definitions/grh_trace_one.md) is integral, and $`\tau+\bar\tau=1`$ because $`\bar\jmath=-\jmath`$. For a primitive isotropic column $`v`$, choose an integral row $`L`$ with $`Lv=1`$, and put

```math
w=L^*,\qquad l=w-v\tau(w^*w).
```

Then $`v^*l=l^*v=1`$ and $`l^*l=0`$, by expansion and $`v^*v=0`$. With the integral unit $`\varepsilon`$ in [Chosen integral finite adele unit of norm −1](../definitions/grh_norm_neg_one.md), for which $`\bar\varepsilon\varepsilon=-1`$, the two columns

```math
v+l\tau,\qquad (v+l(\tau-1))\varepsilon
```

are integral and have Gram matrix $`I_2`$: their norms before multiplication by $`\varepsilon`$ are $`1,-1`$, and their mutual inner product is $`(\tau-1)+\bar\tau=0`$. Their change-of-basis matrix from $`(v,l)`$ is invertible over $`R`$, with determinant $`-\varepsilon`$. Construct these two-frames for $`v=y`$ and $`v=x`$. The exact statement [Integral unitary transitivity on orthonormal frames over the finite adeles](grh_witt_ohat_of_orthonormal.md) applies: the field contains the required primitive $`5040`$th root by the Weil data. It gives $`\kappa_f\in K_0(W')`$ mapping the first two-frame to the second. Cancelling their common invertible change-of-basis matrix gives $`\kappa_f y=x`$, hence $`g_f\kappa_f K_f=K_fb_f`$. Combining this with the real construction gives $`\kappa\in K_\infty K_0`$ and $`t\in\mathbb A_E^\times`$ such that $`(g\kappa)K=Kt`$.

For completeness the passage from this frame identity to radical and Levi coordinates is elementary. In the ordered splitting frame $`(K,\tilde\iota,\tilde\ell)`$ the Gram matrix has residual block $`J_0=\tilde\iota^*J\tilde\iota`$, the standard adelic sign form of $`W_0`$, and is

```math
\begin{pmatrix}0&0&1\\0&J_0&0\\1&0&0\end{pmatrix}.
```

The frame identity and preservation of this Gram matrix force the matrix of $`g\kappa`$ to have blocks

```math
\begin{pmatrix}t&A&B\\0&u&C\\0&0&t^{-*}\end{pmatrix},\qquad u^*J_0u=J_0.
```

Set $`c=-Ct^*`$ and $`Q=Bt^*`$. The remaining Gram identities give $`A=c^*J_0u`$ and $`Q+Q^*=-c^*J_0c`$. Consequently $`z=-\jmath(Q+\tfrac12c^*J_0c)`$ is self-adjoint and

```math
Q=-\tfrac12\bigl(\jmath^{-1}(z+z^*)+c^*J_0c\bigr).
```

These are exactly the radical and Levi matrices in [The source mixed term of a radical element acts by a character and a translation](grh_gap_source_term_radical_elt.md) and [The source mixed term of a Levi element](grh_gap_source_term_levi.md). Thus

```math
g\kappa=\mathsf n_D(c,z)m_D(t,u). \qquad\text{(B5)}
```

We next verify the projection condition on the residual datum. Put $`H=\mathrm{Hom}(W',V)`$, $`H_0=\mathrm{Hom}(W_0,V)`$ and $`Z=Z_{\mathrm{Hom}(D,V)}`$. For $`P^S_Hf=f`$, let $`f_1=\omega_{a_0\upsilon,1}(\kappa^{-1},1)f`$. The finite matrix of the Hom action is $`1\otimes(\kappa_f)^{\mathsf T}`$, integral with integral inverse. [The Weil action commutes with the projection at integral places](grh_omega_proj_on.md) therefore gives $`P^S_Hf_1=f_1`$; the determinant character is a scalar and also commutes with $`P^S_H`$.

By [Adaptedness of the splitting induced on the source of a Hom space](grh_is_adapted_hom_source.md), the Hom splitting is adapted at the identity to its specified Hom basis. Its residual block is the embedding $`I_H:H_0\to H`$ in standard adelic coordinates. This block is integral at the finite places, and $`I_{H,f}^*I_{H,f}=1`$, since both finite standard forms are the identity. For a residual standard-lattice vector $`w`$, $`I_{H,f}w`$ is therefore an ambient standard-lattice vector with the same finite norm. The zero-term formula [Pointwise formula for the zero term of a splitting](grh_zero_term_apply.md) implies

```math
Z\varrho_H(I_Hv)=\varrho_{H_0}(v)Z. \qquad\text{(B6)}
```

Indeed substitute the formula for $`Zf`$ at a residual argument, use the Heisenberg product law, and use $`I_H^*J_HI_H=J_{H_0}`$ and $`K_H^*J_HI_H=0`$. The phase from the residual argument is precisely the residual Heisenberg phase, while the phase involving the integration variable is $`1`$. Both sides consequently have the same raw-theta evaluation at every residual argument. Apply [vanishing from archimedean theta evaluations](grh_eq_zero_of_real_vec.md) to their difference; its evaluations vanish in particular at all archimedean residual arguments, so the vector difference is zero. This proves (B6) on the Banach model. For a finite argument $`v=\lambda_f(w)`$ the semicharacters in the definition of $`\varrho_f`$ also agree, because $`I_{H,f}w`$ and $`w`$ have equal norm. Thus (B6) holds with finite Heisenberg operators as well.

Let $`e`$ retain the places in $`S\cup\bar S`$. Since $`I_{H,f}(ew)=eI_{H,f}w`$, [The finite Heisenberg average is invariant under lattice translations supported on the conjugation closure](grh_fin_heis_op_proj_on.md) applied to $`f_1=P^S_Hf_1`$ gives $`\varrho_{H,f}(eI_{H,f}w)f_1=f_1`$. Equation (B6) now gives $`\varrho_{H_0,f}(ew)Zf_1=Zf_1`$ for every integral $`w`$. Average this identity over the residual standard lattice of mass one, or use [Averaging finite Heisenberg operators preserves a constant image](grh_map_proj_on_eq_const.md) with the identity map. We obtain

```math
P^S_{H_0}(Zf_1)=Zf_1. \qquad\text{(B7)}
```

This argument uses only the residual block of the adapted frame; it does not claim projection-fixity after applying an arbitrary $`g`$.

Finally, apply (B5) inside the integrand in (B0). At mixed coordinate $`0`$, [The source mixed term of a radical element acts by a character and a translation](grh_gap_source_term_radical_elt.md) has character $`1`$ and Heisenberg translation $`0`$. The exact Levi statement, with upper character $`a_0\upsilon`$, lower character $`a_0`$, second character $`1`$ and $`x=0`$, gives

```math
Z\omega_{a_0\upsilon,1}(g,h)f
=c_t\,\omega_{a_0,1}(u,h)Zf_1,
\qquad
c_t=\chi_{1,n}(t)^{-1}|t|_{\mathbb A}^{n/2}\ne0. \qquad\text{(B8)}
```

The scalar is independent of $`h`$. The lower-stage vanishing hypothesis applies to $`Zf_1`$ by (B7), at point $`u`$, and hence its theta integral is zero. Its integrability follows from the same rapid-coefficient lift statement as before; (B8) also proves integrability of the left side. Integrating (B8) proves (B0) for every $`g`$ and every $`P^S`$-fixed $`f`$.

The zero-plane variant used as the induction base causes no exception. The residual embedding is then an invertible rational isometry and $`g=m_D((),u)`$ for its conjugate $`u`$ on the residual space. There is no radical or compact factor. Its integral residual block proves (B7) directly for $`Zf`$. With no planes, the parameter space in the [pointwise zero-term formula](grh_zero_term_apply.md) is zero. Its quotient is a single point of Haar mass one, so at the residual argument $`y=0`$ the formula gives $`\widetilde{Z\phi}(0)=\widetilde\phi(0)`$ for every $`\phi\in\mathcal S(H)`$. By [theta evaluation at zero](grh_space_theta_apply.md) on $`H`$ and $`H_0`$, this is $`\theta_{H_0}(Z\phi)=\theta_H(\phi)`$. Apply this identity to $`\phi=\omega_{a_O,1}(g,h)f`$. In (B8) the empty block has determinant $`1`$, so $`c_t=1`$ and the upper and lower characters are both $`a_O`$. The upper lift integral is therefore the lower lift at $`u`$ with datum $`Zf`$, which vanishes by (B7) and the initial full descent condition.

### Vanishing at every allowed hyperbolic stage

Write $`r_0=|R|`$, $`n_0=|V_j|`$, and fix a Weyl vector $`u`$. Put $`Y_u=\overline{\mathrm{coeff}(1,\mathrm{gram}(u),\Xi)}`$, and let $`S`$ now denote the complement of the conjugation closure of the auxiliary level places. Thus $`S=\bar S`$, and $`w,\bar w\in S`$. We prove vanishing on every $`P^S`$-fixed datum at every base-adapted stage $`D:W'\rightsquigarrow W_j`$ with $`p`$ planes and

```math
2r_0+2p+3< n_0,\qquad \text{character }a_O\upsilon^p. \qquad\text{(B9)}
```

The coefficient $`Y_u`$ is automorphic and rapid by the results already used above. It is spherical at $`w`$: an integral element supported on $`\{w,\bar w\}`$ has identity reduction at every level place, so [Principal congruence invariance of algebraic level forms](grh_alg_form_rep_eq_self_of_mem.md) fixes $`\Xi`$, and [Algebraic-form coefficients commute with finite adelic right translation](grh_alg_form_coeff_alg_form_rep.md) carries this invariance to its coefficient and its conjugate. If $`X_w`$ is the target's Hecke root, set $`X=\overline{X_w}`$. The coefficient map commutes with each finite translate by the latter statement. Since the coefficients $`q^{\binom i2}`$ in the Hecke polynomial are real, complex conjugation carries the given equation to

```math
\mathcal H_{R_V,w}(X)Y_u=0,\qquad |X|=q^{1-n_0+r_0/2}. \qquad\text{(B10)}
```

This includes the phase of the root; it does not replace that root by its absolute value. The modulus is the calculation from the read test-value definition in the earlier transfer subsection.

For $`p=0`$ use the initial full descent condition and the zero-plane calculation just given. For $`p>0`$, [Two-stage factorization of a base-adapted splitting](grh_exists_is_base_adapted_stage.md), with $`p`$ identified with one point and $`p-1`$ remaining indices, gives a base-adapted one-plane splitting of $`W'`$ over $`\mathbb H^{p-1}\oplus W_j`$. The tautological splitting of that residual space is base-adapted, and $`2r_0+2(p-1)+3< n_0`$ follows from (B9). Apply induction to it, with character $`a_0=a_O\upsilon^{p-1}`$. The preceding subsection now proves (B0) for the one-plane splitting, with upper character $`a_O\upsilon^p`$.

Fix a polynomial $`P`$ and a finite Heisenberg translate $`f_0=\varrho_f(y)\varphi^\circ`$ with $`y`$ zero on $`S`$. The test $`f=I(v_P)f_0`$ satisfies $`P^S f=f`$: [The projection P^S fixes the vacuum vector](grh_proj_on_vac_elem.md), [Projection of a finite Heisenberg translate of a fixed vector](grh_proj_on_fin_heis_op.md) and [Finite-place projection commutes with the integrated archimedean Heisenberg action](grh_proj_on_integrated.md) give the three successive equalities. In particular $`P^{\{\bar w\}}f=f`$, since its lattice average is one of the factors of $`P^S`$ (equivalently use [Projection on a union of finite places](grh_proj_on_union.md)). The one-plane remainder estimate (B4), and (B0) just proved, bound its lift independently of $`g`$.

All other hypotheses of the generic transfer calculation (T0)–(T3) can now be checked. Use the representation of finite right translation on the space $`\mathcal U`$ of rapid automorphic coefficients on $`V`$. It is invariant under these translations. Define $`L_f(Y)(g)=\int_{[G(V)]}\theta(\omega_{a_O\upsilon^p,1}(g,h)f)Y(h)\,dh`$. For every $`Y\in\mathcal U`$ and every $`g`$, [continuous linear dependence of the lift value on its datum](grh_theta_kernel_exists_clm_lift.md) applies because $`Y`$ is rapid. Thus $`f\mapsto L_f(Y)(g)`$ is complex-linear for every $`Y,g`$, which gives complex-linearity of $`f\mapsto L_f`$. For fixed $`f`$, linearity in $`Y`$ follows from linearity of the integral on these integrable coefficients. [Right-translation equivariance of the theta lift](grh_lift_equivariant.md) gives

```math
L_{\Omega(h,k)f}(Y)(g)=L_f(R_V(k^{-1})Y)(gh),
```

which is (T0); all functions being integrated are integrable by rapidness. The first splitting character is $`a_O\upsilon^p=\upsilon^{r_-+p}`$ and the second is $`1`$. Their base changes are unramified at $`\bar w`$: [The splitting character is unramified at every finite place](grh_char_unramified_at_upsilon.md) gives triviality on finite units for each power of $`\upsilon`$, and $`x/\bar x`$ is again a finite unit for a local unit $`x`$. Both character hypotheses of [Spherical Hecke transfer under finite adelic equivariance](grh_hecke_transfer_of_equivariant.md) therefore hold. The source rank for that statement is $`d=r_0+2p`$, its target rank is $`n_0`$, and its excess $`n_0-d`$ is positive by (B9). Sphericality and the coefficient Hecke equation are (B10); the finite projection condition was checked above; boundedness was proved using (B0). Apply exactly the earlier operator calculation with its retained Frobenius phases. Its scalar product is nonzero and $`q^{d+1}|X'|\le1`$, so the bounded small-root argument gives $`L_f(Y_u)=0`$.

At a fixed point $`g`$, [Continuous linear dependence of theta lift values on the datum](grh_theta_kernel_exists_clm_lift.md) makes $`f\mapsto L_f(Y_u)(g)`$ a bounded complex-linear functional. It vanishes on every test $`I(v_P)\varrho_f(y)\varphi^\circ`$ with $`y`$ zero on $`S`$, as just proved. Apply [Vanishing on projection-fixed vectors from polynomial vacuum tests](grh_ext_integrated.md) to this functional. It vanishes on every $`P^S`$-fixed datum. Since $`g`$ and $`u`$ were arbitrary, this finishes the induction and proves the full hyperbolic-stage descent vanishing under (B9).

### Unfolding a full-rank coefficient to a complementary period

Here is the general period implication, with its approximation step proved. Write $`V=I_n`$, let $`n=N\sqcup l`$ under a fixed bijection $`\varepsilon`$, and let $`T=\bar T`$ be a set of finite places. Suppose a continuous, rational-left-invariant function $`Y`$ on $`G(V)`$ is right invariant under the integral finite subgroup $`K_T`$ supported on $`T`$. Suppose also that its lift to $`\mathbb H^N`$, with characters $`(\upsilon^{|N|},1)`$, is zero for every datum fixed by $`P^T`$. Then, for every $`h_1\in G(I_N)`$,

```math
\int_{[G(I_l)]}Y\bigl(\mathrm{block}_\varepsilon(h_1,u)\bigr)\,du=0. \qquad\text{(P0)}
```

The quotient of the definite group is compact; continuity and rational-left invariance therefore make $`Y`$ bounded. Put $`G=G(V)`$, $`H=G(I_l)`$, $`i(u)=\mathrm{block}_\varepsilon(1,u)`$, $`c=\mathrm{block}_\varepsilon(h_1,1)`$, and let $`y=\mathrm{Inc}(\varepsilon\circ\mathrm{inl})`$ be the rational $`n\times N`$ frame. Its Gram matrix is $`1_N`$. Direct block multiplication gives $`i(u)y=y`$. Conversely a unitary matrix fixing $`y`$ preserves its orthogonal complement and is the identity on its span, so the stabilizer of $`y`$ is exactly $`i(H)`$. This also proves that $`i`$ is a closed embedding and identifies its rational subgroup with the rational stabilizer of $`y`$. Put

```math
t(h)=h^{-1}c,\qquad \eta(g)=gy,\qquad
\Phi(g)=\left|\varphi^\circ_{\mathbb A}
   \bigl(\xi_{\mathcal W}\mathrm{vec}(\eta(g))\bigr)\right|^2,
```

where $`\xi_{\mathcal W}`$ is the [scaling idele](../definitions/grh_scale_idele.md). Let $`d^{-1}=\jmath\xi_{\mathcal W}\overline{\xi_{\mathcal W}}`$, an invertible adele; the symbol denotes this specified adele, rather than a separately normalized different. For an adelic vector $`v`$ of length $`n\times N`$ define

```math
e_v(g)=\psi_E\left(d^{-1}(1-e_T)v\mathbin{\cdot}
                 \mathrm{vec}(\eta(g))\right). \qquad\text{(P1)}
```

Here $`e_T`$ has zero infinite part and finite components $`1`$ on $`T`$ and $`0`$ elsewhere. In particular these characters retain **the finite coordinates outside $`T`$**, together with the infinite coordinates. In the application $`T`$ is the off-level set, so they retain the level coordinates. The uncontrolled finite coordinates are the off-level ones.

We first obtain, for every $`v`$,

```math
\int_{i(\Gamma_H)\backslash G}
 e_v(t(h))\Phi(t(h))Y(h)\,dh=0,
\quad
\int_{i(\Gamma_H)\backslash G}\Phi(t(h))|Y(h)|\,dh<\infty. \qquad\text{(P2)}
```

For the details of this Fourier step take the standard splitting $`D`$ of $`\mathbb H^N`$ over the zero space. Its Hom splitting over $`V`$ is adapted to its specified basis $`B`$ by [Adaptedness of the splitting induced on the source of a Hom space](grh_is_adapted_hom_source.md). If $`K`$ is its isotropic adelic frame, take the datum

```math
f_v=\varrho\left(KB\left(\xi_{\mathcal W}
                  \overline{(1-e_T)v}\right)\right)\varphi^\circ
```

and evaluate its lift at the Levi element with linear coordinate $`\xi_{\mathcal W}h_1`$. The finite translation is zero on $`T`$, so the Heisenberg product law, disjointness of the finite supports, and vacuum projection invariance give $`P^Tf_v=f_v`$. The full lift is zero by hypothesis. Apply the exact draft statement [Fourier coefficients of a theta lift as periods over stabilisers](../assets/grh_gap_centre_coeff_eq_integral_stabilizer.md) with $`x_0=y`$ and $`T_0=y^*y=1_N`$. Its Fourier coefficient is consequently zero.

We spell out its integrand. The Levi source-term identity [The source mixed term of a Levi element](grh_gap_source_term_levi.md) changes the mixed argument to $`h^{-1}y\xi_{\mathcal W}h_1=\xi_{\mathcal W}\eta(t(h))`$. Moving the displayed Heisenberg translation past this mixed argument contributes $`\psi_E(\jmath\xi_{\mathcal W}\overline{\xi_{\mathcal W}}(1-e_T)v\cdot\mathrm{vec}(\eta(t(h))))`$. This follows from the commutator $`\varrho(a)\varrho(b)\varrho(a)^{-1}\varrho(b)^{-1}`$ and $`K^*J\widetilde\ell=1`$; the factor $`1/2`$ in each Heisenberg multiplication cancels between the two orders. The adapted mixed-vacuum formula [The mixed model of a translated vacuum is a Gaussian times the vacuum](grh_gap_mixed_term_omega_vac_elem.md) gives the remaining factor $`\Phi(t(h))`$. The residual space has rank zero, whose vacuum theta value is $`1`$. Thus the theta term is $`c_0 e_v(t(h))\Phi(t(h))`$, with $`c_0\ne0`$: it is the product of the nonzero adapted-vacuum constant and the nonzero Levi character and modulus. It is independent of $`h`$ and $`v`$. Division by $`c_0`$ gives (P2).

The integrable-terms hypothesis in this application does hold. For these translated-vacuum data, at a fixed source Levi point each rational-matrix term has absolute value a fixed constant times a Gaussian in its infinite coordinates and a compactly supported locally constant function of its finite coordinates. On a compact set of target representatives the finite supports lie in one fixed compact subset of $`\mathrm{Mat}_{n\times N}(\mathbb A_{E,f})`$ and the positive infinite Gaussian quadratic forms have a common positive lower bound. Rational matrices in that finite support lie in one fractional $`\mathcal O_E`$-lattice. The resulting common majorant is a constant times the convergent lattice Gaussian sum $`\sum_{a\in\mathfrak a^{n\times N}}\exp(-b\|a\|^2)`$, for some $`b>0`$. The absolute sum of theta terms is rational-left invariant, by simultaneous permutation of its rational indices. The definite quotient has compact representatives and finite measure; multiplying this bound by the bounded $`Y`$ proves the integrable-terms hypothesis. The Fourier-coefficient statement also proves integrability on the stabilizer quotient. Taking absolute values of its explicit single-term formula gives the second assertion of (P2).

Define

```math
B(g)=\int_{[H]}Y\bigl(i(u)c g^{-1}\bigr)\,du.
```

This is continuous, by dominated convergence on a compact set of representatives of $`[H]`$ and the global bound for $`Y`$. If $`\eta(a)=\eta(b)`$ then $`b^{-1}a`$ fixes $`y`$, so $`a=b i(u_0)`$ for some $`u_0`$. Since $`c`$ commutes with $`i(H)`$, right invariance of the quotient integral under $`u\mapsto uu_0^{-1}`$ proves $`B(a)=B(b)`$. The group $`H`$ is unimodular, so this right translation preserves its quotient measure. The desired assertion is $`B(1)=0`$.

Suppose $`B(1)\ne0`$. Let $`\mathcal C_{\mathrm{int}}=G_\infty(V)\times K_0(V)`$, a compact set, and let $`\mathcal Z=\mathbb T^{\mathrm{Mat}_{n\times N}(\mathbb A_E)}`$, a compact Hausdorff product. The continuous phase map is $`e(g)=(e_v(g))_v\in\mathcal Z`$. If $`a\in\mathcal C_{\mathrm{int}}`$ and $`e(a)=e(1)`$, nondegeneracy of the standard additive character implies

```math
(1-e_T)\mathrm{vec}(ay-y)=0. \qquad\text{(P3)}
```

Indeed all characters of the scalar product against an arbitrary adelic $`v`$ are $`1`$; choose one coordinate of $`v`$ at a time and use the local nondegeneracy, with the invertible factor $`d^{-1}`$. Let $`k_T`$ keep the finite components of $`a`$ on $`T`$ and replace every other component, including infinity, by $`1`$. It belongs to $`K_T`$, and (P3) gives $`ay=k_Ty`$. The fibre property of $`B`$ and right $`K_T`$ invariance of $`Y`$ yield $`B(a)=B(k_T)=B(1)`$.

Consequently the compact set

```math
\mathcal C_{\mathrm{int},-}=
\{a\in\mathcal C_{\mathrm{int}}:\mathrm{Re}(B(a)/B(1))\le0\}
```

has phase image disjoint from $`e(1)`$. Compact Hausdorff separation gives a continuous real function $`\phi\ge0`$ on $`\mathcal Z`$ with $`\phi(e(1))>0`$ and $`\phi=0`$ on $`e(\mathcal C_{\mathrm{int},-})`$. If $`\Phi(g)>0`$, the vacuum formula and $`(\xi_{\mathcal W})_f=\alpha`$ imply that $`\eta(g)_f`$ is integral. It is an orthonormal frame, since $`g`$ is unitary and $`y^*y=1`$. The exact draft statement [Integral unitary transitivity on orthonormal frames over the finite adeles](grh_witt_ohat_of_orthonormal.md), applied to the integral frames $`y_f`$ and $`\eta(g)_f`$, gives $`k_f\in K_0(V)`$ with $`k_fy_f=\eta(g)_f`$; its root-of-unity hypothesis is included in the Weil datum. The point $`a=(g_\infty,k_f)`$ belongs to $`\mathcal C_{\mathrm{int}}`$ and has $`\eta(a)=\eta(g)`$. Thus $`e(a)=e(g)`$ and $`B(a)=B(g)`$. Whenever $`\phi(e(g))\Phi(g)>0`$ it follows that $`\mathrm{Re}(B(g)/B(1))>0`$.

The bounded linear functional

```math
\mathcal L(\chi)=\int_{i(\Gamma_H)\backslash G}
 \chi(e(t(h)))\Phi(t(h))Y(h)\,dh
```

on $`C(\mathcal Z)`$ is well defined by (P2). It vanishes on every coordinate function by (P2). On the image of $`e`$, products of coordinates are coordinates ($`e_ve_w=e_{v+w}`$), conjugates are coordinates ($`\overline{e_v}=e_{-v}`$), and the constant is $`e_0`$. Equivalently restrict to the compact closure of $`e(G)`$ in $`\mathcal Z`$; there these identities hold and the coordinates separate points. The exact draft [Stone–Weierstrass theorem](../library/folland_real_analysis/assets/lib_stone_weierstrass_torus.md) therefore makes their span uniformly dense on that closure. Hence $`\mathcal L(\phi)=0`$.

This contradicts positivity after integration in stages. For

```math
F(h)=\phi(e(t(h)))\Phi(t(h))Y(h),\qquad
\rho(h)=\phi(e(t(h)))\Phi(t(h))B(t(h))/B(1)
```

we have $`\mathrm{Re}\rho\ge0`$ everywhere, and it is positive near $`h=c`$, since $`t(c)=1`$, $`\Phi(1)>0`$, and $`\phi(e(1))>0`$. The function $`F`$ is continuous, invariant under $`i(\Gamma_H)`$, and integrable by (P2). Because $`i(u)`$ fixes $`y`$ and commutes with $`c`$, the phase and vacuum factors are constant on each left $`i(H)`$-orbit of $`h`$. Therefore

```math
\int_{[H]}F(i(u)h)\,du
=\phi(e(t(h)))\Phi(t(h))B(t(h))=\rho(h)B(1).
```

Apply the exact draft [Unfolding in stages with a nonzero normalization constant](../assets/grh_exists_integral_stages_eq_mul.md), with its group $`L`$ the one-point group and its closed embedding the just verified $`i`$. It gives $`\mathcal L(\phi)=R B(1)`$ with $`R\ne0`$, the contradiction. This proves (P0), including the case $`N=\varnothing`$: then the phase space has only its constant coordinate and the same argument reduces to the zero lift to the zero space. The complementary-period implication has thus been proved directly.

### The concrete rank inequality and the small stabilizers

Put $`X=\log x`$ as in the admissible datum. The existential constant defining $`C_P`$ is a natural number, by the exact statement [A generator of the finite part with integral vacuum values and Galois-conjugate jets](grh_exists_is_jet_conjugate_generator.md). The [parameter constant](../definitions/grh_parameters_c.md) consequently satisfies $`c(P)\ge N_0\ge18480`$. The scale conditions give $`X\ge100\cdot10^{12}c(P)>10`$. Since $`m\le2e^{X/2}`$ and $`r\ge e^{5X}`$,

```math
\frac r m\ge\frac12e^{9X/2}>1000.
```

For example $`e^{45}>2000`$ follows already by the first five terms of its positive power series. Also $`m\ge2`$ by its prescribed positive power of $`2`$. Thus $`m< r+1`$, $`k=r+1-m`$, $`t=5r`$, and $`|B_j|=r+9m+1`$, by the [member-index specification](../definitions/grh_member_index.md) and $`j\le m`$. The definite coordinate rank is $`n_0=r+t=6r`$, by [Cardinality of the disjoint union of row and auxiliary indices](grh_card_v.md). Direct calculation now gives

```math
2|R|+2|B_j|+3=4r+18m+5<6r=n_0. \qquad\text{(P4)}
```

This is precisely (B9) for $`|B_j|`$ planes.

The small index set has $`|S|\le r+t=6r`$. The [rank at stage](../definitions/grh_data_n.md) $`m`$ satisfies $`n_m=k+m(5r+1)\ge10r+2`$, so $`|S|\le2n_m`$. Its principal level is $`K_S(\varpi^2)`$. The exact draft [Principal congruence level of any multiple of the conjugate generator lies in the chosen level](grh_principal_level_le_chosen_level.md) applies since $`\varpi=\overline{\pi_G}`$ divides $`\varpi^2`$, and gives $`K_S(\varpi^2)\le K_{\mathrm{chosen}}`$. The exact draft [Trivial rational stabilizers below the chosen congruence level](../assets/grh_class_aut_eq_bot_of_le_chosen_level.md), with the rank bound just checked, therefore gives

```math
\Gamma_{I_S,f}\cap g_cK_S(\varpi^2)g_c^{-1}=\{1\}
\qquad(c\in\mathcal C). \qquad\text{(P5)}
```

Hence the stabilizer-weighted small class sum is exactly the unweighted sum in (C). This does not require a separate assertion about the big row-fixing stabilizers: the weights of those stabilizers already occur on both sides of (C), and every inner sum will be zero individually.

### Cartan-product equivariance for the product-form specialization

The following representation calculation is also established. Use the blocks $`N,l`$ of a [divided splitting](../definitions/grh_divided_splitting.md), its bijection $`\varepsilon`$, the two column counts $`k^+,k^-`$, and its [chosen mixed Cartan embedding](../definitions/grh_mixed_cartan.md) $`M`$ with integral left inverse $`\Lambda`$. Write $`U=S_{k^+}(\mathrm{Inc}(\varepsilon\circ\mathrm{inl}))`$ and $`V_-=S_{k^-}(\mathrm{Inc}(\varepsilon\circ\mathrm{inr}))`$. Thus the bilinear product in the [product-form definition](../definitions/grh_product_form.md) is $`\Pi(y,\eta)=\Lambda(Uy\otimes V_-\eta)`$. Its important extra identity is

```math
M\Pi(y,\eta)=Uy\otimes V_-\eta. \qquad\text{(P6)}
```

Here is why the arbitrary choice of the left inverse does not obstruct this identity. Put $`d=|n|=|N|+|l|`$ and write $`\Phi=V_E^\infty`$, viewing $`M`$ and $`\Lambda`$ over $`\mathbb C`$. Let $`\rho_N:\{0,\dots,|N|-1\}\xrightarrow{\sim}N`$ and $`\rho_l:\{0,\dots,|l|-1\}\xrightarrow{\sim}l`$ be the fixed enumerations used in the determinant products $`\Delta_N^1`$ and $`\Delta_l^1`$ of [Weyl evaluations with nonzero determinant product determine linear maps](grh_ext_weyl_eval.md), with exponent $`1`$ at every $`\tau\in\Phi`$. Applying that statement over the infinite domain $`\mathbb C`$ to the quotient projection modulo the span of $`\{b^{N,k^+}(\widetilde A):\Delta_N^1(\widetilde A)\ne0\}`$ (and the zero map) shows that these evaluations span $`\mathbb C^{I_{N,k^+}}`$, and likewise the evaluations $`b^{l,k^-}(\widetilde B)`$ with $`\Delta_l^1(\widetilde B)\ne0`$ span $`\mathbb C^{I_{l,k^-}}`$. By bilinearity of $`(y,\eta)\mapsto Uy\otimes V_-\eta`$, it suffices to show $`Uy\otimes V_-\eta\in\mathrm{im}M`$ for $`y=b^{N,k^+}(\widetilde A)`$ and $`\eta=b^{l,k^-}(\widetilde B)`$ with $`\Delta_N^1(\widetilde A)\ne0`$ and $`\Delta_l^1(\widetilde B)\ne0`$. For each $`\tau\in\Phi`$, define $`A_\tau\in\mathbb C^{N\times N}`$ and $`B_\tau\in\mathbb C^{l\times l}`$ by

```math
(A_\tau)_{a,\rho_N(q)}=\widetilde A((\tau,a),q)\quad(a\in N,\ 0\le q<|N|),
\qquad
(B_\tau)_{b,\rho_l(q)}=\widetilde B((\tau,b),q)\quad(b\in l,\ 0\le q<|l|).
```

Reindexing rows and columns of $`A_\tau`$ by $`\rho_N`$ gives the $`\tau`$-block matrix of $`\Delta_N^1(\widetilde A)`$, so $`\det A_\tau\ne0`$ and $`A_\tau\in\mathrm{GL}_N(\mathbb C)`$; likewise $`B_\tau\in\mathrm{GL}_l(\mathbb C)`$ for every $`\tau\in\Phi`$.

Let $`\iota:n\xrightarrow{\sim}\{0,\dots,d-1\}`$ be the fixed enumeration in the top-vector identity of the [chosen mixed Cartan embedding](../definitions/grh_mixed_cartan.md), and write $`\mathbf e_a`$ ($`a\in n`$) for the standard basis of $`\mathbb C^n`$. That top-vector identity gives

```math
M v_{\kappa_O}(p_{\mathrm{id}})
=v_{k^+}(p_{\mathrm{id}})\otimes v_{k^-}(p_{\mathrm{rev}}),
```

where $`v_\kappa(p_{\mathrm{id}})=b^{n,\kappa}(\delta_{\mathrm{id}})`$ and $`v_\kappa(p_{\mathrm{rev}})=b^{n,\kappa}(\delta_{\mathrm{rev}})`$ are evaluated on the indicator arrays $`\delta_{\mathrm{id}}`$ and $`\delta_{\mathrm{rev}}`$ whose column $`q`$ (at every $`\tau\in\Phi`$) is $`\mathbf e_{\iota^{-1}(q)}`$ and $`\mathbf e_{\iota^{-1}(d-1-q)}`$, respectively, for $`0\le q< d`$, and $`0`$ for $`q\ge d`$. Define the bijection $`\sigma:n\xrightarrow{\sim}n`$ sending the first $`|N|`$ indices of $`\iota`$ to the ordered big block and the last $`|l|`$ indices, read backwards, to the ordered small block:

```math
\sigma(\iota^{-1}(q))=\varepsilon(\mathrm{inl}(\rho_N(q)))\quad(0\le q<|N|),
\qquad
\sigma(\iota^{-1}(d-1-q))=\varepsilon(\mathrm{inr}(\rho_l(q)))\quad(0\le q<|l|).
```

Since $`d=|N|+|l|`$, the index sets $`\{0,\dots,|N|-1\}`$ and $`\{d-1-q:0\le q<|l|\}`$ partition $`\{0,\dots,d-1\}`$, and $`\varepsilon:N\sqcup l\to n`$ is a bijection, so $`\sigma`$ is a bijection. Let $`P\in\mathrm{GL}_n(\mathbb C)`$ be its permutation matrix, satisfying $`P\mathbf e_a=\mathbf e_{\sigma(a)}`$ for all $`a\in n`$, viewed as a constant family across $`\tau\in\Phi`$. Because $`P`$ is a permutation matrix, $`P^{-1}=P^{\mathsf T}`$ and hence $`(P^{-1})^{\mathsf T}=P`$. Applying the Cartan intertwining identity of the [chosen mixed Cartan embedding](../definitions/grh_mixed_cartan.md) to $`P`$ and $`v_{\kappa_O}(p_{\mathrm{id}})`$, together with [Schur matrix action on Weyl evaluations when the determinant exponents vanish](grh_schur_mul_vec_weyl_eval_of_det_exp_zero.md) (with source and target row sets both equal to $`n`$, where the rank and zero-exponent conditions hold automatically), gives

```math
M w_0
=\bigl(S_{k^+}(P)v_{k^+}(p_{\mathrm{id}})\bigr)\otimes\bigl(S_{k^-}(P)v_{k^-}(p_{\mathrm{rev}})\bigr)
=b^{n,k^+}(P\delta_{\mathrm{id}})\otimes b^{n,k^-}(P\delta_{\mathrm{rev}}),
```

where $`w_0=\bigl(\prod_{\tau\in\Phi}(\det P)^{e_O(\tau)}\bigr)S_{\kappa_O}(P)v_{\kappa_O}(p_{\mathrm{id}})`$. At every $`\tau\in\Phi`$, column $`q`$ of $`P\delta_{\mathrm{id}}`$ is $`P\mathbf e_{\iota^{-1}(q)}=\mathbf e_{\varepsilon(\mathrm{inl}(\rho_N(q)))}`$ for $`0\le q<|N|`$, and column $`q`$ of $`P\delta_{\mathrm{rev}}`$ is $`P\mathbf e_{\iota^{-1}(d-1-q)}=\mathbf e_{\varepsilon(\mathrm{inr}(\rho_l(q)))}`$ for $`0\le q<|l|`$.

Now let $`g=(g_\tau)_{\tau\in\Phi}`$ be the invertible block-diagonal family $`g_\tau=\mathrm{block}_\varepsilon(A_\tau,(B_\tau^{-1})^{\mathsf T})\in\mathrm{GL}_n(\mathbb C)`$, so $`(g_\tau^{-1})^{\mathsf T}=\mathrm{block}_\varepsilon((A_\tau^{-1})^{\mathsf T},B_\tau)`$. Applying the Cartan intertwining identity to $`g`$ and $`w_0`$, and again applying [Schur matrix action on Weyl evaluations when the determinant exponents vanish](grh_schur_mul_vec_weyl_eval_of_det_exp_zero.md) for row sets $`n\to n`$, yields

```math
M\left[\left(\prod_{\tau\in\Phi}(\det g_\tau)^{e_O(\tau)}\right)S_{\kappa_O}(g)w_0\right]
=b^{n,k^+}(g P\delta_{\mathrm{id}})\otimes b^{n,k^-}(g^{-\mathsf T}P\delta_{\mathrm{rev}})
\in\mathrm{im}M.
```

At every $`\tau\in\Phi`$ and every $`0\le q<|N|`$, column $`q`$ of $`(g P\delta_{\mathrm{id}})_\tau`$ is

```math
g_\tau\mathbf e_{\varepsilon(\mathrm{inl}(\rho_N(q)))}
=\sum_{a\in N}(A_\tau)_{a,\rho_N(q)}\mathbf e_{\varepsilon(\mathrm{inl}(a))}
=\sum_{a\in N}\widetilde A((\tau,a),q)\,\mathbf e_{\varepsilon(\mathrm{inl}(a))},
```

which agrees with column $`q`$ of $`(\mathrm{Inc}(\varepsilon\circ\mathrm{inl})\widetilde A)_\tau`$. By the column-below condition of the [divided splitting](../definitions/grh_divided_splitting.md), $`|N|\le d`$ and $`k^+(\tau,h)=0`$ for all $`|N|\le h< d`$, so every minor in $`b^{n,k^+}`$ has height $`h<|N|`$ and depends only on columns $`0,\dots,|N|-1`$. Applying [Schur matrix action on Weyl evaluations when the determinant exponents vanish](grh_schur_mul_vec_weyl_eval_of_det_exp_zero.md) to $`N\to n`$ (whose rank and zero-exponent hypotheses are precisely the column-below condition) gives

```math
b^{n,k^+}(g P\delta_{\mathrm{id}})
=b^{n,k^+}(\mathrm{Inc}(\varepsilon\circ\mathrm{inl})\widetilde A)
=S_{k^+}(\mathrm{Inc}(\varepsilon\circ\mathrm{inl}))\,b^{N,k^+}(\widetilde A)
=Uy.
```

Likewise, for every $`\tau\in\Phi`$ and every $`0\le q<|l|`$, column $`q`$ of $`(g^{-\mathsf T}P\delta_{\mathrm{rev}})_\tau`$ is

```math
(g_\tau^{-1})^{\mathsf T}\mathbf e_{\varepsilon(\mathrm{inr}(\rho_l(q)))}
=\sum_{b\in l}(B_\tau)_{b,\rho_l(q)}\mathbf e_{\varepsilon(\mathrm{inr}(b))}
=\sum_{b\in l}\widetilde B((\tau,b),q)\,\mathbf e_{\varepsilon(\mathrm{inr}(b))},
```

which agrees with column $`q`$ of $`(\mathrm{Inc}(\varepsilon\circ\mathrm{inr})\widetilde B)_\tau`$. Since $`k^-`$ has columns below $`l`$ in $`n`$, every minor in $`b^{n,k^-}`$ has height $`h<|l|`$ and depends only on columns $`0,\dots,|l|-1`$, so the same zero-exponent Schur evaluation identity for $`l\to n`$ gives

```math
b^{n,k^-}(g^{-\mathsf T}P\delta_{\mathrm{rev}})
=b^{n,k^-}(\mathrm{Inc}(\varepsilon\circ\mathrm{inr})\widetilde B)
=S_{k^-}(\mathrm{Inc}(\varepsilon\circ\mathrm{inr}))\,b^{l,k^-}(\widetilde B)
=V_-\eta.
```

Hence $`Uy\otimes V_-\eta\in\mathrm{im}M`$ for all spanning vectors $`y`$ and $`\eta`$, and by bilinearity for every $`y\in\mathbb C^{I_{N,k^+}}`$ and $`\eta\in\mathbb C^{I_{l,k^-}}`$. Since $`\Lambda M=1`$, the map $`M\Lambda`$ acts as the identity on $`\mathrm{im}M`$, proving (P6).

For fixed $`y`$ put $`C_y(\zeta)=\Pi(y,\overline\zeta)`$, a conjugate-linear map. If $`a`$ is an archimedean unitary on the small block and $`g=\mathrm{block}_\varepsilon(1,a)`$, the intertwining property of $`M`$ and (P6) give

```math
\overline\rho_{\kappa_O,e_O}(g)C_y(\zeta)
=C_y\bigl(\overline\rho_{k^-,0}(a)\zeta\bigr). \qquad\text{(P7)}
```

Indeed applying $`M`$ to the left side acts trivially on $`Uy`$ and acts on the minus factor by $`S_{k^-}((\bar a^{-1})^{\mathsf T})=S_{k^-}(a)`$, because $`a`$ is unitary. On the right side, complex conjugation of $`\overline\rho_{k^-,0}(a)\zeta=S_{k^-}(\bar a)\zeta`$ gives $`S_{k^-}(a)\bar\zeta`$. The inclusion Schur maps commute with these actions by ordinary block multiplication and the zero-exponent Schur evaluation formula. Thus the two images under $`M`$ agree. The map $`M`$ is injective since it has the left inverse $`\Lambda`$, which proves (P7). No equivariance of an arbitrary left inverse has been assumed.

Finally there is no remaining coordinate-conjugation issue in (C). Define $`Q(g,h)`$ to have $`J`$-coordinate the conjugate of the small theta kernel with basis polynomial $`S_-(b_J)`$. Our already defined $`q_c`$ has the unconjugated theta kernel as that coordinate. Consequently $`q_c`$ is exactly the coordinatewise conjugate of that vector, and $`\Pi(y,q_c)=C_y(Q(g,g_c))`$. This equality follows from the displayed coordinate definitions.

### The theta-product specialization of the complementary period

Fix a divided splitting with blocks $`N,l`$, its divided lattice $`L`$, a finite big-block point $`h_1`$, a big-block Weyl vector $`y`$, the source point $`g`$, and the small theta character $`b=b_j`$. In the application $`N=B_j`$ and $`l=S`$. Write $`x=\gamma_L`$, and write $`A`$ for the integral point chosen in the product-form definition. Thus $`xA`$ is the identity off the conjugation closure of the level places: this holds for $`x`$ by the divided-lattice definition and for $`A`$ by the point specification in the product-form definition. Put $`T=(S_O\cup\overline{S_O})^c`$, and let $`K_T`$ be the integral subgroup supported there. Set $`C_y(\zeta)=\Pi(y,\overline\zeta)`$ as in (P7). For a small finite point $`h`$ let $`Q(g,h)`$ have $`J`$-coordinate the conjugate of the small theta kernel with polynomial $`S_-(b_J)`$, and define

```math
f(h)=\left\langle\delta_{\mathrm{block}_\varepsilon(h_1,h)xA}
                  (C_y(Q(g,h))),\Xi\right\rangle_A.
```

This is exactly the product-form pairing in (C), since $`\overline{Q(g,g_c)}=q_c`$. Here and below the subscript $`A`$ on the pairing denotes the auxiliary-form space, whereas the un-subscripted $`A`$ in a group product denotes the fixed integral point.

The point-form evaluation identity is

```math
\langle\delta_z(w),\Xi\rangle_A
 =\langle w,\Xi(z)\rangle_{\mathrm{Weyl}}. \qquad\text{(P8)}
```

Indeed apply [Class sum of a delta form](grh_class_sum_delta_form.md) to $`L_t(v)=\langle v,\Xi(t)\rangle_{\mathrm{Weyl}}`$, regarded as an additive map in $`v`$. The rational Weyl action preserves the Gram pairing, by [Weyl Gram identity for rectangular Schur matrices](grh_schur_conj_transpose_weyl_gram_schur.md); the level character is unitary, so its two factors in the pairing cancel. These are exactly that class-sum statement's covariance hypotheses. The class-sum definition of the form pairing then gives (P8). The same identity with an archimedean component follows by the definition of [Coefficient map for algebraic forms](../definitions/grh_alg_form_coeff.md) and Gram invariance.

Choose a real Heisenberg translate $`v`$ of the big-block vacuum for which

```math
z=\theta_{a_O,b^{-1}}^{W_j,I_N}(v)(g,(1,h_1))\ne0.
```

This choice is justified by [Vanishing of a Weil-model vector from its archimedean theta evaluations](grh_eq_zero_of_real_vec.md): the Weil transform of the vacuum by the fixed pair $`(g,h_1)`$ is nonzero, since the action is invertible and the vacuum has positive norm; if every real translate had zero theta value that statement would make this transformed vector zero. Moving its real translation through the Weil action gives the asserted real translate of the original vacuum. In particular its finite part is unchanged. Let $`\iota_l:r\hookrightarrow l`$ be the small-block embedding of the [divided splitting](../definitions/grh_divided_splitting.md), so $`\varepsilon(\mathrm{inr}(\iota_l(i)))=u_O(i)`$. Take $`\Psi`$ to be the indicator of $`\mathrm{Inc}(\iota_l)`$ modulo the chosen modulus squared. In the application this is the indicator in the [table-theta definition](../definitions/grh_table_theta.md). Write $`\mathrm{datum}`$ for the modulus datum, $`\mathrm{gram}`$ for the Gram functional and $`\mathrm{coeff}`$ for the algebraic coefficient map. For the standard coordinate vectors $`e_J`$ of the small Weyl space put

```math
\phi_J=v\boxtimes\mathrm{datum}
       (\Psi,S_-(b_J)),\quad
L_J=\mathrm{gram}(C_y(e_J)),\quad
Y_J=\overline{\mathrm{coeff}(1,L_J,\Xi)},
```

and define the scalar function on the full definite group

```math
F(h)=\sum_J\theta_{a_O,1}^{W_j,I_n}(\phi_J)(g,h)\,
                      Y_J(h(1,xA)). \qquad\text{(P9)}
```

The functions $`Y_J`$ are continuous, rational-left invariant and rapid by the coefficient results used above. Right translation preserves these properties. The theta factors are continuous and rational-left invariant. Consequently the finite sum $`F`$ is continuous and rational-left invariant; on the compact definite quotient it is bounded. The off-level projection fixes each $`\phi_J`$. To check this directly, its lattice average factors into the two coordinate averages under the target box product. The real translation in $`v`$ commutes with that finite average, and the big vacuum is fixed. The small datum is fixed off its modulus, whose places are chosen places and hence lie in $`S_O`$. Its polynomial integration commutes with the finite average, as in [Finite-place projection commutes with the integrated archimedean Heisenberg action](grh_proj_on_integrated.md). Thus $`P^T\phi_J=\phi_J`$.

For $`k\in K_T`$, [Scalar action of the pair Weil representation on vectors fixed by the finite-place projection](grh_pair_weil_eq_smul_of_proj_on_eq.md) gives $`\omega_{a_O,1}(1,k)\phi_J=a_O(\det_f k)\phi_J=\phi_J`$. The last equality follows because $`a_O`$ is a power of $`\upsilon`$ and [The splitting character is unramified at every finite place](grh_char_unramified_at_upsilon.md) makes it trivial on finite integral determinants. Also $`k`$ commutes with $`xA`$, because their finite supports are disjoint. It has identity reduction at every auxiliary level place, so $`\Xi(tk)=\Xi(t)`$ by its defining auxiliary-level transformation law, with character $`1`$. The coefficient formula therefore gives $`Y_J(hk(1,xA))=Y_J(h(1,xA))`$. This proves $`F(hk)=F(h)`$.

Let $`\psi`$ be any $`P^T`$-fixed datum for the pair $`(\mathbb H^N,I_n)`$ with characters $`(\upsilon^{|N|},1)`$ and let $`a\in G(\mathbb H^N)`$ be an arbitrary source point. Source box-product factorization, using [Theta factorization for a direct sum in the source of the Hom space](grh_theta_box_prod_source.md) and [The pair Weil action preserves box products under direct sums in the source](grh_pair_weil_box_prod_source.md), gives

```math
\Theta_{\mathbb H^N,I_n;\upsilon^{|N|},1}(\psi,F)(a)
=\sum_J\Theta_{\mathbb H^N\oplus W_j,I_n;
                  \upsilon^{|N|}a_O,1}
       (\psi\boxtimes\phi_J,R_{(1,xA)}Y_J)(a,g). \qquad\text{(P10)}
```

There is no extra determinant scalar: the source-factor characters multiply to $`\upsilon^{|N|}a_O`$, while their second characters are both $`1`$. All terms are integrable by rapidness of the translated coefficients and the theta-integrability statement used in constructing the lift; the finite sum may therefore be moved through the integral. The product datum is $`P^T`$-fixed because its lattice average splits into the two averages fixing $`\psi`$ and $`\phi_J`$. The equivariance identity [Right-translation equivariance of the theta lift](grh_lift_equivariant.md), with the target-of-Hom translation $`(1,xA)`$, changes each lift on the right to the lift with coefficient $`Y_J`$ and datum $`\omega(1,(1,xA)^{-1})(\psi\boxtimes\phi_J)`$. This datum remains $`P^T`$-fixed. In fact $`(xA)^{-1}=1`$ at each place of $`T`$, so its local Hom action is the identity there and commutes with the averaging operator; the determinant twist is a scalar and also commutes with it. The tower vanishing already proved, with $`p=|N|`$ and (P4), kills each term. Hence the left side of (P10) is zero for every such $`\psi`$. All hypotheses of (P0) have now been checked for $`F`$, giving its zero complementary period.

We identify that period without dropping the archimedean factors. For $`u=(u_\infty,u_f)\in G(I_l)`$, target factorization ([Theta factorization on Hom spaces under a block-diagonal target splitting](grh_theta_box_prod_target.md), [The dual-pair Weil representation respects box products under a block-diagonal target action](grh_pair_weil_box_prod_target.md)) yields a big theta scalar $`z`$ and the small theta expansion. The big and small second splitting characters are respectively $`b^{-1}`$ and $`b`$, so their product is $`1`$, precisely the second character in (P9). Put $`a=u_\infty`$, $`A_\infty=\mathrm{block}_\varepsilon(1,a)`$ and $`X_f=\mathrm{block}_\varepsilon(h_1,u_f)xA`$. Write $`t_a`$ for the column of unconjugated small theta coordinates at $`(a,u_f)`$ and $`t`$ for the same column at $`(1,u_f)`$, so $`\bar t=Q(g,u_f)`$. The weight of $`a_O`$ is the number of negative source signs, and $`a`$ acts on the positive-definite small target. Thus [equivariance of Heisenberg integration for the right archimedean factor](grh_pair_weil_integrated_right.md) and the [action on Fock letters](grh_real_pair_weil_fock_letters.md) give row substitution by $`a^{-1}`$ on the minus letters. Both row sets are $`l`$, so the [Schur expansion of the substituted basis polynomial](grh_sum_schur_smul_nabla_basis.md) has zero determinant exponents. By linearity of theta in the polynomial,
```math
(t_a)_J=\sum_K S_{k^-}(a^{-1})_{JK}\,t_K.
```

Write $`R=\overline\rho_{\kappa_O,e_O}`$ and $`v_a=R(A_\infty^{-1})\Xi(X_f)`$. The [coefficient formula](../definitions/grh_alg_form_coeff.md) evaluates $`Y_J`$ in (P9) as $`\overline{\langle C_y(e_J),v_a\rangle_{\mathrm{Weyl}}}`$. Since $`C_y(\overline{t_a})=\sum_J(t_a)_J C_y(e_J)`$ and the Gram pairing is conjugate-linear in its first slot, (P9) becomes
```math
F\bigl(\mathrm{block}_\varepsilon((1,h_1),u)\bigr)
=z\sum_J(t_a)_J\,\overline{\langle C_y(e_J),v_a\rangle_{\mathrm{Weyl}}}
=z\,\overline{\langle C_y(\overline{t_a}),v_a\rangle_{\mathrm{Weyl}}}.
```
Since $`A_\infty`$ is unitary, the [Weyl Gram identity](grh_schur_conj_transpose_weyl_gram_schur.md) at equal ranks and the unit modulus of the determinant twist identify the pairing inside the conjugation with $`\langle R(A_\infty)C_y(\overline{t_a}),\Xi(X_f)\rangle_{\mathrm{Weyl}}`$. On the small block the determinant exponent is zero. Applying (P7), [Schur base change](grh_schur_map.md) for complex conjugation, and [Schur multiplicativity](grh_schur_mul_left.md), both with row sets $`l\to l`$, gives
```math
R(A_\infty)C_y(\overline{t_a})
=C_y\bigl(S_{k^-}(\bar a)\overline{t_a}\bigr)
=C_y\bigl(S_{k^-}(\bar a)S_{k^-}(\overline{a^{-1}})\bar t\bigr)
=C_y(\bar t).
```
By (P8), $`\langle C_y(\bar t),\Xi(X_f)\rangle_{\mathrm{Weyl}}=f(u_f)`$. Hence

```math
F\bigl(\mathrm{block}_\varepsilon((1,h_1),u)\bigr)
                    =z\,\overline{f(u_f)}. \qquad\text{(P11)}
```

Equations (P0) and (P11), and $`z\ne0`$, imply that the small definite quotient integral of $`f`$ is zero.

### Principal level and the finite small class sum

By [the principal ideal of the untwisted modulus](grh_ideal_untwisted_modulus_eq_span.md), its exponent-two ideal is $`(\varpi^2)`$; the chosen places of the twisted auxiliary pair are the same chosen places, so this is also its chosen modulus squared. Thus the principal level used below is the small level in (C). Let $`p`$ denote the chosen generator idele of $`O`$ (locally at a chosen place it generates its prime, and it is $`1`$ elsewhere), and take $`k\in K_l(\varpi^2)`$, the principal level attached to the chosen modulus squared. Its reduction at that modulus is $`1`$. For the small modulus datum, [Action of integral finite adelic unitary elements on modulus data](grh_pair_weil_mod_datum_kf.md) therefore fixes $`\Psi`$ and its finite vacuum up to the scalar $`a_O(\det_f k)`$. This scalar is $`1`$, by the power-of-$`\upsilon`$ calculation above. Thus $`Q(g,hk)=Q(g,h)`$.

Write $`j_k=\mathrm{block}_\varepsilon(1,k)`$. We verify the required level assertion for $`x^{-1}j_kx`$. The divided lattice gives $`px^{-1}`$ integral, and unitarity gives $`\bar p x`$ integral by conjugate transpose. At chosen places $`j_k-1`$ is divisible by $`p^2`$. At conjugate chosen places it is divisible by $`\bar p^2`$: apply the chosen-place congruence to $`j_k^{-1}`$ (inverse preserves principal level) and use $`j_k^{-1}=j_k^*`$. The chosen and conjugate chosen sets are disjoint. At a chosen place $`\bar p`$ is a unit, at a conjugate chosen place $`p`$ is a unit, and at every other place both are units. It follows place by place that $`(j_k-1)/(p^2\bar p)`$ is integral everywhere. Hence

```math
p^{-1}(x^{-1}j_kx-1)
 =(px^{-1})\frac{j_k-1}{p^2\bar p}(\bar p x)
\quad\text{is integral}. \qquad\text{(P12)}
```

It follows both that $`x^{-1}j_kx`$ is integral and that its reduction at each chosen place is $`1`$. Its inverse is integral by unitarity. Conjugating by the integral unitary $`A`$ preserves these assertions. At a twist place $`x=1`$. Put $`e'=\mathrm{Inc}(\varepsilon\circ\mathrm{inl}\circ f_V)`$ and $`I=\mathrm{Inc}(u_O)`$. The point specification gives $`A^{\mathsf T}e'=I`$ after reduction there; equivalently $`e'^{\mathsf T}A=I^{\mathsf T}`$. Since $`j_k`$ is the identity on the entire big block, $`e'^{\mathsf T}j_k=e'^{\mathsf T}`$. Thus

```math
I^{\mathsf T}A^{-1}j_kA=e'^{\mathsf T}j_kA=I^{\mathsf T}.
```

Its $`I`$-rows are the identity rows. Therefore the reduction of $`A^{-1}x^{-1}j_kxA`$ is in the auxiliary level: at chosen places it is $`1`$, and at twist places it preserves the complementary span and acts as the identity on the quotient. Every determinant in its auxiliary level character is consequently $`1`$. The transformation law of $`\Xi`$ and (P8) prove

```math
f(hk)=f(h),
```

because the point at $`hk`$ is the point at $`h`$ multiplied on the right by precisely $`A^{-1}x^{-1}j_kxA`$, while its Weyl vector is unchanged.

The function $`f`$ is rational-left invariant on the small finite group. This also follows from (P11): use rational-left invariance of $`F`$ under the embedded small rational group and take the small archimedean component to be its rational component. Thus its zero quotient integral is the class sum times a positive nonzero measure factor. More explicitly decompose the definite quotient into the finitely many double cosets for the open compact level $`K_l(\varpi^2)`$. On the coset represented by $`g_c`$, the function is constant, and its measure is the common product of the archimedean volume and the level volume divided by the finite rational stabilizer order. Therefore, for some $`v_K>0`$,

```math
0=\int_{[G(I_l)]}f(u_f)\,du
=v_K\sum_c\frac{f(g_c)}{|\Gamma_{I_l,f}\cap g_cK_l(\varpi^2)g_c^{-1}|}
=v_K\sum_cf(g_c). \qquad\text{(P13)}
```

The last equality is exactly (P5). This proves the unweighted small class-sum vanishing needed in (C), for every fixed big point and vector.

### Conclusion

Apply (P13) with $`N=B_j`$, $`l=S`$, the member's divided lattice $`L_i`$, each big representative $`h_d`$, and $`y=y_i(h_d)`$. Its inner sum in (C) is zero. The finite weighted outer sum is therefore zero, and (R) gives the required table-theta evaluation zero for every $`i`$ and $`g`$.

## Formalization

```lean
lemma tableTheta_adjoint_eq_zero {w} {hw : _ ≠ w} {hS Ξ} (h : Ξ ∈ (groupAlgAction _ D.e₀).range ⊓
  ((D.auxPair ϑ j).heckePolyOnForms hw hS ((D.auxPair ϑ j).testValue w)).ker ⊓
  (D.goodLift ϑ j).rangeᗮ) i g : tableTheta j ((comparisonForm j ϑ).adjoint Ξ ⟨i, ·⟩) g = 0
```
