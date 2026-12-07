---
type: lemma
title: "The row-budget bound for denominators of projections onto lift spaces"
status: draft
source:
  kind: note
depends_on: [grh_norm_gram_det_le_of_operators, grh_hecke_poly_on_forms_eq_smul, grh_tuple_proj_eq_self_of_mem_range, grh_le_of_isotypic_mem, grh_isotypic_is_eigenform, grh_attached_gal_rep, grh_exists_base_level, grh_eventually_exists_is_lattice_in, grh_exists_cyc_char_pow_sub_one_dvd, grh_exists_is_prime_triangle, grh_algebra_map_mem_cyclo_field, grh_nat_lt_of_has_log_bound, grh_nat_le_of_has_log_bound, grh_exists_eventually_no_eigenvalue_one, grh_eventually_most_frobenii, grh_eventually_hecke_poly_eq_string_mul, grh_chi_one_inv_spec, grh_ribet_columns, grh_weyl_gauge_le_one_iff, grh_range_tuple_proj_mem_invt_submodule, grh_is_symmetric_tuple_proj, grh_has_hecke_poly_at_of_mem_eigenforms_at, grh_is_spherical_with_of_hecke_split, grh_eval_hecke_poly, grh_is_root_hecke_string, grh_card_class_aut_dvd_chosen_group_order, grh_level_of_le_kf, grh_weyl_gauge_le_one_of_integral_above, grh_gap_exists_diag_op_mem_ell_integral_forms, grh_is_apt_card_le, grh_norm_inner_le_one, grh_charpoly_eq_mul_of_trace_pow_add, grh_cyc_char_eq_one_of_mem_inertia_above, grh_dvd_iff_ell_val_le, grh_ell_val_le_iff, grh_eventually_not_mem_star_not_mem, grh_frequently_is_split_not_mem_places, grh_hecke_poly_on_forms_comm, grh_norm_eq_one_of_continuous, grh_orthogonal_mem_invt_submodule_hecke, grh_tuple_idem_orthogonal, grh_forms_of_level_finite_dim, grh_places_dividing_union_subset_bad_places, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_gap_charpoly_mem_hecke_algebra, grh_has_log_upper_of_le, grh_exists_local_artin_eq, grh_artin_at_eq_of_local_artin_eq, grh_artin_map_loc_idele, grh_adelic_cutoff_finite_volume_level, grh_alg_hecke_char_continuous_avatar, grh_card_infinite_place_e, grh_forms_of_level_le_level_space, grh_gap_inst_weil_data_e, grh_gf_ext, grh_is_open_int_gl, grh_is_open_level_of, grh_is_split_of_q_prime, grh_isotypic_mem_iff_eventually]
uses_definitions: [grh_data_2, grh_the_prime, grh_padic_iso, grh_data_twist, grh_is_aux_twist, grh_bad_places, grh_crude_unit, grh_aux_pair_2, grh_tuple_proj, grh_is_apt, grh_aux_pair_lifts, grh_has_row, grh_selmer_length_le, grh_row_budget, grh_denominator_le, grh_to_smooth_form, grh_chosen_group_order, grh_hecke_poly_on_forms, grh_isotypic_2, grh_std_space_2, grh_aux_pair_det_exp, grh_normalised_rep, grh_isotypic_gal_rep, grh_is_row_2, grh_rank_diff, grh_ribet_normaliser, grh_chi_one_inv, grh_ell_val, grh_frob_value, grh_aux_pair_kappa, grh_test_value, grh_at_unif, grh_parameters_2, grh_inv_avatar, grh_chosen_gl, grh_form_v, grh_is_auxiliary, grh_ell_integral_forms, grh_is_labelled_column, grh_twisted_label, grh_places_above_g, grh_most_frobenii, grh_has_root_string, grh_most_frobenii_at, grh_cyclo_conductor, grh_is_trace_ideal, grh_is_ribet_element, grh_aux_pair_a, grh_group_alg_action, grh_int_qp_bar, grh_base_level, grh_forms_of_level, grh_formalization_conventions, grh_parameters_c, grh_is_from_u1, grh_af, grh_attached, grh_aut_char, grh_avatar, grh_chosen_level, grh_cm_type_2, grh_component_on, grh_data_e, grh_data_n1, grh_data_tame_char, grh_eigenforms_at, grh_embedded_number_field, grh_gf, grh_has_finite_type, grh_hecke_eigenvalues, grh_hecke_poly_2, grh_inertia_group, grh_integral_forms, grh_integral_forms_at, grh_is_level_2, grh_kf, grh_loc_int_2, grh_num_inf_places, grh_parameters_e, grh_reduce_at_2, grh_rep_off, grh_res_field, grh_smooth_form, grh_space_form_translation, grh_space_forms, grh_splitting_char, grh_stably_unram, grh_std_tableau, grh_tower_deg, grh_u_cut_at, grh_upsilon_u1, grh_weight_rep, grh_weil_data, grh_weyl_index, grh_weyl_index_fam, grh_fin_place_q, grh_abs_gal, grh_is_eigenform, grh_std_emb_fin, grh_std_rat_points, grh_ell_adic_integers]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "denominatorLe_rowBudget"
  module: "New.Selmer.DenominatorBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DenominatorBound.lean"
  lines: "47-166"
  statement_hash: "b08631e24f83"
  proof_hash: "d0073cd5e5f2"
---

## Statement

Let $`P`$ be a parameter object, let $`D`$ be data over $`P`$, and put $`K=E_D`$. Let $`\ell\in\mathbb N`$ be prime, let $`\iota_\ell:\mathbb C\simeq\overline{\mathbb Q}_\ell`$ be the chosen ring isomorphism at $`\ell`$, and let $`\vartheta\in \mathrm{Twist}`$ be a twist of $`D`$ with place set $`Q`$. Set $`\psi=\psi_{\vartheta,\iota_\ell}`$, the $`\ell`$-adic avatar of the base change of $`\vartheta^{-1}`$, $`\beta=B_{\mathrm{row}}(D,\ell)`$ and $`m_0=\lfloor r_D\,\beta\rfloor+1`$, where the floor of this nonnegative real number is taken in $`\mathbb N`$. Assume the auxiliary-twist condition holds for $`(\mathrm{Bad}(D,\ell),Q,\psi,\mathrm{cr}(\ell,D))`$.

Let $`r,n`$ be finite index types, let $`O`$ be an auxiliary pair over $`K`$ indexed by $`r,n`$, let $`E\in\mathbb C[\mathcal G_O^{\mathrm{ch}}(r)]`$, and let $`Z`$ be a complex subspace of $`\mathcal F_V(O)`$. Write $`P_c=e^{\mathrm{pr}}(O,c)`$ and $`A_E=\widetilde{\rho}_O(E)`$. Assume $`Z`$ is contained in the complex span of the elements $`y\in Z`$ satisfying both conditions below.

- There is a tuple $`c=(c_i)_{i\in I_{\mathrm{ch}}(O)}`$ with $`c_i\in k_{w^{\mathrm{ch}}(i)}[X]`$, where $`k_w`$ denotes the residue field at a finite place $`w`$, such that $`y\in\mathrm{ran}P_c`$, the aptness condition on $`(O,c,\vartheta)`$ holds, and $`\mathrm{ran}P_c\subseteq\mathrm{ran} A_E`$.
- There is a function $`z:\Sigma_f(K)\to\mathbb N\to\mathbb C`$ such that the spherical Hecke condition for $`O`$ at $`(y,z)`$ holds and there exist a representation $`R:\mathrm{gal\,rep}(\ell,K,r)`$ and a pair $`V:\mathcal{AP}(K,r,n)`$ with the compatible-row condition on $`(V,z,R)`$ and $`\mu_O=\mu_V\,\vartheta_{\mathrm{aut}}`$, where $`\mu_O`$ and $`\mu_V`$ are the norm-one characters of the pairs and $`\vartheta_{\mathrm{aut}}`$ is the underlying automorphic character of $`\vartheta`$, for which there exist $`\gamma\in\mathrm{Gal}(\Omega/K)`$ and $`s\in\mathcal O_{\overline{\mathbb Q}_\ell}`$ satisfying the normalized Selmer length bound at $`(\psi,R,Q,m_0,\gamma,s)`$.

Then the determinantal denominator bound for $`(\iota_\ell,O,E,Z,\beta\log\ell)`$ holds. Explicitly, for every $`d\in\mathbb N`$ with $`\dim_{\mathbb C}Z=d`$ and every two families $`(y_a)_{a\in\mathrm{Fin}d}`$ and $`(y'_b)_{b\in\mathrm{Fin}d}`$ in $`\mathcal F_V(O)`$, suppose each $`y_a`$ is integral at every $`\ell`$-adic place of $`\mathbb C`$. Here a place is a ring homomorphism $`\mathbb C\to\mathbb C_\ell`$, and integrality means that the Weyl gauge is at most one at every argument. Suppose each $`y'_b`$ is integral at the place $`\widehat\iota_\ell`$ obtained by composing $`\iota_\ell`$ with the inclusion into $`\mathbb C_\ell`$. Also suppose that for every split finite place $`w`$ outside the conjugation closure of $`\Sigma_O`$, each $`y'_b`$ is orthogonal to

```math
\mathrm{ran} A_E\cap\ker H_w(X_O(w))\cap Z^\perp,
```

where $`H_w(X)=H_{O,w}(X)`$ is the value at $`X`$ of the Hecke polynomial operator $`\bigl((a,b,z)\mapsto H_{O,w}(z)\bigr)`$ on the auxiliary form space of $`O`$ at $`w`$ with the given eligibility witnesses. Writing $`\mathrm{pr}_Z`$ for orthogonal projection onto $`Z`$, one has

```math
\left\|\iota_\ell\!\left(\det\bigl[\langle y_a,\mathrm{pr}_Z y'_b\rangle\bigr]_{a,b\in\mathrm{Fin}d}\right)\right\|_\ell
\le \exp\bigl(d\,|r|\,\beta\log\ell\bigr).
```

## Proof

Let $`A`$ be the set of generators specified in the hypothesis, and write $`j`$ for the linear inclusion of level forms into the smooth form space for $`I_{\bullet}(K,n)`$ of weight $`(\kappa_O,e_O)`$ described in [Definition A.161](../definitions/grh_integral_forms_at.md), where $`\kappa_O`$ is the mixed weight of $`O`$ ([Mixed weight of an auxiliary pair](../definitions/grh_aux_pair_kappa.md)). Set $`C={\#\mathcal G_{rt}}`$, $`t=\Delta_O=|n|-|r|`$, and $`\lambda=|r|\beta\log\ell`$.

By the definition of $`C`$, the group counted is the product, over the tagged chosen places $`(i,w)`$ with $`i\in\{0,1\}`$, of $`\mathrm{GL}_{r_Dt_{\mathrm{aux},D}}(k_w)`$ ([Definition A.384](../definitions/grh_chosen_group_order.md), [Definition A.385](../definitions/grh_chosen_level.md)). For each fixed $`i`$, the underlying prime ideal $`\mathfrak p_w`$ contains the rational prime $`g_i=\mathbf g_D(i)`$ ([Definition A.373](../definitions/grh_data_2.md)). The additive group of $`\mathcal O_K`$ is finite free over $`\mathbb Z`$, so $`\mathcal O_K/g_i\mathcal O_K`$ is finite. Prime ideals containing $`g_i`$ correspond to prime ideals of this quotient, of which there are finitely many. Thus the tagged index set is finite. For each such $`w`$, $`k_w\cong\mathcal O_K/\mathfrak p_w`$ is a quotient of $`\mathcal O_K/g_i\mathcal O_K`$ and is finite. The residue-field identification holds because localizing at $`\mathfrak p_w`$ and completing leave the residue field unchanged ([Residue field at a finite place of a number field](../definitions/grh_res_field.md), [Definition A.106](../definitions/grh_fin_place_q.md)). Each general linear group in the product is finite, and the product contains the identity tuple. Hence $`C`$ is a positive integer.

Since $`D`$ is admissible over $`P`$, its tower exponent $`s_D`$ is a natural number and $`K=E_D=E(P,s_D)`$ ([Definition A.373](../definitions/grh_data_2.md), [Definition A.351](../definitions/grh_data_e.md), [Definition A.367](../definitions/grh_parameters_e.md)). Use its prescribed CM type and its fixed embedding in $`\Omega`$ ([Definition A.96](../definitions/grh_cm_type_2.md), [Definition A.534](../definitions/grh_abs_gal.md), [Number field with a chosen embedding into a fixed algebraic closure of the rationals](../definitions/grh_embedded_number_field.md)). Fix the prescribed cyclotomic Weil datum $`\mathcal W_K`$ for $`(P,s_D)`$ and this CM type ([Weil data](grh_gap_inst_weil_data_e.md)). This supplies the primitive $`5040`$th root of unity required for stable unramifiedness ([Definition A.85](../definitions/grh_weil_data.md), [Definition A.111](../definitions/grh_stably_unram.md)).

Use this same datum throughout. In particular, if $`\upsilon`$ is its splitting character and $`\upsilon_{U(1)}`$ its restriction to the norm-one ideles, the source character $`a_O`$ in the lift polynomial is the specified power of $`\upsilon_{U(1)}`$. The lift polynomial also uses $`\upsilon_{U(1)}`$ in its target character. The algebraic character of $`(a_O^{-1})^{\mathrm{alg}}_{-|r|,0}`$ and its $`\ell`$-adic avatar $`\chi_{O,\ell}^{-1}`$ use that same $`\upsilon`$ and $`a_O`$ ([Splitting character of a CM number field](../definitions/grh_splitting_char.md), [Restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md), [Definition A.414](../definitions/grh_aux_pair_a.md), [Definition A.419](../definitions/grh_aux_pair_lifts.md), [Definition A.513](../definitions/grh_chi_one_inv.md)).

The inequality $`|r|<|n|`$ is part of the definition of an auxiliary pair. Since $`A\subseteq Z`$, the spanning hypothesis gives $`\mathrm{span}_{\mathbb C}A=Z`$. The lift condition [Definition A.419](../definitions/grh_aux_pair_lifts.md) supplies sphericality and scalar Hecke-polynomial action on each generator at every place where $`H_w(X)`$ is defined. By [Lemma A.417](grh_hecke_poly_on_forms_eq_smul.md), every $`H_w(X)`$ acts by a scalar on each generator. Thus the span of any subset of $`A`$ is invariant under these operators, including $`Z`$ and the individual generator lines.

Fix the two families in the statement and put $`u_b=\mathrm{pr}_Z y'_b`$ and $`\eta_a(v)=\langle y_a,v\rangle`$. Apply [Lemma A.505](grh_norm_gram_det_le_of_operators.md) with $`j`$, the vectors $`u_b\in Z`$, the linear functionals $`\eta_a`$, the multiplier $`C^3\in\overline{\mathbb Q}_\ell`$, and the exponent parameter $`\lambda`$. For each nonzero $`p\in A`$, the lemma asks for a linear map $`G`$ into the smooth form space with three properties. For every $`v\in A`$, the vector $`Gv`$ is a scalar multiple of $`j(v)`$. For every $`L\in\mathbb C`$ with $`Gp=Lj(p)`$, one has $`\|C^3\iota_\ell(L)\|_\ell\ge e^{-\lambda}`$. For every $`a,b`$ and $`v\in Z`$ with $`j(v)=G u_b`$, one has $`\|C^3\iota_\ell(\eta_a(v))\|_\ell\le1`$.

Fix such a $`p`$ and choose its label $`c`$. This gives the aptness condition on $`(O,c,\vartheta)`$ and $`\mathrm{ran}P_c\subseteq\mathrm{ran} A_E`$. If $`v\in A`$, choose a label $`c'`$ with $`v\in\mathrm{ran}P_{c'}`$. The tuple idempotents are orthogonal by [Lemma A.182](grh_tuple_idem_orthogonal.md), and their group-algebra actions preserve their products. Since $`P_{c'}v=v`$ ([Lemma A.528](grh_tuple_proj_eq_self_of_mem_range.md)), a nonzero $`P_cv`$ forces $`c'=c`$ and $`P_cv=v`$. In this case $`j(v)`$ is nonzero and belongs to an isotypic component. Indeed, if the invariant line $`\mathbb C v`$ had no vector with nonzero smooth image in an isotypic component, [Lemma A.510](grh_le_of_isotypic_mem.md) would put that line in $`\ker P_c`$. A vector on the line with nonzero smooth image is a nonzero multiple of $`v`$, so its isotypic component contains $`j(v)`$. Since $`p\in\mathrm{ran} P_c`$ and $`p\ne 0`$, we have $`P_cp=p\ne 0`$, so $`j(p)\ne 0`$ and $`j(p)`$ lies in an isotypic component $`x_0`$. Let $`\mathcal X_*`$ be the set of components containing $`j(v)\ne0`$ for some $`v\in A`$.

Write $`\mu=\vartheta_{\mathrm{aut}}`$ and denote the residue characters of $`\vartheta`$ by $`(\xi_w)_w`$. The data $`(\mu,Q,(\xi_w)_w)`$ define a tame character $`\vartheta^{\mathrm{tame}}\in\mathrm{Tame}(D)`$. Indeed, the twist provides the continuous automorphic character $`\mu`$, the finite set $`Q`$, and the residue characters with the weight-zero product formula. It gives $`\xi_w=1`$ outside $`Q`$, excludes $`\bar w`$ from $`Q`$ for each $`w\in Q`$, and gives $`\gcd(gN,\prod_{w\in Q}q_w)=1`$, with $`g`$ and $`N`$ from the twist definition. These are the tame-character requirements ([Definition A.308](../definitions/grh_data_twist.md), [Weight-zero automorphic characters with prescribed tame support](../definitions/grh_data_tame_char.md)). In particular $`(\vartheta^{\mathrm{tame}})_{\mathrm{aut}}=\vartheta_{\mathrm{aut}}`$. Its inverse base-change avatar is $`\psi`$, since both avatars use the inverse of this same automorphic character and the same $`\iota_\ell`$ (The $`\ell`$-adic avatar of the base change of the inverse of the character underlying $`\vartheta`$ [↗](../definitions/grh_inv_avatar.md)).

Write $`G_K=\mathrm{Gal}(\Omega/K)`$, $`F=\overline{\mathbb Q}_\ell`$, $`\mathcal O=\mathcal O_F`$, and let $`N_x`$ be the twist, by the normalizing character of $`O`$, of the chosen $`\ell`$-adic Galois representation of $`x`$. For each $`x\in\mathcal X_*`$ choose a witnessing generator and the corresponding lift and row witnesses. The first clause of the compatible-row condition gives a type $`J_x`$ with the row conditions on $`(D,t,J_x,R_x)`$, since the auxiliary pairs have the same index types and hence the same rank difference. Write $`\gamma_x,s_x`$ for the witnesses to the normalized Selmer length bound for $`R_x`$.

For the witnessing generator $`v`$ and its lift and row witnesses $`z,V,R_x`$, the nonzero smooth image $`j(v)\in x`$ gives the eigenform condition for $`v`$ with the chosen Hecke polynomial family of $`x`$ by [Lemma A.190](grh_isotypic_is_eigenform.md) and [Definition A.289](../definitions/grh_is_eigenform.md). Since $`|r|<|n|`$, the index type $`n`$ is nonempty, and $`I_{\bullet}(K,n)`$ is standard, with identity matrix, identity adelic point and all signs $`+1`$ ([Definition A.121](../definitions/grh_std_space_2.md)). Apply [Lemma A.192](grh_attached_gal_rep.md) to $`j(v)`$ with the chosen embedding of $`K`$ into $`\Omega`$ and the fixed $`\mathcal W_K`$. It gives the attachment predicate for the chosen $`\rho_x`$ and the same polynomial family in the sense of [Definition A.220](../definitions/grh_attached.md).

Apply the second clause of $`\mathrm{has\,row}(V,z,R_x)`$ with the tame character $`\vartheta^{\mathrm{tame}}`$, the auxiliary pair $`O`$, the form $`v`$, this polynomial family, and this attached representation ([Definition A.525](../definitions/grh_has_row.md)). The lift hypothesis is the one for $`v`$ on $`O`$. The required character identity is $`\mu_O=\mu_V(\vartheta^{\mathrm{tame}})_{\mathrm{aut}}`$, which is the identity in the generator hypothesis.

The normalized representation in this application is $`N_x(g)=\chi_{O,\ell}^{-1}(g)\rho_x(g)`$ with the character from the fixed $`\mathcal W_K`$ ([Definition A.515](../definitions/grh_normalised_rep.md), [Definition A.513](../definitions/grh_chi_one_inv.md)). The avatar of the inverse base change of the tame twist is $`\psi`$. With $`\chi`$ the inverse $`\ell`$-adic cyclotomic character of $`G_K`$ with values in $`F`$, this gives, for every $`g\in G_K`$,

```math
\mathrm{tr} N_x(g)=\psi(g)\mathrm{tr} R_x(g)+\sum_{e=0}^{t-1}\chi(g)^e.
```

Put $`T_x(g)=\psi(g)R_x(g)`$. Applying the trace identity at $`g^m`$ for every $`m\in\mathbb N`$ gives the power-trace identities for $`N_x(g)`$, $`T_x(g)`$, and the scalars $`\chi(g)^e`$, by multiplicativity. Now [Lemma A.196](grh_charpoly_eq_mul_of_trace_pow_add.md) gives

```math
\mathrm{charpoly}(N_x(g))=\mathrm{charpoly}(T_x(g))\prod_{e=0}^{t-1}(X-\chi(g)^e).
```

Write $`\mathrm{Forms}(V,\kappa)`$ for the submodule of $`\ell`$-integral smooth forms on $`V=I_{\bullet}(K,n)`$ of weight $`\kappa=(\kappa_O,e_O)`$, using $`\iota_\ell`$ for integrality. Since $`n`$ is nonempty, apply [Lemma A.551](grh_exists_base_level.md) to the chosen apt label and the auxiliary-set condition in the auxiliary-twist hypothesis. It supplies a base level $`B`$ with group-order parameter $`C`$ and a common column type. It places $`j(\mathrm{ran}P_c)`$ in $`\mathrm{Forms}_B(\varnothing)`$ and gives $`Cj(P_cv)\in \mathrm{Forms}(V,\kappa)`$ whenever $`j(v)\in \mathrm{Forms}(V,\kappa)`$.

For each finite family $`L`$ of added places outside $`\mathrm{Bad}(D,\ell)`$ and each $`x\in \mathrm{Eig}_B(L)`$, it gives the labelled-column conditions on $`N_x`$ with labels $`\mathrm{twisted\,label}(O,c,i)(X-1)^t`$ and the union of the conjugation closures of $`Q`$ and the added places as the allowed places. It also gives

```math
(N_x(g)-\psi(g)I)(N_x(g)-I)=0
```

on inertia above the conjugation closure of $`Q`$.

Since $`p\in\mathrm{ran} P_c`$ and $`j(p)\ne 0`$, item 1 of [Lemma A.551](grh_exists_base_level.md) gives $`f_0:=j(p)\in\mathrm{Forms}_B(\varnothing)`$ with $`f_0\ne 0`$. Hence $`f_0`$ witnesses $`x_0\in Y_0:=\mathrm{Eig}_B(\varnothing)`$ in the sense of the same lemma. We next prove that $`\mathrm{Eig}_B(L')`$ is finite for every finite index set $`I'`$ and every family $`L':I'\to\Sigma_f(K)`$.

Write $`G_f=G_f(K,n)`$ ([The finite adelic unitary group of a CM field](../definitions/grh_gf.md)), $`K_0=K_f(K,n)=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_K)`$ ([Definition A.132](../definitions/grh_kf.md)), and $`\Gamma_f=\{\gamma_f:\gamma\in U(I_n)(K)\}`$ ([Definitions A.122](../definitions/grh_std_emb_fin.md) and [A.123](../definitions/grh_std_rat_points.md)). Here $`V=I_{\bullet}(K,n)`$ has matrix $`I_n`$, adelic point $`1`$, and all signs $`+1`$ by [Definition A.121](../definitions/grh_std_space_2.md).

By [Definition A.166](../definitions/grh_base_level.md), the base level $`B`$ for $`(V,\kappa,C)`$ provides a finite set $`S_B\subseteq\Sigma_f(K)`$, the component cutoff $`c_{S_B}:G_f\to G_f`$ retaining components on $`T_B:=S_B\cup\overline{S_B}`$ and setting all other components to $`I_n`$ ([Component cutoff on the finite adelic unitary group](../definitions/grh_component_on.md)), the action $`\pi_{S_B}(g)=R(c_{S_B}(g))`$ where $`R`$ is right translation on $`\mathcal A_\kappa(V)`$ (Right translation on algebraic modular forms of weight $`\kappa`$ [↗](../definitions/grh_space_form_translation.md)), a complex subspace $`Y_B\subseteq\mathcal A_\kappa(V)`$, an open subgroup $`K_B\le G_f`$, and a unital monoid homomorphism $`\chi_B:K_B\to(\mathbb C,\cdot,1)`$ satisfying

```math
Y_B\subseteq\{f\in\mathcal A_\kappa(V)\mid \forall k\in K_B,\ \pi_{S_B}(k)f=\chi_B(k)f\}.
```

Because $`K_B`$ is a group, every $`\chi_B(k)`$ has inverse $`\chi_B(k^{-1})`$, so $`\ker\chi_B=\{k\in K_B\mid \chi_B(k)=1\}`$ is a subgroup of $`K_B`$ and hence of $`G_f`$. By [Forms in the base-level subspace fixed by principal congruence components away from the designated places](../definitions/grh_forms_of_level.md) (and [Right-translation invariance of base-level forms](grh_forms_of_level_le_level_space.md)), $`\mathrm{Forms}_B(\varnothing)\subseteq Y_B\subseteq\mathcal A_\kappa(V)`$.

Since $`f_0\in\mathrm{Forms}_B(\varnothing)`$ is nonzero, choose $`h_0\in G_f`$ with $`f_0(h_0)\ne 0`$ in the Weyl coordinate space $`W_\kappa=\mathbb C^{I_{n,\kappa_O}}`$ (Algebraic modular forms of weight $`\kappa`$ on a definite unitary space [↗](../definitions/grh_space_forms.md)). By Algebraic modular forms of weight $`\kappa`$ on a definite unitary space [↗](../definitions/grh_space_forms.md) and [Smooth equivariant forms](../definitions/grh_smooth_form.md), the right stabilizer

```math
U_0=\{k\in G_f\mid f_0(gk)=f_0(g)\ \text{for every }g\in G_f\}
```

is an open subgroup of $`G_f`$. Let $`e_{T_B}\in\mathbb A_{K,f}`$ be the self-adjoint idempotent with component $`1`$ at places in $`T_B`$ and $`0`$ elsewhere. By [Component cutoff on the finite adelic unitary group](../definitions/grh_component_on.md) and [Cutoff endomorphism of the unitary group at a self-adjoint idempotent](../definitions/grh_u_cut_at.md), $`c_{S_B}`$ is a group endomorphism of $`G_f`$ given by $`c_{S_B}(g)=e_{T_B}g+(1-e_{T_B})I_n`$ with inverse $`c_{S_B}(g)^{-1}=e_{T_B}g^{-1}+(1-e_{T_B})I_n`$.

The ring $`\mathbb A_{K,f}`$ carries the restricted-product topology with continuous ring operations ([Definition A.98](../definitions/grh_af.md) and [Lemma A.148](grh_is_open_level_of.md)). For $`c\in\{0,1\}`$, the preimage of a basic open set $`\prod_{w'\in F_1}U_{w'}\times\prod_{w'\notin F_1}\mathcal O_{K_{w'}}`$ under $`x\mapsto e_{T_B}x+(1-e_{T_B})c`$ is either empty or cut out by $`x_{w'}\in U_{w'}`$ for $`w'\in F_1\cap T_B`$ and $`x_{w'}\in\mathcal O_{K_{w'}}`$ for $`w'\in T_B\setminus F_1`$. This preimage is open in the restricted product because each $`\mathcal O_{K_{w'}}`$ is open in $`K_{w'}`$ ([Definitions A.98](../definitions/grh_af.md) and [A.105](../definitions/grh_loc_int_2.md)). The topology of $`G_f\subseteq\mathrm{GL}_n(\mathbb A_{K,f})`$ is induced by $`g\mapsto(g,g^{-1})`$ into $`M_n(\mathbb A_{K,f})\times M_n(\mathbb A_{K,f})`$ ([Lemma A.148](grh_is_open_level_of.md), [Openness of the general linear subgroup over an open subring](grh_is_open_int_gl.md), and [The finite adelic unitary group of a CM field](../definitions/grh_gf.md)). Thus the formulas for $`c_{S_B}(g)`$ and $`c_{S_B}(g)^{-1}`$ show that $`c_{S_B}:G_f\to G_f`$ is continuous. Hence $`U_1:=K_B\cap c_{S_B}^{-1}(U_0)`$ is an open subgroup of $`G_f`$ contained in $`K_B`$. For every $`k\in U_1`$, since $`f_0\in Y_B`$ and $`c_{S_B}(k)\in U_0`$,

```math
\chi_B(k)f_0(h_0)=(\pi_{S_B}(k)f_0)(h_0)=f_0\bigl(h_0 c_{S_B}(k)\bigr)=f_0(h_0).
```

Since $`f_0(h_0)\ne 0`$, this forces $`\chi_B(k)=1`$, so $`U_1\subseteq\ker\chi_B`$. As a subgroup of $`G_f`$ containing the open subgroup $`U_1`$, $`\ker\chi_B=\bigcup_{k\in\ker\chi_B}kU_1`$ is open in $`G_f`$ (left translations being homeomorphisms in the topological group $`G_f`$, [The finite adelic unitary group of a CM field](../definitions/grh_gf.md), and [Lemma A.148](grh_is_open_level_of.md)).

Now fix a finite index set $`I'`$ and a map $`L':I'\to\Sigma_f(K)`$. Let $`K(L')=K^{\mathrm{cong}}(L',\{1\})=\{k\in K_0\mid \mathrm{red}_{L'(i)}(k)=1\text{ for all }i\in I'\}`$ ([Forms in the base-level subspace fixed by principal congruence components away from the designated places](../definitions/grh_forms_of_level.md), with $`K(\varnothing)=K_0`$). Here $`\mathrm{red}_w`$ is component reduction ([Definition A.108](../definitions/grh_reduce_at_2.md)). By [Lemma A.148](grh_is_open_level_of.md) applied to $`\varnothing`$ and to $`L'`$ and [Lemma A.147](grh_level_of_le_kf.md), both $`K_0`$ and $`K(L')`$ are open subgroups of $`G_f`$ with $`K(L')\le K_0`$ (see also [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) (7)). Set

```math
K_{L'}:=\ker(\chi_B)\cap K_0\cap K(L')\le G_f.
```

Then $`K_{L'}`$ is an open subgroup of $`G_f`$ contained in $`K_0`$, hence a level subgroup in the sense of [Definition A.137](../definitions/grh_is_level_2.md). Let $`f\in\mathrm{Forms}_B(L')`$ and $`k\in K_{L'}`$, and let $`k_{\mathrm{off}}`$ be the component cutoff of $`k`$ away from $`T_B=S_B\cup\overline{S_B}`$ ([Forms in the base-level subspace fixed by principal congruence components away from the designated places](../definitions/grh_forms_of_level.md), [Right translation away from the base-level places and their conjugates](../definitions/grh_rep_off.md)). At every finite place $`w'\in\Sigma_f(K)`$, $`(c_{S_B}(k))_{w'}`$ equals $`k_{w'}`$ for $`w'\in T_B`$ and $`I_n`$ for $`w'\notin T_B`$, whereas $`(k_{\mathrm{off}})_{w'}`$ equals $`I_n`$ for $`w'\in T_B`$ and $`k_{w'}`$ for $`w'\notin T_B`$ ([Component cutoff on the finite adelic unitary group](../definitions/grh_component_on.md), [Right translation away from the base-level places and their conjugates](../definitions/grh_rep_off.md)). Since multiplication in $`G_f`$ is componentwise ([Definition A.98](../definitions/grh_af.md)), $`(c_{S_B}(k)k_{\mathrm{off}})_{w'}=k_{w'}`$ for all $`w'`$, so $`k=c_{S_B}(k)k_{\mathrm{off}}`$ by [Extensionality for the finite adelic unitary group](grh_gf_ext.md).

Since $`k\in K(L')`$ and $`f\in\mathrm{Forms}_B(L')`$, we have $`f(hk_{\mathrm{off}})=f(h)`$ for all $`h\in G_f`$ ([Forms in the base-level subspace fixed by principal congruence components away from the designated places](../definitions/grh_forms_of_level.md)). Since $`f\in\mathrm{Forms}_B(L')\subseteq Y_B`$ and $`k\in\ker\chi_B\subseteq K_B`$, we also have $`f(gc_{S_B}(k))=(\pi_{S_B}(k)f)(g)=\chi_B(k)f(g)=f(g)`$ for all $`g\in G_f`$ ([Definition A.166](../definitions/grh_base_level.md)). Taking $`h=gc_{S_B}(k)`$ yields

```math
f(gk)=f\bigl(gc_{S_B}(k)k_{\mathrm{off}}\bigr)=f\bigl(gc_{S_B}(k)\bigr)=f(g)\qquad(g\in G_f).
```

Thus $`K_{L'}`$ is a common open right stabilizer for $`\mathrm{Forms}_B(L')`$.

Because $`V=I_{\bullet}(K,n)`$ has all signs $`+1`$ ([Definition A.121](../definitions/grh_std_space_2.md)) and $`K_{L'}\le K_0`$ is open in $`G_f`$, part 6 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) shows that $`(\Gamma_f,K_{L'})`$ has finite type ([Finiteness conditions for a double-coset space](../definitions/grh_has_finite_type.md)). In particular, the double-coset set $`\Xi_{L'}:=\Gamma_f\backslash G_f/K_{L'}`$ is finite. Choose a representative $`g_\xi\in G_f`$ for each $`\xi\in\Xi_{L'}`$, and define the $`\mathbb C`$-linear evaluation map

```math
\mathrm{ev}_{L'}:\mathrm{Forms}_B(L')\longrightarrow\prod_{\xi\in\Xi_{L'}}W_\kappa,\qquad f\longmapsto\bigl(f(g_\xi)\bigr)_{\xi\in\Xi_{L'}}.
```

Every $`g\in G_f`$ factors as $`g=\gamma_f g_\xi k`$ with $`\gamma\in U(I_n)(K)`$, $`\xi\in\Xi_{L'}`$, and $`k\in K_{L'}`$. If $`\mathrm{ev}_{L'}(f)=0`$, then right $`K_{L'}`$-invariance and left $`\Gamma_f`$-equivariance for the weight representation $`\rho_\kappa`$ (Algebraic modular forms of weight $`\kappa`$ on a definite unitary space [↗](../definitions/grh_space_forms.md), [Weight representation of the rational unitary group](../definitions/grh_weight_rep.md)) give

```math
f(g)=f(\gamma_f g_\xi k)=f(\gamma_f g_\xi)=\rho_\kappa^V(\gamma)\bigl(f(g_\xi)\bigr)=0,
```

so $`\mathrm{ev}_{L'}`$ is injective. By [Families of chosen standard fillings over places with a common row type](../definitions/grh_weyl_index.md) and [Families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md), $`I_{n,\kappa_O}=\prod_{\tau\in V^\infty(K)}\mathcal T^{\mathrm{std}}(n,|n|,\kappa_O(\tau))`$, where $`V^\infty(K)`$ is finite ([Definition A.35](../definitions/grh_num_inf_places.md) and [Lemma A.368](grh_card_infinite_place_e.md)) and each $`\mathcal T^{\mathrm{std}}(n,|n|,\kappa_O(\tau))`$ is finite ([Finite Type of Tableaux in the Chosen Standard Set](../definitions/grh_std_tableau.md)). Thus $`W_\kappa=\mathbb C^{I_{n,\kappa_O}}`$ is finite-dimensional over $`\mathbb C`$. Since $`\Xi_{L'}`$ is finite, $`\prod_{\xi\in\Xi_{L'}}W_\kappa`$ is finite-dimensional, and injectivity of $`\mathrm{ev}_{L'}`$ yields $`\dim_{\mathbb C}\mathrm{Forms}_B(L')<\infty`$.

Now let $`x_1,\ldots,x_m\in\mathrm{Eig}_B(L')`$ be pairwise distinct isotypic spaces ([Lemma A.551](grh_exists_base_level.md), [Definition A.188](../definitions/grh_isotypic_2.md)), and choose nonzero forms $`f_i\in x_i\cap\mathrm{Forms}_B(L')`$ for $`1\le i\le m`$. We claim that $`f_1,\ldots,f_m`$ are $`\mathbb C`$-linearly independent in $`\mathrm{Forms}_B(L')`$. Otherwise, choosing a nontrivial linear relation with the fewest nonzero summands and absorbing nonzero coefficients into $`v_a\in x_{i_a}\setminus\{0\}`$ (each $`x_{i_a}`$ being a complex subspace of $`\mathcal A_\kappa(V)`$), we obtain

```math
\sum_{a=1}^{k'}v_a=0\qquad\bigl(0\ne v_a\in x_{i_a},\ 1\le a\le k'\bigr)
```

with $`i_1,\ldots,i_{k'}\in\{1,\ldots,m\}`$ pairwise distinct and $`k'`$ minimal. Since $`v_1\ne 0`$, we have $`k'\ge 2`$. By [Definition A.188](../definitions/grh_isotypic_2.md) and [Chosen system of Hecke eigenvalues for an isotypic space](../definitions/grh_hecke_eigenvalues.md) ([Isotypic membership from local Hecke eigenconditions at almost all split places](grh_isotypic_mem_iff_eventually.md)), each $`x\in\mathrm{Isot}_\kappa(V)`$ carries a chosen eigenvalue system $`t_x:\Sigma_f(K)\to(\mathbb N\to\mathbb C)`$ such that $`f\in x`$ if and only if $`f\in\mathcal A_\kappa(V)_{w',t_x(w')}`$ for all but finitely many $`w'\in\Sigma_f(K)`$, where by [Definition A.186](../definitions/grh_eigenforms_at.md) $`\mathcal A_\kappa(V)_{w',t}=\mathcal A_\kappa(V)`$ when $`\overline{w'}=w'`$ and $`\mathcal A_\kappa(V)_{w',t}`$ consists of the forms spherical at $`w'`$ with $`T_{w',j'}f=t(j')f`$ for all $`j'\in\mathbb N`$ when $`\overline{w'}\ne w'`$.

For each $`1\le a\le k'`$, membership $`v_a\in x_{i_a}`$ gives a finite set $`F_a\subseteq\Sigma_f(K)`$ such that $`v_a\in\mathcal A_\kappa(V)_{w',t_{x_{i_a}}(w')}`$ for every $`w'\notin F_a`$. Set $`F_{\mathrm{exc}}=\bigcup_{a=1}^{k'}F_a`$, which is finite. There exists a split place $`w'\in\Sigma_f(K)\setminus F_{\mathrm{exc}}`$ with $`t_{x_{i_1}}(w')\ne t_{x_{i_{k'}}}(w')`$. Indeed, if the systems agreed at every such split place, then because $`\mathcal A_\kappa(V)_{w',t}=\mathcal A_\kappa(V)`$ at every nonsplit place, we would have $`\mathcal A_\kappa(V)_{w',t_{x_{i_1}}(w')}=\mathcal A_\kappa(V)_{w',t_{x_{i_{k'}}}(w')}`$ for every $`w'\notin F_{\mathrm{exc}}`$, which by finiteness of $`F_{\mathrm{exc}}`$ would force $`x_{i_1}=x_{i_{k'}}`$ as elements of $`\mathrm{Isot}_\kappa(V)`$, contradicting $`i_1\ne i_{k'}`$.

Pick $`j'\in\mathbb N`$ with $`t_{x_{i_1}}(w')(j')\ne t_{x_{i_{k'}}}(w')(j')`$. Since $`w'`$ is split and $`w'\notin F_{\mathrm{exc}}`$, we have $`T_{w',j'}v_a=t_{x_{i_a}}(w')(j')v_a`$ for every $`1\le a\le k'`$. Applying the linear operator $`T_{w',j'}-t_{x_{i_{k'}}}(w')(j')\,\mathrm{id}`$ to $`\sum_{a=1}^{k'}v_a=0`$ gives

```math
\sum_{a=1}^{k'-1}\bigl(t_{x_{i_a}}(w')(j')-t_{x_{i_{k'}}}(w')(j')\bigr)v_a=0.
```

The $`a=1`$ summand is nonzero because $`t_{x_{i_1}}(w')(j')\ne t_{x_{i_{k'}}}(w')(j')`$ and $`v_1\ne 0`$, and every nonzero summand still belongs to its corresponding $`x_{i_a}`$. Omitting zero summands gives a nontrivial relation with fewer than $`k'`$ nonzero summands, contradicting minimality of $`k'`$. Therefore $`f_1,\ldots,f_m`$ are linearly independent in $`\mathrm{Forms}_B(L')`$, so $`m\le\dim_{\mathbb C}\mathrm{Forms}_B(L')<\infty`$. Hence $`\mathrm{Eig}_B(L')`$ is finite for every finite family $`L':I'\to\Sigma_f(K)`$.

Taking $`I'=\varnothing`$ and $`L'`$ the empty family shows that $`Y_0=\mathrm{Eig}_B(\varnothing)`$ is finite (and contains $`x_0`$, witnessed by $`j(p)`$). For $`x\in Y_0`$, the column condition at the empty added level gives continuity of $`N_x`$. By [Lemma A.84](grh_eventually_exists_is_lattice_in.md), there is a stable integral lattice over a coefficient ring. The characteristic coefficients can be computed from that lattice, so all these coefficients have $`\ell`$-adic norm at most one. Let $`S_0\subseteq Y_0`$ consist of those $`x`$ for which $`\mathrm{charpoly}(N_x(g))`$ has root $`1`$ for every $`g\in G_K`$.

We will use a cofinite set of places off the base level. For each $`x\in Y_0`$, choose a basis of $`x\cap\mathrm{Forms}_B(\varnothing)`$, which is finite-dimensional by the evaluation argument. For each basis vector, [Isotypic membership from local Hecke eigenconditions at almost all split places](grh_isotypic_mem_iff_eventually.md) gives a finite exceptional set for membership in $`\mathcal A_\kappa(V)_{w,t_{x,w}}`$. Take the union over all these bases, over the finite set of base-level places and its conjugates, and over the places dividing $`\ell`$, which are finite by [Lemma A.195](grh_eventually_not_mem_star_not_mem.md). Outside this finite union, at any split $`w`$, linearity of the local eigenconditions gives the spherical Hecke eigenvalues $`t_{x,w}`$ for every form in $`x\cap\mathrm{Forms}_B(\varnothing)`$ and every $`x\in Y_0`$. This is the off-base-level property required in [diagonal integrality lemma](grh_gap_exists_diag_op_mem_ell_integral_forms.md).

By [Lemma A.537](grh_exists_cyc_char_pow_sub_one_dvd.md), choose $`h\le v_\ell(C)`$ (where $`v_\ell(C)`$ is the exponent of $`\ell`$ in the prime factorization of $`C`$) and $`g_*\in G_K`$ such that $`\ell\le({h_D}_2)^2`$ or $`h=0`$, and such that $`\chi_\ell(g_*)^a-1`$ divides $`\ell^h`$ for every natural number $`a`$ with $`0<a<t_{\mathrm{aux},D}`$, where $`\chi_\ell`$ is the $`\ell`$-adic cyclotomic character. Put $`a_*=g_*^{-1}`$ and $`k_0=m_0+{h_D}_2h`$. For a finitely supported $`\theta:G_K\to\mathbb N`$, define

```math
b_\theta(x)=\det\!\left((N_x(\gamma_{x_0}a_*)-I)-s_{x_0}(N_x(a_*)-I)+\ell^{k_0}\sum_g\theta(g)(N_x(g)-I)\right).
```

This is the Ribet normaliser ([Definition A.541](../definitions/grh_ribet_normaliser.md)) $`\mathsf r_{\gamma_{x_0},a_*}(s_{x_0},\ell^{k_0},\theta)`$ paired with $`g\mapsto N_x(g)-I`$, followed by the determinant. Choose $`\theta`$ so that $`b_\theta`$ is nonzero on $`Y_0\setminus S_0`$ by induction over this finite set. Start with $`\theta=0`$. At the next system $`x`$, choose $`g`$ with $`\det(N_x(g)-I)\ne0`$ and replace $`\theta`$ by $`\theta+m\delta_g`$. For each previously handled system the determinant polynomial in $`m`$ has a nonzero constant term. At $`x`$ its leading coefficient in degree $`|n|`$ is $`\ell^{k_0|n|}\det(N_x(g)-I)\ne0`$, by multilinearity. These finitely many nonzero polynomials exclude only finitely many natural numbers because $`F`$ has characteristic zero. Thus a natural number $`m`$ completes the induction step.

Write $`b=b_\theta`$. Take the product of $`X-b(x)`$ over $`x\in Y_0\setminus S_0`$ and clear denominators using that $`F`$ is the fraction field of $`\mathcal O`$. This gives $`P_b\in\mathcal O[X]`$ with $`P_b(b(x))=0`$ on $`Y_0\setminus S_0`$ and $`P_b(0)\ne0`$. For the empty set take $`P_b=1`$.

For the prime triangle, apply the scalar inertia property of rows to $`R_{x_0}`$ ([Definition A.524](../definitions/grh_is_row_2.md)). It gives a finite place $`v`$ above $`g_0`$ or $`g_1`$ with $`v\nmid\ell`$, a valuation subring $`A_v`$ of $`\Omega`$ lying over $`v`$, an element $`\delta_*\in I_{A_v}`$, and a scalar $`y\in F`$ with $`R_{x_0}(\delta_*)=yI`$ and

```math
\|(y^{\ell^\nu})^i-1\|_\ell=1\qquad(\nu\in\mathbb N,\ 1\le i\le4|r|+2).
```

By Finite places above $`\ell`$, $`g_0`$, or $`g_1`$ are bad places [↗](grh_places_dividing_union_subset_bad_places.md), $`v\in\mathrm{Bad}(D,\ell)`$. Put $`Q^*=Q\cup\bar Q`$. The auxiliary-set condition in [Definition A.521](../definitions/grh_is_aux_twist.md) excludes both $`Q`$ and $`\bar Q`$ from $`\mathrm{Bad}(D,\ell)`$, so $`v\notin Q^*`$. In particular neither $`v`$ nor $`\bar v`$ is in $`Q`$.

Since $`I_{A_v}`$ is a subgroup ([Definition A.206](../definitions/grh_inertia_group.md)), $`\delta_*^{-1}`$ also stabilizes $`A_v`$ and acts on its residue field by $`a\mapsto a=a^{q_v^0}`$. Apply [Realizing inverse Frobenius powers at a prescribed valuation](grh_exists_local_artin_eq.md) with exponent zero at $`A_v`$. It gives $`u\in K_v^\times`$ of multiplicative valuation $`1`$ with $`\mathrm{Art}_{K_v,A_v}(u)=[\delta_*]`$ in the topological abelianization of the decomposition group at $`A_v`$. Thus $`u`$ is a local unit.

Let $`x_v`$ be the finite idele with component $`u`$ at $`v`$ and $`1`$ elsewhere. By Artin compatibility at $`A_v`$, the local equality yields $`\mathrm{Art}_v(u)=[\delta_*]`$ in $`G_K^{\mathrm{ab}}`$ (Local Artin symbol at any place over $`w`$ determines the local Artin homomorphism in the abelianization [↗](grh_artin_at_eq_of_local_artin_eq.md)). Global compatibility for an idele supported at one place then gives $`\mathrm{Art}(x_v)=\mathrm{Art}_v(u)=[\delta_*]`$ ([The global Artin map on a finite idele supported at one place](grh_artin_map_loc_idele.md)).

The idele $`\bar x_v`$ is a local unit at every place and is $`1`$ away from $`\bar v`$, because conjugation identifies the local unit groups at conjugate places. Therefore $`x_v/\bar x_v`$ is a unit at every place and equals $`1`$ at every place of $`Q`$. For each required place of $`Q`$ the valuation of its component minus $`1`$ is consequently $`0<1`$. For the character $`\eta`$ supplied by the auxiliary-twist condition, Artin compatibility and the unit-component condition now give ([Continuous characters of the norm-one adeles trivial on diagonal field elements](../definitions/grh_aut_char.md), [Definition A.521](../definitions/grh_is_aux_twist.md))

```math
\psi(\delta_*)=\eta(x_v/\bar x_v)=1.
```

Since $`v\nmid\ell`$, [Lemma A.213](grh_cyc_char_eq_one_of_mem_inertia_above.md) also gives $`\chi_\ell(\delta_*)=1`$. The map $`T=T_{x_0}`$ is continuous by local constancy of $`\psi`$ and continuity of the row. For fixed $`\nu,g`$, the representation law and $`\psi(\delta_*)=1`$ yield $`T(\delta_*^{i\ell^\nu}g)=(y^{\ell^\nu})^i T(g)`$. Apply [Lemma A.535](grh_exists_eventually_no_eigenvalue_one.md) to this sequence in matrix size $`|r|`$, with scalar $`y^{\ell^\nu}`$. For some $`i\in\mathbb N`$,

```math
\bigl\|\mathrm{charpoly}(T(\phi))(1)\bigr\|_\ell\ge1
```

holds eventually in the neighborhood filter at $`\delta_*^{i\ell^\nu}g`$. For this $`i`$, the element $`\delta_*^i`$ has cyclotomic character one.

Let $`S_1`$ be the subset of $`S_0`$ consisting of $`x`$ whose normalized characteristic coefficients differ from those of $`x_0`$ by norm strictly less than one, for every $`g`$ and every coefficient index. For each $`x\in S_1`$, apply [Lemma A.538](grh_eventually_hecke_poly_eq_string_mul.md) to a nonzero base-level form in $`x`$. Its root and coefficient-integrality hypotheses hold by construction. Eventually along the filter of most Frobenius data $`\mathcal F_K`$, for a datum $`f`$ at a place $`w`$ with Frobenius $`g_f`$, the lemma gives the following implication for every $`U\in F[X]`$. If $`\|U(1)\|_\ell\ge1`$ and the coefficients of $`\mathrm{charpoly}(N_x(g_f))`$ differ by norm less than one from those of

```math
U\prod_{e=0}^{t-1}(X-\chi(g_f)^e),
```

then the Hecke polynomial of $`x`$ at $`w`$ has a root string with length $`t`$, ratio $`q_w=|k_w|`$, scale $`\iota_\ell^{-1}(\chi_{O,\ell}^{-1}(g_f))^{-1}`$, where $`\chi_{O,\ell}^{-1}`$ is the $`\ell`$-adic normalizing character of $`O`$, and quotient dividing the complex image of a polynomial $`e\in\mathcal O[X]`$ with $`e(1)=1`$.

Finiteness of $`S_1`$ (as a subset of the finite set $`Y_0`$) makes these conditions simultaneous along $`\mathcal F_K`$. [Lemmas A.195](grh_eventually_not_mem_star_not_mem.md) and [A.218](grh_eventually_most_frobenii.md) allow the additional requirements that $`w`$ and $`\bar w`$ avoid $`\mathrm{Bad}(D,\ell)`$, that $`w`$ is away from $`\ell`$, and that $`w`$ is outside the finite exceptional set for the off-base-level property established above. The prime-norm places in the Frobenius data are split by [A finite place of prime absolute norm is split](grh_is_split_of_q_prime.md). Let $`W`$ consist of the data satisfying all these requirements and the displayed lower bound for $`T`$ at their Frobenius element. Since the filter of most Frobenius data near a given automorphism is the infimum of $`\mathcal F_K`$ and the pullback of the neighborhood filter under the Frobenius map, for every $`\nu,g`$ the choice $`\delta=\delta_*^i`$ gives

```math
W\in\mathcal{F}^{\mathrm{loc}}(K,\delta^{\ell^\nu}g).
```

Apply [Lemma A.520](grh_exists_is_prime_triangle.md) with rank difference $`t`$, conductor $`N_1d_P`$, size parameter $`{h_D}_2`$, element $`g_*`$, and set $`W`$. The cyclotomic field inclusion is [Lemma A.511](grh_algebra_map_mem_cyclo_field.md). The conductor $`N_1d_P`$ is positive because $`N_0`$ and $`d_P`$ are positive and $`N_1=N_0\mathrm{tower\,degree}(s_D)`$ has positive tower degree ([Definition A.352](../definitions/grh_cyclo_conductor.md), [Definition A.542](../definitions/grh_row_budget.md), [Definition A.364](../definitions/grh_tower_deg.md), The natural number $`N_1`$ attached to admissible data [↗](../definitions/grh_data_n1.md)).

The remaining size comparisons are $`N_1d_P+t<{h_D}_2`$ and $`4\le\#\mathrm{Inf}(K)`$. To see these, put $`L=\log x^{(D)}`$ and $`B_1=\log(\log b_D)`$, where $`\log x^{(D)}`$ and $`\log b_D`$ are the stored logarithmic scales of $`D`$. By [logarithmic bounds for the scales of an admissible datum](grh_has_log_bound_scales.md) and [arithmetic rules and constants for logarithmic bounds](grh_has_log_bound_rules.md), the logarithmic upper bounds for $`N_1d_P=N_0\,\mathrm{tower\,degree}(s_D)\,d_P`$ and $`t_{\mathrm{aux},D}`$ are $`N_0+d_P+11L+B_1/5`$ and $`5L+8`$, respectively. The logarithmic lower bounds for $`{h_D}_2`$ and $`\#\mathrm{Inf}(K)=f_D`$ are $`40L`$ and $`11L`$. The scale inequalities give $`L\ge100B_1\ge10^{14}c_{\mathrm{par}}`$ with $`c_{\mathrm{par}}\ge N_0+d_P`$. In particular $`N_0+d_P\le L`$ and $`B_1\le L/100`$. The two upper exponents are at most $`(12+1/500)L`$ and $`5L+8`$. Since $`L\ge10^{14}(N_0+d_P)`$, their maximum plus one is less than $`40L`$, and $`\log4<11L`$. These are the comparisons in [Lemma A.344](grh_nat_lt_of_has_log_bound.md) and [Lemma A.345](grh_nat_le_of_has_log_bound.md). The bound $`t\le t_{\mathrm{aux},D}`$ from the rank condition in the definition of aptness also restricts the required cyclotomic divisibility to $`0<a<t`$.

The triangle lemma fixes a finite ordered index type $`J`$ and its type map. For each positive $`\nu`$ it provides Taylor–Wiles data at modulus $`\ell^\nu`$, with all Frobenius data in $`W`$, and the triangle parameters $`a_*`$, $`{h_D}_2h`$, and $`({h_D}_2)^{22}h`$.

Choose a positive $`\nu`$ large enough that

```math
2(|n|!)\bigl(P_b(0)C^2\bigr)^{|J|+1}\mid\ell^\nu\qquad\text{in }\mathcal O.
```

The expression on the left is nonzero, so it has finite truncated $`\ell`$-adic valuation. Since $`v_\ell^+(\ell^\nu)=\nu`$, [Lemma A.25](grh_dvd_iff_ell_val_le.md) gives this choice. Take the triangle for this $`\nu`$, with places $`w_j`$, tame generators $`\tau_j`$, and Frobenius elements $`\phi_j`$. Set $`L=(w_j)_{j\in J}`$ and write $`Y=\mathrm{Eig}_B(L)`$ for the added-level systems, and $`\mathcal X\subseteq Y`$ for those with underlying component in $`\mathcal X_*`$. Since $`J`$ is finite, the finiteness argument proved above applies to $`L`$ and shows that $`Y`$ is finite. Since base-level forms remain forms at the added level, $`x_0`$ defines a distinguished system $`\pi\in\mathcal X`$.

The normalization character $`\alpha=\chi_{O,\ell}^{-1}`$ is the avatar of an algebraic Hecke character ([Definition A.513](../definitions/grh_chi_one_inv.md), The $`p`$-adic avatar homomorphism for algebraic Hecke characters [↗](../definitions/grh_avatar.md)), so [Continuity of the p-adic avatar of an algebraic Hecke character](grh_alg_hecke_char_continuous_avatar.md) gives continuity. Since $`G_K`$ with its Krull topology is profinite, [Lemma A.197](grh_norm_eq_one_of_continuous.md) gives norm one, so $`\alpha`$ takes values in $`\mathcal O`$. The equality $`\alpha(\tau_j)=1`$ follows from [Lemma A.514](grh_chi_one_inv_spec.md) with Frobenius exponent zero, since $`\tau_j`$ is the designated tame generator at a place away from $`\ell`$.

At each $`w_j`$, use $`U=\mathrm{charpoly}(T(\phi_j))`$ in the implication defining $`W`$. Its value at one has norm at least one. By the power-trace computation, its product with the cyclotomic string is $`\mathrm{charpoly}(N_{x_0}(\phi_j))`$. The strict coefficient comparison for $`S_1`$ thus gives a quotient bound $`e_{j,x}`$ for each $`x\in S_1`$, with $`e_{j,x}(1)=1`$. Set $`e_j=\prod_{x\in S_1}e_{j,x}`$. Then $`e_j(1)=1`$, and a quotient dividing the complex image of $`e_{j,x}`$ also divides the complex image of $`e_j`$.

For the interpolation hypothesis of the theorem that a deformed trace at one auxiliary level bounds the denominator of a diagonal operator ([diagonal integrality lemma](grh_gap_exists_diag_op_mem_ell_integral_forms.md)), suppose $`x\in Y`$ also belongs to the base level, $`P_b(b(x))\ne0`$, and every element of the added-level Hecke algebra vanishing at $`x`$ has value at $`\pi`$ of norm less than one. The annihilation property of $`P_b`$ gives $`x\in S_0`$. By [characteristic polynomial coefficients of twisted Galois representations lie in the Hecke algebra](grh_gap_charpoly_mem_hecke_algebra.md), for each $`g`$ and coefficient index the normalized characteristic coefficient is a function in the added-level Hecke algebra. Its value at $`x`$ is integral by the base-level stable-lattice argument. Subtracting the constant function given by this value keeps it in the algebra, since the diagonal operator of an integral constant is scalar multiplication and preserves $`\ell`$-integrality. It vanishes at $`x`$. Its value at $`\pi`$ proves the strict coefficient comparison with $`x_0`$, hence $`x\in S_1`$. The root-string condition for $`x`$ follows at every $`w_j`$ with quotient bound $`e_j`$.

For the trace-ideal hypothesis of the same lemma, apply [Lemma A.546](grh_ribet_columns.md) to each trace ideal in that hypothesis, using that $`Y`$ is finite as proved above. The column and inertia conditions come from [Lemma A.551](grh_exists_base_level.md) at the chosen places, which avoid $`\mathrm{Bad}(D,\ell)`$. For systems in $`\mathcal X`$ use the chosen rows, Selmer witnesses, and trace identities. The cutoff satisfies $`\lfloor r_D\,\beta\rfloor<m_0`$, the bound on $`h`$ is the required bound, and $`e_j(1)=1`$ for every $`j`$. The determinant in [Lemma A.546](grh_ribet_columns.md) is $`b`$, because it uses $`a_*`$, the same $`\theta`$, the witnesses for $`\pi`$, and exponent $`m_0+{h_D}_2h`$. Its conclusion gives the required Ribet element ([Definition A.544](../definitions/grh_is_ribet_element.md)) with distinguished coefficient $`d_0`$ satisfying $`v_\ell^+(C^3d_0)\le |r|\beta`$.

All hypotheses of this denominator theorem for diagonal operators ([diagonal integrality lemma](grh_gap_exists_diag_op_mem_ell_integral_forms.md)) now hold. In particular $`t\ne0`$ because $`t`$ is odd by aptness, the primes are off the base level, and the required divisibility holds by the choice of $`\nu`$. Apply the lemma with $`c=C`$, $`m=C^3`$, and valuation bound $`\gamma=|r|\beta`$. It gives a function $`s:Y\to F`$ and an integrality-transfer property, with

```math
v_\ell^+(C^3s(\pi))\le |r|\beta.
```

Since $`j(\mathrm{ran}P_c)\subseteq\mathrm{Forms}_B(\varnothing)\subseteq\mathrm{Forms}_B(L)`$, for each $`f:Y\to F`$ the composite $`L_f=\mathrm{Diag}(f)\circ(j|_{\mathrm{ran}P_c})`$ is a linear map from $`\mathrm{ran}P_c`$ to the smooth form space. Viewing $`P_c`$ as a map onto its range, set $`G=L_s\circ P_c`$ on $`\mathcal F_V(O)`$. For $`v\in A`$ with $`P_cv=0`$ we have $`Gv=0`$. Otherwise $`P_cv=v`$, and the component $`x`$ containing $`j(v)\ne0`$ is in $`\mathcal X`$ at the added level through its base-level witness. By the action of the diagonal operator on an eigensystem, $`Gv=\iota_\ell^{-1}(s(x))j(v)`$. At $`p`$ this scalar is unique since $`j(p)\ne0`$, and [Lemma A.24](grh_ell_val_le_iff.md) gives the lower bound $`\|C^3s(\pi)\|_\ell\ge\ell^{-|r|\beta}=e^{-\lambda}`$. Thus the first two determinant-lemma conditions hold.

For the third, fix a family index $`k`$ and suppose $`v\in Z`$ satisfies $`j(v)=G u_k`$. In the transfer property take input $`l=j(P_c y'_k)`$, target $`y=j(P_c u_k)`$, and integer multiplier $`C`$. Both forms are at the base level. The assumed integrality of $`y'_k`$ at $`\widehat\iota_\ell`$ ([Definition A.164](../definitions/grh_integral_forms.md)) and [Lemma A.141](grh_weyl_gauge_le_one_iff.md) give the coordinate bounds at arguments integral above $`\ell`$, hence $`j(y'_k)\in \mathrm{Forms}(V,\kappa)`$. The projection property of [Lemma A.551](grh_exists_base_level.md) gives $`Cl\in \mathrm{Forms}(V,\kappa)`$.

If $`f:Y\to F`$ vanishes on $`\mathcal X`$, then $`L_fP_c`$ kills every generator. Either $`P_c`$ kills the generator, or its component is in $`\mathcal X`$ and the diagonal scalar is zero. Since $`u_k\in\mathrm{span}_{\mathbb C}A`$, this proves $`\mathrm{Diag}(f)y=0`$, the first condition for transfer.

For the second condition, fix $`f:Y\to F`$ vanishing on all systems $`x`$ with $`P_b(b(x))=0`$. By [Lemma A.504](grh_frequently_is_split_not_mem_places.md), choose a split place $`w`$ outside the conjugation closure of $`\Sigma_O`$ and outside the finite exceptional set for the off-base-level property. In particular $`w\nmid\ell`$. Set $`H=H_w(X_O(w))`$ and

```math
M=\mathrm{ran}P_c\cap Z^\perp,\qquad U=M\cap(M\cap\ker H)^\perp.
```

The difference $`P_c(y'_k-u_k)`$ lies in $`M`$. It lies in the range of $`P_c`$ by construction, and it lies in $`Z^\perp`$ because $`P_c`$ is symmetric ([Lemma A.530](grh_is_symmetric_tuple_proj.md)), $`P_cZ\subseteq Z`$, and $`y'_k-u_k\in Z^\perp`$. Here $`P_cZ\subseteq Z`$ follows from its action as zero or the identity on each generator. For every $`q\in M\cap\ker H`$, we have $`P_cq=q`$ and $`q\in\mathrm{ran} A_E\cap\ker H\cap Z^\perp`$. The test hypothesis makes $`q`$ orthogonal to $`y'_k`$, and $`q`$ is orthogonal to $`u_k\in Z`$. Symmetry of $`P_c`$ gives $`P_c(y'_k-u_k)\perp q`$. This proves $`P_c(y'_k-u_k)\in U`$.

The range of $`P_c`$ is invariant under all the Hecke polynomial operators by [Lemma A.529](grh_range_tuple_proj_mem_invt_submodule.md). The same holds for $`Z^\perp`$ by [Lemma A.509](grh_orthogonal_mem_invt_submodule_hecke.md) applied to $`Z`$, and for $`\ker H`$ by [Lemma A.506](grh_hecke_poly_on_forms_comm.md). Intersections and a further application of [Lemma A.509](grh_orthogonal_mem_invt_submodule_hecke.md) therefore give invariance of $`U`$.

Since $`U\subseteq M\subseteq\mathrm{ran}P_c`$, apply [Lemma A.510](grh_le_of_isotypic_mem.md) to $`U`$ with target $`\ker L_f\subseteq\mathrm{ran}P_c`$, viewed as a subspace of $`\mathcal F_V(O)`$. Take $`q\in U`$ with $`j(q)\ne0`$ in an isotypic component $`x`$. Since $`j(q)\in\mathrm{Forms}_B(\varnothing)\subseteq\mathrm{Forms}_B(L)`$, it witnesses both $`x\in Y_0`$ and $`x\in Y`$. If $`L_fq\ne0`$, then $`f(x)\ne0`$ by diagonal action. The vanishing condition on $`f`$ implies $`P_b(b(x))\ne0`$, so $`x\in S_0`$.

The off-level property at $`w`$ gives the spherical eigenvalues of $`j(q)`$ there and, by [Lemma A.187](grh_has_hecke_poly_at_of_mem_eigenforms_at.md), its Hecke polynomial $`P_w`$ from the eigenvalue sequence ([Definition A.287](../definitions/grh_hecke_poly_2.md)). Membership in $`S_0`$ gives the eigenvalue $`1`$ for every $`N_x(g)`$. Thus [Lemma A.536](grh_is_root_hecke_string.md), with $`w`$ split and away from $`\ell`$ and with index $`t-1<t`$, gives a root at

```math
\rho=\mathrm{frob\,value}(a_O,r,w)\,q_w^{t-1},
```

where $`\mathrm{frob\,value}(a_O,r,w)`$ is the Frobenius value at $`w`$, for the index set $`r`$, of the source-space splitting character $`a_O`$ of $`O`$. The Hecke character takes unit values and $`q_w>0`$, so $`\rho\ne0`$. By [Lemma A.107](grh_eval_hecke_poly.md), $`P_w(\rho)`$ is $`\rho^{|n|}`$ times the spherical Hecke evaluation at $`\rho^{-1}=X_O(w)`$ by the definition of the test value ([Test value of an auxiliary pair at a finite place](../definitions/grh_test_value.md)). This evaluation is the scalar by which $`H`$ acts on $`q`$ ([Lemma A.292](grh_is_spherical_with_of_hecke_split.md)), by [Lemma A.417](grh_hecke_poly_on_forms_eq_smul.md).

Thus $`Hq=0`$. Now $`q`$ belongs to $`M\cap\ker H`$ and to its orthogonal complement. Positive definiteness forces $`q=0`$, contradicting $`j(q)\ne0`$. Hence $`L_fq=0`$ in every isotypic case, and [Lemma A.510](grh_le_of_isotypic_mem.md) gives $`U\subseteq\ker L_f`$. Applying this to $`P_c(y'_k-u_k)`$ gives $`\mathrm{Diag}(f)l=\mathrm{Diag}(f)y`$, the second condition for transfer.

The transfer property now gives $`C^2\mathrm{Diag}(s)y=C^2G u_k=C^2j(v)\in \mathrm{Forms}(V,\kappa)`$. By [Lemma A.142](grh_weyl_gauge_le_one_of_integral_above.md), this makes $`C^2v`$ integral at $`\widehat\iota_\ell`$. Also $`y_a`$ is integral at every place, in particular at $`\widehat\iota_\ell\circ\mathrm{conj}`$. The class stabilizer orders at the level of $`O`$ divide $`C`$ by [Lemma A.387](grh_card_class_aut_dvd_chosen_group_order.md), using the [cardinality bound for an apt auxiliary pair](grh_is_apt_card_le.md) and [Lemma A.147](grh_level_of_le_kf.md). Consequently [Lemma A.165](grh_norm_inner_le_one.md) gives

```math
\|\widehat\iota_\ell(C\langle y_a,C^2v\rangle)\|_\ell\le1.
```

The completion inclusion preserves the norm, and the inner product is linear in its second entry. Thus this is $`\|C^3\iota_\ell(\eta_a(v))\|_\ell\le1`$, as required. The determinant lemma yields the claimed bound $`\exp(d\lambda)`$, with the empty determinant equal to one when $`d=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DenominatorBound.lean#L47-L166)

```lean
/-- Let Q be auxiliary, the avatar ψ of ϑ⁻¹ anticyclotomic, Σ_Q v(ψ(γ) − 1) ≤ cr for tame generators
γ, β = `rowBudget`. A cut spanned by lifts whose rows T have Sel_M(Tψ) of length ≤ (10fr + 1)cr,
M = ⌊D.r·β⌋ + 1, has denominator ≤ rβ log ℓ.

Denominator of projection to lifts, without the even part. -/
theorem denominatorLe_rowBudget {P} {D : Data P} {ℓ} [ThePrime ℓ] (ι : PadicIso ℓ) (ϑ :
  D.Twist) (hq : IsAuxTwist (badPlaces D ℓ) ϑ.Q ϑ.invAvatar (crudeUnit ℓ D)) {r n} [Fintype r]
  [Fintype n] {O : AuxPair _ r n} {E Z} (hw : Z ≤ span ℂ {y ∈ Z | (∃ c, y ∈ (tupleProj O c).range ∧
  IsApt O c ϑ ∧ (tupleProj O c).range ≤ range (O.groupAlgAction E)) ∧ ∃ z, O.Lifts y z ∧ ∃ R, ∃ V :
  AuxPair _ r n, HasRow V z R ∧ O.μ = V.μ * ϑ.toAutChar ∧ ∃ γ s, SelmerLengthLe ϑ.invAvatar R ϑ.Q
  (⌊D.r * rowBudget D ℓ⌋₊ + 1) γ s}) : DenominatorLe ιℓ O E Z (rowBudget D ℓ * log ℓ) := by
  refine let A := _; have hZ : span ℂ A = Z := span_eq_of_le _ inf_le_left hw; fun _ e ↦ e ▸ fun
    Ξ Ξ' hl hΞ ↦ norm_gram_det_le_of_operators hZ toSmoothForm (innerₛₗ ℂ ∘ Ξ) (by simp)
        (D.chosenGroupOrder ^ 3) fun _ m₀ o ↦ ?_
  have T {S} (k : S ⊆ A) w h s X : span ℂ S ∈ (O.heckePolyOnForms h s X).invtSubmodule :=
    span_le.2 fun y m ↦ (O.heckePolyOnForms_eq_smul h s ((k m).2.2.choose_spec.1 w h s)
    X).symm.subst (smul_mem _ _ (subset_span m))
  have hT := hZ ▸ T le_rfl
  let N (x : Isotypic (stdSpace _ n) (O.κ, O.detExp)) := normalisedRep O x.galRep
  let 𝓧 (x : Isotypic ..) := ∃ v ∈ A, v.toSmoothForm ∈ x.1 ∧ v.toSmoothForm ≠ 0
  choose c m₁ hc le using m₀.2.1
  -- a lift has another label, or it has the label `c` and lies in an isotypic space
  have z {v} (m : v ∈ A) : tupleProj O c v = 0 ∨ v ∈ (tupleProj O c).range ∧ ∃ x : Isotypic ..,
    v.toSmoothForm ∈ x.1 ∧ _ := or_iff_not_imp_left.2 fun h ↦ ⟨m.2.1.elim fun b k ↦
    (by_contra (h <| tupleProj_eq_self_of_mem_range k.1 ▸ by simp [← End.mul_apply, ← map_mul,
    tupleIdem_orthogonal.ortho ·]) : c = b) ▸ k.1, by_contra fun H ↦ h <| mem_ker.1 <|
    le_of_isotypic_mem (T (by simpa)) (by simpa [mem_span_singleton] using fun x _ m a b ↦
    (H ⟨x, (smul_mem_iff _ a).1 m, b⟩).elim) (mem_span_singleton_self v)⟩
  choose x₀ m₂ using ((z m₀).resolve_left ((tupleProj_eq_self_of_mem_range m₁).trans_ne o)).2
  have h𝓧 : 𝓧 x₀ := ⟨_, m₀, m₂⟩
  have := card_pos_iff.1 O.rank_lt.pos
  choose! _ R hR hL γ₀ y₀ hS₀ using fun {x} (m : 𝓧 x) ↦ (m.elim fun _ k ↦ k.1.2.2.elim fun _ L ↦
    L.2.elim fun R V ↦ V.elim fun _ e ↦ e.1.1.imp fun _ r ↦ ⟨R, r, e.1.2 e.2.1 L.1 (k.2.elim
    isEigenform) (k.2.elim attached_galRep), e.2.2⟩ : ∃ τ R, IsRow D O.rankDiff τ R ∧ _ ∧ _)
  choose γ hγ y h₀ hy using (hR h𝓧).exists_scalar_inertia
  choose _ B sp j co using exists_baseLevel hc hq.1
  have cp (x : B.Eigensystem ![]) g i : ‖(N x g).1.charpoly.coeff
    i‖ ≤ 1 := by simp [(eventually_exists_isLatticeIn (r :=
    N x) (co _ _ (by simp) _ x.2).1.continuous).exists.choose_spec.choose_spec.charpoly_eq_map]
  choose h hh hℓ g₁ hC using exists_cycChar_pow_sub_one_dvd D ℓ
  -- a generic normaliser is regular on the finitely many `N x` that have a regular `N x g - 1`
  let s := {x : B.Eigensystem ![] | ∀ g, (N x g).1.charpoly.IsRoot 1}
  have W (j : ℕ) (t : Set ↥sᶜ) : ∃ θ, ∀ x ∈ t, ((ribetNormaliser (@γ₀ x₀) g₁⁻¹ (@y₀ x₀) (ℓ ^ j)
      θ).linearCombination (intQpBar ℓ) fun g ↦ (N x g).1 - 1).det ≠ 0 := t.toFinite.induction_on _
    (by simp) @fun a _ _ f ⟨θ, h⟩ ↦ (not_forall.1 a.2).elim fun g k ↦ ((f.insert _).eventually_all.2
    fun z m ↦ ((mul_right_injective₀ (neg_ne_zero.2 (ne (ℓ ^ j : PadicAlgCl ℓ)))).comp
    Nat.cast_injective).tendsto_cofinite.eventually (eventually_cofinite_not_isRoot (mt ext_iff.1
    fun e ↦ m.elim (k <| ((Matrix.eval_charpoly ..).trans (coeff_det_X_add_C_card ..).symm).trans <|
    · ▸ e _) (h z · (coeff_det_X_add_C_zero (_ - (N z g).1) _ ▸ e 0))))).exists.imp' (θ + .single g
    ·) (by simp_rw [IsRoot.def, eval_det]; intro; convert id
           simp [ribetNormaliser, X_mul,
             ← Matrix.smul_eq_mul_diagonal, -Finsupp.smul_single]; module)
  choose θ z' hθ hz' using (W _ .univ).imp fun θ h ↦ ((IsFractionRing.isAlgebraic_iff (intQpBar ℓ)
    (PadicAlgCl ℓ) _).2 (.of_finite ..)).exists_nonzero_coeff_and_aeval_eq_zero
    (Pi.isUnit_iff.2 (h · ⟨⟩ |>.isUnit)).mem_nonZeroDivisors
  rw [aeval_pi_apply, funext_iff] at hz'
  choose J _ _ ty hP using exists_isPrimeTriangle O.rankDiff D.algebraMap_mem_cycloField
    (by grw [hc.rank_le.2]; exact D.nat_lt_of_hasLogBound) (by grw [hc.rank_le.2]; exact hC) hℓ
    D.nat_le_of_hasLogBound fun ν g ↦ (exists_eventually_no_eigenvalue_one
    (hq.2.1.isLocallyConstant.continuous.smul (continuous_val.comp (hR h𝓧).continuous)) _ (by
    intro; simp [hq.2.1.eq_one_of_mem_inertiaAbove γ (hγ.imp (by clear * - hq; grind [IsAuxTwist])),
      h₀, _root_.smul_pow, smul_comm (ϑ.invAvatar g), pow_right_comm y]; rfl) (hy ν)).elim fun i
    hσ ↦ ⟨γ ^ i, by simp [cycChar_eq_one_of_mem_inertiaAbove (hγ.imp fun _ ↦ .imp_left (·.2))],
    inter_mem_inf ((eventually_mostFrobenii ((eventually_notMem_star_notMem ℓ (badPlaces D ℓ)).and
    (B.eventually_isOffLevel (L := ![])))).and <| .all fun x : {x : B.Eigensystem _ // (∀ g k, ‖((N
    x g).1.charpoly.coeff - (N x₀ g).1.charpoly.coeff) k‖ < 1) ∧ x ∈ s} ↦ x.1.2.elim fun f m ↦
    eventually_heckePoly_eq_string_mul (x := x.1.1) m.1.1 m.2 x.2.2 (cp _)) (preimage_mem_comap hσ)⟩
  -- `ν` beats the constant that `exists_diagOp_mem_ellIntegralForms` names below
  choose! ν hν using @ENNReal.exists_nat_gt _
  have w (a : EllAdicIntegers) : a.1 = algebraMap _ _ a := rfl
  choose Q tri q s₅ using hP _ ν.succ_pos
  let a := ((coeHom _).comp (chiOneInv O)).codRestrict (intQpBar ℓ) (norm_eq_one_of_continuous (by
    fun_prop) · |>.le)
  choose e s he using fun k x ↦
    (q k).2 x _ (s₅ k) (congr(‖_ - coeff $(charpoly_eq_mul_of_trace_pow_add _ _ _ (by
    simpa [N, _root_.smul_pow, pow_right_comm] using hL h𝓧 <| _ ^ ·)) _‖).ge.trans_lt <| x.2.1 _ ·)
  let ξ {J L x v} m (a : _ ∧ _) : B.Eigensystem (J := J) L := ⟨x, _,
    ⟨a.1, B.formsOfLevel_base_le _ (sp v m)⟩, a.2⟩
  refine (B.exists_diagOp_mem_ellIntegralForms Q (q · |>.1.2) (a := a) (N := N) (fun _ _ ↦
    rfl) (fun k ↦ Subtype.ext ((chiOneInv_spec (Q.frobData k).isPlaceOver (tri.isNewPlaces k).1 0
    (inv_mem (Q.frobData k).isPlaceOver.tameGenerator.2)).trans (pow_zero _))) _ z' (𝓧 ·)
    ⟨ξ m₁ m₂, h𝓧⟩ _ hc.odd.2.pos.ne' (fun k x m h₀ h₁ ↦ (s k ⟨⟨x, m⟩, fun g k ↦ h₁ ⟨_, sub_mem
    (algebraMap_mem _ (⟨_, cp ..⟩ : EllAdicIntegers)) (B.charpoly_mem_heckeAlgebra (a := a) (fun _
    _ ↦ rfl) g k)⟩ (sub_self _), by_contra (h₀ <| hz' ⟨_, ·⟩)⟩).imp fun _ ↦ .imp_right (·.trans
    (Polynomial.map_dvd _ (Finset.univ.dvd_prod_of_mem _ (Finset.mem_univ _)))))
    (dvd_iff_ellVal_le.2 <|
    (hν (by simp [ellVal, ne, w, map_ofNat]; exact (hθ <| Subtype.ext ·))).le.trans <| by simp [w])
    fun S _ hS ↦ ribet_columns hc hq hh tri S (co _ _ (q · |>.1.1.1) _ ·.2) .refl (fun x ↦
    ⟨hR x.2, hS₀ x.2⟩) (hL ·.2) hS (fun j ↦ (eval_prod ..).trans
    (Finset.prod_eq_one fun i _ ↦ he j i) : ∀ j,
    eval (1 : EllAdicIntegers) _ = 1) _ θ).elim fun s h ↦ ?_
  let' E s := B.diagOp (L := Q.w) s ∘ₗ toSmoothForm
  have key s {y v} m a : (E s ∘ₗ tupleProj O c) v = _ := congr(E
    s $(IsApt.tupleProj_eq_self_of_mem_range m)).trans (B.diagOp_apply s (@ξ _ _ y v m a) a.1)
  refine ⟨_, fun v m ↦ (z m).elim (⟨0, by simp [·]⟩) fun k ↦ ⟨_, key _ k.1 k.2.choose_spec⟩,
    fun l e ↦ smul_left_injective ℂ m₂.2 (key s m₁ m₂ ▸ e) ▸ ?_, fun a b w m e ↦ ?_⟩
  convert ellVal_le_iff.1 h.1 using 1 <;> simp [rpow_def_of_pos, pos] <;> ring
  have : _ • _ • w.toSmoothForm ∈ BaseLevel.ellIntegralForms := e ▸ h.2 _ (sp _ ⟨_, rfl⟩) _ (j _
    fun _ h ↦ by simpa using! (weylGauge_le_one_iff (ι := _) _ h).1 ((hΞ b).1 _)) _ (sp _ ⟨_, rfl⟩)
    (fun s k ↦ (hw.trans (sInf_le fun v m ↦ (z m).elim (by simp [·]) fun r ↦ r.2.elim fun _ a ↦ by
    simpa [k (ξ r.1 a) ⟨v, m, a⟩] using key s r.1 a) : _ ≤ (E s ∘ₗ _).ker) (by simp))
    fun s k ↦ (E s ∘ₗ _).sub_mem_ker_iff.1 (show tupleProj O c (Ξ' b - _) ∈ (E s).ker by
    -- a weak lift that is orthogonal to the cut and to the impostors at `w` is an impostor
    choose w ok hv hS using ((B.eventually_isOffLevel (L := ![])).and_frequently
      (frequently_isSplit_notMem_places O)).exists
    refine le_of_isotypic_mem (Z :=
      (tupleProj O c).range ⊓ Zᗮ ⊓ (_ ⊓ (O.heckePolyOnForms hv hS (O.testValue w)).ker)ᗮ) (by
      iterate 2 intros; apply_rules only [Sublattice.inf_mem, orthogonal_mem_invtSubmodule_hecke,
        IsApt.range_tupleProj_mem_invtSubmodule, hT]
      intro; simp +contextual [O.heckePolyOnForms_comm hv]) (fun x v r a ↦ by_contra fun H ↦
      inner_self_ne_zero.2 (ne_zero_of_map a.2) (r.2 v ⟨r.1, ?_⟩)) ⟨⟨⟨_, rfl⟩,
      isSymmetric_tupleProj.orthogonalComplement_mem_invtSubmodule (hw.trans (sInf_le fun v m ↦
      (z m).elim (by simp [·]) (by simp [tupleProj_eq_self_of_mem_range ·.1, m.1]))) (by simp)⟩,
      fun _ a ↦ by rw [← isSymmetric_tupleProj, tupleProj_eq_self_of_mem_range a.1.1,
      sub_mem ((hΞ b).2 _ _ _) (orthogonal_le inf_le_right (by simp)) _ ⟨⟨le a.1.1, a.2⟩, a.1.2⟩]⟩
    let y {J L} := @ξ J L x v r.1.1 a
    choose z t e u using hasHeckePolyAt_of_mem_eigenformsAt (ok.2.2.2 _ y.2 ⟨a.1, sp _ r.1.1⟩) hv
    simpa [O.heckePolyOnForms_eq_smul _ _ (isSphericalWith_of_heckeSplit z u), ne_zero_of_map a.2,
      e, eval_heckePoly, AuxPair.testValue, AutChar.frobValue, HeckeChar.atUnif] using
      isRoot_hecke_string a.1 a.2 (by_contra fun h ↦ H <| by simp [E, B.diagOp_apply s y a.1,
      k y (hz' ⟨y, h⟩)]) ok.2.2.1 ⟨z, t, e, u⟩ (by simp [O.rank_lt]))
  simpa [nsmul_eq_mul, ← PadicComplex.norm_extends ℓ D.chosenGroupOrder, inner_smul_right_eq_smul,
    field] using (Ξ a).norm_inner_le_one (D.chosenGroupOrder • D.chosenGroupOrder • w) ⟨(algebraMap
    ..).comp ιℓ.toRingHom⟩ (D.card_classAut_dvd_chosenGroupOrder hc.card_le levelOf_le_Kf) (hl a _)
    (weylGauge_le_one_of_integralAbove (ι := _) _ (by simpa using! this · ·))
```
