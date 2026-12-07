---
type: lemma
title: "Quantitative filling by translates of ramified columns"
status: draft
source:
  kind: note
depends_on: [grh_le_of_has_log_bound, grh_exists_translate_finrank_comap_le, grh_reduce_family_lift_residue, grh_nat_lt_of_has_log_bound, grh_card_row_index, grh_has_log_lower_of_le, grh_filling_fits, grh_bad_share_le, grh_card_res_field_eq_level_prime, grh_finrank_rows_le_mass, grh_ramifying_op_finrank_comap_and_short, grh_card_pi_places, grh_gap_inst_weil_data_e, grh_gap_petersson_poincare, grh_as_algebra_hom_eq_sum, grh_inner_form_rep, grh_unfold_stage_even, grh_column_level_zero_eq_comap, grh_has_gap_signs_y_param_w, grh_principal_forms_finite_dim, grh_tuple_idem_orthogonal, grh_card_chosen_place, grh_has_log_bound_scales, grh_has_log_bound_chosen_place_levels, grh_has_log_bound_rules, grh_has_log_bound_index_types, grh_card_x0, grh_m_eq_two_mul_varrho_add_two, grh_abs_kappa_eq, grh_log_n_mem_window, grh_log_level_target_mem_icc, grh_incl_h_fin_mem_lat_stabilizer, grh_is_split_level_pi_places, grh_rel_index_level_of, grh_class_aut_column_level_eq_bot, grh_exists_places_integral_off, grh_exists_is_filling_level, grh_big_cell_measurable_and_conv_sfinite, grh_ae_asc_conv_mem_unipotent_below, grh_unipotent_below_eq_bessel_u, grh_asc_conv_heisenberg_measure_invariant, grh_exists_to_places_eq, grh_principal_level_eq_unitary_level, grh_mem_unitary_level_iff, grh_asc_conv_unitary_level, grh_md_eval_places_rpow_half, grh_mem_bessel_s, grh_mem_unitary_level_of_bessel_u_mul, grh_varsigma_strict_anti, grh_w_le_nominal_weight_add, grh_has_log_bound_weights, grh_has_log_bound_filling_data, grh_nat_le_of_has_log_bound, grh_class_sum_norm_eq, grh_witt_2, grh_witt_ohat_of_orthonormal, grh_volud4_eq, grh_abs_discr_eq_root_discr_pow, grh_ideal_zeta_int_adeles_pow_le, grh_finrank_eq_two_mul_card_infinite_place, grh_lintegral_gauss_sum_le_ideal_zeta, grh_mass_pos, grh_lt_of_has_log_bound, grh_data_n_prime, grh_k_pos, grh_has_log_bound_good_idempotent, grh_bessel_degree_pos, grh_root_discr_pos, grh_frame_scale_prod_pos, grh_gram_bessel_lattice_basis, grh_gram_x_fin, grh_is_open_level_of, grh_reduction_incl_h_fin_eq_one_iff, grh_mem_ud4, grh_star_idem, grh_is_central_proj_sum_tuple_idem, grh_measure_real_pos_of_is_level, grh_reindex_equiv]
uses_definitions: [grh_is_spread, grh_good_proj_translate, grh_poincare, grh_ramifying_op, grh_data_b, grh_data_n_2, grh_principal_rep, grh_chosen_level, grh_data_e0, grh_good_tuple_families, grh_filling, grh_shape_r, grh_column_coords, grh_parameters_2, grh_data_2, grh_column, grh_principal_forms, grh_space_y, grh_type_kernel, grh_param_w, grh_data_g, grh_chosen_place, grh_pi_places, grh_central_gen, grh_filling_classes, grh_bessel_coord, grh_bessel_index, grh_data_shape, grh_g_res, grh_row_index, grh_level_rep, grh_good_tuples, grh_bessel_degree, grh_tuple_idem, grh_filling_is_admissible, grh_unip_order, grh_floor_modulus, grh_data_kappa, grh_row_parameter, grh_data_w, grh_filling_2, grh_trace_one_adele, grh_log_level_target, grh_formalization_conventions, grh_af, grh_amplitude_sum, grh_column_dim, grh_column_level, grh_data_e, grh_data_h2, grh_data_n, grh_data_rows, grh_fi_level, grh_filling_kappa, grh_grading_y, grh_incl_h_fin, grh_int_gl_2, grh_is_level_2, grh_kf, grh_label_idem, grh_lat_basis, grh_lat_middle, grh_level_of_2, grh_lift_residue, grh_loc_prod_2, grh_mass_2, grh_parameters_e, grh_parameters_n1, grh_pi_tensor_elem, grh_reduce_at, grh_reduce_at_2, grh_shape_k, grh_space_quot_measure, grh_stably_unram, grh_to_bessel_h, grh_tower_deg, grh_weil_data, grh_fin_place_q, grh_reduce_family]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.ramifiedColumns_fill_rows"
  module: "New.Filling.FillingTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FillingTheorem.lean"
  lines: "22-40"
  statement_hash: "af77ec3b8c8e"
  proof_hash: "c6a4681f973c"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be an admissible data record for $`P`$, and let $`c\in\mathbb C^\times`$. Write $`b=\exp(\log b_D)`$. Let $`C=\mathcal C_D`$ be the complex space of algebraic forms on $`X_0`$ of weight $`(\kappa,0)`$ fixed by the stage-zero column level, where $`\kappa`$ is the family of column multiplicities of $`D`$. Let $`H=\mathcal F_D(Y^{(D)}(0))`$ be the complex space of forms on $`Y_0`$ of kernel type $`e_{l_W,\epsilon_{Y_0}}`$ for the doubled row parameter $`l_W`$, fixed by the principal level at the chosen places above $`\mathbf g_D(0)`$ and $`\mathbf g_D(1)`$.

Let $`G=\mathsf G=\prod_{i=0}^1\prod_{w\in \mathcal P^{D}(i)}\mathrm{GL}_{r_D}(k_w)`$, where $`k_w`$ is the residue field at $`w`$. Write $`\rho`$ for the principal-level representation on $`H`$ by right translation through lifts of residue classes, and $`\rho_{\mathbb C}`$ for its linear extension to $`\mathbb C[G]`$. Let $`e_0={e^{\mathrm{good}}}_0`$ be the sum of the tuple idempotents indexed by the good tuple families $`\mathcal T^{\mathrm{good}}`$, and put $`R=\mathrm{im}\rho_{\mathbb C}(e_0)`$. Let $`\mathcal P=\mathcal P_D\colon C\to H`$ be the Poincaré-series map. Let $`E_{\mathrm{ram}}=R_D^{\mathrm{ram}}(\mathcal P_\pi)=\prod_{w\in \mathcal{P}_{\pi}}(1-Z_w)`$ on $`C`$, where the product runs over the full set $`\mathcal P_\pi`$ and $`Z_w`$ is right translation by the scalar matrix of $`z_w^{\mathrm{ad}}`$, and $`\mathcal P_\pi`$ is the finite set of places dividing $`\pi`$, the chosen algebraic integer of $`D`$.

For every complex linear subspace $`F\subseteq R`$, there is an $`s\in G`$ such that, with $`B_s\colon C\to R`$ given by $`B_s(x)=|G|\rho_{\mathbb C}(e_0)\rho(s)\mathcal P(cE_{\mathrm{ram}}x)`$,

```math
\dim_{\mathbb C} B_s^{-1}(F)
\le \left(\frac{1+\phi}{2}+b^{-2}\right)\dim_{\mathbb C} C,
\qquad \phi=\frac{\dim_{\mathbb C}F}{\dim_{\mathbb C}R}.
```

Here $`B_s^{-1}(F)`$ denotes the linear preimage, and the dimension ratio is a real quotient with value zero when $`\dim_{\mathbb C}R=0`$, as in the spread condition.

## Proof

Put $`S=\mathrm{filling}(D)`$, $`U=\ell^2(\mathcal C_S\times I_{S,\mathrm{coord}};\mathbb C)`$, and let $`J\colon C\to U`$ be the isomorphism $`\mathrm{coord}_D`$. The coordinate isomorphism is defined in *Bessel coordinates of a centrally translated column*, and its target is finite-dimensional by the class count in Step 4. Put $`Q`$ equal to the complex-linear Poincaré-series map for the stage-zero filling fit, so that $`\mathcal P=QJ`$ by [Definition A.690](../definitions/grh_poincare.md). The principal form space $`H`$ is finite-dimensional by *Standard terminal spaces and finite-dimensional principal forms* and the gap for the initial row signs in *The doubled row parameter has the weight gap for the signs of the space of rows*. Equip it with the Petersson inner product (see [Lemma A.159](grh_inner_form_rep.md)).

Write $`G_i=\prod_{w\in \mathcal P^{S}(i)}\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w)`$, so $`\mathsf G_S=G_0\times G_1`$. Uncurrying the two groups of place coordinates and reindexing the matrices by $`\beta_{D,\mathrm{row}}\colon I_{Y_0}\simeq\mathrm{Fin}(r_D)`$ gives a group isomorphism $`\theta\colon \mathsf G_S\to G`$ ([Definition A.314](../definitions/grh_param_w.md)). Here the row index set $`I_Y`$ is the Bessel index set $`I_{\mathrm{Bessel}}`$ of the shape (*Shape of a Hermitian Space with a Distinguished Index*) of $`D`$ (*Bessel basis index set of a shape*), and the chosen places in $`S`$ are the two families attached to $`D`$. Before applying the Petersson coefficient formula (*Petersson product of two Poincaré series as an amplitude sum*) and [Lemma A.689](grh_exists_translate_finrank_comap_le.md), we verify that $`E`$ is stably unramified and carries Weil data (*Weil data on the cyclotomic field of the parameters*), and that $`S=\mathrm{filling}(D)`$ satisfies all thirteen conditions of admissibility in [Definition A.665](../definitions/grh_filling_is_admissible.md).

**Step 1 (Weil data and stable unramifiedness of $`E`$).** By [Definition A.351](../definitions/grh_data_e.md) and [Definition A.367](../definitions/grh_parameters_e.md), $`E=E_D=E(P,s_D)`$ is the cyclotomic CM extension of $`K=\mathbb Q(\sqrt{-d_P})`$ of level $`N_1=N_1(P,s_D)`$. By *Weil data on the cyclotomic field of the parameters*, $`E`$ carries a Weil datum $`\mathcal W_E`$. By [Definition A.363](../definitions/grh_parameters_2.md), the modulus $`N_0`$ of $`P`$ satisfies $`18480\mid N_0`$ and $`N_0\mid 2(d_P+1)`$, so $`N_0>0`$. By [Definition A.365](../definitions/grh_parameters_n1.md), $`N_1=N_0\,3^{\ell_3(s_D)+5}2^{s_D}>0`$ with $`\ell_3(s_D)+5\ge 5\ge 1`$. Since $`3\cdot 18480=55440=11\cdot 5040`$, we obtain $`5040\mid 3\cdot 18480\mid N_1`$. By *The chosen cyclotomic element is a primitive root of unity*, the element $`\zeta=\zeta(P,s_D)\in E`$ is a primitive $`N_1`$-th root of unity. Setting $`q_0=N_1/5040\in\mathbb N_{>0}`$ and $`\zeta_0=\zeta^{q_0}\in E`$, we have $`\zeta_0^{5040}=\zeta^{N_1}=1`$, and if $`\zeta_0^k=1`$ for $`k\in\mathbb N`$ then $`\zeta^{q_0k}=1`$, so $`N_1\mid q_0k`$ and hence $`5040\mid k`$. Thus $`\zeta_0`$ is a primitive $`5040`$-th root of unity in $`E`$, proving that $`E`$ is stably unramified ([Definition A.111](../definitions/grh_stably_unram.md)).

**Step 2 (Setup and scale bounds for $`S=\mathrm{filling}(D)`$).** Let $`N`$ be the chosen prime level ([Definition A.305](../definitions/grh_data_n_2.md)) of $`D`$, $`g_i=\mathbf g_D(i)`$ its two filling primes, $`m=m_D`$ its lift count, and $`r=r_D`$ its row rank. Put $`\xi=\log x^{(D)}`$. The power condition gives $`s_D=22(e+1)\ge22`$ for some $`e\in\mathbb N`$. The bound $`s_D\le32\xi`$ then gives $`\xi\ge11/16`$. The size bounds give $`m\le2e^{\xi/2}`$ and $`e^{5\xi}\le r`$ ([Definition A.373](../definitions/grh_data_2.md)). Since $`9\xi/2\ge99/32>1`$, we have $`e^{9\xi/2}\ge1+9\xi/2>2`$. Therefore

```math
m\le2e^{\xi/2}<e^{5\xi}\le r.
```

In particular $`n_0=n(D,0)=r+1-m\ge1`$ ([Definition A.357](../definitions/grh_data_n.md)). The basis index set of $`X_0`$ consists of the initial basis indices $`\mathrm{Fin}(\max(n_0-1,0))`$ and the distinguished singleton (*Initial basis indices*, [Definition A.311](../definitions/grh_row_index.md)). Its cardinality is thus $`(n_0-1)+1=n_0`$. Write $`k=n_0`$. This is the positive-rank calculation in [Lemma A.312](grh_card_row_index.md).

Use the level, reduction and energy notation of [Definition A.665](../definitions/grh_filling_is_admissible.md), writing $`\kappa_v^{\mathrm{frame}}`$ for its frame scalar ([Definition A.635](../definitions/grh_filling_kappa.md)). From *Filling data attached to admissible data*, $`S=\mathrm{filling}(D)`$ has field $`E=E_D`$, infinite place set $`\Sigma_\infty=V_E^\infty`$ of cardinality $`f=f_D`$ (*Number of infinite places of the field attached to admissible data*), hyperbolic-pair count $`\varrho=\varrho(D)=\max(\lfloor m/2\rfloor-1,0)`$, middle summand $`X_0`$ of cardinality $`k`$ as above (*Shape of the Hermitian space $`Y_0`$*, [Definition A.56](../definitions/grh_shape_k.md)), frame length $`n=\varrho+1`$ (*Number of vectors in the frame of a shape*), and total rank $`r=k+2\varrho+1`$ ([Lemma A.312](grh_card_row_index.md)). By [Lemma A.400](grh_m_eq_two_mul_varrho_add_two.md), $`m=2\varrho+2=2n`$. Set $`T=2\varrho+1=r-k=m-1`$. Put $`b=\exp(\log b_D)=b_S`$, $`\beta=\log b_D`$, $`\xi_1=\log x_1^{(D)}`$, $`g=g_0g_1`$, $`L_g=\log g`$, $`D_E=\mathrm{disc}(E)`$, $`d_E=\mathrm{rd}(E)=|D_E|^{1/[E:\mathbb Q]}`$ (*Root discriminant of the number field attached to admissible data*), $`R_d=\log d_E`$, $`p=\log(2\pi)`$, and $`V_E=2^f/\sqrt{|D_E|}=(2/d_E)^f`$ (using [Lemma A.36](grh_finrank_eq_two_mul_card_infinite_place.md) and [Lemma A.95](grh_volud4_eq.md)). Set $`K_\beta=kf\beta`$. By [Definition A.373](../definitions/grh_data_2.md), [Definition A.363](../definitions/grh_parameters_2.md) and *The parameter constant from the jet-conjugate generator theorem*, $`c_P=c(P)\ge N_0\ge 18480`$. By *Filling data attached to admissible data*, $`b\ge 1000`$, so $`\beta>0`$. The scale inequalities in [Definition A.373](../definitions/grh_data_2.md) give

```math
\log\beta\ge 10^{12}c_P>10^{16},\qquad \xi\ge 100\log\beta,\qquad \xi_1\ge 10^6\xi,\qquad \beta\ge 10^6\xi_1\ge 10^{12}\xi,
```

so $`\beta>e^{10^{16}}`$. By *Filling data attached to admissible data* and *Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum*, $`10^5\le\varrho`$, $`(\varrho+1)[E:\mathbb Q]\le 2^{2\varrho}`$, $`1000(2\varrho+2)^9\le k`$, $`n^7\le k\le f\le b/1000`$, $`k\le b`$, $`5\le N`$, $`b^{19}\le g\le b^{23}`$, and $`20\beta\le L_g\le 22\beta`$. Here $`K_\beta\ge 10^6`$ since $`k\ge 1000`$, $`f\ge k`$ and $`\beta\ge\log 1000>6`$. Also $`r=k+m-1\le 2k`$ since $`k\ge 1000m^9`$.

To identify $`\prod_{v\in\Sigma_\infty}|\Phi_v(\varpi)|=d_E^f`$, observe that *Filling data attached to admissible data* gives $`\mathfrak D_{\mathcal O_E/\mathbb Z}=(\varpi)`$ and $`\bar\varpi=-\varpi`$. On the free $`\mathbb Z`$-lattice $`\mathcal O_E`$ of rank $`[E:\mathbb Q]=2f`$, the trace-dual $`\mathbb Z`$-lattice is the inverse different $`\mathfrak D_{\mathcal O_E/\mathbb Z}^{-1}=\varpi^{-1}\mathcal O_E`$, and the inclusion of $`\mathcal O_E`$ into its trace dual has matrix $`(\mathrm{Tr}_{E/\mathbb Q}(\omega_i\omega_j))`$ in a $`\mathbb Z`$-basis $`(\omega_i)`$ and its trace-dual basis, which exists by nondegeneracy of the trace pairing (Step 1 of the proof of [Lemma A.14](grh_root_discr_pos.md)). Its determinant is $`D_E`$. Thus $`|\mathrm{N}_{E/\mathbb Q}(\varpi)|=[\mathcal O_E:\varpi\mathcal O_E]=[\varpi^{-1}\mathcal O_E:\mathcal O_E]=|D_E|`$. By the absolute norm identity for the CM embeddings $`(\Phi_v,\overline{\Phi_v})_{v\in\Sigma_\infty}`$ (*Absolute field norm as a product of squared complex moduli*), we have $`|\mathrm{N}_{E/\mathbb Q}(\varpi)|=(\prod_{v\in\Sigma_\infty}|\Phi_v(\varpi)|)^2`$, while [Lemma A.37](grh_abs_discr_eq_root_discr_pow.md) gives $`|D_E|=(d_E^f)^2`$ with $`d_E>0`$ ([Lemma A.14](grh_root_discr_pos.md)). Taking nonnegative square roots gives $`\prod_{v\in\Sigma_\infty}|\Phi_v(\varpi)|=d_E^f`$.

**Step 3 (Admissibility conditions (1)–(6), (10)–(12)).**

- *Condition (1).* Write $`\mathscr O=\widehat{\mathcal O}_E`$ (the subring defined in the statement of [Lemma A.87](grh_mem_ud4.md)) and let $`\pi_f`$ be the principal finite idele of the chosen integer $`\pi`$ of $`D`$ (*Chosen algebraic integer whose product with its conjugate is the level*, *The principal finite idele attached to $`\pi`$*). The field of $`S`$ written $`\bar\pi_S`$ in [Definition A.644](../definitions/grh_lat_basis.md) satisfies

  $`\displaystyle \bar\pi_S=\pi_f,\qquad \pi_f\overline{\pi_f}=N.`$

  The filling constructor assigns the principal finite idele of $`D`$ to its idele field, and the lattice basis uses that field as its argument (*Filling data attached to admissible data*, [Definition A.644](../definitions/grh_lat_basis.md)).

  Let $`B=B^{\mathrm{lat}}(\mathfrak s,p)`$ with $`p=\pi_f`$, the actual parameter of the lattice basis of $`S`$ ([Definition A.644](../definitions/grh_lat_basis.md), [Definition A.650](../definitions/grh_incl_h_fin.md)). The lattice-stabilizer criterion may use a different generator convention. With the lattice parameter fixed, compute $`\iota(h)=B^{-1}\mathrm{diag}(I,h,1,I)B`$ directly. Write $`p^*=\overline{\pi_f}`$, so $`pp^*=N`$. Both $`p`$ and $`p^*`$ lie in $`\mathscr O`$, since $`\pi`$ is an algebraic integer and conjugation preserves $`\mathscr O`$. The columns of $`B`$ are those of the identity except at $`k_0`$, where the column is $`v=(p^*)^{-1}x_{k_0}+N^{-1}z`$. Hence $`B^{-1}`$ fixes the basis vectors other than $`x_{k_0}`$, and $`B^{-1}x_{k_0}=p^*x_{k_0}-p^{-1}z`$, using $`p^*N^{-1}=p^{-1}`$.

  Let $`h\in H_f`$ and put $`M=\iota(h)`$. The columns of $`M`$ at the hyperbolic indices and at $`z`$ are the corresponding basis vectors. For $`i\in X_0\setminus\{k_0\}`$ we have $`Bx_i=x_i`$ and $`\mathrm{diag}(I,h,1,I)x_i=\sum_lh_{li}x_l`$. For $`j=k_0`$ we have $`\mathrm{diag}(I,h,1,I)v=(p^*)^{-1}\sum_lh_{lk_0}x_l+N^{-1}z`$. Applying $`B^{-1}`$ gives the entries below. All other entries of $`M-I`$ vanish.

  $`\displaystyle \begin{aligned} &(M-I)_{li}=h_{li}-\delta_{li},\qquad M_{k_0i}=p^*h_{k_0i},\qquad M_{zi}=-p^{-1}h_{k_0i}\qquad(l,i\ne k_0),\\ &M_{lk_0}=(p^*)^{-1}h_{lk_0}\quad(l\ne k_0),\qquad M_{k_0k_0}=h_{k_0k_0},\qquad M_{zk_0}=N^{-1}(1-h_{k_0k_0}). \end{aligned}`$

  Since $`\iota`$ is a homomorphism, $`M^{-1}=\iota(h^{-1})`$ is given by the same formulas with $`h^{-1}=h^\dagger`$ in place of $`h`$. At every finite place $`w`$, at least one of $`p_w`$ and $`p^*_w`$ is a unit. Indeed, the filling axiom (*Filling data attached to admissible data*) gives either $`v_w(p_w)=1`$, or $`v_{\bar w}(p_{\bar w})=1`$ and then $`p^*_w`$ is a unit (the action on completions in [Lemma A.99](grh_star_idem.md)). Therefore $`p\mathscr O\cap p^*\mathscr O=pp^*\mathscr O=N\mathscr O`$, which can be checked in each discrete valuation ring $`\mathcal O_{E_w}`$. We claim the following equivalence.

  $`\displaystyle \iota(h)\in K \quad\Longleftrightarrow\quad h\in K_0\ \text{ and }\ (h-I)_{k_0j}\in\pi_f\mathscr O\quad\text{for all }j\in X_0.`$

  ($`\Rightarrow`$) Suppose $`M`$ and $`M^{-1}`$ are integral. The displayed entries of $`M`$ give $`h_{li}\in\mathscr O`$ for $`l,i\ne k_0`$ and $`h_{k_0k_0}\in\mathscr O`$. They also give $`h_{k_0i}\in p\mathscr O`$ for $`i\ne k_0`$, $`h_{lk_0}\in p^*\mathscr O`$ for $`l\ne k_0`$, and $`1-h_{k_0k_0}\in N\mathscr O\subseteq p\mathscr O`$. Hence $`h`$ is integral and satisfies the row congruence modulo $`p=\pi_f`$. The same reasoning applied to $`M^{-1}=\iota(h^{-1})`$ shows that $`h^{-1}`$ is integral. So $`h\in K_0`$.

  ($`\Leftarrow`$) Suppose $`h\in K_0`$ and $`e_{k_0}^{\mathsf T}h\equiv e_{k_0}^{\mathsf T}\pmod{p\mathscr O}`$. Multiplying on the right by the integral matrix $`h^{-1}`$ gives $`e_{k_0}^{\mathsf T}h^{-1}\equiv e_{k_0}^{\mathsf T}\pmod{p\mathscr O}`$. Since $`(h^{-1})_{k_0l}=\overline{h_{lk_0}}`$, this yields $`h_{lk_0}\in p^*\mathscr O`$ for $`l\ne k_0`$ and $`1-h_{k_0k_0}\in p^*\mathscr O`$. Together with $`1-h_{k_0k_0}\in p\mathscr O`$, the intersection above gives $`1-h_{k_0k_0}\in N\mathscr O`$. Every displayed entry of $`M`$ is then integral, using $`p,p^*\in\mathscr O`$ and $`h_{k_0i}\in p\mathscr O`$. The matrix $`h^{-1}`$ is again in $`K_0`$ and satisfies the same row congruence, so $`M^{-1}=\iota(h^{-1})`$ is integral as well, and $`M\in K`$. This proves the claim. It is the row congruence modulo $`\pi_f`$, matching the column level.

  At every chosen place $`w`$ both $`\pi_f`$ and $`\bar\pi_f`$ are local units since their product is $`N`$ and $`q(w)=g_i\ne N`$. The basis matrix $`B_w`$ is therefore integral invertible (*Change-of-basis matrix to the Bessel lattice basis $`(e_a, (x_i)_{i\ne k_0}, v, z, e_a^*)`$*). Under $`\iota(h)\in K`$, [Lemma A.632](grh_reduction_incl_h_fin_eq_one_iff.md) identifies identity reduction of $`\iota(h)`$ at $`w`$ with identity reduction of $`h`$ at $`w`$. This also follows from the displayed entries: every entry of $`\iota(h)-I`$ is an entry of $`h-I`$ times one of $`1`$, $`p^*`$, $`-p^{-1}`$, $`(p^*)^{-1}`$ or $`-N^{-1}`$, every entry of $`h-I`$ occurs in this way, and these factors are units at $`w`$. The distinguished index $`k_0`$ of $`\mathrm{shape}(D)`$ is the singleton tag of $`X_0`$ (*Shape of the Hermitian space $`Y_0`$*). This is the distinguished last basis index whose row carries the congruence modulo $`\pi`$ in the column level ([Definition A.311](../definitions/grh_row_index.md), *Filling data attached to admissible data*). The row condition and these reductions are therefore exactly membership in $`K_c=K^{\mathrm{col}}_D(0)`$ by [Definition A.388](../definitions/grh_column_level.md). Hence $`K_c=\iota^{-1}(K(g))`$.
- *Stage-zero fit and Condition (2).* We fix the indexing first. The space $`Y_0`$ is indexed by $`I_{Y,D}(0)`$, and its grading $`\mathcal Y_0`$ has the explicit index bijection $`\sigma_0`$ at stage $`0`$. This bijection keeps the $`X_0`$ indices and sends the string indices in order to $`e_0,\dots,e_{\varrho-1},z,e^*_{\varrho-1},\dots,e^*_0`$ ([Definition A.326](../definitions/grh_grading_y.md)). By part 2 of *The filling data fit the space and lattice at stage zero*, the index map of the grading is the Bessel bijection $`\Phi_{\mathfrak s}`$, which is given by the same formula, so $`\sigma_0=\Phi_{\mathfrak s}`$. All matrices on $`Y_0`$ below are read in Bessel indexing through this single bijection. In particular $`X_0`$ is not permuted, so the distinguished index $`k_0`$ and the lattice basis $`B=B^{\mathrm{lat}}(\mathfrak s,\pi_f)`$ of Condition (1) are the ones of $`S`$. In this indexing, the Gram field of the grading gives $`J_f=J^{\mathrm{gr}}(\sigma_0,N)=J_{\mathrm{std}}`$, the split Gram matrix with middle block $`\mathrm{diag}(I_{X_0},-N)`$: the $`X_0`$ block is the identity, and the string block has $`-N`$ at the middle index $`z`$ and $`1`$ on the other antidiagonal pairs $`(e_a,e^*_a)`$ ([Definition A.326](../definitions/grh_grading_y.md), *Split Gram matrix with a prescribed middle block*). [Definition A.429](../definitions/grh_space_y.md) chooses a separate index bijection. Part 4 of the fit lemma is stated for the grading and lattice basis of $`S`$ used here. It gives $`k_1\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$, with identity reduction at every chosen place, and a scalar $`u\in\mathbb A_{E,f}^\times`$ such that

  $`\displaystyle x_f=u\,t\,B\,k_1,\qquad t=\iota_{\mathfrak s,N}(\eta),\qquad \eta=(u_0I_{X_0})^{-1},`$

  where $`u_0=u_D^{\mathrm{lat}}(0)`$ is the norm-one lattice scale (*Unitary finite-idele scaling factor at a lattice index*). Since $`\bar u_0u_0=1`$, the matrix $`\eta`$ lies in $`U(I_{X_0})`$, so $`t\in U(J_{\mathrm{std}})`$ ([Definition A.156](../definitions/grh_to_bessel_h.md)). This is the finite factorization of the fit used by $`\mathcal P_D`$. The remaining fit conditions are the other parts of *The filling data fit the space and lattice at stage zero*.

  The Gram identity gives $`J_{\mathrm{lat}}=B^{\mathrm H}J_{\mathrm{std}}B`$, since $`\pi_f\overline{\pi_f}=N`$ (*Gram matrix in the Bessel lattice basis*). The finite point identity $`x_f^{\mathrm H}J_fx_f=I`$ (*The finite adelic Gram matrix is the identity*) is unchanged by reading both $`x_f`$ and $`J_f`$ through $`\sigma_0`$. Using $`t^{\mathrm H}J_{\mathrm{std}}t=J_{\mathrm{std}}`$ and the centrality of the scalar $`u`$, it yields $`k_1^{\mathrm H}J_{\mathrm{lat}}k_1=(\bar uu)^{-1}I`$. For $`a`$ in the unitary group $`U(I_{I_{\mathrm{Bessel}}})`$ of the identity form, in which the chosen frame expresses the finite unitary group of $`Y_0`$, put $`\gamma(a)=k_1ak_1^{-1}`$. Then $`\gamma(a)^{\mathrm H}J_{\mathrm{lat}}\gamma(a)=k_1^{-\mathrm H}a^{\mathrm H}(\bar uu)^{-1}a\,k_1^{-1}=J_{\mathrm{lat}}`$, so $`\gamma`$ is an isomorphism onto the lattice-coordinate unitary group. It is the frame-to-lattice coordinate change, since $`(tB)^{-1}x_f=uk_1`$ and $`u`$ is a central scalar. Since $`k_1`$ and $`k_1^{-1}`$ are integral with identity reduction at every chosen place, $`\gamma(a)`$ is integral with integral inverse exactly when $`a`$ is, and $`\mathrm{red}(\gamma(a))=\mathrm{red}(a)`$. Thus $`\gamma`$ carries the chosen principal level onto $`K(g)`$. For any residue tuple, choose an integral unitary lift $`a`$ by [Definition A.293](../definitions/grh_lift_residue.md), using the conjugate-apart condition (the conjugate-apart condition in [Definition A.293](../definitions/grh_lift_residue.md)), which holds by *Filling data attached to admissible data*. Then $`\gamma(a)`$ lies in the lattice-coordinate unitary group, has integral entries together with its inverse, and so belongs to $`K`$. It reduces to the given tuple. This proves (2).
- *Conditions (3)–(5).* By *Logarithmic bounds for the different, root discriminant, level prime, and row count*, the chosen generator $`\varpi_E=\varepsilon\,\delta_{E/K}\sqrt{-d}`$ there satisfies $`e^{10\xi}\le|\Phi_v(\varpi_E)|\le e^{12\xi}`$ for all $`v\in\Sigma_\infty`$. This bound also holds for the different generator $`\varpi=uC'(\zeta)\sqrt{-d}`$ of $`S`$ (*Filling data attached to admissible data*), although the two chosen units may differ. Indeed $`\delta_{E/K}=C'(\zeta)`$ by definition (*Cyclotomic derivative defining the relative different generator*), and the two square roots of $`-d`$ agree up to sign. Hence $`\varpi=\pm(u/\varepsilon)\varpi_E`$, with $`\bar uu=\bar\varepsilon\varepsilon=1`$. For a CM embedding $`\Phi_v(\bar x)=\overline{\Phi_v(x)}`$, so $`|\Phi_v(u/\varepsilon)|^2=\Phi_v(\bar uu)/\Phi_v(\bar\varepsilon\varepsilon)=1`$. Thus $`e^{10\xi}\le|\Phi_v(\varpi)|\le e^{12\xi}`$ for all $`v\in\Sigma_\infty`$. Since $`12\xi<\beta`$, [Lemma A.343](grh_le_of_has_log_bound.md) gives $`|\Phi_v(\varpi)|\le b`$, establishing (3). By *Absolute Value of the Filling Parameter at an Infinite Place*, $`|\kappa_v^{\mathrm{frame}}|=g|\Phi_v(\varpi)|/(2\pi)`$. Combining $`g\in[e^{20\beta},e^{22\beta}]`$ (*Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum*), $`|\Phi_v(\varpi)|\in[e^{10\xi},e^{12\xi}]`$, and $`(2\pi)^{-1}\in[e^{-6},1]`$ (*Arithmetic rules and constants for logarithmic bounds*, rules 2, 7, 8, 19) yields upper exponent $`22\beta+12\xi<23\beta`$ and lower exponent $`20\beta+10\xi-6>0`$ for $`|\kappa_v^{\mathrm{frame}}|`$, whence [Lemma A.343](grh_le_of_has_log_bound.md) gives $`1\le|\kappa_v^{\mathrm{frame}}|\le b^{23}`$, establishing (4) and (5).
- *Condition (6).* By [Lemma A.307](grh_log_n_mem_window.md) and *Bounds for the logarithmic level target*, $`\log N\le 29m\beta+\sqrt\beta`$. By *Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum*, $`m`$ has lower exponent $`\xi/2`$ and $`\beta`$ has exponent $`\log\beta`$, while *Arithmetic rules and constants for logarithmic bounds* (rules 5, 11) gives upper exponent $`(\log\beta)/2`$ for $`\sqrt\beta`$ and lower exponent $`\xi/2+\log\beta`$ for $`m\beta`$. Thus $`\sqrt\beta\le m\beta`$ ([Lemma A.343](grh_le_of_has_log_bound.md)), so $`\log N\le 30m\beta=60n\beta`$, giving $`N\le b^{60n}`$.
- *Condition (10).* Since $`g\ge b^{19}`$, $`b\ge 1000`$, and $`k,f\ge 1`$, we have

  $`\displaystyle \eta=\left(\frac bg\right)^{kf}(2\tau^2)=2\left(\frac{b^{3/2}}{g}\right)^{kf}\le 2\left(b^{-35/2}\right)^{kf}\le 2\cdot 1000^{-35/2}\le 1.`$

- *Condition (11) and bound on $`L_I`$.* Put $`L_I=\log(|\mathcal I|((k-1)!)^f)`$. By *The filling data fit the space and lattice at stage zero*, for each $`v\in\Sigma_\infty`$ there exist $`A\in\mathbb C^{T_v\times I_v}`$ and $`A'\in\mathbb C^{I_v\times T_v}`$ with $`A'A=I_{I_v}`$, where $`T_v=I_{X_0,\kappa_v}=\mathcal T^{\mathrm{std}}(X_0,k,\kappa_v)`$ (*Families of chosen standard fillings over places with a common row type*). Hence $`|I_v|\le |T_v|`$. By *Number of columns of a given height at an infinite place* and $`k\ge 1000(2\varrho+2)>1`$, we have $`\kappa_v(0)=0`$, $`\kappa_v(1)\in\{0,a\}`$, and $`\kappa_v(h)=0`$ for $`1<h<k`$. By *The chosen standard tableaux form a standard tableau set* and *Standard tableau sets*, the tableau polynomials with height bound $`k`$, $`\Delta_T=\prod_{0\le j<\kappa_v(1)}Y_{T(1,j,0),0}`$ for $`T\in T_v`$ are $`\mathbb C`$-linearly independent homogeneous monomials of degree $`\kappa_v(1)`$ in the $`k`$ variables $`(Y_{u,0})_{u\in X_0}`$. Hence $`|T_v|\le\binom{k+\kappa_v(1)-1}{k-1}`$, and therefore

  $`\displaystyle |I_v|(k-1)!\le\prod_{j=1}^{k-1}(\kappa_v(1)+j)\le(k+a)^{k-1}\le(k+a)^k.`$

  By *Filling data attached to admissible data* and *Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum*, $`k\le b=e^\beta\le e^{\beta+\xi+1}`$ and $`a\le e^{\beta+\xi+1}`$, so $`k+a\le 2e^{\beta+\xi+1}\le e^{\beta+\xi+2}`$. Multiplying over the $`f`$ places in $`\Sigma_\infty`$ gives

  $`\displaystyle L_I=\log\bigl(|\mathcal I|((k-1)!)^f\bigr)\le kf(\beta+\xi+2)\le\frac54 kf\beta=\frac54 K_\beta,`$

  where $`\xi+2\le 10^{-12}\beta+2\le\beta/4`$ since $`\beta>e^{10^{16}}`$. Because each $`I_v`$ is nonempty (*Filling data attached to admissible data*) and $`(k-1)!\ge 1`$, we have $`0\le\log|\mathcal I|\le L_I\le\frac54 K_\beta\le 2K_\beta`$, whence $`|\mathcal I|\le b^{2kf}`$, proving (11).
- *Condition (12) and the index $`[K_0:K_c]`$.* Let $`\mathcal P_\pi`$ be the finite places containing $`\pi`$ (*Finite places dividing the chosen algebraic integer $`\pi`$*). For $`w\in\mathcal P_\pi`$ the component $`(\pi_f)_w`$ is a nonunit. The filling axiom at $`w`$ therefore gives $`q(w)=N`$ and says that $`(\pi_f)_{\bar w}`$ is a unit (*Filling data attached to admissible data*). Thus $`\bar w\notin\mathcal P_\pi`$, and $`(\overline{\pi_f})_w`$ is a unit because conjugation carries $`\mathcal O_{E_{\bar w}}`$ onto $`\mathcal O_{E_w}`$ (the action on completions in [Lemma A.99](grh_star_idem.md)).

  Write $`(\pi)=\prod_{w\in\mathcal P_\pi}\mathfrak p_w^{e_w}`$ with $`e_w\ge 1`$. By the Chinese remainder theorem and the successive quotients of powers of $`\mathfrak p_w`$, the index of $`(\pi)`$ in $`\mathcal O_E`$ is $`\prod_{w\in\mathcal P_\pi}q(w)^{e_w}=N^{\sum_w e_w}`$ ([Definition A.106](../definitions/grh_fin_place_q.md)). Since $`\pi\bar\pi=N`$, multiplication by $`\pi`$ identifies $`(\pi)/(N)`$ with $`\mathcal O_E/(\bar\pi)`$, and conjugation gives $`[\mathcal O_E:(\bar\pi)]=[\mathcal O_E:(\pi)]`$. As $`\mathcal O_E`$ is free of rank $`[E:\mathbb Q]=2f`$ over $`\mathbb Z`$, we obtain

  $`\displaystyle N^{2f}=[\mathcal O_E:(N)] =[\mathcal O_E:(\pi)]^2 =N^{2\sum_{w\in\mathcal P_\pi} e_w}.`$

  The degree identity and the count $`|\mathcal P_\pi|=f`$ are in [Lemma A.36](grh_finrank_eq_two_mul_card_infinite_place.md) and *The number of prime ideals dividing $`\pi`$ equals the number of infinite places*. Since $`N>1`$, we get $`\sum_w e_w=f`$. With $`f`$ positive exponents, every $`e_w=1`$. Consequently, in $`\mathcal O_{E_w}`$ both $`\pi`$ and $`N=\pi\bar\pi`$ generate the maximal ideal for $`w\in\mathcal P_\pi`$, so $`v_w(N)=\exp(-1)`$ in the stated normalization (the local completion as in the conventions of [Definition A.72](../definitions/grh_loc_prod_2.md) and the valuation normalization of *Split level at a finite set of places*). Off $`\mathcal P_\pi`$ the component $`(\pi_f)_w`$ is a unit. Use entrywise matrix reduction on $`K_0`$ ([Definition A.143](../definitions/grh_reduce_at.md)). The row congruence in Condition (1) identifies $`L_H:=K_0\cap\iota^{-1}(K)`$ with the subgroup whose reductions belong to

  $`\displaystyle H_w=\{M\in\mathrm{GL}_{X_0}(k_w):M_{k_0,j}=\delta_{k_0,j}\text{ for every }j\in X_0\} \qquad(w\in\mathcal P_\pi).`$

  The inverse-transpose action is transitive on the nonzero vectors of $`k_w^{X_0}`$, and $`H_w`$ is the stabilizer of $`e_{k_0}`$, so its index is $`N^k-1`$. The relative index formula (*Index of a congruence subgroup defined by simultaneous reduction*) for the conjugate-disjoint family $`\mathcal P_\pi`$ and subgroup $`\prod_{w\in\mathcal P_\pi}H_w`$ gives

  $`\displaystyle [K_0:L_H]=(N^k-1)^f.`$

  Since $`N\ge 5`$, $`k\ge 1`$, and $`b\ge 1000`$, we have $`N^k-1\ge \frac45 N^k\ge N^k/b`$, so $`(N^k/b)^f\le[K_0:K_0\cap\iota^{-1}(K)]`$, proving (12).

  Each $`w\in\mathcal P_0\sqcup\mathcal P_1`$ has $`q(w)=g_i\ne N`$ (*Filling data attached to admissible data*). Thus neither $`w`$ nor its conjugate lies in $`\mathcal P_\pi`$, since conjugation preserves residue cardinality. The chosen-place family is itself injective and conjugate-disjoint. Put $`P_H=\prod_{i=0}^1\prod_{w\in\mathcal P_i}\mathrm{GL}_{X_0}(k_w)`$. By Condition (1) and [Definition A.388](../definitions/grh_column_level.md), $`K_c`$ is prescribed by $`\bigl(\prod_{w\in\mathcal P_\pi}H_w\bigr)\times\{1\}`$ for reduction on the combined family. The relative index formula (*Index of a congruence subgroup defined by simultaneous reduction*) gives

  $`\displaystyle [K_0:K_c]=|P_H|\,(N^k-1)^f.`$

**Step 4 (Exact formulas for $`|\mathcal C|`$ and $`|\bar B|`$).**

- *Cardinality of $`\mathcal C`$.* Let $`\Gamma=U(I_{X_0})(E)`$, viewed in $`H_f`$. The quotient $`\mathcal C=\Gamma\backslash H_f/K_c`$ fibers over the finite set $`\Gamma\backslash H_f/K_0`$ (the finite-type argument in [Lemma A.174](grh_mass_pos.md)). For a double coset $`\Gamma hK_0`$, the fiber is the orbit set of $`S_h=\Gamma\cap hK_0h^{-1}`$ on $`hK_0/K_c`$. Each point $`haK_c`$ has trivial stabilizer by *Trivial rational stabilizers at the initial column level*. Here $`m_k=\mathrm{mass}(E,k)`$ is defined on the coordinate set $`\{0,\dots,k-1\}`$ ([Definition A.173](../definitions/grh_mass_2.md)). Any bijection $`X_0\simeq\{0,\dots,k-1\}`$ transports the identity form, the integral subgroup, the rational points and their double cosets and stabilizers to those of that definition, so the stabilizer-weighted class sum on $`X_0`$ equals $`m_k`$. Summing the fiber sizes $`[K_0:K_c]/|S_h|`$ therefore gives

  $`\displaystyle |\mathcal C|=[K_0:K_c]m_k=|P_H|(N^k-1)^f m_k>0.`$

- *The lattice Gram matrix and the reduction kernel.* By *Gram matrix in the Bessel lattice basis*, in the order $`(\kappa\setminus\{k_0\},k_0,z)`$ the middle block of $`J_{\mathrm{lat}}`$ is

  $`\displaystyle T^{\mathrm{lat}}_{\mathfrak s}(N)=I_{\kappa\setminus\{k_0\}}\oplus \begin{pmatrix}0&-1\\-1&-N\end{pmatrix}.`$

  It has size $`k+1`$ and determinant $`-1`$. The outer blocks pair the two hyperbolic summands by identities, as in *Split Gram matrix with a prescribed middle block*. The middle block is the matrix of [Definition A.615](../definitions/grh_lat_middle.md). Thus $`J_{\mathrm{lat}}`$ is Hermitian and both it and its inverse have entries in $`\widehat{\mathcal O}_E`$.

  For $`x\in K`$ with $`\mathrm{red}(x)=1`$, the inverse $`x^{-1}`$ reduces to $`I`$ at every chosen place. The adelic unitary identity

  $`\displaystyle x^\dagger=J_{\mathrm{lat}}x^{-1}J_{\mathrm{lat}}^{-1}`$

  shows that $`x^\dagger`$ also reduces to $`I`$ there. By the entry reduction map ([Definition A.108](../definitions/grh_reduce_at_2.md)), for every entry $`a`$ of $`x-I`$ both $`\mathrm{red}_w(a)`$ and $`\mathrm{red}_w(\bar a)`$ vanish at all chosen $`w`$. The CM involution is taken on the finite adeles, where the component of $`\bar a`$ at $`w`$ comes from $`a`$ at $`\bar w`$. The divisibility criterion of *Filling data attached to admissible data* now gives $`a\in g\widehat{\mathcal O}_E`$, and its converse gives identity reduction for any $`x\in K`$ with this entrywise divisibility. In the notation of [Lemma A.91](grh_mem_unitary_level_of_bessel_u_mul.md) we therefore have

  $`\displaystyle K(g)=\ker(\mathrm{red})=K_{\widehat{\mathcal O}_E}(g), \qquad K=K_{\widehat{\mathcal O}_E}(1).`$

- *Factorization after reduction.* The Weil datum supplies the integral trace-one element (*The trace-one element of the Weil data*) $`(1-j_W^{-1})/2`$, where $`j_W`$ is its distinguished element ([Definition A.85](../definitions/grh_weil_data.md)). Since $`J_{\mathrm{lat}}`$ is a Hermitian unit, *Bessel subgroup $`S`$ equals $`U\cdot H`$* gives $`\mathsf B=\mathsf U\mathsf H`$ for the Bessel subgroup $`\mathsf B`$ over the finite adeles. If $`uh\in\mathsf B\cap K`$ with $`u\in\mathsf U`$ and $`h\in\mathsf H`$, apply [Lemma A.91](grh_mem_unitary_level_of_bessel_u_mul.md) with $`Q=\widehat{\mathcal O}_E`$ and modulus $`1`$. Here $`K_Q(1)=K`$, so the criterion gives $`h\in K`$ and hence $`u=(uh)h^{-1}\in K`$. Conversely, taking $`h=1`$ or $`u=1`$ in the same equivalence shows $`\mathsf U\subseteq\mathsf B`$ and $`\mathsf H\subseteq\mathsf B`$, so $`(\mathsf U\cap K)(\mathsf H\cap K)\subseteq\mathsf B\cap K`$. Since $`\mathrm{red}`$ is a homomorphism, $`\bar B=\bar U\bar H`$, where $`\bar U=\mathrm{red}(\mathsf U\cap K)`$ and $`\bar H=\mathrm{red}(\mathsf H\cap K)`$.

  If an element of $`\bar U\cap\bar H`$ has lifts $`u\in\mathsf U\cap K`$ and $`h\in\mathsf H\cap K`$, then $`u^{-1}h\in K(g)`$. Apply the same criterion at modulus $`g`$, with $`u^{-1}\in\mathsf U`$, to get $`h\in K(g)`$. The common reduction is the identity. Therefore every element of $`\bar B`$ has a unique factorization in $`\bar U\bar H`$, and $`|\bar B|=|\bar U|\,|\bar H|`$.
- *Cardinality of $`\bar H`$.* Here $`\mathsf H`$ is the Bessel middle subgroup of $`G_f=U(J_{\mathrm{lat}})`$: the elements $`g`$ with $`g_{ij}=\delta_{ij}`$ whenever $`j`$ is an $`e_a`$, $`e^*_a`$ or $`z`$ index. Equivalently, these are the elements fixing those basis vectors, which is the convention of *Every element of the Bessel subgroup $`H`$ is in the image of the embedding of $`U(1_\kappa)`$ when N is a unit*. Write $`J_{\mathrm{std}}=J_{T_N}`$ for the standard split Gram matrix with middle block $`\mathrm{diag}(I_{X_0},-N)`$, and $`\mathsf H_{\mathrm{std}}`$ for the corresponding middle subgroup of $`U(J_{\mathrm{std}})`$. Let $`B=B^{\mathrm{lat}}(\mathfrak s,\pi_f)`$ be as in Condition (1). Its columns agree with those of the identity except at $`k_0`$ (*Gram matrix in the Bessel lattice basis*), so $`B`$ and $`B^{-1}`$ fix every $`e_a`$, $`e^*_a`$ and $`z`$. Since $`\pi_f\overline{\pi_f}=N`$, the Gram identity of that lemma gives $`J_{\mathrm{lat}}=B^{\mathrm H}J_{\mathrm{std}}B`$. Hence $`g^{\mathrm H}J_{\mathrm{lat}}g=J_{\mathrm{lat}}`$ holds if and only if $`(BgB^{-1})^{\mathrm H}J_{\mathrm{std}}(BgB^{-1})=J_{\mathrm{std}}`$, so $`c_B\colon g\mapsto BgB^{-1}`$ is a group isomorphism $`U(J_{\mathrm{lat}})\to U(J_{\mathrm{std}})`$. If $`g`$ fixes one of the vectors $`e\in\{e_a,e^*_a,z\}`$, then $`BgB^{-1}e=Bge=Be=e`$. Thus $`c_B(\mathsf H)\subseteq\mathsf H_{\mathrm{std}}`$, and the same argument for $`c_B^{-1}`$ gives $`c_B(\mathsf H)=\mathsf H_{\mathrm{std}}`$.

  We now show $`\mathsf H_{\mathrm{std}}=\iota_{\mathfrak s,N}(H_f)`$. For the inclusion $`\subseteq`$, the rational integer $`N\ne0`$ is a unit of $`\mathbb A_{E,f}`$ ([Definition A.650](../definitions/grh_incl_h_fin.md)), so *Every element of the Bessel subgroup $`H`$ is in the image of the embedding of $`U(1_\kappa)`$ when N is a unit* writes every element of $`\mathsf H_{\mathrm{std}}`$ as $`\iota_{\mathfrak s,N}(u)`$ with $`u\in H_f`$. This proves the forward inclusion. For the reverse inclusion, let $`h\in H_f`$. Then $`\iota_{\mathfrak s,N}(h)=\mathrm{diag}(I,h,1,I)`$ lies in $`U(J_{\mathrm{std}})`$ ([Definition A.156](../definitions/grh_to_bessel_h.md)). Its columns at the indices $`e_a`$, $`z`$ and $`e^*_a`$ are the corresponding standard basis vectors, so it fixes those vectors and lies in $`\mathsf H_{\mathrm{std}}`$. Applying $`c_B^{-1}`$ and the definition $`\iota(h)=B^{-1}\iota_{\mathfrak s,N}(h)B`$ of the inclusion ([Definition A.650](../definitions/grh_incl_h_fin.md)), we get $`\mathsf H=B^{-1}\mathsf H_{\mathrm{std}}B=\iota(H_f)`$.

  Consequently $`\mathsf H\cap K=\iota(H_f)\cap K=\iota(\iota^{-1}(K))`$. The forward direction of the claim proved in Condition (1), computed with the actual lattice parameter $`p=\pi_f`$, gives $`\iota^{-1}(K)\subseteq K_0`$. Hence $`\iota^{-1}(K)=K_0\cap\iota^{-1}(K)=L_H`$ and $`\mathsf H\cap K=\iota(L_H)`$. Thus $`\bar H=\mathrm{red}(\iota(L_H))`$ is the image of the homomorphism $`\mathrm{red}\circ\iota`$ on $`L_H`$. Its kernel is $`\{h\in L_H:\iota(h)\in K(g)\}=L_H\cap\iota^{-1}(K(g))`$. By Condition (1) this is $`L_H\cap K_c`$. Since $`K(g)\subseteq K`$, we have $`K_c=\iota^{-1}(K(g))\subseteq\iota^{-1}(K)=L_H`$, so the kernel is $`K_c`$. Since $`K_c\subseteq L_H\subseteq K_0`$ and both indices in $`K_0`$ were computed above and are finite, the tower law gives

  $`\displaystyle |\bar H|=[L_H:K_c]=\frac{[K_0:K_c]}{[K_0:L_H]}=|P_H|.`$

- *Cardinality of $`\bar U`$.* For each chosen $`w`$, let $`V_w`$ be the block upper unitriangular group over $`k_w`$ for the level function $`\ell`$ in [Definition A.57](../definitions/grh_fi_level.md). Its diagonal blocks are identities and its blocks below the diagonal are zero. The entry conditions defining $`\mathsf U`$ imply that $`\bar U`$ lies in $`\prod_{i=0}^1\prod_{w\in\mathcal P_i}V_w`$ (*Block unitriangular subgroup of the split unitary group*).

  The chosen family is injective and disjoint from its conjugate. For each chosen $`w`$, lift the entries of the prescribed matrix above the diagonal blocks to $`\mathcal O_{E_w}`$, keeping the diagonal blocks equal to the identity and the lower blocks zero. Call this matrix $`X_w`$. Write $`J_w`$ for the $`w`$-component of $`J_{\mathrm{lat}}`$ and $`\sigma_w:E_{\bar w}\to E_w`$ for the isomorphism induced by CM conjugation. Set the component at $`\bar w`$ by

  $`\displaystyle \sigma_w(X_{\bar w})^{\mathsf T}=J_w X_w^{-1}J_w^{-1}.`$

  The assignments are independent because the conjugate pairs are disjoint (*Filling data attached to admissible data*).

  Let $`P_{\mathrm{hyp}}`$ swap each pair of hyperbolic indices and fix the middle block. We have $`J_w=D_wP_{\mathrm{hyp}}`$ with $`D_w=\mathrm{diag}(I,T^{\mathrm{lat}}_{\mathfrak s}(N)_w,I)`$ invertible over $`\mathcal O_{E_w}`$ and block diagonal for $`\ell`$. Since $`P_{\mathrm{hyp}}`$ sends level $`\ell`$ to level $`2\varrho-\ell`$, it conjugates upper block unitriangular matrices to lower block unitriangular matrices. This makes $`J_w X_w^{-1}J_w^{-1}`$ lower block unitriangular. Transposition gives the upper block shape (*Shape of a Hermitian Space with a Distinguished Index*) for $`X_{\bar w}`$, and $`\sigma_w^{-1}`$ preserves integrality.

  Set every remaining component equal to the identity. The resulting tuple $`X`$ is a finite adele matrix with $`X`$ and $`X^{-1}`$ integral at every place. At $`w`$ its unitary equation is $`\sigma_w(X_{\bar w})^{\mathsf T}J_w X_w=J_w`$. The equation at $`\bar w`$ follows by conjugating and transposing, using that $`J_{\mathrm{lat}}`$ is Hermitian. The other components satisfy the equation because they are identities. Thus $`X\in\mathsf U\cap K`$ reduces to the prescribed tuple, proving $`\bar U=\prod_{i=0}^1\prod_{w\in\mathcal P_i}V_w`$ ([Definition A.98](../definitions/grh_af.md) and [Definition A.46](../definitions/grh_int_gl_2.md)).

  Among the $`2\varrho`$ singleton levels there are $`\binom{2\varrho}{2}`$ free entries. Each singleton level also contributes $`k+1`$ free entries paired with the middle level. The total at each chosen place is

  $`\displaystyle \binom{2\varrho}{2}+2\varrho(k+1)=\varrho(2k+2\varrho+1).`$

  Every family $`\mathcal P_i`$ has $`f`$ places of residue cardinality $`g_i`$. Multiplying the local counts and using the factorization of $`\bar B`$ gives

  $`\displaystyle |\bar U|=(g_0g_1)^{f\varrho(2k+2\varrho+1)}=g^{f\varrho(2k+T)}, \qquad |\bar B|=g^{f\varrho(2k+T)}|P_H|.`$

**Step 5 (Mass ratio and Condition (13)).** Write $`E^+`$ for the maximal real subfield, $`D_+=\mathrm{disc}(E^+)`$, $`R_E=\widehat{\mathcal O}_E`$, and $`R_+=\widehat{\mathcal O}_{E^+}`$. At each finite place of $`E^+`$ the fixed subalgebra in the local quadratic field or split algebra is the base field, and an element of the base field is integral there exactly when its image is integral. Taking restricted products gives $`\mathbb A^+=\mathbb A_{E^+,f}`$ and $`R_E\cap\mathbb A^+=R_+`$. For the standard finite characters, $`\psi_f(x)=\psi_{+,f}(\mathrm{Tr}_{E/E^+}x)`$: choose $`a\in E`$ with $`x-a\in R_E`$, use that its trace lies in $`R_+`$, and apply transitivity of trace to $`a`$ in the defining formula (*The standard additive character of the finite adeles*).

The integral trace-one element $`\tau_W=(1-j_W^{-1})/2`$ gives $`\mathrm{Tr}_{E/E^+}(R_E)=R_+`$, since $`y=\mathrm{Tr}_{E/E^+}(y\tau_W)`$ for $`y\in R_+`$. Thus

```math
\mathcal D_f=\{z\in\mathbb A^+:\psi_f(zx)=1\text{ for all }x\in R_E\}
=\mathfrak D_{E^+/\mathbb Q}^{-1}R_+.
```

The inverse-different description and the self-dual measure normalization are as in Tate [John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, cf. §2.2, Lemma 2.2.3 and Theorem 2.2.2, pp. 309–310, §3.3, Corollary 3.3.1, pp. 325–327, and §4.1, p. 328]. Indeed, after restricting the trace identity to $`z\in\mathbb A^+`$ the annihilator is the trace dual of $`R_+`$, as one sees place by place by testing $`\mathrm{Tr}_{E^+_v/\mathbb Q_p}(zy)`$ against $`\mathbb Z_p`$. The index $`[\mathcal D_f:R_+]=|D_+|`$ is the absolute determinant of the integral trace matrix. For any number field $`M`$, let $`\mu_M`$ be additive self-dual Haar measure for the standard adelic character, whose infinite factors are $`dx`$ at real places and $`2\,dx\,dy`$ at complex places. Its finite part gives $`\widehat{\mathcal O}_M`$ volume $`|\mathrm{disc}(M)|^{-1/2}`$. To see the finite normalization, the Fourier transform of the indicator of the local integers is their volume times the indicator of the local inverse different. Applying Fourier inversion twice gives the product of those volumes as $`1`$. The local index is the norm of the local different, and the product of the indices is the absolute discriminant.

Fix $`k\le j<r`$, put $`q=j+1\ge3`$ and $`L_q=R_E^q`$. The lattice $`L_q`$ is compact open because $`R_E`$ is the compact open product of the local integer rings (Cassels [J. W. S. Cassels, *Global fields (in J. W. S. Cassels and A. Fröhlich (eds.), Algebraic Number Theory)*, Ch. II, §13, pp. 62–63, and §14, p. 63]). Take

```math
dw=(2^f\mu_{E,f})^{\otimes q},\qquad dz=|D_+|^{-1/2}\mu_{E^+,f}.
```

The volume of $`L_q`$ for $`dw`$ is $`V_E^q`$. The volume of $`\mathcal D_f`$ for $`\mu_{E^+,f}`$ is $`|D_+|^{1/2}`$, so its $`dz`$-volume is $`1`$. Also $`E/E^+`$ is unramified at every finite prime. If it were ramified above residue characteristic $`p`$, conjugation would act trivially on the residue field there. Choose $`\ell\in\{5,7\}`$ with $`\ell\ne p`$ and use the primitive $`\ell`$th root in $`E`$ supplied by Step 1. Reduction preserves its order because the prime-to-$`p`$ roots of unity reduce injectively by Hensel's lemma. Conjugation inverts it, so conjugation cannot act trivially on the residue field. The relative discriminant is therefore the unit ideal, and the discriminant tower formula [Neukirch, *Algebraic Number Theory*, Ch. III, Cor. (2.10), p. 202] gives $`|D_E|=|D_+|^2`$.

Define

```math
F_q(z)=\int_{L_q}\psi_f\bigl(\tfrac12 z(w^{\mathrm H}w-1)\bigr)\,dw,\qquad z\in\mathbb A^+ .
```

If $`z\in\mathcal D_f`$ and $`w\in L_q`$, then $`u=w^{\mathrm H}w-1\in R_+`$ and $`\tau_Wu\in R_E`$. Since $`\mathrm{Tr}_{E/E^+}(zu/2)=zu=\mathrm{Tr}_{E/E^+}(z\tau_Wu)`$, the phase is $`\psi_f(z\tau_Wu)=1`$. Consequently $`F_q`$ equals $`V_E^q`$ on $`\mathcal D_f`$.

Take $`(u,v,n)=(\varrho+1,2\varrho,1)`$ in the ideal zeta estimate (*Power bound for the ideal zeta sum of the integral finite adeles*). Its hypothesis holds by $`(\varrho+1)[E:\mathbb Q]\le 2^{2\varrho}`$. With $`\mu=3\varrho+5`$, it gives $`\zeta_{R_E}(\mu)\le 1+2^{-\varrho-1}\le 2`$. We have $`2(\mu+1)=6\varrho+12\le k<q`$, since $`k\ge 1000(2\varrho+2)^9`$. We prove the integrated estimate directly for $`F_q`$. Write $`\mathcal N(w)=w^{\mathrm H}w=\sum_{i=1}^q\bar w_iw_i`$ for the identity Hermitian form. Put

```math
H_q(z)=\int_{L_q}\psi_f\bigl(z\mathcal N(w)/2\bigr)\,dw .
```

The target $`1`$ gives $`F_q(z)=\psi_f(-z/2)H_q(z)`$, hence $`|F_q(z)|=|H_q(z)|`$. For $`z\in\mathbb A^+`$ set

```math
I_z=\{u\in R_E:\psi_f(zux)=1\ \text{for all }x\in R_E\},
\qquad M_z=|R_E/I_z|.
```

The character law and multiplication inside $`R_E`$ show that $`I_z`$ is an ideal of $`R_E`$. Choose a positive integer $`a`$ clearing the finitely many nonintegral local components of $`z`$, so $`az\in R_E`$. As $`\psi_f`$ is trivial on $`R_E`$, $`aR_E\subseteq I_z`$. The subgroup $`aR_E`$ is open because multiplication by $`a`$ is a homeomorphism on the finite adeles, and it has finite index in the compact group $`R_E`$. Thus $`I_z`$ is open of finite index, and its volume for the one-coordinate measure $`2^f\mu_{E,f}`$ is $`V_E/M_z`$.

For any $`y\in\mathbb A_{E,f}`$ the trace identity above gives $`\psi_f((y+\bar y)/2)=\psi_f(y)`$. Indeed, the relative traces of $`(y+\bar y)/2`$ and $`y`$ are equal, including at the places above $`2`$. In the square modulus of $`H_q(z)`$ use $`w=v+u`$ and Haar translation invariance. The cross term in $`z(\mathcal N(v+u)-\mathcal N(v))/2`$ is $`(y+\bar y)/2`$ for $`y=z\sum_i\bar v_i u_i`$, since $`\bar z=z`$. By Fubini on the compact domain and the trace identity,

```math
|H_q(z)|^2
=\int_{L_q}\psi_f\bigl(z\mathcal N(u)/2\bigr)
 \left(\int_{L_q}\psi_f\bigl(z\textstyle\sum_i\bar v_i u_i\bigr)\,dv\right)du .
```

Here $`du`$ and $`dv`$ are both the product measure $`dw`$. The inner integral is $`V_E^q`$ when every $`u_i\in I_z`$, because conjugation maps $`R_E`$ onto itself. Otherwise the character on $`L_q`$ is nontrivial, and translating by a point where its value differs from $`1`$ gives zero integral. Taking absolute values therefore gives

```math
|F_q(z)|^2=|H_q(z)|^2
\le V_E^q(V_E/M_z)^q,
\qquad |F_q(z)|\le V_E^q M_z^{-q/2}.
```

For a finite-index ideal $`I`$ of $`R_E`$, write $`M_I=|R_E/I|`$ and $`B_I=\{z\in\mathbb A^+:I_z=I\}`$. For $`z\in B_I`$, the character $`x\mapsto\psi_f(zx)`$ descends to $`R_E/I`$. Two such characters are equal precisely when the parameters differ by an element of $`\mathcal D_f`$. Adding an element of $`\mathcal D_f`$ preserves $`I_z`$, so $`B_I`$ is a union of cosets of $`\mathcal D_f`$. There are at most $`M_I`$ distinct characters on the additive group of $`R_E/I`$, by orthogonality in the $`M_I`$-dimensional space of complex functions on that group. With the prescribed $`dz`$ each coset has volume $`1`$. Hence $`B_I`$ is measurable and $`\int_{B_I}dz\le M_I`$.

The strata partition $`\mathbb A^+`$. The finite zeta bound makes the family of finite-index ideals countable, since every summand $`M_I^{-\mu}`$ is positive. The function $`F_q`$ is continuous by continuity of the finite character and dominated convergence on $`L_q`$, where the integrand has modulus one (*Continuity of the standard additive character on the finite adeles*). Using $`q/2\ge\mu+1`$ and the definition of $`\zeta_{R_E}`$ (*Ideal zeta sum of a subring*) now gives

```math
\int_{\mathbb A^+}|F_q(z)|\,dz\le V_E^q\sum_I M_I^{1-q/2}\le V_E^q\zeta_{R_E}(\mu)\le(1+2^{-\varrho-1})V_E^q .
```

In particular the complex integral is absolutely convergent. Setting $`Z_j=V_E^{-q}\int_{\mathbb A^+}F_q(z)\,dz`$, the two integrals over $`\mathcal D_f`$ satisfy $`\int_{\mathcal D_f}F_q(z)\,dz=\int_{\mathcal D_f}|F_q(z)|\,dz=V_E^q`$. Subtracting these contributions gives

```math
|Z_j-1|\le V_E^{-q}\int_{\mathbb A^+\setminus\mathcal D_f}|F_q(z)|\,dz\le 2^{-\varrho-1} .
```

Let $`G_q=U(I_q)`$ over $`E^+`$, write $`G_{q,\mathrm{fin}}=G_q(\mathbb A_{E^+,f})`$ and $`\Gamma_q`$ for the finite image of $`G_q(E^+)`$, and put $`K_q=G_{q,\mathrm{fin}}\cap\mathrm{GL}_q(R_E)`$. Let $`n_q=\{1,\ldots,q\}`$. In standard coordinates $`G_{q,\mathrm{fin}}`$ is $`G_f(E,n_q)`$ as a topological group. The shift $`i\mapsto i-1`$ identifies $`n_q`$ with the coordinate set $`\{0,\dots,q-1\}`$ of [Definition A.173](../definitions/grh_mass_2.md), and it preserves the identity form, integrality and rationality, so the masses $`m_q`$ and $`m_j`$ below are the class sums for these groups. The finite adelic points of the identity-form unitary group are the matrices over $`\mathbb A_{E,f}`$ with $`h^*h=I_q`$, with conjugation from $`E/E^+`$ and the finite adelic topology. Since $`R_E=\widehat{\mathcal O}_E`$, intersecting with $`\mathrm{GL}_q(R_E)`$ identifies $`K_q`$ with $`K_f(E,n_q)`$ (the ambient group and its integral subgroup in [Definition A.132](../definitions/grh_kf.md)). For the empty reduction family the congruence subgroup equals $`K_f(E,n_q)`$, so [Lemma A.148](grh_is_open_level_of.md) gives openness. Compactness follows from *Compactness of the integral subgroup $`K_0`$ of the finite adelic unitary group.*. Thus $`K_q`$ is a compact open level ([Definition A.137](../definitions/grh_is_level_2.md)). Define

```math
T_q(h)=\sum_{\substack{x\in E^q\\ x^{\mathrm H}x=1}}\mathbf 1_{L_q}(h^{-1}x),\qquad
W_q=\sum_{[h]\in\Gamma_q\backslash G_{q,\mathrm{fin}}/K_q}
 \frac{T_q(h)}{|\Gamma_q\cap hK_qh^{-1}|}.
```

The target $`1`$ is fixed by conjugation and is positive at each of the $`f`$ real places of $`E^+`$. Each count is finite because $`hL_q`$ is contained in $`a^{-1}L_q`$ for some positive integer $`a`$, and all archimedean coordinates of a norm-one vector are bounded. The test function $`\mathbf 1_{L_q}`$ is locally constant, compactly supported and $`K_q`$-invariant.

We apply Weil's Theorem 5 and equation (41) (Note: A. Weil, [*Sur la formule de Siegel dans la théorie des groupes classiques*](https://doi.org/10.1007/BF02391774), *Acta Math.* 113 (1965), pp. 76–77.) The page references below refer to that article. In Weil's notation take the base field $`k=E^+`$ (a number field, so of characteristic $`\ne2`$ as Chapter II requires, p. 24). Take $`\mathcal A_k=M_q(E)`$ with the involution $`u^\iota={}^t\bar u`$, which is type (I) of no. 18 (p. 29) with division algebra $`\mathfrak k=E`$, involution complex conjugation, $`h=I_q`$ and $`\eta=1`$. Take $`X_k=M_{q,1}(E)=E^q`$, a module of rank $`n=1`$ with $`m=q`$ (no. 18, p. 30). By no. 19 (p. 30), $`I(X)_k`$ is the space of $`1\times1`$ matrices $`w`$ with $`w=\bar w`$, that is $`E^+=k`$, and $`i_X(x)={}^t\bar x\,x=\mathcal N(x)`$. Weil's group $`G=\{u\in\mathcal A:uu^\iota=1\}`$ (no. 22, p. 33) is $`G_q`$, acting on $`X`$ by left multiplication. Theorem 5 (pp. 76–77) has four hypotheses.

- (1) $`\mathcal A_k`$ is of type (I), and $`X_k`$ satisfies (B), i.e. $`m>2n+4\epsilon-2`$.
- (2) There is a place $`v`$ of $`k`$ with $`U(0)_v\ne\emptyset`$.
- (3) There is a subgroup $`G'_v`$ of $`G_v`$ acting transitively on $`U(i)_v`$ for every $`i\in I(X)_k`$.
- (4) There is a positive measure $`\nu`$ on $`G_A/G_k`$, invariant under $`G'_v`$, with $`\nu(G_A/G_k)=1`$ and $`I_\nu(\Phi)=\int_{G_A/G_k}\sum_{\xi\in X_k}\Phi(u\xi)\,d\nu(u)`$ absolutely convergent for every $`\Phi\in\mathcal S(X_A)`$.

Here, for a field $`K\supseteq k`$, $`U(i)_K`$ is the set of points of $`i_X^{-1}(\{i\})`$ in $`X_K`$ that are of maximal rank in $`X_K`$ (no. 43, p. 61). An element $`x`$ is of maximal rank when the submodule $`\mathcal A x`$ is all of $`X`$ (no. 16, p. 28). The conclusion (41) states that for every $`i\in I(X)_k`$

```math
\int_{G_A/G_k}\sum_{\xi\in U(i)_k}\Phi(u\xi)\,d\nu(u)=\int\Phi\,d\mu_i ,
```

where $`\mu_i=|\theta_i|_A`$ on $`U(i)_A`$ for the gauge $`\theta_i(x)=(dx/di_X(x))_i`$ of Theorem 2 (pp. 62–63). The theorem adds that this holds in particular for $`\nu`$ the Haar measure of $`G`$ normalized by $`\nu(G_A/G_k)=1`$. We verify the four hypotheses.

(1) By Lemma 9 (p. 31), $`\epsilon=\delta'/\delta`$, where $`\delta=[E:E^+]=2`$ and $`\delta'=1`$ is the $`k`$-dimension of $`\{\xi\in E:\bar\xi=\eta\xi\}=E^+`$. Thus $`\epsilon=1/2`$, and (B) reads $`q>2`$, which holds since $`q\ge3`$.

(4) Take $`\nu`$ to be Haar measure normalized to total mass $`1`$. It is invariant under every $`G'_v`$. Proposition 8 (p. 75) states that for type (I) the integral $`I(\Phi)`$ converges absolutely for every $`\Phi\in\mathcal S(X_A)`$ whenever $`r=0`$. Here $`r`$ is the index of $`h`$, the $`\mathfrak k`$-dimension of a maximal totally isotropic subspace of $`E^q`$ for $`h`$. For $`x\in E^q\setminus\{0\}`$, the element $`x^{\mathrm H}x`$ is a sum of nonnegative terms, not all zero, at each real place of $`E^+`$, so $`x^{\mathrm H}x\ne0`$. Hence $`h=I_q`$ is anisotropic and $`r=0`$. Weil adds (p. 75) that $`G_A/G_k`$ is then compact, so its Haar volume is finite and the normalization makes sense.

(2) and (3). Choose a finite place $`v`$ of $`E^+`$ below any chosen filling place from *Filling data attached to admissible data*. Such a place exists since $`f\ge k>0`$, and $`v`$ splits in $`E`$ because the chosen place and its conjugate are distinct. Write $`F_v=k_v`$, so that $`E\otimes_{E^+}F_v=F_v\times F_v`$ with conjugation swapping the factors. Then $`\mathcal A_v=M_q(F_v)\oplus M_q(F_v)`$ with involution $`(u_1,u_2)\mapsto({}^tu_2,{}^tu_1)`$, which is Weil's type (II) of no. 21 (p. 32). Also $`X_v=F_v^q\oplus F_v^q`$ with componentwise action. Write $`x=(u,y)`$ and $`\lambda={}^ty`$. Then $`\mathcal A_vx=M_q(F_v)u\oplus M_q(F_v)y`$, so $`x`$ is of maximal rank exactly when $`u\ne0`$ and $`\lambda\ne0`$. Since conjugation swaps the components, $`i_X(x)=x^{\mathrm H}x`$ is the diagonal element $`\lambda(u)`$ of $`F_v`$. Hence

```math
U(i)_v=\{(u,\lambda):u\ne0,\ \lambda\ne0,\ \lambda(u)=i\}\qquad(i\in F_v).
```

The points of $`X_v`$ with exactly one of $`u,\lambda`$ equal to zero lie in $`i_X^{-1}(0)`$ but are not of maximal rank. They do not belong to $`U(0)_v`$, so the hypothesis does not concern them. Since $`q\ge2`$, $`(e_1,e_2^{\mathsf T})\in U(0)_v`$, which proves (2). By no. 22 (p. 33), $`G_v`$ consists of the pairs $`(g,{}^tg^{-1})`$ with $`g\in\mathrm{GL}_q(F_v)`$, acting by $`(u,\lambda)\mapsto(gu,\lambda g^{-1})`$. Take $`G'_v=G_v`$. Let $`i\ne0`$ and $`(u,\lambda)\in U(i)_v`$. Then $`F_v^q=\ker\lambda\oplus F_vu`$, and the matrix $`g`$ whose first $`q-1`$ columns are a basis of $`\ker\lambda`$ and whose last column is $`u`$ satisfies $`ge_q=u`$ and $`\lambda g=ie_q^{\mathsf T}`$. Thus $`(u,\lambda)=g\cdot(e_q,ie_q^{\mathsf T})`$. Now let $`i=0`$, so $`u\in\ker\lambda`$. Complete $`b_1=u`$ to a basis $`b_1,\dots,b_{q-1}`$ of $`\ker\lambda`$ and add $`b_q`$ with $`\lambda(b_q)=1`$. The matrix $`g=(b_1,\dots,b_q)`$ gives $`(u,\lambda)=g\cdot(e_1,e_q^{\mathsf T})`$. Hence $`G_v`$ is transitive on every $`U(i)_v`$, which proves (3).

For $`i=1`$ the maximal-rank condition is automatic at every place. At a split place $`\lambda(u)=1`$ forces $`u\ne0`$ and $`\lambda\ne0`$. At every other place, archimedean ones included, $`\mathcal A_v=M_q(E_v)`$ with $`E_v`$ a field, and the rank of a column is its matrix rank (no. 18, p. 30), so every nonzero column is of maximal rank. The same holds over $`E`$. Therefore $`U(1)_k`$ is the set of all $`\xi\in E^q`$ with $`\xi^{\mathrm H}\xi=1`$, and $`U(1)_A`$ is the whole adelic norm-one fibre. Take $`\nu`$ as in (4) and the Schwartz–Bruhat function

```math
\varphi(w)=\mathbf 1_{L_q}(w_f)\prod_{v\in\Sigma_\infty}e^{-2\pi\sum_{i=1}^q|w_{i,v}|^2}.
```

The archimedean factor is $`G_q(E^+_\infty)`$-invariant and is $`e^{-2\pi f}`$ on the norm-one fibre. Equation (41) with $`i=1`$ identifies the probability average of $`\sum_{\xi^{\mathrm H}\xi=1}\varphi(u\xi)`$ with $`\int\varphi\,d\mu_1`$.

Next, the measures. Weil fixes on $`k_v`$ the self-dual Haar measure $`|dx|_v`$, and on $`X_v`$ the measure $`|dx|_v`$ coming from a $`k`$-basis $`X^\circ`$ of $`X_k`$ (no. 3, pp. 9–10). He shows that $`|dx|_A=\prod_v|dx|_v`$ is the Tamagawa measure, the Haar measure for which $`X_A/X_k`$ has measure $`1`$. The same page states that the self-dual measure on an adele ring for a character trivial on the rational points is the measure giving the quotient volume $`1`$. Applied to $`E`$ and $`E^+`$, this says that $`\prod_v\lambda_v=\mu_E^{\otimes q}`$ gives $`(\mathbb A_E/E)^q=X_A/X_k`$ volume $`1`$, and that $`\prod_v\eta_v=\mu_{E^+}`$ gives $`\mathbb A_{E^+}/E^+`$ volume $`1`$. Hence $`\prod_v\lambda_v=|dx|_A`$. Since $`I(X)_k=k`$ has the basis $`1`$, $`\eta_v=|di|_v`$ at every place. Write $`\lambda_v=c_v|dx|_v`$ with $`c_v>0`$. For almost all $`v`$ both measures give $`L_v`$ volume $`1`$: $`L_v`$ is then the lattice $`X_v^\circ`$ spanned by $`X^\circ`$, and the integers have volume $`1`$ for both normalizations. Hence $`c_v=1`$ for almost all $`v`$. Comparing the two products on an open subgroup $`\prod_{v\in S}X_v\times\prod_{v\notin S}L_v`$ then gives $`\prod_vc_v=1`$. In local submersion coordinates, $`\theta_1=dx/di_X`$ is the fibre measure $`|\theta_1|_v`$ with $`|dx|_v=|\theta_1|_v\,|di|_v`$. The local fibre measure obtained by dividing $`\lambda_v`$ by $`\eta_v`$ along $`\mathcal N`$, which is the local gauge used below, is therefore $`c_v|\theta_1|_v`$.

Lemma 19 (p. 61) states that $`1`$ is a system of convergence factors for $`U(i)`$ and that $`\mu_i=|\theta_i|_A`$. Its proof records that, for $`\Phi=\prod_v\Phi_v`$ chosen as in no. 42 ($`\Phi_v\in\mathcal S(X_v)`$ for all $`v`$, and $`\Phi_v`$ the characteristic function of $`X_v^\circ`$ for almost all $`v`$, p. 60),

```math
\int\Phi\,d\mu_i=\prod_v\int_{U(i)_v}\Phi_v\,|\theta_i|_v ,
```

and no. 42 (pp. 59–61) shows that this product, $`F_\Phi(i)=\prod_vF_v(i)`$ in Weil's notation, converges absolutely. The standing hypotheses of no. 42 are (B), verified above, and $`X_k\cong X_k^*`$. The latter holds because $`X_k^*`$ is also a module of rank $`n`$ (no. 20, p. 31), and in type (I) modules of the same rank are isomorphic (no. 16, p. 28). Our $`\varphi`$ has this product form, since $`L_v=X_v^\circ`$ for almost all $`v`$. Because $`\prod_vc_v=1`$, with only finitely many factors different from $`1`$, it follows that $`\int\varphi\,d\mu_1`$ equals the product, over the real places of $`E^+`$ and the finite places, of the local integrals of $`\varphi_v`$ over the norm-one fibre for the local gauges built from $`\lambda_v`$ and $`\eta_v`$, and this product converges absolutely.

Invert representatives to identify Weil's right quotient with the left quotient used here. For the probability average, the quotient cell above $`[h]`$ is the image of $`G_q(E^+_\infty)\times hK_q`$. Its quotient volume before normalization is $`\mathrm{vol}(G_q(E^+_\infty))\mathrm{vol}(K_q)/|\Gamma_q\cap hK_qh^{-1}|`$, since the stabilizer of the finite coset acts freely by left translation on this product. The finite class set and finite stabilizers are as in [Lemma A.174](grh_mass_pos.md). The total volume is the same common volume factor times $`m_q=\mathrm{mass}(E,q)`$ by [Definition A.173](../definitions/grh_mass_2.md). Consequently the average is $`e^{-2\pi f}W_q/m_q`$.

At a real place, the pushforward of $`2\,dx\,dy`$ by $`z\mapsto |z|^2`$ has density $`2\pi`$ on $`(0,\infty)`$ by polar coordinates. For $`q`$ coordinates the density at $`a>0`$ is $`(2\pi)^qa^{q-1}/(q-1)!`$, by integrating over the simplex of $`q`$ nonnegative numbers with sum $`a`$. The Gaussian inserts $`e^{-2\pi a}`$. Thus the gauge integral at $`a=1`$ at each real place is $`(2\pi)^qe^{-2\pi}/(q-1)!`$.

For the finite factor, fix a finite place $`v`$ of $`E^+`$, put $`F_v=E_v^+`$, and write $`A_v=E\otimes_{E^+}F_v`$, with its quadratic involution and its ring of integers $`\mathcal O_{A_v}`$ (the product of the two integer rings in the split case). Put $`L_v=\mathcal O_{A_v}^{\,q}`$, $`\lambda_v=\mu_{E,v}^{\otimes q}`$ (the product across the two factors in the split case), and $`\eta_v=\mu_{E^+,v}`$. At an integral point $`w`$ with $`\mathcal N(w)=1`$, the differential in the direction $`aw`$ is $`a+\bar a`$ for $`a\in A_v`$. This takes every value in $`F_v`$, since for $`t\in F_v`$ one may take $`a=t/2`$. Thus one can take analytic coordinates $`(t,y)\in F_v\times F_v^{2q-1}`$ with $`t=\mathcal N(w)`$, by completing $`d\mathcal N`$ to a coordinate system and applying the local inverse function theorem. In each chart, $`\lambda_v`$ has density given by a fixed normalization factor times the absolute Jacobian of the inverse chart, relative to $`\eta_v(dt)\,dy`$ for a fixed additive Haar measure $`dy`$ on $`F_v^{2q-1}`$. Indeed, an $`F_v`$-basis of the rank-two algebra $`A_v`$ identifies $`\lambda_v`$ with a positive multiple of additive Haar measure on $`F_v^{2q}`$. Additive Haar measures on $`F_v^{2q}`$ are proportional, and $`\eta_v(dt)\,dy`$ is one of them. The change-of-variables formula for a local analytic isomorphism between open subsets of $`F_v^{2q}`$ multiplies Haar measure by the $`v`$-adic absolute value of the Jacobian determinant. The determinant is continuous and nonzero, and its absolute value is locally constant. Shrink each chart about its fibre point to the inverse image of a compact-open product box inside $`L_v`$ on which this density is constant.

The norm-one fibre in $`L_v`$ is compact, so finitely many such boxes in their respective charts cover it. Take successive differences of the box preimages to obtain disjoint compact-open subsets. In each chart the image of the resulting piece is compact open and can be partitioned into finitely many disjoint Cartesian products of balls. Indeed, cover it by product balls contained in it, take a finite subcover and subdivide on a common grid of cosets of powers of the maximal ideal in each coordinate. The resulting boxes have the form $`B_\alpha\times V_\alpha`$ and retain the constant density $`c_\alpha`$ of their original chart. The complement of all their preimages in $`L_v`$ is compact and its image under $`\mathcal N`$ misses $`1`$. Choose a ball $`B_v`$ about $`1`$ disjoint from that image and from each $`B_\alpha`$ missing $`1`$, and contained in each $`B_\alpha`$ containing $`1`$. This choice is possible because there are finitely many boxes and the excluded sets are closed.

For any Borel set $`T\subseteq B_v`$, integration in the product coordinates gives

```math
\lambda_v\{w\in L_v:\mathcal N(w)\in T\}
=\eta_v(T)\sum_{\alpha:\,1\in B_\alpha} c_\alpha\,\mathrm{vol}_{dy}(V_\alpha).
```

Dividing the source gauge by the target gauge in the same coordinates gives $`c_\alpha\,dy`$ on the section $`\{1\}\times V_\alpha`$. These sections partition the integral norm-one fibre, so the sum on the right is its local gauge integral, say $`h_v`$. In particular, the pushforward has constant density $`h_v`$ on $`B_v`$, and for each compact-open additive ball $`U_v`$ with $`1+U_v\subseteq B_v`$ the local quotient $`\lambda_v\{w\in L_v:\mathcal N(w)-1\in U_v\}/\eta_v(U_v)`$ equals $`h_v`$.

For an open compact subgroup $`U=\prod_v U_v`$ of $`R_+`$ with $`U_v=\mathcal O_{E^+,v}`$ at almost all finite places, put $`U^\perp=\{z:\psi_{+,f}(zu)=1\ \forall u\in U\}`$. By character orthogonality and self-duality, the quotient of lattice volume by target volume is

```math
\frac{\mu_{E,f}^{\otimes q}\{w\in L_q:\mathcal N(w)-1\in U\}}{\mu_{E^+,f}(U)}
= \int_{U^\perp}\int_{L_q}\psi_{+,f}\bigl(z(\mathcal N(w)-1)\bigr)
 \,d\mu_{E,f}^{\otimes q}(w)\,d\mu_{E^+,f}(z).
```

Take increasing finite sets of finite places exhausting all finite places of $`E^+`$, starting with the places where either additive integer-ring volume differs from $`1`$. For a place in the current finite set, choose $`U_v`$ with $`1+U_v\subseteq B_v`$ and shrink these balls monotonically to $`\{0\}`$ at each such place. Keep $`U_v=\mathcal O_{E^+,v}`$ elsewhere. The left-hand side of the displayed identity is the product of the local quotients by the product Haar normalizations, since both the set $`\{w\in L_q:\mathcal N(w)-1\in U\}=\prod_v\{w_v\in L_v:\mathcal N(w_v)-1\in U_v\}`$ and $`U=\prod_vU_v`$ are products of compact open local factors that equal the local integers, of volume $`1`$, at almost all places. For each unrestricted place the norm is integral on $`L_v`$ and the two volumes are both $`1`$, so its quotient is $`1`$. Each restricted place contributes exactly $`h_v`$, by the local computation above. Hence, for the current finite set $`S'`$ of restricted places, the left-hand side equals $`\prod_{v\in S'}h_v`$ exactly. By the factorization of $`\int\varphi\,d\mu_1`$ established above (Weil's Lemma 19 and no. 42, with the constants $`c_v`$), the finite factor of $`\int\varphi\,d\mu_1`$ is the absolutely convergent product $`\prod_v h_v`$ over all finite places, since $`h_v`$ is the local gauge integral of $`\varphi_v=\mathbf 1_{L_v}`$ over the norm-one fibre. Its partial products over the exhausting sets therefore tend to the finite factor. On the right, the annihilators $`U^\perp`$ increase to $`\mathbb A^+`$, since each finite adele pairs trivially with the local integers at almost all places and with a sufficiently small ball at each remaining place. By the trace identity the inner integral is $`2^{-fq}F_q(z)`$, and $`F_q`$ is absolutely integrable. Dominated convergence and $`d\mu_{E^+,f}=|D_+|^{1/2}dz`$ thus identify the finite factor as $`2^{-fq}|D_+|^{1/2}\int_{\mathbb A^+}F_q(z)\,dz`$. The norm-one orbit identity gives

```math
e^{-2\pi f}\frac{W_q}{m_q}
=2^{-fq}|D_+|^{1/2}
 \left(\frac{(2\pi)^q e^{-2\pi}}{(q-1)!}\right)^f
 \int_{\mathbb A^+}F_q(z)\,dz .
```

Cancel the Gaussian value $`e^{-2\pi f}`$ and use $`|D_+|^{1/2}=|D_E|^{1/4}`$. This proves the normalized identity required in Step 5,

```math
W_q=m_q |D_E|^{1/4}
\left(\frac{\pi^q}{(q-1)!}\right)^f\int_{\mathbb A^+}F_q(z)\,dz.
```

To identify $`W_q`$, let $`e_0\in E^q`$ be the last standard basis vector and let $`\iota_0:G_{j,\mathrm{fin}}\hookrightarrow G_{q,\mathrm{fin}}`$ be the block embedding $`h'\mapsto\mathrm{diag}(h',1)`$. Rational Witt extension makes $`\Gamma_q`$ transitive on rational vectors of norm $`1`$ with stabilizer $`\iota_0(\Gamma_j)`$ at $`e_0`$ (*Witt’s theorem for Hermitian frames with equal Gram matrices*). The involution is nontrivial and a unit vector has its conjugate transpose as a left inverse.

The level $`K_q`$ acts transitively on integral vectors of norm $`1`$. At a split prime, an integral pair $`(u,\lambda)`$ with $`\lambda(u)=1`$ gives a direct decomposition $`\mathcal O_{E^+,v}^q=\ker\lambda\oplus\mathcal O_{E^+,v}u`$. Choosing a basis of the kernel and placing $`u`$ last gives the required matrix and its inverse transpose in the two factors. At a nonsplit prime the extension is unramified, as shown above. An integral vector of norm $`1`$ splits off an orthogonal direct summand, with unimodular Hermitian complement. Every unimodular Hermitian lattice over this unramified local integer ring has an orthonormal basis. In its nonzero residue space a vector of nonzero norm exists, since otherwise polarization of $`\mathcal N(x+ay)`$ for all residue scalars $`a`$ would force all pairings to vanish by nondegeneracy of the quadratic residue trace pairing. Lift that vector and scale its unit norm to $`1`$. For this scaling the norm on units is surjective: the residue norm of finite fields is onto, and at each higher power of a base uniformizer $`\varpi_v`$ the correction $`1+\varpi_v^d a`$ changes the norm by $`1+\varpi_v^d\mathrm{Tr}(a)`$ modulo $`\varpi_v^{d+1}`$, for $`d\ge1`$. The residue trace is onto and completeness gives the desired unit. Splitting off the normalized vector and iterating proves the basis assertion. Place the original norm-one vector last in an orthonormal basis constructed this way. The local matrices and inverses are integral everywhere and therefore give an element of $`K_q`$.

For a representative $`h`$ of a finite double coset, the stabilizer $`\Gamma_q\cap hK_qh^{-1}`$ acts on the eligible rational vectors counted by $`T_q(h)`$. Each orbit contributes the reciprocal of its stabilizer order to $`W_q`$. For an eligible vector $`\gamma e_0`$ the vector $`h^{-1}\gamma e_0`$ lies in $`L_q`$ and has norm $`1`$. Choose $`k'\in K_q`$ with $`k'e_0=h^{-1}\gamma e_0`$. Then $`\gamma^{-1}hk'`$ fixes $`e_0`$ and is $`\iota_0(h')`$ for some $`h'\in G_{j,\mathrm{fin}}`$. Thus each class of pairs $`(h,x)`$ with $`x`$ eligible has a representative $`(\iota_0(h'),e_0)`$, under $`(h,x)\sim(\gamma h k_*,\gamma x)`$ for $`\gamma\in\Gamma_q`$, $`k_*\in K_q`$. For two such representatives both the rational and integral factors must fix $`e_0`$, so their equivalences and stabilizers are those of $`\Gamma_j\backslash G_{j,\mathrm{fin}}/K_j`$. Therefore $`W_q=m_j`$.

It follows that $`m_j=m_{j+1}A_j^{-1}Z_j`$, where

```math
A_j^{-1}=|D_E|^{1/4}\left(\frac{\pi^{j+1}}{j!}\right)^f V_E^{j+1}
=d_E^{f/2}\left(\frac{(2\pi)^{j+1}}{j!\,d_E^{j+1}}\right)^f>0 .
```

Both masses are positive by [Lemma A.174](grh_mass_pos.md), so $`Z_j`$ is positive real. On $`[1/2,3/2]`$ the real logarithm has derivative at most $`2`$, so $`|\log Z_j|\le 2|Z_j-1|\le 2^{-\varrho}`$. Setting $`e_{\mathrm{mass}}=\sum_{j=k}^{r-1}\log Z_j=\log(m_k/m_r)+\sum_{j=k}^{r-1}\log A_j`$, we have $`|e_{\mathrm{mass}}|\le (2\varrho+1)2^{-\varrho}\le r2^{-\varrho}`$. From $`\xi\ge 100\log\beta`$, *Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum* gives $`m=2\varrho+2\ge e^{\xi/2}\ge\beta^{50}`$, hence $`\varrho\ge\beta^{50}/4`$, while $`r\le 3e^{5\xi}\le 3b`$ by Definition 2.11 of the paper and $`\beta\ge10^{12}\xi`$. Since $`(\log 2)\beta^{50}/4\ge 10\beta+\log 12`$, these bounds give $`r2^{-\varrho}\le \tfrac14 b^{-9}`$. Moreover, since $`N\ge b^{101}`$ (*Logarithmic bounds for the different, root discriminant, level prime, and row count*), $`f\le b/1000`$, and $`N\ge 5`$,

```math
0\le f\log\left(\frac{N^k}{N^k-1}\right)\le \frac{f}{N^k-1}\le \frac{2f}{N}\le \frac{2b}{b^{101}}\le \frac14 b^{-9}.
```

Hence

```math
|e_{\mathrm{mass}}|+f\log\left(\frac{N^k}{N^k-1}\right)\le\frac{r}{2^\varrho}+\frac{2f}{N}\le \frac12 b^{-9}\le\log(1+b^{-9}).
```

For Condition (13), use the packet constant with $`c_*`$ as in *The Siegel constant $`c_*`$*. Set $`\mathrm{RHS}_{13}'=\frac{d_0\Delta C_{\mathrm{op}}^f}{V_E^n}\left(\frac{\nu F}{|\mathcal I|}\right)^2`$. Using $`d_0=|\mathcal C|^2|\mathcal I|^2/(\Delta m_r)`$, $`d=\sum_{a=0}^{\varrho-1}(2a+k+1)=\varrho(\varrho+k)`$, $`2d+\varrho=\varrho(2k+2\varrho+1)`$, $`\nu F=(g^{2d+\varrho}/N^k)^fV_E^{-d}|D_E|^{\varrho/4}`$ (the frame scale product $`F`$ is a product of powers of $`\kappa_v^{\mathrm{frame}}`$ and $`N^{-1}`$, hence nonzero by Condition (4) and $`N\ge5`$, so the zero-division convention does not intervene in $`\nu`$), $`|\bar B|/|\mathcal C|=g^{f\varrho(2k+2\varrho+1)}((N^k-1)^f m_k)^{-1}`$, $`C_{\mathrm{op}}=\frac{u_k}{u_r}\frac{2\pi^k}{(k-1)!}`$ with $`u_r/u_k=\prod_{j=k}^{r-1}(2\pi^{j+1}/j!)`$, $`V_E=2^f|D_E|^{-1/2}`$, and $`\sum_{j=k}^{r-1}(j+1)=(2\varrho+1)(k+\varrho+1)=k+2d+n+2\varrho`$, we compute

```math
\begin{aligned}
\frac{A}{\mathrm{RHS}_{13}'}
&=\frac{|\bar B|}{|\mathcal C|\,g^{f\varrho(2k+2\varrho+1)}}\,m_r\,N^{kf}\,\frac{(\pi^k/(k-1)!)^f}{C_{\mathrm{op}}^f}\,|D_E|^{(1-2\varrho)/4}\,V_E^{k+2d+n}\\
&=\left(\frac{N^k}{N^k-1}\right)^f\frac{m_r}{m_k}\prod_{j=k}^{r-1}\left(|D_E|^{1/4}\left(\frac{\pi^{j+1}}{j!}\right)^f V_E^{j+1}\right)
=\left(\frac{N^k}{N^k-1}\right)^f\prod_{j=k}^{r-1} Z_j^{-1}.
\end{aligned}
```

Taking logarithms gives $`\log(A/\mathrm{RHS}_{13}')=-e_{\mathrm{mass}}+f\log(N^k/(N^k-1))\le\log(1+b^{-9})`$, so $`A\le(1+b^{-9})\mathrm{RHS}_{13}'`$, proving (13).

**Step 6 (Conditions (7)–(9)).** Under the bijection $`\beta_{D,\mathrm{row}}\colon I_{Y_0}\xrightarrow{\sim}\{0,\dots,r-1\}`$ ([Definition A.314](../definitions/grh_param_w.md), [Lemma A.312](grh_card_row_index.md)), *The filling data fit the space and lattice at stage zero* gives $`\ell_v(i)=2l^{\mathrm{row}}_v(\beta_{D,\mathrm{row}}(i))`$, and *Strict decrease of the row parameter at every infinite place* makes $`l^{\mathrm{row}}_v`$ strictly decreasing. For $`0\le a<b_0\le k-2`$, *Row parameter at an infinite place* gives $`l^{\mathrm{row}}_v(a)-l^{\mathrm{row}}_v(b_0)=b_0-a`$, so the product over $`0\le a<b_0\le k-2`$ equals $`\prod_{b_0=0}^{k-2}b_0!`$, canceling those factorials in the denominator of $`\deg S_v=\delta_v`$ (*Filling data attached to admissible data*, *The filling data fit the space and lattice at stage zero*). Hence

```math
\delta_v=\frac{\prod_{b_0=k-1}^{r-1}\prod_{a=0}^{b_0-1}\bigl(l^{\mathrm{row}}_v(a)-l^{\mathrm{row}}_v(b_0)\bigr)}{(k-1)!\prod_{j=k}^{r-1}j!},\qquad
Q_\Delta:=\sum_{v\in\Sigma_\infty}\sum_{b_0=k-1}^{r-1}\sum_{a=0}^{b_0-1}\log\bigl(l^{\mathrm{row}}_v(a)-l^{\mathrm{row}}_v(b_0)\bigr).
```

For $`y=w^{\mathrm{nom}}(v)>0`$, the weight formula in [Definition A.360](../definitions/grh_data_w.md) with the base weights of *The parameter b$`_1`$: rounding the quotient a/x up to a multiple of N$`_1`$* and *Rounding the quotient a/x$`_1`$ up to a multiple of N$`_1`$* gives $`w_j(v)=N_1\lceil y/N_1\rceil+jh+h_2`$ for $`h=2h_2=2r^8`$ (*Gap of the admissible data*, [Definition A.355](../definitions/grh_data_h2.md)). The rounding bound (*Closed interval bound for rounding up to a multiple of $`N_1`$*) places the rounded term in $`[y,y+N_1]`$. Since $`N_0\le c_P\le\log\beta/10^{12}\le\xi`$, we have $`\log N_0\le\xi`$. By the tower degree formula ([Definition A.364](../definitions/grh_tower_deg.md)) and the scale bounds for it, $`m`$, $`h`$ and $`h_2`$ (*Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum*), we obtain

```math
\log N_1\le 12\xi+\tfrac15\log\beta\le 13\xi,\qquad
2mh\le e^{(81/2)\xi+29+\log 2}\le e^{41\xi},\qquad
h_2\le e^{40\xi+25}\le e^{41\xi}.
```

Here $`\xi\ge100\log\beta`$ and $`\log\beta>10^{16}`$. Hence $`N_1+2mh+h_2\le 3e^{41\xi}\le e^{42\xi}=x^{42}`$ for $`x=e^\xi`$. For $`k-1\le b_0\le r-1`$, the index $`b_0+2-k`$ lies in $`[1,m]`$, so $`w_{b_0+2-k}(v)\le w^{\mathrm{nom}}(v)+x^{42}`$. The rounded term is at least $`w^{\mathrm{nom}}(v)`$ and the index contributes at least $`h`$. If $`0\le a\le k-2`$, then $`\lfloor k/2\rfloor-1-a-h_2<0`$ and $`1+a-\lfloor k/2\rfloor\le k<h`$, so $`w^{\mathrm{nom}}(v)\le l^{\mathrm{row}}_v(a)-l^{\mathrm{row}}_v(b_0)\le w^{\mathrm{nom}}(v)+x^{42}`$. If $`k-1\le a<b_0\le r-1`$, then $`1\le l^{\mathrm{row}}_v(a)-l^{\mathrm{row}}_v(b_0)=w_{b_0+2-k}(v)-w_{a+2-k}(v)\le w^{\mathrm{nom}}(v)+x^{42}`$ (*Strict decrease of the row parameter at every infinite place*). By *Logarithmic bounds for nominal weights and lift weights*, $`e^{\beta-\xi_1}\le w^{\mathrm{nom}}(v)\le e^{\beta+1}`$, so $`x^{42}/w^{\mathrm{nom}}(v)\le e^{42\xi+\xi_1-\beta}\le x^{-1}`$ and $`\log(w^{\mathrm{nom}}(v)+x^{42})\le\log w^{\mathrm{nom}}(v)+x^{-1}`$. Putting $`\mathcal W=\sum_{v\in\Sigma_\infty}\log w^{\mathrm{nom}}(v)`$ (so $`0<f(\beta-\xi_1)\le\mathcal W\le f(\beta+1)\le 2f\beta`$), summing over all $`m(k-1)`$ pairs with $`a\le k-2`$ and $`\binom{m}{2}`$ pairs with $`k-1\le a<b_0`$, and using $`m(k-1)+\binom{m}{2}\le mr`$ gives

```math
m(k-1)\mathcal W\le Q_\Delta\le m(k-1)\mathcal W+\frac{m^2}{2}\mathcal W+mrfx^{-1}.
```

By *Filling data attached to admissible data* and [Definition A.304](../definitions/grh_log_level_target.md), $`\log N=\lambda_N+\delta_N=\frac{m\mathcal W}{f}+T(L_g+R_d-p)-\frac{15}{2}\beta+\delta_N`$ with $`0\le\delta_N\le\sqrt\beta`$.

For (7), since $`\frac{u_k}{u_r}=\prod_{j=k}^{r-1}\frac{j!}{2\pi^{j+1}}`$, the factorials $`\prod_{j=k}^{r-1}(j!)^f`$ in $`\Delta\Theta^f`$ cancel, giving

```math
\log(\Delta\Theta^f)=Q_\Delta-f\log((k-1)!)-fT\log 2-fT(\varrho+1)\log\pi\le Q_\Delta.
```

Using $`\prod_v|\Phi_v(\varpi)|=d_E^f`$ and $`|\kappa_v^{\mathrm{frame}}|=g|\Phi_v(\varpi)|/(2\pi)`$, we have $`\sum_v\log|\kappa_v^{\mathrm{frame}}|=f(L_g+R_d-p)`$. Set $`A_0=T(L_g+R_d-p)-L_g-\log N`$, so $`A_0\le -\frac{m\mathcal W}{f}-L_g+\frac{15}{2}\beta`$. Meanwhile $`-f n^7 A_0=fn^7(\log N+L_g-T(L_g+R_d-p))\le fn^7(30m\beta+22\beta+mp)\le 53fm^8\beta\le\frac{53}{1000m}K_\beta\le K_\beta`$ (using $`\log N\le 30m\beta`$, $`L_g\le 22\beta`$, $`p<2<\beta`$, $`n\le m`$, and $`1000m^9\le k`$). With $`k-n^7\ge 0`$, combining with $`Q_\Delta-km\mathcal W\le\frac{m^2}{2}\mathcal W+mrfx^{-1}`$, $`m^2\mathcal W\le 2m^2f\beta\le \frac{2}{1000}K_\beta`$, $`mrx^{-1}\le 2k(e^{\xi/2+2}e^{-\xi})\le k`$ (so $`mrfx^{-1}\le K_\beta`$), and $`L_g\ge 20\beta`$ gives

```math
\log\left(\Delta\prod_{v\in\Sigma_\infty}\left[\Theta\,b^{7k}\left(\frac{|\kappa_v^{\mathrm{frame}}|^{2\varrho+1}}{gN}\right)^{k-n^7}\right]\right)
\le 7K_\beta+\frac{15}{2}K_\beta-fkL_g+K_\beta+(Q_\Delta-km\mathcal W)
\le\left(\frac{29}{2}-20+1+1+\frac{1}{1000}\right)K_\beta<0,
```

which proves (7).

For (8) and (9), put $`R_0=|\mathcal C||\mathcal I|/(|\bar B|\Delta m_r)`$. Substituting $`|\mathcal C|/|\bar B|=(N^k-1)^f m_k\,g^{-f\varrho(2k+T)}`$, $`\prod_{j=k}^{r-1}A_j^{-1}=\Delta\exp(L_I-\log|\mathcal I|-Q_\Delta+fT(k+\varrho+1)(p-R_d)+\frac{fT}{2}R_d)`$, $`f\log(N^k)=fk(\frac{m\mathcal W}{f}+T(L_g+R_d-p)-\frac{15}{2}\beta+\delta_N)`$, and simplifying the $`L_g,R_d,p`$-terms yields

```math
\log R_0=fkL_g-\frac{15}{2}K_\beta+(m\mathcal W-B_{\mathrm{wt}})+\bigl(m(k-1)\mathcal W-Q_\Delta\bigr)+L_I+fk\delta_N-f\log\left(\frac{N^k}{N^k-1}\right)+e_{\mathrm{mass}},
```

where $`B_{\mathrm{wt}}=fT(\varrho(L_g+R_d-p)+\frac12 R_d-p)`$. Using $`T,\varrho<m`$, $`0<L_g\le 22\beta`$, $`0<R_d\le 12\xi\le\beta`$, $`0<p<\beta`$, and $`1000m^9\le k`$, we have $`|B_{\mathrm{wt}}|\le f m(26m\beta)\le\frac{26}{1000}K_\beta`$, $`m\mathcal W\le\frac{2}{1000}K_\beta`$, $`m^2\mathcal W\le\frac{2}{1000}K_\beta`$, $`mrfx^{-1}\le 2kfe^{2-\xi/2}\le kf/1000\le K_\beta/1000`$, $`fk\delta_N\le fk\sqrt\beta\le\frac{1}{100}K_\beta`$ (as $`\beta>e^{10^{16}}`$), and $`|e_{\mathrm{mass}}|+f\log(N^k/(N^k-1))\le 1\le\frac{1}{1000}K_\beta`$. Since $`fkL_g\ge 20K_\beta`$, $`L_I\ge 0`$, and $`\delta_N\ge 0`$,

```math
\log R_0\ge \left(20-\frac{15}{2}-\frac{26+2+1+1+1}{1000}\right)K_\beta > 11K_\beta = \log(\tau^{44}),
```

giving $`\tau^{44}d_1\le d_0`$, condition (8). On the upper side, using $`m(k-1)\mathcal W-Q_\Delta\le 0`$, $`-f\log(N^k/(N^k-1))\le 0`$, $`L_I\le\frac54 K_\beta`$, and $`|e_{\mathrm{mass}}|+\log 2<2\le\frac{1}{1000}K_\beta`$,

```math
\log R_0\le fkL_g+\left(-\frac{15}{2}+\frac54+\frac{28}{1000}+\frac{1}{100}+\frac{1}{1000}\right)K_\beta-\log 2 < fkL_g-6K_\beta-\log 2 = -\log(\tau^{18}\eta),
```

giving $`\tau^{18}\eta d_0\le d_1`$, condition (9). This completes the verification of all thirteen admissibility conditions.

Let $`I_{\mathrm{ch}}=\bigsqcup_{i=0}^1\mathcal P^S(i)`$ and $`w_{\mathrm{ch}}(i,w)=w`$. The index set is finite, with $`f`$ places in each family, and this is the chosen-place family of $`D`$ (*Filling data attached to admissible data*). In the standard finite coordinates of the Petersson coefficient formula, use the ambient group $`G_f(E,I_{\mathrm{Bessel}})`$ for the identity Hermitian form and its integral subgroup $`K_f(E,I_{\mathrm{Bessel}})`$. The standard principal subgroup in that formula is

```math
\begin{aligned}
K^{\mathrm{std}}
&=\{a\in K_f(E,I_{\mathrm{Bessel}}):\mathrm{red}_{w_{\mathrm{ch}}(x)}(a)=I_{I_{\mathrm{Bessel}}}\ \text{for every }x\in I_{\mathrm{ch}}\}\\
&=K^{\mathrm{cong}}(w_{\mathrm{ch}},\{1\}),
\end{aligned}
```

viewed as a subgroup of $`G_f(E,I_{\mathrm{Bessel}})`$. The identity reductions are the components of simultaneous reduction, and $`\{1\}`$ is the trivial subgroup of the full residue product ([Definition A.145](../definitions/grh_reduce_family.md), [Definition A.146](../definitions/grh_level_of_2.md)). This is the subgroup fixing $`H`$ because the families for $`S`$ and $`D`$ agree. Step 3 identifies its image in the lattice coordinates with $`K(g)`$ ([Definition A.432](../definitions/grh_principal_forms.md), *Petersson product of two Poincaré series as an amplitude sum*).

The congruence description gives $`K^{\mathrm{std}}\subseteq K_f(E,I_{\mathrm{Bessel}})`$. Apply the openness lemma to $`E`$, the finite matrix index set $`I_{\mathrm{Bessel}}`$, the finite family $`w_{\mathrm{ch}}`$, and the trivial residue subgroup. It gives openness of $`K^{\mathrm{std}}`$ in $`G_f(E,I_{\mathrm{Bessel}})`$. These two properties make $`K^{\mathrm{std}}`$ a level ([Lemma A.148](grh_is_open_level_of.md), [Definition A.137](../definitions/grh_is_level_2.md)). The finite Haar measure in the Petersson pairing gives $`K_f(E,I_{\mathrm{Bessel}})`$ mass one, so the volume lemma gives $`v_{\mathrm{std}}:=\mathrm{vol}_{\mathbb R}(K^{\mathrm{std}})>0`$ ([Definition A.155](../definitions/grh_space_quot_measure.md), *Positivity of the Haar volume of a level subgroup of the finite adelic unitary group*).

Set $`\widetilde\rho=\rho\circ\theta`$. For $`t\in\mathsf G_S`$, the action of $`\widetilde\rho(t)`$ is right translation by the chosen integral unitary lift of $`\theta(t)`$, so it preserves the Petersson inner product (*Representation on a congruence-level character space*, [Lemma A.159](grh_inner_form_rep.md)). Here the index sets agree literally: $`I_{Y_0}=I_{\mathrm{Bessel}}`$ ([Definition A.311](../definitions/grh_row_index.md), *Shape of the Hermitian space $`Y_0`$*, *Bessel basis index set of a shape*), as also recorded in [Definition A.434](../definitions/grh_principal_rep.md). The $`\mathrm{Fin}(r_D)`$-indexing of $`G`$ is the transport along $`\beta_{D,\mathrm{row}}`$, which $`\theta`$ undoes. So the residue tuple whose chosen lift defines $`\widetilde\rho(t)`$ is $`t`$ itself, read in $`I_{\mathrm{Bessel}}`$-indexed matrices. The lift has reduction $`t`$ in the coordinates of $`\mathsf G_S`$ ([Lemma A.294](grh_reduce_family_lift_residue.md)). For coordinate basis vectors $`e_a,e_{a'}`$ of $`U`$, write $`A(a,t,a')`$ for the corresponding entry of the amplitude sum over the full rational group. The Petersson coefficient formula for the stage-zero fit gives

```math
\langle\widetilde\rho(t)Qe_{a'},Qe_a\rangle
=v_{\mathrm{std}} A(a,t,a').
```

The scalar in the moment estimate is thus $`v_{\mathrm{std}}>0`$ ([Definition A.668](../definitions/grh_amplitude_sum.md), *Petersson product of two Poincaré series as an amplitude sum*, [Lemma A.689](grh_exists_translate_finrank_comap_le.md)).

For each $`i`$, let $`p_i\in\mathbb C[G_i]`$ be the sum of the tuple idempotents over the good tuples $`\mathrm{Lab}^{\mathrm{good}}_{r,M}\bigl((k_w)_{w\in\mathcal P^S(i)}\bigr)`$ for $`M=M_\omega(s_D)`$ and $`r=r_D`$. By *Finite sums of tuple idempotents are central idempotents in the group algebra of a product of finite general linear groups*, $`p_i`$ is a central idempotent. To check the moment estimate's complementary coefficient bound, write $`q_i=\mathbf g_D(i)`$, $`f=f_D`$, $`L=\log b_D`$, and $`A=\log x^{(D)}`$. The residue fields in family $`i`$ all have size $`q_i`$ by *The residue field at a chosen place has order equal to the level prime*, and that family has $`f`$ places by *Filling data attached to admissible data*. The rank is $`r`$ by [Lemma A.312](grh_card_row_index.md). The filling data have the same $`b`$ as $`D`$ and give $`b\ge 1000`$ and $`f\le b/1000`$. The scale inequalities imply $`A\le L/10^{12}`$ and $`A\ge 100\log L`$. In particular $`L\ge 2`$ and $`A>0`$. The bounds on $`r,q_i,f`$ come from Definition 2.11 of the paper, *Filling data attached to admissible data* and *Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum*. For $`M=(N_0d_P)^{s_D+6}>0`$, those data give $`s_D\le 32A`$, $`A\le \xi_1\le L^{1/6}`$ and $`N_0,d_P\le c_P\le L`$. Since $`\log L\le\sqrt L`$ and $`L>e^{10^{16}}`$,

```math
\log M\le 2(32L^{1/6}+6)\log L\le 76L^{2/3}\le L/9.
```

Thus

```math
e^{5A}\le r\le 3e^{5A}\le 3\sqrt b,\qquad M\le b^{1/9},\qquad b^{10}\le q_i\le b^{11},\qquad f\ge e^{11A}.
```

In particular $`1<r<q_i`$. Take $`\epsilon_i=(1+M+2r)/q_i`$ and $`L_0=9L`$ in *Upper bound for the bad share of the regular representation*. Since $`1+M+2r\le 1+b^{1/9}+6\sqrt b\le 7\sqrt b\le b`$, we have $`\epsilon_i\le b^{-9}\le 1`$. Moreover, *Filling data attached to admissible data* gives $`(200fk\,\mathrm{rd}(E))^{1000}\le b`$, and since $`k\ge 1`$ and $`\mathrm{rd}(E)\ge e^{10A}\ge 1`$ (*Logarithmic bounds for the different, root discriminant, level prime, and row count*), we have $`f\le b^{1/1000}/200`$, hence $`f(1+M+2r)\le \frac{7}{200}b^{1/2+1/1000}\le b`$. The other size condition follows from $`\log q_i\le 11L`$ and $`e^A\ge L^{100}`$:

```math
2r(2r\log q_i+1)L_0\le 3618 e^{10A}L^2\le e^{11A}\le f.
```

The middle inequality uses $`L^{98}\ge 2^{98}\ge 3618`$. The lower-bound hypothesis on $`\epsilon_i`$ in *Upper bound for the bad share of the regular representation* holds by equality. Hence the real coefficient of the identity in $`1-p_i`$ satisfies

```math
\mathrm{Re}\mathrm{coeff}_1(1-p_i)\le f\epsilon_i+e^{-L_0}\le \frac{f(1+M+2r)}{q_i}+b^{-9}\le 2b^{-9}\le\tfrac12 b^{-8}.
```

The tensor product $`p=\bigotimes_i p_i`$ becomes $`e_0`$ under $`\theta`$. Indeed, the coefficient of a residue tuple in $`p`$ is the product over $`i`$ of the corresponding coefficients in $`p_i`$. Reindexing a matrix preserves its conjugacy class under transport of the basis, so it preserves the label coefficients. Distributing the product over the two sums gives one term for every pair of good tuples, reindexed by uncurrying into the good tuple families $`\mathcal T^{\mathrm{good}}`$ in [Definition A.322](../definitions/grh_good_tuple_families.md) and [Definition A.323](../definitions/grh_data_e0.md). Within each term the coefficient is the product of the local label-idempotent coefficients ([Definition A.180](../definitions/grh_label_idem.md)) by the coefficient formula for a pure tensor in the product group algebra ([Definition A.41](../definitions/grh_pi_tensor_elem.md)). This is the coefficient formula for $`e_0`$. Since a group-algebra element acts by the sum of its coefficients times the corresponding representation operators ([Lemma A.15](grh_as_algebra_hom_eq_sum.md)), $`\widetilde\rho_{\mathbb C}(p)=\rho_{\mathbb C}(e_0)`$ on $`H`$. Consequently the range required in the moment estimate is $`R`$. The group cardinalities agree under $`\theta`$, and the rank of the whole space of the shape (*Shape of a Hermitian Space with a Distinguished Index*) is $`r`$ by [Lemma A.312](grh_card_row_index.md). By [Definition A.439](../definitions/grh_data_rows.md), this $`R`$ is $`\mathcal R_D`$. The remaining dimension hypothesis of the moment estimate is then exactly the mass bound for the dimension of the row space (Lemma 4.19 of the paper and *Mass bound for the dimension of the row space*), namely $`\dim_{\mathbb C}R\le |G|(\deg S)\,\mathrm{mass}(E_D,r)`$.

Fix any complex subspace $`F\subseteq R`$ and write $`d=\dim_{\mathbb C}C`$. Apply [Lemma A.689](grh_exists_translate_finrank_comap_le.md) with the Weil datum $`\mathcal W_E`$, the admissible filling $`S`$, the representation $`\widetilde\rho`$, the map $`Q`$, the positive scalar $`v_{\mathrm{std}}`$ and the idempotents $`p_i`$. It gives a $`t\in\mathsf G_S`$. With $`s=\theta(t)`$ and $`T_s\colon C\to R`$ defined by $`T_s=\rho_{\mathbb C}(e_0)\rho(s)QJ`$ with codomain restricted to $`R`$, it yields

```math
\dim_{\mathbb C}T_s^{-1}(F)\le \left(\frac{1+\phi}{2}+\frac{19}{2}b^{-4}\right)d.
```

Indeed, $`J`$ identifies the preimage under $`T_s`$ with the preimage under the map on $`U`$ furnished by the estimate, and $`\dim_{\mathbb C}U=\dim_{\mathrm{col}}(S)=d`$ by the coordinate isomorphism and the definition of the column dimension ([Definition A.657](../definitions/grh_column_dim.md)). The estimate uses the same zero-denominator convention for $`\phi`$ as the statement, including when $`R=F=0`$ ([Lemma A.689](grh_exists_translate_finrank_comap_le.md)). The formula for the translated good-component map ([Definition A.339](../definitions/grh_good_proj_translate.md)) gives $`B_s=(|G|c)T_sE_{\mathrm{ram}}`$. The scalar $`|G|c`$ is nonzero because $`G`$ is a finite group and $`c\ne 0`$. Multiplication by it preserves $`F`$ in both directions, so $`B_s^{-1}(F)=E_{\mathrm{ram}}^{-1}(T_s^{-1}(F))`$. Apply the first inequality of *Dimension and shortness bounds for the ramifying operator* to the full finite set of places in $`\mathcal P_\pi`$ and the subspace $`T_s^{-1}(F)`$. Since the number of prime ideals dividing the chosen algebraic integer equals the number of infinite places (namely $`f`$, by *The number of prime ideals dividing $`\pi`$ equals the number of infinite places*), this gives

```math
\dim_{\mathbb C}B_s^{-1}(F)\le \left(\frac{1+\phi}{2}+\frac{19}{2}b^{-4}+\frac{f}{N-1}\right)d,
```

where $`N`$ is the chosen prime level ([Definition A.305](../definitions/grh_data_n_2.md)) of $`D`$.

The logarithmic lower bound for $`N`$ (*Logarithmic bounds for the different, root discriminant, level prime, and row count*) gives $`N\ge b^{101}`$ with $`N`$ viewed as a real number. Since $`b\ge 1000`$, we have $`N-1\ge b^9>0`$. Using $`f\le b`$ gives $`f/(N-1)\le b^{-8}\le b^{-4}`$. The sum of the two error terms is therefore at most $`(21/2)b^{-4}\le b^{-2}`$. This proves the bound for the chosen translate of the arbitrary subspace $`F`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/FillingTheorem.lean#L22-L40)

```lean
/-- Filling theorem: for c ≠ 0 and each space F of rows, with φ = dim F / dim(rows), some s in the
finite level group 𝖦 = `Data.G` (e₀ = `Data.e₀` projects to rows) has dim
(|𝖦|e₀s𝒫cE)⁻¹F ≤ ((1 + φ)/2 + b⁻²) dim Col. Here 𝒫 is the Poincaré series and E = `Data.ramifyingOp`
univ maps columns onto ramified columns.

Translates of the columns fill the rows. -/
lemma Data.ramifiedColumns_fill_rows :
  IsSpread (D.goodProjTranslate · ∘ₗ D.poincare ∘ₗ (c.1 • D.ramifyingOp .univ)) (D.b ^ 2)⁻¹ := by
  have := D.hasLogLower_of_le (le_sub_iff_add_le.2 D.le_of_hasLogBound : D.b ^ 9 ≤ D.N - 1)
  have h := Fits.exists_translate_finrank_comap_le (ρ :=
    .comp (D.principalRep _) (.mk' _ (by tauto))) (fun _ _ _ ↦ Space.inner_formRep ..) (fun _ ↦
    (D.filling_fits.petersson_poincare · · (@reduceFamily_liftResidue ..))) (fun _ ↦
    isCentralProj_sum_tupleIdem) (fun i ↦ (bad_share_le (M := P.Mω D.s) (q := D.g i) _ (9 * D.logB)
    (card_resField_eq_levelPrime _ i) rfl (card_chosenPlaces _ i) D.nat_lt_of_hasLogBound
    D.nat_lt_of_hasLogBound D.le_of_hasLogBound le_rfl D.le_of_hasLogBound).trans
    (filling.eq_1 D ▸ D.le_of_hasLogBound)) (measureReal_pos_of_isLevel (K := D.chosenLevel))
  erw [(?_ : Representation.asAlgebraHom _ _ = (principalRep ..).asAlgebraHom D.e₀), Shape.r,
    card_rowIndex, ← Nat.card_congr (.piCurry _)] at h
  simp_rw [IsSpread, ← D.columnCoords.finrank_eq, ← (D.columnCoords.ofSubmodule' _).finrank_eq] at h
  refine fun F ↦ (h D.finrank_rows_le_mass F).imp' Sigma.uncurry fun _ h ↦
    .trans (mod_cast finrank_mono fun _ ↦ by simpa using!
    id) (((D.ramifyingOp_finrank_comap_and_short .univ _).1.trans (add_le_add h le_rfl)).trans ?_)
  simp [← add_mul, add_assoc, card_piPlaces, filling]; gcongr; use D.le_of_hasLogBound
  open Fint in simp_rw [asAlgebraHom_eq_sum, reindex_equiv (Equiv.piCurry _)]
  simp [e₀, goodTupleFamilies, tupleIdem, Finset.prod_univ_sum, Fintype.prod_sigma]; rfl
```
