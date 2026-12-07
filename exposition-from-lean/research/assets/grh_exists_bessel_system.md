---
type: lemma
title: "Existence of an archimedean Bessel system for each infinite place"
status: draft
source:
  kind: note
depends_on: [grh_card_x0, grh_nat_le_of_has_log_bound, grh_le_of_has_log_bound, grh_abs_grid_param_le, grh_has_gap_grid_param, grh_diagram_weight_apply, grh_formal_degree_pos, grh_weyl_gram_pos_def, grh_is_idempotent_kernel_psi_in_frame, grh_exists_frame_graded_gram, grh_card_neg_grid_signs, grh_harish_chandra_degree_and_orbital, grh_exists_is_steep, grh_schur_conj_transpose_weyl_gram_schur, grh_schur_mul_left, grh_exists_is_bessel_function, grh_star_highest_vector, grh_ds_coeff_of_mem_max_compact_u, grh_weyl_rep_coeff_eq_prod_weight_minors, grh_is_proper_map_fst_bessel_pair_hom, grh_scalar_of_commute_schur, grh_has_band_limits_of_is_cut_bessel, grh_nat_lt_of_has_log_bound, grh_weyl_gram_mul_schur, grh_integral_comp_frame_equiv, grh_card_row_index, grh_k_le_r, grh_gap_exists_is_two_factor_bessel_pair_hom, grh_gap_laplace_method, grh_gap_exists_cut_is_cut_pair, grh_gap_has_schur_bound_of_convolve_eq, grh_is_hc_param_hc_parameter, grh_lowest_k_type_eq, grh_eq_hc_parameter, grh_has_gap, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_round_up_mem_icc, grh_has_log_bound_good_idempotent, grh_has_log_bound_weights, grh_has_gap_signs_y_param_w, grh_weyl_norm_sq_weyl_eval_perm_array, grh_exists_decr_position_eq, grh_bessel_graph_measure_is_mul_right_invariant, grh_bessel_graph_closed_and_haar, grh_is_std_tableau_set_epsilon]
uses_definitions: [lib_unitary_group_volume, grh_bessel_system, grh_data_b, grh_data_f, grh_filling_is_bessel, grh_param_w, grh_data_kappa, grh_data_shape, grh_data_k, grh_data_a, grh_shape_j1, grh_has_large_gap, grh_to_hc_param, grh_row_index, grh_signs_y, grh_data_h, grh_hc_parameter, grh_weyl_index, grh_frame_2, grh_graded_gram, grh_bessel_index_equiv, grh_highest_vector, grh_weyl_rep, grh_u_of, grh_band_const, grh_weyl_dimension_poly, grh_parameters_2, grh_data_2, grh_bessel_index, grh_is_cut_pair, grh_has_schur_bound, grh_has_band_limits, grh_embed_h, grh_ds_coeff, grh_lowest_k_type, grh_bessel_size, grh_bessel_pair_hom, grh_simple_root_sum, grh_has_peak_at, grh_schur_le, grh_real_place_sizes, grh_data_n1, grh_grid_index, grh_grid_block_equiv, grh_equiv_sum, grh_grid_number, grh_basis_number, grh_grid_param, grh_grid_signs, grh_row_parameter, grh_schur_2, grh_is_std_tableau_set, grh_tableau_poly, grh_row_subst, grh_bessel_graph]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_besselSystem"
  module: "New.Filling.FillingData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FillingData.lean"
  lines: "56-118"
  statement_hash: "88d3d2280b14"
  proof_hash: "a4ccd87d7e97"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`v`$ be any infinite place of the CM field $`E`$ of $`D`$. Let $`b=\exp(\log b)`$ be the [scale](../definitions/grh_data_b.md) of $`D`$ and $`f=|V_E^\infty|`$ the [number of infinite places](../definitions/grh_data_f.md). Let $`\mathfrak s=\mathrm{shape}(D)`$ be the [shape](../definitions/grh_data_shape.md) of $`Y_0`$, whose middle summand $`X_0`$ has basis indexed by $`I_{X_0}`$ and whose number of hyperbolic planes is $`\varrho`$. Write $`R=I_{\mathrm{Bessel}}`$ for the whole [basis index set](../definitions/grh_bessel_index.md) and $`G_1=U(J_{T_1})`$ for the complex unitary group of the [complex Gram matrix](../definitions/grh_shape_j1.md) $`J_{T_1}`$ of the form with these hyperbolic planes, the identity form on $`X_0`$, and value $`-1`$ on the remaining basis vector $`z`$. Use the [sign vector](../definitions/grh_signs_y.md) $`\epsilon=\epsilon_{Y_0}`$ and the fixed [unitary sign frame](../definitions/grh_frame_2.md) $`Q=\mathcal F_{Y_0,D}`$, so that $`Q^*J_{T_1}Q=\mathrm{diag}(\epsilon)`$. Set $`l=l_W(v)\in\mathbb Z^R`$, the [doubled row parameter](../definitions/grh_param_w.md) at $`v`$, and let $`\kappa_v:\mathbb N\to\mathbb N`$ be its [column multiplicities](../definitions/grh_data_kappa.md) for the $`U(X_0)`$-type.

There exists a [Bessel system](../definitions/grh_bessel_system.md) $`B\in\mathcal B(\mathfrak s,b,f)`$ of type $`(l,\kappa_v)`$ in this frame. The system consists of a finite nonempty coordinate set $`I`$, two continuous functions $`W_{\mathrm{full}},W_{\mathrm{cut}}:G_1\to\mathbb C^I`$ with the Euclidean norm, a degree $`d_B>0`$, a unitary representation $`\rho:U(X_0)\to U(\mathbb C^I)`$, and a family $`J_j(p,q)\in\mathbb C`$ for $`j\in\mathbb N`$ and $`p,q\in(\mathbb C^\times)^{\mathbb N}`$. The pair is a [cut pair](../definitions/grh_is_cut_pair.md) at $`(b,f)`$ for $`\rho`$. Every complex matrix commuting with all $`\rho(g)`$ is scalar. For every real $`M\ge b^5`$, the full function satisfies the [Schur bounds](../definitions/grh_has_schur_bound.md) at $`(\rho,M,|I|/d_B)`$, with the last argument viewed in the extended nonnegative reals. Also $`8|R|\le b`$, and $`J`$ satisfies the [band limits](../definitions/grh_has_band_limits.md) at $`(b,W_{\mathrm{cut}},d_B)`$.

The type condition, the [Bessel condition](../definitions/grh_filling_is_bessel.md), requires the following three properties. First,

```math
d_B=\frac{\displaystyle\prod_{i\in R}\prod_{j\in R:\,l_j< l_i}(l_i-l_j)/2}{\displaystyle\prod_{j=0}^{|R|-1}j!}.
```

Second, let $`V`$ be the [Weyl index set](../definitions/grh_weyl_index.md) of standard fillings on the basis of $`X_0`$ with column counts $`\kappa_v`$, using a singleton place set, and let $`S_{\kappa_v}(g)`$ denote the Schur matrix in those coordinates. There are complex matrices $`A`$ of size $`V\times I`$ and $`A'`$ of size $`I\times V`$ such that $`AA'=1`$ and $`A'A=1`$, and for every $`g\in U(X_0)`$ and $`y\in G_1`$,

```math
A W_{\mathrm{full}}(\iota_{\mathfrak s,1}(g)y)
=S_{\kappa_v}(g^{\mathsf T})^{\mathsf T}A W_{\mathrm{full}}(y).
```

Here the [embedding](../definitions/grh_embed_h.md) $`\iota_{\mathfrak s,1}(g)`$ acts as $`g`$ on $`X_0`$ and fixes the other basis vectors. Third, write $`G_\epsilon=U(\mathrm{diag}(\epsilon))`$ and $`\theta:G_1\to G_\epsilon`$ for $`a\mapsto Q^{-1}aQ`$. Let $`\psi_l`$ be the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md), and let $`d_l=(\int_{G_\epsilon}|\psi_l(x)|^2\,dx)^{-1}`$ for the compact-dual Haar normalization. For every $`y\in G_1`$ and $`i\in I`$,

```math
\int_{G_\epsilon}d_l\,\overline{\psi_l(x)}\,W_{\mathrm{full}}\bigl(y\theta^{-1}(x)\bigr)_i\,dx
=W_{\mathrm{full}}(y)_i.
```

## Proof

Fix $`P,D,v`$. Write $`r=|R|`$ for the row rank and $`k=|I_{X_0}|`$ for the [column rank](../definitions/grh_data_k.md) of $`D`$, using [the cardinality of the row index set](grh_card_row_index.md) and [the cardinality of the basis index set at level zero](grh_card_x0.md), and put $`n=\varrho+1`$. Thus $`r=k+2\varrho+1`$. Let $`a`$ be the [parameter](../definitions/grh_data_a.md) $`a`$ of $`D`$, and set $`L=3a`$, $`H_0=r^7`$, and $`B_0=w(0,v)`$, the weight of $`D`$ at stage $`0`$ and place $`v`$. By the [definition of the signs](../definitions/grh_signs_y.md), $`\epsilon=\epsilon_{Y_0}`$ is the zero-offset [grid sign](../definitions/grh_grid_signs.md) $`\epsilon^0_{\mathrm{false},0,0}`$ on $`I_{\mathrm{false}}(0,0)=R`$. The admissibility conditions give $`m=2^{e+1}`$ for some $`e\in\mathbb N`$, so $`m\ge2`$ is even, and the [shape](../definitions/grh_data_shape.md) has $`\varrho=\max(\lfloor m/2\rfloor-1,0)=m/2-1`$. Hence the [negative-sign count](grh_card_neg_grid_signs.md) $`\lfloor m/2\rfloor`$ at the false base node is $`m/2=\varrho+1=\lfloor((2\varrho+1)+1)/2\rfloor`$, as required for the [graded Gram frame](grh_exists_frame_graded_gram.md) with block length $`2\varrho+1`$. In the Bessel basis its Gram matrix at parameter $`1`$ is $`J_{T_1}`$, and the frame is unitary. The matrix $`J_{T_1}`$ is a Hermitian involution, since it interchanges the two vectors of each hyperbolic pair, fixes $`X_0`$ and negates $`z`$.

Put $`X=\log x`$, $`X_1=\log x_1`$, $`T=\log b`$ and $`U=\log T`$, for the stored logarithms of the scales $`x`$, $`x_1`$, $`b`$ of $`D`$. The conditions on $`m`$ and $`s`$ give $`s\ge22`$ and hence $`X\ge22/32`$. The scale inequalities give $`T\ge10^{12}X`$ and $`X\ge100U`$. In particular $`T>\exp(20)`$, $`U>20`$, and $`X>2000`$. To bound the rounding error in $`a`$, write the [conductor parameter](../definitions/grh_data_n1.md) as $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$. The last two factors together have upper exponent $`11X+U/5`$ by the [tower-degree bound, part 10](grh_has_log_bound_scales.md). Write $`c_P`$ for the parameter constant. Since $`N_0\le c_P\le \exp(c_P)`$, the [product rule, part 5](grh_has_log_bound_rules.md) gives $`N_1`$ upper exponent $`c_P+11X+U/5`$. This is less than $`12X< T+X`$ because $`c_P\le U/10^{12}`$, $`U\le X/100`$ and $`T\ge10^{12}X`$. Thus $`N_1\le xb`$ by [comparison of logarithmic bounds](grh_le_of_has_log_bound.md), since $`xb=\exp(T+X)`$ has lower exponent $`T+X`$ by the [exponential rule, part 4](grh_has_log_bound_rules.md). The same lower bound supplies the hypothesis of the [rounding interval](grh_round_up_mem_icc.md) at $`xb`$. As $`a=N_1\lceil xb/N_1\rceil`$, we obtain
```math
\exp(T+X)=xb\le a\le xb+N_1\le 2xb<\exp(T+X+1).
```
These are the exponents in the [rounded-parameter bound, part 18](grh_has_log_bound_scales.md). Combining them with the [rank and place-count bounds, parts 5, 7 and 11](grh_has_log_bound_scales.md), the [bound for the number of hyperbolic planes, part 1](grh_has_log_bound_good_idempotent.md), and the [sum rule, part 6](grh_has_log_bound_rules.md) for $`n=\varrho+1`$ gives the following estimates, with the weight bounds justified below.

```math
\begin{gathered}
\exp(5X)\le r\le \exp(5X+3),\qquad \exp(5X-2)\le k\le r,\qquad \exp(X/2-4)\le\varrho\le \exp(X/2+2),\qquad n\le \exp(X/2+3),\\
\exp(T+X)\le a\le \exp(T+X+1),\qquad \exp(T-X_1)\le B_0\le \exp(T+2),\qquad
1\le f\le \exp(11X+U/5+c_P)\le \exp(12X).
\end{gathered}
```

For the last estimate, $`v`$ witnesses $`f\ge1`$, and the upper exponent of $`f`$ is the one just bounded by $`12X`$. At $`v`$, [parts 1–3 of the weight bounds](grh_has_log_bound_weights.md) give the nominal lower exponent $`T-X_1`$, transfer it to $`w(0,v)`$, and give the initial weight upper exponent $`T+2`$. Thus $`B_0\ge1`$ since $`T\ge10^6X_1>0`$. For $`k\le a`$ the upper and lower exponents are $`5X+3< T+X`$. For $`\lceil20b\rceil\le L`$, the [numeral, product, sum and ceiling rules, parts 2–6 and 15](grh_has_log_bound_rules.md) give upper exponent $`T+21`$ for the ceiling and lower exponent $`T+X`$ for $`3a`$. Since $`21< X`$, both inequalities follow by [natural-number comparison](grh_nat_le_of_has_log_bound.md). The rank, scale, and weight estimates also give

```math
\begin{gathered}
b\ge2000,\qquad 8r\le b,\qquad 10^{12}\le b^3,\qquad
3B_0+a\le b^2,\qquad r+k+L\le b^2,\\
L+r+1+2n^2\le b^2,\qquad (r+1)^4\le b.
\end{gathered}
```

Indeed, $`a,B_0,r,k,n^2\le \exp(3T/2)`$, so the displayed linear combinations are at most $`b^2`$ because $`\exp(T/2)>8`$. The estimate for $`(r+1)^4`$ follows from $`r+1\le \exp(5X+4)`$ and $`20X+16\le T`$. The bounds for $`b`$, $`8r`$, and $`b^3`$ follow directly from $`T\ge10^{12}X`$.

At the base node of the false grid with offset zero, the signs and doubled parameter are $`\epsilon`$ and $`l`$, pointwise on the same index set and under the same numbering. Indeed, no blocks are adjoined, so the [grid index set](../definitions/grh_grid_index.md) $`I_{\mathrm{false}}(0,0)`$ is $`R`$. The [grid block numbering](../definitions/grh_grid_block_equiv.md) applies the [chosen bijection for iterated disjoint unions](../definitions/grh_equiv_sum.md) twice with count zero to the [grid numbering](../definitions/grh_grid_number.md), which on $`R`$ is the [chosen basis numbering](../definitions/grh_basis_number.md) $`\mathrm{num}\colon R\to\mathrm{Fin}(r)`$. It therefore sends $`y\in R`$ to $`\mathrm{inl}(\mathrm{inl}(\mathrm{num}(y)))`$. Since the flag is false and $`0+0`$ is even, the [grid parameter](../definitions/grh_grid_param.md) carries no correction, and the [definition of the doubled row parameter](../definitions/grh_param_w.md) gives

```math
l^{0}_{\mathrm{false},0,0}(v)(y)=2l^{\mathrm{row}}_v(\mathrm{num}(y))=l_W(v,y)=l_y\qquad(y\in R),
```

with $`l^{\mathrm{row}}_v`$ the [row parameter](../definitions/grh_row_parameter.md). The grid sign reads the same label $`\mathrm{inl}(\mathrm{inl}(\mathrm{num}(y)))`$, and it equals $`\epsilon(y)`$ by the definition of the signs recalled above. These identities transfer the absolute bound, the gap and the steep ordering below from the grid node to $`(l,\epsilon)`$. Applying [the absolute bound for the doubled grid parameter](grh_abs_grid_param_le.md) there gives $`|l_i|\le\lceil20b\rceil\le L`$ for all $`i\in R`$. The parameter $`l`$ has gap $`h=2r^8`$, the [gap of the data](../definitions/grh_data_h.md) by the [gap for the initial row signs](grh_has_gap_signs_y_param_w.md), which specializes the [Harish–Chandra gap at a grid node](grh_has_gap_grid_param.md) to the false base node at $`v`$. Since $`500r^3+H_0\le2r^8`$, gap monotonicity shows that $`l`$ [has a large gap](../definitions/grh_has_large_gap.md) relative to $`H_0`$. Thus [positivity of the formal degree](grh_formal_degree_pos.md) gives $`d_l>0`$ and [idempotence of the framed discrete-series kernel](grh_is_idempotent_kernel_psi_in_frame.md) gives a continuous integrable idempotent kernel $`e(a_0)=d_l\psi_l(\theta(a_0))`$ on $`G_1`$, with $`e(a_0^{-1})=\overline{e(a_0)}`$. Also $`10r^5\le H_0`$, so the degree equality in [Harish-Chandra's formal degree formula](grh_harish_chandra_degree_and_orbital.md) shows that $`d_l`$ equals the [Weyl dimension polynomial](../definitions/grh_weyl_dimension_poly.md) of $`l`$, the stated product.

Let $`I=V`$ be the singleton-place Weyl index set for $`\kappa_v`$. It is finite because the single place contributes a finite set of standard fillings. To see that it is nonempty, number the $`k`$ basis indices from $`0`$ to $`k-1`$. The [Weyl evaluation at this permutation array has squared Gram norm one](grh_weyl_norm_sq_weyl_eval_perm_array.md), whereas an empty coordinate set would give norm zero. Use [the Harish-Chandra parameter indexed by a finite set](grh_is_hc_param_hc_parameter.md) with column counts $`\kappa_v`$ and determinant exponent zero to construct a compact doubled parameter $`u=l_{\kappa_v,0}`$ on the basis indices of $`X_0`$. Let $`p(j)=\mathrm{pos}^{\downarrow}_u(j)`$ be the decreasing position of $`u_j`$. These positions form a bijection with $`\{0,\ldots,k-1\}`$ by the decreasing-rank bijection. Since $`k>0`$, the [realization of each decreasing position](grh_exists_decr_position_eq.md) applied to $`u`$ at the singleton place supplies the index $`i_0`$ at position zero. For heights strictly between $`0`$ and $`k`$, the definition of $`\kappa_\tau`$ permits a nonzero multiplicity only at height $`1`$, and $`\kappa_v(1)\le a`$. Consequently [the coordinate formula for the diagram weight](grh_diagram_weight_apply.md), [the lowest](grh_lowest_k_type_eq.md) $`K`$-type of an all-positive parameter, and [the parameter at the decreasing position](grh_eq_hc_parameter.md) give, for the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda(u)`$ of $`u`$,

```math
\Lambda(u)_j=\kappa_v(1)\mathbf 1_{j=i_0},\qquad
u_j=2\kappa_v(1)\mathbf 1_{j=i_0}+k-1-2p(j).
```

It follows that $`|u_j|\le2a+k-1\le L`$. The compact parameter has a large gap relative to $`H_0`$ by [the gap bound for all-positive parameters](grh_has_gap.md), which applies at every real gap threshold for this all-positive sign vector.

Write $`S(g)=S_{\kappa_v}(g)`$ and let $`G`$ be the complex Weyl Gram matrix. By [positive definiteness of the Weyl Gram matrix](grh_weyl_gram_pos_def.md), factor $`G=C^*C`$ with $`C`$ invertible. The equal-rank case of [the Weyl Gram identity for Schur matrices](grh_schur_conj_transpose_weyl_gram_schur.md) gives $`S(g)^*GS(g)=G`$ for unitary $`g`$, since the determinant exponent is zero and $`S(1)=1`$. Thus $`\rho(g)=CS(g)C^{-1}`$ is unitary. The [Schur matrix](../definitions/grh_schur_2.md) is defined through a chosen section that is arbitrary off the image, so continuity of $`g\mapsto S(g)`$ needs an argument. By the [standard tableau spanning result](grh_is_std_tableau_set_epsilon.md), the chosen tableaux for $`(I_{X_0},k,\kappa_v)`$ form a [standard tableau set](../definitions/grh_is_std_tableau_set.md). Hence their minor products $`b_i`$, $`i\in V`$, form a basis of the complex span $`\mathcal V`$ of the minor products ([tableau polynomials](../definitions/grh_tableau_poly.md)) of all fillings of that shape, and the coefficient map $`L_{\mathrm{tab}}\colon\mathbb C^V\to\mathcal V`$, $`c\mapsto\sum_{j\in V}c_jb_j`$, is an isomorphism. For a matrix $`g`$ on the basis of $`X_0`$, use the [row substitution](../definitions/grh_row_subst.md) $`Y_{s,c}\mapsto\sum_{t\in I_{X_0}}g_{st}Y_{t,c}`$. By multilinearity, a height-$`q`$ minor with ordered rows $`s_1,\ldots,s_q`$ becomes

```math
\det\bigl((gY)_{s_a,c}\bigr)_{1\le a\le q,\ 0\le c< q}
=\sum_{t_1,\ldots,t_q\in I_{X_0}}\Bigl(\prod_{a=1}^{q}g_{s_at_a}\Bigr)\det\bigl(Y_{t_a,c}\bigr)_{1\le a\le q,\ 0\le c< q}.
```

The case $`q=0`$ gives the constant $`1`$. Expanding the product over the columns of a filling changes only its row entries and preserves the column heights and multiplicities, so $`b_i(gY)\in\mathcal V`$ for all $`g`$ and $`i`$. Both row sets equal $`I_{X_0}`$, so the Schur determinant exponent is zero, and the section in the definition of the Schur matrix takes $`b_i(gY)`$ to its unique preimage under $`L_{\mathrm{tab}}`$. Thus $`S(g)_{ij}=(L_{\mathrm{tab}}^{-1}b_i(gY))_j`$. In the monomial coordinates of the finite-dimensional space of homogeneous polynomials of degree $`\sum_{q< k}q\,\kappa_v(q)`$ in the variables $`Y_{s,c}`$ with $`s\in I_{X_0}`$ and $`0\le c< k`$, the expansion above has coefficients polynomial in the entries of $`g`$. Each coordinate of $`L_{\mathrm{tab}}^{-1}`$ is a fixed linear functional on $`\mathcal V`$ and extends linearly to this space. So every entry of $`S(g)`$ is a polynomial in the entries of $`g`$, and $`g\mapsto S(g)`$ is continuous. [Multiplicativity of Schur matrices](grh_schur_mul_left.md) and this continuity make $`\rho`$ a continuous representation. Write $`\xi=v^+_{\kappa_v,u}`$, the [highest weight coordinate vector](../definitions/grh_highest_vector.md), the Weyl evaluation vector for the decreasing-position permutation. [Its invariance under complex conjugation](grh_star_highest_vector.md) makes $`\xi`$ real. [The coefficient identity for the Weyl representation](grh_weyl_rep_coeff_eq_prod_weight_minors.md), for this permutation and exponent zero, identifies $`\xi^*GS(g)\xi`$ with the weight-minor function of $`\Lambda(u)`$. Every $`g\in U(X_0)`$ belongs to the maximal compact subgroup for the all-positive form. Therefore [the discrete-series coefficient on the maximal compact subgroup](grh_ds_coeff_of_mem_max_compact_u.md) identifies the weight-minor function with $`\psi_u(g)`$. We have proved the coefficient identity needed for the Bessel-function construction.

```math
\langle C\xi,\rho(g)C\xi\rangle=\xi^*GS(g)\xi=\psi_u(g).
```

Apply [the existence of a common steep ordering](grh_exists_is_steep.md) at the false base node and place $`v`$, with steepness scale $`B_0`$. By the pointwise identities above, its parameter and signs at $`v`$ are $`l`$ and $`\epsilon`$. In the [construction of a two-factor Bessel graph homomorphism from a steep ordering](grh_gap_exists_is_two_factor_bessel_pair_hom.md), identify its compact index set with the basis indices of $`X_0`$ by sending the distinguished singleton to $`i_0`$. The formula for $`\Lambda(u)`$ supplies the required weight condition. The size hypotheses follow from $`B_0\ge1`$, $`3B_0+\kappa_v(1)\le b^2\le2b^2`$, and $`8n\le8r\le b`$. This gives $`x\in G_1`$ with [Bessel size](../definitions/grh_bessel_size.md) $`\lVert x\rVert_{\mathsf S}\le b^{5n}`$ and the two-factor condition for $`l,u`$ and the [Bessel graph homomorphism](../definitions/grh_bessel_pair_hom.md) $`j_x`$. On the Bessel graph, this homomorphism sends $`(g,h)`$ to $`(\theta(x^{-1}gx),h)`$. Its phase is $`\phi(g,h)=\sigma(g)-\overline{\sigma(g)}`$, with $`\sigma=\sigma_{T_1}`$ the [simple-root sum](../definitions/grh_simple_root_sum.md).

Apply the [Laplace method for two-factor homomorphisms](grh_gap_laplace_method.md) to this graph with its graph measure $`\nu`$ and scale $`\beta=b^3`$. For the graph of this shape with its chart measure $`\nu`$, [right invariance](grh_bessel_graph_measure_is_mul_right_invariant.md) and [finiteness on compact sets, part 3](grh_bessel_graph_closed_and_haar.md) supply the two measure hypotheses. For the translation hypothesis, give the graph the subspace topology from $`G_1\times U(X_0)`$, with the matrix topology on both factors, and its Borel $`\sigma`$-algebra. The [Bessel graph](../definitions/grh_bessel_graph.md) is a subgroup of $`G_1\times U(X_0)`$. For each fixed $`t`$ in the graph, left and right multiplication by $`t`$ are continuous on the ambient product, since matrix multiplication is continuous in each factor, and the subgroup property gives $`ts,st`$ in the graph for every $`s`$ in the graph. So the restrictions $`s\mapsto ts`$ and $`s\mapsto st`$ are continuous for the subspace topology, and hence Borel measurable. The first projection of $`j_x`$ is [proper](grh_is_proper_map_fst_bessel_pair_hom.md), and the second is continuous with operator norm one. The two parameters have the required gaps and the common entry bound $`L`$. We have $`10^{12}\le\beta`$ and $`r+k+L\le\beta`$. The remaining numerical hypothesis follows from

```math
10^{30}\bigl((r+k)^2\log\beta\bigr)^3
\le 1728\cdot10^{30}r^6 T^3\le r^7.
```

For the second inequality, $`\log(1728\cdot10^{30})+3U<110+3X/100<5X\le\log r`$. Thus, writing $`j_{x,1}`$ for the first component of $`j_x`$, the real mass of $`\{s:\|j_{x,1}(s)-1\|\le1\}`$ is bounded by $`\beta^{20(r+k)^2}`$ times the absolute value of the integral against $`\nu`$ of the Laplace integrand for $`l,u,j_x,\phi`$.

With this estimate and the coefficient identity for $`C\xi`$, [the existence of a Bessel function with a controlled peak](grh_exists_is_bessel_function.md) gives a Bessel function with a [peak](../definitions/grh_has_peak_at.md) at $`x`$, with bound $`\beta^{8r^2+1+20(r+k)^2}=b^N`$, where $`N=3(8r^2+1+20(r+k)^2)`$. Since $`k\le r`$, we have $`N\le267r^2`$ and hence $`N+99r^2\le r^3`$. For $`3r^3f`$ the [power and product rules, parts 10 and 5](grh_has_log_bound_rules.md) give upper exponent $`3+3(5X+3)+12X=27X+12`$, below the lower exponent $`35X`$ of $`r^7`$ since $`X>2000`$. Hence $`3r^3f\le r^7`$. Together with $`f\ge1`$, $`b\ge2000`$, $`r+L+1\le b^4`$, and the size bound on $`x`$, these are the hypotheses of the [construction of a cut pair from a peaked Bessel function](grh_gap_exists_cut_is_cut_pair.md). It supplies continuous functions $`F,F_c`$ forming a cut pair as full and cut functions and the full-function identity $`F*e=F`$, where $`(F*e)(y)=\int_{G_1}e(a_0^{-1})F(ya_0)\,da_0`$.

The cut-pair conditions give integrability of $`F`$ for the quotient measure and squared quotient $`L^2`$ norm $`|I|`$. Apply the [Schur bound for Bessel functions fixed by convolution with the kernel](grh_gap_has_schur_bound_of_convolve_eq.md) to $`F*e=F`$ and this norm identity. It gives the Schur bounds with constant $`|I|/d_l`$ for each real $`M\ge(r+1)^4(L+r+1+2n^2)`$. The estimates above bound this threshold by $`b^3\le b^5`$. Taking $`M=b^5`$ and the empty derivative word yields the [Schur bound](../definitions/grh_schur_le.md) for $`F`$ itself with constant $`|I|/d_l`$.

For the [size conditions at a real place](../definitions/grh_real_place_sizes.md), use the scale $`b^{6n+2}`$ and the natural number $`s_*=k-(3n+2)`$. The earlier bounds give $`n^7\le \exp(7X/2+21)\le k`$, $`\varrho\ge10^8`$, and $`b^{6n+2}\ge b\ge8r`$. Also

```math
10^9n^3+3n+2\le2\cdot10^9n^3<\exp(5X-2)\le k,
```

where the upper exponent $`\log(2\cdot10^9)+3(X/2+3)`$ is below $`5X-2`$ since $`X>2000`$. Thus the hypotheses of [strict natural-number comparison](grh_nat_lt_of_has_log_bound.md) hold for $`10^9n^3+3n+2`$ and $`k`$. Hence the subtraction in $`s_*`$ is exact, $`k=s_*+3n+2`$, and $`10^9n^3< s_*`$. Since $`b\ge2`$, the pair furnishes the cut Bessel input to [the band limits for a cut Bessel function](grh_has_band_limits_of_is_cut_bessel.md).

To verify its remaining hypothesis, put $`\Theta=\Theta_{\mathfrak s}`$, the [band constant](../definitions/grh_band_const.md). The formulas for $`\Theta`$, for the [volumes](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md) $`\mathrm{vol}U(j)`$, and for the degree, together with $`2\varrho+1=r-k`$, give

```math
d_l\Theta=
\frac{\displaystyle\prod_{i\in R}\prod_{j\in R:\,l_j< l_i}\bigl((l_i-l_j)/2\bigr)\,\pi^{(r-k)k}}
{\displaystyle\left(\prod_{j=0}^{k-1}j!\right)\left(\prod_{j=k}^{r-1}2\pi^{j+1}\right)}.
```

The sum of $`j+1`$ for $`k\le j< r`$ is at least $`(r-k)k`$, and the factorials and powers of two in the denominator are at least one. Each difference factor is at most $`L\le b^2`$, and there are at most $`r^2`$ such factors. Thus $`d_l\Theta\le b^{2r^2}\le b^{4r^2}`$. With degree positivity and the empty-word Schur bound, the band-limit result now supplies the family $`J`$.

If a matrix $`M`$ commutes with every $`\rho(g)`$, then $`C^{-1}MC`$ commutes with every $`S(g)`$. Every square matrix $`g`$ satisfying $`g^*g=1`$ gives an element of $`U(X_0)`$, so [Schur's lemma for tuples of unitary matrices](grh_scalar_of_commute_schur.md) makes $`C^{-1}MC`$ scalar. Conjugation preserves scalars. We can therefore assemble $`B`$ from $`I,(F,F_c),d_l,\rho,J`$, the cut-pair and band-limit properties, the Schur bounds, and $`8r\le b`$.

The equality for its degree was proved above. For Schur equivariance, take $`A=C^*`$ and $`A'=(C^*)^{-1}`$. By [the adjointness of Schur matrices for the Weyl Gram form](grh_weyl_gram_mul_schur.md), $`GS(g)=S(g^{\mathsf T})^{\mathsf T}G`$, whence $`A\rho(g)=S(g^{\mathsf T})^{\mathsf T}A`$. The $`U(X_0)`$ transformation law for the Bessel function $`F`$ gives the required identity after multiplying by $`A`$.

Finally, $`e(a_0^{-1})=\overline{e(a_0)}=d_l\overline{\psi_l(\theta(a_0))}`$. The scalar function $`a_0\mapsto e(a_0^{-1})`$ is integrable by the symmetry and integrability of $`e`$. Since $`F`$ is bounded and measurable, the vector integrand defining $`(F*e)(y)`$ is integrable. Coordinate evaluation commutes with this integral. Changing variables by $`\theta`$, by [the change of variables under the sign-frame isomorphism](grh_integral_comp_frame_equiv.md), sends that coordinate integral to the stated integral on $`G_\epsilon`$. The identity $`F*e=F`$ gives its value $`F(y)_i`$ for every $`y`$ and $`i`$. This verifies the three requirements of the Bessel condition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/FillingData.lean#L56-L118)

```lean
/-- For every infinite place v there is a Bessel system on G₁ with the formal degree and the
reproducing property of the parameter ς(v) (doubled: `Data.paramW` v) and the U(X₀)-type with column
numbers `Data.κ` v, in the sense of `Filling.IsBessel`.

Real-place Bessel integrals: band limits, energy and open-cell bound. -/
lemma Data.exists_besselSystem v : ∃ B : BesselSystem _ D.b D.f,
  IsBessel B (D.paramW v) (D.κ v) := by
  let w (_ : Unit) := D.κ v
  obtain ⟨ck : Fintype.card D.shape.κ = _, _, _ : D.k ≤ D.a, b1 : 1 ≤ D.b, u, h⟩ := D.card_X₀,
    @isHermInvolution_J₁ D.shape, D.nat_le_of_hasLogBound, D.le_of_hasLogBound,
    Exists.intro _ (isHCParam_hcParameter D.shape.κ w 0)
  have hL i : |D.paramW v i| ≤ ↑(3 * D.a) :=
    (D.abs_gridParam_le (z := false) v bot_le bot_le i).trans (mod_cast D.nat_le_of_hasLogBound)
  obtain ⟨hg : HCParam.HasLargeGap _ (D.r ^ 7), i, _⟩ := (D.hasGap_signsY_paramW v).mono
    D.le_of_hasLogBound, h.exists_decrPosition_eq () Fintype.card_pos
  have L j : (toHCParam 1 (u ())).lowestKType j = ite (j = i) (D.κ v 1) 0 ∧ |u () j| ≤
    ↑(3 * D.a) := by have := h.eq_hcParameter () j; rw [h.lowestKType_eq, hcParameter,
    diagramWeight_apply, sum_eq_ite 1, Pi.zero_apply] at * <;> grind [κ, (h ()).1, decrPosition]
  obtain ⟨d1, ⟨p, q⟩, ⟨_, ⟨B, rfl⟩, hG⟩, K, ⟨dq⟩, _, _, x, hR, T⟩ := _root_.formalDegree_pos hg,
    exists_equiv_decrPosition (h ()).1,
    CStarAlgebra.isStrictlyPositive_iff_eq_star_mul_self.1 (weylGram_posDef.isStrictlyPositive
    (n := WeylIndex D.shape.κ w)), isIdempotentKernel_psiInFrame (p := D.unitarySignFrameY.1) hg,
    Orbital.harish_chandra_degree_and_orbital (hg.mono D.le_of_hasLogBound),
    D.shape.besselGraphMeasure_isMulRightInvariant, D.shape.besselGraphMeasure_finiteOnCompacts,
    ((D.exists_isSteep false).choose_spec v).exists_isTwoFactor_besselPairHom (b :=
    D.b) (.swap (.inr ()) i) (by simpa using (L · |>.1)) D.le_of_hasLogBound
    (by grw [show D.κ .. ≤ D.a by grind [κ]]; use D.le_of_hasLogBound) D.le_of_hasLogBound
  let φ := MulSemiringAction.toAlgEquiv ℂ (type_of% B.1) (ConjAct.toConjAct B)
  -- `rep` is Sym^(κ v 1) in an orthonormal basis for the Gram form
  let rep : U (1 : Matrix D.shape.κ _ ℂ) →* unitaryGroup _ ℂ := .mk' (fun h ↦ ⟨φ (schur w fun _ ↦
    h), by simpa [mem_unitaryGroup_iff', φ, hG, star, ← U.inv_val_eq_conjTranspose,
    conjTranspose_nonsing_inv, mul_assoc]
    using congr(B.1ᴴ⁻¹ * $(PolyRep.schur_conjTranspose_weylGram_schur .refl (κ := w) (fun _ ↦ h.1.1)
             fun _ ↦ h) * B⁻¹)⟩) (by simp [schur_mul_left])
  obtain ⟨Y, hS⟩ := exists_isBesselFunction (rep := rep) (by simp [rep, φ]; fun_prop) (v :=
    .toLp ..) (fun k ↦ (dotProduct_comm (_ *ᵥ B.1 *ᵥ highestVector w u) (star (_ *ᵥ _))).trans (by
    simpa [weylRep, hG, q, rep, φ, ↓star_mulVec, ↓star_highestVector, highestVector,
      dotProduct_mulVec, mul_assoc, dsCoeff_of_mem_maxCompactU (h.hasGap () 0) (k := ⟨k, _⟩) k.2,
      _root_.funext (h.lowestKType_eq _)] using! weylRep_coeff_eq_prod_weightMinors (κ := w) (e :=
      0) (fun _ ↦ p) _)) hg D.le_of_hasLogBound (T.laplace_method (β := D.b ^ 3) _ hg (h.hasGap ..)
    D.le_of_hasLogBound hL (L · |>.2) D.le_of_hasLogBound (ck ▸ D.le_of_hasLogBound) (ck ▸
    D.le_of_hasLogBound) (isProperMap_fst_besselPairHom x) (.subtype_mk (by simp; fun_prop) _) fun s
    _ ↦ (CStarRing.norm_of_mem_unitary (U_one_mem_unitaryGroup s.1.2)).trans_le D.le_of_hasLogBound)
  obtain ⟨F, V, fx, t⟩ := (pow_mul D.b .. ▸ hS).exists_cut_isCutPair hg hL D.f hR
    D.le_of_hasLogBound (ck ▸ D.nat_le_of_hasLogBound) D.le_of_hasLogBound D.nat_le_of_hasLogBound
  have s := t.isBesselFunction .full
  have k B := t.lintegral_sq_full_eq ▸ s.hasSchurBound_of_convolve_eq hg hL t.integrable B fx
  use ⟨_, _, _, d1, _, t, fun M H ↦ (scalar_of_commute_schur fun g a ↦ by
    simpa [rep] using! (H (U.of isUnit_one (g ()) (by simp [a]))).map φ.symm).imp (φ.commutes · ▸
    φ.eq_symm_apply.1 ·), (k · ∘ D.le_of_hasLogBound.trans), D.le_of_hasLogBound, _,
    (hasBandLimits_of_isCutBessel ⟨t, rfl, D.le_of_hasLogBound.trans (le_self_pow₀ b1 nofun),
    (Nat.sub_add_cancel (m := _ + 2) (ck.ge.trans' D.nat_le_of_hasLogBound)).symm,
    lt_tsub_iff_right.2 (ck.ge.trans_lt' D.nat_lt_of_hasLogBound),
    ck.ge.trans' D.nat_le_of_hasLogBound, D.nat_le_of_hasLogBound, D.le_of_hasLogBound⟩ d1 ((k _
    le_rfl).elim fun _ j ↦ by simpa [j] using (j.2 []).2.2) ?_).choose_spec⟩, dq, ⟨star B, (star
    B)⁻¹.1, by simp [s.3, rep, φ, w, ← mul_assoc, hG ▸ weylGram_mul_schur _, ← star_mul]⟩,
    fun y i ↦ by simpa [← integral_comp_frameEquiv (p := D.unitarySignFrameY.1), K.3] using!
    (eval_integral_piLp (s.integrable_smul K.2.comp_inv y).eval_piLp i).symm.trans congr($fx y i)
  rify at hL
  simp [-prod_mul_distrib, Shape.bandConst, dq, volU, ↓card_rowIndex, ck]; rw [weylDimensionPoly,
    card_rowIndex]; field_simp
  grw [le_abs_self (∏ _, _), abs_prod, (abs_prod ..).le, (abs_div ..).le, abs_sub, hL, hL, abs_two,
    (D.le_of_hasLogBound : _ / 2 ≤ D.b ^ 3), filter_subset, ← Nat.factorial_le bot_le,
    (D.nat_le_of_hasLogBound : _ * _ ≤ D.r ^ 2), k_le_r]
  simp [field, ↓card_rowIndex]
  grw [(D.le_of_hasLogBound : .pi ≤ D.b)]
  ring_nf
  repeat bound [Real.two_le_pi]
```
