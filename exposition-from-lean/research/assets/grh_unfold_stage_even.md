---
type: lemma
title: "Even unfolding stages as coefficients of paired theta lifts"
status: draft
source:
  kind: note
depends_on: [grh_zero_term_fin_spec, grh_integral_const_term_at_t_mul, grh_is_theta_lift_theta_kernel, grh_integral_theta_eq_lift2, grh_arrow_tensor_fin_eval, grh_is_generic_unfold_stage, grh_pair_weil_integrated_all, grh_std_map_integrated, grh_filling_fits, grh_simple_root_sum_eq_zero_of_mem_bessel_h, grh_gap_poincare_bessel_normal_form, grh_box_prod_integrated, grh_is_lift_weight_kappa, grh_jet_scale_ne_zero, grh_column_level_zero_eq_comap, grh_reduce_family_lift_residue, grh_card_x0, grh_card_row_index, grh_m_eq_two_mul_varrho_add_two, grh_has_log_bound_index_types, grh_abs_kappa_eq, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_le_of_has_log_bound, grh_log_n_mem_window, grh_log_level_target_mem_icc, grh_incl_h_fin_mem_lat_stabilizer, grh_is_split_level_pi_places, grh_rel_index_level_of, grh_card_pi_places, grh_class_aut_column_level_eq_bot, grh_exists_places_integral_off, grh_exists_is_filling_level, grh_big_cell_measurable_and_conv_sfinite, grh_ae_asc_conv_mem_unipotent_below, grh_asc_conv_heisenberg_measure_invariant, grh_unipotent_below_eq_bessel_u, grh_exists_to_places_eq, grh_principal_level_eq_unitary_level, grh_mem_unitary_level_iff, grh_asc_conv_unitary_level, grh_md_eval_places_rpow_half, grh_mem_bessel_s, grh_mem_unitary_level_of_bessel_u_mul, grh_varsigma_strict_anti, grh_w_le_nominal_weight_add, grh_has_log_bound_weights, grh_nat_le_of_has_log_bound, grh_has_log_bound_filling_data, grh_data_n_prime, grh_k_pos, grh_lt_of_has_log_bound, grh_has_log_bound_good_idempotent, grh_mass_pos, grh_bessel_degree_pos, grh_root_discr_pos, grh_frame_scale_prod_pos, grh_abs_discr_eq_root_discr_pow, grh_volud4_eq, grh_mu0_has_weight, grh_splitting_char_u1_weights, grh_class_sum_norm_eq, grh_witt_2, grh_witt_ohat_of_orthonormal, grh_finrank_eq_two_mul_card_infinite_place, grh_ideal_zeta_int_adeles_pow_le, grh_lintegral_gauss_sum_le_ideal_zeta, grh_abs_norm_eq_prod_norm_sq, grh_adelic_cutoff_finite_volume_level, grh_class_number_le, grh_exists_bessel_u_mul_to_bessel_h, grh_gap_inst_weil_data_e, grh_inv_g_idele_smul_mem_iff, grh_is_open_int_gl, grh_is_open_principal_level, grh_is_std_tableau_set_epsilon, grh_mem_floor_group, grh_mem_std_principal_level_iff, grh_pi_g_bar_ne_zero, grh_principal_level_le_column_level, grh_reduce_family_at_split, grh_reduction_incl_h_fin_eq_one_iff, grh_mem_ud4, grh_coe_star_ud4]
uses_definitions: [grh_data_u3f1, grh_grading_2, grh_arrow_pair_2, grh_grading_y, grh_pair_eval_y, grh_arrow_pair_fin_eval, grh_chosen_level, grh_unfold_stage, grh_alg_form_coeff, grh_chain2, grh_data_lift_kernel, grh_evaluated_datum, grh_arrow_product, grh_conj_weyl_rep, grh_arrow_pair_splitting, grh_unfold_step, grh_central_rep, grh_lattice_scale, grh_parameters_2, grh_data_2, grh_space_y, grh_signs_y, grh_data_x, grh_weyl_index, grh_data_tame_char, grh_column, grh_filling, grh_bessel_fn, grh_column_coords, grh_rat_bessel, grh_middle_pair, grh_row_index, grh_chain_char, grh_datum_y, grh_rank_twist, grh_string_map, grh_bessel_group, grh_bessel_measure, grh_grading_is_generic, grh_space_quot_measure, grh_triple_weil, grh_space_theta, grh_std_space_2, grh_stacked_t, grh_hom_heis_op, grh_translated_upsilon, grh_upsilon_y, grh_integrated, grh_lift_weil_fin, grh_real_pair_weil, grh_real_map, grh_std_map, grh_real_box_prod, grh_box_prod, grh_stacked_t_fin, grh_arrow_tensor, grh_is_theta_lift, grh_jet_scale, grh_lift_in_pairs, grh_filling_is_admissible, grh_unip_order, grh_floor_modulus, grh_row_parameter, grh_filling_2, grh_formalization_conventions, grh_log_level_target, grh_trace_one_adele, grh_af, grh_at_split, grh_bessel_coord, grh_bessel_frame, grh_bessel_u, grh_chi_fin, grh_class_cutoff, grh_class_sum, grh_cm_type_2, grh_column_level, grh_data_a, grh_data_e, grh_data_g, grh_data_k, grh_data_kappa, grh_data_mu_0, grh_data_pi, grh_data_stage, grh_data_w, grh_data_y, grh_filling_classes, grh_filling_g_fin, grh_filling_reduction, grh_fin_heis_op, grh_fin_place, grh_flip_coords, grh_flip_sum, grh_g_idele, grh_has_finite_type, grh_ideal_zeta, grh_incl_h_fin, grh_int_gl_2, grh_is_std_tableau_set, grh_lat_basis, grh_level_2, grh_loc_int_2, grh_mass_2, grh_nominal_weight, grh_packet_const, grh_pair_weil, grh_parameters_e, grh_parameters_k, grh_parameters_n1, grh_parameters_zeta, grh_pi_idele, grh_pi_places, grh_poincare, grh_psi_f, grh_reduce_at, grh_rel_different_gen, grh_space_2, grh_space_finite_part, grh_space_hom, grh_split_gram, grh_splitting_char, grh_std_add_char, grh_std_tableau, grh_tableau_poly, grh_tame_char_pow, grh_tops, grh_tower_deg, grh_trace_one_2, grh_twisted_pair_weil, grh_type_kernel, grh_unipotent, grh_upsilon_u1, grh_volud4, grh_weil_data, grh_weyl_rep, grh_reduce_family, grh_std_rat_points, grh_std_emb_fin, grh_incl_x]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.unfoldStage_even"
  module: "New.Seesaw.UnfoldingStages"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/UnfoldingStages.lean"
  lines: "38-60"
  statement_hash: "7aea55b3a800"
  proof_hash: "2740dff4b1e6"
---

## Statement

Let $`P`$ be a parameter system and $`D`$ an admissible datum over $`P`$. Write $`E=E_D`$, $`V_k=Y^{(D)}(k)`$, $`I_k=I_{X_\bullet}(k)`$, $`J_k=I_{Y,D}(k)`$, and $`\epsilon_k=\epsilon_{Y_{\bullet}}(k)`$. Write $`G(E;I,\epsilon)=G_\infty(E;\epsilon)\times G_f(E;I)`$ for the adelic group on an index set $`I`$ with archimedean signs $`\epsilon`$. Write $`\varrho`$ for the truncated half-count of the lifts of $`D`$, obtained by rounding half the count down and subtracting one with truncation at zero. For $`k\le 2\varrho+1`$, write $`\Gamma_k=\mathcal Y_k`$ for the chosen grading of $`V_k`$ with level parameter $`N_{\mathrm{lev}}`$ viewed in $`E`$, grade-zero definite index set $`I_k`$, and string length $`2\varrho+1-k`$.

Fix a family $`\xi=(\xi_k)_{k\in\mathbb N}`$ with $`\xi_k\in G_\infty(E;\epsilon_k)`$. Take $`i\in\mathbb N`$ with $`2i<2\varrho+1`$, finite index sets $`X`$ and $`q`$, and $`s\in\mathbb N`$. Let $`Y`$ be a grading of $`V_{2i+2}`$ with level parameter $`N_{\mathrm{lev}}`$, definite index set $`X`$, and string length $`s`$. Let $`R`$ be an element of $`\mathrm{arrow\,pairs}(I_{2i+2},q,\Gamma_{2i},\Gamma_{2i+1},Y)`$ and assume $`\mathrm{ev}_i=\mathrm{ev}_R`$ as linear maps, where $`\mathrm{ev}_i`$ is the finite evaluation for pair $`i`$ in the $`Y`$ sequence of $`D`$. Fix $`x\in G_\infty(E;\epsilon_{2i+2})`$.

There exists a complex-linear functional $`t`$ on $`\mathbb C^{I^{\mathrm{Weyl}}(I_{2(i+1)},\kappa)}`$, where $`\kappa`$ is the column multiplicity function of $`D`$, such that, for every tame character $`\vartheta\in \mathrm{Tame}(D)`$, every column $`\phi\in \mathcal C_D`$, and every family $`y=(y_k)_{k\in\mathbb N}`$ with $`y_k\in G_f(E;J_k)`$ and $`y_0\in K_{D,\mathrm{chosen}}`$, one has, for every $`g\in G(E;X,1)`$,

```math
F^{\mathrm{unf}}(\vartheta,\phi,\xi,y,2i+2,Y)\bigl(i_Y^{\mathrm{ad}}(g)(x,y_{2i+2})\bigr)
=F^{\mathrm{coeff}}(1,t)\bigl(\mathcal L_{i+1}\bigl(\mathrm{lift\,kernel}(\vartheta),\Upsilon^{\mathrm{ev}}(\vartheta,y)\bigr)(\phi)\bigr)\bigl(e_{\mathsf R}(g)\bigr).
```

Here $`1`$ denotes the all-positive sign function, $`\phi`$ is viewed in the ambient algebraic-form space when applying the chain, and $`F^{\mathrm{coeff}}(1,t)`$ sends a form $`F`$ of weight $`(\kappa,e)`$ to the function $`h\mapsto t(\overline{\rho}_{\kappa,e}(h_\infty^{-1})F(h_f))`$. The chain $`\mathcal L_{i+1}`$ of $`i+1`$ paired lifts uses the given kernels and the evaluated finite tensor datum of each pair, in order from pair $`0`$ through pair $`i`$.

## Proof

Fix $`D`$ and $`\xi`$ and use strong induction on $`i`$, with the conclusion quantified over the target grading, the arrow pair, the evaluation equality, and the archimedean endpoint. Put $`j=2i`$. For temporary parameters $`\vartheta,\phi,y`$, let $`P_k^B`$ denote the stage-$`k`$ unfolded function with grading $`B`$. Write $`F_\ell`$ for the form obtained from $`\phi`$ by the first $`\ell`$ pairs with the prescribed evaluated data. By the definition of the chain and the definition of the initial composites, $`F_0`$ is the underlying algebraic form of $`\phi`$. We first construct a functional $`t_j`$ on the Weyl coordinate space for $`I_j`$ such that, for all the temporary parameters with $`y_0\in K_{D,\mathrm{chosen}}`$ and all $`b\in G(E;I_j,1)`$,

```math
P_j^{\Gamma_j}\bigl(i_{\Gamma_j}^{\mathrm{ad}}(b)(\xi_j,y_j)\bigr)
=F^{\mathrm{coeff}}(1,t_j)(F_i)(b).
```

If $`i=0`$, put $`S=\mathrm{filling}(D)`$, let $`H`$ be the fit of this filling to the space and lattice at stage zero ([The filling data fit the space and lattice at stage zero](grh_filling_fits.md)), and put $`A=A_{\mathrm{WB}}`$ viewed as a linear map and $`W=W_{S,\mathrm{full}}(\mathrm{fr}_\infty(\xi_0))`$. Set $`t_0(v)=A(v)\cdot W`$, with the bilinear dot product. By the definition of the unfolded function and the definition of the [Bessel coordinates of a centrally translated column](../definitions/grh_column_coords.md), the stage-zero value is the Poincaré series over the rational Bessel subgroup $`B_{\Gamma_0}(E)`$ with coefficients $`\mathrm{coord}_D(\phi)_{(c,i)}=[A(\psi(r_c))]_i`$, where $`r_c`$ is the chosen class representative and $`\psi=\rho^{\mathrm{cen}}(u^{\mathrm{lat}}_D(0))\phi`$. These are the class evaluations of $`\psi`$ in Bessel coordinates used in the normal form. The seed in the series uses the filling's class cutoff and the full Bessel function in the coordinates of the fit ([Definition A.332](../definitions/grh_unfold_stage.md), [Archimedean cutoff attached to a double coset class](../definitions/grh_class_cutoff.md)). Its finite support test is matched with the cutoff of the normal form, in lattice coordinates, before the normal form is applied below.

We check the admissibility conditions in [Definition A.665](../definitions/grh_filling_is_admissible.md) for this $`S`$. Use the notation of that definition at $`S`$, with $`g=g_S=g_0g_1`$ the product of its two level primes. The level data are those of [Level data for a Hermitian form](../definitions/grh_level_2.md). In particular, $`K,K_0,K_c,\iota,\mathrm{red}`$ and $`K(g_S)`$ are its level and reduction data in the finite adelic filling group ([Unitary group over the finite adeles of the hyperbolic form with middle block in the lattice basis](../definitions/grh_filling_g_fin.md)), $`\mathcal C`$ is its class set, $`d_0,d_1`$ are its two energies, $`\tau`$ is its tail scale and $`\eta`$ its codimension factor. In the notation of the filling in Part II, its column level is $`K_c=K_D^{\mathrm{col}}(0)`$ on $`X_0`$, its idele $`p=\bar\pi_S`$ is the principal idele $`\pi_{\mathrm{idele}}`$ of the chosen level element of $`D`$, and it uses the chosen places of $`D`$. The distinguished index $`k_0`$ of its Bessel shape is the last column index of $`X_0`$ ([Definition A.311](../definitions/grh_row_index.md)). Put $`\mathcal R=\widehat{\mathcal O}_E`$. For $`h\in H_f`$, write $`M=h-I`$ and let $`D_p`$ be the diagonal matrix on $`X_0`$ with entry $`(p^\star)^{-1}`$ at $`k_0`$ and one elsewhere. By [Definitions A.644](../definitions/grh_lat_basis.md) and [A.650](../definitions/grh_incl_h_fin.md), the middle block of $`\iota(h)-I`$ is $`\left(\begin{smallmatrix}D_p^{-1}MD_p&0\\-p^{-1}e_{k_0}^{\mathsf T}MD_p&0\end{smallmatrix}\right)`$ and all other blocks vanish.

If this block is integral, its entries give $`e_{k_0}^{\mathsf T}M\in p\mathcal R^{X_0}`$ and $`M\in\mathrm{Mat}_{X_0}(\mathcal R)`$. In fact, the bottom row gives divisibility by $`p`$ off the diagonal and by $`pp^\star`$ at $`k_0`$, the top block gives divisibility by $`p^\star`$ in the off-diagonal entries of column $`k_0`$, and the other entries are unchanged. Since $`h^{-1}=h^\star`$, this puts $`h`$ in $`K_0`$. Conversely, if $`h\in K_0`$ has that row congruence, multiplying $`e_{k_0}^{\mathsf T}(h-I)`$ by $`h^{-1}`$ gives the same congruence for $`h^{-1}`$. Conjugate transpose gives $`Me_{k_0}\in p^\star\mathcal R^{X_0}`$. The filling valuation condition ([Definition A.612](../definitions/grh_filling_2.md)) makes $`p\mathcal R`$ and $`p^\star\mathcal R`$ coprime, so $`M_{k_0k_0}\in pp^\star\mathcal R`$. The displayed block and the corresponding block for $`h^{-1}`$ are then integral. Thus $`\iota(h)\in K`$ exactly when $`h\in K_0`$ satisfies the row congruence. At every chosen place the norms differ from $`N_S`$, so $`p`$ and $`p^\star`$ are units there and identity reduction is equivalent before and after inclusion by [Lemma A.632](grh_reduction_incl_h_fin_eq_one_iff.md). This gives $`K_c=\iota^{-1}(K(g_S))`$ by [Definition A.388](../definitions/grh_column_level.md), proving (1). For (2), the lattice Gram matrix $`J_{\mathrm{lat}}`$ is unimodular over $`\mathcal R`$: its hyperbolic blocks and identity block are unimodular, and the block on the distinguished column and $`z`$ has determinant $`-1`$, since it is $`\left(\begin{smallmatrix}0&-1\\-1&-N_S\end{smallmatrix}\right)`$ by [Definition A.650](../definitions/grh_incl_h_fin.md). At a chosen place $`w`$, lift the prescribed residue matrix to $`u_w\in\mathrm{GL}_r(\mathcal O_{E_w})`$ by lifting its entries. If $`J_w`$ is the component of $`J_{\mathrm{lat}}`$ at $`w`$, choose $`u_{w^\star}`$ so that its conjugate transpose at $`w`$ is $`J_wu_w^{-1}J_w^{-1}`$. This matrix is integral and invertible and gives the unitary equation at $`w`$. Its conjugate transpose gives the equation at $`w^\star`$, since $`J_{\mathrm{lat}}`$ is Hermitian. The chosen places are distinct and conjugate-apart, so these assignments are independent. Take the identity at all other places. This gives $`u\in K`$ reducing to the prescribed tuple.

Write $`b_S`$ for the filling scale, $`\beta=\log b_S`$, $`N=N_{\mathrm{lev}}`$, $`f=\#\mathrm{Inf}(E)`$ and $`d=\mathrm{rd}(E)`$. Use $`k=|I_0|`$, $`r=|J_0|`$ ([Lemma A.312](grh_card_row_index.md)), $`n=\varrho+1`$, $`m=2n`$ ([Lemma A.400](grh_m_eq_two_mul_varrho_add_two.md)) and $`T=r-k=m-1`$. Write $`x_D`$ for the first scale of $`D`$. For (3)–(5), put $`X=\log x_D`$, $`\beta=\log b_S`$ and $`Z=\log\beta`$. The admissible datum stores the logarithms $`L_X`$, $`L_B`$ of its first scale and its weight scale, and $`x_D=\exp(L_X)`$, $`b_D=\exp(L_B)`$ ([Definition A.373](../definitions/grh_data_2.md), [Definition A.356](../definitions/grh_data_a.md)). The filling has scale $`b_S=b_D`$ ([Filling data attached to admissible data](../definitions/grh_filling.md)). Hence $`X=L_X`$, $`\beta=L_B`$ and $`Z=\log L_B`$. The admissibility of $`D`$ gives

```math
10^{12}c(P)\le Z,\qquad 100Z\le X,\qquad 10^{12}X\le 10^6L_{X_1}\le\beta
```

([Definition A.373](../definitions/grh_data_2.md)). Here $`c(P)\ge N_0\ge18480>0`$, because every summand in its definition is nonnegative ([Definition A.373](../definitions/grh_data_2.md)). So $`Z>0`$, $`X>0`$, and $`12X<\beta`$.

*The different generator.* By the filling ([Filling data attached to admissible data](../definitions/grh_filling.md)) and the chosen grading ([Definition A.326](../definitions/grh_grading_y.md)), $`\varpi=\eta_{\mathrm{diff}}\,\delta_{E/K}\,\sqrt{-d_P}`$ in $`\mathcal O_E`$. Here $`\eta_{\mathrm{diff}}`$ is a unit with $`\bar\eta_{\mathrm{diff}}\eta_{\mathrm{diff}}=1`$, $`d_P`$ is the prime $`d`$ of $`P`$, and $`K=K(P)`$ ([The imaginary quadratic field attached to the parameters](../definitions/grh_parameters_k.md)). The factor $`\delta_{E/K}=\Phi_{N_1}'(\zeta)`$ is the relative different generator, where $`N_1=N_1(s_D)`$, $`\zeta`$ is the chosen primitive $`N_1`$th root of unity, and $`\Phi_{N_1}'`$ is the formal derivative ([The chosen primitive root of unity in the cyclotomic extension](../definitions/grh_parameters_zeta.md), [Cyclotomic derivative defining the relative different generator](../definitions/grh_rel_different_gen.md), the proof of Theorem 7.29 of the paper). Put

```math
M_{\mathrm{cyc}}=N_1(s_D)/N_0=3^{a_{s_D}}2^{s_D}
```

([Definition A.365](../definitions/grh_parameters_n1.md)). Since $`18480=2^4\cdot3\cdot5\cdot7\cdot11`$ divides $`N_0`$, every prime factor of $`M_{\mathrm{cyc}}`$ divides $`N_0`$. Write $`M=M_{\mathrm{cyc}}`$. Using the cyclotomic-polynomial notation under “Fixed parameters” in Chapter 2, for $`L\ge1`$ the $`L`$th cyclotomic polynomial is the monic polynomial $`\Phi_L(\mathsf T)=\prod_w(\mathsf T-w)`$, with $`w`$ running over the primitive $`L`$th roots of unity in $`\mathbb C`$. It has integer coefficients and degree $`\varphi(L)`$, and its roots are pairwise distinct, so each is simple.

We prove $`\Phi_{N_1}(\mathsf T)=\Phi_{N_0}(\mathsf T^M)`$ in $`\mathbb Z[\mathsf T]`$ in four steps.

(a) *Same zeros.* We show that a complex number $`z`$ satisfies $`\Phi_{N_0}(z^M)=0`$ exactly when $`z`$ has order $`MN_0=N_1`$. Suppose first that $`z`$ has order $`MN_0`$. Then $`z^M`$ has order $`MN_0/\gcd(M,MN_0)=N_0`$. Conversely, suppose $`z^M`$ has order $`N_0`$. Then $`z^{MN_0}=1`$, so the order $`t`$ of $`z`$ divides $`MN_0`$, and $`t/\gcd(t,M)=N_0`$. Fix a prime $`\ell`$ and write $`v_\ell`$ for the $`\ell`$-adic valuation.
- If $`\ell\nmid M`$, then $`v_\ell(t)=v_\ell(N_0)`$.
- If $`\ell\mid M`$, then $`\ell\mid N_0`$. So $`v_\ell(t)-\min(v_\ell(t),v_\ell(M))=v_\ell(N_0)\ge1`$. This forces $`v_\ell(t)>v_\ell(M)`$, hence $`v_\ell(t)=v_\ell(M)+v_\ell(N_0)`$.

Thus $`t=MN_0`$.

(b) *Monic of the same degree.* Both polynomials are monic. The leading term of $`\Phi_{N_0}(\mathsf T^M)`$ is $`(\mathsf T^M)^{\varphi(N_0)}`$, so its degree is $`M\varphi(N_0)`$. The degree of $`\Phi_{N_1}`$ is $`\varphi(MN_0)=M\varphi(N_0)`$, because every prime factor of $`M`$ divides $`N_0`$ and so $`\varphi(MN_0)=MN_0\prod_{\ell\mid N_0}(1-1/\ell)`$.

(c) *Simple zeros.* Let $`z`$ be a zero of $`\Phi_{N_0}(\mathsf T^M)`$. Then $`z^M`$ is a root of unity, so $`z\ne0`$. The derivative of the composition at $`z`$ is $`Mz^{M-1}\Phi_{N_0}'(z^M)`$. Here $`M\ne0`$ and $`z^{M-1}\ne0`$, and $`\Phi_{N_0}'(z^M)\ne0`$ because $`z^M`$ is a simple root of $`\Phi_{N_0}`$. So the derivative is nonzero and $`z`$ is a simple zero.

(d) *Conclusion.* Over $`\mathbb C`$ the monic polynomial $`\Phi_{N_0}(\mathsf T^M)`$ factors as $`\prod_z(\mathsf T-z)^{m_z}`$ over its distinct zeros $`z`$. By (a) these zeros are exactly the primitive $`N_1`$th roots of unity, and by (c) every multiplicity is $`m_z=1`$. Hence $`\Phi_{N_0}(\mathsf T^M)=\prod_z(\mathsf T-z)=\Phi_{N_1}(\mathsf T)`$, and the degrees agree as (b) requires. The identity holds in $`\mathbb C[\mathsf T]`$, and both sides lie in $`\mathbb Z[\mathsf T]`$, so it holds in $`\mathbb Z[\mathsf T]`$ and hence in $`\mathcal O_E[\mathsf T]`$.

*The archimedean size of the different generator.* Differentiating the identity in $`\mathcal O_E[\mathsf T]`$ gives $`\Phi_{N_1}'(\mathsf T)=M\mathsf T^{M-1}\Phi_{N_0}'(\mathsf T^M)`$, so $`\delta_{E/K}=M\zeta^{M-1}\Phi_{N_0}'(\zeta^M)`$. Fix an infinite place $`v`$. The embedding $`\Phi_v`$ is a ring homomorphism, and the polynomials have integer coefficients. Moreover $`|\Phi_v(\zeta)|=1`$, and $`w_v=\Phi_v(\zeta)^M`$ is a primitive $`N_0`$th root of unity, by (a). Hence

```math
|\Phi_v(\delta_{E/K})|=M\,|\Phi_{N_0}'(w_v)|.
```

We also have $`|\Phi_v(\eta_{\mathrm{diff}})|^2=\Phi_v(\eta_{\mathrm{diff}}\bar\eta_{\mathrm{diff}})=1`$ and $`|\Phi_v(\sqrt{-d_P})|=\sqrt{d_P}`$. For the first, complex conjugation on $`\mathbb C`$ corresponds to CM conjugation on $`E`$ under every embedding of the CM field $`E`$. Therefore

```math
\log|\Phi_v(\varpi)|=\log M+\tfrac12\log d_P+\log|\Phi_{N_0}'(w_v)|.
```

Both of the last two terms are bounded by summands of $`c(P)`$ ([Definition A.373](../definitions/grh_data_2.md)). Since $`d_P\ge2`$, $`0\le\frac12\log d_P\le 2d_P+6`$, and $`\bigl|\log|\Phi_{N_0}'(w_v)|\bigr|`$ is the summand at $`w=w_v`$ of the sum over primitive $`N_0`$th roots. All other summands are nonnegative, so

```math
\bigl|\log|\Phi_v(\varpi)|-\log M\bigr|\le c(P).
```

*The size of $`M`$.* By item 10 of the scale lemma ([Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum](grh_has_log_bound_scales.md)), the tower degree $`3^{\lfloor\log_3 s_D\rfloor+5}2^{s_D}`$ has upper exponent $`11\xi+(\log\beta_{\mathrm{lem}})/5`$ and lower exponent $`11\xi`$. That lemma writes $`\xi=\log x_D=X`$ and $`\beta_{\mathrm{lem}}=\log b_D=\beta`$, so $`\log\beta_{\mathrm{lem}}=Z`$. The tower degree equals $`M`$, because $`a_{s_D}=\lfloor\log_3 s_D\rfloor+5`$ for $`s_D\ge1`$, and $`s_D=22(e+1)\ge22`$ ([Definition A.373](../definitions/grh_data_2.md), [Definition A.364](../definitions/grh_tower_deg.md)). Thus

```math
e^{11X}\le M_{\mathrm{cyc}}\le e^{11X+Z/5},
\qquad 11X\le\log M_{\mathrm{cyc}}\le11X+Z/5.
```

*Conditions (3)–(5).* Combining the two bounds,

```math
11X-c(P)\le\log|\Phi_v(\varpi)|\le 11X+Z/5+c(P).
```

From $`X\ge100Z\ge10^{14}c(P)`$ we get $`c(P)\le X`$ and $`Z/5+c(P)\le X`$. Therefore $`10X\le\log|\Phi_v(\varpi)|\le12X<\beta`$, which gives (3): $`|\Phi_v(\varpi)|\le b_S`$.

For (4) and (5), recall from the admissibility definition that $`\kappa_v=\mathrm{Re}\bigl(g_S\Phi_v(\varpi)/(2\pi i)\bigr)`$ ([Definition A.665](../definitions/grh_filling_is_admissible.md)). The filling certifies $`\bar\varpi=-\varpi`$ ([Filling data attached to admissible data](../definitions/grh_filling.md)). Hence $`\overline{\Phi_v(\varpi)}=\Phi_v(\bar\varpi)=-\Phi_v(\varpi)`$, so $`\Phi_v(\varpi)`$ is purely imaginary, $`g_S\Phi_v(\varpi)/(2\pi i)`$ is real, and

```math
|\kappa_v|=\frac{g_S\,|\Phi_v(\varpi)|}{2\pi}.
```

The filling also certifies $`b_S^{10}\le g_i\le b_S^{11}`$ for both level primes ([Filling data attached to admissible data](../definitions/grh_filling.md)), so $`20\beta\le\log g_S\le22\beta`$. With $`0<\log(2\pi)<6`$ this gives

```math
0<20\beta+10X-6\le\log|\kappa_v|\le22\beta+12X<23\beta.
```

So $`1\le|\kappa_v|\le b_S^{23}`$, which is (4) and (5).

For (6), the level window ([Lemma A.307](grh_log_n_mem_window.md)) and the target bounds ([Bounds for the logarithmic level target](grh_log_level_target_mem_icc.md)) give $`\lambda_N\le\log N\le\lambda_N+\sqrt\beta`$ and $`m\beta\le\lambda_N\le29m\beta`$. Here $`N=N_{\mathrm{lev}}`$ is the level of the filling ([Filling data attached to admissible data](../definitions/grh_filling.md)), $`\beta=L_B`$ as in (3)–(5) below, and $`\beta\ge\log1000\ge1`$ by the filling size bound $`1000\le b_S`$. Since $`m\ge1`$, $`\sqrt\beta\le\beta\le m\beta`$, so $`\log N\le30m\beta=60n\beta`$, using $`m=2n`$. Hence $`N\le b_S^{60n}`$, which is (6).

For (12), let $`\pi_N\in\mathcal O_E`$ be the chosen level element, so $`\pi_N\overline{\pi_N}=N`$, and let $`\mathcal P_\pi`$ be the set of places where $`\pi_N`$ is a nonunit. By the identification of the filling idele $`p`$ with the principal idele of $`\pi_N`$, its $`w`$-component is the image of $`\pi_N`$ in $`E_w`$. For $`w\in\mathcal P_\pi`$, the filling valuation condition gives $`q(w)=N`$ and makes $`\pi_N`$ a unit at $`w^\star`$. Thus $`\overline{\pi_N}`$ is a unit at $`w`$, and $`\mathcal P_\pi`$ and its conjugate are disjoint. Both sets consist of places over $`N`$ because $`\pi_N\overline{\pi_N}=N`$. They contain $`f`$ places each. Since $`N`$ is prime and $`[E:\mathbb Q]=2f`$, the ring $`\mathcal O_E/N\mathcal O_E`$ has dimension $`2f`$ over $`\mathbb F_N`$. Factoring $`(N)`$ into prime ideals and applying the Chinese remainder theorem gives one summand for each $`w\mid N`$. Its filtration by powers of the maximal ideal has $`e(w\mid N)`$ successive quotients isomorphic to $`k_w`$. Thus $`\sum_{w\mid N}e(w\mid N)[k_w:\mathbb F_N]=2f`$, so the $`2f`$ distinct places already found exhaust the places above $`N`$ and each has ramification index and residue degree one. In particular, if $`\mathfrak m_w`$ denotes the maximal ideal of $`\mathcal O_{E_w}`$, then for every $`w\in\mathcal P_\pi`$,

```math
\pi_N\mathcal O_{E_w}=N\mathcal O_{E_w}=\mathfrak m_w.
```

Here the first equality uses that $`\overline{\pi_N}`$ is a local unit. At every $`w\notin\mathcal P_\pi`$, $`p_w\mathcal O_{E_w}=\mathcal O_{E_w}`$ ([Chosen algebraic integer whose product with its conjugate is the level](../definitions/grh_data_pi.md), The principal finite idele attached to $`\pi`$ [↗](../definitions/grh_pi_idele.md), [Definition A.97](../definitions/grh_fin_place.md), Finite places dividing the chosen algebraic integer $`\pi`$ [↗](../definitions/grh_pi_places.md), [Definition A.612](../definitions/grh_filling_2.md), The number of prime ideals dividing $`\pi`$ equals the number of infinite places [↗](grh_card_pi_places.md), [Lemma A.306](grh_data_n_prime.md), [Lemma A.36](grh_finrank_eq_two_mul_card_infinite_place.md)).

The lattice-block calculation now identifies $`K_0\cap\iota^{-1}(K)`$ with the simultaneous stabilizer of the tuple of distinguished nonzero basis vectors under the inverse-transpose actions of the reductions at $`w\in\mathcal P_\pi`$. Indeed, the row congruence modulo $`p\mathcal R`$ is equivalent to $`e_{k_0}^{\mathsf T}\mathrm{red}_w(h)=e_{k_0}^{\mathsf T}`$ at each such $`w`$, which is equivalent to $`\mathrm{red}_w(h)^{-\mathsf T}e_{k_0}=e_{k_0}`$. Each residue matrix in $`\mathrm{GL}_k(k_w)`$ lifts to an integral invertible matrix by lifting its entries, since its lifted determinant is a unit. The split-place insertion lemma, using $`\mathrm{atSplit}_w`$, gives an element of $`K_0`$ with that component modulo $`w`$ and identity reductions at the other places in $`\mathcal P_\pi`$. Multiplying these insertions makes simultaneous reduction onto $`\prod_{w\in\mathcal P_\pi}\mathrm{GL}_k(k_w)`$ surjective. Each inverse-transpose action is transitive on the $`N^k-1`$ nonzero vectors. Orbit–stabilizer gives the index below ([Definition A.143](../definitions/grh_reduce_at.md), [Definition A.145](../definitions/grh_reduce_family.md), [Homomorphism into the finite adelic unitary group at a split place](../definitions/grh_at_split.md), [Reduction of a split-place insertion along a family of finite places](grh_reduce_family_at_split.md)).

```math
[K_0:K_0\cap\iota^{-1}(K)]=(N^k-1)^f.
```

Since $`N\ge2`$ ([Lemma A.306](grh_data_n_prime.md)) and $`k\ge1`$, we have $`N^k-1\ge1`$ and $`0\le\log(N^k/(N^k-1))=-\log(1-N^{-k})\le N^{-k}/(1-N^{-k})\le2N^{-k}\le 2/N\le1\le\beta`$. Hence $`N^k/b_S\le N^k-1`$. Both sides are positive, so raising to the power $`f`$ gives $`(N^k/b_S)^f\le(N^k-1)^f=[K_0:K_0\cap\iota^{-1}(K)]`$. This proves (12). Write $`m_\ell`$ for the rank-$`\ell`$ mass over $`E`$. Write $`\mathsf U,\mathsf H,\mathsf B`$ for the unipotent, definite and full Bessel subgroups, and $`\bar U,\bar H,\bar B`$ for the images under $`\mathrm{red}`$ of their intersections with $`K`$, at the selected places over the two filling primes $`g_0,g_1`$.

Put $`K_1=K_0\cap\iota^{-1}(K)`$. Since $`\mathsf H=\iota(H_f)`$ and $`\iota^{-1}(K)\subseteq K_0`$ by the lattice calculation for (1), the homomorphism $`\mathrm{red}\circ\iota`$ on $`K_1`$ has image $`\bar H`$. Its kernel is $`K_c`$ by (1). The target of reduction is a finite product of groups over finite residue fields. Hence $`[K_1:K_c]=|\bar H|`$, and the preceding index calculation gives

```math
[K_0:K_c]=|\bar H|(N^k-1)^f.
```

Let $`\Gamma`$ be the image of the rational standard rank-$`k`$ unitary group in $`H_f`$. Consider the surjection

```math
\pi:\mathcal C=\Gamma\backslash H_f/K_c\longrightarrow \Gamma\backslash H_f/K_0
```

induced by $`K_c\le K_0`$ ([Definition A.665](../definitions/grh_filling_is_admissible.md), [Double coset space of the standard unitary lattice class set](../definitions/grh_filling_classes.md)). For a representative $`h\in H_f`$ of a full-level class, put $`A_h=h^{-1}\Gamma h\cap K_0`$. The map $`uK_c\mapsto\Gamma h uK_c`$ from the set $`K_0/K_c`$ of cosets onto the fiber of $`\pi`$ over $`\Gamma hK_0`$ identifies that fiber with $`A_h\backslash(K_0/K_c)`$. Indeed, every representative of the full-level class is $`\gamma h u`$ for some $`\gamma\in\Gamma`$ and $`u\in K_0`$. Two such cosets represented by $`hu`$ and $`hv`$ have the same image precisely when $`vK_c=a uK_c`$ for some $`a\in A_h`$: from $`hv=\gamma h u c`$ with $`c\in K_c`$ one gets $`a=h^{-1}\gamma h=v c^{-1}u^{-1}\in K_0`$, and the converse follows by reversing this calculation.

The stabilizer of $`uK_c`$ under this left action is $`A_h\cap uK_cu^{-1}`$. Conjugating by $`h`$ identifies it with $`\Gamma\cap (hu)K_c(hu)^{-1}`$, which is trivial ([Trivial rational stabilizers at the initial column level](grh_class_aut_column_level_eq_bot.md)). The action is therefore free. Since $`K_0/K_c`$ is finite and nonempty, each orbit has $`|A_h|`$ elements, $`A_h`$ is finite, and the fiber size is $`[K_0:K_c]/|A_h|`$.

Conjugation by $`h`$ also identifies $`A_h`$ with $`\Gamma\cap hK_0h^{-1}`$. Thus every term in the defining sum for $`m_k`$ is $`1/|A_h|>0`$. Under the finite-support convention, infinitely many full-level classes would give $`m_k=0`$ ([Definition A.173](../definitions/grh_mass_2.md)). This contradicts $`m_k>0`$ ([Lemma A.174](grh_mass_pos.md)). There are consequently finitely many full-level classes, and summing the fiber sizes gives

```math
|\mathcal C|
=[K_0:K_c]\sum_{\Gamma hK_0\in\Gamma\backslash H_f/K_0}\frac{1}{|A_h|}
=|\bar H|(N^k-1)^f m_k.
```

To compute $`\lvert\bar U\rvert`$, let $`\ell`$ be the block level of the Bessel unipotent subgroup. Its values are $`a`$ on $`e_a`$, $`\varrho`$ throughout the middle block, and $`2\varrho-a`$ on $`e_a^*`$ for $`0\le a<\varrho`$. For a commutative ring $`A`$, let $`\mathcal N_\ell(A)`$ be the group of matrices $`I+C`$ with $`C_{uv}=0`$ whenever $`\ell(u)\ge\ell(v)`$. In increasing level order the block sizes are $`\varrho`$ singleton blocks, one block of size $`k+1`$, then $`\varrho`$ singleton blocks. In the lattice basis, $`\mathsf U`$ is the intersection of $`\mathcal N_\ell(\mathbb A_{E,f})`$ with the unitary group of $`J_{\mathrm{lat}}`$. The change to that basis acts inside the middle block and fixes the outer blocks, so it preserves this matrix condition ([Block unitriangular subgroup of the split unitary group](../definitions/grh_bessel_u.md), [Split Gram matrix with a prescribed middle block](../definitions/grh_split_gram.md), [Definition A.650](../definitions/grh_incl_h_fin.md)).

Write $`W_i`$ for the set of chosen places over $`g_i`$ and $`k_w`$ for the residue field at $`w`$. Entrywise reduction sends $`\mathsf U\cap K`$ into $`\prod_{i=0}^1\prod_{w\in W_i}\mathcal N_\ell(k_w)`$. To prove surjectivity onto this product, fix a tuple from it and lift each factor by lifting its strictly upper-block entries to $`\mathcal O_{E_w}`$, keeping the diagonal blocks equal to the identity and the lower blocks zero. This gives $`u_w\in\mathcal N_\ell(\mathcal O_{E_w})`$. The inverse is integral and has the same block pattern, since $`u_w-I`$ is strictly upper block triangular and nilpotent. At the conjugate place choose $`u_{w^\star}`$ by the identity

```math
\overline{u_{w^\star}}^{\mathsf T}=J_wu_w^{-1}J_w^{-1},
```

where the bar transports entries from $`E_{w^\star}`$ to $`E_w`$ and $`J_w`$ is the local component of $`J_{\mathrm{lat}}`$. This gives an integral invertible matrix because $`J_w`$ is integral and unimodular, as proved in (2). Moreover $`J_w`$ is a product of the permutation swapping $`e_a`$ with $`e_a^*`$ and a matrix acting separately within each level block. Conjugation by the latter preserves the upper block-unitriangular pattern, and conjugation by the permutation reverses the levels, giving the lower block-unitriangular pattern. Transposition returns the upper pattern. Thus $`u_{w^\star}`$ also belongs to $`\mathcal N_\ell(\mathcal O_{E_{w^\star}})`$. The defining identity yields $`(u^*J_{\mathrm{lat}}u)_w=J_w`$, and its conjugate transpose yields the unitary equation at $`w^\star`$.

The chosen places are distinct and conjugate-apart, so these assignments are compatible. Set the remaining components equal to the identity. The resulting tuple is in $`\mathsf U\cap K`$ and reduces to the prescribed tuple. Consequently $`\bar U=\prod_{i=0}^1\prod_{w\in W_i}\mathcal N_\ell(k_w)`$ ([Definition A.612](../definitions/grh_filling_2.md), [Definition A.665](../definitions/grh_filling_is_admissible.md)).

Each residue matrix has two outer triangular parts with $`\binom{\varrho}{2}`$ free entries each, two rectangles adjoining the middle block with $`\varrho(k+1)`$ each, and one outer-to-outer rectangle with $`\varrho^2`$. These entries vary independently. Their number is

```math
2\binom{\varrho}{2}+2\varrho(k+1)+\varrho^2
=\varrho(2k+2\varrho+1)=\varrho(2k+T),
```

since $`T=m-1=2\varrho+1`$. There are $`f`$ chosen places over each $`g_i`$, each with residue field of order $`q(w)=g_i`$ ([Filling data attached to admissible data](../definitions/grh_filling.md)). Therefore

```math
\lvert\bar U\rvert
=\prod_{i=0}^1\prod_{w\in W_i}\lvert k_w\rvert^{\varrho(2k+T)}
=g_S^{f\varrho(2k+T)}.
```

Put $`\mathcal A_f=\mathbb A_f(E)`$ with the involution induced by CM conjugation. Let $`j_W\in E^\times`$ be the distinguished element of the Weil datum of $`E`$, so $`\overline{j_W}=-j_W`$. Set $`c_E=(1-j_W^{-1})/2`$, which belongs to $`\mathcal O_E`$ by the integrality condition in the datum. Since $`\overline{j_W^{-1}}=(\overline{j_W})^{-1}=-j_W^{-1}`$, we have

```math
c_E+\overline{c_E}=\frac{1-j_W^{-1}}{2}+\frac{1+j_W^{-1}}{2}=1.
```

Let $`\iota_f\colon E\hookrightarrow\mathcal A_f`$ be the diagonal embedding. It commutes with conjugation and carries $`\mathcal O_E`$ into $`\mathcal R=\widehat{\mathcal O}_E`$. Thus $`c_0=\iota_f(c_E)`$ belongs to $`\mathcal R`$ and satisfies $`c_0+\overline{c_0}=1_{\mathcal A_f}`$ ([Weil data on the cyclotomic field of the parameters](grh_gap_inst_weil_data_e.md), [Definition A.85](../definitions/grh_weil_data.md), [Definition A.98](../definitions/grh_af.md), [Definition A.123](../definitions/grh_std_rat_points.md), the characterization of integral finite adeles in [Lemma A.87](grh_mem_ud4.md), [Definition A.71](../definitions/grh_trace_one_2.md)).

The block calculation for (2) shows that the split lattice Gram matrix is a Hermitian unit over $`\mathcal A_f`$. The change to the standard basis fixes the Bessel frame vectors, so the filling Bessel subgroup $`\mathsf B`$ becomes the subgroup unitriangular on $`(e_1,\ldots,e_\varrho,z)`$ in that basis. There the split Gram matrix has middle block $`\mathrm{diag}(I_k,-N_S)`$ and is Hermitian and invertible. Since $`N_S=pp^\star\in\mathcal A_f^\times`$ and $`c_0`$ is an integral trace-one element of the commutative star ring $`\mathcal A_f`$, the Bessel factorization lemma applies in the standard basis. Transporting back to lattice coordinates sends the middle unitary factor to $`\mathsf H=\iota(H_f)`$ and gives

```math
\mathsf B=\mathsf U\mathsf H.
```

In particular each element of $`\mathsf B\cap K`$ factors as $`uh`$ with $`u\in\mathsf U`$ and $`h\in\mathsf H`$ ([Definition A.665](../definitions/grh_filling_is_admissible.md), [Definition A.58](../definitions/grh_bessel_frame.md), Bessel subgroup S equals $`U\cdot H`$ [↗](grh_mem_bessel_s.md), [Entrywise criterion for membership in the floor subgroup](grh_mem_floor_group.md), [Definition A.650](../definitions/grh_incl_h_fin.md)) (The factorization is from [Lemma A.157](grh_exists_bessel_u_mul_to_bessel_h.md) and the change of basis is from [Definition A.650](../definitions/grh_incl_h_fin.md).).

Apply level descent in the split lattice basis with middle Gram matrix given by [Definition A.650](../definitions/grh_incl_h_fin.md). The unipotent subgroup has the same block order after the change of basis, and the middle factor fixes every hyperbolic basis vector and $`z`$, as required. At modulus $`1`$, descent gives $`h\in K`$ whenever $`uh\in K`$, hence $`u\in K`$ too. This proves surjectivity of multiplication $`\bar U\times\bar H\to\bar B`$ ([Lemma A.91](grh_mem_unitary_level_of_bessel_u_mul.md)).

For injectivity, take $`u\in\mathsf U\cap K`$ and $`h\in\mathsf H\cap K`$ with equal reductions and put $`v=u^{-1}h`$. Both $`v`$ and $`v^{-1}`$ lie in $`K`$ and reduce to the identity at each chosen place because entrywise reduction on $`K`$ is a group homomorphism ([Definition A.630](../definitions/grh_filling_reduction.md)). Write $`v^*`$ for the conjugate transpose. The unitary equation $`v^*J_{\mathrm{lat}}v=J_{\mathrm{lat}}`$ gives

```math
v^*=J_{\mathrm{lat}}v^{-1}J_{\mathrm{lat}}^{-1}.
```

The unimodularity proved in (2) makes both $`J_{\mathrm{lat}}`$ and its inverse integral. Reducing the displayed identity at a chosen place therefore gives $`\mathrm{red}_w(v^*)=I`$. Thus for every entry $`r=(v-I)_{ab}\in\mathcal R`$, both $`\mathrm{red}_w(r)=0`$ and $`\mathrm{red}_w(r^\star)=0`$, the second equality coming from entry $`(b,a)`$ of $`v^*-I`$. By the filling divisibility criterion, $`r\in g_S\mathcal R`$ for each $`a,b`$. Equivalently, scaling each entry of $`v-I`$ by the inverse of the finite idele of $`g_S`$ gives an integral entry. The two conditions on $`v`$ and $`v^{-1}`$ and this entrywise congruence give the exact hypotheses for level descent ([Definition A.612](../definitions/grh_filling_2.md), [Definition A.671](../definitions/grh_g_idele.md), [Lemma A.673](grh_inv_g_idele_smul_mem_iff.md), [Lemma A.91](grh_mem_unitary_level_of_bessel_u_mul.md)).

Apply descent to the product $`u^{-1}h`$ at modulus $`g_S`$. Every entry of $`h-I`$ belongs to $`g_S\mathcal R`$, so the filling divisibility criterion gives $`\mathrm{red}_w(h)=I`$ at each chosen place. Hence $`\bar U\cap\bar H=\{1\}`$. If $`\bar u_1\bar h_1=\bar u_2\bar h_2`$, then $`\bar u_2^{-1}\bar u_1=\bar h_2\bar h_1^{-1}`$ belongs to that intersection, so both factors agree. Consequently $`|\bar B|=g_S^{f\varrho(2k+T)}|\bar H|`$.

Write $`\mathcal W=\sum_v\log w^{\mathrm{nom}}(v)`$ and let $`\mathcal I`$ and $`\Delta`$ be the Bessel coordinate set and degree. At each infinite place $`v`$, the two inverse coordinate matrices in the fit identify the local coordinate cardinality $`|I_v|`$ with the cardinality of the one-place Weyl index set for $`I_0`$ and $`\kappa_v`$ ([The filling data fit the space and lattice at stage zero](grh_filling_fits.md)). By the definition of the Weyl index, this set consists of the chosen standard tableaux on the $`k`$-element row set $`I_0`$ with height cutoff $`h<k`$ ([Families of chosen standard fillings over places with a common row type](../definitions/grh_weyl_index.md), [Finite Type of Tableaux in the Chosen Standard Set](../definitions/grh_std_tableau.md)).

The rank in the column formula is $`(r+1)\mathbin{\dot-}m=k`$, by $`r-k=m-1`$ above ([Definition A.353](../definitions/grh_data_k.md)). Set $`a_v=a`$ for $`v\in\mathrm{Tops}`$ and $`a_v=0`$ otherwise, where $`a`$ is the rounded parameter. The column formula gives $`\kappa_v(1)=a_v`$ and $`\kappa_v(h)=0`$ for all $`2\le h<k`$. The other positive-height branches can occur only at $`h\ge k`$. Here $`k\ge2`$ by the filling size bound, so height $`1`$ is within the cutoff. Height $`0`$ contributes only empty determinants. (the column multiplicities in [Definition A.383](../definitions/grh_data_stage.md), [Definition A.359](../definitions/grh_tops.md), [Number of columns of a given height at an infinite place](../definitions/grh_data_kappa.md), [Definition A.612](../definitions/grh_filling_2.md), [Tableau polynomial associated with a row map](../definitions/grh_tableau_poly.md))

Each height-one minor is a variable $`Y_{u,0}`$ for $`u\in I_0`$. Each tableau polynomial is thus a product of $`a_v`$ such variables. Conversely, every degree-$`a_v`$ monomial in the $`k`$ variables is obtained by assigning the $`a_v`$ column labels to the row labels with the multiplicities prescribed by that monomial. The chosen standard tableau set is standard by the standard tableau spanning result ([The chosen standard tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md)). Its polynomials therefore form a basis over $`\mathbb C`$ of the span of all these polynomials, the homogeneous degree-$`a_v`$ component. Counting the nonnegative $`k`$-tuples of exponents with sum $`a_v`$ gives

```math
|I_v|=\binom{k+a_v-1}{k-1}\le (k+a_v)^{k-1}\le (k+a)^k.
```

For $`a_v=0`$ this count is $`1`$, corresponding to the constant monomial ([The chosen standard tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md), [Standard tableau sets](../definitions/grh_is_std_tableau_set.md)). Since $`\mathcal I=\prod_v I_v`$ and $`(k-1)!\le k^k`$, it follows that

```math
|\mathcal I|((k-1)!)^f\le [k(k+a)]^{kf}.
```

The rank bound $`k\le e^{5X+3}`$ and the rounded-parameter bound $`a\le e^{\beta+X+1}`$ give

```math
\log(k(k+a))
\le 5X+3+\max(5X+3,\beta+X+1)+1
<5\beta/4.
```

For the strict inequality, use $`X\ge100`$ and $`\beta\ge10^{12}X`$ from the admissible scales. Thus $`|\mathcal I|((k-1)!)^f\le b_S^{5kf/4}`$. Since $`(k-1)!\ge1`$ and $`b_S>1`$, this implies $`|\mathcal I|\le b_S^{2kf}`$, which is condition (11) ([Bessel coordinate tuples at the infinite places](../definitions/grh_bessel_coord.md), [Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum](grh_has_log_bound_scales.md), [Definition A.373](../definitions/grh_data_2.md), [Filling data attached to admissible data](../definitions/grh_filling.md), [Definition A.665](../definitions/grh_filling_is_admissible.md)).

Put $`Q=\log\Delta+f\sum_{\ell=k-1}^{r-1}\log(\ell!)`$. At a place $`v`$ the degree numerator uses the differences $`l_v^{\mathrm{row}}(a_0)-l_v^{\mathrm{row}}(\ell)`$ with $`0\le a_0<\ell<r`$. These are the half-differences of the doubled row parameter in the degree formula. By strict decrease, all are positive integers. For $`k-1\le\ell<r`$, set $`j_\ell=\ell+2-k`$. Then $`1\le j_\ell\le m`$ since $`r=k+m-1`$. Write $`b_v`$ for $`b_1`$ or $`b_2`$ according to the place. The weight formula is $`w_j(v)=b_v+jh+h_2`$, with $`h=2h_2`$ and $`h_2=r^8`$. By rounding up, $`b_v\ge w^{\mathrm{nom}}(v)`$. For each $`0\le a_0\le k-2`$ the two branches of the row formula give

```math
\begin{aligned}
l_v^{\mathrm{row}}(a_0)-l_v^{\mathrm{row}}(\ell)
&=\lfloor k/2\rfloor-1-a_0+w_{j_\ell}(v)-h_2\\
&=b_v+j_\ell h+\lfloor k/2\rfloor-1-a_0\\
&\ge b_v+h-k\ge w^{\mathrm{nom}}(v),
\end{aligned}
```

since $`h\ge r\ge k`$. This gives $`k-1`$ such factors in each of the $`m`$ rows indexed by $`k-1\le\ell<r`$. For $`a_0\le k-2`$ the difference is at most $`w_{j_\ell}(v)`$ because $`\lfloor k/2\rfloor-1-a_0\le h_2`$. For $`a_0\ge k-1`$ the difference equals $`w_{j_\ell}(v)-w_{a_0+2-k}(v)\le w_{j_\ell}(v)`$. Rows with $`\ell<k-1`$ have differences $`\ell-a_0`$, so their degree factors are $`1`$ after division by $`\ell!`$ ([The filling data fit the space and lattice at stage zero](grh_filling_fits.md), [Strict decrease of the row parameter at every infinite place](grh_varsigma_strict_anti.md), [Row parameter at an infinite place](../definitions/grh_row_parameter.md), [Definition A.360](../definitions/grh_data_w.md), [Nominal weight of an infinite place](../definitions/grh_nominal_weight.md)).

Rounding the nominal weight up to a multiple of $`N_1(s_D)`$ increases it by at most $`N_1(s_D)`$. The parameter constant satisfies $`\log N_0\le c(P)`$. From $`N_1(s_D)=N_0M_{\mathrm{cyc}}`$ and the stated tower bound just applied, $`\log N_1(s_D)\le c(P)+11X+Z/5\le12X`$, using $`c(P)\le10^{-12}Z`$ and $`X\ge100Z`$. Since $`j_\ell\le m\le2e^{X/2}`$ and $`r\le3e^{5X}`$, we have

```math
w_{j_\ell}(v)-w^{\mathrm{nom}}(v)
\le N_1(s_D)+(2m+1)r^8
\le e^{12X}+5\cdot3^8e^{(81/2)X}\le e^{42X}=x_D^{42}.
```

The last inequality uses $`X\ge100`$ ([Definition A.360](../definitions/grh_data_w.md), [Definition A.373](../definitions/grh_data_2.md), [Definition A.365](../definitions/grh_parameters_n1.md), [Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum](grh_has_log_bound_scales.md)).

The nominal-weight lower exponent $`\beta-L_{X_1}`$ and the admissible scale inequalities give $`\beta-L_{X_1}\ge43X`$, so the upper bound for each difference is at most $`w^{\mathrm{nom}}(v)(1+x_D^{-1})`$. There are at most $`r`$ factors per row and $`\log(1+x_D^{-1})\le x_D^{-1}`$. Canceling the factorial denominators in $`Q`$ gives the bounds below ([Logarithmic bounds for nominal weights and lift weights](grh_has_log_bound_weights.md), [Definition A.373](../definitions/grh_data_2.md)).

```math
m(k-1)\mathcal W\le Q\le mr(\mathcal W+f/x_D).
```

For the mass comparison fix $`k\le\ell<r`$, set $`q=\ell+1`$, and write $`\mathcal R=\widehat{\mathcal O}_E`$ and $`L_q=\mathcal R^q`$. The filling size gives $`k\ge1000(2\varrho+2)`$, hence $`\ell\ge4\varrho+12`$. Put $`L_f=11\log x_D+(\log\beta)/5+c_P`$. Since $`X\ge100`$, the lower bound $`\varrho\ge e^{X/2-4}`$ and $`\log\beta\le X/100`$ give

```math
\varrho\log 2\ge \tfrac12 e^{X/2-4}\ge 10e^{X/100}\ge10\beta.
```

The upper logarithmic exponent $`8+L_f`$ for $`8f`$ is smaller than the lower exponent $`10\beta`$ for $`2^\varrho`$, by $`c_P\le10^{-12}\log\beta`$, $`100\log\beta\le\log x_D`$ and $`10^{12}\log x_D\le\beta`$. Thus $`8f\le2^\varrho`$ ([Definition A.612](../definitions/grh_filling_2.md), [Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum](grh_has_log_bound_scales.md), [Lemma A.345](grh_nat_le_of_has_log_bound.md), [Logarithmic bounds for the number of hyperbolic planes](grh_has_log_bound_good_idempotent.md), [Definition A.373](../definitions/grh_data_2.md)).

Write $`G_s`$ for the finite adelic unitary group (as defined under “Conventions and unitary groups” in [Definition A.122](../definitions/grh_std_emb_fin.md)) of the standard rank-$`s`$ definite space, $`K_s`$ for its full integral subgroup, and $`\Lambda_s`$ for the rational unitary group embedded in $`G_s`$. In ranks $`\ell`$ and $`q`$, the standard space is definite and its full integral subgroup is a level ([Lemma A.174](grh_mass_pos.md)). The finite-type theorem makes the full-level class sets and their stabilizers finite (part 6 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), [Finiteness conditions for a double-coset space](../definitions/grh_has_finite_type.md)). Let $`e_q`$ be the last basis vector. For a representative $`h`$ of a class $`\Lambda_q hK_q`$, put

```math
S_h=\{v\in E^q:v^*v=1,\ h^{-1}v\in L_q\}.
```

The entries of $`h`$ are integral at all but finitely many finite places. At each rational prime below an exceptional place, a sufficiently high power of that prime clears the denominators at all exceptional places above it. Take $`M\in\mathbb Z_{>0}`$ to be the product of these powers, with $`M=1`$ if there are no exceptional places. Then $`Mh`$ has integral finite adelic entries. For every $`v\in S_h`$, the identity $`Mv=(Mh)(h^{-1}v)`$ gives $`Mv\in L_q\cap E^q=\mathcal O_E^q`$, where the last equality is the criterion that an element of $`E`$ is integral exactly when its valuation is nonnegative at every finite place ([Definition A.98](../definitions/grh_af.md), [Definition A.105](../definitions/grh_loc_int_2.md), the characterization of integral finite adeles in [Lemma A.87](grh_mem_ud4.md)).

For every complex embedding $`\sigma`$ of $`E`$, CM conjugation becomes complex conjugation, so

```math
\sum_{a=1}^{q}|\sigma((Mv)_a)|^2=M^2\sigma(v^*v)=M^2.
```

Under the Minkowski embedding, using one complex embedding from each conjugate pair, $`\mathcal O_E`$ maps to a lattice. Indeed, an integral basis of $`\mathcal O_E`$ is a $`\mathbb Q`$-basis of $`E`$, and the archimedean decomposition of $`E\otimes_{\mathbb Q}\mathbb R`$ makes its image a real basis of the product of the complex coordinates. The image of $`\mathcal O_E^q`$ is the corresponding product lattice. Its intersection with the product of the closed balls of radius $`M`$ is finite. Multiplication by $`M`$ is injective, so $`S_h`$ is finite. (the integral-basis argument in the proof of [Lemma A.21](grh_class_number_le.md), [Definition A.96](../definitions/grh_cm_type_2.md))

Write $`\Lambda_h=\Lambda_q\cap hK_qh^{-1}`$. Since $`K_q`$ preserves $`L_q`$, $`\Lambda_h`$ acts on $`S_h`$. The weighted orbit–stabilizer identity for these finite sets is

```math
\frac{|S_h|}{|\Lambda_h|}
=\sum_{[v]\in\Lambda_h\backslash S_h}
\frac{1}{|(\Lambda_h)_v|},
```

where $`(\Lambda_h)_v`$ is the stabilizer of $`v`$. Under the diagonal action of $`\Lambda_q`$ on marked pairs $`(hK_q,v)`$, the orbits over $`\Lambda_q hK_q`$ correspond to $`\Lambda_h\backslash S_h`$ and their stabilizers are $`(\Lambda_h)_v`$. Summing over the finite unmarked class set gives the sum of reciprocal stabilizer orders over marked classes.

Rational Witt extension takes the marked vector to $`e_q`$. Apply it over $`E`$ to the two norm-one columns with Gram matrix $`(1)`$ and left inverses given by their adjoints. The CM involution on $`E`$ is nontrivial. After applying the rational unitary element to the marked pair, retain the notation $`h`$ for its representative, and put $`v_0=h^{-1}e_q\in L_q`$. Then $`v_0^*v_0=1`$ ([Witt’s theorem for Hermitian frames with equal Gram matrices](grh_witt_2.md)).

We construct an element of $`K_q`$ taking $`e_q`$ to $`v_0`$. Here $`E=E(P,s_D)`$, so the cyclotomic Weil datum of $`D`$ supplies a primitive $`5040`$th root of unity in $`E`$. In particular, $`E`$ contains all third and fourth roots of unity. These roots are integral units, and CM conjugation takes each to its inverse. At a finite place of odd residue characteristic the four fourth roots have distinct reductions, since $`T^4-1`$ splits over the local integer ring and its reduction is separable. At a place of residue characteristic two the three third roots have distinct reductions by the same argument for $`T^3-1`$ ([Definition A.351](../definitions/grh_data_e.md), [Definition A.367](../definitions/grh_parameters_e.md), [Weil data on the cyclotomic field of the parameters](grh_gap_inst_weil_data_e.md), [Definition A.85](../definitions/grh_weil_data.md)).

For each conjugation orbit of finite places, choose one of these roots $`\lambda`$ of order dividing four or three according to the common residue characteristic of that orbit. At each place $`w`$ in the orbit, at most one candidate reduction satisfies

```math
1-(v_0^*e_q)_w\,\lambda\equiv 0 \pmod{\mathfrak m_w},
```

where $`\mathfrak m_w`$ is the maximal ideal of $`\mathcal O_{E_w}`$ and $`\lambda`$ is reduced at $`w`$. If $`(v_0^*e_q)_w`$ reduces to zero, there is no excluded candidate at $`w`$. An orbit has at most two places and has at least three candidates, so choose a root avoiding all excluded candidates. Use the same chosen root, embedded locally, at every place of the orbit. The resulting tuple $`\lambda_f`$ belongs to $`\mathcal R^\times`$ and satisfies $`\bar\lambda_f\lambda_f=1`$, because conjugation acts across an orbit and each chosen root has norm one. Moreover $`\delta=1-v_0^*(\lambda_f e_q)`$ belongs to $`\mathcal R^\times`$, since each of its local components is a unit. (the finite-place conjugation in the proof of [Lemma A.86](grh_coe_star_ud4.md), [Definition A.120](../definitions/grh_space_2.md), the characterization of integral finite adeles in [Lemma A.87](grh_mem_ud4.md), [Lemma A.86](grh_coe_star_ud4.md))

Set $`a=\lambda_f e_q`$, $`w_0=v_0-a`$, and $`Q_0=I_q-\delta^{-1}w_0w_0^*`$. Then $`w_0^*a=-\delta`$ and $`w_0^*w_0=\delta+\bar\delta`$, since $`v_0^*v_0=a^*a=1`$. Thus $`Q_0a=v_0`$, and

```math
Q_0^*Q_0=Q_0Q_0^*
=I_q+\left(-\delta^{-1}-\bar\delta^{-1}
+\frac{\delta+\bar\delta}{\delta\bar\delta}\right)w_0w_0^*
=I_q.
```

Both $`Q_0`$ and its inverse $`Q_0^*`$ have entries in $`\mathcal R`$. The integral unitary matrix $`u=Q_0\mathrm{diag}(I_\ell,\lambda_f)`$ therefore belongs to $`K_q`$ and satisfies $`ue_q=v_0`$.

Consequently $`hu`$ fixes $`e_q`$. A unitary matrix fixing $`e_q`$ also fixes its last row, since its inverse fixes $`e_q`$ and is its adjoint. Hence $`hu=\mathrm{diag}(h',1)`$ with $`h'\in G_\ell`$. If two such representatives are equivalent as marked pairs, the rational element fixes $`e_q`$ because it preserves the marking. The right integral element also fixes $`e_q`$ because both representatives and the rational element fix it. Conversely, any left and right equivalence in rank $`\ell`$ embeds as an equivalence of the marked representatives. The two fixers are the block embeddings of $`\Lambda_\ell`$ and $`K_\ell`$. Thus the marked classes are exactly $`\Lambda_\ell\backslash G_\ell/K_\ell`$ with stabilizer $`\Lambda_\ell\cap h'K_\ell(h')^{-1}`$. The marked sum is $`m_\ell`$ and the unmarked class sum is $`m_q`$ ([Definition A.173](../definitions/grh_mass_2.md)).

Use the standard finite character $`\psi_f`$ of $`\mathbb A_f(E)`$, so $`\psi_f(x)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ with $`x-a\in\mathcal R`$ ([The standard additive character of the finite adeles](../definitions/grh_psi_f.md)). It is an additive character, trivial on the open subgroup $`\mathcal R`$, hence locally constant and continuous. Conjugation on $`\mathbb A_f(E)`$ permutes the finite places together with their local integer rings (the finite-place conjugation in the proof of [Lemma A.86](grh_coe_star_ud4.md)), so it is a continuous ring automorphism with $`\overline{\mathcal R}=\mathcal R`$. We use two properties of $`\psi_f`$.

(P1) $`\psi_f(\bar x)=\psi_f(x)`$ for every $`x`$. Indeed, if $`a\in E`$ and $`x-a\in\mathcal R`$, then $`\bar x-\bar a\in\mathcal R`$, and $`\mathrm{Tr}_{E/\mathbb Q}(\bar a)=\mathrm{Tr}_{E/\mathbb Q}(a)`$ because conjugation is a field automorphism of $`E`$.

(P2) If $`\bar x=-x`$, then $`\psi_f(x)=1`$. By (P1), $`\psi_f(x)=\psi_f(\bar x)=\psi_f(-x)=\psi_f(x)^{-1}`$, so $`\psi_f(x)=\pm1`$. The element $`x/2`$ also satisfies $`\overline{x/2}=-x/2`$, so $`\psi_f(x/2)=\pm1`$ and $`\psi_f(x)=\psi_f(x/2)^2=1`$. Consequently $`\psi_f(u)=\psi_f\bigl((u+\bar u)/2\bigr)`$ for every $`u\in\mathbb A_f(E)`$, since $`(u-\bar u)/2`$ is anti-self-conjugate.

Put $`\mathcal R^\perp=\{c\in\mathbb A_f(E):\psi_f(cr)=1\text{ for every }r\in\mathcal R\}`$. It is closed, being an intersection of closed sets, and it is an $`\mathcal R`$-submodule because $`\mathcal R\mathcal R=\mathcal R`$. It contains $`\mathcal R`$ since $`\psi_f`$ is trivial on $`\mathcal R`$, and it is conjugation-stable by (P1) and $`\overline{\mathcal R}=\mathcal R`$. It lies in $`D^{-1}\mathcal R`$ with $`D=|\mathrm{disc}(E)|`$. Indeed, for $`c\in\mathcal R^\perp`$ choose $`a\in E`$ with $`c-a\in\mathcal R`$. Then $`a\in\mathcal R^\perp`$, and for $`b\in\mathcal O_E`$ the element $`ab`$ lies in $`E`$, so $`\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(ab))=\psi_f(ab)=1`$ and $`\mathrm{Tr}_{E/\mathbb Q}(ab)\in\mathbb Z`$. Write $`a=\sum_jc_jb_j`$ with $`c_j\in\mathbb Q`$ in a $`\mathbb Z`$-basis $`(b_j)`$ of $`\mathcal O_E`$, which is also a $`\mathbb Q`$-basis of $`E`$ (the integral-basis argument in the proof of [Lemma A.21](grh_class_number_le.md)). The vector $`(c_j)`$ solves a linear system with integer right-hand side $`(\mathrm{Tr}(ab_i))_i`$ and integer matrix $`(\mathrm{Tr}(b_ib_j))_{i,j}`$, whose determinant is $`\mathrm{disc}(E)\ne0`$ ([Definition A.93](../definitions/grh_volud4.md)). Cramer's rule gives $`Dc_j\in\mathbb Z`$, so $`a\in D^{-1}\mathcal O_E`$ and $`c\in D^{-1}\mathcal R`$.

The set $`\mathbb A^+=\{z\in\mathbb A_f(E):\bar z=z\}`$ is a closed subgroup, hence a locally compact abelian group. Its subgroup

```math
\mathcal D_f=\mathbb A^+\cap\mathcal R^\perp=\{z\in\mathbb A^+:\psi_f(za)=1\text{ for every }a\in\mathcal R\}
```

contains the open subgroup $`\mathbb A^+\cap\mathcal R`$ and is a closed subset of the compact set $`\mathbb A^+\cap D^{-1}\mathcal R`$, so it is compact and open. Let $`dz`$ be the Haar measure on $`\mathbb A^+`$ giving $`\mathcal D_f`$ mass one. In each finite adelic coordinate give $`\mathcal R`$ volume $`V_E=(2/d)^f=2^f/\sqrt{|\mathrm{disc}(E)|}`$ and use the product measure $`dw`$ on $`L_q`$ ([Lemma A.37](grh_abs_discr_eq_root_discr_pow.md), [Lemma A.95](grh_volud4_eq.md)). Define

```math
H_\ell(z)=\int_{L_q}\psi_f\bigl(z(w^*w-1)/2\bigr)\,dw,\qquad
Z_\ell=V_E^{-q}\int_{\mathbb A^+} H_\ell(z)\,dz.
```

The integrand is jointly continuous in $`(z,w)`$ and $`L_q`$ is compact of finite measure, so $`H_\ell`$ is continuous and bounded by $`V_E^q`$.

**Integrated Gauss-sum estimate.** For every $`\mu\in\mathbb N`$ with $`q\ge2(\mu+1)`$,

```math
\int_{\mathbb A^+}|H_\ell(z)|\,dz\le V_E^q\,\zeta_{\mathcal R}(\mu)\qquad\text{in }[0,\infty],
```

where $`\zeta_{\mathcal R}(\mu)=\sum_I[\mathcal R:I]^{-\mu}`$ over the ideals $`I`$ of $`\mathcal R`$ of finite index ([Ideal zeta sum of a subring](../definitions/grh_ideal_zeta.md)).

(a) Factorization. The standard space has identity Gram matrix ([Definition A.121](../definitions/grh_std_space_2.md)), so $`w^*w=\sum_{i=1}^q\bar w_iw_i`$. Since $`\psi_f`$ is additive and $`dw`$ is the product measure, Fubini's theorem for bounded continuous functions on the compact set $`L_q=\mathcal R^q`$ gives $`H_\ell(z)=\psi_f(-z/2)\,G(z)^q`$ with

```math
G(z)=\int_{\mathcal R}\psi_f(z\bar xx/2)\,dx.
```

Hence $`|H_\ell(z)|=|G(z)|^q`$.

(b) Squaring. By Fubini, $`|G(z)|^2=\iint_{\mathcal R^2}\psi_f\bigl(z(\bar xx-\bar yy)/2\bigr)\,dx\,dy`$. For fixed $`y`$, substitute $`x=y+t`$, which preserves the Haar measure of $`\mathcal R`$. Equivalently, the map $`(t,y)\mapsto(y+t,y)`$ is a measure-preserving homeomorphism of $`\mathcal R^2`$. Then $`\bar xx-\bar yy=\bar tt+\bar ty+\bar yt`$. Put $`u=z\bar ty`$. Since $`\bar z=z`$, we have $`\bar u=zt\bar y`$ and $`z(\bar ty+\bar yt)/2=(u+\bar u)/2`$, so (P2) gives $`\psi_f\bigl(z(\bar ty+\bar yt)/2\bigr)=\psi_f(z\bar t y)`$. Interchanging the integrals, which is again Fubini's theorem for a bounded continuous integrand on the compact set $`\mathcal R^2`$ of finite measure, we get

```math
|G(z)|^2=\int_{\mathcal R}\psi_f(z\bar tt/2)\Bigl(\int_{\mathcal R}\psi_f(z\bar ty)\,dy\Bigr)dt.
```

The map $`y\mapsto\psi_f(z\bar ty)`$ is a continuous character of the compact group $`\mathcal R`$. If it takes a value $`\lambda\ne1`$ at some $`y_0`$, translation by $`y_0`$ shows that its integral equals $`\lambda`$ times itself and hence vanishes. Otherwise the integral is $`V_E`$. Thus, with $`T_z=\{t\in\mathcal R:z\bar t\in\mathcal R^\perp\}`$,

```math
|G(z)|^2=V_E\int_{T_z}\psi_f(z\bar tt/2)\,dt,\qquad |G(z)|^2\le V_E\mathrm{vol}(T_z).
```

(c) Index. Because $`\mathcal R^\perp`$ is conjugation-stable and $`\overline{z\bar t}=zt`$, we have $`T_z=\{t\in\mathcal R:zt\in\mathcal R^\perp\}`$. This is a closed ideal of $`\mathcal R`$, since $`\mathcal R^\perp`$ is a closed $`\mathcal R`$-submodule. If $`N(z)=[\mathcal R:T_z]`$ is finite, $`\mathcal R`$ is a disjoint union of $`N(z)`$ translates of $`T_z`$ of equal volume, so $`\mathrm{vol}(T_z)=V_E/N(z)`$. If the index is infinite, then for every $`n`$ there are $`n`$ disjoint translates of $`T_z`$ in $`\mathcal R`$, so $`\mathrm{vol}(T_z)\le V_E/n`$ for all $`n`$ and $`\mathrm{vol}(T_z)=0`$. With the convention $`N(z)^{-1}=0`$ in that case, (a)–(c) give, since $`N(z)\ge1`$ and $`q/2\ge\mu+1`$,

```math
|H_\ell(z)|\le V_E^q\,N(z)^{-q/2}\le V_E^q\,N(z)^{-(\mu+1)}.
```

(d) Fibers. For an ideal $`I`$ of finite index put $`\mathcal D_I=\{z\in\mathbb A^+:\psi_f(zr)=1\text{ for every }r\in I\}`$, a closed subgroup. By (c) and since $`I`$ is an ideal, $`T_z\supseteq I`$ holds exactly when $`\psi_f(ztr)=1`$ for all $`t\in I`$ and $`r\in\mathcal R`$, that is, exactly when $`z\in\mathcal D_I`$. An ideal of index $`n`$ contains $`n\mathcal R`$, by Lagrange's theorem applied to $`1+I`$ in $`\mathcal R/I`$. The ring $`\mathcal R/n\mathcal R=\prod_w\mathcal O_{E_w}/n\mathcal O_{E_w}`$ is finite, because $`n`$ is a unit at all but finitely many finite places and each residue ring $`\mathcal O_{E_w}/n\mathcal O_{E_w}`$ is finite. Hence there are finitely many ideals of each finite index and countably many in all, and only finitely many ideals contain a given $`I`$. Therefore $`\{z:T_z=I\}=\mathcal D_I\setminus\bigcup_{J\supsetneq I}\mathcal D_J`$ is a Borel set, the sets for different $`I`$ are disjoint, and their union is $`\{z:N(z)<\infty\}`$. The map $`z\mapsto\bigl(r+I\mapsto\psi_f(zr)\bigr)`$ is a homomorphism from $`\mathcal D_I`$ to the character group of the finite abelian group $`\mathcal R/I`$, which has order $`[\mathcal R:I]`$. Its kernel is $`\mathcal D_f`$. Thus $`\mathcal D_I`$ is a union of at most $`[\mathcal R:I]`$ cosets of $`\mathcal D_f`$, each of mass one, so $`\mathrm{vol}\{z:T_z=I\}\le\mathrm{vol}(\mathcal D_I)\le[\mathcal R:I]`$.

The function $`|H_\ell|`$ is continuous and nonnegative, and $`\{z:N(z)=\infty\}`$ is the complement of a countable union of Borel sets. By countable additivity of the integral of a nonnegative measurable function, we may integrate the bound in (c) over these countably many disjoint sets. The bound vanishes where $`N(z)=\infty`$, so

```math
\int_{\mathbb A^+}|H_\ell(z)|\,dz\le V_E^q\sum_I[\mathcal R:I]^{-(\mu+1)}\mathrm{vol}\{z:T_z=I\}\le V_E^q\sum_I[\mathcal R:I]^{-\mu}=V_E^q\,\zeta_{\mathcal R}(\mu).
```

This proves the estimate. Its only hypotheses are the ones fixed above: $`L_q=\mathcal R^q`$ with the standard Hermitian form, the phase $`\psi_f(z(w^*w-1)/2)`$, coordinate volume $`V_E`$ for $`\mathcal R`$ and mass one for $`\mathcal D_f`$.

Set $`\mu=2\varrho+5`$ and $`\epsilon=2^{-\varrho-1}`$. Since $`[E:\mathbb Q]=2f\le2^\varrho`$, the ideal-zeta power bound with $`(u,v,n)=(\varrho+1,\varrho,1)`$ gives $`\zeta_{\mathcal R}(\mu)\le1+\epsilon\le2`$. Here $`q=\ell+1\ge4\varrho+13\ge2(\mu+1)=4\varrho+12`$, so the integrated Gauss-sum estimate applies and gives

```math
\int_{\mathbb A^+}|H_\ell(z)|\,dz\le V_E^q\zeta_{\mathcal R}(\mu)\le (1+\epsilon)V_E^q.
```

In particular $`H_\ell`$ is absolutely integrable and $`Z_\ell`$ is defined ([Lemma A.36](grh_finrank_eq_two_mul_card_infinite_place.md), [Power bound for the ideal zeta sum of the integral finite adeles](grh_ideal_zeta_int_adeles_pow_le.md)).

**Siegel's formula for representing one number by a Hermitian form.** We use Weil's formula for one vector (Theorem 5) (Note: A. Weil, [*Sur la formule de Siegel dans la théorie des groupes classiques*](https://doi.org/10.1007/BF02391774), *Acta Math.* 113 (1965), pp. 76–77.), in the normalization of [Siegel's formula for representing one number by a sum of norms](grh_class_sum_norm_eq.md).

Let $`E`$ be a CM field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$, and with a Weil datum. Let $`\kappa`$ be a finite index set with $`n=|\kappa|\ge3`$. Let $`G_f=G_f(E,\kappa)`$ be the finite adelic unitary group (as defined under “Conventions and unitary groups” in [Definition A.122](../definitions/grh_std_emb_fin.md)) of the standard space $`I_\bullet(E,\kappa)`$, which has identity Gram matrix ([Definition A.121](../definitions/grh_std_space_2.md)), and let $`\Lambda\le G_f`$ be the image of its rational unitary group. Let $`K\le G_f`$ be a level. Let $`\Phi_0\colon\mathbb A_f(E)^\kappa\to\mathbb R_{\ge0}`$ be locally constant and compactly supported, with $`\Phi_0(kx)=\Phi_0(x)`$ for $`k\in K`$. Let $`\alpha\in E`$ satisfy $`\bar\alpha=\alpha`$ and $`\mathrm{Re}\Phi_v(\alpha)>0`$ for every infinite place $`v`$. For $`h\in G_f`$ put $`\sigma_h=\sum_{x\in E^\kappa,\ x^*x=\alpha}\Phi_0(h^{-1}x)`$. Then each $`\sigma_h`$ is a convergent sum of nonnegative terms, and

```math
\sum_{c\in\Lambda\backslash G_f/K}\frac{\sigma_{h_c}}{|\Lambda\cap h_cKh_c^{-1}|}
=\Bigl(\sum_{c\in\Lambda\backslash G_f/K}\frac{1}{|\Lambda\cap h_cKh_c^{-1}|}\Bigr)\,|\mathrm{disc}(E)|^{1/4}\prod_{v\mid\infty}\frac{\pi^n\bigl(\mathrm{Re}\Phi_v(\alpha)\bigr)^{n-1}}{(n-1)!}
\int_{\mathbb A^+}F(z)\,dz,\qquad F(z)=\int_{\mathbb A_f(E)^\kappa}\psi_f\bigl(z(x^*x-\alpha)/2\bigr)\Phi_0(x)\,dx.
```

Here $`h_c`$ is a chosen representative of $`c`$, and the two class sums are the stabilizer-weighted class sums of [Stabilizer-weighted sum over double cosets](../definitions/grh_class_sum.md). The product runs over the infinite places of $`E`$, and $`\psi_f`$ is the standard finite character. The measures are as follows. $`dx`$ is the product over $`\kappa`$ of the Haar measure on $`\mathbb A_f(E)`$ that gives $`\mathcal R=\widehat{\mathcal O}_E`$ volume $`2^{r_2}/\sqrt{|\mathrm{disc}(E)|}`$, the constant of [Definition A.93](../definitions/grh_volud4.md), where $`r_2`$ is the number of complex places. $`dz`$ is the Haar measure on the self-conjugate finite adeles $`\mathbb A^+`$ that gives $`\{z\in\mathbb A^+:\psi_f(zx)=1\text{ for all }x\in\mathcal R\}`$ mass one. The right side is an iterated integral, and this is how the formal statement is phrased. For each $`z\in\mathbb A^+`$ the inner integral $`F(z)`$ is taken first. It converges absolutely, because its integrand has modulus $`\Phi_0(x)`$, and $`\Phi_0`$ is bounded and compactly supported. The outer integral is the integral over $`\mathbb A^+`$ of the resulting function $`F`$. In the formal statement it is a Bochner integral, which by convention is $`0`$ when $`F`$ is not integrable. We apply the formula only after proving that $`F`$ is integrable. Then the outer integral is an absolutely convergent Lebesgue integral, equal to the Bochner value. The formula asserts nothing about integrability of $`(z,x)\mapsto\psi_f(z(x^*x-\alpha)/2)\Phi_0(x)`$ on the product $`\mathbb A^+\times\mathbb A_f(E)^\kappa`$, and we do not use any.

We apply it with $`\kappa`$ of size $`q=\ell+1`$, $`K=K_q`$, $`\Phi_0=\mathbf1_{L_q}`$ and $`\alpha=1`$. The hypotheses hold. First, $`q\ge4\varrho+13\ge3`$. The field $`E=E(P,s_D)`$ carries the CM type and Weil datum of $`D`$ ([Definition A.96](../definitions/grh_cm_type_2.md), [Definition A.85](../definitions/grh_weil_data.md)). Next, $`K_q`$ is a level ([Lemma A.174](grh_mass_pos.md)); it is open because $`\mathcal R`$ is open in the restricted product and the integral general linear subgroup is open ([Definition A.98](../definitions/grh_af.md), [Definition A.46](../definitions/grh_int_gl_2.md), [Openness of the general linear subgroup over an open subring](grh_is_open_int_gl.md)). The indicator $`\mathbf1_{L_q}`$ is locally constant and compactly supported, because $`L_q=\mathcal R^q`$ is compact and open, hence also closed. It is $`K_q`$-invariant because $`k\in K_q`$ and $`k^{-1}`$ have entries in $`\mathcal R`$, so $`kL_q=L_q`$. Finally $`\bar1=1`$ and $`\mathrm{Re}\Phi_v(1)=1>0`$, since each $`\Phi_v`$ is a ring homomorphism.

Now we match the quantities. Since $`\Phi_0=\mathbf1_{L_q}`$ and $`\alpha=1`$, the inner integral is $`\int_{L_q}\psi_f(z(w^*w-1)/2)\,dw=H_\ell(z)`$. The measure $`dx`$ gives $`\mathcal R`$ volume $`2^{r_2}/\sqrt{|\mathrm{disc}(E)|}`$ in each coordinate. Here $`r_2=f`$, since $`E`$ is CM, hence totally complex, with $`f`$ infinite places, so this volume is $`V_E`$ and $`dx`$ is our $`dw`$. The normalizing set for $`dz`$ is $`\mathcal D_f`$, so $`dz`$ is our measure. Therefore the inner integral is $`F(z)=H_\ell(z)`$ for every $`z\in\mathbb A^+`$, and the outer integral is $`\int_{\mathbb A^+}H_\ell\,dz=V_E^qZ_\ell`$. The integrated Gauss-sum estimate shows that $`H_\ell`$ is absolutely integrable on $`\mathbb A^+`$, so $`F=H_\ell`$ is integrable and the outer integral is an absolutely convergent Lebesgue integral. Absolute convergence is claimed only for this outer integral. The integrand $`\psi_f(z(w^*w-1)/2)`$ has modulus $`1`$ on $`\mathbb A^+\times L_q`$. Moreover $`\mathbb A^+`$ is not compact. It contains the diagonally embedded finite adeles of $`\mathbb Q`$, which are self-conjugate and form a closed noncompact subgroup. For instance, the elements $`p^{-n}`$ for a fixed prime $`p`$ leave every compact set. So the compact open subgroup $`\mathcal D_f`$ has infinitely many disjoint cosets in $`\mathbb A^+`$, each of mass one. Hence $`\mathbb A^+`$ has infinite Haar measure, and the integrand is not integrable on the product. So the order of integration, first in $`w`$ and then in $`z`$, is part of the statement and must be kept. With $`\alpha=1`$, the product over the $`f`$ infinite places is $`(\pi^q/\ell!)^f`$. The class sum of $`1`$ for $`(\Lambda_q,K_q)`$ is $`m_q`$, by the definition of the mass ([Definition A.173](../definitions/grh_mass_2.md)). On the left, $`\sigma_{h_c}=|S_{h_c}|`$ and the denominator is $`|\Lambda_{h_c}|`$, so the left side is $`\sum_c|S_{h_c}|/|\Lambda_{h_c}|`$. By the weighted orbit–stabilizer identity and the marked-class identification above, this is $`m_\ell`$. Hence

```math
\begin{aligned}
m_\ell
&=m_q|\mathrm{disc}(E)|^{1/4}
 \left(\frac{\pi^q}{\ell!}\right)^f V_E^q Z_\ell
 =m_q Z_\ell/A_\ell,\\
A_\ell&=\left(\frac{d^{\ell+1/2}\ell!}{(2\pi)^q}\right)^f.
\end{aligned}
```

The last equality uses $`|\mathrm{disc}(E)|=d^{2f}`$ and $`q=\ell+1`$, since $`d^{f/2}(\pi^q/\ell!)^f(2/d)^{fq}=A_\ell^{-1}`$. The masses and $`A_\ell`$ are positive, so $`Z_\ell>0`$ ([Lemma A.37](grh_abs_discr_eq_root_discr_pow.md), [Lemma A.95](grh_volud4_eq.md), [Lemma A.174](grh_mass_pos.md), [Lemma A.14](grh_root_discr_pos.md)).

For $`w\in L_q`$, write $`a=w^*w-1`$. Use the integral trace-one element $`c_0`$ constructed above. For $`z\in\mathcal D_f`$, $`\psi_f(za/2)=\psi_f(zc_0a)=1`$. For the first equality, $`x=zc_0a-za/2=za(c_0-1/2)`$ satisfies $`\bar x=za(\overline{c_0}-1/2)=za(1/2-c_0)=-x`$, because $`z`$ and $`a`$ are self-conjugate and $`c_0+\overline{c_0}=1`$; hence $`\psi_f(x)=1`$ by (P2). The second uses $`c_0a\in\mathcal R`$ and the triviality of $`\psi_f(z\,\cdot)`$ on $`\mathcal R`$ for $`z\in\mathcal D_f`$. Hence the integrand of $`H_\ell`$ is $`1`$ on $`L_q`$ and $`H_\ell=V_E^q`$ on $`\mathcal D_f`$, so $`\int_{\mathcal D_f}H_\ell\,dz=V_E^q`$. The integrated Gauss-sum estimate therefore gives $`\int_{\mathbb A^+\setminus\mathcal D_f}|H_\ell(z)|\,dz\le\epsilon V_E^q`$, and, since $`H_\ell`$ is integrable and $`\mathcal D_f`$ has mass one, $`Z_\ell-1=V_E^{-q}\int_{\mathbb A^+\setminus\mathcal D_f}H_\ell(z)\,dz`$, so $`|Z_\ell-1|\le\epsilon\le1/2`$. The derivative of the real logarithm on $`[1/2,3/2]`$ is at most $`2`$, so

```math
|\log(m_q/m_\ell)-\log A_\ell|=|\log Z_\ell|\le2\epsilon\le2^{1-\varrho}.
```

([Definition A.85](../definitions/grh_weil_data.md))

**Standing bounds for (7)–(10) and (13).** Put $`K_\beta=fk\beta`$, $`G=\log g_S`$, $`R_d=\log d`$ with $`d=\mathrm{rd}(E)`$, $`p=\log(2\pi)\in(1,2)`$ and $`u_b=b_S^{-9}`$. Every estimate below uses only the following bounds.
- (B1) *Scales.* $`\beta\ge10^{12}X`$ and $`X\ge100Z\ge10^{14}c(P)\ge10^{14}`$, as shown in (3)–(5). Hence $`X\ge100`$, $`\beta\ge10^{12}X\ge10^{14}`$ and $`\sqrt\beta\ge10^7`$.
- (B2) *Level primes.* $`20\beta\le G\le22\beta`$, since $`b_S^{10}\le g_i\le b_S^{11}`$ ([Filling data attached to admissible data](../definitions/grh_filling.md)).
- (B3) *Root discriminant (the root discriminant as defined in [Lemma A.14](grh_root_discr_pos.md)).* $`0\le R_d\le\beta/1000`$. The lower bound holds because $`|\mathrm{disc}(E)|\ge1`$. The upper bound follows from the filling size bound $`(200fk\,d)^{1000}\le b_S`$ ([Filling data attached to admissible data](../definitions/grh_filling.md)).
- (B4) *Nominal weights.* $`0\le\mathcal W\le f(\beta+1)\le2f\beta`$. Indeed, by item 1 of the weight lemma ([Logarithmic bounds for nominal weights and lift weights](grh_has_log_bound_weights.md)), each $`\log w^{\mathrm{nom}}(v)`$ lies in $`[\beta-L_{X_1},\beta+1]`$. Moreover $`\beta-L_{X_1}\ge0`$, because $`\beta\ge10^6L_{X_1}`$ and $`L_{X_1}\ge10^6X>0`$ ([Definition A.373](../definitions/grh_data_2.md)).
- (B5) *Ranks.* $`m=2n=T+1`$, $`T\le m`$, $`\varrho<m/2`$ and $`n\ge10^5`$. Also $`k\ge1000m^9`$ and $`n^7\le k`$, so $`m\le k`$ and $`r=k+T\le2k`$ ([Filling data attached to admissible data](../definitions/grh_filling.md)).
- (B6) *Lifts.* $`m\le2e^{X/2}`$ and $`x_D=e^X`$ ([Definition A.373](../definitions/grh_data_2.md)).
- (B7) *Level.* $`\log N=m\mathcal W/f+T(G+R_d-p)-\tfrac{15}{2}\beta+\delta`$ with $`0\le\delta\le\sqrt\beta`$. This is the window $`\lambda_N\le\log N\le\lambda_N+\sqrt\beta`$ with the formula for $`\lambda_N`$, where $`m-1=T`$ and $`\log(g_Sd/(2\pi))=G+R_d-p`$ ([Definition A.304](../definitions/grh_log_level_target.md), [Lemma A.307](grh_log_n_mem_window.md)). Moreover $`\log N\ge\lambda_N\ge m\beta`$ ([Bounds for the logarithmic level target](grh_log_level_target_mem_icc.md)).
- (B8) *Degrees.* $`m(k-1)\mathcal W\le Q\le mr(\mathcal W+f/x_D)`$, proved above.
- (B9) *Coordinates.* $`L_I=\log\bigl(|\mathcal I|((k-1)!)^f\bigr)`$ satisfies $`0\le L_I\le\tfrac54K_\beta`$, proved for (11).

From these we get the following auxiliary inequalities.
- (D1) $`fm^2\beta=K_\beta m^2/k\le K_\beta/(1000m^7)\le10^{-5}K_\beta`$, by (B5).
- (D2) $`mrf/x_D\le4fke^{-X/2}\le10^{-6}K_\beta`$, by (B5), (B6) and (B1).
- (D3) $`fk\sqrt\beta=K_\beta/\sqrt\beta\le10^{-3}K_\beta`$, by (B1).
- (D4) $`m(T+n^7)\le m^2+2n^8\le10^{-6}k`$. Here $`m^2\le k/(1000m^7)`$, and $`2n^8=2n^9/n\le 2k/(1000\cdot2^9n)`$ since $`k\ge1000(2n)^9`$.
- (D5) $`2\le10^{-6}K_\beta`$, since $`K_\beta=fk\beta\ge\beta\ge10^{14}`$ by (B1).
- (D6) $`0\le B_{\mathrm{wt}}\le12fm^2\beta`$, where $`B_{\mathrm{wt}}=fT\bigl(\varrho(G+R_d-p)+R_d/2-p\bigr)`$.

For (D6), the lower bound holds because $`\varrho\ge1`$ and $`G\ge20\beta>2p`$, so $`\varrho(G+R_d-p)+R_d/2-p\ge G-2p>0`$. For the upper bound, (B2), (B3) and (B5) give

```math
B_{\mathrm{wt}}\le fT\bigl(\varrho(G+R_d)+R_d/2\bigr)\le fm\Bigl(\tfrac m2\cdot22.001\,\beta+0.0005\,\beta\Bigr)\le12fm^2\beta.
```

Together with $`0\le m\mathcal W\le2fm\beta`$ from (B4), this gives $`|B_{\mathrm{wt}}-m\mathcal W|\le12fm^2\beta\le1.2\cdot10^{-4}K_\beta`$ by (D1).

**The mass error.** Put $`\mathcal M=\sum_{\ell=k}^{r-1}\log A_\ell`$. Telescoping the mass comparison gives $`\log(m_r/m_k)=\sum_{\ell=k}^{r-1}\log(m_{\ell+1}/m_\ell)=\mathcal M-\sum_{\ell=k}^{r-1}\log Z_\ell`$, because $`m_\ell=m_{\ell+1}Z_\ell/A_\ell`$ by the mass comparison with $`q=\ell+1`$, hence $`\log(m_{\ell+1}/m_\ell)=\log A_\ell-\log Z_\ell`$. Each $`|\log Z_\ell|\le2^{1-\varrho}`$, and there are $`T\le r`$ terms. Also $`0\le f\log(N^k/(N^k-1))\le2f/N`$, as shown for (12). Put $`e=\log(m_r/m_k)-\mathcal M+f\log(N^k/(N^k-1))`$, defined directly from the mass ratio. By the telescoping identity, $`e=f\log(N^k/(N^k-1))-\sum_{\ell=k}^{r-1}\log Z_\ell`$. We use this identity for $`e`$ in the energy ratio, conditions (8) and (9), and the evaluation $`\log\mathcal Q=e+\cdots`$ in (13). The estimates below bound the contribution of the $`Z_\ell`$ terms in absolute value. It follows that

```math
|e|\le\frac{2r}{2^\varrho}+\frac{2f}{N}.
```

We bound both terms.
- For the first term, $`\log(2r)\le5X+\log6\le5X+2`$ because $`r\le3e^{5X}`$ ([Definition A.373](../definitions/grh_data_2.md)), and $`\varrho\log2\ge10\beta`$ as shown above. So $`\log(2r/2^\varrho)\le5X+2-10\beta\le-9\beta-2`$, using $`\beta\ge5X+4`$.
- For the second term, $`\log f\le L_f`$ by item 11 of the scale lemma. By (B7) and (B6), $`\log N\ge m\beta\ge101\beta`$, since $`m\ge e^{X/2}\ge101`$. So $`\log(2f/N)\le L_f+1-101\beta\le-9\beta-2`$, because $`L_f=11X+Z/5+c(P)\le12X\le\beta`$.

Hence $`|e|\le2e^{-9\beta-2}\le u_b/2`$. Since $`0<u_b\le1`$, we have $`\log(1+u_b)\ge u_b/(1+u_b)\ge u_b/2`$, and therefore

```math
|e|\le\log(1+u_b)\le1.
```

([Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum](grh_has_log_bound_scales.md), [Definition A.373](../definitions/grh_data_2.md))

**Condition (7).** All factors are positive: $`\Delta>0`$, $`\Theta>0`$, $`N>0`$, and $`|\kappa_v|\ge1`$ by (4). So (7) says that the logarithm $`\Lambda_7`$ of $`\Delta`$ times the band product is at most $`0`$. We compute $`\Lambda_7`$ in four steps.

*The definite volumes.* By the definitions of $`u_j`$ and $`\Theta`$ ([Definition A.665](../definitions/grh_filling_is_admissible.md)), and since $`\sum_{i=k}^{r-1}(i+1)=Tk+T(T+1)/2`$,

```math
f\log\Theta=f\sum_{i=k}^{r-1}\log i!-fT\log2-f\tfrac{T(T+1)}2\log\pi.
```

*The degree.* Each local degree has denominator $`\prod_{a=0}^{r-1}a!`$, because $`|I_{\mathrm{Bessel}}|=r`$. So $`\log\Delta=Q-f\sum_{\ell=k-1}^{r-1}\log\ell!`$ by the definition of $`Q`$, and therefore

```math
\log\Delta+f\log\Theta=Q-f\log((k-1)!)-fT\log2-f\tfrac{T(T+1)}2\log\pi\le Q.
```

*The frame scalars.* By (4)–(5), $`\log|\kappa_v|=G+\log|\Phi_v(\varpi)|-p`$, and $`\sum_v\log|\Phi_v(\varpi)|=fR_d`$ from the norm of the different, $`\prod_v|\Phi_v(\varpi)|=d^f`$ ([Definition A.612](../definitions/grh_filling_2.md), [Absolute field norm as a product of squared complex moduli](grh_abs_norm_eq_prod_norm_sq.md), [Lemma A.37](grh_abs_discr_eq_root_discr_pow.md)). Hence

```math
\sum_v\bigl(T\log|\kappa_v|-G-\log N\bigr)=fA_0,\qquad A_0=T(G+R_d-p)-G-\log N.
```

By (B7), $`A_0=\tfrac{15}2\beta-G-m\mathcal W/f-\delta`$.

*Assembly.* Since $`n^7\le k`$, the natural-number exponent $`k-n^7`$ is the real difference. So

```math
\Lambda_7=\log\Delta+f\log\Theta+7kf\beta+(k-n^7)fA_0.
```

Now use $`Q\le mr\mathcal W+mrf/x_D`$ from (B8), together with $`-(k-n^7)m\mathcal W\le0`$ and $`-(k-n^7)f\delta\le0`$. This gives

```math
\Lambda_7\le m(r-k+n^7)\mathcal W+\frac{mrf}{x_D}+7K_\beta+(k-n^7)f\Bigl(\tfrac{15}2\beta-G\Bigr).
```

We bound the terms on the right one at a time.
- $`r-k=T`$, so the first term is $`m(T+n^7)\mathcal W\le10^{-6}k\cdot2f\beta=2\cdot10^{-6}K_\beta`$, by (D4) and (B4).
- The second term is at most $`10^{-6}K_\beta`$ by (D2).
- $`\tfrac{15}2\beta-G\le-12.5\beta`$ by (B2), and $`k-n^7\ge(1-10^{-6})k`$ by (D4). So the last term is at most $`-12.5(1-10^{-6})K_\beta`$.

Hence $`\Lambda_7\le\bigl(3\cdot10^{-6}+7-12.5(1-10^{-6})\bigr)K_\beta<0`$, which is (7).

**The energy ratio.** The energies are positive: $`D=|\mathcal C||\mathcal I|>0`$, $`\Delta>0`$, $`m_r>0`$ and $`|\bar B|\ge1`$. By the class count and the reduced Bessel order,

```math
\log(d_0/d_1)=f\log(N^k-1)-f\varrho(2k+T)G+\log|\mathcal I|-\log\Delta-\log(m_r/m_k).
```

We use three substitutions.
- $`\log|\mathcal I|=L_I-f\log((k-1)!)`$ and $`\log\Delta=Q-f\sum_{\ell=k-1}^{r-1}\log\ell!`$.
- $`f\log(N^k-1)-\log(m_r/m_k)=fk\log N-\mathcal M-e`$.
- $`\mathcal M=f\bigl[(Tk+T^2/2)R_d-(Tk+T(T+1)/2)p\bigr]+f\sum_{\ell=k}^{r-1}\log\ell!`$, from the formula for $`A_\ell`$ and $`\sum_{\ell=k}^{r-1}(\ell+\tfrac12)=Tk+T^2/2`$.

The factorials cancel. Next substitute (B7) for $`fk\log N`$. Using $`T=2\varrho+1`$, the $`G`$, $`R_d`$ and $`p`$ terms combine to

```math
fkG-fT\bigl(\varrho G+\tfrac T2R_d-\tfrac{T+1}2p\bigr)=fkG-B_{\mathrm{wt}}.
```

Therefore

```math
\log(d_0/d_1)=fkG-\tfrac{15}{2}K_\beta+L_I+fk\delta+(km\mathcal W-Q)-B_{\mathrm{wt}}-e.
```

By (B8), $`T\le m`$ and $`r=k+T`$,

```math
-m^2\mathcal W-\frac{mrf}{x_D}\le km\mathcal W-Q\le m\mathcal W.
```

**Condition (8).** It says $`\log(d_0/d_1)\ge44\log\tau=11K_\beta`$. We use the following lower bounds.
- $`fkG\ge20K_\beta`$, by (B2).
- $`L_I\ge0`$ and $`fk\delta\ge0`$.
- $`km\mathcal W-Q\ge-2fm^2\beta-10^{-6}K_\beta`$, by (B4) and (D2).
- $`-B_{\mathrm{wt}}\ge-12fm^2\beta`$, by (D6).
- $`-e\ge-1`$.

With (D1) and (D5), this gives

```math
\log(d_0/d_1)\ge12.5K_\beta-14fm^2\beta-10^{-6}K_\beta-1\ge(12.5-10^{-3})K_\beta\ge11K_\beta.
```

**Condition (9).** We have $`\log\eta=kf(\beta-G)+\log2+2\log\tau=\tfrac32K_\beta-fkG+\log2`$. So (9), which is $`18\log\tau+\log\eta+\log d_0\le\log d_1`$, is equivalent to

```math
L_I+fk\delta+(km\mathcal W-Q)-B_{\mathrm{wt}}-e+\log2\le\tfrac32K_\beta.
```

We use the following upper bounds for the left side.
- $`L_I\le\tfrac54K_\beta`$, by (B9).
- $`fk\delta\le fk\sqrt\beta\le10^{-3}K_\beta`$, by (D3).
- $`km\mathcal W-Q\le m\mathcal W\le2fm\beta\le2\cdot10^{-5}K_\beta`$, by (B4) and (D1).
- $`-B_{\mathrm{wt}}\le0`$, by (D6).
- $`-e+\log2\le2\le10^{-6}K_\beta`$, by (D5).

The left side is therefore at most $`(1.25+0.002)K_\beta\le1.5K_\beta`$, which is (9).

**Condition (10).** $`\log\eta=\tfrac32K_\beta+\log2-fkG\le(1.5-20)K_\beta+\log2<0`$ by (B2), so $`\eta\le1`$.

**Condition (13).** Every quantity in the packet constant $`A`$ and on the right side of (13) is positive. In particular $`F>0`$, since $`N>0`$ and $`|\kappa_v|\ge1`$. Let $`\mathcal Q`$ be the ratio of $`A`$ to the right side of (13) without the factor $`1+u_b`$. We show $`\mathcal Q=e^{e}`$.

*Inputs.* We use the definitions of $`A`$, $`c_*`$, $`F`$, $`\nu`$, $`C_{\mathrm{op}}`$ and $`V_E`$ ([Definition A.665](../definitions/grh_filling_is_admissible.md), [The packet constant of a filling datum](../definitions/grh_packet_const.md)), with the following facts.
- $`D=|\mathcal C||\mathcal I|`$.
- $`|\bar B|=g_S^{f\varrho(2k+T)}|\bar H|`$ and $`|\mathcal C|=|\bar H|(N^k-1)^fm_k`$, proved above.
- $`\nu F=(g_S^{2d'+\varrho}/N^k)^fV_E^{-d'}|D_E|^{\varrho/4}`$, where $`d'=\sum_{a=0}^{\varrho-1}(2a+k+1)=\varrho(k+\varrho)`$ is the integer called $`d`$ in that definition.

*Simplification.* Substituting, the ratio becomes

```math
\mathcal Q=\frac{m_r}{m_k}\Bigl(\frac{N^k}{N^k-1}\Bigr)^f\,2^{-f}\Bigl(\frac{u_r}{u_k}\Bigr)^f\,|D_E|^{1/4-\varrho/2}\,V_E^{\,k+n+2d'}.
```

The power of $`g_S`$ is $`2f\varrho(2k+T)-2f(2d'+\varrho)=0`$, and the powers of $`N`$ combine as shown.

*Evaluation.* Insert $`\log(u_r/u_k)=T\log2+(Tk+T(T+1)/2)\log\pi-\sum_{i=k}^{r-1}\log i!`$, $`\log|D_E|=2fR_d`$, $`\log V_E=f(\log2-R_d)`$, and the formula for $`\mathcal M`$. Then

```math
\log\mathcal Q=e+fR_d\Bigl(Tk+\tfrac{T^2}2+\tfrac12-\varrho-k-n-2d'\Bigr)+f\log2\Bigl(-Tk-\tfrac{T(T+1)}2+T-1+k+n+2d'\Bigr).
```

With $`T=2\varrho+1`$, $`n=\varrho+1`$ and $`d'=\varrho(k+\varrho)`$, both brackets vanish. Thus $`\mathcal Q=e^{e}\le1+u_b`$, which is (13).

The fit supplies the local Bessel types, standard indexing, type-kernel identity, finite-point factorization and centrality ([The filling data fit the space and lattice at stage zero](grh_filling_fits.md), [Definition A.152](../definitions/grh_type_kernel.md)). With this fit and admissibility established, apply the normal form of the Bessel Poincaré series of a column with $`\psi`$, the unipotent element $`1`$, definite group point $`b`$, and point $`(\xi_0,y_0)`$.

The result [Normal form of the Bessel Poincaré series of a column](grh_gap_poincare_bessel_normal_form.md) concerns the following Poincaré series.

*Setting of the normal form.* Let $`S`$ be a filling datum over a CM field $`E`$ with shape $`\mathfrak s=(\varrho,X_0,k_0)`$. It has Bessel index set $`I_{\mathrm{Bessel}}`$, lattice basis matrix $`B^{\mathrm{lat}}`$, classes $`\mathcal C_S`$ with chosen representatives $`r_c`$, Bessel coordinate set $`I_S`$ and full Bessel function $`W_{S,\mathrm{full}}`$. Its chosen places $`W_0\sqcup W_1`$ lie above its two level primes. Let $`V=(J,x_V)`$ be a Hermitian space with a chosen adelic point ([Definition A.120](../definitions/grh_space_2.md)), with grading $`Y`$ of parameters $`(N_S,X_0,2\varrho+1)`$, and let $`V`$ fit $`S`$ with types $`(l,c)`$, grading $`Y`$, sign frame $`p`$ and twist $`\eta`$. Write $`\Gamma_V`$ for the image of the rational unitary group in the frame of $`V`$, and $`G_f`$ for the finite adelic unitary group (as defined under “Conventions and unitary groups” in [Definition A.122](../definitions/grh_std_emb_fin.md)) of the identity form on the basis of $`V`$. The objects entering the series are the following.
- The archimedean frame coordinates of $`g_\infty`$ are $`y=\mathrm{fr}_\infty(g_\infty)`$, where $`y_v=d_v^{-1}x_{V,v}\,g_v\,p^{-1}`$ at each infinite place $`v`$ and $`d_v`$ is the diagonal matrix of normalized basis scales of $`S`$.
- The finite adelic inclusion in lattice coordinates is $`\iota^{\mathrm{lat}}(h)=(B^{\mathrm{lat}})^{-1}\mathrm{diag}(I_\varrho,h,1,I_\varrho)B^{\mathrm{lat}}`$ ([Definition A.650](../definitions/grh_incl_h_fin.md)), and $`h_c=\iota^{\mathrm{lat}}(r_c)`$.
- The finite frame change is $`\mathrm{fr}_f(k)=\iota^{\mathrm{lat}}(\eta)^{-1}(B^{\mathrm{lat}})^{-1}x_{V,f}\,k\,x_{V,f}^{-1}B^{\mathrm{lat}}\iota^{\mathrm{lat}}(\eta)`$.
- $`K^{\mathrm{std}}_S\le G_f`$ is the group of integral elements whose reduction at every chosen place of $`S`$ is the identity.

For $`a=(c,i)\in\mathcal C_S\times I_S`$ and $`g=(g_\infty,g_f)`$ the cut Bessel function is

```math
W^{\mathrm{cut}}_a(g)=\begin{cases}\mathrm{to\,real}\bigl(\beta^{\mathrm{class}}_S(c,y)\bigr)\,W_{S,\mathrm{full}}(y)_i, & \text{if } \mathrm{fr}_f^{-1}\bigl(h_c^{-1}\iota^{\mathrm{lat}}(\eta)\bigr)\,g_f\in K^{\mathrm{std}}_S,\\ 0, & \text{otherwise,}\end{cases}
```

with $`y=\mathrm{fr}_\infty(g_\infty)`$. Here $`\beta^{\mathrm{class}}_S`$ is the class cutoff ([Archimedean cutoff attached to a double coset class](../definitions/grh_class_cutoff.md)), and $`\mathrm{to\,real}`$ sends a finite value to itself and $`+\infty`$ to $`0`$. For $`\varphi\in\mathbb C^{\mathcal C_S\times I_S}`$ and a subgroup $`\Delta\le\Gamma_V`$, the Poincaré series is $`\mathcal P_\Delta(\varphi)(g)=\sum_a\varphi_a\sum'_{\gamma\in\Delta}W^{\mathrm{cut}}_a(\gamma g)`$. The inner sum is the unconditional sum, which is zero for a nonsummable family.

*Statement of the normal form.* Assume moreover that $`E`$ carries a Weil datum and that $`S`$ is admissible ([Definition A.665](../definitions/grh_filling_is_admissible.md)). Let $`\psi`$ be a column, that is, an algebraic form on $`X_0`$ of weight $`(\kappa,0)`$ fixed by the column level $`K_c`$ of $`S`$. Let $`n`$ lie in the unipotent subgroup $`N_Y`$ of $`Y`$, let $`a=(a_\infty,a_f)\in G(E;X_0,1)`$, and let $`x=(x_\infty,x_f)`$ satisfy $`x_f\in K^{\mathrm{std}}_S`$. Then

```math
\mathcal P_{B_Y(E)}\bigl(\mathrm{coord}(\psi)\bigr)\bigl(n\,i^{\mathrm{ad}}_Y(a)\,x\bigr)=\psi_E\bigl(-(g_S\varpi_S)^{-1}\sigma(n)\bigr)\;A\Bigl(\overline\rho_{\kappa,0}(a_\infty^{-1})\,\psi(a_f\eta)\Bigr)\cdot W_{S,\mathrm{full}}\bigl(\mathrm{fr}_\infty(x_\infty)\bigr).
```

The terms are as follows.
- $`B_Y(E)=\Gamma_V\cap B_Y`$ is the rational Bessel subgroup ([Definition A.283](../definitions/grh_rat_bessel.md)).
- $`i^{\mathrm{ad}}_Y`$ is the adelic inclusion of the definite factor ([Definition A.282](../definitions/grh_incl_x.md)).
- The coefficients are $`\mathrm{coord}(\psi)_{(c,i)}=[A(\psi(r_c))]_i`$, where $`A=A_{\mathrm{WB}}`$ is the Weyl-to-Bessel isomorphism of the fit ([Bessel coordinates of a centrally translated column](../definitions/grh_column_coords.md)).
- $`\psi_E`$ is the standard adelic character ([Definition A.104](../definitions/grh_std_add_char.md)), and $`g_S\varpi_S\in E`$ is the product of the two level primes of $`S`$ times its different generator, embedded diagonally.
- $`\sigma(n)`$ is the simple-root sum (the simple-root sum as defined in Theorem 8.23 of the paper) of $`n`$ in the rational coordinates of $`V`$.
- $`\overline\rho_{\kappa,0}`$ is the conjugate Weyl representation ([Determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md)) ([Definition A.153](../definitions/grh_conj_weyl_rep.md)).
- $`W_{S,\mathrm{full}}`$ is the full Bessel function ([Product of local Bessel coordinates over the infinite places](../definitions/grh_bessel_fn.md)), and the dot is the bilinear dot product.

*The stage-zero function is this Poincaré series.* Take $`S=\mathrm{filling}(D)`$, $`V=V_0`$ with adelic point $`x^{(0)}`$, $`Y=\Gamma_0=\mathcal Y_0`$, and the fit $`H`$. The stage-zero function $`P^{\Gamma_0}_0`$ is the base stage $`P_{0,A}`$ of [Definition A.332](../definitions/grh_unfold_stage.md) with $`A=\Gamma_0`$. We compare its four ingredients with those of $`\mathcal P_{B_{\Gamma_0}(E)}(\mathrm{coord}(\psi))`$.
- *The summation group.* The base stage sums over $`\Delta_{\Gamma_0}=\Gamma_0\cap B(\Gamma_0)`$ ([Definition A.332](../definitions/grh_unfold_stage.md)), which is $`B_{\Gamma_0}(E)`$ by definition ([Definition A.283](../definitions/grh_rat_bessel.md)). Both inner sums are unconditional sums with value zero on nonsummable families.
- *The coefficients.* The base stage uses $`v=\mathrm{coord}_D(\phi)`$, and $`\mathrm{coord}_D(\phi)_{(c,i)}=[A(\phi(r_cz))]_i=[A(\psi(r_c))]_i=\mathrm{coord}(\psi)_{(c,i)}`$, where $`z=u^{\mathrm{lat}}_D(0)1_{X_0}`$ and $`\psi=\rho^{\mathrm{cen}}(u^{\mathrm{lat}}_D(0))\phi`$ ([Bessel coordinates of a centrally translated column](../definitions/grh_column_coords.md)). The representatives $`r_c`$ there are chosen so that their finite images in lattice coordinates are the $`h_c`$ of the stage-zero seed.
- *The archimedean factor.* In [Definition A.332](../definitions/grh_unfold_stage.md), $`y=\mathrm{fr}_\infty(g_\infty)`$ is given by $`y_w=d_w^{-1}x^{(0)}_wg_wp^{-1}`$, with $`p`$ the sign frame of $`H`$ and $`d_w`$ the normalized basis scales of $`S`$. The factor $`\mathrm{to\,real}(\beta^{\mathrm{class}}_S(d,y))\,W_{S,\mathrm{full}}(y,i)`$ ([Definition A.332](../definitions/grh_unfold_stage.md)) is therefore the archimedean factor of $`W^{\mathrm{cut}}_{(d,i)}`$, with the same convention at $`+\infty`$.
- *The finite support test.* [Definition A.332](../definitions/grh_unfold_stage.md) tests whether $`\mathrm{fr}_f^{-1}(h_d^{-1}\iota^{\mathrm{lat}}(\eta))\,g_f\in K^{\mathrm{std}}_S`$. Here $`\eta`$ is the inverse of the scalar matrix attached to $`u^{\mathrm{lat}}_D(0)`$, and this is the twist $`\eta=(\nu I_{X_0})^{-1}`$, $`\nu=u_0`$, of the fit $`H`$ ([The filling data fit the space and lattice at stage zero](grh_filling_fits.md)). The maps $`\iota^{\mathrm{lat}}`$ and $`\mathrm{fr}_f`$ are given by the formulas above with $`x_{V,f}=x^{(0)}_f`$ and the lattice basis of $`S`$. Also, $`K^{\mathrm{std}}_S`$ is the group of integral elements of $`G_f(E;J_0)`$ with identity reductions at the chosen places of $`S`$ above its two level primes. So the two support tests are the same condition.

Hence $`W^{\mathrm{cut}}((d,i),g)=W^{\mathrm{cut}}_{(d,i)}(g)`$ for all $`(d,i)`$ and $`g\in G_0`$. It follows that $`P^{\Gamma_0}_0=\mathcal P_{B_{\Gamma_0}(E)}(\mathrm{coord}(\psi))`$ as functions on $`G_0`$.

*The finite cutoff in lattice coordinates.* We now rewrite this common support test in lattice coordinates.

By item 4 of the fit ([The filling data fit the space and lattice at stage zero](grh_filling_fits.md)), there are $`k_{\mathrm{fit}}\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$ and $`u\in\mathbb A_{E,f}^\times`$ such that $`\mathrm{red}_w(k_{\mathrm{fit}})=1`$ at every chosen place $`w`$ of $`S`$ and

```math
x^{(0)}_f=u\,\iota_{\mathfrak s,N}(\eta)\,B^{\mathrm{lat}}\,k_{\mathrm{fit}}.
```

Here $`\iota_{\mathfrak s,N}(\eta)=\mathrm{diag}(I_\varrho,\eta,1,I_\varrho)`$ ([Definition A.650](../definitions/grh_incl_h_fin.md)). Hence $`(B^{\mathrm{lat}})^{-1}x^{(0)}_f=u\,\iota^{\mathrm{lat}}(\eta)\,k_{\mathrm{fit}}`$. Since the scalar $`u`$ commutes with every matrix and cancels,

```math
\mathrm{fr}_f(k)=\iota^{\mathrm{lat}}(\eta)^{-1}\bigl(\iota^{\mathrm{lat}}(\eta)k_{\mathrm{fit}}\bigr)\,k\,\bigl(\iota^{\mathrm{lat}}(\eta)k_{\mathrm{fit}}\bigr)^{-1}\iota^{\mathrm{lat}}(\eta)=k_{\mathrm{fit}}\,k\,k_{\mathrm{fit}}^{-1}\qquad(k\in G_f(E;J_0)).
```

Next, $`\mathrm{fr}_f`$ is a group isomorphism from $`G_f(E;J_0)`$ onto the lattice-coordinate group $`G^{\mathrm{lat}}_f`$, for the following reasons.
- The finite component of the Gram condition gives $`(x^{(0)}_f)^{\mathrm H}Jx^{(0)}_f=1`$ ([Definition A.120](../definitions/grh_space_2.md)).
- Under the standard indexing of item 2 of the fit, the Gram matrix of the grading ([Definition A.332](../definitions/grh_unfold_stage.md)) is the standard Gram matrix $`J_{\mathrm{std}}`$ of [Definition A.650](../definitions/grh_incl_h_fin.md) with $`N=N_S`$, because the stage-zero grading has the Gram parameter of $`S`$ ([Definition A.690](../definitions/grh_poincare.md)).
- Hence $`k\mapsto x^{(0)}_fk(x^{(0)}_f)^{-1}`$ maps the unitary group of the identity form isomorphically onto $`U(J_{\mathrm{std}})`$.
- Conjugation by $`B^{\mathrm{lat}}`$ maps $`U(J_{\mathrm{std}})`$ onto $`U((B^{\mathrm{lat}})^\dagger J_{\mathrm{std}}B^{\mathrm{lat}})=G^{\mathrm{lat}}_f`$ ([Definition A.650](../definitions/grh_incl_h_fin.md)).
- Conjugation by $`\iota^{\mathrm{lat}}(\eta)\in G^{\mathrm{lat}}_f`$ ([Definition A.650](../definitions/grh_incl_h_fin.md)) preserves $`G^{\mathrm{lat}}_f`$.

Let $`K(g_S)`$ be the principal level of the admissibility definition. It is the kernel of the chosen-place reduction $`\mathrm{red}`$ on $`K=G^{\mathrm{lat}}_f\cap\mathrm{GL}(\widehat{\mathcal O}_E)`$ ([Definition A.665](../definitions/grh_filling_is_admissible.md)). Its chosen places $`W_0,W_1`$ are the places $`\mathcal P_0,\mathcal P_1`$ of item 4 of the fit and the places defining $`K^{\mathrm{std}}_S`$, namely the chosen places of $`S`$ above $`g_0`$ and $`g_1`$.

We claim that $`k\in K^{\mathrm{std}}_S`$ if and only if $`\mathrm{fr}_f(k)\in K(g_S)`$, for every $`k\in G_f(E;J_0)`$.

Suppose first that $`k`$ is integral with $`\mathrm{red}_w(k)=1`$ at every chosen place. Since $`k_{\mathrm{fit}}\in\mathrm{GL}(\widehat{\mathcal O}_E)`$, its inverse is integral, so $`k_{\mathrm{fit}}kk_{\mathrm{fit}}^{-1}`$ is integral, and it lies in $`G^{\mathrm{lat}}_f`$. Entrywise reduction is a ring homomorphism, so $`\mathrm{red}_w`$ is multiplicative on $`\mathrm{GL}(\widehat{\mathcal O}_E)`$. Hence

```math
\mathrm{red}_w(\mathrm{fr}_f(k))=\mathrm{red}_w(k_{\mathrm{fit}})\mathrm{red}_w(k)\mathrm{red}_w(k_{\mathrm{fit}})^{-1}=1.
```

Conversely, $`k=k_{\mathrm{fit}}^{-1}\mathrm{fr}_f(k)k_{\mathrm{fit}}`$, so the same argument applies with the roles exchanged.

Since $`\mathrm{fr}_f`$ is a homomorphism, $`\mathrm{fr}_f\bigl(\mathrm{fr}_f^{-1}(h)\,g_f\bigr)=h\,\mathrm{fr}_f(g_f)`$. Applying the claim to $`k=\mathrm{fr}_f^{-1}(h_c^{-1}\iota^{\mathrm{lat}}(\eta))\,g_f`$ gives

```math
\mathrm{fr}_f^{-1}\bigl(h_c^{-1}\iota^{\mathrm{lat}}(\eta)\bigr)\,g_f\in K^{\mathrm{std}}_S\iff h_c^{-1}\,\iota^{\mathrm{lat}}(\eta)\,\mathrm{fr}_f(g_f)\in K(g_S).
```

So in lattice coordinates both the seed of [Definition A.332](../definitions/grh_unfold_stage.md) and the cut Bessel function of the normal form keep the class-$`c`$ term exactly when $`h_c^{-1}\iota^{\mathrm{lat}}(\eta)\mathrm{fr}_f(g_f)`$ lies in the principal level $`K(g_S)`$. This agrees with the description in [Definition A.690](../definitions/grh_poincare.md). This is the transport in [The finite frame change carries the standard principal level onto the principal level of the filling](grh_mem_std_principal_level_iff.md).

*Hypotheses of the normal form.* We check them one at a time.
- The field $`E=E(P,s_D)`$ is a CM field with the CM type of $`D`$, and it carries a Weil datum ([Definition A.96](../definitions/grh_cm_type_2.md), [Weil data on the cyclotomic field of the parameters](grh_gap_inst_weil_data_e.md)).
- $`S`$ is admissible, as proved above.
- $`V_0`$ fits $`S`$ with grading $`\Gamma_0`$ by $`H`$. Items 1–5 of [The filling data fit the space and lattice at stage zero](grh_filling_fits.md) are the local Bessel types, the standard indexing, the idempotent type kernel (with [Definition A.152](../definitions/grh_type_kernel.md)), the finite-point factorization and the centrality of $`\eta`$.
- The grading $`\Gamma_0`$ has definite index set $`I_0=X_0`$ and string length $`2\varrho+1-0`$ (Statement), and its level parameter is $`N_S`$ ([Definition A.690](../definitions/grh_poincare.md)).
- The column is $`\psi=\rho^{\mathrm{cen}}(u^{\mathrm{lat}}_D(0))\phi`$. It is again an algebraic form of weight $`(\kappa,0)`$ fixed by $`K_c=K^{\mathrm{col}}_D(0)`$. Indeed, the translating matrix $`z`$ is scalar, so for $`k\in K_c`$, $`\psi(hk)=\phi(hkz)=\phi(hzk)=\phi(hz)=\psi(h)`$, and right translation does not affect left rationality or the archimedean weight.
- The element $`n=1`$ lies in $`N_Y`$, a subgroup.
- The definite point is $`a=b\in G(E;I_0,1)`$.
- The point is $`x=(\xi_0,y_0)`$. Its finite part $`y_0`$ lies in $`K_{D,\mathrm{chosen}}`$, which is $`K^{\mathrm{std}}_S`$, since both impose the identity reduction on integral matrices at the same chosen places ([Definition A.385](../definitions/grh_chosen_level.md), [Definition A.316](../definitions/grh_data_g.md), [Filling data attached to admissible data](../definitions/grh_filling.md), [Definition A.332](../definitions/grh_unfold_stage.md), [Definition A.690](../definitions/grh_poincare.md)).

*Evaluation.* The argument of the stage-zero coefficient is the product $`i^{\mathrm{ad}}_{\Gamma_0}(b)\,(\xi_0,y_0)=1\cdot i^{\mathrm{ad}}_{\Gamma_0}(b)\cdot x`$ in $`G_0`$. In rational coordinates $`n=1`$ becomes the identity matrix, whose entries above the diagonal of the frame submatrix vanish. So $`\sigma(1)=0`$, and the character factor is $`\psi_E(0)=1`$ ([The unipotent subgroup attached to a grading](../definitions/grh_unipotent.md), the simple-root sum as defined in Theorem 8.23 of the paper, [The simple-root sum vanishes on the middle subgroup](grh_simple_root_sum_eq_zero_of_mem_bessel_h.md)). Let $`c=u^{\mathrm{lat}}_D(0)\,1_{I_{X_0}}`$ be the scalar matrix on the stage-zero definite basis indexed by $`I_{X_0}=I_0`$. Since the twist is $`\eta=c^{-1}`$, the finite argument in the normal form is $`b_f c^{-1}`$. The central representation is right translation by $`c`$ ([The central action of norm-one finite adeles on columns](../definitions/grh_central_rep.md)), so $`\psi(b_f c^{-1})=\phi((b_f c^{-1})c)=\phi(b_f)`$. With $`x_\infty=\xi_0`$, the last factor is $`W=W_{S,\mathrm{full}}(\mathrm{fr}_\infty(\xi_0))`$. By the identification $`P^{\Gamma_0}_0=\mathcal P_{B_{\Gamma_0}(E)}(\mathrm{coord}(\psi))`$ proved above, the normal form gives

```math
P^{\Gamma_0}_0\bigl(i^{\mathrm{ad}}_{\Gamma_0}(b)(\xi_0,y_0)\bigr)=A\bigl(\overline\rho_{\kappa,0}(b_\infty^{-1})\phi(b_f)\bigr)\cdot W=t_0\bigl(\overline{\rho}_{\kappa,0}(b_\infty^{-1})F_0(b_f)\bigr)=F^{\mathrm{coeff}}(1,t_0)(F_0)(b).
```

This uses $`F_0=\phi`$ and the definition of $`F^{\mathrm{coeff}}`$ with weight $`(\kappa,0)`$, and it is the desired coefficient. This choice of $`t_0`$ depends only on the fixed data and $`\xi_0`$, not on $`\vartheta,\phi,y,b`$.

If $`i>0`$, put $`p=i-1`$. Then $`p<\varrho`$, since $`i\le \varrho`$. Let $`R_p=A_p^{\mathrm{mid}}`$ be the canonical middle arrow pair for $`\Gamma_{j-2},\Gamma_{j-1},\Gamma_j`$, with right definite set $`I_j`$ and a one-point plane index set. The first string length is odd and at least three, the next two decrease by one each, and the grading constants agree. The sum of the first and third ambient index cardinalities is even because $`|J_k|=|I_{Y_0}|+kt_{\mathrm{aux},D}`$, where $`I_{Y_0}=J_0`$ is the initial row basis index set and $`t_{\mathrm{aux},D}`$ is the auxiliary rank parameter of $`D`$, equal to five times its row rank, and both indices $`j-2,j`$ are even. The grading and index formulas give the conditions for this middle pair. Its right group embedding $`e_{R_p}`$ is the identity on $`G(E;I_j,1)`$ ([Definition A.326](../definitions/grh_grading_y.md), [Definition A.313](../definitions/grh_data_y.md), Middle arrow pair for string lengths s, $`s-1`$, $`s-2`$ removing the middle hyperbolic plane [↗](../definitions/grh_middle_pair.md)).

The $`p<\varrho`$ branch of the finite evaluation for the $`Y`$ sequence defines $`\mathrm{ev}_p=\mathrm{ev}_{A_p^{\mathrm{mid}}}=\mathrm{ev}_{R_p}`$ as linear maps. It uses the same ordered gradings at $`2p=j-2`$, $`2p+1=j-1`$, and $`2p+2=j`$ ([Definition A.328](../definitions/grh_pair_eval_y.md)). Since $`2p<2\varrho+1`$, apply the induction hypothesis at $`p`$ with $`Y=\Gamma_j`$, $`R=R_p`$, and $`x=\xi_j`$. The identity right group embedding gives the coefficient at $`b`$. The chain there has $`p+1=i`$ pairs, which yields the claimed identity with a single $`t_j`$ for all $`\vartheta,\phi,y,b`$.

We now pass from stage $`j`$ to stage $`j+2`$. Set $`B_j=\Gamma_j`$, $`B_{j+1}=\Gamma_{j+1}`$ and $`B_{j+2}=Y`$. For $`k=j,j+1`$ put $`a_k=\mu_D^{\mathrm{ch}}(\vartheta,k+1)`$, $`d_k=\varphi^Y(\vartheta,k)`$, and let $`\omega_k`$ be the twisted pair Weil action with character given by the rank twist of $`a_k`$. Use the three points $`p_j=(\xi_j,y_j)`$, $`p_{j+1}=(\xi_{j+1},y_{j+1})`$, and $`p_{j+2}=(x,y_{j+2})`$. Define $`f_k=\omega_k(p_k,p_{k+1})d_k`$. If $`C_k(f;u,v)`$ denotes the constant term at the adelic string map $`\mathsf{T}_{B_k,\,B_{k+1}}`$ of $`\omega_k(u,v)f`$, the representation law gives

```math
C_k(d_k;u p_k,v p_{k+1})=C_k(f_k;u,v).
```

Expand the definition of the unfolded function and the definition of [The unfolded Bessel-period function](../definitions/grh_unfold_step.md) twice and use this equality on each edge. The stage-$`j+2`$ value at $`i_Y^{\mathrm{ad}}(g)p_{j+2}`$ becomes

```math
\int_{r\in B_{B_{j+1}}}\int_{u\in B_{B_j}}
P_j^{B_j}(u p_j)\, C_j(f_j;u,r)\, C_{j+1}(f_{j+1};r,i_Y^{\mathrm{ad}}(g))
\,d\mu_j(u)\,d\mu_{j+1}(r),
```

where $`B_{B_k}`$ is the Bessel subgroup used in [The unfolded Bessel-period function](../definitions/grh_unfold_step.md) and $`\mu_k`$ is the Bessel measure of the grading $`B_k`$. In writing the nested integral, the second constant term moves inside the inner integral, since it is constant in $`u`$. The order of integration is unchanged. By the result "[Genericity at every bounded unfolding stage](grh_is_generic_unfold_stage.md)", $`P_j^{B_j}`$ is generic for $`B_j`$. Hence the formula for the [Bessel integral of two consecutive theta constant terms](grh_integral_const_term_at_t_mul.md), applied to $`R`$, supplies a scalar $`z`$ depending only on the pair and identifies the last display with

```math
\int P_j^{B_j}(i_{B_j}^{\mathrm{ad}}(b)p_j)\,z
\left[\int \Theta\bigl(\omega^{(3)}_{a_j,a_{j+1}}(b,r,e_{\mathsf R}(g))\,Z\bigr)\,d\nu_{j+1}(r)\right]d\nu_j(b).
```

Here $`\nu_k`$ is the cutoff-weighted quotient measure of the standard definite space on $`I_k`$, and $`\omega^{(3)}_{a_j,a_{j+1}}`$ is the [Character-twisted Weil operator for a triple of unitary elements](../definitions/grh_triple_weil.md). In particular $`b`$ and $`r`$ run over $`G(E;I_j,1)`$ and $`G(E;I_{j+1},1)`$ respectively. The functional $`\Theta`$ is the theta functional on $`W_0=\mathrm{Hom}(I_{\bullet}(E,I_{j+1}),I_{\bullet}(E,I_j)^-\oplus I_{\bullet}(E,I_{j+2}))`$. The flipped sums use their prescribed frames and the Hom constructions use the induced frames ([Orthogonal sum with the opposite of the first Hermitian space](../definitions/grh_flip_sum.md), [Hermitian Hom space with its adelic frame](../definitions/grh_space_hom.md)). If $`W_1=\mathrm{Hom}(V_{j+1},V_j^-\oplus V_{j+2})`$, put $`T=\mathbf T_{B_j,B_{j+1},B_{j+2}}`$, the matrix formed by stacking the first frequency map's adjoint above the second frequency map. Write $`T^{\mathrm{fr}}=\mathrm{vec}_{V_{j+1},\,V_j^-\oplus V_{j+2}}(T)`$ for the coordinates of $`T`$ in the adelic frame of $`W_1`$. Then $`Z`$ is the zero term along $`\Sigma_R`$ of $`\varrho_{W_1}(T^{\mathrm{fr}})(\star_{\mathrm{arr}}(f_j,f_{j+1}))`$.

We first verify the character hypotheses of the factorization lemma used below ([Archimedean and finite factorization of the integrated Weil action for a unitary dual pair](grh_pair_weil_integrated_all.md)). For $`k=j,j+1`$, the action $`\omega_k`$ is the twisted pair Weil action whose characters at $`V_k`$ and $`V_{k+1}`$ are the rank twists $`a'_k=a_k\upsilon_{U(1)}^{\lfloor|J_k|/2\rfloor}`$ and $`b'_k=a_k\upsilon_{U(1)}^{\lfloor|J_{k+1}|/2\rfloor}`$. Hence $`\omega_k=\omega_{a'_k,b'_k}`$ in the notation of the lemma ([Determinant-twisted Weil representation of a pair of adelic unitary groups](../definitions/grh_twisted_pair_weil.md), [Determinant-twisted Weil representation on the Hom space](../definitions/grh_pair_weil.md)). Both rank twists are continuous circle-valued characters of $`U(1)(\mathbb A)`$ that are trivial on rational points ([Rank twist of an automorphic character of the norm-one torus](../definitions/grh_rank_twist.md)).

Let $`u\in U(1)(\mathbb A)`$ have integral finite part $`u_f`$. We compute the value of each factor at $`u`$.

(i) Since $`u\bar u=1`$ and conjugation preserves $`\widehat{\mathcal O}_E`$, the inverse $`u_f^{-1}=\overline{u_f}`$ is integral, so $`u_f\in\widehat{\mathcal O}_E^\times`$. Each reduction $`\mathrm{red}_w(u_f)`$ therefore lies in $`k_w^\times`$. At each infinite place $`v`$, $`|u_v|=1`$, because conjugation is complex conjugation in the chosen embedding.

(ii) The splitting character satisfies $`\upsilon(x)=\prod_{v\mid\infty}x_v/|x_v|`$ whenever $`x_f\in\widehat{\mathcal O}_E^\times`$ ([Splitting character of a CM number field](../definitions/grh_splitting_char.md), property 1). Hence $`\upsilon_{U(1)}(u)=\prod_{v\mid\infty}u_v`$ ([Restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md)). So $`\upsilon_{U(1)}`$ has weight $`1`$ at every infinite place and trivial tame part.

(iii) By the indexed-character formula, $`\mu^0_{k+1}(u)=\prod_{v\mid\infty}u_v^{-w_{k+1}(v)}\prod^{\mathrm{fin}}_w\omega_w^{k+1}(\mathrm{red}_w u_f)`$, and only finitely many $`\omega_w^{k+1}`$ are nontrivial (Weight and tame part of the norm-one adelic character $`\mu_j^0`$ [↗](grh_mu0_has_weight.md)).

(iv) The power $`\vartheta^{k+1}`$ is a tame character with underlying character $`\vartheta_{\mathrm{aut}}^{k+1}`$, weight $`0`$ and tame part $`\psi^{k+1}`$ ([Natural powers of a tame character](../definitions/grh_tame_char_pow.md)). By the weight-zero condition in the definition of a tame character, $`\vartheta_{\mathrm{aut}}^{k+1}(u)=\prod^{\mathrm{fin}}_w\psi_w^{k+1}(\mathrm{red}_w u_f)`$, and $`\psi_w^{k+1}`$ is trivial for $`w\notin Q`$ ([Weight-zero automorphic characters with prescribed tame support](../definitions/grh_data_tame_char.md)).

Let $`F`$ be the union of the finite set of $`w`$ with $`\omega_w^{k+1}\ne1`$ and the set $`Q`$, and put $`\eta_w=\omega_w^{k+1}\psi_w^{k+1}`$, a residue character trivial outside $`F`$. For $`w\notin F`$, both factors at $`w`$ equal $`1`$, because $`\mathrm{red}_w u_f\in k_w^\times`$. Thus each finite-support product above is the ordinary product over $`F`$, and their product is $`\prod^{\mathrm{fin}}_w\eta_w(\mathrm{red}_w u_f)`$. Since $`a_k=\mu^0_{k+1}\vartheta_{\mathrm{aut}}^{k+1}`$ (Chain character $`\mu_j^0\vartheta^j`$ of $`U(1)(\mathbb A)`$ used for lift $`j`$ of a chain [↗](../definitions/grh_chain_char.md)), multiplying (ii)–(iv) gives

```math
a'_k(u)=\prod_{v\mid\infty}u_v^{\gamma_k(v)}\prod^{\mathrm{fin}}_w\eta_w(\mathrm{red}_w u_f),\qquad
b'_k(u)=\prod_{v\mid\infty}u_v^{\gamma'_k(v)}\prod^{\mathrm{fin}}_w\eta_w(\mathrm{red}_w u_f),
```

with $`\gamma_k(v)=\lfloor|J_k|/2\rfloor-w_{k+1}(v)`$ and $`\gamma'_k(v)=\lfloor|J_{k+1}|/2\rfloor-w_{k+1}(v)`$. So $`a'_k`$ has weight $`\gamma_k`$ and $`b'_k`$ has weight $`\gamma'_k`$, both with the same tame residue characters $`\eta`$, which are trivial for all but finitely many $`w`$. These are exactly the weights of the two nodes in the definition of $`d_k`$ (Adelic datum for the lift from $`Y_j`$ to $`Y_{j+1}`$ [↗](../definitions/grh_datum_y.md)). The same computation with $`\lfloor|I_k|/2\rfloor`$ and $`\lfloor|I_{k+1}|/2\rfloor`$ in place of $`\lfloor|J_k|/2\rfloor`$ and $`\lfloor|J_{k+1}|/2\rfloor`$ gives the weights and tame parts of the rank twists of $`a_k`$ at the definite index sets, which are used below.

The remaining hypotheses of the lemma also hold. The spaces $`S=V_k`$ and $`T=V_{k+1}`$ are framed Hermitian spaces with signs $`\epsilon_k,\epsilon_{k+1}`$. The points satisfy $`\xi_k\in G_\infty(E;\epsilon_k)`$ and $`y_k\in G_f(E;J_k)`$, with $`\xi_{k+1},y_{k+1}`$ or $`x,y_{j+2}`$ likewise. By definition, $`d_k=I^{\mathrm{int}}_{\mathrm{Hom}(V_k,V_{k+1})}(v^\circ_k)\Upsilon^Y_{\vartheta,k}`$, where $`v^\circ_k`$ is the polynomial Fock vector of the definition and $`\Upsilon^Y_{\vartheta,k}\in\mathcal S(\mathrm{Hom}(V_k,V_{k+1}))`$ (Adelic datum for the lift from $`Y_j`$ to $`Y_{j+1}`$ [↗](../definitions/grh_datum_y.md), [Definition A.260](../definitions/grh_integrated.md)).

To compute $`Z`$, let $`U_k=y\cdot\Upsilon^Y_{\vartheta,k}`$. The original datum $`d_k`$ consists of the fixed archimedean polynomial vector of the adelic lift datum and the finite vector $`\Upsilon^Y_{\vartheta,k}`$, combined by the integrated Heisenberg action, denoted by $`I_M^{\mathrm{int}}`$ on a Hermitian space $`M`$. By the result "[Archimedean and finite factorization of the integrated Weil action for a unitary dual pair](grh_pair_weil_integrated_all.md)", the vector $`f_k`$ is $`I_{\mathrm{Hom}(V_k,V_{k+1})}^{\mathrm{int}}(v_k,U_k)`$. The lemma gives $`f_k=I^{\mathrm{int}}\bigl(\omega^\infty_{\gamma_k,\gamma'_k}(\xi_k,\xi_{k+1})v^\circ_k\bigr)\bigl(\omega_{a'_k,b'_k}((1,y_k),(1,y_{k+1}))\Upsilon^Y_{\vartheta,k}\bigr)`$, with $`(x,y_{j+2})`$ in place of $`(\xi_{k+1},y_{k+1})`$ when $`k=j+1`$. Its finite factor is precisely $`U_k`$. Indeed, $`\Upsilon^Y_{\vartheta,k}`$ lies in the finite part, and on the finite part $`\omega_{a'_k,b'_k}((1,g),(1,h))`$ is the rank-twisted finite Weil operator $`\omega^f_{a'_k,b'_k}(g,h)`$ ([Definition A.236](../definitions/grh_lift_weil_fin.md)). By definition $`U_k=\omega^f_{a'_k,b'_k}(y_k,y_{k+1})\Upsilon^Y_{\vartheta,k}`$ with exactly these characters (Translation of the finite datum $`\Upsilon`$ by the twisted Weil action [↗](../definitions/grh_translated_upsilon.md), Vacuum datum for the block inclusion from $`Y_j`$ to $`Y_{j+1}`$ [↗](../definitions/grh_upsilon_y.md)). Its real factor $`v_k=\omega^\infty_{\gamma_k,\gamma'_k}(\xi_k,\xi_{k+1})v^\circ_k`$ is the fixed polynomial vector acted on by the real pair Weil representation at the two archimedean points ([Definition A.255](../definitions/grh_real_pair_weil.md)). The weights, the polynomial vector and the archimedean points are fixed before $`\vartheta,\phi,y,g`$ are chosen, so $`v_k`$ is fixed as well (Weight and tame part of the norm-one adelic character $`\mu_j^0`$ [↗](grh_mu0_has_weight.md), [The indexed norm-one adelic character](../definitions/grh_data_mu_0.md), [Restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md), [Splitting character of a CM number field](../definitions/grh_splitting_char.md), [Rank twist of an automorphic character of the norm-one torus](../definitions/grh_rank_twist.md)).

By definition, the arrow product applies the scaled adjoint change of coordinates to the first argument and then takes the box product with the second. The transport in the arrow product is $`f\mapsto f\circ\phi`$, with identity twist on coefficients, where $`\phi`$ is the adelic coordinate flip $`\mathfrak F_{c,\epsilon_{k+1},\epsilon_k}`$ for the integral unit $`c`$ with $`\bar cc=-1`$. Its formula is the one in the arrow product, and the flip is an adelic coordinate change in $`\mathrm{Std}_{\mathrm{id}}`$ with the six required properties ([Definition A.272](../definitions/grh_arrow_product.md), [Adelic coordinate flip for a sign-reversed pair](../definitions/grh_flip_coords.md)). The signs match: the source $`\mathrm{Hom}(V_{j+1},V_j^-)`$ has signs $`-\epsilon_j(i)\epsilon_{j+1}(l)`$ and the target $`\mathrm{Hom}(V_j,V_{j+1})`$ has signs $`\epsilon_{j+1}(l)\epsilon_j(i)`$. So the semilinear transport identity ([Semilinear transport intertwines the integrated Heisenberg actions](grh_std_map_integrated.md)) applies with $`\sigma=\mathrm{id}`$, and the change of coordinates acts on the real factor by the archimedean pullback and on the finite factor by the semilinear transport. The box product then combines the real factors by the external product of Fock vectors and the finite factors by the box product. Precisely, for a sign-compatible splitting $`e\colon n_1\sqcup n_2\to n`$ of the coordinates of $`V`$ into those of $`V_1,V_2`$, for Fock vectors $`v_1,v_2`$ and for $`f_1\in\mathcal S(V_1)`$, $`f_2\in\mathcal S(V_2)`$,

```math
I_{V_1}^{\mathrm{int}}(v_1)f_1\boxtimes I_{V_2}^{\mathrm{int}}(v_2)f_2=I_V^{\mathrm{int}}(v_1\boxtimes_\infty v_2)(f_1\boxtimes f_2),
```

where $`\boxtimes`$ and $`\boxtimes_\infty`$ are the adelic and real box products for this splitting ([Box product of adelic Weil model spaces](../definitions/grh_box_prod.md), [External product of Fock vectors under a sign-compatible coordinate split](../definitions/grh_real_box_prod.md)) and $`I^{\mathrm{int}}`$ is the integrated action of [Definition A.260](../definitions/grh_integrated.md). This is the identity in [Compatibility of the Adelic Box Product with Integrated Heisenberg Actions](grh_box_prod_integrated.md). The argument is as follows. Under a sign-compatible splitting, the adelic bicharacter and vacuum factor by block ([Box product of adelic Weil model spaces](../definitions/grh_box_prod.md)). Hence $`\rho_{V_1}(y_1)f_1\boxtimes\rho_{V_2}(y_2)f_2=\rho_V(\phi(y_1,y_2))(f_1\boxtimes f_2)`$, where $`\phi`$ joins the coordinates along $`e`$: both sides are given by the same double integral of Heisenberg translates of the vacuum of $`V`$. The scaling $`\kappa`$ in the coordinate map of [Definition A.260](../definitions/grh_integrated.md) is the same for every index, so the real coordinates of $`V`$ split along $`e`$ compatibly with the coordinate maps. The measure $`\mu_\infty`$ for $`V`$ is the product of those for $`V_1`$ and $`V_2`$, since it is $`\pi^{-|I|}`$ times Lebesgue measure. By the same reproducing-identity argument as for the adelic box product ([Definition A.272](../definitions/grh_arrow_product.md), last paragraph), $`(v_1\boxtimes_\infty v_2)(\phi(y_1,y_2))=v_1(y_1)v_2(y_2)`$. Since $`\boxtimes`$ is bounded bilinear, it commutes with the two Bochner integrals defining $`I_{V_1}^{\mathrm{int}}(v_1)f_1`$ and $`I_{V_2}^{\mathrm{int}}(v_2)f_2`$. Fubini's theorem for Bochner integrals then identifies the left side with $`\int\!\!\int v_1(y_1)v_2(y_2)\rho_V(\phi((y_1,y_2),0))(f_1\boxtimes f_2)\,d\mu_\infty(y_1)\,d\mu_\infty(y_2)`$, which is the right side. In our application the splitting is the canonical sign-compatible splitting in the definition of the arrow product ([Definition A.272](../definitions/grh_arrow_product.md)). Thus the product is $`I_{W_1}^{\mathrm{int}}(v,\star_{\mathrm{arr}}(U_j,U_{j+1}))`$, where $`v`$ is the real box product of the transformed $`v_j`$ with $`v_{j+1}`$. Each $`U_k`$ belongs to the finite part of its Hom space and is viewed in the ambient Weil model when taking the arrow product ([Definition A.329](../definitions/grh_evaluated_datum.md)) ([Finite part spanned by Heisenberg translates of the vacuum](../definitions/grh_space_finite_part.md)).

Apply the second assertion of the specification of the finite zero-term operator ([The finite zero-term operator preserves finite parts and separates the translated zero term](grh_zero_term_fin_spec.md)) with $`V=W_1`$, $`V_0=W_0`$, and the splitting $`\Sigma_R`$ of $`W_1`$ over $`W_0`$ attached to the arrow pair $`R`$ ([The Hermitian Hom-space splitting attached to a pair of consecutive lifts](../definitions/grh_arrow_pair_splitting.md)). Apply it to $`\Sigma_R`$, to the adelic frame coordinates of $`T`$, and to $`v`$. It gives a real vector $`v_{\mathrm{zt}}`$ on $`W_0`$, uniformly for all finite inputs to the integrated datum. By the definition of the rescaled finite coordinates of the stacked map, the finite Heisenberg coordinate in that assertion is $`\mathbf t_{B_j,B_{j+1},B_{j+2}}`$, the rescaled finite adelic coordinates of $`T`$. The resulting finite factor is the finite zero term of the translate by this finite Heisenberg operator ([Finite adelic Heisenberg operator](../definitions/grh_fin_heis_op.md)) of $`\star_{\mathrm{arr}}(U_j,U_{j+1})`$. Its hypotheses hold. $`R`$ is an arrow pair for $`(\Gamma_j,\Gamma_{j+1},Y)`$ with model data $`(I_{j+2},q)`$, where these are gradings of $`V_j,V_{j+1},V_{j+2}`$ with definite sets $`I_j,I_{j+1},X`$. The vectors $`U_j`$ and $`U_{j+1}`$ lie in the finite parts of $`\mathrm{Hom}(V_j,V_{j+1})`$ and $`\mathrm{Hom}(V_{j+1},V_{j+2})`$, because $`\Upsilon^Y_{\vartheta,k}`$ does and the finite Weil operators preserve the finite part (Translation of the finite datum $`\Upsilon`$ by the twisted Weil action [↗](../definitions/grh_translated_upsilon.md), [Definition A.236](../definitions/grh_lift_weil_fin.md)). The finite zero-term map $`C_{\Sigma_R}`$ of the specification is the map $`Z^{\mathrm{fin}}_{\Sigma_R}`$ of that result, and $`c_f(T^{\mathrm{fr}})=\alpha^{-1}T^{\mathrm{fr}}_f`$ is its coordinate $`\mathbf t`$. Hence, by the result "[Recovering the finite zero term by the arrow tensor map](grh_arrow_tensor_fin_eval.md)", it is $`\star_\otimes(\mathrm{ev}_R(\star_{\mathrm{arr}}(U_j,U_{j+1})))`$. The hypothesis on $`\mathrm{ev}_R`$ and the definition of the evaluated data give

```math
Z=I_{W_0}^{\mathrm{int}}\bigl(v_{\mathrm{zt}},\star_\otimes(\Upsilon^{\mathrm{ev}}(\vartheta,y,i))\bigr).
```

Since the integrated Heisenberg action is complex-bilinear and the Weil operator and theta functional are complex-linear, replacing $`v_{\mathrm{zt}}`$ by $`zv_{\mathrm{zt}}`$ absorbs the scalar $`z`$ into the theta integral. This uses homogeneity of the integral and is valid also when $`z=0`$.

The two families of kernel lifts, with parameter $`\vartheta`$ and indices $`j,j+1`$, satisfy the theta-lift hypotheses of the coefficient formula for the integrated triple theta kernel. For each $`k=j,j+1`$ the kernel uses the rank twists of $`a_k`$ at the definite index sets $`I_k`$ and $`I_{k+1}`$. At an infinite place $`\tau`$ these have weights $`\lfloor |I_k|/2\rfloor-w_{k+1}(\tau)`$ and $`\lfloor |I_{k+1}|/2\rfloor-w_{k+1}(\tau)`$. The first equals the target determinant exponent. The lift-weight result [The column counts give a lift weight at every successive rank](grh_is_lift_weight_kappa.md) gives strict rank increase, absence of columns at intervening heights, and the source determinant exponent as the second weight plus $`\kappa_\tau(|I_k|)`$. Both index sets are nonempty by their distinguished last indices. Thus the theta-lift theorem for the theta kernel of the standard definite pair ([The finite class-sum kernels realize the adelic theta lift for definite unitary pairs](grh_is_theta_lift_theta_kernel.md)) applies. Take $`n=I_k`$, $`n'=I_{k+1}`$, $`e=\ell_k`$, $`e_a=\ell_{k+1}`$ and $`e_b(\tau)=\lfloor|I_{k+1}|/2\rfloor-w_{k+1}(\tau)`$. Take $`O`$ to be the set of tame characters of $`D`$, and $`a(\vartheta,m)=a_k\upsilon_{U(1)}^{\lfloor|m|/2\rfloor}`$. Take $`K=K^{\mathrm{col}}_D(k)`$ and $`c=\overline{\pi_G}\mathrm{per}_P(s_D)`$. Its hypotheses hold as follows. $`N<N'`$, the vanishing of $`\kappa_\tau`$ strictly between the ranks, and $`e=e_b+\kappa_\tau(N)`$ are the lift-weight result just cited. By the character computation above with the definite index sets, $`a(\vartheta,I_k)`$ has weight $`e_a`$ and $`a(\vartheta,I_{k+1})`$ has weight $`e_b`$, both with tame part $`\eta=(\omega_w^{k+1}\psi_w^{k+1})_w`$, trivial for all but finitely many $`w`$. The conditions on $`K`$ and $`c`$ are checked in the next paragraph. The theorem then says that the kernel lifts are theta lifts, in the sense of [Theta-lift identity for families of algebraic forms](../definitions/grh_is_theta_lift.md), for the rank twists of $`a_k`$ with weight data $`(\kappa,\ell_k,\ell_{k+1})`$ ([Definition A.492](../definitions/grh_data_lift_kernel.md), the stage determinant exponent in [Definition A.383](../definitions/grh_data_stage.md), [The column counts give a lift weight at every successive rank](grh_is_lift_weight_kappa.md), the stage basis indices in [Definition A.383](../definitions/grh_data_stage.md)).

The input column subgroup lies in the integral subgroup by its definition. It contains the principal subgroup at $`\overline{\pi_G}\pi_N`$, where $`\pi_N`$ is the chosen integral element with $`\pi_N\overline{\pi_N}=N`$. This modulus is nonzero because $`N>0`$ and $`\overline{\pi_G}\ne0`$. The principal subgroup is open, so the column subgroup, a union of its cosets, is open. The jet scale $`\overline{\pi_G}\mathrm{per}_P(s_D)`$ is nonzero, since both factors are. The first factor is nonzero by Nonvanishing of the conjugate of $`\pi_G`$ [↗](grh_pi_g_bar_ne_zero.md). For the second, write $`\mathrm{per}_P(s)=\varpi_s\sqrt{2\pi/\sqrt d}/\Omega_0`$ with $`\varpi_s=v_s/u_0`$ and $`v_s=(\chi_f(\alpha_s)^{-1})^{1/f_s}`$ ([Taylor expansion scale for theta functions](../definitions/grh_jet_scale.md)). Here $`\Omega_0\in\mathbb C^\times`$ and the area scale is a positive real. Next, $`u_0\ne0`$: the Chowla–Selberg identity for the identity automorphism gives $`\mathrm{area}(C_P)|u_0|^2=\pi e^{C_{\mathrm{CS}}}\,2\pi/\sqrt d>0`$. Finally, $`\chi_f`$ is a monoid homomorphism from the group of finite ideles to $`(\mathbb C,\cdot)`$ ([Norm-normalized character of the finite ideles](../definitions/grh_chi_fin.md)). Thus $`\chi_f(\alpha_s)\chi_f(\alpha_s^{-1})=1`$, so $`\chi_f(\alpha_s)^{-1}\ne0`$, and its principal power $`v_s=\exp(f_s^{-1}\log\chi_f(\alpha_s)^{-1})`$ is nonzero. Hence $`\mathrm{per}_P(s_D)\ne0`$, and no division by zero occurs in its formula. The tame parts of the kernel characters are those in the kernel definition. The realization of the adelic theta lift by the finite class-sum kernel therefore applies to each family ([Definition A.388](../definitions/grh_column_level.md), [The principal congruence subgroup is contained in the column level](grh_principal_level_le_column_level.md), [Openness of the principal congruence subgroup of the finite adelic unitary group](grh_is_open_principal_level.md), Nonvanishing of the conjugate of $`\pi_G`$ [↗](grh_pi_g_bar_ne_zero.md), [Taylor expansion scale for theta functions](../definitions/grh_jet_scale.md), [Norm-normalized character of the finite ideles](../definitions/grh_chi_fin.md), [Definition A.492](../definitions/grh_data_lift_kernel.md), [The finite class-sum kernels realize the adelic theta lift for definite unitary pairs](grh_is_theta_lift_theta_kernel.md)).

In the outer integral substitute the identity for $`P_j^{B_j}(i_{B_j}^{\mathrm{ad}}(b)p_j)`$ proved at the start. This is pointwise equality for all $`b`$, so it gives equality of the integrals. Apply the coefficient formula for the integrated triple theta kernel ([The integrated triple theta kernel gives a coefficient of the double lift](grh_integral_theta_eq_lift2.md)). Take $`X=I_j`$, $`X'=I_{j+1}`$, $`X_0=I_{j+2}`$ and $`(e,e',e'')=(\ell_j,\ell_{j+1},\ell_{j+2})`$. Take $`O`$ to be the set of tame characters, with $`a(\vartheta)=a_j`$, $`b(\vartheta)=a_{j+1}`$, and $`k_\vartheta,k'_\vartheta`$ the kernel lifts at $`j`$ and $`j+1`$; by the preceding two paragraphs these are theta lifts of the required weight data for the rank twists of $`a(\vartheta)`$ and $`b(\vartheta)`$. Then $`D=W_0`$, and $`\omega^{(3)}_{a_j,a_{j+1}}`$ and the cutoff-weighted measures $`\nu_j,\nu_{j+1}`$ are the triple operator and quotient measures of the formula. The tensor $`\Upsilon^{\mathrm{ev}}(\vartheta,y,i)`$ lies in $`\mathcal W_f(\mathrm{Hom}(I_j,I_{j+1}))\otimes\mathcal W_f(\mathrm{Hom}(I_{j+1},I_{j+2}))`$ ([Definition A.329](../definitions/grh_evaluated_datum.md)). Apply the formula with real vector $`zv_{\mathrm{zt}}`$, input functional $`t_j`$, finite tensor $`\Upsilon^{\mathrm{ev}}(\vartheta,y,i)`$, form $`F_i`$, and evaluation point $`e_{\mathsf R}(g)`$. The theorem gives one output functional $`t`$ before quantifying over the character, tensor, input form, and point. The operator it applies to $`F_i`$ is the linear extension from pure tensors of the composition of the second lift after the first. This is exactly the two-step transition map for pair $`i`$. By the recurrence for the initial composites, applying this operator with the evaluated tensor to $`F_i`$ gives $`F_{i+1}`$ ([Definition A.318](../definitions/grh_chain2.md)). The result is the coefficient in the statement. The real vector and input functional used to select $`t`$ were fixed before choosing $`\vartheta,\phi,y,g`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/UnfoldingStages.lean#L38-L60)

```lean
/-- Let i ≤ ϱ, R a pair of steps with evaluation `Data.pairEvalY` i, and ξ, x real points. Some
linear form t gives, for all ϑ, columns φ, y with y₀ in K(g) and g in U(X): `Data.unfoldStage`
2i + 2 at g·(x, y_{2i+2}) is the matrix coefficient at t, at the point R.embX g, of i + 1 paired
lifts of φ with data `Data.evaluatedDatum`. -/
lemma unfoldStage_even i (h : 2 * i < 2 * D.ϱ + 1) {X q s} [Fintype X] [Fintype q]
    {Y : Grading _ _ X s} (R : ArrowPair _ q (D.gradingY _ h.le) (D.gradingY _ h) Y) (e :
  D.pairEvalY i = R.finEval) x : ∃ t, ∀ ϑ φ y, y 0 ∈ D.chosenLevel → ∀ g,
  unfoldStage ϑ φ ξ y (2 * i + 2) (by lia) Y (Y.inclX g * (x, y
  _)) = algFormCoeff 1 t (chain₂ (D.liftKernel ϑ) (evaluatedDatum ϑ y) (i + 1) φ) (R.embX g) := by
  induction' i using Nat.strongRec with i H generalizing X q s
  obtain ⟨t, a⟩ : ∃ t, ∀ ϑ φ y b g, _ = _
  swap
  choose u _ using (zeroTermFin_spec R.splitting).2
  choose _ _ using R.integral_constTermAtT_mul
  have L {i} : IsThetaLift _ _ _ _ (D.liftKernel · i |>.lift) := isThetaLift_thetaKernel (by simp)
  refine .imp (fun _ H o φ y b g ↦
    .trans ?_ (H o ..)) (integral_theta_eq_lift₂ (@L (2 * i)) L ((?z : ℂ) • ?v) t)
  simp_rw [evaluatedDatum, e, R.arrowTensor_finEval]
  simp +instances [unfoldStage, Grading.unfoldStep, *, isGeneric_unfoldStage, constTermAtT,
    ← integral_mul_const, ← mk_mul_mk, arrowProduct,
    pairWeil_integrated_all (ξ _), Std.map_integrated, boxProd_integrated]
  refine .trans congr(∫ g, $(a o φ y b g) * _ ∂_) (by rfl)
  cases i; exacts [⟨(dotProductBilin ℂ ℂ).flip _ ∘ₗ D.filling_fits.weylBesselEquiv.1.1,
    fun ϑ φ y a g ↦ by simpa [simpleRootSum_eq_zero_of_mem_besselH] using!
    (D.filling_fits.poincare_bessel_normal_form (D.centralRep (D.latticeScale 0) φ) (one_mem _) g
    (x := (_, _)) a).trans congr(_ * D.filling_fits.weylBesselEquiv.1 (conjWeylRep _ _ _
    (φ.1.1 $(inv_mul_cancel_right ..))) ⬝ᵥ _)⟩, H _ .refl _ _ (dite_eq_left (by omega)) _]
```
