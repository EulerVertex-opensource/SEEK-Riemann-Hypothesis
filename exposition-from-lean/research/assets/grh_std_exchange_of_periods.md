---
type: lemma
title: "Standard theta exchange from a period identity for real slices"
status: draft
source:
  kind: note
depends_on: [grh_hom_signs_sum_target, grh_split_tame_char_reads_at, grh_exists_integral_stages_eq_mul, grh_is_adapted_hom_source, grh_exists_is_equivariant_lift, grh_std_col_datum_mem_schwartz_bruhat, grh_is_partner_std_row_datum_std_col_datum, grh_l_value_prod_int_pos, grh_std_row_datum_mem, grh_theta_term_std_datum_spec, grh_rank_twist_eq_mul_of_splitting, grh_is_unit_j, grh_sum_rat_embed, grh_pair_weil_std_row_datum_eq_self, grh_pair_weil_integrated_right, grh_space_theta_apply, grh_inv_on_units_mul_div_star, grh_box_prod_name, grh_name_box_indicator, grh_proj_on_vac_elem, grh_smul_name, grh_witt_ohat_of_orthonormal, grh_gap_is_target_bounded, grh_gap_apply_std_col_datum_eq_zero, grh_gap_centre_coeff_eq_integral_stabilizer, grh_gap_centre_coeff_eq_zero_of_not_negative, grh_reads_at_star, grh_blocks_spec, grh_centre_coeff_sub, grh_mem_kf, grh_local_char_apply_of_is_unit, grh_is_unit_iff_residue_at_ne_zero, grh_is_haar_measure_haar_u, grh_adelic_cutoff_finite_volume_level, grh_is_mul_right_invariant_of_finite_covolume, grh_exists_mul_height_pow_le, grh_continuous_pair_weil, grh_reads_at_is_schwartz_bruhat]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_is_base_adapted, grh_g_inf_2, grh_is_rapid_datum, grh_split_tame_char, grh_rank_twist, grh_theta_on_real_data, grh_space_sum, grh_box_prod, grh_named_vector, grh_std_col_datum, grh_split_tame_char_chi, grh_real_pair_weil, grh_real_slice, grh_g_mat, grh_space_quot_measure, grh_represented_by, grh_std_form_2, grh_std_exchange, grh_l_value_prod_int, grh_space_gamma, grh_scale_idele, grh_vacuum_factor, grh_adapted_frame, grh_theta_term, grh_pair_weil, grh_space_char, grh_weil_data, grh_space_2, grh_weighted_norm, grh_aut_char, grh_theta_large, grh_std_row_datum, grh_theta_small, grh_subgroup_qms, grh_k_adelic, grh_is_target_bounded, grh_splitting_levi, grh_std_add_char, grh_has_weight, grh_eval_places, grh_kf, grh_neg_count, grh_residue_at_2, grh_pair_theta_ker]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdExchange_of_periods"
  module: "New.Exchange.LowRankIdentity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LowRankIdentity.lean"
  lines: "111-205"
  statement_hash: "504d3e0b5cf6"
  proof_hash: "d7869ef8d3ea"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,a,b,m`$ be finite index sets and let $`s,t,t',r`$ be sign functions on them, with $`s`$ on $`n`$, $`t`$ on $`a`$, $`t'`$ on $`b`$, and $`r`$ on $`m`$. Take [pointed Hermitian spaces](../definitions/grh_space_2.md) $`X=(J_X,x_X)`$ on $`m`$ with signs $`r`$, $`W_1`$ on $`n`$ with signs $`s`$, $`W`$ on $`a`$ with signs $`t`$, and $`V'`$ on $`b`$ with signs $`t'`$. Here a pointed space with signs $`u`$ has a matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ with $`x^*Jx=J_{u,\mathbb A}`$, where the [standard form](../definitions/grh_std_form_2.md) $`J_{u,\mathbb A}`$ is $`\mathrm{diag}(u)`$ at every infinite place and the identity at the finite places. Rational matrices in adelic expressions are embedded entrywise. Suppose $`D`$ is a [base-adapted](../definitions/grh_is_base_adapted.md) splitting of $`X`$ over $`W_1`$ with hyperbolic index set $`b`$, and $`D_1`$ is a base-adapted splitting of $`W_1`$ over $`W`$ with a singleton hyperbolic index set. A splitting gives two isotropic frames paired by the identity and an isometric copy of the smaller space orthogonal to both, with the ranks adding accordingly. Base adaptation requires the combined adelic frame in standard coordinates to have orthonormal columns at every infinite place and integral entries at every finite place.

Write $`V_+=V'\oplus W_1`$ for the [direct sum](../definitions/grh_space_sum.md), $`G(u)=G_\infty(u)\times G_f(u)`$ for the unitary group in the standard coordinates for $`u`$, and $`\iota`$ for the block-diagonal embedding $`G(t')\times G(s)\to G(t'\sqcup s)`$, $`\iota(g,h)=\mathrm{diag}(g,h)`$. The infinite factor $`G_\infty(u)`$ is the product of the complex unitary groups of $`\mathrm{diag}(u)`$, and the finite factor is the unitary group of the identity over $`\mathbb A_{E,f}`$. Write $`d\dot k`$ for the [cutoff measure](../definitions/grh_space_quot_measure.md) $`d\mu_{W_1}`$ on $`G(s)`$, which computes quotient integrals for the rational subgroup in the coordinates of $`W_1`$. Let $`\mu`$ be an integer-valued function on the infinite places of $`E`$, and take a bijection $`\sigma'\colon b\sqcup(b\sqcup n)\to m`$. Let $`v`$ and $`v'`$ belong to the real Fock spaces of $`(X,V_+)`$ and $`(X,V')`$, respectively. The Fock signs for a pair are the products of the source and target signs, repeated at every infinite place. For a [split tame character](../definitions/grh_split_tame_char.md) $`\mathfrak c`$, write $`\nu_{\mathfrak c}`$ for its automorphic character, $`S_{\mathfrak c}`$ for its finite set of places, and $`\chi_{\mathfrak c}`$ for its [local multiplicative character](../definitions/grh_split_tame_char_chi.md) on $`\prod_{w\in S_{\mathfrak c}}E_w`$. Fix a complex-valued function $`l`$ on the set of split tame characters of weight $`\mu`$. Suppose $`N=|n|`$ is even, put $`d=N/2`$, and assume that $`v`$ and $`v'`$ are [rapid](../definitions/grh_is_rapid_datum.md), meaning that every [weighted norm](../definitions/grh_weighted_norm.md) $`\|\cdot\|_{(N')}`$ of each vector is finite.

For a target $`T`$, write $`S_{D,T}(A)v_T`$ for the [archimedean slice](../definitions/grh_real_slice.md), the real mixed-model slice of the datum $`v_T`$ at the infinite components of the adelic matrix $`A`$. Write $`\theta^{\alpha,\beta}_{W_1,T}(F,x,(g,y))(w)`$ for the [theta functional on real data](../definitions/grh_theta_on_real_data.md). It applies the theta functional of $`\mathrm{Hom}(W_1,T)`$ after the Heisenberg operator at $`x`$ and the pair Weil operator at $`(g,y)`$, to the integrated datum $`w\otimes F`$. Let $`\omega^\infty_{d-\mu,0}`$ denote the [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md) for $`(W_1,V_+)`$ with weights $`\tau\mapsto d-\mu(\tau)`$ and zero.

Assume there is a given function $`\rho\colon G_\infty(t'\sqcup s)\to\mathbb R`$ that is pointwise nonnegative and nonzero throughout some neighborhood of the identity, with the following property. For every split tame character $`\mathfrak c`$ of weight $`\mu`$, put $`\gamma=\nu_{\mathfrak c}^{-1}\upsilon_{U(1)}^d`$, the [rank twist](../definitions/grh_rank_twist.md) of $`\nu_{\mathfrak c}^{-1}`$ by $`n`$, where $`\upsilon_{U(1)}`$ is the restriction of the splitting character to norm-one ideles. Let $`F_{\mathfrak c}`$ be the [named vector](../definitions/grh_named_vector.md) on $`\mathrm{Hom}(W_1,W_1)`$ attached to the [standard column datum](../definitions/grh_std_col_datum.md) $`\phi^{\mathrm{col}}_{\chi_{\mathfrak c},1}`$ for the identity matrix $`1`$, read at $`S_{\mathfrak c}`$ and applied to the vacuum. For every $`h\in G_\infty(t'\sqcup s)`$ there exists $`p\in G(t')\times G(s)`$ such that the following holds. For every $`B\in\mathrm{GL}_b(\mathbb A_E)`$ and $`z\in(\prod_{\tau\mid\infty}\mathbb C)^\times`$ satisfying $`\det B_\tau=z_\tau`$ at every infinite place, and then for every $`\beta\in\widehat{[U(1)]}`$, $`f\in\mathcal S(\mathrm{Hom}(W_1,V'))`$, $`x\in\mathrm{Mat}_{b,n}(\mathbb A_E)`$, $`g\in G(s)`$, and $`y\in G(t')`$, one has, with $`H=\iota(p)_\infty h`$ and $`z^\infty=(z,1)`$,

```math
\begin{aligned}
&\int_{G(s)}\theta^{\gamma,\gamma\beta}_{W_1,V_+}\!\left(f\boxtimes F_{\mathfrak c},\binom{x}{0},(g,\iota(y,k))\right)\!\left(\omega^\infty_{d-\mu,0}(1,H)\,S_{D,V_+}\!\left((H,1)^{-1}\binom{B}{0}\right)v\right)d\dot k\\
&\qquad=\frac{\rho(h)l(\mathfrak c)}{\nu_{\mathfrak c}^{\mathrm{BC}}(z^\infty)\bigl(\sqrt{|z^\infty|_{\mathbb A}}\bigr)^N}\;\theta^{\gamma,\beta}_{W_1,V'}(f,x,(g,y))\bigl(S_{D,V'}(B)v'\bigr).
\end{aligned}
```

Here $`\boxtimes`$ is the [box product](../definitions/grh_box_prod.md) for the target-block decomposition of $`\mathrm{Hom}(W_1,V_+)`$, $`\widehat{[U(1)]}`$ consists of [continuous circle-valued characters of the norm-one ideles trivial on rational points](../definitions/grh_aut_char.md), and $`\nu^{\mathrm{BC}}(u)=\nu(u/\bar u)`$. The idele absolute value is the idele norm $`|\cdot|_{\mathbb A}`$, and the integral is the Bochner integral, taken to be zero for nonintegrable functions.

Assume also at least one of the following. For every $`A\in\mathrm{Mat}_{b\sqcup n,b}(\mathbb A_E)`$ with $`S_{D,V_+}(A)v\ne0`$, the matrix $`A^*J_{t'\sqcup s,\mathbb A}A`$ is [represented](../definitions/grh_represented_by.md) by $`t'`$. Here a matrix $`T`$ is represented by $`t'`$ if at every infinite place $`\tau`$ there exists a complex $`b\times b`$ matrix $`C_\tau`$, possibly singular, such that $`C_\tau^*\mathrm{diag}(t')C_\tau=T_\tau`$. Alternatively, $`t'`$ is identically $`-1`$ and there is an $`i\in n`$ with $`s(i)=1`$ and $`2\#\{j\in n:s(j)=-1\}\le N`$.

Then $`(v,v')`$ is a [standard exchange](../definitions/grh_std_exchange.md) for $`(X,V_+,V')`$ with weight $`\mu`$, for the data $`\sigma'`$ and $`\ell(\mathfrak c)=|l(\mathfrak c)|^2/\Pi_{\mathfrak c}(d)`$, where $`\Pi_{\mathfrak c}`$ is the [integer-indexed](../definitions/grh_l_value_prod_int.md) $`L`$-value product ratio. Explicitly, $`v,v'`$ are rapid and there exists a real $`C`$, common to all $`\mathfrak c`$, such that for every split tame character $`\mathfrak c`$ of weight $`\mu`$ there exists $`c_{\mathfrak c}\in\mathbb C`$ with

```math
C|c_{\mathfrak c}|^2=\Pi_{\mathfrak c}(d)\ell(\mathfrak c),
```

and for every integral $`Z\in\mathrm{Mat}_{b,m}(\prod_{w\in S_{\mathfrak c}}E_w)`$ the following is an equality of functions on $`G(r)`$.

```math
\theta^{\mathrm{lg}}_{\mathfrak c}\bigl(v,\phi^{\mathrm{row}}_{\chi_{\mathfrak c},Z}\bigr)
=c_{\mathfrak c}\,\theta^{\mathrm{sm}}_{\mathfrak c}\bigl(v',\phi^{\mathrm{col}}_{\chi_{\mathfrak c},Z}\bigr).
```

Here $`\theta^{\mathrm{lg}}_{\mathfrak c}`$ is the [large theta integral](../definitions/grh_theta_large.md) for $`(X,V_+)`$, $`\phi^{\mathrm{row}}_{\chi_{\mathfrak c},Z}`$ is the [standard row datum](../definitions/grh_std_row_datum.md) for the bijection $`\sigma'`$, and $`\theta^{\mathrm{sm}}_{\mathfrak c}`$ is the [small theta integral](../definitions/grh_theta_small.md) for $`(X,V')`$. The rank argument in the definition of a standard exchange is $`\mathrm{rk}V_+-\mathrm{rk}X/2=d`$ in the integers. For $`e\ge0`$, $`\Pi_{\mathfrak c}(e)`$ is $`(\prod_{w\in S_{\mathfrak c}}q_w)^{e^2}\prod_{j=1}^{e}|L^{S_{\mathfrak c}}(\nu_{\mathfrak c},j)|^2`$, with an empty product equal to one, where $`L^{S_{\mathfrak c}}(\nu_{\mathfrak c},j)`$ is the partial Hecke $`L`$-value. At a negative integer it is the reciprocal of its value at the opposite integer.

## Proof

Put $`k=|b|`$, so that $`|m|=N+2k`$ by the rank formula for $`D`$. Write $`\widehat{\mathcal O}`$ for the integral finite adeles and $`K_0(E,j)`$ for the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the standard lattice stabilizer in the finite unitary group on an index set $`j`$. Write $`\beta_\Lambda\mu`$ for the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) attached to a subgroup $`\Lambda`$ and the fixed Haar measure $`\mu`$ of its ambient group. Let $`\Gamma_1=\Gamma_{W_1}`$ be the [image of the rational unitary group](../definitions/grh_space_gamma.md) of $`W_1`$ and $`\Gamma_+=\iota(1,\Gamma_1)`$. Define $`\widetilde\rho`$ on $`G(t'\sqcup s)`$ by setting $`\widetilde\rho(h,L)=\rho(h)`$ if there exists a pair $`u\in G_f(t')\times G_f(s)`$ with $`\mathrm{diag}(u)L\in K_0(E,b\sqcup n)`$, and setting it to zero otherwise. The function has nonnegative real part. For any finite index set $`j`$ and sign vector $`u`$, each infinite factor $`U(\mathrm{diag}(u);\mathbb C)`$ is closed in $`\mathrm{Mat}_{j\times j}(\mathbb C)`$ (with continuous inverse $`g\mapsto \mathrm{diag}(u)g^*\mathrm{diag}(u)`$), and $`G_f(u)=U(I_j;\mathbb A_{E,f})`$ is closed in $`\mathrm{Mat}_{j\times j}(\mathbb A_{E,f})`$ (with continuous inverse $`g\mapsto g^*`$). Since $`\mathbb C`$ and the finite adeles $`\mathbb A_{E,f}`$ (a restricted product over the countably many finite places) are locally compact, second-countable, and Hausdorff, each $`G(u)`$ is a locally compact, second-countable, Hausdorff topological group, and hence also Polish (every locally compact, second-countable, Hausdorff space is either compact metrizable or open in its compact metrizable one-point compactification). By [the entrywise criterion for membership in the integral subgroup](grh_mem_kf.md), $`K_0(E,j)`$ consists of the elements of $`G_f(u)`$ with entries in the compact open subring $`\widehat{\mathcal O}\subseteq\mathbb A_{E,f}`$, so $`K_0(E,j)`$ is compact and open in $`G_f(u)`$. In particular, $`\widetilde\rho`$ is nonzero near the identity because $`K_0(E,b\sqcup n)`$ is open, the identity pair is a witness for $`L\in K_0(E,b\sqcup n)`$, and $`\rho`$ is nonzero near the identity. The block-diagonal homomorphism $`\iota\colon G(t')\times G(s)\to G(t'\sqcup s)`$ is continuous and injective, and maps $`G(t')\times G(s)`$ homeomorphically onto the closed subgroup of matrices in $`G(t'\sqcup s)`$ whose off-diagonal blocks vanish (with continuous inverse given by projection onto the two diagonal blocks), so $`\iota`$ is a closed embedding. For each sign vector $`u`$, $`\mathrm{diag}(u)`$ is a Hermitian involution, so on each infinite factor $`U(\mathrm{diag}(u);\mathbb C)`$ the Cayley-chart measure is a left Haar measure by [the Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution](grh_is_haar_measure_haar_u.md). On the finite factor $`G_f(u)`$, the fixed measure is the left Haar measure normalizing the compact open subgroup $`K_0(E,j)`$ to mass $`1`$. Since the factors are second-countable, their product is a left Haar measure on $`G(u)`$ for its Borel $`\sigma`$-algebra. Moreover, $`E`$ is discrete in $`\mathbb A_E`$: any $`a\in E`$ whose finite part lies in $`\widehat{\mathcal O}`$ belongs to $`\mathcal O_E`$, so $`N_{E/\mathbb Q}(a)=\prod_{w\mid\infty}|\Phi_w(a)|^2\in\mathbb Z`$, and if $`|\Phi_w(a)|<1`$ for every infinite place $`w`$ then $`N_{E/\mathbb Q}(a)=0`$ and hence $`a=0`$, showing that the open neighborhood $`\{x\in\mathbb A_E:\forall w\mid\infty,\ |x_w|<1\text{ and }x_f\in\widehat{\mathcal O}\}`$ of $`0`$ meets $`E`$ only at $`0`$. For any pointed Hermitian space $`V=(J_V,x_V)`$ with signs $`u`$, the continuous injective map $`h\mapsto x_V h x_V^{-1}`$ embeds $`\Gamma_V`$ into the discrete subset $`\mathrm{Mat}(E)\subseteq\mathrm{Mat}(\mathbb A_E)`$, so $`\Gamma_V`$ is discrete in $`G(u)`$. In particular, $`\Gamma_1=\Gamma_{W_1}\le G(s)`$ and $`\Gamma_{V'}\le G(t')`$ are discrete. By part 5 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), the cutoff-weighted quotient measures $`\beta_{\Gamma_{W_1}}\mu_{G(s)}`$ on $`G(s)`$ and $`\beta_{\Gamma_{V'}}\mu_{G(t')}`$ on $`G(t')`$ both have finite total mass. Applying [unimodularity from finite covolume](grh_is_mul_right_invariant_of_finite_covolume.md) to $`(G(s),\Gamma_{W_1})`$ and $`(G(t'),\Gamma_{V'})`$ therefore shows that the fixed left Haar measures on $`G(s)`$ and $`G(t')`$ are also right invariant. All hypotheses of [unfolding in stages with a nonzero normalization constant](grh_exists_integral_stages_eq_mul.md) thus hold. This result gives a single $`R\in\mathbb C^\times`$ with the following property. If a continuous, left $`\Gamma_+`$-invariant, $`\beta_{\Gamma_+}\mu`$-integrable function $`F`$ and a scalar $`A_0`$ satisfy, for each $`g_0\in G(t'\sqcup s)`$ and some $`p_0\in G(t')\times G(s)`$,

```math
\int_{G(t')}\int_{G(s)}F\bigl(\iota(y,u)\iota(p_0)g_0\bigr)\,d\dot u\,dy=\widetilde\rho(g_0)A_0,
```

then $`\int F\,d(\beta_{\Gamma_+}\mu)=R A_0`$. The measure $`dy`$ here is the fixed Haar measure of $`G(t')`$.

Let $`\xi_{\mathcal W}`$ be the [scaling idele](../definitions/grh_scale_idele.md) of the Weil data, $`a_0=\det(\xi_{\mathcal W} x_{V'})`$, and let $`c_{D_+},c_{D_-}`$ denote the [vacuum factors](../definitions/grh_vacuum_factor.md) of the splittings $`D_+`$ and $`D_-`$ of $`\mathrm{Hom}(X,V_+)`$ and $`\mathrm{Hom}(X,V')`$ induced by $`D`$. These splittings are adapted by [adaptedness of the splitting induced on the source of a Hom space](grh_is_adapted_hom_source.md), and both vacuum factors are nonzero. Take

```math
\kappa=\frac{c_{D_+}}{c_{D_-}}|a_0|_{\mathbb A}^{d},\qquad C=|R\kappa|^{-2}.
```

Since $`a_0`$ is an idele, $`|a_0|_{\mathbb A}>0`$; hence $`\kappa\ne 0`$, $`R\kappa\ne 0`$, and $`C|R\kappa|^2=1`$.

Fix $`\mathfrak c`$. Write $`\nu=\nu_{\mathfrak c}`$, $`\chi=\chi_{\mathfrak c}`$, let $`\pi\colon a\mapsto a_{S_{\mathfrak c}}`$ be the evaluation at the places of $`S_{\mathfrak c}`$, and let $`\pi'=\pi\circ\overline{\quad}`$ be its composite with complex conjugation. Use $`O`$ for the product of the local integer rings over $`S_{\mathfrak c}`$.

Write $`S=S_{\mathfrak c}`$ and let $`\varpi=(\varpi_w)_{w\in S}`$ be the tuple of local uniformizers. The [coordinate reductions](../definitions/grh_residue_at_2.md) give a surjection $`\mathrm{red}\colon O\to R_S=\prod_{w\in S}k_w`$ onto the finite product of residue fields. Its kernel is $`\varpi O`$ because the kernel at each $`w`$ is $`\varpi_w O_w`$. For $`t\in O^\times`$, extend $`t`$ to an idele $`j`$ by putting $`1`$ outside $`S`$. Then $`j/\bar j`$ is integral at every finite place, is $`1`$ at infinity, and has component $`t_w`$ at each $`w\in S`$ since $`S\cap\bar S=\varnothing`$. The tame part $`\psi_w`$ of $`\nu`$ is trivial off $`S`$, so the [local character formula on integral units](grh_local_char_apply_of_is_unit.md) at exponent zero gives $`\chi(t)=\prod_{w\in S}\psi_w(\mathrm{red}_w(t_w))`$.

On $`R_S^\times`$ put $`\eta_S(y)=\prod_{w\in S}\psi_w(y_w)^{-1}`$ and extend it by zero wherever a coordinate vanishes. By the [unit criterion for coordinate reduction](grh_is_unit_iff_residue_at_ne_zero.md), $`\eta_S\circ\mathrm{red}`$ agrees on all of $`O`$ with the reciprocal of $`\chi`$ on $`O^\times`$ extended by zero. To see that $`\eta_S`$ is primitive, take $`0\ne a\in R_S`$ and choose $`w`$ with $`a_w\ne0`$. Since $`w\in S`$, there is a $`u\in k_w^\times`$ with $`\psi_w(u)\ne1`$. Set $`c_w=(u-1)/a_w`$ and $`c_v=0`$ for $`v\ne w`$. Then $`1+ca`$ has component $`u`$ at $`w`$ and $`1`$ elsewhere, so $`\eta_S(1+ca)=\psi_w(u)^{-1}\notin\{0,1\}`$. This proves the tameness of $`\chi`$ required for the standard data.

The maps $`\pi`$ and $`\pi'`$ read the components at the relevant sets by [finite adele evaluation at the support of a split tame character](grh_split_tame_char_reads_at.md) and [reading finite adelic components after complex conjugation](grh_reads_at_star.md). Let $`L'`$ be the last row block of the inverse of the [integral adapted frame](../definitions/grh_adapted_frame.md) $`\mathrm{fr}^\pi_{S_{\mathfrak c}}`$ for $`D`$ read through $`\pi`$. It is integral by the [integrality and block identities for an integral frame](grh_blocks_spec.md). Write $`P=[K\mid I\mid L]`$ for the frame and $`M(U)`$ for the stack $`\binom{L'}{U}`$ with its rows reindexed by $`\sigma'`$. The inverse-block identities give

```math
\binom{L'}{U}P=
\begin{pmatrix}
0&0&1_b\\
UK&UI&UL
\end{pmatrix}.
```

Fix orders on the index sets and use block order on their sums. Expanding along the first $`k`$ rows selects the last $`k`$ columns, leaving the minor $`\det(U[K\mid I])`$ with sign $`(-1)^{k(k+N)}`$. Thus $`\det M(U)=u_0\det(U[K\mid I])`$, where $`u_0=\mathrm{sgn}(\sigma')(-1)^{k(k+N)}\det(P)^{-1}`$ includes the sign of the row reindexing. Both $`P`$ and $`P^{-1}`$ are integral, so their determinants are inverse units in $`O`$ and $`u_0\in O^\times`$. Hence $`\det M(U)`$ is an integral unit exactly when the minor is, and $`M(U)`$ is integral exactly when $`U`$ is, since $`L'`$ is integral. On integral $`U`$ the row datum therefore equals $`\epsilon\,(\chi^{-1}\mathbf 1_{O^\times})(\det(U[K\mid I]))`$, with the inverse character extended by zero off $`O^\times`$. Here $`\epsilon=\chi(u_0)^{-1}`$ has modulus one because on integral units the tame character factors through the finite residue unit group. For nonintegral $`U`$ the row datum is zero. For the smaller theta integral the local datum is $`U\mapsto\phi^{\mathrm{col}}_{\chi,L'}(U^{\mathsf T})`$, read through $`\pi'`$. This datum has the same integral-frame description with the frame read through $`\pi'`$, multiplier $`1`$, and the determinant of the first block of columns alone. Indeed, $`L'`$ is the image of the finite part of the $`l`$-coordinate matrix $`\tilde\ell^{\vee}_D`$ of $`D`$. At the finite places that coordinate matrix is the adjoint of the [isotropic frame in standard coordinates](../definitions/grh_k_adelic.md) $`\tilde k_D`$ because the finite standard form is the identity. Hence $`(L')^{\mathsf T}`$ is the first column block of the frame read through $`\pi'`$. Transposing preserves integrality and the determinant, and $`L'U^{\mathsf T}=(U(L')^{\mathsf T})^{\mathsf T}`$.

Set $`c_{\mathfrak c}=R\kappa\epsilon\nu^{\mathrm{BC}}(a_0)l(\mathfrak c)`$. The character factor and $`\epsilon`$ have modulus one, so $`C|c_{\mathfrak c}|^2=|l(\mathfrak c)|^2`$. By [positivity of the normalized product of partial Hecke](grh_l_value_prod_int_pos.md) $`L`$-values this is $`\Pi_{\mathfrak c}(d)\ell(\mathfrak c)`$, including when $`l(\mathfrak c)=0`$.

Apply the existence of [an equivariant lift for the difference of two theta integrals](grh_exists_is_equivariant_lift.md) to $`X,V_+,V',\mathfrak c,\sigma'`$, the two rapid data, and $`c_{\mathfrak c}`$. Its evenness requirement holds because $`|m|=N+2k`$. It gives an equivariant lift whose value on each standard column datum is the required large theta integral minus $`c_{\mathfrak c}`$ times the small theta integral. Indeed, for each integral parameter $`Z`$ the standard column datum is Schwartz–Bruhat by [Schwartz–Bruhat membership of the standard column datum](grh_std_col_datum_mem_schwartz_bruhat.md), so it is locally constant, and [the standard row and column data are partners](grh_is_partner_std_row_datum_std_col_datum.md), which supplies its standard row partner. The large and small integrals for $`Z=L'`$ are automorphic functions. Since $`S_{\mathfrak c}`$ is nonempty, the product ring $`\prod_{w\in S_{\mathfrak c}}E_w`$ is nontrivial, so [the reading map makes the data target-bounded](grh_gap_is_target_bounded.md), using [Schwartz–Bruhat membership of the standard row datum](grh_std_row_datum_mem.md) on the large side and Schwartz–Bruhat membership of the transpose on the small side. For any [target-bounded](../definitions/grh_is_target_bounded.md) datum $`f`$ on $`(X,T)`$ with $`T\in\{V_+,V'\}`$, left $`\Gamma_X`$-invariance of the theta integral follows immediately from left $`\Gamma_X`$-invariance of the integrand (property 4 of [the pair theta kernel](../definitions/grh_pair_theta_ker.md)). Moreover, on every compact subset $`K\subseteq G(r)`$, the target-boundedness estimate $`|\theta^{X,T}_{\alpha,\beta}(f)(g,h)|\le C_0\mathrm{ht}_X(g)^B`$ is uniformly bounded on $`K`$ by a constant $`M`$ independent of $`g\in K`$ and $`h`$ by [the uniform bound for scaled powers of the height on compact translates](grh_exists_mul_height_pow_le.md) (with $`\gamma=1`$). Since $`\mu_T`$ has finite total mass by part 5 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), the constant $`M`$ is $`\mu_T`$-integrable, and $`(g,h)\mapsto\theta^{X,T}_{\alpha,\beta}(f)(g,h)`$ is continuous by [joint continuity of the determinant-twisted Weil representation](grh_continuous_pair_weil.md) and continuity of the theta functional. Dominated convergence on the metrizable space $`K`$ shows that the theta integral is continuous on every compact subset $`K\subseteq G(r)`$, hence continuous on the locally compact group $`G(r)`$. By [central Fourier coefficients of a right translate minus a scalar multiple](grh_centre_coeff_sub.md), the central Fourier coefficient of the lift at this datum is the difference of the two coefficients, with the smaller coefficient multiplied by $`c_{\mathfrak c}`$.

By [the vanishing criterion for an equivariant lift on standard column data](grh_gap_apply_std_col_datum_eq_zero.md), it suffices to show that this difference vanishes at the central coefficients indexed by $`jT`$, evaluated at $`\mathsf n_D(c_0,z_0)\,m_D(q,g)`$, where $`\mathsf n_D(c_0,z_0)`$ is the unipotent radical element and $`m_D`$ the [Levi homomorphism](../definitions/grh_splitting_levi.md) of $`D`$. Here $`j`$ is the skew element of the Weil data, $`T\in\mathrm{Mat}_{b,b}(E)`$, $`c_0\in\mathrm{Mat}_{n,b}(\mathbb A_E)`$, $`z_0\in\mathrm{Mat}_{b,b}(\mathbb A_E)`$, $`q\in\mathrm{GL}_b(\mathbb A_E)`$, and $`g\in G(s)`$. The criterion requires two cases. The first has $`T=J_{V'}`$ and $`q=(\xi_{\mathcal W} x_{V'})Y`$ for some $`Y\in\mathrm{GL}_b(\mathbb A_E)`$ and some $`k_0\in\mathrm{GL}_b(\widehat{\mathcal O})`$ with $`Y_f k_0`$ unitary for the finite identity form. The second has $`T`$ invertible over $`E`$ and its adelic image fails to be represented by $`t'`$.

In the first case, take the rational frame $`\binom{1}{0}`$ on the large side and $`1`$ on the small side. Both Gram matrices are $`J_{V'}`$, which is invertible by [invertibility of the Gram matrix](grh_is_unit_j.md). The rational stabilizer of $`\binom{1}{0}`$ consists of the block-diagonal elements that are the identity on $`V'`$ and arbitrary on $`W_1`$. Indeed the first columns fix a nondegenerate summand pointwise, so the orthogonal complement is preserved. This identification in the standard adelic coordinates is given by the block-column criteria for the block-diagonal embeddings and the fact that [the rational embedding preserves block diagonal sums](grh_sum_rat_embed.md). The rational stabilizer of $`1`$ on the small side is trivial. Let $`F_+`$ and $`F_-`$ be the respective [theta kernel terms](../definitions/grh_theta_term.md) $`\theta^D`$ at these frames, with the source group argument fixed at the radical–Levi element above. The two applications of [theta kernel terms and central Fourier vanishing for a standard local datum](grh_theta_term_std_datum_spec.md) give integrability of the terms and the formulas for the terms. Their adelic slice parameters before applying the inverse target group element are $`\binom{Y}{0}`$ and $`Y`$, respectively, since $`q=(\xi_{\mathcal W} x_{V'})Y`$. [The formula for a central coefficient as an integral over the stabilizer](grh_gap_centre_coeff_eq_integral_stabilizer.md), with weight function $`1`$, identifies the large coefficient with $`\int F_+\,d(\beta_{\Gamma_+}\mu)`$ and the small coefficient with $`\int F_-(y)\,dy`$, using that the quotient measure for the trivial subgroup is the Haar measure on the small side. It also supplies the left $`\Gamma_+`$-invariance and integrability needed for $`F_+`$. Continuity follows from [joint continuity of the determinant-twisted Weil representation](grh_continuous_pair_weil.md) and the bounded linear source-term and theta operators.

Write $`\gamma=\nu^{-1}\upsilon_{U(1)}^d`$, $`\eta=\nu\upsilon_{U(1)}^d`$, $`\beta_0=\upsilon_{U(1)}^k`$, and $`\delta=\gamma\beta_0`$. By the [rank twist under a hyperbolic splitting](grh_rank_twist_eq_mul_of_splitting.md), the two characters for the large theta integral on $`X`$ are $`\delta,\delta`$. For the small theta integral on $`X`$ they are $`\eta\beta_0,\beta_0`$. The two reduced kernels from the term formulas on $`W_1`$ thus have characters $`(\gamma,\delta)`$ and $`(\eta,\beta_0)`$. Let $`P_+,P_-`$ be the scalar factors in the two term formulas on their integral branches, before inserting the named vectors. With $`\psi_E`$ the [standard additive character](../definitions/grh_std_add_char.md) and $`\varphi=\psi_E(\tfrac12\mathrm{tr}(z_0 J_{V'}))`$, the formulas give

```math
\begin{aligned}
P_+&=\varphi c_{D_+}\,\chi_{\delta,N+k}(\det q)^{-1}|\det q|_{\mathbb A}^{(N+k)/2},\\
P_-&=\varphi c_{D_-}\,\chi_{\beta_0,k}(\det q)^{-1}|\det q|_{\mathbb A}^{k/2}.
\end{aligned}
```

The common Heisenberg matrix argument on the small side is $`x_0=x_{V'}^{-1}c_0^*J_{s,\mathbb A}`$. On the large side it is $`\binom{x_0}{0}`$. The definition of the [twisted base change](../definitions/grh_space_char.md) $`\chi_{\lambda,j_0}=\lambda^{\mathrm{BC}}\upsilon^{-j_0}`$ and the identity $`\upsilon_{U(1)}^{\mathrm{BC}}=\upsilon^2`$ imply

```math
\frac{P_+}{P_-}=\frac{c_{D_+}}{c_{D_-}}\,\nu^{\mathrm{BC}}(\det q)|\det q|_{\mathbb A}^{d}.
```

Fix $`g_0=(h,L)`$ for the integration in stages. First suppose there is a pair $`(u_1,u_2)`$ of finite unitary elements with $`\mathrm{diag}(u_1,u_2)L\in K_0(E,b\sqcup n)`$. Take $`p`$ from the period hypothesis for $`\mathfrak c,h`$. Use the stage translate $`p_0`$ with the infinite components of $`p`$ and finite components $`(u_1,u_2)`$. Then the argument of $`F_+`$ in the inner integral is

```math
\iota(y,u)(H,1)\bigl(1,\mathrm{diag}(u_1,u_2)L\bigr),\qquad H=\iota(p)_\infty h.
```

The last factor can be removed from the theta term. Since the [pair Weil representation](../definitions/grh_pair_weil.md) $`\omega_{\lambda_1,\lambda_2}`$ with character parameters $`\lambda_1,\lambda_2`$ is multiplicative, it acts first on the local datum at the source identity, and [integral finite unitary elements fix the rank-twisted standard row datum](grh_pair_weil_std_row_datum_eq_self.md) because $`L'`$ is integral and the finite factor belongs to $`K_0(E,b\sqcup n)`$.

For a fixed $`y`$, put $`B=y^{-1}Y`$ and $`X_f=B_f=y_f^{-1}Y_f`$. The finite column block tested in the large term after removing the last factor is $`\binom{X_f}{0}`$. In the small term $`F_-(y)`$ it is $`X_f`$. Thus if $`X_f`$ is nonintegral, both sides of the required inner-integral identity vanish by the indicators in the term formulas. Suppose $`X_f`$ is integral. Then $`X_f k_0=y_f^{-1}(Y_f k_0)`$ is unitary and integral. By [the entrywise criterion for membership in the integral subgroup](grh_mem_kf.md), it lies in $`K_0(E,b)`$, so its inverse is integral as well. It follows that $`X_f^{-1}=k_0(X_f k_0)^{-1}`$ is integral. Since both $`X_f`$ and $`X_f^{-1}`$ have entries in the subring $`\widehat{\mathcal O}`$, their determinants $`d_f=\det X_f`$ and $`d_f^{-1}=\det(X_f^{-1})`$ both lie in $`\widehat{\mathcal O}`$, so $`d_f`$ is a unit at every finite place.

Put $`A_1=(\chi^{-1}\mathbf 1_{O^\times})(\pi(d_f))`$ and $`A_2=(\chi^{-1}\mathbf 1_{O^\times})(\pi(\overline{d_f}))`$. The large named vector is $`\epsilon A_1(\mathrm{vac}\boxtimes F_{\mathfrak c})`$, where $`\mathrm{vac}`$ is the vacuum for $`\mathrm{Hom}(W_1,V')`$. In fact, if the remaining local matrix is written in row blocks $`Z_1,Z_2`$, the determinant in the large named function is that of

```math
\begin{pmatrix}\pi(X_f)&Z_1\\0&Z_2\end{pmatrix}.
```

On the integral branch, both $`\pi(d_f)=\det\pi(X_f)`$ and $`\det Z_2`$ lie in $`O`$, where $`\chi^{-1}\mathbf 1_{O^\times}`$ is multiplicative. By the determinant of an upper block triangular matrix, the local function is therefore $`\epsilon A_1`$ times the product of the integral-box indicator on $`Z_1`$ and the standard column datum with identity parameter on $`Z_2`$. Both factors have pullbacks along $`\pi`$ that are Schwartz–Bruhat above $`S`$ by [Schwartz–Bruhat pullback along a map that reads the components at a place set](grh_reads_at_is_schwartz_bruhat.md) (since $`\mathrm{Mat}_{b,n}(O)`$ is compact and open, and the second factor is Schwartz–Bruhat by [Schwartz–Bruhat membership of the standard column datum](grh_std_col_datum_mem_schwartz_bruhat.md)). Pulling out the scalar $`\epsilon A_1`$ via [compatibility of the naming map with complex scalar multiplication](grh_smul_name.md) and applying [the box product of named vacuum vectors](grh_box_prod_name.md) gives the asserted vector identity because [the integral-box indicator names the adelic projection](grh_name_box_indicator.md) and [that projection fixes the vacuum vector](grh_proj_on_vac_elem.md), which identifies the vector named by the integral-box indicator with the vacuum. On the small side only the first column block enters the determinant. Its value is $`\pi'(d_f)=\pi(\overline{d_f})`$. The rest of the function is the integral-box indicator read at the conjugate places. The same naming and vacuum identities give the small named vector $`A_2\mathrm{vac}`$.

After removal of the finite translate, the large term has group argument $`(g,\iota(y,u)(H,1))`$ in the reduced pair. Its slice before applying the archimedean group action is $`S_{D,V_+}((H,1)^{-1}\binom B0)v`$. This follows from the inverse of the block-diagonal target element, which sends $`\binom Y0`$ to $`\binom B0`$ before applying $`(H,1)^{-1}`$. Write $`\mu_{\mathrm{wt}}`$ for the weight function in the statement. The character $`\gamma=\nu^{-1}\upsilon_{U(1)}^d`$ has [weight](../definitions/grh_has_weight.md) $`d-\mu_{\mathrm{wt}}`$, since inverting $`\nu`$ negates its weight, and on any norm-one idele $`u`$ with integral finite part we have $`u_f^{-1}=\bar u_f\in\widehat{\mathcal O}`$ and $`|u_\tau|=1`$ at every infinite place $`\tau`$, so $`\upsilon_{U(1)}(u)=\prod_\tau u_\tau/|u_\tau|=\prod_\tau u_\tau`$ has weight $`1`$ and trivial tame part. Hence [equivariance of Heisenberg integration for the right archimedean factor](grh_pair_weil_integrated_right.md) transfers $`(H,1)`$ to the real operator $`\omega^\infty_{d-\mu_{\mathrm{wt}},0}(1,H)`$ on that slice. The inner integral now has exactly the form in the period hypothesis with $`f=\mathrm{vac}`$, $`\beta=\beta_0`$, $`x=x_0`$, and $`z=(\det B_\tau)_\tau`$. The witness $`p`$ is valid for these choices even though $`B`$ depends on $`y`$, since it was chosen before $`B`$ and $`y`$. Including the scalar factors, the inner integral is

```math
P_+\epsilon A_1\frac{\rho(h)l(\mathfrak c)}{\nu^{\mathrm{BC}}(z^\infty)|z^\infty|_{\mathbb A}^{d}}\,\theta^{\gamma,\beta_0}_{W_1,V'}(\mathrm{vac},x_0,(g,y))\bigl(S_{D,V'}(B)v'\bigr).
```

Here $`\det q=a_0\det(y)z^\infty(1,d_f)`$, by determinant multiplicativity and evaluation at the infinite and finite components, where $`(1,d_f)`$ is the image of the finite idele $`d_f`$. The norm of $`\det y`$ is one because the idelic module of a unitary idele is one. The norm of $`(1,d_f)`$ is one by the idele module when every finite-place valuation equals one, since $`d_f`$ is a unit at every finite place. Also $`\nu^{\mathrm{BC}}(\det y)=\nu(\det y)^2`$ on the norm-one ideles, and since $`d_f`$ is a unit at every finite place, so is $`\overline{d_f}`$, whence $`\pi(\overline{d_f})\in O^\times`$ and $`A_2=\chi(\pi(\overline{d_f}))^{-1}\ne 0`$; [cancellation of the finite base-change character on everywhere integral ideles](grh_inv_on_units_mul_div_star.md) therefore gives $`A_1\nu^{\mathrm{BC}}(1,d_f)=A_2`$. Substituting these identities and the formula for $`P_+/P_-`$, the inner integral becomes

```math
\rho(h)\kappa\epsilon\nu^{\mathrm{BC}}(a_0)l(\mathfrak c)P_-A_2\nu(\det y)^2\,\theta^{\gamma,\beta_0}_{W_1,V'}(\mathrm{vac},x_0,(g,y))\bigl(S_{D,V'}(B)v'\bigr).
```

The factor $`\nu(\det y)^2`$ changes the first character in the kernel from $`\gamma`$ to $`\eta`$, by the determinant character in the pair Weil representation. With this change, the factor $`P_-A_2`$ gives exactly $`F_-(y)`$. We have therefore proved the pointwise inner-integral identity with right-hand side $`\rho(h)\kappa\epsilon\nu^{\mathrm{BC}}(a_0)l(\mathfrak c)F_-(y)`$.

Now suppose no finite pair translates $`L`$ into $`K_0(E,b\sqcup n)`$ and take $`p_0=1`$. A nonzero term $`F_+(\iota(y,u)g_0)`$ would require the finite block $`L^{-1}\binom{y_f^{-1}Y_f}{0}`$ to be integral by the term formula. Multiply it on the right by the integral matrix $`k_0`$ and set $`w=(y_f^{-1}Y_f k_0,1)`$. This is a pair of finite unitary elements. If $`e_b=\binom 10`$, the resulting frame is $`L^{-1}\mathrm{diag}(w)e_b`$. This frame and $`e_b`$ are integral and orthonormal for the finite identity form. The stable unramified hypothesis in the Weil data allows [integral unitary transitivity on orthonormal frames over the finite adeles](grh_witt_ohat_of_orthonormal.md) to give $`k_1\in K_0(E,b\sqcup n)`$ carrying the first frame to $`e_b`$. Then $`k_1 L^{-1}\mathrm{diag}(w)`$ fixes $`e_b`$, so the block-column criteria write it as $`\mathrm{diag}(1,m_1)`$. Thus $`\mathrm{diag}((1,m_1)w^{-1})L=k_1`$, a contradiction. Every integrand in the inner integral is therefore zero, as required when $`\widetilde\rho(g_0)=0`$.

Integrate the inner-integral identities over $`y`$. They verify the stage hypothesis for $`F_+`$ with $`A_0=\kappa\epsilon\nu^{\mathrm{BC}}(a_0)l(\mathfrak c)\int F_-(y)\,dy`$. The output of integration in stages is $`\int F_+\,d(\beta_{\Gamma_+}\mu)=c_{\mathfrak c}\int F_-(y)\,dy`$. This proves the required coefficient equality in the first case.

For the second case, the vanishing clause of the term formulas makes the small coefficient zero. Indeed every Gram matrix $`A^*J_{t',\mathbb A}A`$ of a $`b\times b`$ adelic matrix is represented by $`t'`$ by taking $`C_\tau=A_\tau`$ at each infinite place, as in the archimedean evaluation of the adelic Gram matrix. If the support alternative holds, the same vanishing clause applied to the large term makes its coefficient zero. Under the sign alternative, apply [the vanishing of central coefficients when the residual space is not negative enough](grh_gap_centre_coeff_eq_zero_of_not_negative.md) to the large term. The target has a positive coordinate furnished by $`s(i)=1`$, and its number of negative coordinates is $`k+\#s^{-1}(-1)`$, the number of indices with sign $`-1`$, because $`t'`$ is all negative. At every infinite place the weight of $`\gamma`$ satisfies

```math
d-\mu_{\mathrm{wt}}(\tau)< N-\#s^{-1}(-1),
```

since $`2\#s^{-1}(-1)\le N`$ and $`\mu_{\mathrm{wt}}(\tau)>0`$ for this split tame character. The right-hand side counts the positive coordinates of the residual space $`W_1`$, which is the bound in that vanishing theorem. The large character is $`\delta=\gamma\upsilon_{U(1)}^k`$, the index $`T`$ is invertible and fails representation by the all-negative signs, and the term formulas supply the required integrability of the terms. The large coefficient is therefore zero under this alternative as well.

The central coefficient criterion now yields vanishing of the lift on every integral standard column datum. Its defining difference identity gives the stated equality of functions for every integral parameter $`Z`$. The given rapidity and the scalar identity with the single $`C`$ complete the proof that $`(v,v')`$ is a standard exchange.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LowRankIdentity.lean#L111-L205)

```lean
/-- `StdExchange` holds for X, V′ ⊕ W₁, V′ and ℓ = |l|²/Π(rk W₁/2) if the splittings are
adapted, rk W₁ is even, v, v′ are rapid, slices of v integrate over [U(W₁)] to ρ·l(𝔠) times
those of v′ up to the Levi factor (ρ ≥ 0, non-zero near 1), and a support or sign condition
holds. -/
lemma stdExchange_of_periods [IsBaseAdapted D₁] {σ' v v'} (l : _ → ℂ) (hn : 2 ∣ card n) {ρ :
  GInf E (t' ⊕ᵥ s) → ℝ} (h₀ : 0 ≤ ρ) (h₁ : ∀ᶠ h in nhds 1, ρ h ≠ 0) (hv : IsRapidDatum v) (hv' :
  IsRapidDatum v') (hc : ∀ 𝔠 : SplitTameChar E μ, let γ := rankTwist 𝔠.ν⁻¹ n; ∀ h, ∃ p,
    ∀ (B : GL b _) (z : _ˣ), (det <| atRealPlace B.1 ·) = z.1 → ∀ β f x g
    y, ∫ l, thetaOnRealData W₁ (V'.sum W₁) γ (γ * β) (boxProd homSigns_sum_target f
    (namedVector W₁ W₁ (stdColDatum 𝔠.χ 1) 𝔠.readsAt)) (fromRows x 0) (g, .sum (y, l))
    (realPairWeil (card n / 2 - μ ·) 0 (1, (G.sum p).1 * h) (realSlice D (V'.sum W₁) (G.mat ((G.sum
    p).1 * h, 1)⁻¹ * fromRows (m₂ := n) B.1 0) v)) ∂W₁.quotMeasure = ρ h * l 𝔠 / (𝔠.ν.baseChange.1
    (z.map (.inl ..)) * √(ideleAbs (z.map (.inl ..))) ^ card n) * thetaOnRealData W₁ V' γ β f x (g,
    y) (realSlice D V' B v')) (hz : (∀ x, realSlice D (V'.sum W₁) x v ≠ 0 → RepresentedBy t'
  (xᴴ * stdForm E (t' ⊕ᵥ s) * x)) ∨ t' = -1 ∧ ∃ i, s i = 1 ∧ 2 * negCount s ≤ card n) :
  StdExchange X (V'.sum W₁) V' μ σ' v v' fun 𝔠 ↦ ‖l 𝔠‖ ^ 2 / lValueProdInt 𝔠 (card n / 2) := by
  obtain ⟨R, hR, H⟩ :=
    exists_integral_stages_eq_mul W₁.Γ volume volume volume _ G.isClosedEmbedding_sum (fun
    g ↦ ite (∃ l, U.blockSumOne l * g.2 ∈ Kf ..) (ρ g.1) 0) (by bound) ((h₁.prod_nhds
    (isOpen_Kf.mem_nhds (one_mem _))).mono fun _ ⟨_, _⟩ ↦ by rwa [ite_eq_left ⟨1, by simpa⟩])
  let a := (scaleIdele E • V'.x).det
  let κ : ℂ := vacuumFactor (isAdapted_homSource D (V'.sum W₁)) / vacuumFactor
    (isAdapted_homSource D V') * √(ideleAbs a) ^ card n
  use hv, hv', ‖R * κ‖⁻¹ ^ 2, fun 𝔠 ↦ ?_
  obtain ⟨r, ⟨_, N⟩, ε, _, P⟩ := 𝔠.readsAt, hn,
    (adaptedFrame 𝔠.readsAt D).exists_stdRowDatum_eq_stdDatum (χ := 𝔠.χ) σ'
  obtain ⟨r', L, _, _, h, K⟩ := r.star, (adaptedFrame r D).blocks_spec.1, exists_isEquivariantLift X
    (V'.sum W₁) V' 𝔠 σ' (D.card_eq ▸ by omega) hv hv' (R * (κ * ε * 𝔠.ν.baseChange.1 a * l 𝔠))
  obtain ⟨S', S, e⟩ := (stdColDatum_mem_schwartzBruhat 𝔠.χ L).transpose_mem_schwartzBruhat,
    K (stdColDatum_mem_schwartzBruhat _ L).1 (isPartner_stdRowDatum_stdColDatum _ L)
  refine ⟨_, by simp [*, D.card_eq, field]; clear * -; grind [lValueProdInt_pos], fun _ i ↦
    sub_eq_zero.1 ((K (stdColDatum_mem_schwartzBruhat _ i).1 (isPartner_stdRowDatum_stdColDatum _
    i)).2 ▸ h.apply_stdColDatum_eq_zero D D₁ V' (fun _ c z q g t ↦ .trans (by
    simpa [e] using! (centreCoeff_sub
      (r.isTargetBounded hv (stdRowDatum_mem ..)).isAutFunction_thetaIntegral (r'.isTargetBounded
      hv' S').isAutFunction_thetaIntegral _ 1).2 ..) (sub_eq_zero.2 ?_)) S σ' i)⟩
  obtain ⟨⟨⟨i, O⟩, Z⟩, ⟨⟨i', O'⟩, Z'⟩, ⟨Y, k, hk, ⟨⟩, u, ⟨⟩⟩ | ⟨d, T⟩⟩ := thetaTerm_stdDatum_spec _
    D (V'.sum W₁) r _ _ ε 1 (stdRowDatum_mem ..) (by simpa) hv (rankTwist_eq_mul_of_splitting D) c z
    q g, thetaTerm_stdDatum_spec _ D V' r' _ _ 1 (fromRows 1 0) S' (funext fun y ↦ if_congr
    forall_comm (by rw [← det_transpose]; simp [adaptedFrame, lCoord, stdForm]; congr with; simp;
                    rfl) rfl) hv' (rankTwist_eq_mul_of_splitting D) c z q g, t
  specialize O (fromRows 1 0) (fromRows V'.x.2 0) (fromRows Y 0) (by simp [sum]) (by simp)
  obtain ⟨⟨v, I, H₂⟩, -, -, J⟩ := D.centreCoeff_eq_integral_stabilizer i (x₀ :=
    fromRows 1 0) (by simp) (S := W₁.Γ.map (G.sum.comp (.inr ..))) fun _ ↦
    .symm ((exists_congr fun γ ↦ and_congr_left' (.trans (by simp [entrywise]) (U.mem_range_sum rfl
    (g := γ).2 V'.isUnit_J).symm)).trans (by simp [Γ, sum_ratEmbed, -Subtype.exists])),
    D.centreCoeff_eq_integral_stabilizer i' (x₀ := 1) (by simp) (S := ⊥) (by simp [eq_comm])
  simp only [mul_one, conjTranspose_one, one_mul, quotMeasure_bot, Splitting.thetaTerm] at *
  erw [J, mul_assoc R, ← H _ (by fun_prop) v I _ fun ⟨h, l⟩ ↦ ?_, ← H₂]; simp; rfl
  split_ifs with hl
  obtain ⟨⟨⟨p, q⟩, hc⟩, ⟨l, m⟩, hl⟩ := hc 𝔠 h, hl; use ((p.1, l), q.1, m)
  simp_rw [← integral_const_mul]; congr with y
  let B := y⁻¹.toUnitary * Y
  let x := y.2⁻¹ * Y.map (.snd ..)
  conv_lhs => enter [2, l']; rw [show (_, _ * _) = ((_ : G ..), G.sum (y, l') * (_, 1)) * (1, 1, _)
    by simp [mul_assoc]; trivial, ← rep_apply_apply, pairWeil_stdRowDatum_eq_self σ' L ‹_›,
    O, show _ * Matrix.map _ _ =
    fromRows x 0 by simp [G.sum, U.sum, x], (by simp : IsIntMatrix .. ↔ IsIntMatrix (Ô E) x.1)]
  simp_rw [O' 1 _ Y rfl (by simp), show _ * Y.1.map snd = x by rfl, integral_const_mul]
  split_ifs with i
  have o : x.det ∈ _ := coe_idelesUnitOff_empty.ge ⟨i.det_mem, ((mul_mem_cancel_right hk).1
    (mem_Kf (g :=
    ⟨x * k, by simp [x, mul_assoc, mul_mem, u]⟩).2 (i.mul hk.isIntMatrix))).isIntMatrix_inv.det_mem⟩
  rw [(_ : namedVector .. = (ε * invOnUnits 𝔠.χ (evalPlaces _ x.det)) • _), (_ : namedVector .. =
    invOnUnits 𝔠.χ (evalPlaces _ (star x.det)) • _), rankTwist_eq_mul_of_splitting D]
  conv in (thetaOnRealData ..) _ => rw [thetaOnRealData, ← mul_one g, ← mk_mul_mk]; simp [↓map_mul,
    ← map_inv, pairWeil_integrated_right, -θ_apply]
  erw [integral_const_mul, hc B (B.det.map (.fst ..)) (funext (evalInf · |>.map_det _)).symm,
    ← mul_inv_eq_of_eq_mul (_ : B.det = .map _ _ * finIdeleIncl x.det)]
  simp [thetaOnRealData, HeckeChar.finPart, ↓← eq_of_div_eq_one (𝔠.invOnUnits_mul_div_star o),
    rankTwist, pairWeil, AutChar.spaceChar, (congr(𝔠.ν.1 ⟨_ *
    $(star_star _), _⟩) : 𝔠.ν.baseChange.1 (Unitary.toUnits _) = 𝔠.ν.1 (_ * _)), (Units.ext rfl :
    y.toUnitary.1.det = Unitary.toUnits y.det), ideleAbs_eq_one_of_mem_unitary, κ, N, B, G.mat,
    (ideleAbs_eq_prod_of_v_eq_one (mem_idelesUnitOff.1 o · id) : ideleAbs (finIdeleIncl x.det) = _)]
  field (disch := simp)
  ext : 2 <;> simp; exact ((RingHom.snd ..).map_det B.1).trans congr(det $Matrix.map_mul)
  on_goal 3 => rw [boxProd_name _ r.1 (Ψ := boxIndicator _ 𝔠.S) (hΨ' :=
    r.isSchwartzBruhat (stdColDatum_mem_schwartzBruhat _ .one)) rfl]
  rw [name_boxIndicator r.1, projOn_vacElem, ← projOn_vacElem, ← name_boxIndicator r'.1]
  iterate 2 rw [smul_name, namedVector]; congr with; swap
  simp [r'.mem_iff, -RingHom.coe_comp]
  erw [← RingHom.map_det]; rfl
  simp [← r.mem_iff, stdColDatum, ← ite_and, mul_assoc]
  erw [← fromBlocks_toBlocks (fromCols _ _), det_fromBlocks_zero₂₁', ← (evalPlaces _).map_det x.1]
  exact if_ctx_congr and_comm (congrArg _ <| invOnUnits_mul (evalPlaces_mem_O _ i.det_mem) <|
    IsIntMatrix.det_mem ·.1) (by simp)
  ring
  use 1; conv_lhs => enter [2, y, 2, _]; rw [O, ite_eq_right fun i ↦ hl
    (let w := ((y.2⁻¹ * ⟨_, u⟩ :), (1 : U 1))
    (witt_Ohat_of_orthonormal (congr($((l⁻¹ * U.blockSumOne w).2).toBlocks₁₁).trans
      (by simp [← fromBlocks_one'])) (by simp) (by simpa [w, G.sum, U.sum,
      ← fromCols_fromRows_eq_fromBlocks] using i.mul hk.isIntMatrix) (by
    simp [ite_mem])).elim fun k ⟨_, e⟩ ↦ ((U.mem_range_sum fromBlocks_one' (g := k * _).2
    isUnit_one).2 e).elim fun m f ↦ ⟨(1, m) / w, by simpa [↓map_div, f, ← mul_assoc]⟩)]
  simp [↓zero_mul]
  erw [hz.elim (Z _ _ T) fun ⟨e, _, a, l⟩ ↦ centreCoeff_eq_zero_of_not_negative (.inr _)
    (by simp [N]; linarith [negCount_neg_add s, 𝔠.weight_pos ·]) a (by simp [e])
    (rankTwist_eq_mul_of_splitting D) d (e ▸ T) i, Z' _ _ T fun _ _ ↦ (⟨_, gram_map_real _ ·⟩),
    mul_zero]
```
