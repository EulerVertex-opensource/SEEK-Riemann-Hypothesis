---
type: lemma
title: "Integral comparison forms seeing the twist through one number"
status: draft
source:
  kind: note
depends_on: [grh_coset_kernel_sum_eq_f_natural, grh_eq_zero_of_integral_f_natural_table_theta, grh_inner_adjoint_comparison_form, grh_table_theta_adjoint_eq_zero, grh_comparison_form_mem_integral_forms, grh_norm_sq_at_comparison_form_le, grh_finrank_rows_eq_finrank_good_forms, grh_finrank_rows_ne_zero, grh_has_gap_param_w, grh_has_gap_signs_y_param_w, grh_mod_kernel_bilin_apply, grh_is_open_level_of, grh_exists_is_compact_finite_part, lib_finite_class_number_definite_groups, grh_ideal_untwisted_modulus_eq_span, grh_inner_form_rep, grh_rank_bounds_card_big_index]
uses_definitions: [grh_parameters_2, grh_data_2, grh_lift_index, grh_data_twist, grh_good_forms, grh_space_w, grh_good_lift, grh_aux_pair, grh_form_v, grh_is_tested, grh_data_e0, grh_integral_forms, grh_weyl_gauge, grh_weyl_index, grh_weyl_gram, grh_weyl_norm_sq, grh_norm_sq_at, grh_hook_number, grh_data_b0, grh_l_value_prod, grh_data_pair, grh_tables, grh_member_index, grh_small_classes, grh_f_natural, grh_table_theta, grh_coset_kernel_sum, grh_big_char, grh_line_multiplier, grh_splitting_v, grh_stack_over_gen_scalar, grh_congruence_group, grh_loss, grh_g_prod, grh_line_scale, grh_glue_lattice, grh_weil_scalar, grh_comparison_form, grh_space_quot_measure, grh_mod_kernel, grh_letter_poly, grh_untwisted_modulus, grh_data_rows, grh_row_dim, grh_signs_w, grh_signs_y, grh_param_w, grh_hc_param_has_gap, grh_g, grh_line_pair, grh_big_index, grh_data_h, grh_level_form, grh_formalization_conventions, grh_aux_lift, grh_data_t, grh_is_level_2, grh_level_of_2, grh_level_places, grh_principal_forms, grh_reduce_at, grh_std_space_2, grh_fin_place_q, grh_padic_place, grh_carrier_index]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_comparison_forms"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "200-227"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data over $`P`$, and let $`j\in\mathbb N`$ satisfy $`1\le j\le m_D`$. Write $`\mathcal I`$ for the member index set of $`D`$ at $`j`$, pairing a residue-ring matrix with a line choice, and $`\mathcal C=\mathcal C^\circ`$, the double cosets of the definite unitary group of $`V^\circ`$ at principal level $`\varpi^2`$, with $`\varpi=\overline{\pi_G}`$. The index set of $`V^\circ`$ consists of the row indices $`I_{Y_0}`$ and $`\max\{t_{\mathrm{aux},D}-9m_D-1-r_D,0\}`$ further indices, using natural-number subtraction truncated at zero. For $`c\in\mathcal C`$, write $`c^\circ`$ for the fixed representative of $`c`$. Let $`k^-`$ be the column weight of the untwisted auxiliary pair. The table space $`\mathcal T=\mathrm{Tables}(j)`$ consists of families $`\zeta=(\zeta_{i,c})_{(i,c)\in\mathcal I\times\mathcal C}`$ of complex Weyl coordinate vectors of weight $`k^-`$ on $`V^\circ`$, with the $`\ell^2`$ sum of the Weyl Gram inner products.

Let $`\mathcal H=\mathcal F_D^{\mathrm{good}}(W^{(D)}(j))`$ be the space of good forms on $`U(W_j)`$, the image of $`e_0={e^{\mathrm{good}}}_0`$ acting on the principal-level forms with the prescribed archimedean parameter. For a twist $`\vartheta\in \mathrm{Twist}`$, let $`O_\vartheta=O_D(\vartheta_{\mathrm{tame}},j)`$, where $`\vartheta_{\mathrm{tame}}`$ is the underlying tame character of $`\vartheta`$, let $`\mathcal V_\vartheta=\mathcal F_V(O_\vartheta)`$ be its space of algebraic level forms, and put $`u_\vartheta=\theta_D^{*,\mathrm{good}}(\vartheta_{\mathrm{tame}},j)\colon\mathcal H\to\mathcal V_\vartheta`$. Write $`1`$ for the trivial twist and $`\Gamma_\vartheta=\Gamma_D^{\mathrm{Hecke}}(j,\vartheta)\in\mathbb C`$ for the product of the line-pair Hecke values at stage $`j`$ and twist $`\vartheta`$. All adjoints and orthogonal complements use the specified inner products on these spaces.

There exist a family $`(\gamma_\vartheta)_{\vartheta\in \mathrm{Twist}}`$ of complex numbers, a complex-linear map $`A\colon\mathcal T\to\mathcal H`$, and a family of complex-linear maps $`\Xi_\vartheta\colon\mathcal T\to\mathcal V_\vartheta`$ satisfying the following conditions.

1. For every twist $`\vartheta`$, the scalar $`\gamma_\vartheta`$ is nonzero and

   $`\displaystyle \left|\frac{\gamma_\vartheta}{\gamma_1}\right|^2=\frac{\Gamma_\vartheta}{\Gamma_1}.`$

   Here the squared modulus on the left is viewed in $`\mathbb C`$. Complex division uses the convention $`z/0=0`$. The proof establishes $`\Gamma_1\ne0`$.
2. For every twist $`\vartheta`$, $`u_\vartheta^*\circ\Xi_\vartheta=\gamma_\vartheta A`$. The map $`A`$ is surjective.
3. For every twist $`\vartheta`$ and every $`y\in\mathcal H`$, the form $`\Xi_\vartheta(A^*y)`$ is tested. Explicitly, for every finite place $`w`$ of $`E_D`$ with $`\bar w\ne w`$ outside the level places of $`O_\vartheta`$ and their conjugates, it is orthogonal to

   $`\displaystyle \mathrm{im}\bigl(\widetilde{\rho}_{O_\vartheta}(e_0)\bigr) \cap\ker H_{\vartheta,w} \cap(\mathrm{im}u_\vartheta)^\perp,`$

   where $`\widetilde{\rho}_{O_\vartheta}`$ is the complex group-algebra extension of the chosen-place representation on $`\mathcal V_\vartheta`$, $`H_{\vartheta,w}`$ is the Hecke polynomial operator for $`O_\vartheta`$ and $`w`$, evaluated at the Hecke test value $`X_{O_\vartheta}(w)`$.
4. For every twist $`\vartheta`$, every $`\zeta\in\mathcal T`$, every prime $`\ell\in\mathbb N`$, and every $`\ell`$-adic place $`\phi`$ given by a ring homomorphism $`\iota_\phi\colon\mathbb C\to\mathbb C_\ell`$, suppose $`\gcd(\ell,\mathrm{level\,norm}(\vartheta))=1`$ and

   $`\displaystyle \mathrm{weyl\,gauge}_{\iota_\phi\circ\mathrm{conj}}(k^-,0;c^\circ,\overline{\zeta_{i,c}})\le 1 \qquad\text{for all }(i,c)\in\mathcal I\times\mathcal C.`$

   Then $`\Xi_\vartheta(\zeta)\in\mathcal A_{\kappa,e}^{\mathrm{int}}(\phi)`$, where $`\kappa`$ and $`e`$ are the weight and determinant exponent of the level forms in $`\mathcal V_\vartheta`$. Here $`\mathrm{level\,norm}(\vartheta)`$ is the product of the norms of the places in the twist set $`Q_\vartheta`$, and the bar on a vector denotes coordinatewise complex conjugation. Membership in the integral module means that every value of the form has Weyl gauge at most $`1`$ for its own weight and adelic argument, using $`\iota_\phi`$.
5. For every $`\zeta\in\mathcal T`$ and every field automorphism $`\sigma\colon\mathbb C\xrightarrow{\sim}\mathbb C`$,

   $`\displaystyle H^\circ(j)\,\lVert\Xi_1(\zeta)\rVert_\sigma^{2} \le \exp(2(r_D\,{B^{(D)}}_0))\sum_{(i,c)\in\mathcal I\times\mathcal C}\bigl(\lVert\cdot\rVert_{G_{\mathrm{Weyl}}}^{2}\bigr)(\sigma\circ\zeta_{i,c}).`$

The hook number is that of $`k^-`$ in the rank of $`V^\circ`$ at every infinite place. The quantity $`\lVert f\rVert_\sigma^{2}`$ is the class sum of the squared Weyl Gram norms of the values of $`f`$ after applying $`\sigma`$ coordinatewise, with each class weighted by the reciprocal of its stabilizer order.

## Proof

Fix the data and stage of the statement. Write $`W_j=W^{(D)}(j)`$ and $`G_j=U(W_j)(\mathbb A)`$ in the chosen adelic frame with stage signs $`\varepsilon_j`$. Since $`1\le j\le m_D`$, [Lemmas A.457](grh_finrank_rows_eq_finrank_good_forms.md) and [A.692](grh_finrank_rows_ne_zero.md) give

```math
0\ne\dim_{\mathbb C}\mathcal R_D=\dim_{\mathbb C}\mathcal H
```

in natural-valued dimension, where $`\dim_{\mathbb C}\mathcal R_D`$ is the row dimension of $`D`$ ([Definition A.442](../definitions/grh_row_dim.md)). This dimension is zero in infinite dimension, so $`\mathcal H`$ is finite-dimensional and nonzero.

For each twist, the auxiliary forms are on the standard pointed Hermitian space $`I_n`$ over $`E_D`$ with its CM type ([Definitions A.121](../definitions/grh_std_space_2.md) and [A.443](../definitions/grh_aux_pair.md)). The Gram matrix and adelic point are both identities, so all signs are $`+1`$. Let $`G_f=U(I_n)(\mathbb A_{E_D,f})`$ and let $`\Gamma_f`$ be the image of $`U(I_n)(E_D)`$ in $`G_f`$. The level-places datum of $`O_\vartheta`$ is $`\mathsf P_D(\vartheta_{\mathrm{tame}})`$ ([Definition A.116](../definitions/grh_level_places.md) and the definition “Level places attached to admissible data and a tame character”). Its family $`w`$ on $`I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ sends a chosen pair $`(i,v)`$ to $`v`$ and a twist index $`v\in Q_\vartheta`$ to $`v`$. Both index sets are finite. The datum includes the witness in the definition “Injectivity and conjugate disjointness of a family of finite places”, so $`w(a)=w(b)`$ implies $`a=b`$, and $`\overline{w(a)}\ne w(b)`$ for every $`a,b\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$, including $`a=b`$.

Let $`H\le\prod_{a\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}}\mathrm{GL}_n(k_{w(a)})`$ be the auxiliary residue subgroup, where $`k_v`$ is the residue field of the completion at $`v`$ (see the definition “Residue field at a finite place of a number field”). Write $`u`$ for the row embedding of $`O_\vartheta`$. At a chosen index the component fixes each basis vector indexed by the image of $`u`$. At a twist index it preserves their complementary coordinate span (see the definition “Auxiliary level subgroup at chosen and twist places”). For $`h\in H`$ and $`a\in I_{\mathrm{tw}}`$, let $`B_a(h)`$ be the induced automorphism on the quotient by this span, represented by the submatrix with rows and columns selected by $`u`$. The auxiliary level character from twist-place block determinants is

```math
\bar\chi_{O_\vartheta}(h)
=\prod_{a\in I_{\mathrm{tw}}}\psi_{w(a)}\bigl(\det B_a(h)\bigr)^{-1},
```

where $`\psi`$ is the tame residue-character family of $`O_\vartheta`$ ([Definition A.411](../definitions/grh_form_v.md) and the definition “Auxiliary level character from twist-place block determinants”). Each determinant is nonzero. The quotient actions preserve identity and composition, and the determinants and their inverse character values multiply. Thus $`\bar\chi_{O_\vartheta}(1_H)=1`$ and $`\bar\chi_{O_\vartheta}(hh')=\bar\chi_{O_\vartheta}(h)\bar\chi_{O_\vartheta}(h')`$. The empty product is $`1`$.

The auxiliary level is $`K=\mathrm{red}_w^{-1}(H)`$ in the standard integral subgroup $`K_f`$ ([Definitions A.143](../definitions/grh_reduce_at.md) and [A.146](../definitions/grh_level_of_2.md), and the definition “Congruence subgroup attached to an auxiliary pair”). Thus $`K\subseteq K_f`$, and [Lemma A.148](grh_is_open_level_of.md) gives that $`K`$ is open in $`G_f`$. These are the level-subgroup conditions of [Definition A.137](../definitions/grh_is_level_2.md). Part 6 of “Cutoffs, finite quotient volume, and adelic level subgroups” gives compactness of $`K`$ and finiteness of $`\Gamma_f\backslash G_f/K`$ and of each $`\Gamma_f\cap xKx^{-1}`$. For class-number and stabilizer finiteness, see also [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19, and §4.1, p. 17].

Choose a representative $`x_c`$ for each of these double cosets. The left rational equivariance and the right level-character law determine a form from its values at the $`x_c`$ ([Definition A.411](../definitions/grh_form_v.md)). Evaluation thus embeds $`\mathcal V_\vartheta`$ into a finite product of its Weyl coefficient spaces. Each coefficient space is finite-dimensional because its coordinates are indexed by families of chosen standard fillings over the finite set of infinite places (see the definition “Families of chosen standard tableaux”). The set $`\mathcal I`$ of member choices, consisting of a matrix modulo the square of the chosen modulus and a line choice, is finite by the definition “Member choices: a matrix modulo the square of the chosen modulus and a line choice”. The set $`\mathcal C`$ is also finite by the definition “Classes of the small definite space at principal level given by the square of the conjugate generator”. The same reasoning gives finite dimension for the table space $`\mathcal T`$ ([Definition A.446](../definitions/grh_tables.md)).

On bounded automorphic forms, the inner product is the Petersson pairing, as in [Lemma A.159](grh_inner_form_rep.md) and the definition “Complex vector space of adelic automorphic forms of type $`e`$”. This inner product restricts to the principal forms ([Definition A.432](../definitions/grh_principal_forms.md)) and then to $`\mathcal H`$. The space $`\mathcal V_\vartheta`$ of [Definition A.411](../definitions/grh_form_v.md) is the level-form space for the above datum, subgroup $`H`$, character $`\bar\chi_{O_\vartheta}`$, and weights $`(\kappa,e)`$ of $`O_\vartheta`$. By the definition “Algebraic forms of weight $`(\kappa,e)`$ with a prescribed level character”, its forms have open right stabilizers, left equivariance under the representation in the definition “Weight representation of the rational unitary group”, and the right transformation law given by $`\bar\chi_{O_\vartheta}`$ composed with reduction. The place-family witness and the character computation above give the hypotheses of the class-sum formula. The specified auxiliary pairing ([Definition A.561](../definitions/grh_aux_lift.md)) is the pairing in the definition “Index-normalized twisted Weyl pairing on level forms” at $`\sigma=\mathrm{id}_{\mathbb C}`$. Applying the lemma “Class-sum formula for the automorphism-twisted pairing of level forms” at this automorphism gives, for $`\varphi,\varphi'\in\mathcal V_\vartheta`$,

```math
\langle\varphi,\varphi'\rangle_{\mathcal V_\vartheta}
=\sum_{c\in\Gamma_f\backslash G_f/K}
\frac{\overline{\varphi(x_c)}^{\mathsf T}G_{\mathrm W}\,\varphi'(x_c)}
{|\Gamma_f\cap x_cKx_c^{-1}|},
```

where $`G_{\mathrm W}`$ is the Weyl Gram matrix for the auxiliary coefficient space. Each stabilizer is finite and contains the identity, so each weight is positive. A nonzero auxiliary form has a nonzero representative value, so its squared norm is positive by the lemma “Positive definiteness of the complex Weyl Gram matrix”. The table pairing is positive definite by the same Gram positivity and the sum in [Definition A.446](../definitions/grh_tables.md). Every complex-linear map between these finite-dimensional inner product spaces admits a complex-linear adjoint. We take the inner product to be conjugate-linear in its first argument.

Let $`M`$ be the product of the chosen prime ideals of $`D`$. The chosen-place family is the same for all $`O_\vartheta`$ ([Definition A.443](../definitions/grh_aux_pair.md)), so their divided splittings use $`\mathcal O_{E_D}/M^2`$ by the definition “Divided splitting of the coordinates of an auxiliary pair”. The ideal of the untwisted modulus of exponent $`2`$ ([Definition A.427](../definitions/grh_untwisted_modulus.md)) is $`M^2=(\varpi^2)`$ by [Lemma A.428](grh_ideal_untwisted_modulus_eq_span.md). The member choices, Lemma 6.22 of the paper, and [Theorem A.452](grh_eq_zero_of_integral_f_natural_table_theta.md) therefore use the same ring $`R_0=\mathcal O_{E_D}/(\varpi^2)`$.

Put $`R=I_{Y_0}`$, $`m=m_D`$ and $`t=t_{\mathrm{aux},D}`$, and let $`k`$ be the column rank. The carrier index type in the definition “Two-block carrier index type” and the big index set of [Definition A.422](../definitions/grh_big_index.md) are

```math
\begin{aligned}
C&=\mathcal I_{\mathrm{car}}=\mathrm{Fin}(2m)\sqcup\mathrm{Fin}(m),\\
B_j&=\mathcal I''(j)
=\bigl(R\sqcup(\mathrm{Fin}(j)\sqcup
\mathrm{Fin}(2m+(m\mathbin{\dot-}j)))\bigr)\sqcup\mathrm{Fin}(6m+1).
\end{aligned}
```

Here $`\dot-`$ denotes natural-number subtraction, and $`e(x)=\mathrm{inl}(\mathrm{inl}(x))`$ is the row embedding $`R\hookrightarrow B_j`$ through the two first-summand inclusions used in the lemma “Pairing of a good form with the descended comparison form”. A member choice is a pair $`i=(i_1,i_2)`$ with $`i_1\in\mathrm{Mat}_{C\times B_j}(R_0)`$ and $`i_2`$ a line choice. [Lemma A.462](grh_rank_bounds_card_big_index.md) gives $`t=5r_D`$.

*Choice of the comparison maps.*
For each twist $`\vartheta`$, let $`g_\vartheta=g_{\mathrm{cmp}}(j,\vartheta)\colon\mathcal T\to\mathcal V_\vartheta`$ be the map in the definition “Comparison map from tables to algebraic forms at auxiliary level”, and put

```math
\Xi_\vartheta:=g_\vartheta,\qquad T_\vartheta:=u_\vartheta^*\circ\Xi_\vartheta.
```

Here $`\mathcal T=T_j`$ and $`\mathcal V_\vartheta=\mathcal F_V(O_{\vartheta,j})`$ with $`O_{\vartheta,j}=O_D(\vartheta_{\mathrm{tame}},j)=O_\vartheta`$, as in the pairing, adjoint-vanishing, integrality, and norm lemmas cited below. These lemmas use the same comparison map, with $`g_1`$ at the trivial twist of the definition “Trivial twist”. The proof uses this map through those lemmas. The pairing lemma takes $`g_\vartheta\colon T_j\to\mathcal F_V(O_{\vartheta,j})`$, and the adjoint-vanishing lemma uses its complex-linear adjoint $`g_\vartheta^*`$. In particular, $`g_\vartheta`$ is complex-linear between the finite-dimensional inner product spaces above. The good lift $`F_\vartheta`$ in the pairing and adjoint-vanishing lemmas is $`u_\vartheta`$ with these inner products. By [Definition A.562](../definitions/grh_good_lift.md),

```math
u_\vartheta=\theta_D^{*,\mathrm{good}}(\vartheta_{\mathrm{tame}},j)
=L^*_{\vartheta_{\mathrm{tame}},j}\circ\iota_j
\colon\mathcal H\to\mathcal V_\vartheta.
```

*The generator residue and the pairing constants.*
Write $`V_\vartheta=V_{\vartheta,j}`$ and $`V_1=V_{1,j}`$ for the divided splittings at $`\vartheta`$ and at $`1`$ in the definition “The divided splitting of the coordinates of the j-th auxiliary pair into the big and the small block”. In the hypothesis of the pairing lemma, $`V_\vartheta`$ supplies the stack $`\widehat{i_1}^{\,\vartheta}`$ over its generator scalar. On the right-hand side, $`V_1`$ supplies $`|\Gamma_{V_1}|`$, the loss exponent $`\ell(V_1)`$, and the Weil scalars $`\beta_{L_{1,i}}`$ of the chosen glued lattices at $`1`$.

*(a) The stack.*
For a divided splitting $`V`$ of $`O`$ with blocks $`N,m`$, generator residue $`\bar\varpi\in R_0=\mathcal O_E/M^2`$, and divided index set $`a`$, the definition “A matrix stacked over the generator scalar matrix” gives, for $`s\in\mathrm{Mat}_{a\times N}(R_0)`$,

```math
\widehat s=\begin{pmatrix}s\\ \bar\varpi\,1_N\end{pmatrix}
\in\mathrm{Mat}_{(a\sqcup N)\times N}(R_0).
```

Thus $`\widehat s_{\mathrm{inl}(x),y}=s_{x,y}`$, and $`\widehat s_{\mathrm{inr}(x'),y}`$ is $`\bar\varpi`$ for $`x'=y`$ and $`0`$ otherwise. The pairing lemma takes $`s=i_1`$, $`a=C`$, and $`N=B_j`$. The entries are determined by $`i_1`$ and the generator residue for all choices of the bijection $`\varepsilon`$ and of the fixed and divided embeddings $`f_V,d_V`$. By the associated generator clause in the definition of a divided splitting, the residue $`\bar\varpi_\vartheta`$ of $`V_\vartheta`$ is the image of the chosen idelic generator $`\varpi_{O_\vartheta}`$ of $`\mathfrak m_{O_\vartheta}(1,\mathrm{false})`$ under reduction modulo $`\mathfrak m_{O_\vartheta}(2,\mathrm{false})`$. It depends only on $`O_\vartheta`$. Thus

```math
\widehat{i_1}^{\,\vartheta}
=\begin{pmatrix}i_1\\ \bar\varpi_\vartheta\,1_{B_j}\end{pmatrix}
\in\mathrm{Mat}_{(C\sqcup B_j)\times B_j}(R_0).
```

By the modulus identity above, this $`R_0`$ is the ring $`\mathcal O_{E_D}/(\varpi^2)`$ of the matching lemma.

*(b) The constants.*
The right-hand side of the pairing lemma uses the splitting at $`1`$ for every $`\vartheta`$, so these constants are independent of $`\vartheta`$. The congruence group $`\Gamma_{V_1}`$ of the divided splitting at the trivial twist is the stabilizer of $`\bar\varpi_1 1_r`$ in the finite group $`\mathrm{GL}_r(R_0)`$, where $`r=r_D`$ (see the definition “Congruence group of a divided splitting”). It is finite and contains the identity. The Weil scalars are nonzero, as recalled below. Both facts hold for any choices used to define $`V_1`$.

*Kernel identity.*
The exact tame-support condition in [Definition A.308](../definitions/grh_data_twist.md) makes every twist an ordinary twist in the sense of Definition 6.3 of the paper. Apply Lemma 6.22 of the paper with intermediate index set $`A_0=C\sqcup B_j`$. It gives a common $`C_0\in\mathbb C`$ and scalars $`\kappa_\vartheta`$ with $`|\kappa_\vartheta|^2=C_0/\Gamma_\vartheta`$. The matching identity holds for every $`u\in\mathrm{Mat}_{C\times A_0}(R_0)`$ and $`w\in\mathrm{Mat}_{A_0\times B_j}(R_0)`$ with $`uw=M_i=i_1`$. Take $`u=[I_C\;0]`$, so $`u_{x,\mathrm{inl}(x')}=\delta_{x,x'}`$ and $`u_{x,\mathrm{inr}(b)}=0`$, and take $`w=\widehat{i_1}^{\,\vartheta}`$. For $`x\in C`$ and $`y\in B_j`$,

```math
(uw)_{x,y}
=\sum_{x'\in C}\delta_{x,x'}(i_1)_{x',y}
 +\sum_{b\in B_j}0\cdot\widehat{i_1}^{\,\vartheta}_{\mathrm{inr}(b),y}
=(i_1)_{x,y}.
```

The row embedding $`\iota_{\mathrm{first,out}}\circ\iota_{\mathrm{first}}`$ of the matching lemma is the row embedding $`e`$ in the pairing lemma. The product identity holds for any value of $`\bar\varpi_\vartheta`$ and any choices defining $`V_\vartheta`$.

Substituting the carrier character from the matching lemma in $`\mu''_{j,\vartheta}`$ gives

```math
\mu''_{j,\vartheta}
=\mu_{\mathrm{flat}}(\upsilon_{U(1)}^{-h_D}\chi)^j
 \vartheta_{\mathrm{aut}}\upsilon_{U(1)}^{q_j}.
```

Here $`h_D`$ is the weight gap and $`q_j=j+\lfloor(t+k-1)/2\rfloor`$, with $`t=5r_D>0`$ and $`k`$ the column rank ([Definition A.354](../definitions/grh_data_t.md)). Thus $`t+k-1`$ agrees with the truncated subtraction in the definition “The character on the big space for the j-th lift”. The definitions “Lift of a tame character to a norm-one adelic character” and “The indexed norm-one adelic character” identify $`\mu''_{j,\vartheta}`$ with the big character $`\beta_{\vartheta,j}`$. With $`y_{\vartheta,j,i}`$ the line multiplier and $`\mathrm{CKS}_{O_\vartheta}`$ the coset kernel sum, the specialization gives the pairing hypothesis for all $`i`$ and $`g\in G_j`$,

```math
F^\natural(j,i,g)
=\kappa_\vartheta\,\mathrm{CKS}_{O_\vartheta}
 \bigl(\beta_{\vartheta,j},\widehat{i_1}^{\,\vartheta},e,y_{\vartheta,j,i}\bigr)(g).
```

For $`F\in\mathcal H`$ and any small-coordinate family $`\eta`$ on $`\mathcal C`$, put

```math
I_i(F,\eta)
=\int_{G_j}\overline{F(g)F^\natural(j,i,g)}\,
 \bigl(\theta^\circ_\bullet\bigr)(j,\eta,g)\,d\mu_j(g),
```

where $`\mu_j`$ is the specified cutoff-weighted measure ([Definition A.155](../definitions/grh_space_quot_measure.md)) and the Bochner integral is zero for a nonintegrable integrand. [Theorem A.452](grh_eq_zero_of_integral_f_natural_table_theta.md) gives $`F=0`$ if $`I_i(F,\eta)=0`$ for all $`i,\eta`$. If $`\kappa_\vartheta=0`$ for any twist, the kernel identity gives $`F^\natural(j,i,g)=0`$ for all $`i,g`$. Those integrals then vanish for every $`F\in\mathcal H`$, contrary to $`\mathcal H\ne0`$. Hence each $`\kappa_\vartheta\ne0`$. Since division by zero is zero, $`|\kappa_\vartheta|^2=C_0/\Gamma_\vartheta`$ implies $`C_0\ne0`$ and $`\Gamma_\vartheta\ne0`$ for every twist, including $`1`$.

Let $`b`$ be the line scale of $`j`$, and let $`s_i=\beta_{L_{1,i}}`$ be the Weil scalar of the chosen glued lattice at the trivial twist (see the definitions “Line scale: one nonzero constant making all line multipliers integral and small” and “Weil scalar of a divided lattice”). Put $`M_0=|\Gamma_{V_1}|\,g_{\mathrm{lev}}(D)^{\ell(V_1)}\overline b`$, with $`\Gamma_{V_1}`$ the stabilizer above, $`g_{\mathrm{lev}}(D)`$ the two-prime product ([Definition A.358](../definitions/grh_g_prod.md)), and $`\ell(V_1)`$ the loss exponent of $`V_1`$. The kernel identity gives the hypothesis of the lemma “Pairing of a good form with the descended comparison form” with $`\kappa=\kappa_\vartheta`$. With $`\Xi_\vartheta=g_\vartheta`$ and $`F_\vartheta=u_\vartheta`$, the lemma gives, for every $`F\in\mathcal H`$ and $`\zeta\in\mathcal T`$,

```math
\overline{\kappa_\vartheta}\langle F,T_\vartheta\zeta\rangle
=M_0\sum_{i\in\mathcal I}\overline{s_i}\,I_i(F,\zeta_{i,\bullet}).
```

The right-hand side is independent of the twist. Set $`A=T_1`$ and $`\gamma_\vartheta=\overline{\kappa_1/\kappa_\vartheta}`$. Comparing the identities at $`\vartheta`$ and $`1`$ gives $`\langle F,(T_\vartheta-\gamma_\vartheta A)\zeta\rangle=0`$ for every $`F`$. Positive definiteness gives $`T_\vartheta=\gamma_\vartheta A`$. Also $`\gamma_1=1`$, each $`\gamma_\vartheta\ne0`$, and

```math
\left|\frac{\gamma_\vartheta}{\gamma_1}\right|^2
=\frac{|\kappa_1|^2}{|\kappa_\vartheta|^2}
=\frac{C_0/\Gamma_1}{C_0/\Gamma_\vartheta}
=\frac{\Gamma_\vartheta}{\Gamma_1}.
```

For surjectivity, take $`F\in(\mathrm{im}A)^\perp`$ and a table supported on one row $`i`$, with arbitrary row value $`\eta`$. The other rows have zero table theta ([Definition A.451](../definitions/grh_table_theta.md)) because conjugation and the linear map in the definition “Letter substitution map for Weyl coordinates” send zero to zero and the bilinear kernel vanishes at the zero polynomial by [Lemma A.278](grh_mod_kernel_bilin_apply.md). Since $`\langle F,A\zeta\rangle=0`$ by orthogonality, the pairing at $`1`$ reduces to $`M_0\overline{s_i}I_i(F,\eta)=0`$. The finite group $`\Gamma_{V_1}`$ contains the identity, so $`|\Gamma_{V_1}|\ge1`$. Also $`g_{\mathrm{lev}}(D)>0`$ and the line scale $`b`$ is nonzero by definition. In the Weil scalar, the numerator is the value of a circle-valued Hecke character on an idele, and the denominator is a power of the square root of its strictly positive idele module. Hence $`s_i\ne0`$. Thus $`I_i(F,\eta)=0`$. Varying $`i`$ and $`\eta`$ and applying the separation theorem gives $`F=0`$. Since $`\mathcal H`$ is finite-dimensional, this proves that $`A`$ is surjective.

For condition 3, fix $`\vartheta`$, $`y\in\mathcal H`$, an eligible place $`w`$, and $`X`$ in the stated intersection. Put $`\zeta=\Xi_\vartheta^*X`$. The chosen-place representation in the intersection is the action in the definition “Determinant-twisted action of the chosen residue groups on the level space”, extended to the group algebra as in [Definition A.531](../definitions/grh_is_tested.md). With $`\Xi_\vartheta=g_\vartheta`$, the lemma “Vanishing of the table theta functions of the adjoint comparison form” gives $`\bigl(\theta^\circ_\bullet\bigr)(j,\zeta_{i,\bullet},g)=0`$ for every $`i,g`$. Apply the pairing at $`1`$ with $`F=y`$. All its integrals vanish and $`\kappa_1\ne0`$, so $`\langle y,A\zeta\rangle=0`$. By adjointness,

```math
\langle\Xi_\vartheta(A^*y),X\rangle
=\langle A^*y,\Xi_\vartheta^*X\rangle
=\langle y,A\zeta\rangle=0.
```

This holds for every such $`X,w`$, as required for testing.

The lemma “Comparison forms are integral away from the twist conductor” gives condition 4 for each $`\ell,\phi`$ under the stated coprimality and gauge bounds, with the absolute norms of [Definition A.106](../definitions/grh_fin_place_q.md) in the level norm, $`\iota_\phi\circ\mathrm{conj}`$ applied to the conjugated input, and $`\iota_\phi`$ on the output. The lemma “Untwisted comparison forms are short under every automorphism” gives condition 5 for every table and every $`\sigma`$, with the stated hook number, budget, and squared norms.

*Results from the literature on which this result depends:* Finite class numbers and finite stabilizers for definite groups [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19; §4.1, p. 17].

## Formalization

```lean
lemma exists_comparison_forms : ∃ (γ : _ → ℂ) (A : Tables j →ₗ[ℂ] D.goodForms _) (gl : ∀ _, _
    →ₗ[ℂ] _), (∀ ϑ, γ ϑ ≠ 0 ∧ ‖γ ϑ / γ 1‖ ^ 2 = Data.heckeValueProd j ϑ / Data.heckeValueProd j 1) ∧
  (∀ ϑ : D.Twist, (D.goodLift ϑ j).adjoint ∘ₗ gl ϑ = γ ϑ • A) ∧ Function.Surjective A ∧ (∀ (ϑ :
  D.Twist) y, AuxPair.IsTested _ D.e₀ (D.goodLift ϑ j).rangeᗮ (gl ϑ (A.adjoint y))) ∧
  (∀ ϑ ζ l [Fact l.Prime] (φ : PadicPlace l), l.Coprime ϑ.levelNorm → (∀ a, weylGauge (ι :=
  ⟨φ.ιₚ.comp conj⟩) _ 0 a.2.out (star (ζ a)) ≤ 1) → gl ϑ ζ ∈ LevelForm.integralForms φ) ∧ ∀ ζ σ,
  smallHookNumber j * (gl 1 ζ).normSqAt σ ≤ exp (2 * (D.r * D.B₀)) * ∑ a, weylNormSq (σ ∘ ζ a)
```
