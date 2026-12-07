---
type: lemma
title: "A rapid datum with a common nonzero equal-rank theta ratio"
status: draft
source:
  kind: note
depends_on: [grh_exchange_of_partners, grh_l_value_prod_int_pos, grh_exists_is_base_adapted, grh_exists_std_exchange_removing_planes, grh_std_exchange_of_periods, grh_map_eq_integral, grh_theta_on_real_data_box_prod_eq_mul, grh_theta_large_eq_apply_one_of_even_rank, grh_is_rapid_datum_integral, grh_lintegral_weighted_norm_smul_le, grh_weighted_norm_smul, grh_weighted_norm_real_heis_op_le, grh_is_rapid_datum_slice, grh_weighted_norm_real_weil_le, grh_theta_large_move, grh_exists_eq_move, grh_is_partner_std_row_datum_std_col_datum, grh_std_col_datum_mem_schwartz_bruhat, lib_adelic_finite_volume, grh_mem_rapid_functions, grh_is_theta_functional_raw_theta, grh_is_rapid_datum_vac_vector, grh_integral_lift_eq_integral_descent, grh_is_ortho_integral_hyp_space, grh_vac_elem_apply_eq_prod_line_theta, grh_pair_weil_apply, grh_adelic_cutoff_finite_volume_level, grh_name_box_indicator, grh_proj_on_vac_elem, grh_is_finite_measure_quot_measure, grh_is_int_matrix_one, grh_is_unit_iff_residue_at_ne_zero, grh_star_norm_neg_one_mul_self, grh_is_integral_unit_iff_v_eq_one]
uses_definitions: [grh_is_rapid_datum, grh_split_tame_char, grh_equal_rank_theta_ratio, grh_hyp_sum, grh_std_space_2, grh_integrated, grh_real_pair_weil, grh_l_value_prod_int, grh_remove_planes, grh_theta_integral, grh_real_slice, grh_pair_weil, grh_theta_on_real_data, grh_heisenberg_rep, grh_std_row_datum, grh_std_col_datum, grh_weighted_norm, grh_det_vector_fn, grh_pair_theta_ker, grh_weil_data, grh_space_2, grh_theta_large, grh_rapid_functions, grh_is_theta_functional, grh_pair_char, grh_space_neg, grh_det_vectors, grh_std_exchange, grh_is_partner, grh_space_hom, grh_neg_count, grh_is_base_adapted, grh_space_quot_measure, grh_vacuum_fn, grh_name, grh_fock_space, grh_is_vacuum_heis_op, grh_local_datum, grh_norm_neg_one_idele, grh_proj_on, grh_raw_theta, grh_real_box_prod, grh_real_coord_sum, grh_real_measure, grh_space_omega, grh_splitting_comp, grh_is_int_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_equalRankThetaRatio_value"
  module: "New.Exchange.EqualRankValue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/EqualRankValue.lean"
  lines: "160-209"
  statement_hash: "2dfc727903bc"
  proof_hash: "fd23a096d5ab"
---

## Statement

Let $`E`$ be a field equipped with a CM type and Weil data $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign function, and let $`W`$ be a Hermitian space over $`E`$ with index set $`n`$, signs $`s`$, and the specified adelic frame. Write $`q=\#\{i\in n:s(i)=-1\}`$ and let $`\mu:V^{\infty}(E)\to\mathbb Z`$. Suppose $`k\in\mathbb N`$ satisfies $`\#n=2k+2q`$ and $`k\le\mu(w)`$ at every infinite place $`w`$, with $`k`$ viewed as an integer in this inequality.

Put $`S=\mathbb H\perp W`$, where $`\mathbb H`$ is the hyperbolic plane used in the sum $`\mathbb H_1\oplus W`$. There exist a rapid real Fock datum $`v`$ for $`(S,S)`$ and a real number $`C\ne0`$ such that, for every $`\mathfrak c\in\mathrm{STC}(E,\mu)`$,

```math
R_S(\mathfrak c,v):=\frac{|\theta_{\mathrm{large}}(S,S,\mathfrak c,v,\Phi_{\mathfrak c})(1)|^2}{\Pi_{\mathfrak c}(\mathrm{rk}S/2)}=C.
```

Here $`\theta_{\mathrm{large}}`$ is the large theta integral. Its two characters are both $`\nu_{\mathfrak c}^{-1}\upsilon^{\lfloor\mathrm{rk}S/2\rfloor}`$. The finite datum $`\Phi_{\mathfrak c}`$ is the standard column datum at the identity matrix. It is $`\chi_{\mathfrak c}(\det M)^{-1}`$ on the invertible integral matrices over the product of local integer rings at the finite place set of $`\mathfrak c`$, and zero elsewhere. The denominator is the integer-indexed normalization $`\Pi_{\mathfrak c}(e)`$ of [Definition A.232](../definitions/grh_l_value_prod_int.md), with integer argument $`e=\mathrm{rk}S/2=k+q+1`$. Rapidity means that all the weighted Fock norms $`\|v\|_{(N)}`$ are finite.

## Proof

Let $`J=I_\bullet(E,\{i\in\mathbb N:i<2k\})`$ and $`Z=I_\bullet(E,\varnothing)`$, with $`I_\bullet`$ as in [Definition A.121](../definitions/grh_std_space_2.md). By [Existence of a base-adapted hyperbolic splitting with prescribed signs](grh_exists_is_base_adapted.md), there is a framed space $`X`$ with index set $`n`$ and signs $`s`$ and a base-adapted splitting $`A`$ over $`J`$ with $`q`$ planes. The rank and negative-sign conditions for this application are $`\#n=2k+2q`$ and $`q=q+0`$. Put $`Y=\mathbb H_1\oplus X`$, let $`P`$ be its tautological splitting over $`X`$, and put $`Q=P\circ A`$.

For a splitting $`T`$, write $`M_T`$ for the matrix of its framed columns in the order $`(L,K,\iota)`$. For the tautological splitting of $`\mathbb H_p\oplus V`$ over $`V`$, the coordinate inclusions in [The tautological splitting of the sum of hyperbolic planes and a pointed Hermitian space](../definitions/grh_remove_planes.md) give $`M_T=\mathrm{diag}(x_{\mathbb H_p}^{-1},I_V)`$. The inverse hyperbolic frame in [Definition A.280](../definitions/grh_hyp_sum.md) is unitary at infinity for the ordinary Hermitian inner product. Its entries at the finite adeles are integral because $`c`$, $`\epsilon`$, and their conjugates are integral. Thus $`P`$ is base-adapted by [Definition A.279](../definitions/grh_is_base_adapted.md). By [Composition of Hermitian Space Splittings](../definitions/grh_splitting_comp.md), up to column permutation $`M_Q=M_P\mathrm{diag}(I_2,M_A)`$. Both factors are unitary at infinity and integral at the finite places, so $`Q`$ is base-adapted, with $`q+1`$ planes. The ranks of $`J`$ and $`Y`$ are even, and $`Y`$ has $`q+1`$ negative signs and at least one positive sign.

Every real vacuum is rapid because the Gaussian times any power of $`1+\|z\|_\infty`$ is integrable in the normalized real measure. If one of $`U,V`$ has rank zero, the Hom model has one point. By [The vacuum function on adelic vectors](../definitions/grh_vacuum_fn.md), the adelic vacuum has value $`1`$ there. In [The naming map from finite adelic functions to operators on the Weil model](../definitions/grh_name.md), the Schrödinger combination sends $`a\delta_0`$ to the constant $`a`$, so its generalized inverse sends the finite input $`1`$ to $`\delta_0`$. In the [Finite-place averaging operator](../definitions/grh_proj_on.md), the normalized integral is translation by $`0`$ with phase $`1`$ on a lattice of mass $`1`$. Thus the named vector is the adelic vacuum. In the [Local datum in the adelic Weil model of a Hom space](../definitions/grh_local_datum.md), the real action integrated against a real datum of value $`a`$ multiplies this vector by $`a`$, since the real singleton has measure $`1`$. The unitary group of the Hom space consists of the identity. Its rational-vector set agrees with that of the empty signed space, so the [Raw theta functional of a pointed Hermitian space](../definitions/grh_raw_theta.md) uses the signed-space branch with the identity operator and has vacuum value $`\tau_{U,V}=1`$ by the empty product. The unit law for [The adelic Weil representation in the vacuum model](../definitions/grh_space_omega.md) makes the untwisted Weil action on the singleton Hom model the identity operator. By [Theta kernel for a pair of adelic unitary groups](../definitions/grh_pair_theta_ker.md), the kernel with ordered characters $`(\alpha,\beta)`$ at $`(g,h)`$ is therefore $`\tau_{U,V}a\,\alpha(\det h)\beta(\det g)^{-1}`$.

Let $`m_T=\mu_T(G_T)`$ for $`T=Z,J`$, where $`\mu_T`$ is the cutoff-weighted quotient measure of [Definition A.155](../definitions/grh_space_quot_measure.md). For $`Z`$, the group and rational subgroup are singletons, so the cutoff is $`1`$ and the Haar mass is strictly positive and finite. The same applies to $`J`$ when $`k=0`$. For $`k>0`$, the framed rational subgroup $`\Gamma_J`$ is countable and discrete. Indeed, the frame of $`J`$ is the identity, and one can require a rational matrix near the identity to have each entry of its difference from the identity integral at every finite place and of modulus less than $`1`$ at every archimedean embedding. Any nonzero such entry would be an algebraic integer whose absolute field norm is strictly less than $`1`$. The standard adelic unitary group is locally compact, second countable, and Hausdorff by its finite archimedean product and countable restricted product of local groups with compact open integral subgroups. By part 3 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), a measurable cutoff exists, so the selected cutoff in [Definition A.155](../definitions/grh_space_quot_measure.md) satisfies its defining identity. If $`m_J=0`$, the selected cutoff $`\beta`$ vanishes Haar-almost everywhere. By left invariance, so does every $`\beta(\eta\,\cdot)`$ for $`\eta\in\Gamma_J`$. Countability would make their sum zero almost everywhere, contrary to $`\sum_{\eta\in\Gamma_J}\beta(\eta g)=1`$ and the nonzero Haar measure. Finiteness follows from the [finite-measure instance for the quotient measure](grh_is_finite_measure_quot_measure.md). Hence $`m_Z,m_J\in(0,\infty)`$.

First suppose $`R_Y(\mathfrak c,u)=0`$ for every $`\mathfrak c`$ and every rapid $`u`$ for $`(Y,Y)`$. The denominator is strictly positive by [Lemma A.233](grh_l_value_prod_int_pos.md). The associated large theta integral vanishes at the identity and, by [Constancy of the equal-rank theta integral in even rank](grh_theta_large_eq_apply_one_of_even_rank.md) applied to $`P`$, at every group point of $`Y`$.

Set $`b=2k`$, give $`J^-`$ the Gram matrix $`-J_J`$ and the frame $`\varepsilon_{\mathbb A}x_J`$, and put $`\widetilde Y=\mathbb H_b\oplus Y`$, using a plane index set of size $`b`$. The idele $`\varepsilon_{\mathbb A}`$ is $`1`$ at infinity and has norm $`-1`$ at the finite adeles by [The chosen idele with finite part of norm minus one](../definitions/grh_norm_neg_one_idele.md) and The chosen norm $`-1`$ element $`\varepsilon`$ of the integral finite adeles satisfies $`\bar\varepsilon\varepsilon=-1`$ in the finite adeles [↗](grh_star_norm_neg_one_mul_self.md). Thus $`J^-`$ has all signs negative and finite framed form the identity. Let $`D`$ be the tautological splitting of $`\widetilde Y`$ over $`Y`$. The preceding frame calculation makes it base-adapted. Swapping its two isotropic column blocks preserves the Gram conditions and base adaptation and gives $`D^\vee`$. Up to column permutation, the matrix of $`D^\vee\circ Q`$ is $`M_{D^\vee}\mathrm{diag}(I_{2b},M_Q)`$, so the composite is base-adapted.

In [Descent of standard exchange by removing hyperbolic planes](grh_exists_std_exchange_removing_planes.md), use upper and lower sources $`\widetilde Y`$ and $`J`$, upper targets $`J^-\oplus Y`$ and $`J^-`$, lower targets $`Z`$ and $`J^-`$, and splitting $`D^\vee\circ Q`$. Use the associativity and empty-summand bijections and $`\ell=0`$. The composite has $`b+q+1>0`$ planes, equal to the difference in negative-sign counts of $`J^-\oplus Y`$ and $`Z`$. The source $`J`$ has rank $`2k`$ and zero negative signs, and $`\widetilde Y`$ has rank $`2k+2(b+q+1)`$ and $`b+q+1`$ negative signs. Put $`j(w)=\max(\mu(w)-k,0)`$, viewed as a natural number. The hypothesis gives $`\mu(w)=k+j(w)`$ in $`\mathbb Z`$. These are the conditions for surjectivity on determinant vectors. The real vacuum for $`(J,Z)`$ belongs to the lower determinant-vector set by taking scalar $`1`$ and the unique matrix with no target coordinates, so that both principal determinants are empty. Choose a preimage $`u`$ in the upper determinant-vector set. In particular, $`u`$ is rapid.

Apply [Standard theta exchange from a period identity for real slices](grh_std_exchange_of_periods.md) with $`D,P,V'=J^-`$, upper data $`u,0`$, the same upper index bijection, period coefficient zero, and $`\rho\equiv1`$. Both data are rapid, and $`\rho`$ satisfies the neighborhood condition. The second sign alternative holds because $`J^-`$ is all negative, $`Y`$ has a positive sign, and $`2(q+1)\le\mathrm{rk}Y`$. For each character and infinite group point, choose the auxiliary element $`p=1`$. Fix the other arguments of the period identity except its integration variable on $`[Y]`$. Let $`\phi`$ be the slice of $`u`$ acted on by the indicated twisted real Weil operator. It is rapid by [Mixed-model slices preserve rapid Fock data](grh_is_rapid_datum_slice.md), the [Weighted norm bound for the real Weil representation](grh_weighted_norm_real_weil_le.md), and [Absolute homogeneity of the weighted Fock norm](grh_weighted_norm_smul.md).

Write $`z=(z_1,z_2)`$ in the real coordinates for $`(Y,J^-)`$ and $`(Y,Y)`$. Let $`L`$ be the bounded first-factor theta functional on real data at the fixed parameters, and let $`e_i,\varrho_i`$ be the corresponding vacua and Heisenberg actions. With the product of the normalized real measures, set

```math
w=\int \phi(z)L(\varrho_1(z_1)e_1)\,\varrho_2(z_2)e_2\,dz.
```

The vector-valued integrand is strongly measurable by continuity of the Heisenberg actions and of $`L`$, and by measurability of $`\phi`$. The Heisenberg isometry in the first factor, the [Weighted norm bound for Heisenberg translations on Fock space](grh_weighted_norm_real_heis_op_le.md) in the second, and $`\|z_2\|_\infty\le\|z\|_\infty`$ bound its order-$`N`$ weighted norm by

```math
|\phi(z)|\,\|L\|\,\|e_1\|\,\|e_2\|_{(N)}(1+\|z\|_\infty)^N.
```

This has finite integral for every $`N`$. By the [Weighted-norm bound for a Fock-space-valued function scaled by a Fock vector](grh_lintegral_weighted_norm_smul_le.md) and [Integrability and rapidity under integrated Fock moment bounds](grh_is_rapid_datum_integral.md), the integrand is Bochner integrable and $`w`$ is rapid.

For the real box product, first bound point evaluation. On each factor space and on the combined $`\mathcal F^{\mathrm{Fock}}_\varepsilon`$ [↗](../definitions/grh_fock_space.md) space, the pointwise reproducing identity, $`|\beta(a,t)|=1`$, and $`0<e(t-a)\le1`$ give

```math
|f(t)|=\left|\int f(a)\beta(a,t)e(t-a)\,d\lambda(a)\right|
\le\int |f(a)|\,d\lambda(a)=\|f\|_1.
```

Thus $`\mathrm{ev}_t`$ is a bounded complex-linear functional on each Fock space with its $`L^1`$ norm. By [Scaled Lebesgue measure on a finite product of complex planes](../definitions/grh_real_measure.md), the normalized real measure is a product in the split coordinates because Lebesgue measure and the factors $`\pi^{-|I|}`$ multiply under the coordinate split. The combined bicharacter and Gaussian also factor in these coordinates by [Orthogonal sum for a sign-compatible coordinate bijection](../definitions/grh_real_coord_sum.md).

The combined Fock space is complete in the $`L^1`$ norm. An $`L^1`$-Cauchy sequence of Fock functions is uniformly Cauchy by the point-evaluation bound and has a pointwise limit agreeing almost everywhere with its $`L^1`$ limit. The reproducing identities pass to this limit at each point since their kernels have modulus at most one. The pointwise limit therefore belongs to the Fock space.

Write $`\varrho`$ for the action on the combined space and $`e(t_1,t_2)=e_1(t_1)e_2(t_2)`$ for its vacuum. For factor vectors $`f_1,f_2`$, the orbit $`b\mapsto\varrho(0,b)e`$ is norm-continuous by the Heisenberg representation property. Its image is separable because the coordinate space is separable. Thus $`b\mapsto f_2(b)\varrho(0,b)e`$ is strongly measurable, using measurability of $`f_2`$ and continuity of scalar multiplication. Its norm is $`|f_2(b)|\|e\|_1`$ by the Heisenberg isometry, and this has finite integral because $`f_2`$ is in $`L^1(\lambda_2)`$. Hence the inner Bochner integral exists. Set

```math
A=\int f_2(b)\varrho(0,b)e\,d\lambda_2(b).
```

Apply bounded evaluation to this integral. The blockwise Heisenberg formula and the second factor's reproducing identity give

```math
A(t_1,t_2)=e_1(t_1)\int f_2(b)\beta_2(b,t_2)e_2(t_2-b)\,d\lambda_2(b)
=e_1(t_1)f_2(t_2).
```

For the outer integral, $`a\mapsto\varrho(a,0)A`$ is also norm-continuous with separable image. Thus $`a\mapsto f_1(a)\varrho(a,0)A`$ is strongly measurable, and its norm is $`|f_1(a)|\|A\|_1`$, which is integrable because $`f_1`$ is in $`L^1(\lambda_1)`$. Both integrals therefore exist as Bochner integrals in the combined Fock space. The continuity and isometry follow from [Heisenberg representation on a complex normed space](../definitions/grh_heisenberg_rep.md) and apply to these operators by [Heisenberg operator on the vacuum reproducing space](../definitions/grh_is_vacuum_heis_op.md).

Apply bounded evaluation at $`(t_1,t_2)`$ to the outer integral defining the [External product of Fock vectors under a sign-compatible coordinate split](../definitions/grh_real_box_prod.md). The action of $`\varrho(a,0)`$ evaluates $`A`$ at $`(t_1-a,t_2)`$ with phase $`\beta_1(a,t_1)`$ by [Heisenberg operator on the vacuum reproducing space](../definitions/grh_is_vacuum_heis_op.md). The first factor's reproducing identity gives

```math
(f_1\boxtimes_\infty f_2)(t_1,t_2)
=f_2(t_2)\int f_1(a)\beta_1(a,t_1)e_1(t_1-a)\,d\lambda_1(a)
=f_1(t_1)f_2(t_2).
```

Taking $`f_i=\varrho_i(z_i)e_i`$ and using the same blockwise action yields

```math
(\varrho_1(z_1)e_1)\boxtimes_\infty(\varrho_2(z_2)e_2)
=\varrho(z_1,z_2)e.
```

These are equalities of pointwise Fock functions.

Fix an integration point $`h\in G_Y`$. Let $`T_h`$ be the bounded theta functional on combined real data in the period integrand, and $`K_h`$ the bounded $`(Y,Y)`$ kernel functional at $`(g,h)`$ with the named finite vector of $`\Phi_{\mathfrak c}`$ and both character slots equal to the source-rank twist for $`Y`$. The required boundedness is given by [Theta functional on the real data of a Hermitian pair](../definitions/grh_theta_on_real_data.md). The [Integral formula for bounded linear maps on the vacuum reproducing space](grh_map_eq_integral.md) expresses $`T_h(\phi)`$ as the integral of $`\phi(z)T_h(\varrho(z_1,z_2)e)`$. The identity for translated vacua and the [Factorization of the theta term at the block matrix with zero lower block](grh_theta_on_real_data_box_prod_eq_mul.md) give

```math
T_h(\varrho(z_1,z_2)e)
=L(\varrho_1(z_1)e_1)K_h(\varrho_2(z_2)e_2).
```

Since $`K_h`$ is bounded and complex-linear, applying it to the Bochner integral defining $`w`$ gives $`T_h(\phi)=K_h(w)`$.

The left period therefore equals the large theta integral of $`w`$ at $`g`$, which vanishes by the case assumption and even-rank constancy. The right period is zero by its coefficient. This gives the upper standard exchange with $`\ell=0`$. Plane removal gives the lower exchange with first datum the vacuum for $`(J,Z)`$ and second datum zero by linearity of the slice. For each $`\mathfrak c`$, specialize the lower identity of [Standard theta exchange for a pair of rapid Fock vectors](../definitions/grh_std_exchange.md) to the integral identity parameter under the empty-summand identification and evaluate at the group identity. Integrality is given by [The identity matrix has entries in every subring](grh_is_int_matrix_one.md). The [Standard row datum](../definitions/grh_std_row_datum.md) is $`1`$ on the empty matrix, so the large side is $`m_Z\tau_{J,Z}`$. The small side is zero since its real datum is zero. As $`m_Z\tau_{J,Z}\ne0`$, there can be no such $`\mathfrak c`$. In this case the rapid vacuum for $`(S,S)`$ and $`C=1`$ satisfy the universal equality.

In the other case, choose $`\mathfrak c_1`$ and a rapid $`v_1`$ with $`R_Y(\mathfrak c_1,v_1)\ne0`$. Apply [Lemma A.471](grh_exchange_of_partners.md) twice using $`Q`$ and $`v_1`$, first with $`(U,V)=(Z,J)`$ and the vacuum for $`(Z,J)`$, then with $`(U,V)=(J,Z)`$ and the first rapid output $`y`$ for $`(J,J)`$. The index identifications are the empty left and right sum bijections. The plane set for $`Q`$ is nonempty, the source $`J`$ has even rank, and the negative-sign condition reads $`q+1=(q+1)+0+0`$. The resulting real constants $`B,D_0`$ and rapid data $`y,x`$ are independent of $`\mathfrak c`$, with $`x`$ the output for $`(J,Z)`$. For fixed $`\mathfrak c`$, put $`R=R_Y(\mathfrak c,v_1)`$. The corresponding coefficients satisfy

```math
B|b_{\mathfrak c}|^2=\Pi_{\mathfrak c}(k)R,\qquad
D_0|d_{\mathfrak c}|^2=\Pi_{\mathfrak c}(-k)R.
```

The indices $`k`$ and $`-k`$ are the values of $`\mathrm{rk}V-\mathrm{rk}J/2`$ in the two applications.

In the first application take the standard partners for the empty row parameter, and in the second take those for the identity parameter. The first column datum is locally constant on the singleton. For the second, let $`P_{\mathfrak c}`$ be the place set and write $`F=\prod_{w\in P_{\mathfrak c}}E_w`$ and $`O=\prod_{w\in P_{\mathfrak c}}\mathcal O_{E_w}`$. This finite product is semilocal with normalized product Haar measure and topologically nilpotent unit $`\varpi=(\varpi_w)_w`$ given by local uniformizers. The valuation-pair condition holds by choosing the idempotent in each factor so that $`a-e(a-b)`$ selects the generator of the larger of the two principal ideals. Reduction $`\pi:O\to R_0=\prod_w k_w`$ is onto with kernel $`\varpi O`$. Let $`\eta(\xi)=\prod_w\psi_w(\xi_w)^{-1}`$ on $`R_0^\times`$ and zero elsewhere. For $`a\in O^\times`$, insert $`a`$ as an idele with components $`1`$ away from $`P_{\mathfrak c}`$. The norm-one idele $`a/\bar a`$ has infinite component $`1`$ and integral-unit finite components. Since $`P_{\mathfrak c}\cap\overline{P_{\mathfrak c}}=\varnothing`$, its components on $`P_{\mathfrak c}`$ are those of $`a`$. The weight law therefore gives $`\chi_{\mathfrak c}(a)=\prod_w\psi_w(\pi(a)_w)`$. For $`a\in O\setminus O^\times`$, $`\pi(a)`$ has a zero component by [Lemma A.222](grh_is_unit_iff_residue_at_ne_zero.md). Thus $`\eta\circ\pi`$ is the reciprocal of $`\chi_{\mathfrak c}`$ on integral units, extended by zero. For $`0\ne\xi\in R_0`$, choose $`w`$ with $`\xi_w\ne0`$ and $`u_w\in k_w^\times`$ with $`\psi_w(u_w)\ne1`$. Taking $`d_w=(u_w-1)/\xi_w`$ and $`d_{w'}=0`$ for $`w'\ne w`$ gives $`\eta(1+d\xi)=\psi_w(u_w)^{-1}\notin\{0,1\}`$. This verifies primitivity, so the standard column datum is locally constant by [The standard column datum is a Schwartz–Bruhat function on the full matrix space with support in the left-invertible matrix locus](grh_std_col_datum_mem_schwartz_bruhat.md). The two pairs are partners by [The standard row and column data are partners](grh_is_partner_std_row_datum_std_col_datum.md). By the row and column formulas, the square datum in both exchanges is $`\Phi_{\mathfrak c}`$ in the $`J`$ coordinates and the empty datum is $`1`$.

Put $`\gamma=\nu_{\mathfrak c}^{-1}\upsilon_{U(1)}^k`$, and let $`K_y(g,h)`$ be the $`(J,J)`$ kernel with characters $`(\gamma,\gamma)`$ and inputs $`y,\Phi_{\mathfrak c}`$. In the first exchange the left kernel initially has characters $`(\gamma,1)`$, and the rank-zero right side contributes $`\gamma(\det g)`$. Multiplying by $`\gamma(\det g)^{-1}`$ changes the left kernel to $`K_y`$, giving

```math
\int_{[J]}K_y(g,h)\,dh=b_{\mathfrak c}m_Z\tau_{Z,J}.
```

In the second exchange let $`a=(I_{\mathrm{Hom}(J,Z)}^{\mathrm{int}}(x)\varphi^\circ_{\mathrm{Hom}(J,Z)})(0)`$ be the pointwise vacuum-model coefficient after integration. It is independent of $`\mathfrak c`$ since the finite input on the singleton is $`1`$. The target determinant on the rank-zero side is $`1`$, giving

```math
m_Z\tau_{J,Z}a=d_{\mathfrak c}\int_{[J]}K_y(h,g)\,dh.
```

Both identities hold for all $`g\in G_J`$ by the partner identity in [Lemma A.471](grh_exchange_of_partners.md) and the ordered character formula in [Determinant character of a pair of adelic unitary groups](../definitions/grh_pair_char.md).

To interchange the integrals, the positive signs of $`J`$ make its infinite unitary factor compact. For $`k>0`$, the standard integral subgroup $`K_f`$ is compact open by the restricted-product topology, so it is a level subgroup. Part 6 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) gives finitely many representatives $`r_i`$ for $`\Gamma_{J,f}\backslash G_{J,f}/K_f`$. A finite-component translation by $`\Gamma_{J,f}`$ into some $`r_iK_f`$ lifts to a translation by $`\Gamma_J`$, with the infinite component still in $`G_{J,\infty}`$. Thus $`G_{J,\infty}\times\bigcup_i r_iK_f`$ is compact and meets every left $`\Gamma_J`$-orbit. For $`k=0`$, the group itself is a singleton. By [Theta kernel for a pair of adelic unitary groups](../definitions/grh_pair_theta_ker.md), the kernel is continuous and invariant under rational left translation separately in each variable. Its absolute value is therefore bounded by its supremum on the square of this compact set. Since $`m_J<\infty`$, it is integrable for $`\mu_J\otimes\mu_J`$, and Fubini equates the two iterated integrals. Integrating the second identity in $`g`$ and substituting the first gives

```math
m_Zm_J\tau_{J,Z}a=d_{\mathfrak c}b_{\mathfrak c}m_Zm_J\tau_{Z,J}.
```

Cancel the positive masses and use $`|\tau_{J,Z}|=|\tau_{Z,J}|=1`$ to get $`|a|=|b_{\mathfrak c}d_{\mathfrak c}|`$. The ratio in [Definition A.232](../definitions/grh_l_value_prod_int.md) and positivity from [Lemma A.233](grh_l_value_prod_int_pos.md) give $`\Pi_{\mathfrak c}(k)\Pi_{\mathfrak c}(-k)=1`$. Multiplying the coefficient equalities yields

```math
R_Y(\mathfrak c,v_1)^2=BD_0|a|^2.
```

Each $`R_Y(\mathfrak c,v_1)`$ is nonnegative, so they all equal $`R_Y(\mathfrak c_1,v_1)`$.

Finally, $`S`$ and $`Y`$ have identical frame index sets and signs, so they have the same real Fock model. The primitive $`5040`$th root in the Weil data permits the application of [Landherr's theorem for Hermitian spaces with adelic points](grh_exists_eq_move.md) to $`(Y,S)`$. The resulting rational isometry and adelic unitary element give the frame relation required by the [Transformation of the theta integral under a change of adelic frames](grh_theta_large_move.md), used with $`(S,S)`$ and $`(Y,Y)`$. Thus the large theta value at $`1`$ for $`S`$ is a unit-modulus multiple of the value at a translated group point for $`Y`$, with the same real and finite inputs. By even-rank constancy for $`P`$, the latter equals its value at $`1`$. The equal ranks give the same denominator. Hence $`R_S(\mathfrak c,v_1)=R_Y(\mathfrak c,v_1)`$ for all $`\mathfrak c`$. Take $`v=v_1`$ and $`C=R_Y(\mathfrak c_1,v_1)\ne0`$.

*Results from the literature on which this result depends:* Finite volume of adelic quotients [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.8 and 5.7(4), §5, pp. 21–22].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/EqualRankValue.lean#L160-L209)

```lean
/-- Let W have rank n = 2k + 2q, q negative signs, and weights μ ≥ k. Some rapid v and C ≠ 0 give
|λ(v)|² = CΠ(n/2+1) on ℍ ⊕ W for all tame characters of weight μ (`equalRankThetaRatio`,
`lValueProdInt`). -/
lemma exists_equalRankThetaRatio_value k (hk : card n = 2 * k + 2 * negCount s) (hm : ∀ v, k ≤
  μ v) : ∃ v, IsRapidDatum v ∧
  ∃ C ≠ 0, ∀ 𝔠 : SplitTameChar E μ, equalRankThetaRatio (hypSum Unit W) 𝔠 v = C := by
  let J := stdSpace E (Fin (2 * k))
  obtain ⟨X, A, _⟩ := exists_isBaseAdapted (Fin _) J s (by simpa) (by simp)
  let Y := hypSum Unit X
  let P := removePlanes Unit X
  let Q := P.comp A
  let Z := stdSpace E Empty
  obtain ⟨o, h₀ | ⟨_, v₁, r₁, h⟩⟩ := (J.isAutomorphic_const 1).mem_rapidFunctions,
    em' (∃ 𝔠 v, IsRapidDatum v ∧ equalRankThetaRatio Y 𝔠 v ≠ 0)
  simp [equalRankThetaRatio, ne_of_gt, -thetaIntegral] at h₀
  refine (exists_stdExchange_removing_planes J.neg _ ((removePlanes _ Y).symm.comp Q) μ k
    (μ · - k |>.toNat) Z (sumEmpty ..) (sumAssoc ..).symm ?_ ?_).rec fun f ⟨K, a⟩ ↦
    (a ?_ ?_ ?_ ⟨isRapidDatum_vacVector, 1, 0, ?_⟩).rec fun v ⟨⟨r, _⟩, a⟩ ↦ (a ▸ K _ 0 <|
    stdExchange_of_periods _ (removePlanes _ Y) P _ 0 ?q zero_le_one ?_ r ?_ (fun 𝔠 _ ↦ ⟨1, by
    simp_intro .. [realSlice]; exact And.elim (fun i R ↦ .trans (by
      congr with
      rw [IsVacuum.map_eq_integral]
      convert! (θ _ ∘L (pairWeil ..) _ ∘L (integrated _).flip _).integral_comp_comm i
      rw [map_smul, map_smul]
      convert! congrArg _ (thetaOnRealData_boxProd_eq_mul ..)
      erw [← heisOp_tmul, tmul_vacElem]) ((thetaLarge_eq_apply_one_of_even_rank P _ ?q R _).trans
      (h₀ _ _ R))) (isRapidDatum_integral (by fun_prop) fun _ ↦ (eq_top_mono
      (lintegral_weightedNorm_smul_le fun y ↦ by grw [weightedNorm_smul, weightedNorm_realHeisOp_le,
      ← ofReal_norm, (thetaOnRealData ..).le_opNorm, Heisenberg.Rep.norm_map,
      (enorm_le_iff_norm_le.2 (pi_norm_comp_le y _) : ‖Prod.snd _‖ₑ ≤ _), mul_comm, mul_rotate])).mt
      (by simp [mul_eq_top, isRapidDatum_vacVector _, realPairWeil, weightedNorm_smul,
      isRapidDatum_slice _ _ r _, (eq_top_mono (weightedNorm_realWeil_le ..)).mt]))⟩) ?_).2.2.rec
    fun _ K ↦ ⟨_, isRapidDatum_vacVector, 1, ?_,
    fun 𝔠 ↦ by simpa [↓isIntegralUnit_iff_v_eq_one, univ_eq_empty, @eq_one (G ..),
    (id rfl : stdRowDatum (sumEmpty ..) _ 1 _ = stdColDatum _ 1 1)] using
    (K 𝔠).choose_spec.2 _ .one⟩ <;> simp +arith [IsRapidDatum, weightedNorm, detVectorFn, *]
  choose B y r b hb K using exchange_of_partners Z μ Q J (emptySum ..) r₁ isRapidDatum_vacVector
  choose C x _ c hc H using exchange_of_partners J μ Q Z (sumEmpty ..) r₁ r
  refine have F 𝔠 : equalRankThetaRatio Y 𝔠 v₁ ^ 2 =
      B * C * ‖integrated _ x (J.hom Z).vacElem 0‖ ^ 2 := ?_
    ⟨_, r₁, _, h, fun 𝔠 ↦ by rw [← sq_eq_sq₀, F, ← F 𝔠, equalRankThetaRatio,
      (thetaLarge_move _ _ _ Y _ _ (exists_eq_move
      ..).choose_spec.choose_spec.2.1 𝔠).choose_spec, thetaLarge_eq_apply_one_of_even_rank P] <;>
      simp [Y, *, equalRankThetaRatio, div_nonneg, _root_.le_of_lt, -thetaIntegral]⟩
  have T α φ := (pairThetaKer _ _ α α).integral_lift_eq_integral_descent (φ := φ) o o
  specialize K 𝔠 (stdColDatum _ 1) _ (.of_discrete _)
    (isPartner_stdRowDatum_stdColDatum _ (s := 0) nofun)
  have := congr(‖∫ g, $(H 𝔠 (fun _ ↦ stdColDatum _ 1 1) _ (stdColDatum_mem_schwartzBruhat _ .one).1
    (isPartner_stdRowDatum_stdColDatum _ IsIntMatrix.one) g) ∂J.quotMeasure‖)
  simp [↓isIntegralUnit_iff_v_eq_one, ↓IsIntMatrix.one, IsIntMatrix, lift, field, univ_eq_empty,
    @eq_one (G ..), mul_right_comm _ _⁻¹] at T K this
  simp [*, field] at *
  rw [this]; clear * - hc hb; grind [lValueProdInt, lValueProdInt_pos]
```
