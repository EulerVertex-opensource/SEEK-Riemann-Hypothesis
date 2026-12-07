---
type: lemma
title: "Height bound for the ratios of lift volumes"
status: draft
source:
  kind: note
depends_on: [grh_has_gap_grid_param, grh_finrank_rows_eq_finrank_good_forms, grh_aux_lift_injective, grh_exists_comparison_forms, grh_norm_det_compressed_gram_op_arch_le, grh_norm_det_compressed_gram_op_padic_le, grh_height_le_inv_hecke_value_prod_div, grh_height_le_mul, grh_height_le_pow_2, grh_height_le_mono, grh_round_up_mem_icc, grh_adjoint_comp_eq_conj_smul, grh_det_compressed_gram_op, grh_le_of_has_log_bound, grh_principal_forms_finite_dim, lib_integral_finite_adeles_compact_open, grh_is_open_level_of, grh_exists_is_compact_finite_part, grh_pi_g_bar_ne_zero, lib_ideal_theory_ring_of_integers, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_gap_param_w, grh_has_gap_signs_y_param_w, grh_inner_at_eq_std_class_sum, grh_l_value_prod_int_pos, grh_pi_g_bar_mul_star, grh_twist_one_spec, grh_card_y_le, grh_crude_rows, grh_lifts_aux_lift, grh_one_determinant]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_k, grh_data_b0, grh_dir_cost, grh_row_dim, grh_prime_padic_iso, grh_m_fold_twist, grh_is_fit_family, grh_lift_index, grh_lift_volume, grh_height_le, grh_data_rows, grh_m_fold_twist_pow_twist, grh_data_twist, grh_good_lift, grh_good_forms, grh_aux_lift, grh_aux_pair, grh_form_v, grh_is_tested, grh_denominator_le, grh_data_e0, grh_hook_number, grh_norm_sq_at, grh_data_a, grh_round_up, grh_data_f, grh_budget, grh_data_x_2, grh_hc_param_has_gap, grh_to_hc_param, grh_param_w, grh_signs_w, grh_signs_y, grh_pos_rank, grh_row_parameter, grh_data_w, grh_data_h, grh_data_h2, grh_basis_number, grh_row_index, grh_grid_param, grh_grid_signs, grh_grid_index, grh_grid_block_equiv, grh_equiv_sum, grh_data_phi, grh_compressed_gram_op, grh_formalization_conventions, grh_weyl_index, grh_tables, grh_member_index, grh_small_classes, grh_principal_level, grh_parameters_c, grh_tame_char_pow, grh_small_hook_number]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.heightLe_liftVolume_ratio"
  module: "New.Rows.LiftVolumeHeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LiftVolumeHeight.lean"
  lines: "103-127"
  statement_hash: "ce16252f8563"
  proof_hash: "3b38de888b97"
---

## Statement

Let $`P`$ be a set of parameters and $`D`$ be admissible data over $`P`$. Write $`m=m_D`$, $`r=r_D`$, $`k=\max(r+1-m,0)`$, $`d=\dim_{\mathbb C}\mathcal R_D`$, and $`\log b=\log b_D`$. Put $`B_0=fa(\log b)^3/(mk)`$, where $`f`$ is the number of infinite places of $`E_D`$ and $`a=a^{\mathrm{round}}_D`$, and put $`\mathsf U=\mathrm{cost}_{\mathrm{dir}}`$. The latter is the sum over the infinite places $`v`$ of $`\mathrm{jet\,size}_D(w^{\mathrm{stage}}(0,v))-\mathrm{prime\,sum}_D(w^{\mathrm{nom}}(v),v)`$.

Let $`\theta`$ assign an $`m`$-fold twist of $`D`$ to each pair $`\iota=(\ell,\iota_\ell)`$ consisting of a rational prime $`\ell`$ and a field isomorphism $`\iota_\ell:\mathbb C\to\overline{\mathbb Q}_\ell`$. An $`m`$-fold twist is a weight-zero tame character with a finite set $`Q`$ of places disjoint from its conjugate and with level norm $`\prod_{w\in Q}q_w`$ coprime to $`g_{\mathrm{lev}}(D)\,N_{\mathrm{lev}}`$. Its residue characters are trivial outside $`Q`$, and their $`n`$th powers are nontrivial on $`Q`$ for every natural number $`1\le n\le m`$. The set $`Q`$ may be empty.

Assume $`\mathrm{is\,fit\,family}(\theta)`$. Thus the level norm of $`\theta(\iota)`$ is coprime to $`\ell`$ for every $`\iota`$. For each lift index $`i`$, there is a function $`\beta_i:\mathbb N\to\mathbb R`$ such that $`\sum_{\ell\in T}\beta_i(\ell)\le B_0`$ for every finite set $`T`$ of primes. At each $`\iota`$, this same $`\beta_i(\ell)`$ gives the bound on the projected denominators of the image of the good lift with twist $`\theta(\iota)^i`$ and idempotent $`{e^{\mathrm{good}}}_0`$, and on each trivial-lift span attached to a pair of rank one at $`i`$, with its auxiliary pair and the idempotent $`e_{\mathbf c}`$ indexed by the single polynomial $`X-1`$. In addition, for each lift index $`i`$, ramified pair $`p`$ of $`D`$, and sign $`s\in\mathbb Z^\times`$, the family $`\iota\mapsto (\rho_p(\theta(\iota)^i,s))^{-1}`$ has height at most $`{x_{D,\mathrm{scale}}}^{999}`$. Here $`\rho_p(\vartheta,s)=\frac{|L_{\mathcal M\cup Q_\vartheta}(z_p,(\nu_p\vartheta^s)^{-1})|}{|L_{\mathcal M}(z_p,\nu_p^{-1})|}`$ uses total division (zero quotient for zero denominator) and is viewed in $`\mathbb C`$, where $`\mathcal M`$ is the set of chosen places, $`Q_\vartheta`$ is the set of twist places of $`\vartheta`$, $`\nu_p`$ is the character of $`p`$, and $`z_p`$ is the natural-number index of $`p`$. In the character product, $`\vartheta`$ denotes the underlying character of the twist. The partial Hecke $`L`$-function $`L_S(z,\chi)`$ is the base-change $`L`$-function of $`\chi`$ evaluated at $`z`$ with the Euler factors at $`S`$ and its conjugates omitted.

For every natural number $`j`$ with $`1\le j\le m`$, let $`F_\vartheta=\theta_D^{*,\mathrm{good}}(\vartheta,j)`$ and $`\delta_\vartheta=\det(F_\vartheta^*F_\vartheta)`$ for an ordinary twist $`\vartheta`$, using the complex inner products on the good forms on $`W_j`$ and on the target forms. For an $`m`$-fold twist $`\xi`$, the lift volume is $`\lambda_j(\xi)=\delta_{\xi^j}`$. Then the family

```math
y_\iota=\frac{\lambda_j(1)}{\lambda_j(\theta(\iota))}=\frac{\lambda^{\mathrm{lift}}_D(1,j)}{\lambda^{\mathrm{lift}}_D(\theta(\iota),j)}
```

has height at most $`dk((\log b)B_0-\mathsf U)`$. Here $`1`$ denotes the trivial twist and complex division is total, with $`z/0=0`$. A family $`y`$ has height at most $`c`$ if there exist $`H\in\mathbb C\setminus\{0\}`$, $`\alpha\in\mathbb R`$, and $`e:\mathbb N\to\mathbb R`$ such that $`|\sigma(H)|\le\exp(\alpha)`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$, $`|\iota_\ell(Hy_\iota)|_\ell\le\exp(e(\ell))`$ for every $`\iota`$, and $`\alpha+\sum_{\ell<M,\ \ell\,\mathrm{prime}}e(\ell)\le c`$ for all sufficiently large natural numbers $`M`$.

## Proof

Fix $`j\in J_{\mathrm{lift}}`$ and take $`\beta=\beta_j`$ from the fit condition. Write $`U`$ for the space of good forms on $`W_j`$ and $`T=\mathrm{Tables}_D(j)`$. By the results on [the weight gap for the initial row signs](grh_has_gap_signs_y_param_w.md) and [the weight gap for the lift-space signs](grh_has_gap_param_w.md), the doubled row parameter has gap $`h=2r^8`$ at every infinite place for the signs of $`Y_0`$ and of $`W_j`$. By [finite-dimensionality of principal forms under the weight gap](grh_principal_forms_finite_dim.md), the principal-form spaces on both framed spaces are finite-dimensional. Their subspaces $`\mathcal R_D`$ and $`U`$ are therefore finite-dimensional, so the equality of natural-valued dimensions in [Lemma A.457](grh_finrank_rows_eq_finrank_good_forms.md) gives $`\dim_{\mathbb C}U=d`$.

For each standard definite group used below, write $`G_f`$ for its finite adelic group and $`\Gamma_f`$ for the image of its rational points. Apply Borel's class-number theorem [Borel, *Some finiteness properties of adele groups over number fields*, §1.2 and Theorem 5.1] to the unitary group over the maximal real subfield of $`E_D`$. Inverting the finitely many double cosets in Borel's convention and taking finite components gives

```math
G_f=\bigcup_{i=1}^{n}\Gamma_f g_i K_{\mathrm B},
```

where $`K_{\mathrm B}`$ is the compact product of the finite integral subgroups in Borel's matrix model. Thus $`\bigcup_i g_iK_{\mathrm B}`$ is compact and meets every left rational orbit. For any open subgroup $`K`$ of $`G_f`$, the image of this compact set in the discrete space $`G_f/K`$ is finite and meets every double coset in $`\Gamma_f\backslash G_f/K`$.

The standard integral unitary subgroup is compact by the closed unitary equations on integral matrices and open by entrywise integrality. The auxiliary level inside it is open by [Lemma A.148](grh_is_open_level_of.md). As an open subgroup it is also closed, hence compact. Evaluation on representatives of the finite double coset set is injective by rational equivariance and the right level character. Each value space is finite-dimensional because the Weyl index set is finite. Thus the target $`\mathcal V_\vartheta`$ is finite-dimensional. For an ordinary twist $`\vartheta`$, $`F_\vartheta`$ is the restriction of the auxiliary lift evaluated on its underlying tame character. That lift is injective at $`j`$ by [Lemma A.467](grh_aux_lift_injective.md), so $`L_\vartheta=\mathrm{im}F_\vartheta`$ has dimension $`d`$.

For the small and flat groups, put $`\varpi=\overline{\pi_G}`$, which is nonzero by Nonvanishing of the conjugate of $`\pi_G`$ [↗](grh_pi_g_bar_ne_zero.md). Multiplication by $`\varpi^2`$ is a homeomorphism of the finite adeles, so requiring the entries of $`g-I`$ to belong to $`\varpi^2\widehat{\mathcal O}_E`$ defines an open subgroup inside each integral unitary subgroup. These two principal levels are compact open. Their double coset sets are finite by the preceding argument. The other member choices range over matrices in the finite ring $`\mathcal O_E/(\varpi^2)`$ and lists of finite indices at finitely many places. Hence $`T`$ is a finite sum of finite-dimensional small Weyl coordinate spaces.

Write $`\vartheta_\iota=\theta(\iota)^{[j]}`$ for the ordinary twist denoted by $`\theta(\iota)^j`$ in the statement. It is formed using [Natural powers of a tame character](../definitions/grh_tame_char_pow.md), with support and level norm unchanged. The power at $`j`$ of the trivial $`m`$-fold twist is the ordinary trivial twist, written $`1`$, by [Lemma A.488](grh_twist_one_spec.md) and the same power construction. The fit ratios are those of [Definition A.563](../definitions/grh_is_fit_family.md), where signed powers and inverses are taken in the group of automorphic characters. For a ramified pair $`p`$ (Definition 5.27 of the paper), the inverse characters in its denominator and numerator have weight $`c_p(v)\ge z_p\ge1`$. Their tame supports are exactly $`\mathcal M`$ and $`\mathcal M\cup Q_\vartheta`$, respectively, since the chosen and twist supports are disjoint and the local powers on $`Q_\vartheta`$ are nontrivial. The chosen set is nonempty. By [Lemma A.303](grh_pi_g_bar_mul_star.md), $`\varpi\overline\varpi=g_D(0)g_D(1)`$ is a nonunit, so $`\varpi`$ is a nonunit and some prime ideal containing it lies over one of the two level primes. The supports are disjoint from their conjugates by the level data. Base change is unramified off each omitted set and its conjugate, because for a local unit $`u`$ off this union the norm-one idele $`u/\bar u`$ has trivial tame factors and all infinite components equal to $`1`$. The positive-weight partial $`L`$-value result, [Lemma A.233](grh_l_value_prod_int_pos.md), gives the finite right-hand value also at $`z_p=1`$. Thus the partial functions in the stated ratios and in the fit predicate give the same values at $`z_p`$, with the same total division convention.

Set $`J_\vartheta=\Gamma_D^{\mathrm{Hecke}}(j,\vartheta)=\Gamma_j(\vartheta)`$. [Lemma A.459](grh_exists_comparison_forms.md) gives a surjection $`A:T\to U`$, maps $`g_\vartheta:T\to\mathcal V_\vartheta`$, and nonzero scalars $`\gamma_\vartheta`$ with

```math
F_\vartheta^*g_\vartheta=\gamma_\vartheta A,
\qquad
\left|\frac{\gamma_\vartheta}{\gamma_1}\right|^2=\frac{J_\vartheta}{J_1}.
```

The target inner product in these formulas is the class-sum pairing. The [Class-sum formula for the automorphism-twisted pairing of level forms](grh_inner_at_eq_std_class_sum.md) identifies it with the index-normalized level-form pairing at the identity. Taking adjoints by [Lemma A.398](grh_adjoint_comp_eq_conj_smul.md) gives $`g_\vartheta^*F_\vartheta=\overline{\gamma_\vartheta}A^*`$. For $`z=F_\vartheta v\in L_\vartheta`$, we have $`g_\vartheta g_\vartheta^*z=g_\vartheta A^*(\overline{\gamma_\vartheta}v)`$, which is tested for the good idempotent $`e^{\mathrm{good}}_0`$ and $`L_\vartheta^\perp`$ by [Lemma A.459](grh_exists_comparison_forms.md). Also $`A^*`$ is injective since $`A`$ is surjective, so $`g_\vartheta^*z=0`$ implies $`v=0`$ and $`z=0`$.

Let $`h^\circ=H^\circ(j)`$ ([Definition A.444](../definitions/grh_small_hook_number.md)). Its defining polynomial $`f=\sum_\alpha c_\alpha X^\alpha`$ is a product of powers of leading minors and has value $`1`$ at the identity blocks. Since its coefficients are integers,

```math
h^\circ=\left.f(\partial)f(X)\right|_{X=0}
=\sum_\alpha \alpha!c_\alpha^2>0.
```

Put

```math
u_\vartheta=\det\!\left(h^\circ\,\mathrm{pr}_{L_\vartheta}g_\vartheta g_\vartheta^*\big|_{L_\vartheta}\right).
```

For a map between finite-dimensional inner product spaces the squared norm determinant equals the Gram determinant. In particular, [Definition A.453](../definitions/grh_lift_volume.md) gives $`\lambda_j(\xi)=\delta_{\xi^{[j]}}`$. The compressed Gram determinant identity of [Lemma A.408](grh_det_compressed_gram_op.md) and the adjoint identity give

```math
\begin{aligned}
\delta_\vartheta u_\vartheta
&=(h^\circ)^d\det\bigl((g_\vartheta^*F_\vartheta)^*(g_\vartheta^*F_\vartheta)\bigr)\\
&=(h^\circ)^d|\gamma_\vartheta|^{2d}\det(AA^*).
\end{aligned}
```

Here $`AA^*`$ is invertible because $`A^*`$ is injective. Both determinants on the left are nonzero, with empty determinants equal to $`1`$ when $`d=0`$. At $`\vartheta=1`$ the comparison ratio gives $`J_1/J_1=1`$, hence $`J_1\ne0`$ by total division. For $`R_\iota=J_{\vartheta_\iota}/J_1`$, the same comparison ratio gives $`R_\iota\ne0`$. Dividing the two determinant identities yields

```math
y_\iota=\frac{\delta_1}{\delta_{\vartheta_\iota}}
=\frac{u_{\vartheta_\iota}}{u_1}(R_\iota^{-1})^d.
```

At the trivial twist, [Lemma A.459](grh_exists_comparison_forms.md) bounds $`h^\circ\|g_1\zeta\|_\sigma^2`$ by $`\exp(2rB_0)`$ times the sum of the squared Weyl norms of the coordinatewise $`\sigma`$-images of the entries of $`\zeta`$. Together with testing and injectivity on $`L_1`$, this estimate gives $`|\sigma(u_1)|\le\exp(2drB_0)`$ for every $`\sigma`$ by [Lemma A.445](grh_norm_det_compressed_gram_op_arch_le.md). At $`\iota=(\ell,\iota_\ell)`$ the preserved level norm is coprime to $`\ell`$. Let $`\phi`$ be any $`\ell`$-adic place of $`\mathbb C`$, given by $`\iota_\phi\colon\mathbb C\to\mathbb C_\ell`$. By [Lemma A.459](grh_exists_comparison_forms.md), if the coordinatewise conjugate of each entry of a table $`\zeta`$ has Weyl gauge at most one at $`\iota_\phi\circ\mathrm{conj}`$, then $`g_{\vartheta_\iota}\zeta`$ is integral at $`\phi`$ with respect to $`\iota_\phi`$. The good-lift denominator bound holds with $`\beta(\ell)`$ at the place induced by $`\iota_\ell`$. Together with testing and injectivity on $`L_{\vartheta_\iota}`$, these facts give $`|\iota_\ell(u_{\vartheta_\iota})|_\ell\le\exp(dr\beta(\ell))`$ by [Lemma A.447](grh_norm_det_compressed_gram_op_padic_le.md).

For $`u_{\vartheta_\iota}/u_1`$ take height witnesses $`H=u_1`$, $`\alpha=2drB_0`$, and $`\eta(\ell)=dr\beta(\ell)`$. The two norm estimates give the required height inequalities, and $`\sum_{\ell<M,\ \ell\,\mathrm{prime}}\beta(\ell)\le B_0`$ gives height bound $`3drB_0`$. [Lemma A.421](grh_height_le_inv_hecke_value_prod_div.md) gives height bound $`10mx^{999}+k(6B_0-\mathsf U)`$ for $`R_\iota^{-1}`$, with $`x=x_{D,\mathrm{scale}}`$. Applying the natural-power bound of [Lemma A.477](grh_height_le_pow_2.md) and the pointwise product bound of Lemma 5.14 of the paper to the identity for $`y_\iota`$ gives height bound

```math
c_*=d\bigl(3rB_0+10mx^{999}+k(6B_0-\mathsf U)\bigr).
```

Write $`L=\log b_D`$, $`X=\log x^{(D)}`$, $`a_L=\log L`$, and $`C=c_{\mathrm{par}}`$. Admissibility (Definition 2.11 of the paper) gives $`L\ge10^{12}X`$, $`s_D\ge22`$, $`s_D\le32X`$, and $`a_L\ge10^{12}C`$. In particular $`X\ge11/16`$ and $`a_L>24`$, since $`e^{24}<3^{24}<10^{12}(11/16)`$. Also $`C\ge N_0\ge18480`$. All the other summands of $`C`$ in Definition 2.2 of the paper are nonnegative, and $`N_0`$ is a positive multiple of $`18480`$ by the parameter conditions.

The [logarithmic bounds for the scales of an admissible datum](grh_has_log_bound_scales.md) give upper exponents $`11X+a_L/5+C`$, $`L+X+1`$, $`X/2+2`$, $`5X+3`$, and $`5X+3`$ for $`f,a,m,k,r`$, respectively. The lower exponents for $`f,a,m,k`$ are $`11X`$, $`L+X`$, $`X/2`$, and $`5X-2`$. In particular $`m,k>0`$. Using the lower bounds on the denominator for the upper estimate of $`B_0=faL^3/(mk)`$ and the upper bounds on the denominator for the lower estimate gives

```math
\exp\!\left(L+\tfrac{13}{2}X+3a_L-5\right)\le B_0\le
\exp\!\left(L+\tfrac{13}{2}X+\tfrac{16}{5}a_L+C+3\right).
```

Write $`b_+=L+\tfrac{13}{2}X+\tfrac{16}{5}a_L+C+3`$. For the terms grouped as $`(2rB_0+rB_0)+(10mx^{999}+6kB_0)`$, the upper exponents are $`b_++5X+5`$, $`b_++5X+3`$, $`\tfrac{1999}{2}X+12`$, and $`b_++5X+9`$, respectively. The sum rule from [arithmetic rules and constants for logarithmic bounds](grh_has_log_bound_rules.md), applied within each pair and then to the two pairs, gives the upper exponent

```math
E_+=\max\!\left\{L+\tfrac{23}{2}X+\tfrac{16}{5}a_L+C+14,\ \tfrac{1999}{2}X+14\right\}.
```

The lower exponent of $`kLB_0`$ is $`E_-=L+\tfrac{23}{2}X+4a_L-7`$. Its differences from the two entries in the maximum are $`\tfrac45a_L-C-21`$ and $`L-988X+4a_L-21`$, respectively. Both are positive by the preceding scale inequalities. The logarithmic comparison of [Lemma A.343](grh_le_of_has_log_bound.md) therefore gives $`3rB_0+10mx^{999}+6kB_0\le kLB_0`$. Subtracting $`k\mathsf U`$ and multiplying by $`d\ge0`$ yields $`c_*\le dk(LB_0-\mathsf U)`$. The height witnesses for $`y`$ with bound $`c_*`$ therefore give the asserted bound.

*Results from the literature on which this result depends:* The integral finite adeles form a compact open subring, preserved by field automorphisms [J. W. S. Cassels, *Global fields (in J. W. S. Cassels and A. Fröhlich (eds.), Algebraic Number Theory)*, cf. Ch. II, §13, pp. 62–63]; Ideal theory of the ring of integers of a number field [Neukirch, *Algebraic Number Theory*, Ch. I, Thm. (3.1), p. 17, and Thm. (3.3), p. 18].

## Formalization

```lean
lemma heightLe_liftVolume_ratio {θ} (O : D.IsFitFamily θ) (j : D.LiftIndex) :
  HeightLe (D.rowDim * (D.k * (D.logB * D.B₀ - D.dirCost))) fun ι ↦
  D.liftVolume 1 j / D.liftVolume (θ ι) j :=
```
