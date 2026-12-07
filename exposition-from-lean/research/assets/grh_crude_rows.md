---
type: lemma
title: "Spanning by forms with integral twisted lifts and bounded conjugates"
status: draft
source:
  kind: note
depends_on: [grh_class_aut_eq_bot_of_le_chosen_level, grh_le_of_has_log_bound, grh_places_level_modulus, grh_weyl_gauge_le_one_of_integral_above, grh_weyl_gauge_le_one_iff, grh_exists_is_tidy_integral_eq_grid_period, grh_exists_mul_end_period_mem_emb_val_ring, grh_grid_period_climb, grh_exists_dual_pairing_of_is_hc_param, grh_is_hc_param_y, grh_grid_period_eq_end_period, grh_boxes_end_weight_data_le, grh_span_is_short_eq_top, grh_principal_level_le_chosen_level, grh_pi_g_bar_dvd_grid_level_gen, grh_cyclo_conductor_mem_different, grh_end_level_le_principal_level, grh_of_alg_form_to_alg_form, grh_integral_mul_eq_class_integral, grh_is_automorphic_alg_form_coeff, grh_class_sum_delta_form, grh_weyl_gauge_delta_form_le, grh_end_period_le, grh_weyl_norm_sq_delta_form_le, grh_level_y_le_chosen_level, grh_coe_weyl_norm_sq, grh_hook_number_le, grh_alg_form_rep_eq_self_of_mem, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_grid_signs_eq_one, grh_is_std_signed_space, lib_integral_finite_adeles_compact_open, grh_principal_forms_finite_dim, grh_is_open_level_of, grh_exists_is_compact_finite_part, grh_is_primitive_root_zeta, grh_weyl_norm_sq_weyl_eval_perm_array, grh_pi_g_bar_ne_zero, grh_modulus_residue_reduction, grh_weyl_norm_sq_nonneg, grh_exists_base_level, grh_exists_is_fit_family, grh_exists_row_for_all_twists]
uses_definitions: [grh_costs_squares, grh_iota_at_level, grh_integral_forms, grh_weyl_norm_sq, grh_data_iota, grh_data_x1, grh_data_b, grh_level_y, grh_data_x_2, grh_data_y, grh_lift_chain_y, grh_end_weight_data, grh_grid_space, grh_grid_level_gen, grh_end_det_exp, grh_delta_form, grh_end_to_alg_form, grh_short_basis_const, grh_grid_level_forms, grh_fixed_by_end_levels, grh_weyl_index, grh_columns_y, grh_end_period, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_is_fit_family, grh_height_le, grh_prime_padic_iso, grh_grid_index, grh_grid_form, grh_std_level_index, grh_has_route, grh_alg_form_equiv, grh_parameters_c, grh_hook_number, grh_rank_at, grh_node_level, grh_grid_modulus, grh_weight_rep, grh_conj_weyl_matrix, grh_gram_form, grh_modulus_residue, grh_principal_level, grh_formalization_conventions, grh_data_f, grh_data_n, grh_class_integral, lib_fischer_pairing, grh_cyclo_conductor, grh_integral_forms_at, grh_param_y, grh_space_y, grh_is_row_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.crude_rows"
  module: "New.Exchange.CrudeRows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeRows.lean"
  lines: "191-247"
  statement_hash: "195b7c6d57c9"
  proof_hash: "c57ed0183fa1"
---

## Statement

Let $`P`$ be an admissible parameter pair and let $`D`$ be an admissible datum over $`P`$. Write $`m=m_D`$, $`E=E_D`$, and $`b=b_D`$, and write $`x_1`$ for the auxiliary real scale of $`D`$. Let $`Y^{(D)}(0)=Y_0`$ be the chosen adelically framed Hermitian space of $`D`$ at stage $`0`$. Let $`V=\mathcal F_D(Y^{(D)}(0))`$ be the complex vector space of forms on this space of type given by the doubled Harish–Chandra row parameter $`l_W`$, fixed by the principal level at the chosen places above the two primes of $`D`$. Let $`\mathcal T=\mathrm{Twist}^{(m)}`$, with trivial twist $`1`$. For $`\vartheta\in\mathcal T`$, write $`\vartheta^{\mathrm{tame}}`$ for its underlying tame character and let $`Q(\vartheta)`$ be the finite set of places of that character, and put $`L(\vartheta)=\prod_{w\in Q(\vartheta)}\mathrm Nw`$, with the empty product equal to $`1`$.

Let $`\mathcal I_{\mathrm{padic}}`$ consist of pairs $`(\ell,\tau)`$ of a natural prime $`\ell`$ and a field isomorphism $`\tau\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$. Let $`x_{D,\mathrm{scale}}`$ be the real scale of $`D`$ and $`t_{\mathrm{aux},D}=5r_D`$ its auxiliary rank parameter, where $`r_D`$ is the row rank of $`D`$. The predicate $`\mathrm{height\,bound}`$ asserts that the complex-valued family in its second argument has height at most the bound in its first argument. There exists a function $`c\colon\mathcal T\to\mathbb C^\times`$ satisfying $`\mathrm{costs\,squares}_D(2m^2,c)`$. This means that every fit family $`\theta\colon\mathcal I_{\mathrm{padic}}\to\mathcal T`$ for $`D`$, written $`\mathrm{is\,fit\,family}(\theta)`$, satisfies $`\mathrm{height\,bound}\bigl((2m^2)(2t_{\mathrm{aux},D}\,{x_{D,\mathrm{scale}}}^{999}),\,j\mapsto\lvert c(\theta(j))/c(1)\rvert^{-2}\bigr)`$.

For each twist $`\vartheta`$ with underlying tame character $`\vartheta^{\mathrm{tame}}`$, write $`\iota^{\mathrm{lev}}_{\vartheta^{\mathrm{tame}}}`$ for the theta-lift chain with its target restricted to the prescribed level and character. For this same $`c`$, the forms $`y\in V`$ satisfying both of the following conditions span $`V`$ over $`\mathbb C`$.

1. For every $`\vartheta\in\mathcal T`$, every natural prime $`\ell`$, and every $`j\in\mathrm{Emb}_{\mathrm{adic}}(\ell)`$ (writing $`\mathcal A_{\kappa,e}^{\mathrm{int}}(j)`$ for the forms integral at $`j`$ in the target of $`\iota^{\mathrm{lev}}_{\vartheta^{\mathrm{tame}}}`$, with $`(\kappa,e)`$ its target weight), if $`\gcd(\ell,L(\vartheta))=1`$, then

   $`\displaystyle \frac{c(\vartheta)}{c(1)}\,\iota^{\mathrm{lev}}_{\vartheta^{\mathrm{tame}}}(y) \in \mathcal A_{\kappa,e}^{\mathrm{int}}(j)`$

   where $`\mathcal A_{\kappa,e}^{\mathrm{int}}(j)`$ is the module over the valuation ring at $`j`$ of algebraic forms of weight $`(\kappa,e)=(\kappa_Y,e_D^{\mathrm{det}}(m))`$ (the column multiplicities and determinant exponent, respectively, at the final stage of the lift), with the prescribed level and character of the lift for $`\vartheta^{\mathrm{tame}}`$, that are integral at $`j`$.

   A place $`j`$ here is a ring homomorphism $`\mathbb C\to\mathbb C_\ell`$. Membership means that at every finite adelic point the scaled level form has Weyl gauge at most $`1`$ for the Weyl lattice at that point and the place $`j`$.

2. For every ring automorphism $`\sigma`$ of $`\mathbb C`$ and every $`g\in G_f(E,I_{Y,D}(m))`$, the finite adelic unitary group on the basis index type of $`Y_m`$,

   $`\displaystyle \bigl\lVert\sigma\circ (\iota_{D,1}(y))(g)\bigr\rVert_G^2 \le \exp(x_1^2b^2)`$

   where $`\iota_{D,1}`$ is the theta-lift chain into algebraic forms for the trivial tame character.

The automorphism acts on each Weyl coordinate. The squared Weyl norm of a coordinate vector $`u`$ is $`\mathrm{Re}(u^*Gu)`$, where $`G`$ is the integer Weyl Gram matrix for the weight of the lift.

## Proof

Suppress $`D`$ in subscripts and put $`x=x_{D,\mathrm{scale}}`$, $`k_*=2m^2`$, $`B_*=\exp(x^{99}b^2)`$, and $`W=b_1r^4`$. For $`z=0,1`$, denoting the false and true grids, write $`I_z=I_z(0,m)`$, $`\mathcal F_z=\mathcal F_z(0,m)`$, and $`(\kappa_z,e_z)=(\kappa^{\mathrm{end}}_z,e^{\mathrm{end}}_{z,0})`$. Write $`T_z=T_{\mathrm{end}}(z)`$ for the ambient endpoint isomorphism. Let $`K_*=K^{\mathrm{pr}}(I_1,\overline{\pi_G}^{\,b_1})`$ and let $`U=\mathcal F^{\mathrm{lev}}_{\mathrm{true}}(0,m)`$ be its fixed space in $`\mathcal F_1`$. For each twist $`\vartheta`$, put $`K_\vartheta=K_D^Y(\vartheta^{\mathrm{tame}},m)`$ and $`F_\vartheta(y)=\iota_{D,\vartheta^{\mathrm{tame}}}(y)`$.

The level places are apart. The subgroup $`K_\vartheta`$ is the preimage of the identity under simultaneous reduction on $`K_f(E,I_0)`$, hence a level subgroup by [Lemma A.148](grh_is_open_level_of.md). The prescribed level-character condition makes $`F_\vartheta(y)`$ right $`K_\vartheta`$-invariant by principal congruence invariance of algebraic level forms (Appendix B.3 of the paper). By [Definition A.429](../definitions/grh_space_y.md), $`Y_m=V_0(0,m)`$ is standard. The finite-type result “Cutoffs, finite quotient volume, and adelic level subgroups” gives compactness of $`K_\vartheta`$ and finiteness of its double-coset set and class stabilizers. The rational unitary group injects into the finite adelic group entrywise because $`E`$ embeds in each completion. These are the hypotheses for the delta forms used below.

The tidy grid-period formula for theta lifts from principal-level forms supplies a family $`\Lambda`$ tidy of order $`4m`$ on $`\mathsf E_0`$, an archimedean point $`a_0`$, a scalar $`\alpha`$, and a surjective linear map $`R\colon U\to V`$. Here $`\mathsf E_n`$ is the set of path edges at stage $`n`$ in both grids. Set $`i_\vartheta=\mathrm{std\,level\,index}(K_\vartheta)`$ and

```math
\begin{aligned}
\mathcal I_\vartheta(\Xi,\phi)
&=i_\vartheta\int_{G(Y_m)}
\Xi(g)\,\Theta^Y(\vartheta^{\mathrm{tame}},m)(R\phi)(g)\,d\mu_{Y_m}(g)\\
&=\alpha\,\mathscr P_0(\Lambda;(\vartheta,\Xi,\phi),a_0).
\end{aligned}
```

Here $`G(Y_m)`$ is the product of the infinite and finite unitary groups in the chosen frame. Apply “Quadratic cost of transferring grid periods” at $`m`$ to obtain $`c\colon\mathcal T\to\mathbb C^\times`$ of square cost $`k_*`$ and $`\Phi`$ tidy of order $`4m+k_*`$ on $`\mathsf E_m`$. On the full domain $`\mathcal T\times(\mathcal F_0\times\mathcal F_1)`$, define

```math
T(\vartheta,\Xi,F)=\mathscr P^{\mathrm{end}}(\Phi_\vartheta,(\Xi,F)).
```

By “The final grid period is a scalar multiple of the end period”, at each final archimedean point the stage-$`m`$ period is a scalar multiple of $`T`$ on this full domain. The transfer of grid periods then makes the stage-$`0`$ period at $`a_0`$ a scalar multiple of $`T(\vartheta,\Xi,F)/c(\vartheta)`$. Restrict to $`F=\phi\in U`$ and write $`P_\vartheta(\Xi,\phi)=T(\vartheta,\Xi,\phi)`$. Absorbing $`\alpha`$ into the scalar gives one $`\beta`$ such that

```math
\mathcal I_\vartheta(\Xi,\phi)=\frac{\beta}{c(\vartheta)}P_\vartheta(\Xi,\phi).
```

Take $`(a,\epsilon)=(\beta^{-1},1)`$ if $`\beta\ne0`$ and $`(a,\epsilon)=(1,0)`$ if $`\beta=0`$. Thus $`a\ne0`$ and $`a\beta=\epsilon`$. The uniform denominator bound for the end period gives a positive integer $`N\le B_*`$ such that $`NP_\vartheta(\Xi,\phi)\in\mathcal O_j`$ whenever $`\gcd(\ell,L(\vartheta))=1`$, the pair is fixed by the end levels, and both endpoint forms have gauge at most $`1`$ everywhere at the $`\ell`$-adic place $`j`$. Here $`\mathcal O_j`$ is the valuation subring of the complex numbers defined by a $`p`$-adic place. The tidiness hypothesis is supplied by $`\Phi_\vartheta`$.

The true endpoint is standard, and its type parameter $`-l^{0}_{1,0,m}`$ is twice the Harish–Chandra parameter of $`(\kappa_1,e_1)`$, as in the linear isomorphism with algebraic forms at the definite grid endpoint. The isomorphism $`T_1`$ intertwines finite right translations by “equivariance under finite adelic right translation” (Appendix B.3 of the paper). For $`k\in K_*`$, write $`R_{\mathcal F_1}(k)`$ for right translation on $`\mathcal F_1`$. Then

```math
T_1\bigl(R_{\mathcal F_1}(k)\phi-\phi\bigr)
=R_{\kappa_1,e_1}(k)T_1\phi-T_1\phi.
```

By injectivity, the two differences vanish simultaneously. Since $`T_1`$ is surjective on the ambient spaces, it identifies $`U`$ with the $`K_*`$-fixed algebraic forms.

The rounding formula of Definition 2.14 of the paper gives $`b_1>0`$, since $`x,b>0`$ and $`N_1(s_D)>0`$. The grid-level generator of $`K_*`$ is nonzero because $`\pi_G\overline{\pi_G}=\mathbf g_D(0)\mathbf g_D(1)\ne0`$. Thus $`K_*`$ is a level subgroup by openness of the principal congruence subgroup of the finite adelic unitary group (Appendix B.3 of the paper). The result “The conjugate $`\overline{\pi_G}`$ of the image of $`\pi_G`$ in $`\mathcal O_E`$ divides the grid-level generator” gives divisibility of the generator by $`\overline{\pi_G}`$. Hence “Principal congruence level of any multiple of $`\overline{\pi_G}`$ lies in the chosen level” gives $`K_*\subseteq K_{D,\mathrm{chosen}}`$. The bounds on the rank, weight boxes, and determinant exponents at a grid endpoint give $`|I_z|\le 2n(m)`$ and $`|\kappa_z|_{<|I_z|}\le W`$. Thus all standard rational class stabilizers at $`K_*`$ are trivial by [Lemma A.386](grh_class_aut_eq_bot_of_le_chosen_level.md). The index sets of the grid nodes are nonempty since they contain the middle-vector index.

For the short-form spanning theorem, put $`f=f_D`$, $`C_0=N_1(s_D)d_P`$, and $`M=2n(m)f+W`$. The integer $`C_0`$ is positive by [Definition A.352](../definitions/grh_cyclo_conductor.md) and belongs to the different by “The product $`N_1(s_D)d_P`$ lies in the different of $`E/\mathbb Q`$”. The endpoint bounds give $`|I_1|f+|\kappa_1|_{<|I_1|}\le M`$. Write $`L_X=\log x`$ and $`J=\log b`$. Admissibility ([Definition A.373](../definitions/grh_data_2.md)) gives $`L_X\ge22/32`$ from $`s_D=22(a_m+1)\le32L_X`$, and also $`J\ge10^{12}L_X`$, $`100\log J\le L_X`$, and $`x_1\ge x^{10^6}`$. In particular $`L_X>100`$ and $`J\le x`$. The “logarithmic bounds for the scales of an admissible datum” give upper logarithmic bounds $`11L_X+\tfrac15\log J+c(P)`$, $`5.5L_X+12`$, $`5L_X+3`$, and $`J+2`$ for $`f,n(m),r,b_1`$, respectively. Since $`c(P)\le10^{-12}\log J`$, these give

```math
f\le x^{12},\qquad n(m),r\le x^6,\qquad b_1\le bx.
```

Hence $`2n(m)f\le x^{19}`$, $`W\le bx^{25}`$, and $`M\le bx^{26}`$. The congruence $`\mathbf g_D(0)\equiv1\pmod{C_0}`$ gives $`C_0\le\mathbf g_D(0)-1\le b^{11}`$. Consequently $`6C_0(f|I_1|)^2\le b^{11}x^{39}`$ and

```math
\bigl(6C_0(f|I_1|)^2\bigr)^{6M}
\le\exp\bigl(6M(11J+39L_X)\bigr)
\le\exp(300bx^{27})
\le B_*.
```

The theorem “Short algebraic forms span the level space at a level with trivial stabilizers” now applies. Transport its spanning set to $`U`$ by $`T_1^{-1}`$ and fix a member $`\phi`$ of the transported set. By shortness, $`\phi_{\mathrm{alg}}=T_1\phi`$ has gauge at most $`1`$ at all finite points and all prime-adic places, and every coordinatewise conjugate of every value has squared Weyl norm at most $`B_*`$.

Let $`V_+`$ be the lift's Weyl coordinate space and $`V_-`$ the false endpoint's. The index $`I_0`$ is $`I_{Y,D}(m)`$ and $`l_{Y_m}=l^0_{\mathrm{false},0,m}`$ by [Definition A.490](../definitions/grh_param_y.md) and the weight data for the last-column grid lifts. By the doubled Harish–Chandra parameter on $`Y_m`$ and these weight data, the weights have opposite doubled Harish–Chandra parameters. Apply “An invariant integral pairing for weights with opposite Harish–Chandra parameters” to obtain integer matrices $`A,C`$ with $`CA=h\,\mathrm{id}_{V_+}`$. Here $`h=H_{\mathrm{hook}}(\kappa_0,(|I_0|)_{\nu\mid\infty})`$ uses the false-endpoint multiplicities. Its principal-minor polynomial $`p`$ has integer coefficients and equals $`1`$ at identity blocks. The coefficient formula for the “Fock bilinear form on multivariate polynomials” (Appendix B.2 of the paper) gives

```math
h=\left.p(\partial)p(X)\right|_{X=0}
=\sum_\gamma\gamma!\,\bigl([X^\gamma]p\bigr)^2>0.
```

Put $`d_+=\# I^{\mathrm{Weyl}}(I_0,\kappa_Y)`$. At each infinite place, choose an enumeration of the rows. The tableau using the first $`h'`$ rows in every column of height $`h'`$ has a minor product that evaluates to $`1`$ at the identity array. By the “standard tableau spanning result” and the definition of standard tableau sets, the chosen standard tableaux span this polynomial. The chosen set at each place is therefore nonempty. Their finite product is nonempty, and $`d_+>0`$.

For $`x_0\in G_f(E,I_0)`$ and $`v\in V_-`$, let $`\xi=\delta_{x_0}(v)`$ be the delta form at $`(K_\vartheta,1)`$ and put $`\Xi_\vartheta(x_0,v)=T_0^{-1}\xi`$. The false residue-level subgroup is trivial, so the level subgroup at the grid endpoint on the false grid reduces to the identity modulo $`\mathfrak m_\vartheta`$. Since $`b_1>0`$, every chosen and twist place divides this modulus by [Lemma A.230](grh_places_level_modulus.md). [Lemma A.268](grh_modulus_residue_reduction.md) gives identity reduction at each of those places, so the false end level is contained in $`K_\vartheta`$. The true end level is contained in $`K_*`$ by “The end level is contained in the principal congruence subgroup”. Thus $`\Xi_\vartheta(x_0,v)`$ and $`\phi`$ are fixed by the end levels in their algebraic realizations.

Set $`\Xi=\Xi_\vartheta(x_0,v)`$. By “The algebraic matrix coefficient recovers the original automorphic form”, the lifted automorphic form is the highest-vector coefficient of $`F_\vartheta(R\phi)`$. The coefficient formula for the opposite parameter in the pairing result writes $`\Xi(u,g)=L_g(\overline\rho_+(u)v^+)`$, with $`L_g(w)=\xi(g)^{\mathsf T}Aw`$ and $`v^+`$ the positive-weight highest vector. The coefficient is automorphic because it is the underlying form $`T_0^{-1}\xi`$. It is continuous by continuity of the coefficient in the infinite variable and local constancy on the finite right cosets $`gK_\vartheta`$. The open right-invariance hypothesis of “Integral of an automorphic function against an algebraic form on a standard unitary space” therefore holds with $`K'=K_\vartheta`$. The integral formula gives the unnormalized integral as $`(d_+i_\vartheta)^{-1}`$ times the class integral of $`g\mapsto L_g(F_\vartheta(R\phi)(g))`$. Both factors are right $`K_\vartheta`$-invariant, so “The class integral equals the class sum at a right-invariant level” applies.

To apply “Class sum of a delta form”, put $`M_g(v')=(v')^{\mathsf T}AF_\vartheta(R\phi)(g)`$. For rational $`\gamma`$ and $`k\in K_\vartheta`$, let $`\rho_\pm(\gamma)`$ be the two rational weight actions. By the definition of the weight representation of the rational unitary group (Appendix B.3 of the paper), both use the same tuple of conjugated infinite matrices of $`\gamma`$ in the standard frame. Right invariance removes $`k`$, and rational equivariance gives $`F_\vartheta(R\phi)(\gamma_f x_0)=\rho_+(\gamma)F_\vartheta(R\phi)(x_0)`$. Simultaneous invariance of $`A`$ gives

```math
M_{\gamma_f x_0k}\bigl(\rho_-(\gamma)v\bigr)=M_{x_0}(v).
```

The weighted class sum is therefore $`v^{\mathsf T}AF_\vartheta(R\phi)(x_0)`$. The index $`i_\vartheta`$ is nonzero by “Nonzero relative index of a level subgroup” (Appendix B.3 of the paper), so normalization yields

```math
\mathcal I_\vartheta(\Xi,\phi)
=d_+^{-1}v^{\mathsf T}AF_\vartheta(R\phi)(x_0).
```

For $`\eta\in\mathbb Z`$, set $`y_\eta=(a c(1)\eta N/d_+)R\phi`$. The two formulas for $`\mathcal I_\vartheta`$ and linearity give

```math
v^{\mathsf T}A\left[\frac{c(\vartheta)}{c(1)}F_\vartheta(y_\eta)(x_0)\right]
=\eta\epsilon N P_\vartheta(\Xi_\vartheta(x_0,v),\phi).
```

Take $`y=y_h`$. Its scalar multiplier of $`R\phi`$ is nonzero because $`a,c(1),h,N,d_+`$ are all nonzero.

Fix a twist $`\vartheta`$, a prime $`\ell`$ coprime to $`L(\vartheta)`$, and an $`\ell`$-adic place $`j`$. For $`x_0`$ integral above $`\ell`$, take $`v^{\mathsf T}`$ to be row $`i`$ of $`C`$, for a coordinate $`i`$ of $`V_+`$. Its entries are integers, so $`v`$ has gauge at most $`1`$ at $`x_0`$ by [Lemma A.141](grh_weyl_gauge_le_one_iff.md). The “Weyl gauge bound for delta forms with a finite-order character” gives the same bound for $`\xi`$ everywhere. Shortness gives this bound for $`\phi_{\mathrm{alg}}`$, and the fixed-end-level condition then gives $`NP_\vartheta(\Xi_\vartheta(x_0,v),\phi)\in\mathcal O_j`$. By $`CA=h\,\mathrm{id}_{V_+}`$ and cancellation in $`\mathbb C`$, coordinate $`i`$ of the scaled lift in the pairing identity with $`\eta=h`$ equals $`\epsilon NP_\vartheta(\Xi_\vartheta(x_0,v),\phi)`$, which lies in $`\mathcal O_j`$. This holds at every point integral above $`\ell`$ and in every coordinate. [Lemma A.142](grh_weyl_gauge_le_one_of_integral_above.md) extends the bound to every finite adelic point. The scaled form belongs to the prescribed level-character space by linearity. Taking the auxiliary adelic element to be the identity in [Definition A.161](../definitions/grh_integral_forms_at.md) gives condition (1).

Fix a ring automorphism $`\sigma`$ of $`\mathbb C`$ and $`x_0\in G_f(E,I_0)`$. Set $`u=\sigma\circ F_1(y)(x_0)`$ and $`q=\lVert u\rVert_G^2\ge0`$ by nonnegativity of the squared Weyl norm (Appendix B.3 of the paper). The norm-preserving dual-vector property of the pairing gives $`w\in V_-`$ with squared norm $`q`$ and $`(v')^{\mathsf T}Au=\langle w,v'\rangle_{G_{I_0,\kappa_0}}`$ for all $`v'\in V_-`$. In particular $`w^{\mathsf T}Au=q`$ as a complex scalar by “The squared Weyl norm equals the complex Gram quadratic form”. In the pairing identity take $`\vartheta=1`$, $`\eta=h`$, and $`v=\sigma^{-1}\circ w`$. The twist ratio is $`1`$, and $`\sigma`$ fixes $`A,h,\epsilon,N`$ entrywise, so

```math
q=h\epsilon N\,\sigma\bigl(P_1(\Xi_1(x_0,v),\phi)\bigr).
```

By containment of the level for each tame character in the chosen level, $`K_1`$ is contained in the chosen level. Since $`|I_0|\le 2n(m)`$, [Lemma A.386](grh_class_aut_eq_bot_of_le_chosen_level.md) gives trivial class stabilizers at $`K_1`$. The squared Weyl norm bound for a conjugated delta form therefore bounds the squared Weyl norm of the $`\sigma`$-conjugated values of $`\xi`$ by $`\lVert\sigma\circ v\rVert_{G_{I_0,\kappa_0}}^2=q`$. On the true side the bound is $`B_*`$. The pair is fixed by the trivial-twist end levels and $`\Phi_1`$ is tidy of order $`4m+2m^2`$. Taking absolute values, using $`|\epsilon|\le1`$, and applying the bound for conjugates of the end period at the trivial twist gives

```math
q\le hN\exp(x^{200}b^2)\sqrt q\,\sqrt{B_*}.
```

The bound in condition (2) holds at $`q=0`$. For $`q>0`$, divide by $`\sqrt q`$. The factorial bound for the hook number and the false endpoint box count give $`h\le W^{3W}`$. Since $`r\ge\exp(5L_X)>0`$ and $`b_1>0`$, $`W`$ is a positive integer. As $`W\le bx^{25}`$, we have $`\log W\le J+25L_X\le26x\le x^2`$ and $`\log h\le3W\log W\le bx^{28}`$. Using $`N\le B_*`$ gives

```math
\sqrt q\le\exp\!\bigl(bx^{28}+(x^{200}+\tfrac32x^{99})b^2\bigr)
\le\exp(4x^{200}b^2)
\le\exp(x_1^2b^2/2).
```

The last inequality follows from $`x_1\ge x^{10^6}`$ and $`x>2`$. Squaring gives condition (2).

The short inputs span $`U`$, and $`R`$ is surjective. The common nonzero scalar defining $`y_h`$ preserves the span of their images. Both conditions hold for these scaled images with the single function $`c`$ of square cost $`2m^2`$.

*Literature comparisons.*

The integral finite adeles are the product of the local integer rings. The restricted-product topology makes this product open, and the product theorem gives compactness from the compactness of the local integer rings [J. W. S. Cassels, *Global fields (in J. W. S. Cassels and A. Fröhlich (eds.), Algebraic Number Theory)*, Ch. II, §§13–14, pp. 62–63]. For a field automorphism $`s`$ of $`E`$, transport the place $`w`$ by $`|a|_{sw}=|s^{-1}(a)|_w`$. The induced map of completions takes $`\mathcal O_{E_w}`$ onto $`\mathcal O_{E_{sw}}`$, so $`s`$ preserves the product.

For a polynomial $`P`$ and a multivariate formal power series $`F`$, formal differentiation gives $`(\partial^\gamma F)(0)=\gamma![X^\gamma]F`$ for each multi-index $`\gamma`$. Consequently,

```math
(P(\partial)F)(0)=\sum_\gamma\gamma!\,[X^\gamma]P\,[X^\gamma]F.
```

Over $`\mathbb C`$ on polynomials this equals $`\langle P^\#,F\rangle_{\mathrm{Herm}}`$, where $`P^\#`$ is obtained by conjugating the coefficients of $`P`$ and the Hermitian form is conjugate-linear in its first argument.

For the Hermitian comparison, Bargmann's [Part II, §§0.5 and 1.7](https://onlinelibrary.wiley.com/doi/10.1002/cpa.3160200102), recalls that the normalized monomials $`X^\gamma/\sqrt{\gamma!}`$ form an orthonormal basis for the Gaussian Hermitian inner product and points to Part I [Bargmann, *On a Hilbert space of analytic functions and an associated integral transform*, Eq. (1.6)]. Thus $`\langle X^\gamma,X^\delta\rangle_{\mathrm{Herm}}=\gamma!\,\delta_{\gamma,\delta}`$. The “Fock bilinear form on multivariate polynomials” supplies the self-pairing used above.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeRows.lean#L191-L247)

```lean
/-- Some nowhere zero c(ϑ) costs 2m² squares (`Data.CostsSquares`), and the forms of level K(g) on
Y₀ are spanned by the y with c(ϑ)/c(1)·ι_ϑ y integral above every l prime to the norms in Q(ϑ) and
all conjugates of values of ι₁y of squared norm ≤ exp(x₁²b²).

Crude rows: integral twisted lifts and bounded conjugates. -/
lemma Data.crude_rows : ∃ c : _ → ℂˣ, D.CostsSquares (2 * D.m * D.m) (c ·) ∧ span ℂ {y |
    (∀ ϑ l [Fact l.Prime] ι, l.Coprime ϑ.levelNorm →
  (c ϑ / c 1 : ℂ) • D.iotaAtLevel ϑ y ∈ LevelPlaces.LevelForm.integralForms (l := l) ι) ∧
  ∀ (σ : ℂ ≃+* ℂ) g, weylNormSq (σ ∘ (D.ι .one y).1 g) ≤ exp (D.x₁ ^ 2 * D.b ^ 2)} = ⊤ := by
  choose Λ q g α r R J using D.exists_isTidy_integral_eq_gridPeriod; choose N n C B using
    D.exists_mul_endPeriod_mem_embValRing
  choose c hc H using D.gridPeriod_climb le_rfl; choose Φ hΦ H using H _ Λ q
  choose A L l m o using
    exists_dual_pairing_of_isHCParam D.isHCParam_Y ((D.endWeightData _).2.2.2 0 bot_le)
  choose β H using H _ (D.gridPeriod_eq_endPeriod Φ) g; use c, hc, eq_top_mono ?_ R
  simp_rw [H] at J; set β := α * β
  choose t f using show Associated β (β / β) by by_cases β = 0 <;> simp [*]
  choose a b _ using boxes_endWeightData_le
  let e := (D.gridSpace 0 ..).algFormEquiv ((D.endWeightData true).2.2.2 0 bot_le)
    (principalLevel _ D.gridLevelGen)
  let ξ ϑ x v : levelSpace (algFormRep (D.endWeightData false).1 (endDetExp false 0))
    (levelY ϑ D.m) := deltaForm _ _ 1 x v
  let Ξ ϑ x v := (D.endToAlgForm false).symm (ξ ϑ x v).1
  have h' ϑ x v : D.endToAlgForm _ (Ξ ϑ x v) = _ := (endToAlgForm ..).4 _
  erw [r.range_eq_map, ← e.range, e.range_eq_map, ← span_isShort_eq_top (B :=
    (D.x ^ 99 * D.b ^ 2).exp) (classAut_eq_bot_of_le_chosenLevel (principalLevel_le_chosenLevel
    piGBar_dvd_gridLevelGen) (a _ zero_le)) P.cycloConductor_mem_different (by grw [b, a] <;> simp)
    (by grw [shortBasisConst, a _ zero_le]; exact le_exp_of_log_le D.le_of_hasLogBound), map_span,
    e.image_eq_preimage_symm, map_span_le]
  have E ϑ x v (φ : D.gridLevelForms _) : FixedByEndLevels ϑ (·.rec (Ξ ϑ x v) φ.1) := Bool.rec
    (h' .. ▸ levelSpace_anti (Subgroup.map_mono fun k b ↦ funext fun i ↦ by simpa using! (congrArg
    (·.1.map (modulusResidue _ (places_levelModulus.ge ⟨i, rfl⟩))) b)) (ξ ..).2)
    (levelSpace_anti (endLevel_le_principalLevel ..) (e.symm φ).2)
  have δ (η : ℤ) ϑ x v φ : v ⬝ᵥ A.map (↑) *ᵥ (((c ϑ).1 / c 1) • D.ι ϑ ((t.1 * c 1 * η * N / card
    (WeylIndex (D.Y D.m) D.columnsY)) • r φ)).1 x =
    η * (β / β * (N * endPeriod (Φ ϑ) (·.rec (Ξ ϑ x v) φ.1))) := by
    obtain ⟨p, q⟩ := J ϑ (Ξ ϑ x v) φ, ((D.iotaAtLevel ϑ (r φ)).algFormRep_eq_self_of_mem (k := ·))
    erw [← ofAlgForm_toAlgForm D.isHCParam_Y (liftChainY _ _ _),
      integral_mul_eq_classIntegral D.isHCParam_Y (D.levelY ϑ _) (isAutomorphic_algFormCoeff _) _
      (l _ _), classIntegral_eq_classSum, classSum_deltaForm fun _ ↦ .mk' (· ⬝ᵥ _) (by simp)] at p
    simpa [← f, n, field, -card_pi, mul_comm (c ϑ).1, mul_assoc] using! congr(η * N * $p)
    intros; rw [levelSpace_smoothFormRep_apply (χ := 1) (by simpa)]; simpa using! L ..
    intro _ h g; simpa using! congr($((ξ ..).2 ⟨_, h⟩).1 g ⬝ᵥ _ *ᵥ $(q _ h).1 g)
  refine fun φ k ↦ (smul_mem_iff _ ?_).1 (subset_span ⟨fun ϑ p _ _ q ↦
    weylGauge_le_one_of_integralAbove _ fun x _ i ↦ congr($(mul_left_cancel₀ (by simp)
    (congr($(m.choose_spec _) i).symm.trans (δ ..))) ∈ embValRing).mpr (mul_mem
    (by simp [div_self_le_one]) (B (hΦ ϑ) (E ϑ x _ φ) q (Bool.rec (fun y ↦ h'
    .. ▸ (weylGauge_deltaForm_le (by simp)).trans <| by simp [IsUltrametricDist.norm_intCast_le_one,
    weylGauge_le_one_iff, *]) (by simpa using! k.1 p ·)))), fun σ x ↦ (o _).elim fun w ⟨u, v⟩ ↦
    u ▸ ?_⟩)
  simp [n, -card_pi]
  have s := D.endPeriod_le (hΦ 1) (E 1 x (σ.symm ∘ w) φ) σ (B := (ite · (D.x ^ 99 * D.b ^ 2).exp
    (weylNormSq w))) (Bool.rec (fun _ ↦ h' .. ▸ (weylNormSq_deltaForm_le (by simp) ..).trans
    (by simp [D.classAut_eq_bot_of_le_chosenLevel (levelY_le_chosenLevel ..) (a false zero_le),
    comp_def])) (k.2 σ))
  have e := congr(‖$((PolyRep.coe_weylNormSq w).trans ((v w).symm.trans (.trans
    (by simp [dotProduct, mulVec]; rfl) congr(σ $(δ _ 1 _ (σ.symm ∘ w) _)))))‖).le
  simp [abs_of_nonneg, ← mul_assoc, le_of_lt] at e s
  nth_grw 1 [hookNumber_le (by exact b false zero_le), div_self_le_one, s, C, ← mul_assoc,
    ← mul_assoc, mul_right_comm] at e
  exact (sqrt_le_iff.1 (div_sqrt ▸ div_le_of_le_mul₀ (by simp) (by positivity) e)).2.trans
    (le_exp_of_log_le (by simpa [log_mul, ← exp_half, NeZero.ne] using D.le_of_hasLogBound))
```
