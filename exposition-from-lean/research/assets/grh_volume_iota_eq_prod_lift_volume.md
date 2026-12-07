---
type: lemma
title: "Factorization of the row volume into auxiliary lift volumes"
status: draft
source:
  kind: note
depends_on: [grh_exists_common_hecke_rallis, grh_has_rigid_labels_space_w, grh_has_rigid_labels_space_y_zero, grh_finrank_rows_eq_finrank_good_forms, grh_aux_lift_injective_and_has_sum_inner, grh_has_sum_inner_tri_lift, grh_exists_is_triangle, grh_std_level_index_last_res_level_eq, grh_inner_iota_at_level, grh_det_hecke_on_good_eq, grh_gap_inner_weighted_chain_eq, grh_iota_at_level_injective, grh_costs_squares_mul, grh_has_gap_signs_y_param_w, grh_has_gap_param_w, grh_principal_forms_finite_dim, grh_is_cusp_kernel_param_w, grh_is_open_level_of, grh_finite_level_space, grh_gap_finite_form_translation_level_space, grh_card_u1d52a, grh_commute_hecke_algebra_principal_rep, grh_exists_is_compact_finite_part, grh_norm_det_sq_eq_pow_mul_det]
uses_definitions: [grh_costs_squares, grh_data_u1d537, grh_row_dim, grh_lift_volume, grh_m_fold_twist, grh_aux_pair, grh_space_y, grh_hecke_on_good, grh_data_k, grh_data_y, grh_data_u1d52a, grh_good_lift, grh_data_theta, grh_weyl_index, grh_columns_y, grh_parameters_2, grh_data_2, grh_data_x_2, grh_data_rows, grh_g_prod, grh_data_n_2, grh_iota_at_level, grh_last_entry, grh_last_res_level, grh_last_level_char, grh_aux_lift, grh_space_w, grh_is_fit_family, grh_height_le, grh_prime_padic_iso, grh_param_w, grh_tri_base, grh_triangle_order, grh_tri_neg_equiv, grh_level_modulus, grh_gram_factor, grh_grid_char, grh_aux_pair_b, grh_data_h2, grh_level_of_2, grh_data_level_places, grh_form_v, grh_formalization_conventions, grh_grid_index, grh_grid_space, grh_inst_one_twist, grh_param_y, grh_rallis_term, grh_triangle_modulus, grh_vacuum_coeff, grh_weighted_chain]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.volume_iota_eq_prod_liftVolume"
  module: "New.Rows.RowVolume"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/RowVolume.lean"
  lines: "37-58"
  statement_hash: "e3db639880f0"
  proof_hash: "46933e8580cc"
---

## Statement

Let $`P`$ be a parameter datum and let $`D`$ be an admissible datum for $`P`$. Write $`m=m_D`$, $`t=t_{\mathrm{aux},D}`$, and $`x=\exp(\log x^{(D)})`$. Let $`R=\mathcal R_D`$ be the space of good forms on $`Y_0=Y^{(D)}(0)`$, and put $`d=\dim_{\mathbb C}R`$. The good forms on a space are the image of the idempotent $`e_0`$ acting on forms of the prescribed parameter and principal level at the chosen places above $`g_0`$ and $`g_1`$.

Let $`\mathcal T_D=\mathrm{Twist}^{(m)}`$ be the type of bundled $`m`$-fold twists. Such a twist consists of a weight-zero automorphic character of $`U(1)(\mathbb A)`$ over the CM field $`E_D`$, a finite set $`Q`$ of finite places disjoint from its conjugate, and its tame residue characters $`\psi_w`$, trivial off $`Q`$. The product of the residue-field orders at the places in $`Q`$ is coprime to $`g_{\mathrm{lev}}(D)\,N_{\mathrm{lev}}`$. For every natural number $`j`$ with $`1\le j\le m`$ and every $`w\in Q`$, one has $`\psi_w^j\ne 1`$. The trivial twist $`1`$ has $`Q=\varnothing`$.

For $`\vartheta\in\mathcal T_D`$, let $`\Theta_\vartheta`$ be the theta-lift chain $`\iota^{\mathrm{lev}}_\vartheta`$ restricted to $`R`$, with values in the algebraic forms of weight $`(\kappa_Y,e^{\mathrm{det}}_D(m))`$ on $`Y_m`$ with the following level and character. Let $`L_\vartheta`$ be the final residue-level subgroup and $`\chi_\vartheta`$ its last-level character attached to the underlying tame character of $`\vartheta`$. Let $`K_\vartheta`$ be the inverse image of $`L_\vartheta`$ under simultaneous reduction at the chosen and twist places in the standard integral subgroup of the finite adelic unitary group of $`Y_m`$. The target consists of the forms of this weight on which right translation by $`k\in K_\vartheta`$ acts by $`\chi_\vartheta(\mathrm{red}_\vartheta(k))`$, where $`\mathrm{red}_\vartheta\colon K_\vartheta\to L_\vartheta`$ is the restricted reduction map. Set $`\mathfrak z(\vartheta)=\det(\Theta_\vartheta^*\Theta_\vartheta)`$. For $`1\le j\le m`$, let $`L_{\vartheta,j}`$ be the auxiliary adjoint theta lift $`\theta_D^{*}(\vartheta^j,j)`$ at stage $`j`$ for the tame character $`\vartheta^j`$, restricted to the good forms on $`W_j=W^{(D)}(j)`$. Set $`\lambda_j(\vartheta)=\det(L_{\vartheta,j}^*L_{\vartheta,j})`$, which is the lift volume $`\lambda^{\mathrm{lift}}_D(\vartheta,j)`$ on good forms. Both Gram determinants are viewed in $`\mathbb C`$.

There exists a single function $`c\colon\mathcal T_D\to\mathbb C`$ such that for every family $`\theta\colon\mathcal I_{\mathrm{padic}}\to\mathcal T_D`$ satisfying $`\mathrm{is\,fit\,family}`$, the family $`\iota\mapsto (|c(\theta(\iota))/c(1)|^2)^{-1}`$, with the squared absolute value viewed in $`\mathbb C`$, has height at most $`2m^2t x^{999}`$ in the sense of the predicate $`\mathrm{height\,bound}`$. For this same $`c`$, every $`\vartheta\in\mathcal T_D`$ satisfies

```math
\mathfrak z(\vartheta)\ne 0,\qquad
\mathfrak z(\vartheta)=|c(\vartheta)|^d\prod_{j=1}^{m}\lambda_j(\vartheta).
```

The product is over natural indices and includes both endpoints. Division by zero and inversion of zero give zero, and a zeroth power is $`1`$. The set $`\mathcal I_{\mathrm{padic}}`$ consists of pairs $`\iota=(\ell,\sigma_\ell)`$ with $`\ell`$ prime and $`\sigma_\ell\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$ a field isomorphism. For a complex family $`y`$ on this set, the predicate $`\mathrm{height\,bound}`$ with bound $`b`$ means that there exist $`H\in\mathbb C\setminus\{0\}`$, $`\alpha\in\mathbb R`$, and $`e\colon\mathbb N\to\mathbb R`$ such that $`|\sigma(H)|\le \exp(\alpha)`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$, and $`\|\sigma_\ell(Hy(\iota))\|\le \exp(e(\ell))`$ for every $`\iota=(\ell,\sigma_\ell)`$. They also satisfy

```math
\alpha+\sum_{\substack{\ell<M\\ \ell\text{ prime}}}e(\ell)\le b
```

for every sufficiently large natural number $`M`$, where the sum is over natural primes strictly below $`M`$.

## Proof

Let $`B`$ and $`B_j`$ be the principal-level form spaces on $`Y_0`$ and $`W_j`$, respectively, and let $`G_j\subseteq B_j`$ be the good subspace. Thus $`R\subseteq B`$ is the good subspace on $`Y_0`$. The source spaces carry the Petersson inner product, conjugate-linear in the first argument. Use the $`\mathrm{false}`$ triangle. At offset zero and node $`(0,0)`$, its space is $`Y_0`$, its parameter is the doubled row parameter, and the invariance condition is the chosen principal level. Its base is therefore $`B`$ (see [The fixed-level subspace at the base of the triangle](../definitions/grh_tri_base.md)).

In the [Existence of a triangle of theta lifts and descents](grh_exists_is_triangle.md), write $`F_{i,n}`$ for the ambient form spaces, $`j_i:B\to F_{i,0}`$ for the isometric transports, $`A_{i,n}`$ for the arrows, and $`D_{i,n}`$ for the descents. For a fixed twist, suppress $`\vartheta`$ from these maps and from the weights

```math
w_n=\bigl|\mathrm{GL}_{I_{\mathrm{false}}(0,n)}
 (\mathcal O_{E_D}/\mathfrak m^{\triangle}_{\mathrm{false},\vartheta})\bigr|.
```

Each weight is positive because the finite general linear group contains the identity. Define

```math
P_{i,0}=\mathrm{id}_{F_{i,0}},\qquad
P_{i,n+1}=w_n A_{i,n}P_{i,n},\qquad
U_\vartheta=P_{0,m}j_0.
```

Thus $`U_\vartheta`$ is the weighted chain with each arrow multiplied by the order at its source (see [Weighted Composition Along a Row](../definitions/grh_weighted_chain.md)).

For $`1\le j\le m`$, choose the scalar $`A_j^{\mathrm{aux}}\ne0`$ from [Injectivity and a uniform Rallis inner product formula for the auxiliary theta lifts](grh_aux_lift_injective_and_has_sum_inner.md). For $`0\le i<m`$, choose the scalar $`C_i`$ from [Petersson inner-product formula and level detection for the first triangle lift](grh_has_sum_inner_tri_lift.md). Both choices are independent of the twist. Write $`\mathfrak M`$ for the product of the prime ideals at the chosen places and $`\mathfrak q_\vartheta=\prod_{w\in Q_\vartheta}\mathfrak p_w`$ for the product at the twist places. Put $`\Gamma_\vartheta=\mathrm{GramFactor}(O_D(\vartheta,1))`$, using the underlying tame character. This is also the Gram factor of $`O_D(\vartheta^j,j)`$ because the power preserves $`Q_\vartheta`$, and the ranks, coordinate inclusion, auxiliary level group, residue sizes, and ring $`\mathcal O_{E_D}/(\mathfrak M\mathfrak q_\vartheta)`$ are the same at each stage ([Definition A.443](../definitions/grh_aux_pair.md) and [Gram factor of an auxiliary pair](../definitions/grh_gram_factor.md)).

Put $`r=r_D`$ and $`j=i+1`$. The first-arrow formula for the $`\mathrm{false}`$ triangle uses the true branch of the grid character (see [Grid character for a Boolean twist choice](../definitions/grh_grid_char.md)). Its value is

```math
\mu_j^0\vartheta_{\mathrm{aut}}^j\upsilon_{U(1)}^{\lfloor(r+t)/2\rfloor}.
```

The auxiliary pair for $`\vartheta^j`$ has character field $`\mu_j^0\vartheta_{\mathrm{aut}}^j`$ and target rank $`r+t`$ by [Definition A.443](../definitions/grh_aux_pair.md). Its rank twist multiplies that field by $`\upsilon_{U(1)}^{\lfloor(r+t)/2\rfloor}`$ and gives the same character (see [Rank twist of the character of an auxiliary pair](../definitions/grh_aux_pair_b.md)). The two sums use the same supported coset representatives because the modulus places and their conjugates agree. Their common denominator counts $`(r+t)\times r`$ matrices over the same residue ring. The vacuum coefficient at exponent $`r+t`$ is the coefficient in the normalized Rallis term (see [Vacuum coefficient at a finite adelic unitary element](../definitions/grh_vacuum_coeff.md) and [Definition A.496](../definitions/grh_rallis_term.md)). The weight gaps on $`Y_0`$ and $`W_j`$ now allow [Lemma A.433](grh_exists_common_hecke_rallis.md) to be applied on $`B\times B`$ and $`B_j\times B_j`$ with multipliers $`C_i`$ and $`A_j^{\mathrm{aux}}\Gamma_\vartheta`$.

Let $`p_{\vartheta,i}`$ be the resulting common Hecke element and $`H_{\vartheta,i}`$ and $`H'_{\vartheta,i}`$ its restrictions to $`R`$ and $`G_j`$. The Hecke action commutes with the group-algebra action of $`e_0`$, so it preserves both images (see [Hecke operators away from the chosen places commute with the principal-level representation](grh_commute_hecke_algebra_principal_rep.md)). Set $`S_i=C_iH_{\vartheta,i}`$ for $`i<m`$ and $`S_i=0`$ otherwise. By linearity in the second variable,

```math
w_0\langle A_{i,0}j_iu,A_{i,0}j_iv\rangle
 =\langle u,S_iv\rangle\qquad(u\in B,\ v\in R),
```

and

```math
\langle L_{\vartheta,j}u,L_{\vartheta,j}v\rangle
 =A_j^{\mathrm{aux}}\Gamma_\vartheta\langle u,H'_{\vartheta,i}v\rangle
 \qquad(u,v\in G_j).
```

The gaps give cusp kernels of order $`r^8`$ by [Lemma A.402](grh_is_cusp_kernel_param_w.md), and the principal levels are open by [Lemma A.148](grh_is_open_level_of.md). Fixed-level finiteness then applies to $`B`$ and $`B_j`$, and hence to $`R`$ and $`G_j`$ (see [finite-dimensionality of fixed-level forms of cusp-kernel type](grh_finite_level_space.md)).

For the row target, $`Y_m`$ has all-positive signs and the identity frame by [Definition A.429](../definitions/grh_space_y.md). The auxiliary target is standard definite by [Definition A.561](../definitions/grh_aux_lift.md). Both levels are open by [Lemma A.148](grh_is_open_level_of.md) applied to the respective residue subgroups. For either target, let $`G_f`$ be the finite adelic group, $`\Gamma_f`$ the rational image, and $`K`$ the open level. Definite finite adelic cocompactness gives a compact set meeting every left $`\Gamma_f`$-orbit (see [Cocompactness of the finite adelic image for a definite unitary space](grh_exists_is_compact_finite_part.md)). Its image in the discrete quotient $`G_f/K`$ is finite, so there are finitely many double cosets. Evaluation on their representatives is injective by rational equivariance and the right-translation character, and every value lies in a finite-dimensional Weyl coordinate space. This proves finiteness of the two target spaces (see [Finite-dimensionality of algebraic modular forms of fixed level and character](grh_gap_finite_form_translation_level_space.md) and [Definitions A.561](../definitions/grh_aux_lift.md) and [A.441](../definitions/grh_data_u1d537.md)).

[Lemma A.457](grh_finrank_rows_eq_finrank_good_forms.md) gives $`\dim_{\mathbb C}G_j=d`$. The rigid-label results, [Lemmas A.455](grh_has_rigid_labels_space_w.md) and [A.456](grh_has_rigid_labels_space_y_zero.md), together with the gaps, give $`\det H'_{\vartheta,i}=\det H_{\vartheta,i}=:h_{\vartheta,i}`$ by Proposition 4.16 of the paper (see also [Equality of Hecke determinants on good forms under label rigidity](grh_det_hecke_on_good_eq.md)). If $`\langle Fu,Fv\rangle=b\langle u,Sv\rangle`$ on the domain of $`F`$, then $`F^*F=bS`$. Its determinant is nonnegative real and equals the squared norm determinant of $`F`$, using the inherited inner product on the range (see [Squared volume factor of a linear map with proportional Gram form](grh_norm_det_sq_eq_pow_mul_det.md)). Thus

```math
\lambda_{i+1}(\vartheta)=|A_{i+1}^{\mathrm{aux}}\Gamma_\vartheta|^d\,|h_{\vartheta,i}|.
```

To compute the Gram form of the weighted chain, use the laws of the triangle of theta lifts and descents. For a function $`f`$ on the twists, let $`M(q,f)`$ mean $`\mathrm{costs\,squares}_D(q,f)`$ ([Definition A.502](../definitions/grh_costs_squares.md)). Write $`\beta_{i,k}`$ and $`\eta_{i,k}`$ for the square-law functions of costs $`1`$ and $`0`$, respectively. For $`i+n<m`$ set $`b_{i,n}=\prod_{k<n}\beta_{i,k}`$ and $`e_{i,n}=\prod_{k<n}\eta_{i,k}`$. Multiplicativity gives $`M(n,b_{i,n}e_{i,n})`$. Using total inversion, the following identities hold pointwise for $`u\in B`$ and $`z\in F_{i,n+1}`$.

```math
P_{i+1,n}D_{i,0}A_{i,0}
 =\frac{w_{n+1}}{w_1w_0}\overline{b_{i,n}^{-1}}\,D_{i,n}P_{i,n+1},
```

```math
\langle z,A_{i,n}P_{i,n}j_iu\rangle
 =e_{i,n}\langle D_{i,n}z,P_{i+1,n}j_{i+1}u\rangle.
```

At $`n=0`$, the first identity follows from $`P_{i,1}=w_0A_{i,0}`$ and the second is length-one adjunction. For the first induction step, compose on the left with $`w_nA_{i+1,n}`$, use the square law

```math
w_nA_{i+1,n}D_{i,n}
 =\overline{\beta_{i,n}^{-1}}\,w_{n+2}D_{i,n+1}A_{i,n+1},
```

and absorb $`w_{n+1}A_{i,n+1}`$ into $`P_{i,n+2}`$. For the second step, given $`z\in F_{i,n+2}`$, take $`x_z\in F_{i,n+1}`$ from the square law. Moving $`A_{i,n+1}`$ to the first slot replaces $`z`$ with $`x_z`$. Apply the second identity at $`x_z`$ and use

```math
\langle D_{i,n}x_z,v\rangle
 =\eta_{i,n}\langle D_{i,n+1}z,A_{i+1,n}v\rangle
```

with $`v=P_{i+1,n}j_{i+1}u`$. The factor $`w_n`$ from $`P_{i,n+1}`$ combines with $`A_{i+1,n}`$ to form $`P_{i+1,n+1}`$.

The length-one law gives $`v_i(u)\in B`$ with $`j_{i+1}v_i(u)=D_{i,0}A_{i,0}j_i u`$, and $`v_i(u)=0`$ implies $`u=0`$. The maps $`P_{i,n}j_i`$ are injective for $`i+n\le m`$ by induction on $`n`$. At $`n=0`$ this is the injectivity of $`j_i`$. If $`P_{i,n+1}j_i u=0`$, the first identity gives $`P_{i+1,n}j_{i+1}v_i(u)=0`$. Induction gives $`v_i(u)=0`$, hence $`u=0`$.

For the Gram induction, let $`\kappa_m=1`$ and $`T_m=\mathrm{id}_R`$. For $`i+n+1=m`$, set $`\kappa_i=b_{i,n}e_{i,n}\kappa_{i+1}`$ and $`T_i=S_iT_{i+1}`$. The constant function $`1`$ has cost $`0`$, and multiplicativity and $`n+n^2\le(n+1)^2`$ give $`M((m-i)^2,\kappa_i)`$. For $`u\in B`$ and $`v\in R`$ we claim

```math
\langle P_{i,m-i}j_iu,P_{i,m-i}j_iv\rangle
 =\kappa_i\,\frac{w_0w_1^{m-i}}{w_{m-i}}\langle u,T_iv\rangle.
```

For length zero, $`j_m`$ is an isometry and the weight ratio is $`1`$. For the step, if $`b_{i,n}(\vartheta)=0`$, the first identity and injectivity force $`v_i(u)=0`$, hence $`u=0`$ and both sides vanish. Otherwise the first identity gives

```math
D_{i,n}P_{i,n+1}j_i u
 =\frac{w_0w_1\overline{b_{i,n}}}{w_{n+1}}\,
 P_{i+1,n}j_{i+1}v_i(u).
```

Use $`P_{i,n+1}=w_n A_{i,n}P_{i,n}`$ in the second slot, apply the second identity with $`z=P_{i,n+1}j_i u`$, and use the Gram identity for row $`i+1`$. Conjugation in the first slot gives

```math
\langle P_{i,n+1}j_iu,P_{i,n+1}j_iv\rangle
 =b_{i,n}e_{i,n}\kappa_{i+1}\frac{w_0^2w_1^{n+1}}{w_{n+1}}\,
 \langle v_i(u),T_{i+1}v\rangle.
```

By length-one adjunction and the first-arrow formula, the last pairing equals $`w_0^{-1}\langle u,S_iT_{i+1}v\rangle`$. This proves the induction. The descent and Gram inductions specialize [Gram form of the weighted chains of a triangle](grh_gap_inner_weighted_chain_eq.md). In particular, with $`\kappa=\kappa_0`$ and $`T_\vartheta=T_0`$, we obtain $`M(m^2,\kappa)`$ and

```math
\det T_\vartheta=\prod_{i=0}^{m-1}C_i^d h_{\vartheta,i},\qquad
\langle U_\vartheta u,U_\vartheta v\rangle
 =\kappa(\vartheta)\frac{w_0w_1^m}{w_m}\langle u,T_\vartheta v\rangle
 \qquad(u,v\in R).
```

Put $`q_\vartheta=|\mathcal O_{E_D}/\mathfrak q_\vartheta|`$. The exponent-zero level modulus has ideal $`\mathfrak q_\vartheta`$ by [Definition A.229](../definitions/grh_level_modulus.md). Distinct places in $`Q_\vartheta`$ give distinct maximal ideals, so the Chinese remainder theorem gives $`q_\vartheta=\prod_{w\in Q_\vartheta}|k_w|>0`$. For the trivial twist the product of twist-place ideals is empty, so the residue ring has one element and $`q_1=1`$ (see [Trivial twist](../definitions/grh_inst_one_twist.md)). For $`J_\vartheta=[K_0:K_\vartheta]`$, the [final congruence-level index in terms of triangle orders](grh_std_level_index_last_res_level_eq.md) gives constants $`\gamma\in\mathbb C`$ and $`a\in\mathbb Z`$, independent of $`\vartheta`$, such that

```math
J_\vartheta=\gamma q_\vartheta^a\Gamma_\vartheta^m\frac{w_m}{w_0w_1^m}.
```

In the final pairing formula, the weighted map is $`U_\vartheta`$. At zero offset, the $`\mathrm{false}`$ row has spaces $`Y^{(D)}(n)`$ with their doubled parameters, the grid indices are $`I_{Y,D}(n)`$, and the modulus is $`\mathfrak M\mathfrak q_\vartheta`$ ([Definitions A.490](../definitions/grh_param_y.md) and [A.313](../definitions/grh_data_y.md), and [Hermitian space with an adelic frame at a grid node](../definitions/grh_grid_space.md), [Index set of a grid node](../definitions/grh_grid_index.md), and [Triangle modulus](../definitions/grh_triangle_modulus.md)). Thus the weights and arrows in both composites agree stage by stage. Write $`W=|I^{\mathrm{Weyl}}_{I_{Y,D}(m),\kappa_Y}|`$ for the cardinality of the Weyl index set. The [inner product of the algebraic images of the weighted theta-lift chain](grh_inner_iota_at_level.md) is the weighted-chain pairing multiplied by $`J_\vartheta W`$. Substituting the two formulas gives

```math
\langle\Theta_\vartheta u,\Theta_\vartheta v\rangle
 =\kappa(\vartheta)\gamma W q_\vartheta^a\Gamma_\vartheta^m
 \langle u,T_\vartheta v\rangle\qquad(u,v\in R).
```

Taking the Gram determinant yields

```math
\mathfrak z(\vartheta)
 =|\kappa(\vartheta)\gamma W q_\vartheta^a|^d
 |\Gamma_\vartheta|^{md}\prod_{i=0}^{m-1}|C_i|^d|h_{\vartheta,i}|.
```

Define

```math
b(\vartheta)=\gamma W q_\vartheta^a\prod_{i=0}^{m-1}
 \frac{C_i}{A_{i+1}^{\mathrm{aux}}},\qquad
c(\vartheta)=\kappa(\vartheta)b(\vartheta).
```

Multiplying the auxiliary determinants and reindexing by $`j=i+1`$ gives

```math
\prod_{j=1}^m\lambda_j(\vartheta)
 =|\Gamma_\vartheta|^{md}\prod_{i=0}^{m-1}|A_{i+1}^{\mathrm{aux}}|^d|h_{\vartheta,i}|.
```

Since every $`A_{i+1}^{\mathrm{aux}}\ne0`$, multiplication by $`|c(\vartheta)|^d`$ gives $`\mathfrak z(\vartheta)`$. This includes $`d=0`$ by the empty determinant and zeroth-power conventions. By [injectivity of the theta-lift chain at principal level](grh_iota_at_level_injective.md), $`\iota_\vartheta^{\mathrm{lev}}`$ is injective and so is its restriction $`\Theta_\vartheta`$. Since $`\langle u,\Theta_\vartheta^*\Theta_\vartheta u\rangle=\|\Theta_\vartheta u\|^2`$, the finite-dimensional Gram operator has zero kernel and $`\mathfrak z(\vartheta)\ne0`$.

Finally, if $`b(1)=0`$, total division and inversion give zero for every normalized inverse squared norm of $`b`$. Otherwise $`q_1=1`$ and $`q_\vartheta>0`$ give

```math
\bigl(|b(\vartheta)/b(1)|^2\bigr)^{-1}=q_\vartheta^{-2a}.
```

For a fit family $`\theta`$, the coprimality condition of [Definition A.563](../definitions/grh_is_fit_family.md) makes $`q_{\theta(\iota)}^{-2a}`$ an $`\ell`$-adic unit at each $`\iota=(\ell,\sigma_\ell)`$. The isomorphism $`\sigma_\ell`$ fixes this rational number, so its normalized spectral norm is $`1`$. In either case, $`H=1`$, $`\alpha=0`$, and $`e\equiv0`$ give $`M(0,b)`$ by [Definitions A.475](../definitions/grh_height_le.md) and [A.502](../definitions/grh_costs_squares.md). Multiplicativity with $`M(m^2,\kappa)`$ gives $`M(m^2,c)`$. Unfolding $`M`$ gives height at most $`2m^2t x^{999}`$ for this same $`c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/RowVolume.lean#L37-L58)

```lean
/-- There are c(ϑ) with 0 ≠ 𝔷(ϑ) = |c(ϑ)|^D ∏_{j=1}^m λ_j(ϑ^j), D = `Data.rowDim`, for all ϑ whose
first m powers are twists; under `Data.IsFitFamily`, |c(θ(ι))/c(1)|^{−2} has height at most
2m²t·x^999. Here λ_j(ϑ^j) is `Data.liftVolume` ϑ j.

The rows repay the cost of the idle directions. -/
lemma Data.volume_iota_eq_prod_liftVolume : ∃ c, D.CostsSquares (D.m * D.m) c ∧ ∀ ϑ, D.𝔷 ϑ ≠ 0 ∧
  D.𝔷 ϑ = ‖c ϑ‖ ^ D.rowDim * ∏ j ∈ Icc 1 D.m, D.liftVolume ϑ j := by
  choose! A n H using (@auxLift_injective_and_hasSum_inner _ D ⟨·, ·⟩)
  choose! C _ g using D.hasSum_inner_triLift false
  choose! p e e' using fun (ϑ : D.MFoldTwist) i h ↦
    D.exists_common_hecke_rallis (ϑ.pow _) _ (a' := _ * (D.auxPair ϑ 1).gramFactor)
    (V := D.spaceY 0) (fun _ ↦ (g i h ϑ · _)) (H (i + 1) (by simpa) _).2
  choose _ k _ t K using (exists_isTriangle ..).choose_spec.inner_weightedChain_eq rfl (fun ϑ i ↦
    C i • D.heckeOnGood _ _)
    (fun i h ϑ x ↦ (e ϑ i h x ·.1 |>.trans (inner_smul_right ..).symm)) _ _ (zero_add _)
  refine D.stdLevelIndex_lastResLevel_eq.elim fun γ ⟨l, H⟩ ↦
    ⟨_, k.mul (.of_norm_sq_eq_mul_card_zpow (c := fun ϑ ↦ (∏ i : Fin D.m, C i /
    A i.succ) * Nat.card (WeylIndex (D.Y D.m) D.columnsY) * γ * Nat.card (D.𝔪 ϑ 0).ResRing ^ l) 0 _
    (l * 2) (by simp [mul_pow, zpow_mul]; rfl)) .refl, fun ϑ ↦ ⟨by simp [𝔷, ker_eq_bot,
    normDet_eq_zero_iff_ker_ne_bot], prod_Ico_add' (D.liftVolume ϑ) 0 _ 1 ▸ ?_⟩⟩
  obtain ⟨L, Z⟩ := fun i ↦ congr((‖$(normDet_sq_eq_pow_mul_det (goodLift ..) (D.heckeOnGood _ _)
    fun _ _ ↦ e' ϑ _ (Fin.isLt i) ..)‖ : ℂ)), congr((‖$(normDet_sq_eq_pow_mul_det (D.Θ ϑ) _ fun x
    y ↦ by erw [inner_iotaAtLevel, K, ← mul_assoc]; rfl)‖ : ℂ))
  simp [𝔷, liftVolume, prod_range, D.det_heckeOnGood_eq (hasRigidLabels_spaceW _ ⟨_,
    _⟩) D.hasRigidLabels_spaceY_zero, ← D.finrank_rows_eq_finrank_goodForms ⟨_, _⟩, *] at L Z ⊢
  simp [*, univ.prod_pow, div_pow, prod_eq_zero_iff, div_eq_iff, mul_div,
    div_mul_eq_mul_div, eq_div_iff]; ring
```
