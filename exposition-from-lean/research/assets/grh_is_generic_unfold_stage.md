---
type: lemma
title: "Genericity at every bounded unfolding stage"
status: draft
source:
  kind: note
depends_on: [grh_filling_fits, grh_gap_is_generic_poincare, grh_gap_is_generic_unfold_step, grh_column_level_zero_eq_comap, grh_reduce_family_lift_residue, grh_card_x0, grh_has_log_bound_index_types, grh_abs_kappa_eq, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_le_of_has_log_bound, grh_log_level_target_mem_icc, grh_log_n_mem_window, grh_m_eq_two_mul_varrho_add_two, grh_volud4_eq, grh_abs_discr_eq_root_discr_pow, grh_mass_pos, grh_root_discr_pos, grh_bessel_degree_pos, grh_frame_scale_prod_pos, grh_k_pos, grh_has_log_bound_filling_data, grh_has_log_bound_good_idempotent, grh_nat_le_of_has_log_bound, grh_has_log_bound_weights, grh_data_n_prime, grh_k_le_r, grh_card_row_index, grh_incl_h_fin_mem_lat_stabilizer, grh_range_incl_h_fin, grh_adelic_cutoff_finite_volume_level, grh_class_aut_column_level_eq_bot, grh_rel_index_level_of, grh_mem_bessel_s, grh_mem_bessel_u, grh_mem_unitary_level_of_bessel_u_mul, grh_is_unimodular_lat_middle, grh_varsigma_strict_anti, grh_w_le_nominal_weight_add, grh_class_sum_norm_eq, grh_lintegral_gauss_sum_le_ideal_zeta, grh_ideal_zeta_int_adeles_pow_le, grh_witt_ohat_of_orthonormal, grh_le_m, grh_principal_level_eq_unitary_level]
uses_definitions: [grh_grading_y, grh_unfold_stage, grh_filling, grh_g_prod, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_column, grh_signs_y, grh_space_y, grh_rat_bessel, grh_unipotent, grh_grading_shift, grh_central_rep, grh_lattice_scale, grh_column_coords, grh_unfold_step, grh_datum_y, grh_rank_twist, grh_filling_is_admissible, grh_grade_of, grh_reduced_image, grh_filling_classes, grh_class_sum, grh_mass_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isGeneric_unfoldStage"
  module: "New.Seesaw.UnfoldingStages"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/UnfoldingStages.lean"
  lines: "29-32"
  statement_hash: "d7fcc223a289"
  proof_hash: "4faa6da42c0c"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E`$ be the CM field of $`D`$ and $`L=2\varrho+1`$, where $`\varrho=\max\{\lfloor m/2\rfloor-1,0\}`$ and $`m`$ is the number of theta lifts of $`D`$. Fix a [tame character](../definitions/grh_data_tame_char.md) $`\vartheta`$ of $`D`$, a column $`\phi`$ in the [space of level-invariant columns](../definitions/grh_column.md) $`\mathcal C_D`$, and then families $`(\xi_j)_{j\in\mathbb N}`$ and $`(y_j)_{j\in\mathbb N}`$ with

```math
\xi_j\in G_\infty(E,\epsilon_{Y_j}),\qquad y_j\in G_f(E,I_j),
```

where $`\epsilon_{Y_j}`$ are the [signs on the basis indices](../definitions/grh_signs_y.md) of $`Y_j`$ and $`I_j`$ is the basis index set of $`Y_j`$. Here $`G_\infty`$ is the product over infinite places of the complex unitary groups of the diagonal sign matrix, and $`G_f`$ is the unitary group of the identity form on the finite adelic space indexed by $`I_j`$. Write $`G_j`$ for their product.

For every $`k\in\mathbb N`$ with $`k\le L`$, let $`\mathcal Y_k`$ be the [chosen grading](../definitions/grh_grading_y.md) of the [chosen space](../definitions/grh_space_y.md) $`Y_k`$ at level $`N`$, with a string of length $`L-k`$. The set $`X_k`$ indexes a basis of the complementary summand, whose vectors all have grade zero. String index $`i`$ has [grade](../definitions/grh_grade_of.md) $`L-k-1-2i`$, so the middle string vector also has grade zero when $`L-k`$ is odd. Let

```math
F_k=F^{\mathrm{unf}}_{k,\mathcal Y_k}\colon G_k\longrightarrow\mathbb C
```

be the [unfolded function](../definitions/grh_unfold_stage.md) for $`\vartheta,\phi,\xi,y`$, formed using $`k\le L+1`$. Then $`F_k`$ is generic for $`\mathcal Y_k`$. Explicitly, $`F_k`$ is continuous and satisfies $`F_k(\gamma h)=F_k(h)`$ for every $`\gamma`$ in the [rational Bessel subgroup](../definitions/grh_rat_bessel.md) $`B_{\mathcal Y_k}(E)`$ and $`h\in G_k`$. Also, for every $`h\in G_k`$ and every $`u`$ in the [unipotent subgroup](../definitions/grh_unipotent.md) $`N_{\mathcal Y_k}`$ for which $`M_k(u)-I`$ raises grades by at least two,

```math
F_k(uh)=\psi_E\!\left(\frac{\jmath}{2}\mathrm{tr}\bigl(\mathsf L_{\mathcal Y_k}\,M_k(u)\bigr)\right)F_k(h).
```

Here $`\mathsf L_{\mathcal Y_k}`$ is the [adelic shift matrix](../definitions/grh_grading_shift.md) of $`\mathcal Y_k`$, $`M_k(u)`$ is the adelic matrix of $`u`$ in rational coordinates, $`\psi_E`$ is the standard adelic additive character, and $`\jmath`$ is the element specified by the attached Weil data. Raising grades by at least two means the entry in row $`b`$ and column $`a`$ vanishes whenever $`\mathrm{grade}(b)<\mathrm{grade}(a)+2`$.

## Proof

Fix $`P,D,\vartheta,\phi,\xi,y`$ and induct on $`k`$, retaining the bound $`k\le L`$. Let $`S=\mathrm{filling}(D)`$ be the [filling datum](../definitions/grh_filling.md) of $`D`$, let $`g=g_0g_1`$ be the [product of the two primes](../definitions/grh_g_prod.md) of $`D`$, and let $`\varpi`$ be the purely imaginary generator of the different of $`E`$ attached by $`P`$ to the exponent $`s`$ of $`D`$. By the definition of the filling, the prime product and different generator of $`S`$ are $`g`$ and $`\varpi`$. By the definition of the chosen gradings, every grading $`\mathcal Y_k`$ with $`k\le L`$ has underlying field constant

```math
c(\mathcal Y_k)=-\bigl(\jmath(g\varpi)\bigr)^{-1}.
```

### Base case $`k=0`$

For $`k=0`$, we use [the fit of the filling data at stage zero](grh_filling_fits.md), which gives the fit of $`S`$ for $`Y_0`$ and $`\mathcal Y_0`$. To apply [the genericity theorem for filling Poincaré series](grh_gap_is_generic_poincare.md), we first verify all thirteen [admissibility conditions for filling data](../definitions/grh_filling_is_admissible.md) for $`S`$.

Write $`a=|X_0|`$ for the [column rank](grh_card_x0.md) of $`D`$, $`r=|I|`$ for its [row rank](grh_card_row_index.md), $`n=\varrho+1`$, $`f=|V_E^\infty|`$ for the number of infinite places of $`E`$, and $`\delta=\mathrm{rd}_E`$ for its root discriminant. By $`m=2(\varrho+1)`$ [↗](grh_m_eq_two_mul_varrho_add_two.md) and $`a=r+1-m`$ (exact since [at least](grh_le_m.md) $`10000`$ lifts occur and $`a\ge1`$ by [positivity of the column rank](grh_k_pos.md)), we have $`m=2n`$, $`r-a=m-1=2\varrho+1`$, and $`r-(a-1)=m`$. Put $`\xi=\log x`$, $`\xi_1=\log x_1`$, $`\beta=\log b`$, $`\ell=\log\beta`$, and $`q=\ell/5+c_P`$, where $`c_P`$ is the parameter constant of $`P`$. Admissibility of $`D`$ gives $`c_P\ge 64`$, $`10^{12}c_P\le\ell`$, $`100\ell\le\xi`$, $`10^6\xi\le\xi_1`$, and $`10^6\xi_1\le\beta`$ (hence $`10^{12}\xi\le\beta`$, $`\ell>0`$, $`\xi>0`$, and $`\beta>1`$).

**Condition 1 (column level).** The [stage-zero column-level identity](grh_column_level_zero_eq_comap.md) gives $`K^{\mathrm{col}}_0=\iota^{-1}(K(g))`$, which is condition 1 for $`S`$.

**Condition 2 (surjectivity of reduction).** Let $`G_f^{\mathrm{std}}=G_f(E,I)`$ be the finite adelic unitary group of the identity form on $`I`$, and $`K_f^{\mathrm{std}}=G_f^{\mathrm{std}}\cap\mathrm{GL}_r(\widehat{\mathcal O}_E)`$ its standard integral subgroup. Take any family $`s=(s_{i,w})_{i\in\{0,1\},\,w\in\mathcal P_i}\in\mathsf G_S=\prod_{i\in\{0,1\}}\prod_{w\in\mathcal P_i}\mathrm{GL}_r(k_w)`$. By the construction of $`S`$, the chosen places $`\mathcal P=\mathcal P_0\sqcup\mathcal P_1`$ are distinct and conjugate-apart ($`\bar w\notin\mathcal P`$ for all $`w\in\mathcal P`$). Hence [reduction of the chosen residue lift](grh_reduce_family_lift_residue.md) produces $`k'\in K_f^{\mathrm{std}}`$ whose entrywise reduction at each $`w\in\mathcal P_i`$ equals $`s_{i,w}`$. Let $`x_f`$ be the finite component of the adelic frame of $`Y_0`$, $`B^{\mathrm{lat}}`$ the lattice basis matrix of $`S`$, and $`\eta^\sharp`$ the block-diagonal image in standard coordinates of the twist $`\eta`$ from the stage-zero fit, with $`\iota(\eta)=(B^{\mathrm{lat}})^{-1}\eta^\sharp B^{\mathrm{lat}}\in G_f^{\mathrm{lat}}`$. Since $`x_f`$ carries the identity form on $`I`$ to the rational Gram matrix $`J^{\mathrm{rat}}`$ of $`Y_0`$, $`B^{\mathrm{lat}}`$ carries $`J^{\mathrm{rat}}`$ to the lattice Gram matrix $`J^{\mathrm{lat}}`$, and $`\iota(\eta)`$ preserves $`J^{\mathrm{lat}}`$, the map

```math
\mathfrak f\colon G_f^{\mathrm{std}}\xrightarrow{\ \sim\ } G_f^{\mathrm{lat}},\qquad \mathfrak f(h)=\iota(\eta)^{-1}(B^{\mathrm{lat}})^{-1}x_f h x_f^{-1}B^{\mathrm{lat}}\iota(\eta),
```

is a group isomorphism. By condition 4 of [the stage-zero fit](grh_filling_fits.md), $`x_f=u\,\eta^\sharp B^{\mathrm{lat}}k_1`$ for a scalar finite idele $`u\in\mathbb A_{E,f}^\times`$ and an integral invertible matrix $`k_1\in\mathrm{GL}_r(\widehat{\mathcal O}_E)`$ satisfying $`\mathrm{red}_w(k_1)=I_r`$ at every $`w\in\mathcal P`$. Substituting $`x_f`$ and $`\iota(\eta)`$ and using centrality of $`u`$ yields $`\mathfrak f(h)=k_1 h k_1^{-1}`$ as matrices. Because $`k'\in K_f^{\mathrm{std}}`$ and $`k_1\in\mathrm{GL}_r(\widehat{\mathcal O}_E)`$, the element $`\mathfrak f(k')=k_1 k' k_1^{-1}`$ belongs to $`G_f^{\mathrm{lat}}\cap\mathrm{GL}_r(\widehat{\mathcal O}_E)=K^{\mathrm{lat}}`$. At every $`w\in\mathcal P_i`$, entrywise reduction is a ring homomorphism on integral matrices, so $`\mathrm{red}_w(\mathfrak f(k'))=\mathrm{red}_w(k_1)\mathrm{red}_w(k')\mathrm{red}_w(k_1)^{-1}=s_{i,w}`$. Thus $`\mathrm{red}\colon K^{\mathrm{lat}}\to\mathsf G_S`$ is surjective.

**Conditions 3–6 (basic scale and level bounds).** At each infinite place $`v`$, the [different bound, part 1](grh_has_log_bound_index_types.md) gives $`|\Phi_v(\varpi)|`$ upper exponent $`12\xi`$ and lower exponent $`10\xi`$. Since $`b=e^\beta`$ has lower exponent $`\beta`$ and $`12\xi<\beta`$, [weak comparison](grh_le_of_has_log_bound.md) gives $`|\Phi_v(\varpi)|\le b`$, which is condition 3. By the [formula](grh_abs_kappa_eq.md) for $`|\kappa_v|`$, $`|\kappa_v|=g|\Phi_v(\varpi)|/(2\pi)`$. Combining the [prime-product bound, part 15](grh_has_log_bound_scales.md) (exponents $`[22,20]_u\beta`$ for $`g`$) with the [numeral, product, reciprocal, quotient, power](grh_has_log_bound_rules.md) and $`\pi`$ rules, parts 2, 5, 7–10 and 19 (exponents $`[2,0]_u`$ for $`2`$ and $`[4,0]_u`$ for $`\pi`$), $`|\kappa_v|`$ has lower exponent $`20\beta+10\xi-6>0`$ and upper exponent $`22\beta+12\xi<23\beta`$. Comparing with $`1`$ (upper exponent $`0`$) and $`b^{23}`$ (lower exponent $`23\beta`$) via [weak comparison](grh_le_of_has_log_bound.md) yields $`1\le|\kappa_v|\le b^{23}`$, giving conditions 4 and 5. For condition 6, the [target bound](grh_log_level_target_mem_icc.md) and [level window](grh_log_n_mem_window.md) give

```math
\log N\le\lambda_N+\sqrt{\beta}\le 29m\beta+\sqrt{\beta}\le 30m\beta=60n\beta,
```

using $`\sqrt{\beta}<\beta`$ (as $`\beta>1`$), $`m\ge1`$, and $`m=2n`$. Exponentiating gives $`N\le b^{60n}`$.

**Relative index $`J=(N^a-1)^f`$ and Condition 12.** Let $`H_f`$ be the finite adelic unitary group of the identity form on $`X_0`$, $`K_0=H_f\cap\mathrm{GL}_a(\widehat{\mathcal O}_E)`$ its standard integral subgroup, and $`H_0=\iota^{-1}(K^{\mathrm{lat}})\le H_f`$. Let $`p\in\widehat{\mathcal O}_E\cap\mathbb A_{E,f}^\times`$ be the conjugate level generator of $`S`$, satisfying $`p\bar p=N`$. By the [lattice stabilizer criterion](grh_incl_h_fin_mem_lat_stabilizer.md), for every $`h\in H_f`$,

```math
\iota(h)\in K^{\mathrm{lat}}\quad\Longleftrightarrow\quad h\in K_0\ \text{ and }\ \forall j\in X_0,\ (h-I_a)_{k_0 j}\in p\widehat{\mathcal O}_E.
```

In particular, $`H_0\subseteq K_0`$, so $`K_0\cap\iota^{-1}(K^{\mathrm{lat}})=H_0`$. Because $`N`$ splits completely in $`E`$ (by its cyclotomic conductor congruence) and $`p\bar p=N`$, the set $`\mathcal P_N`$ of finite places $`w`$ of $`E`$ at which $`v_w(p)=1`$ contains exactly one place from each of the $`f`$ CM-conjugate pairs above $`N`$, so $`|\mathcal P_N|=f`$, its places are distinct and conjugate-apart, each $`w\in\mathcal P_N`$ has residue field $`k_w\cong\mathbb F_N`$, and $`p`$ is a unit at every finite place outside $`\mathcal P_N`$. For $`h\in K_0`$, the congruence $`(h-I_a)_{k_0 j}\in p\widehat{\mathcal O}_E`$ for all $`j\in X_0`$ therefore holds if and only if at every $`w\in\mathcal P_N`$ the $`k_0`$-th row of $`\mathrm{red}_w(h)\in\mathrm{GL}_a(\mathbb F_N)`$ equals the distinguished unit row $`e_{k_0}^{\mathsf T}`$ (equivalently, $`\mathrm{red}_w(h)^{-\mathsf T}`$ fixes $`e_{k_0}`$). Thus $`H_0`$ is the congruence level subgroup $`K\bigl(\mathcal P_N,\prod_{w\in\mathcal P_N}\mathrm{Stab}_{\mathrm{row}}(e_{k_0}^{\mathsf T})\bigr)`$ in $`K_0`$. Applying [the index of a congruence subgroup defined by simultaneous reduction](grh_rel_index_level_of.md) to the finite, distinct, conjugate-apart family $`\mathcal P_N`$ gives

```math
J:=[K_0:H_0]=\prod_{w\in\mathcal P_N}\bigl[\mathrm{GL}_a(\mathbb F_N):\mathrm{Stab}_{\mathrm{row}}(e_{k_0}^{\mathsf T})\bigr]=(N^a-1)^f,
```

because $`\mathrm{GL}_a(\mathbb F_N)`$ acts transitively on the $`N^a-1`$ nonzero row vectors in $`\mathbb F_N^a`$.

Since $`N`$ is the [chosen prime](grh_data_n_prime.md) of $`D`$ and the [column rank is positive](grh_k_pos.md), we have $`N^a\ge N\ge 2`$, hence $`N^a-1\ge N-1\ge N/2>0`$ and $`J>0`$. Using $`\log(1+z)\le z`$ for $`z\ge0`$,

```math
0\le fa\log N-\log J=f\log\!\left(1+\frac{1}{N^a-1}\right)\le\frac{f}{N^a-1}\le\frac{2f}{N}.
```

Combined with the [level window](grh_log_n_mem_window.md), this puts $`\log J`$ in $`[fa\lambda_N-2f/N,\,fa(\lambda_N+\sqrt{\beta})]`$. By the [level bound, part 5](grh_has_log_bound_index_types.md), $`N`$ has lower exponent $`101\beta`$, so the [numeral, reciprocal and quotient rules, parts 2, 7 and 9](grh_has_log_bound_rules.md) give $`2/N`$ upper exponent $`2-101\beta`$, which is strictly less than the lower exponent $`\ell=\log\beta`$ of $`\beta`$ from the [scale bound, part 1](grh_has_log_bound_scales.md) (since $`\ell>0`$ and $`\beta>1`$). By [weak comparison](grh_le_of_has_log_bound.md), $`2/N\le\beta`$, so $`\log J\ge fa\log N-f\beta`$, i.e. $`J\ge(N^a/b)^f`$, which is condition 12.

**Column class count $`|\mathcal C_S|=|\overline H|\,J\,\mathrm{mass}(E,a)`$.** By the [image of the finite adelic inclusion](grh_range_incl_h_fin.md), $`\iota(H_0)`$ is the intersection of the definite Bessel factor $`\mathsf H`$ with $`K^{\mathrm{lat}}`$, so its [reduced image](../definitions/grh_reduced_image.md) is $`\overline H=\mathrm{red}(\iota(H_0))`$. Since $`K(g)=\ker(\mathrm{red})`$ on $`K^{\mathrm{lat}}`$, the [stage-zero pullback identity](grh_column_level_zero_eq_comap.md) identifies $`K_c=K^{\mathrm{col}}_0`$ with $`\ker(\mathrm{red}\circ\iota|_{H_0})`$. Therefore $`[H_0:K_c]=|\overline H|`$ and $`[K_0:K_c]=[K_0:H_0][H_0:K_c]=J|\overline H|`$.

Let $`\Gamma`$ be the image in $`H_f`$ of the rational points of the definite unitary group on $`X_0`$, so the [filling classes](../definitions/grh_filling_classes.md) are $`\mathcal C_S=\Gamma\backslash H_f/K_c`$. Because the form on $`X_0`$ is positive definite and $`K_0`$ is its standard integral level, the coarse class set $`\Gamma\backslash H_f/K_0`$ and its stabilizers are finite by [finite type at definite level, part 6](grh_adelic_cutoff_finite_volume_level.md). For any representative $`d\in H_f`$ of a coarse class, the map $`kK_c\mapsto\Gamma dkK_c`$ identifies the fiber of $`\Gamma\backslash H_f/K_c\to\Gamma\backslash H_f/K_0`$ over $`\Gamma dK_0`$ with the orbits of $`A_d=d^{-1}\Gamma d\cap K_0`$ acting on $`K_0/K_c`$ by left multiplication. The stabilizer of $`kK_c`$ in $`A_d`$ is $`A_d\cap kK_ck^{-1}`$, which conjugation by $`d`$ identifies with $`\Gamma\cap(dk)K_c(dk)^{-1}`$; this group is trivial by [triviality of the stage-zero stabilizers](grh_class_aut_column_level_eq_bot.md) at $`dk`$. Hence every orbit has size $`|A_d|`$ and the fiber over $`\Gamma dK_0`$ has size $`[K_0:K_c]/|A_d|=J|\overline H|/|A_d|`$. Summing over coarse classes gives

```math
|\mathcal C_S|=J|\overline H|\sum_{[d]\in\Gamma\backslash H_f/K_0}\frac{1}{|A_d|}=J|\overline H|\,\mathrm{mass}(E,a),
```

where the sum is the [stabilizer-weighted class sum](../definitions/grh_class_sum.md) of $`1`$ (as $`A_d`$ is conjugate to $`\Gamma\cap dK_0d^{-1}`$), which equals the rank-$`a`$ [mass](../definitions/grh_mass_2.md) $`M_a=\mathrm{mass}(E,a)`$ after reindexing $`X_0`$ by its $`a`$ elements.

**Reduced Bessel order $`|\overline B|=|\overline H|\,U`$.** Put $`U=g^{f\varrho(2a+2\varrho+1)}`$. Let $`B=\mathsf S\le G_f^{\mathrm{lat}}`$ be the Bessel subgroup, $`\mathsf U\le G_f^{\mathrm{lat}}`$ its block-unitriangular unipotent subgroup, and $`\mathsf H\le G_f^{\mathrm{lat}}`$ its middle factor, with reduced images $`\overline B,\overline U,\overline H\le\mathsf G_S`$. By the [Bessel subgroup factorization](grh_mem_bessel_s.md), every $`s\in B`$ writes as $`s=uh`$ with $`u\in\mathsf U`$ and $`h\in\mathsf H`$. By [descent of unitary level membership to the Bessel](grh_mem_unitary_level_of_bessel_u_mul.md) $`H`$-factor:
- applied at level $`1`$ ($`K^{\mathrm{lat}}`$), if $`uh\in K^{\mathrm{lat}}`$ then $`h\in K^{\mathrm{lat}}`$ and hence $`u=(uh)h^{-1}\in K^{\mathrm{lat}}`$, so multiplication $`\overline U\times\overline H\to\overline B`$ is surjective;
- applied at level $`g`$ ($`K(g)`$), if $`\bar u=\bar h`$ in $`\mathsf G_S`$ for $`u\in\mathsf U\cap K^{\mathrm{lat}}`$ and $`h\in\mathsf H\cap K^{\mathrm{lat}}`$, then $`u^{-1}h`$ lies in $`K(g)=\ker(\mathrm{red})`$, the kernel of reduction at the chosen places. Reduction at the chosen places checks only one place of each conjugate pair above $`g_0`$ and $`g_1`$; by the [equality of the principal and unitary levels](grh_principal_level_eq_unitary_level.md), unitarity transfers the identity reduction to the conjugate places, so this kernel equals the unitary level of $`g`$, the subgroup of $`K^{\mathrm{lat}}`$ of elements $`x`$ with $`g^{-1}(x-I)`$ integral. Hence $`u^{-1}h`$ lies in the unitary level of $`g`$ with $`u^{-1}\in\mathsf U`$, the descent lemma gives $`h`$ in the unitary level of $`g`$, which is again $`K(g)`$, and so $`\bar h=\bar u=1`$, whence $`\overline U\cap\overline H=\{1\}`$ and multiplication $`\overline U\times\overline H\to\overline B`$ is injective.

Thus $`|\overline B|=|\overline H|\,|\overline U|`$. To compute $`|\overline U|`$, order the lattice basis $`I`$ by the level function $`\mathrm{lev}`$: $`e_0,\ldots,e_{\varrho-1}`$ (levels $`0,\ldots,\varrho-1`$), $`X_0\sqcup\{z\}`$ (level $`\varrho`$, of size $`a+1`$), and $`e^*_{\varrho-1},\ldots,e^*_0`$ (levels $`\varrho+1,\ldots,2\varrho`$). By the [entrywise criterion for the Bessel unipotent subgroup](grh_mem_bessel_u.md), $`\mathsf U=G_f^{\mathrm{lat}}\cap N_{\mathrm{lev}}(\mathbb A_{E,f})`$, where $`N_{\mathrm{lev}}(R)`$ is the group of matrices over a ring $`R`$ with $`M_{ij}=\delta_{ij}`$ whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$. Since reduction is a ring homomorphism on integral matrices, $`\overline U\subseteq\prod_{i\in\{0,1\}}\prod_{w\in\mathcal P_i}N_{\mathrm{lev}}(k_w)`$. Conversely, given any tuple $`(M_w)_{w\in\mathcal P}\in\prod_{w\in\mathcal P}N_{\mathrm{lev}}(k_w)`$:
- at each $`w\in\mathcal P`$, lift the free entries (those with $`\mathrm{lev}(i)<\mathrm{lev}(j)`$) arbitrarily to $`\mathcal O_w`$ and keep $`\delta_{ij}`$ for $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$, obtaining $`\widetilde M_w\in N_{\mathrm{lev}}(\mathcal O_w)`$ (invertible over $`\mathcal O_w`$ with $`\widetilde M_w^{-1}\in N_{\mathrm{lev}}(\mathcal O_w)`$) reducing to $`M_w`$;
- at the conjugate place $`\bar w`$ (distinct from all places in $`\mathcal P`$), set $`\widetilde M_{\bar w}=\bigl(J^{\mathrm{lat}}\bigr)^{-1}(\tau_w(\widetilde M_w^{-1}))^{\mathsf T}J^{\mathrm{lat}}`$, where $`\tau_w\colon E_w\xrightarrow{\sim}E_{\bar w}`$ is the isomorphism induced by CM conjugation;
- at every finite place $`v\notin\mathcal P\cup\overline{\mathcal P}`$, set $`\widetilde M_v=I_r`$.

By [unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md), $`J^{\mathrm{lat}}\in\mathrm{GL}_r(\mathbb Z)`$ is symmetric and invertible over $`\widehat{\mathcal O}_E`$, so $`\widetilde M_{\bar w}\in\mathrm{GL}_r(\mathcal O_{\bar w})`$ and the pair $`(\widetilde M_w,\widetilde M_{\bar w})`$ satisfies the unitary condition for $`J^{\mathrm{lat}}`$. Moreover, $`J^{\mathrm{lat}}_{pq}\ne0`$ implies $`\mathrm{lev}(p)+\mathrm{lev}(q)=2\varrho`$, so conjugation by $`J^{\mathrm{lat}}`$ reverses levels; since $`(\tau_w(\widetilde M_w^{-1}))^{\mathsf T}`$ is lower-unitriangular for $`\mathrm{lev}`$, its conjugate $`\widetilde M_{\bar w}`$ lies in $`N_{\mathrm{lev}}(\mathcal O_{\bar w})`$. The assembled finite adelic matrix $`\widetilde M=(\widetilde M_v)_v`$ therefore lies in $`\mathsf U\cap K^{\mathrm{lat}}`$ and reduces to $`(M_w)_{w\in\mathcal P}`$. Hence $`\overline U=\prod_{i\in\{0,1\}}\prod_{w\in\mathcal P_i}N_{\mathrm{lev}}(k_w)`$. In the level-ordered block form

```math
\begin{pmatrix} A & B & C \\ 0 & I_{a+1} & D \\ 0 & 0 & E \end{pmatrix}
```

with $`A,E`$ upper-unitriangular of size $`\varrho\times\varrho`$, $`B`$ of size $`\varrho\times(a+1)`$, $`D`$ of size $`(a+1)\times\varrho`$, and $`C`$ of size $`\varrho\times\varrho`$, the number of free entries at each $`w\in\mathcal P`$ is

```math
\frac{\varrho(\varrho-1)}{2}+\frac{\varrho(\varrho-1)}{2}+2\varrho(a+1)+\varrho^2=\varrho(2a+2\varrho+1).
```

Since $`|\mathcal P_0|=|\mathcal P_1|=f`$ and $`|k_w|=g_i`$ for $`w\in\mathcal P_i`$, multiplying over all $`w\in\mathcal P`$ yields $`|\overline U|=(g_0g_1)^{f\varrho(2a+2\varrho+1)}=U`$, and hence $`|\overline B|=|\overline H|\,U`$.

**Coordinate estimate and Condition 11.** Write $`Q=|I_S|=\prod_{v\in V_E^\infty}|I_v|\ge1`$ and let $`A_D=R(xb)`$ be the rounded parameter of $`D`$. At each infinite place $`v`$, condition 1 of [the stage-zero fit](grh_filling_fits.md) supplies mutually inverse complex matrices between $`I_v`$ and the Weyl index set $`T_v=I_{X_0,c_v}`$, where $`c_v`$ is the [column multiplicity function](../definitions/grh_data_kappa.md), so $`|I_v|=|T_v|`$. By the definition of $`c_v`$, among heights $`1\le h< a`$ only height $`1`$ has nonzero multiplicity $`d_v\in\{0,A_D\}`$. Since $`a>1`$ (as $`a`$ has lower exponent $`5\xi-2>0`$), the Weyl basis for a one-row weight of degree $`d_v`$ in $`a`$ variables is in bijection with the degree-$`d_v`$ monomials in $`a`$ variables, so

```math
|I_v|=|T_v|=\binom{d_v+a-1}{a-1}\le\binom{A_D+a}{a}\le(a+A_D)^a.
```

Together with $`(a-1)!\le a^a`$, this gives $`Q((a-1)!)^f\le((a+A_D)a)^{af}`$. By the [scale bounds, parts 7 and 18](grh_has_log_bound_scales.md), $`a`$ has upper exponent $`5\xi+3`$ and $`A_D`$ has upper exponent $`\beta+\xi+1`$, so by the [sum and product rules, parts 5 and 6](grh_has_log_bound_rules.md), $`(a+A_D)a`$ has upper exponent $`(\beta+\xi+2)+(5\xi+3)=\beta+6\xi+5<5\beta/4`$ (since $`10^{12}\xi\le\beta`$). By [weak comparison](grh_le_of_has_log_bound.md) against $`b^{5/4}`$, $`(a+A_D)a\le b^{5/4}`$, and raising to the $`af`$-th power yields the coordinate estimate

```math
Q\,((a-1)!)^f\le b^{5af/4}.
```

Since $`(a-1)!\ge1`$ and $`b\ge1`$, this immediately gives $`|I_S|=Q\le b^{5af/4}\le b^{2af}`$, which is condition 11.

**Degree estimate.** Write $`w(v)`$ for the nominal weight at $`v`$ and $`W=\sum_{v\in V_E^\infty}\log w(v)`$. By condition 1 of [the stage-zero fit](grh_filling_fits.md), at each $`v\in V_E^\infty`$ the doubled row parameter $`l_v`$ is $`2l^{\mathrm{row}}_v`$ under the basis numbering $`I\simeq\{0,\ldots,r-1\}`$. Since $`l^{\mathrm{row}}_v`$ is [strictly decreasing](grh_varsigma_strict_anti.md), $`l_v(l)< l_v(i)`$ corresponds to $`i< l`$, so the half-differences are $`l^{\mathrm{row}}_v(i)-l^{\mathrm{row}}_v(l)\ge1`$ for $`0\le i< l< r`$, and

```math
\deg S_v=\frac{\prod_{0\le i< l< r}\bigl(l^{\mathrm{row}}_v(i)-l^{\mathrm{row}}_v(l)\bigr)}{\prod_{l=0}^{r-1}l!}.
```

For $`0\le i< l< a-1`$, we have $`l^{\mathrm{row}}_v(i)=\lfloor a/2\rfloor-1-i`$, so $`l^{\mathrm{row}}_v(i)-l^{\mathrm{row}}_v(l)=l-i`$ and $`\prod_{i=0}^{l-1}(l^{\mathrm{row}}_v(i)-l^{\mathrm{row}}_v(l))=l!`$, which cancels the denominator factor $`l!`$ for every $`l< a-1`$. Taking logarithms and summing over all $`f`$ places $`v`$ yields

```math
\log\deg S+f\sum_{l=a-1}^{r-1}\log(l!)=\sum_{v\in V_E^\infty}\sum_{l=a-1}^{r-1}\sum_{i=0}^{l-1}\log\bigl(l^{\mathrm{row}}_v(i)-l^{\mathrm{row}}_v(l)\bigr).
```

Fix $`v`$ and $`a-1\le l< r`$ (there are $`r-(a-1)=m`$ such indices $`l`$), and set $`j=l+2-a\in\{1,\ldots,m\}`$, so $`l^{\mathrm{row}}_v(l)=h_2-w_j(v)`$ where $`w_j(v)=B_v+jh+h_2`$ with $`h=2h_2=2r^8`$ and $`B_v\ge w(v)`$ by rounding up.
- *Lower bound.* Every summand $`\log(l^{\mathrm{row}}_v(i)-l^{\mathrm{row}}_v(l))`$ is nonnegative, so we restrict the inner sum to $`0\le i< a-1`$ ($`a-1`$ terms). For such $`i`$, $`l^{\mathrm{row}}_v(i)\ge\lfloor a/2\rfloor+1-a\ge-a`$, while $`-l^{\mathrm{row}}_v(l)=B_v+jh\ge w(v)+h`$. Since $`h=2r^8>r\ge a`$, we obtain $`l^{\mathrm{row}}_v(i)-l^{\mathrm{row}}_v(l)\ge w(v)`$, and summing over $`i,l,v`$ gives the lower bound $`m(a-1)W`$.
- *Upper bound.* For $`0\le i< l`$, if $`i< a-1`$ then $`l^{\mathrm{row}}_v(i)\le\lfloor a/2\rfloor-1< h_2`$, and if $`i\ge a-1`$ then $`l^{\mathrm{row}}_v(i)=h_2-w_{i+2-a}(v)\le h_2`$; in both cases $`l^{\mathrm{row}}_v(i)-l^{\mathrm{row}}_v(l)\le w_j(v)`$. Since $`j\le m\le 2m`$, the [lift-weight upper bound](grh_w_le_nominal_weight_add.md) gives $`w_j(v)\le w(v)+x^{42}`$. By the [weight bound, part 1](grh_has_log_bound_weights.md), $`w(v)`$ has lower exponent $`\beta-\xi_1`$, while $`x^{43}`$ has upper exponent $`43\xi<\beta-\xi_1`$, so $`x^{42}\le w(v)/x`$ by [weak comparison](grh_le_of_has_log_bound.md) and hence $`w_j(v)\le w(v)(1+1/x)\le w(v)e^{1/x}`$, i.e. $`\log w_j(v)\le\log w(v)+1/x`$. Since $`\log w(v)\ge\beta-\xi_1>0`$ and $`l< r`$, summing over $`i< l`$, $`a-1\le l< r`$, and $`v\in V_E^\infty`$ gives the upper bound $`mr(W+f/x)`$.

Thus we have the degree estimate

```math
m(a-1)W\le\log\deg S+f\sum_{l=a-1}^{r-1}\log(l!)\le mr\Bigl(W+\frac{f}{x}\Bigr).
```

**Consecutive mass estimate and telescoping.** We next verify that for every integer $`j\ge 4\varrho+12`$ (with $`8f\le 2^\varrho`$), the rank-$`j`$ mass $`M_j=\mathrm{mass}(E,j)`$ satisfies

```math
\left|\log M_{j+1}-\log M_j-f\Bigl(\bigl(j+\tfrac12\bigr)\log\delta+\log(j!)-(j+1)\log(2\pi)\Bigr)\right|\le\frac{2}{2^\varrho}.
```

First check the thresholds $`8f\le 2^\varrho`$, $`4\varrho+12\le a`$, and $`n^7=(\varrho+1)^7\le a`$:
- by the [place count, part 11](grh_has_log_bound_scales.md) and the [power-of-two bound, part 1](grh_has_log_bound_filling_data.md), $`8f`$ has upper exponent $`8+11\xi+q<10\beta`$ while $`2^\varrho`$ has lower exponent $`10\beta`$;
- by the [plane count, part 1](grh_has_log_bound_good_idempotent.md) and the [column rank, part 7](grh_has_log_bound_scales.md), $`4\varrho+12`$ has upper exponent $`\max(4+\xi/2+2,12)+1<5\xi-2`$ while $`a`$ has lower exponent $`5\xi-2`$;
- similarly, $`(\varrho+1)^7`$ has upper exponent $`7(\xi/2+3)<5\xi-2`$.

By the [sum, product and cast rules, parts 5–6 and 12–14](grh_has_log_bound_rules.md) and [natural-number comparison](grh_nat_le_of_has_log_bound.md), all three inequalities $`8f\le 2^\varrho`$, $`4\varrho+12\le a`$, and $`n^7\le a`$ hold (the last ensures ordinary subtraction in the exponent $`a-n^7`$ of condition 7).

For rank $`d`$, write $`G_{d,f}`$, $`\Gamma_d`$, and $`K_d`$ for the finite adelic unitary group of the identity form, its diagonally embedded rational subgroup, and its standard integral subgroup in the [mass definition](../definitions/grh_mass_2.md). Now let $`j\ge 4\varrho+12`$ (in particular $`j+1\ge 3`$) and apply [Siegel's formula for one vector](grh_class_sum_norm_eq.md) in rank $`j+1`$ with $`\Phi_0=\mathbf 1_{\widehat{\mathcal O}_E^{j+1}}`$, $`K=K_{j+1}`$, and $`\alpha=1`$. On the left side, for any $`g\in G_{j+1,f}`$ and any $`y\in E^{j+1}`$ with $`y^{\mathrm H}y=1`$ and $`g^{-1}y\in\widehat{\mathcal O}_E^{j+1}`$, Witt's theorem over $`E`$ gives $`\gamma\in\Gamma_{j+1}`$ with $`\gamma e_{j+1}=y`$, and [Witt's extension theorem](grh_witt_ohat_of_orthonormal.md) over $`\widehat{\mathcal O}_E`$ applied to the norm-one vector $`g^{-1}\gamma e_{j+1}\in\widehat{\mathcal O}_E^{j+1}`$ gives $`k\in K_{j+1}`$ with $`ke_{j+1}=g^{-1}\gamma e_{j+1}`$, so $`\gamma^{-1}gk=\mathrm{diag}(h,1)`$ for some $`h\in G_{j,f}`$. The assignment $`h\mapsto(\mathrm{diag}(h,1),e_{j+1})`$ induces a bijection between $`\Gamma_j\backslash G_{j,f}/K_j`$ and the $`\Gamma_{j+1}`$-orbits of pairs $`(gK_{j+1},y)`$ with $`y^{\mathrm H}y=1`$ and $`g^{-1}y\in\widehat{\mathcal O}_E^{j+1}`$, matching stabilizers $`\Gamma_j\cap hK_jh^{-1}\cong\Gamma_{j+1}\cap gK_{j+1}g^{-1}\cap\mathrm{Stab}(y)`$. Double-counting weighted orbits therefore identifies the left side of Siegel's formula with $`M_j`$:

```math
M_j=M_{j+1}\,|D_E|^{1/4}\left(\frac{\pi^{j+1}}{j!}\right)^f\int_{\mathbb A^+}F(z)\,dz,\qquad F(z)=\int_{\widehat{\mathcal O}_E^{j+1}}\psi_f\!\left(\frac12 z(x^{\mathrm H}x-1)\right)dx.
```

Let $`C=\{z\in\mathbb A^+:\psi_f(zw)=1\text{ for all }w\in\widehat{\mathcal O}_E\}`$, which has measure $`1`$ in $`\mathbb A^+`$. Because $`E`$ has Weil data, there is a trace-one element $`\tau\in\widehat{\mathcal O}_E`$ ($`\tau+\bar\tau=1`$), so for every $`z\in C`$ and $`x\in\widehat{\mathcal O}_E^{j+1}`$ we have $`x^{\mathrm H}x-1\in\widehat{\mathcal O}_E\cap\mathbb A^+`$ and $`\psi_f(\tfrac12 z(x^{\mathrm H}x-1))=\psi_f(z(x^{\mathrm H}x-1)\tau)=1`$. Thus $`F(z)=V_E^{j+1}`$ on $`C`$ and $`\int_C F(z)\,dz=V_E^{j+1}`$, where $`V_E=2^f/\sqrt{|D_E|}=(2/\delta)^f`$ by the [volume formula](grh_volud4_eq.md) and the [discriminant identity](grh_abs_discr_eq_root_discr_pow.md). Put $`\mu=2\varrho+5=(\varrho+1)+\varrho+4`$. Since $`[E:\mathbb Q]=2f\le 8f\le 2^\varrho`$, [the ideal zeta power bound](grh_ideal_zeta_int_adeles_pow_le.md) (with parameters $`\varrho+1,\varrho,1`$) gives $`\zeta_{\widehat{\mathcal O}_E}(\mu)\le 1+2^{-(\varrho+1)}\le 2`$. Since $`2(\mu+1)=4\varrho+12\le j< j+1`$, [the integrated Gauss sum bound](grh_lintegral_gauss_sum_le_ideal_zeta.md) gives

```math
V_E^{j+1}+\int_{\mathbb A^+\setminus C}|F(z)|\,dz=\int_{\mathbb A^+}|F(z)|\,dz\le\zeta_{\widehat{\mathcal O}_E}(\mu)V_E^{j+1}\le\bigl(1+2^{-(\varrho+1)}\bigr)V_E^{j+1},
```

so $`\int_{\mathbb A^+}F(z)\,dz=V_E^{j+1}(1+\varepsilon)`$ with $`|\varepsilon|\le 2^{-(\varrho+1)}\le 1/2`$. Substituting $`V_E=(2/\delta)^f`$ and $`|D_E|^{1/4}=\delta^{f/2}`$ (with [positivity of the masses](grh_mass_pos.md) and [positivity of the root discriminant](grh_root_discr_pos.md)) into Siegel's identity yields

```math
\frac{M_j}{M_{j+1}}=\left(\frac{(2\pi)^{j+1}}{\delta^{j+1/2}\,j!}\right)^f|1+\varepsilon|.
```

Taking logarithms and using $`|\log|1+\varepsilon||\le|\log(1+\varepsilon)|\le 2|\varepsilon|\le 2^{-\varrho}\le 2/2^\varrho`$ for $`|\varepsilon|\le 1/2`$ proves the consecutive mass estimate.

Since [the column rank is at most the row rank](grh_k_le_r.md) and $`a\ge 4\varrho+12`$, we sum the consecutive mass estimate over $`a\le j< r`$ ($`r-a=m-1=2\varrho+1`$ terms). Using $`\sum_{j=a}^{r-1}j=(m-1)(a+r-1)/2=(m-1)(a+\varrho)`$, put $`A=\log(g\delta/(2\pi))`$, $`C=\log(\sqrt{\delta}/(2\pi))`$, $`S_{\mathrm{fac}}=f\sum_{j=a}^{r-1}\log(j!)`$, and

```math
E_{\mathrm{mass}}:=\log\frac{M_r}{M_a}-\Bigl[f(m-1)\bigl((a+\varrho)(A-\log g)+C\bigr)+S_{\mathrm{fac}}\Bigr].
```

By the triangle inequality, $`|E_{\mathrm{mass}}|\le(r-a)\cdot 2/2^\varrho`$. Set $`t=b^{-9}`$. Using the [rank and place bounds, parts 5 and 11](grh_has_log_bound_scales.md), the [power-of-two bound, part 1](grh_has_log_bound_filling_data.md), the [level bound, part 5](grh_has_log_bound_index_types.md), and the [arithmetic rules, parts 2, 5–7 and 9](grh_has_log_bound_rules.md), the sum $`(r-a)\cdot 2/2^\varrho+2f/N`$ has upper exponent at most $`\max(5\xi+5-10\beta,\,11\xi+q+2-101\beta)+1<-9\beta-2`$, whereas $`t/(1+t)`$ has lower exponent $`-9\beta-1`$ by the [sum, reciprocal and quotient rules, parts 3 and 5–10](grh_has_log_bound_rules.md). By [weak comparison](grh_le_of_has_log_bound.md) and $`t/(1+t)\le\log(1+t)`$ (for $`t\ge0`$),

```math
|E_{\mathrm{mass}}|+\frac{2f}{N}\le(r-a)\frac{2}{2^\varrho}+\frac{2f}{N}\le\frac{t}{1+t}\le\log(1+t).
```

**Condition 10 (codimension factor).** By [weak comparison](grh_le_of_has_log_bound.md) of the upper exponent $`19\beta`$ of $`b^{19}`$ with the lower exponent $`20\beta`$ of $`g`$, we have $`b^{19}\le g`$, i.e. $`\log g\ge 19\beta`$. Since $`\tau=b^{af/4}`$, the codimension factor is $`\eta=(b/g)^{af}\cdot 2\tau^2=2(b^{3/2}/g)^{af}`$, so

```math
\log\eta=\log 2+af\Bigl(\frac32\beta-\log g\Bigr)\le\log 2-\frac{35}{2}af\beta<0
```

(as $`a\ge1`$, $`f\ge1`$, and $`\beta>1>\log 2`$), giving $`\eta\le 1`$.

**Energy and band auxiliary comparisons.** Define

```math
E_1:=\bigl|f(m-1)(\varrho A+C)-mW\bigr|+\log 2+\log(1+t)+m\Bigl(mW+\frac{fr}{x}\Bigr)+fa\sqrt{\beta},
```

```math
E_2:=f\left[(m-1)\Bigl(\varrho\log\frac{2}{\delta g}-\log\sqrt{\delta}\Bigr)-n^7\bigl((m-1)A-\log(gN)\bigr)\right].
```

We bound $`E_1\le af\beta/4`$ and $`E_2\le af\beta`$ using the [weight bound, part 1](grh_has_log_bound_weights.md), the [different and level bounds, parts 2 and 4](grh_has_log_bound_index_types.md), the [plane bound, part 1](grh_has_log_bound_good_idempotent.md), the [rank and scale bounds, parts 1, 4, 5, 7, 11 and 15](grh_has_log_bound_scales.md), and the [arithmetic rules, parts 2–11 and 16–21](grh_has_log_bound_rules.md). Each of $`w(v)`$, $`g\delta/(2\pi)`$, $`\sqrt{\delta}/(2\pi)`$, $`2/(\delta g)`$, $`\sqrt{\delta}`$, $`g`$, $`2`$, and $`1+t`$ has upper and negative-lower exponents bounded above by $`99\beta`$, so the logarithm rule (part 18) gives each of their logarithms upper exponent at most $`\ell+100`$. Together with upper exponent $`\xi/2+\ell+32`$ for $`\log N`$, part 21 gives $`\log(gN)`$ upper exponent at most $`\xi/2+\ell+33`$.
- In $`E_1`$: by the finite-sum rule (part 20), $`W`$ has upper exponent $`11\xi+q+\ell+100`$; hence $`|f(m-1)(\varrho A+C)-mW|`$ has upper exponent at most $`12\xi+q+\ell+107`$, $`m(mW+fr/x)`$ has upper exponent at most $`\max(12\xi+q+\ell+104,\,15.5\xi+q+5)+1=15.5\xi+q+6`$, and $`fa\sqrt{\beta}`$ has upper exponent $`16\xi+q+\ell/2+3`$. Summing the five terms gives $`E_1`$ upper exponent at most $`16\xi+q+\ell/2+10`$. Meanwhile $`af\beta/4`$ has lower exponent $`16\xi+\ell-6`$. Since $`q=\ell/5+c_P`$ and $`10^{12}c_P\le\ell`$, we have $`\ell/2-q-16=\tfrac{3}{10}\ell-c_P-16>0`$, so [weak comparison](grh_le_of_has_log_bound.md) gives $`E_1\le af\beta/4`$.
- In $`E_2`$: $`n=\varrho+1`$ has upper exponent $`\xi/2+3`$, so $`n^7`$ has upper exponent $`3.5\xi+21`$. The factor $`(m-1)A-\log(gN)`$ has upper exponent at most $`\xi/2+\ell+104`$, and $`(m-1)(\varrho\log(2/(\delta g))-\log\sqrt{\delta})`$ has upper exponent at most $`\xi+\ell+106`$. Combining and multiplying by $`f`$ gives $`E_2`$ upper exponent at most $`15\xi+q+\ell+126`$, strictly below the lower exponent $`16\xi+\ell-2`$ of $`af\beta`$ (as $`q\le\ell\le\xi/100`$). [Weak comparison](grh_le_of_has_log_bound.md) gives $`E_2\le af\beta`$.

**Conditions 8 and 9 (scaled energy inequalities).** Using the positivity of the [masses](grh_mass_pos.md), [Bessel degree](grh_bessel_degree_pos.md), $`J`$, $`Q`$, $`U`$, and $`|\overline H|`$, substitute $`|\mathcal C_S|=|\overline H|\,JM_a`$ and $`|\overline B|=|\overline H|\,U`$ into $`d_{\mathrm{main}}=(|\mathcal C_S|\,Q)^2/((\deg S)M_r)`$ and $`d_1=|\overline B|\,|\mathcal C_S|\,Q`$ to get

```math
R:=\frac{d_{\mathrm{main}}}{d_1}=\frac{JM_a Q}{U\,(\deg S)\,M_r}.
```

Since $`\tau^{44}=b^{11af}`$ and $`\tau^{18}\eta=2b^{6af}/g^{af}`$, conditions 8 and 9 are equivalent to

```math
11af\beta\le\log R\le af\log g-6af\beta-\log 2.
```

Observe the identity $`(m-1)(a+\varrho)-\varrho(2a+2\varrho+1)=(2\varrho+1)(a+\varrho)-\varrho(2a+2\varrho+1)=a`$, and $`f\log((a-1)!)+S_{\mathrm{fac}}=f\sum_{l=a-1}^{r-1}\log(l!)`$. Substituting $`\log(M_r/M_a)`$ via $`E_{\mathrm{mass}}`$ and $`\log U=f\varrho(2a+2\varrho+1)\log g`$ into $`\log R=\log J+\log Q-\log U-\log\deg S-\log(M_r/M_a)`$ gives

```math
\log R=\log J+\bigl(\log Q+f\log((a-1)!)\bigr)-\Bigl(\log\deg S+f\sum_{l=a-1}^{r-1}\log(l!)\Bigr)-f(m-1)\bigl((a+\varrho)A+C\bigr)+af\log g-E_{\mathrm{mass}}.
```

Write $`\log J=fa\lambda_N+\Delta_J`$ with $`-2f/N\le\Delta_J\le fa\sqrt{\beta}`$, and expand $`fa\lambda_N=amW+af(m-1)A-\tfrac{15}{2}af\beta`$. The term $`af(m-1)A`$ cancels, leaving

```math
\log R-\Bigl(af\log g-\frac{15}{2}af\beta\Bigr)=\Delta_J-E_{\mathrm{mass}}+\bigl(\log Q+f\log((a-1)!)\bigr)+\Bigl[amW-\Bigl(\log\deg S+f\sum_{l=a-1}^{r-1}\log(l!)\Bigr)\Bigr]-f(m-1)(\varrho A+C).
```

- *Lower bound (condition 8).* Use $`\Delta_J-E_{\mathrm{mass}}\ge-2f/N-|E_{\mathrm{mass}}|\ge-\log(1+t)`$, $`\log Q+f\log((a-1)!)\ge0`$, and the degree upper bound together with $`r=a+m-1`$, which gives $`amW-mr(W+f/x)=mW-m(mW+fr/x)`$. Thus

  $`\displaystyle \log R\ge af\log g-\frac{15}{2}af\beta-E_1\ge\Bigl(19-\frac{15}{2}-\frac14\Bigr)af\beta=\frac{45}{4}af\beta\ge 11af\beta.`$

- *Upper bound (condition 9).* Use $`\Delta_J-E_{\mathrm{mass}}\le fa\sqrt{\beta}+|E_{\mathrm{mass}}|\le fa\sqrt{\beta}+\log(1+t)`$, the coordinate estimate $`\log Q+f\log((a-1)!)\le\tfrac54 af\beta`$, and the degree lower bound, which gives $`amW-(\log\deg S+f\sum_{l=a-1}^{r-1}\log(l!))\le mW`$. Thus

  $`\displaystyle \log R\le af\log g-\frac{15}{2}af\beta+\frac54 af\beta+(E_1-\log 2)\le af\log g-\Bigl(\frac{25}{4}-\frac14\Bigr)af\beta-\log 2=af\log g-6af\beta-\log 2.`$

This establishes conditions 8 and 9.

**Condition 13 (packet bound).** By [positivity of the frame scale product](grh_frame_scale_prod_pos.md) and the other factors, substituting $`d_{\mathrm{main}}=(|\mathcal C_S|\,Q)^2/((\deg S)M_r)`$, $`|\mathcal C_S|=|\overline H|\,JM_a`$, $`|\overline B|=|\overline H|\,U`$, and $`a_*=|\overline B|\,U\,|\mathcal C_S|\,c_*`$ shows that the ratio of $`a_*`$ to the right side of condition 13 without $`(1+b^{-9})`$ is

```math
R_{\mathrm{pkt}}:=\frac{U^2\,(M_r/M_a)\,c_*\,V_E^n}{J\,c_{G,\mathfrak s}^f\,(d_{\mathrm{unip}}(S)\,\Lambda_S^{\mathrm{fr}})^2}.
```

We have $`d=\sum_{j=0}^{\varrho-1}(j+(a+1)+j)=\varrho(a+\varrho)`$, so $`2d+\varrho=\varrho(2a+2\varrho+1)`$ and $`g^{f(2d+\varrho)}=U`$. Using $`|D_E|^{1/4}=\delta^{f/2}`$ and $`V_E=(2/\delta)^f`$, the definitions of $`d_{\mathrm{unip}}(S)`$, $`c_*`$, and $`c_{G,\mathfrak s}=\frac{u_a}{u_r}\frac{2\pi^a}{(a-1)!}`$ (with $`u_r/u_a=\prod_{j=a}^{r-1}\frac{2\pi^{j+1}}{j!}`$) give

```math
(d_{\mathrm{unip}}(S)\,\Lambda_S^{\mathrm{fr}})^2=\frac{U^2\,\delta^{f\varrho}}{N^{2af}\,V_E^{2d}},\qquad\frac{c_*}{c_{G,\mathfrak s}^f}=\frac{\delta^{f/2}\,V_E^a}{2^f\,N^{af}}\left(\prod_{j=a}^{r-1}\frac{2\pi^{j+1}}{j!}\right)^f.
```

In $`R_{\mathrm{pkt}}`$, $`U^2`$ cancels, the $`N`$-factors give $`N^{af}/J`$, and the $`V_E`$-factors give $`V_E^{a+n+2d}`$ with $`a+n+2d=a+\varrho+1+2\varrho(a+\varrho)=(m-1)(a+\varrho)+1`$. Expanding $`V_E=(2/\delta)^f`$ and collecting powers of $`2^f`$, $`\pi^f`$, and $`\delta^f`$:
- the exponent of $`2^f`$ is $`((m-1)(a+\varrho)+1)-1+(m-1)=(m-1)(a+\varrho+1)=\sum_{j=a}^{r-1}(j+1)`$;
- the exponent of $`\pi^f`$ is $`\sum_{j=a}^{r-1}(j+1)`$;
- the exponent of $`\delta^f`$ is $`-((m-1)(a+\varrho)+1)+\frac12-\varrho=-(m-1)(a+\varrho)-\frac{2\varrho+1}{2}=-(m-1)(a+\varrho+\tfrac12)=-\sum_{j=a}^{r-1}(j+\tfrac12)`$.

Consequently,

```math
R_{\mathrm{pkt}}=\frac{N^{af}}{J}\cdot\frac{M_r}{M_a}\cdot\prod_{j=a}^{r-1}\left(\frac{(2\pi)^{j+1}}{\delta^{j+1/2}\,j!}\right)^f,
```

and therefore

```math
\log R_{\mathrm{pkt}}=(fa\log N-\log J)+E_{\mathrm{mass}}\le\frac{2f}{N}+|E_{\mathrm{mass}}|\le\log(1+b^{-9}).
```

Exponentiating yields $`R_{\mathrm{pkt}}\le 1+b^{-9}`$, which is condition 13.

**Condition 7 (band bound).** Taking logarithms, condition 7 is equivalent to $`B_{\mathrm{log}}\le0`$, where

```math
B_{\mathrm{log}}:=\log\deg S+f\log\Theta_{\mathfrak s}+7af\beta+(a-n^7)\Bigl((2\varrho+1)\sum_{v\in V_E^\infty}\log|\kappa_v|-f\log(gN)\Bigr).
```

By the proof of the [root discriminant bound, part 2](grh_has_log_bound_index_types.md), $`\prod_{v\in V_E^\infty}|\Phi_v(\varpi)|=\delta^f`$, so the [formula](grh_abs_kappa_eq.md) for $`|\kappa_v|`$ gives $`\sum_v\log|\kappa_v|=f\log(g\delta/(2\pi))=fA`$. Since $`2\varrho+1=m-1`$ and $`\Theta_{\mathfrak s}=\frac{u_a}{u_r}\pi^{(m-1)a}=\pi^{(m-1)a}\prod_{j=a}^{r-1}\frac{j!}{2\pi^{j+1}}`$, we have

```math
f\log\Theta_{\mathfrak s}=S_{\mathrm{fac}}+f(m-1)a\log\pi-f(m-1)\log 2-f\sum_{j=a}^{r-1}(j+1)\log\pi=S_{\mathrm{fac}}-f(m-1)\bigl(\log 2+(\varrho+1)\log\pi\bigr),
```

using $`\sum_{j=a}^{r-1}(j+1)=(m-1)(a+\varrho+1)`$. By the degree upper bound (and $`\log((a-1)!)\ge0`$) with $`r=a+m-1`$,

```math
\log\deg S+S_{\mathrm{fac}}\le\log\deg S+f\sum_{l=a-1}^{r-1}\log(l!)\le mr\Bigl(W+\frac{f}{x}\Bigr)=amW+m(m-1)W+\frac{mfr}{x}.
```

By the [level window](grh_log_n_mem_window.md), $`f\log(gN)\ge f\log g+f\lambda_N=f\log g+mW+f(m-1)A-\tfrac{15}{2}f\beta`$, so multiplying by $`a`$ gives

```math
fa\bigl((m-1)A-\log(gN)\bigr)\le -af\log g-amW+\frac{15}{2}af\beta.
```

Substituting these bounds into $`B_{\mathrm{log}}`$ cancels $`amW`$:

```math
B_{\mathrm{log}}\le m(m-1)W+\frac{mfr}{x}-f(m-1)\bigl(\log 2+(\varrho+1)\log\pi\bigr)+\frac{29}{2}af\beta-af\log g-fn^7\bigl((m-1)A-\log(gN)\bigr).
```

Now write $`m(m-1)W+\frac{mfr}{x}=m(mW+fr/x)-mW\le E_1-f(m-1)(\varrho A+C)`$ (dropping the positive terms $`\log 2`$, $`\log(1+t)`$, and $`fa\sqrt{\beta}`$ from $`E_1`$). Direct expansion of $`A=\log(g\delta/(2\pi))`$ and $`C=\log(\sqrt{\delta}/(2\pi))`$ gives the identity

```math
-\bigl(\varrho A+C+\log 2+(\varrho+1)\log\pi\bigr)=\varrho\log\frac{2}{\delta g}-\log\sqrt{\delta}.
```

Combining this with the $`-fn^7((m-1)A-\log(gN))`$ term produces $`E_2`$, so

```math
B_{\mathrm{log}}\le E_1+E_2+\frac{29}{2}af\beta-af\log g\le\Bigl(\frac14+1+\frac{29}{2}-19\Bigr)af\beta=-\frac{13}{4}af\beta\le 0,
```

which establishes condition 7 and completes the verification of admissibility for $`S`$.

**Conclusion at stage zero.** Let $`\phi^\natural`$ be the image of $`\phi`$ under the [central action](../definitions/grh_central_rep.md) $`\rho^{\mathrm{cen}}`$ of the [unitary lattice scale](../definitions/grh_lattice_scale.md) $`u_0`$. By the definition of the [Bessel coordinates of a centrally translated column](../definitions/grh_column_coords.md), the coordinate vector $`\mathrm{coord}_D(\phi)`$ is the coordinate vector of $`\phi^\natural`$ for this fit. Thus the zero-stage defining equation identifies $`F_0`$ with the Poincaré series for this coordinate vector over $`B_{\mathcal Y_0}(E)`$, the function in the conclusion of [the genericity theorem for filling Poincaré series](grh_gap_is_generic_poincare.md) applied to this fit and $`\phi^\natural`$. Its scalar hypothesis holds because $`\jmath`$, $`g`$, and $`\varpi`$ are nonzero in $`E`$, so cancellation gives

```math
\jmath\,c(\mathcal Y_0)=-(g\varpi)^{-1},
```

the negative inverse of the product of the prime product and the generator of $`S`$. The Poincaré-series theorem therefore gives genericity at stage zero.

### Inductive step $`k\to k+1`$

Now suppose $`k+1\le L`$. Then $`k\le L`$, so the induction hypothesis gives genericity of $`F_k`$ for $`\mathcal Y_k`$. The source and target gradings are at the same level $`N`$, and their string lengths are $`L-k`$ and $`L-(k+1)=(L-k)-1`$. Their constants are equal by the displayed formula for $`c(\mathcal Y_k)`$. The successor equation in the definition of the unfolded functions gives $`F_{k+1}`$ as the [unfolded Bessel-period function](../definitions/grh_unfold_step.md) from $`\mathcal Y_k`$ to $`\mathcal Y_{k+1}`$, with input $`F_k`$, source point $`(\xi_k,y_k)`$, the [adelic datum](../definitions/grh_datum_y.md) $`\varphi^Y_{\vartheta,k}`$, and character family obtained by applying the [rank twist](../definitions/grh_rank_twist.md) to the chain character $`\mu_{k+1}^0\vartheta^{k+1}`$. The induction hypothesis and equality of grading constants are the two premises of [the genericity theorem for one unfolding step](grh_gap_is_generic_unfold_step.md) for these data. It follows that $`F_{k+1}`$ is generic for $`\mathcal Y_{k+1}`$. This includes the endpoint $`k+1=L`$, where the target string has length zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/UnfoldingStages.lean#L29-L32)

```lean
lemma isGeneric_unfoldStage : ∀ k l,
  (D.gradingY k l).IsGeneric (unfoldStage ϑ φ ξ y k l.step (D.gradingY k))
  | 0, _ => D.filling_fits.isGeneric_poincare _ (by simp [gradingY, filling, gProd, field])
  | _ + 1, _ => isGeneric_unfoldStep (isGeneric_unfoldStage ..) rfl
```
