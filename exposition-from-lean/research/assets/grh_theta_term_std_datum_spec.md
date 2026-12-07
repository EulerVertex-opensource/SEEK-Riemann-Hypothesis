---
type: lemma
title: "Theta kernel terms and central Fourier vanishing for a standard local datum"
status: draft
source:
  kind: note
depends_on: [grh_is_adapted_hom_source, grh_reads_at_is_schwartz_bruhat, grh_mat_preserves_std_form, grh_gram_at_point_eq_map, grh_source_term_local_datum, grh_gap_has_integrable_terms_integrated_name, grh_gap_source_term_radical_elt, grh_gap_centre_coeff_integral_eq_tsum, grh_gap_source_term_levi]
uses_definitions: [grh_reads_at_2, grh_adapted_frame, grh_is_rapid_datum, grh_upsilon_u1, grh_local_datum, grh_a, grh_to_adele_2, grh_scale_idele, grh_std_add_char, grh_vacuum_factor, grh_theta_on_real_data, grh_named_vector, grh_std_form_2, grh_real_slice, grh_represented_by, grh_theta_integral, grh_std_datum, grh_coord_matrix, grh_g_mat, grh_g_of_mat, grh_splitting_levi, grh_rat_map, grh_weil_data, grh_space_2, grh_splitting, grh_is_base_adapted, grh_theta_term, grh_pair_weil, grh_space_quot_measure, grh_quot_mean, grh_loc_prod_2, grh_space_char, grh_adapted_hom_basis, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaTerm_stdDatum_spec"
  module: "New.Exchange.LowRankIdentity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LowRankIdentity.lean"
  lines: "27-61"
  statement_hash: "ee1e42ab54bd"
  proof_hash: "2b60b58a9cb5"
---

## Statement

Let $`E`$ be a CM number field with a CM type and the fixed [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A=\mathbb A_E`$, $`\mathbb A_f=\mathbb A_{E,f}`$, and $`\widehat{\mathcal O}_E\subseteq\mathbb A_f`$ for the integral finite adeles. Write $`M_{\mathbb A}`$ for the entrywise diagonal image of a matrix over $`E`$, $`M_f`$ for the finite component of an adelic matrix, and $`M_w`$ for its component at an infinite place $`w`$. Use $`\mathrm{Mat}_{i,j}(R)`$ for matrices indexed by $`i`$ in the rows and $`j`$ in the columns, and use $`*`$ for conjugate transpose.

Let $`n,a,b,m`$ be finite index sets and let $`s,t,r`$ be sign vectors on $`n,a,m`$, respectively. Write $`J_{u,\mathbb A}`$ for the [standard adelic form](../definitions/grh_std_form_2.md) with component $`\mathrm{diag}(u)`$ at each infinite place and identity at the finite adeles. Let $`X`$, $`W_1`$, and $`V`$ be [pointed Hermitian spaces](../definitions/grh_space_2.md) over $`E`$ with index sets and signs $`(m,r)`$, $`(n,s)`$, and $`(a,t)`$, respectively. For such a space $`H`$ with signs $`u`$, write $`J_H`$ for its matrix over $`E`$ and $`x_H`$ for its invertible adelic frame, so $`x_H^*(J_H)_{\mathbb A}x_H=J_{u,\mathbb A}`$. Write $`G(E,u)`$ for the adelic unitary group of $`J_{u,\mathbb A}`$, and identify a group element with its adelic matrix.

Let $`D`$ be a [splitting](../definitions/grh_splitting.md) of $`X`$ over $`W_1`$ with isotropic frames indexed by $`b`$. Its frames are $`k_D,l_D\in\mathrm{Mat}_{m,b}(E)`$ and $`i_D\in\mathrm{Mat}_{m,n}(E)`$. They satisfy the splitting identities $`k_D^*J_X k_D=l_D^*J_X l_D=0`$, $`l_D^*J_X k_D=1`$, $`i_D^*J_Xi_D=J_{W_1}`$, and $`i_D^*J_Xk_D=i_D^*J_Xl_D=0`$, with $`|m|=|n|+2|b|`$. Assume $`D`$ is [base-adapted](../definitions/grh_is_base_adapted.md), so its frame in standard adelic coordinates has orthonormal columns at each infinite place and integral entries at the finite adeles.

Let $`P`$ be a finite set of finite places of $`E`$, and put $`F=\prod_{w\in P}E_w`$ and $`O=\prod_{w\in P}\mathcal O_{E_w}`$. Assume $`F`$ is nontrivial. Let $`A`$ be a set of finite places, let $`\pi:\mathbb A_f\to F`$ be a ring homomorphism, and assume that $`\pi`$ [reads the components](../definitions/grh_reads_at_2.md) at $`A`$. Thus $`A`$ is disjoint from its conjugate, $`\pi`$ is continuous, and $`\pi`$ has a continuous additive section $`\sigma`$ with $`\sigma(\pi u)=1_Au`$ for all $`u\in\mathbb A_f`$, where $`1_A`$ is the finite adelic idempotent for $`A`$. Moreover, $`\pi u\in O`$ if and only if $`1_Au\in\widehat{\mathcal O}_E`$. Apply $`\pi`$ entrywise to matrices. Let $`K,I`$ be the $`b`$- and $`n`$-column blocks of the [integral frame](../definitions/grh_adapted_frame.md) $`\mathrm{fr}^\pi_A`$ of $`D`$, obtained by applying $`\pi`$ to the finite parts of the corresponding adelic frames of $`D`$.

Take a function $`\Phi:\mathrm{Mat}_{a,m}(F)\to\mathbb C`$, a subset $`U`$ of its domain, and a Fock vector $`v`$ for the pair $`(X,V)`$, with signs $`t_i r_j`$ on matrix coordinates $`(i,j)`$ at every infinite place. Let $`\beta,\beta',\gamma`$ be continuous circle-valued characters of the norm-one adeles, trivial on the norm-one elements from $`E`$. Let $`\chi`$ be a multiplicative character of $`F`$ with values in $`\mathbb C`$, let $`\varepsilon\in\mathbb C`$, and let $`N\in\mathrm{Mat}_{b\sqcup n,a}(F)`$. Let $`\chi^{-1}\mathbf 1_{O^\times}`$ be the reciprocal of $`\chi`$ on integral units, so $`(\chi^{-1}\mathbf 1_{O^\times})(d)=\chi(d)^{-1}`$ for $`d\in O^\times`$ and $`(\chi^{-1}\mathbf 1_{O^\times})(d)=0`$ elsewhere. Assume $`\Phi\in\mathcal S(U)`$, the Schwartz–Bruhat functions vanishing outside $`U`$, meaning it is locally constant, compactly supported, and vanishes outside $`U`$. Assume further that

```math
\Phi(w)=\begin{cases}
\varepsilon\,(\chi^{-1}\mathbf 1_{O^\times})\bigl(\det(w[K\mid I]N)\bigr),&w\in\mathrm{Mat}_{a,m}(O),\\
0,&\text{otherwise},
\end{cases}
```

that all weighted Fock norms $`\int (1+\|u\|_\infty)^\ell |v(u)|\,d\mu(u)`$ are finite for $`\ell\in\mathbb N`$, so that $`v`$ is [rapid](../definitions/grh_is_rapid_datum.md), and that $`\beta'=\beta\,\upsilon_{U(1)}^{|b|}`$. Here $`\mu`$ is the Fock measure, Lebesgue measure divided by $`\pi^{d}`$ in complex dimension $`d`$, and $`\upsilon_{U(1)}`$ is the [restriction of the Weil splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md).

For every $`c\in\mathrm{Mat}_{n,b}(\mathbb A)`$, $`z\in\mathrm{Mat}_{b,b}(\mathbb A)`$, $`q\in\mathrm{GL}_b(\mathbb A)`$, and $`g\in G(E,s)`$, set

```math
f=\varphi_{v,\Phi},\qquad
p=\mathsf n_D(c,z)\,m_D(q,g).
```

Here $`f`$ is the [local datum](../definitions/grh_local_datum.md) for $`\mathrm{Hom}(X,V)`$: the integrated product of $`v`$ with the vector named on the vacuum by the finite function $`\Phi`$ read through $`\pi`$. Write $`\tilde k=x_X^{-1}(k_D)_{\mathbb A}`$, $`\tilde\ell=x_X^{-1}(l_D)_{\mathbb A}`$, and $`\tilde\iota=x_X^{-1}(i_D)_{\mathbb A}x_{W_1}`$ for the adelic frame blocks of $`D`$ in standard coordinates. Write $`\tilde\ell^\vee`$ and $`\tilde\iota^\vee`$ for the coordinate maps that invert their respective frame blocks and kill the other two. With $`j_{\mathbb A}`$ the diagonal image of the Weil datum's element $`j\in E`$, the unipotent radical element $`\mathsf n_D(c,z)`$ is given by the matrix in [the radical transformation rule](grh_gap_source_term_radical_elt.md):

```math
1-\tilde\iota c\tilde\ell^\vee+\tilde k c^*J_{s,\mathbb A}\tilde\iota^\vee
-\tfrac12\tilde k\bigl(j_{\mathbb A}^{-1}(z+z^*)+c^*J_{s,\mathbb A}c\bigr)\tilde\ell^\vee.
```

Here $`\tfrac12`$ is embedded diagonally. The map $`m_D`$ is the [Levi homomorphism](../definitions/grh_splitting_levi.md) of $`D`$. Let $`\tau(x,k)=\theta^D(x;p,k)`$ for $`x\in\mathrm{Mat}_{a,b}(E)`$ and $`k\in G(E,t)`$ be the [theta kernel term](../definitions/grh_theta_term.md) for $`V`$, the characters $`\beta',\gamma`$, and the datum $`f`$. This is the theta functional for $`\mathrm{Hom}(W_1,V)`$ applied to the mixed-model source term at $`x_V^{-1}x_{\mathbb A}`$ of $`\omega^{X,V}_{\beta',\gamma}(p,k)f`$, where $`\omega^{X,V}_{\beta',\gamma}`$ denotes the [pair Weil representation](../definitions/grh_pair_weil.md) $`\omega_{\beta',\gamma}`$ on $`\mathrm{Hom}(X,V)`$. Then all of the following hold.

1. With $`d\mu_V`$ the [cutoff measure](../definitions/grh_space_quot_measure.md) on $`G(E,t)`$ used for integration over the rational unitary quotient, the extended nonnegative integral of the sum of absolute values is finite, with the sum interpreted by item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md):

   $`\displaystyle \int_{G(E,t)}\sum_{x\in\mathrm{Mat}_{a,b}(E)}|\tau(x,k)|\,d\mu_V(k)<\infty.`$

2. For every $`x\in\mathrm{Mat}_{a,b}(E)`$ and $`x',Y\in\mathrm{Mat}_{a,b}(\mathbb A)`$ satisfying $`x_V^{-1}x_{\mathbb A}=x'`$ and $`x'q=\xi_{\mathcal W}Y`$, where the [scaling idele](../definitions/grh_scale_idele.md) $`\xi_{\mathcal W}`$ of the Weil data acts entrywise, the following holds for every $`k\in G(E,t)`$. Set $`y=k_f^{-1}Y_f`$. For $`w'\in\mathrm{Mat}_{a,n}(F)`$ define

   $`\displaystyle \phi_y(w')=\begin{cases} \varepsilon\,(\chi^{-1}\mathbf 1_{O^\times})\bigl(\det([\pi(y)\mid w']N)\bigr),&w'\in\mathrm{Mat}_{a,n}(O),\\ 0,&\text{otherwise}. \end{cases}`$

   Let $`F_y=\varphi_{\phi_y}`$ be the [named vector](../definitions/grh_named_vector.md) in the model of $`\mathrm{Hom}(W_1,V)`$, obtained by naming the vacuum with $`\phi_y`$ read through $`\pi`$. Let $`D_V`$ be the splitting induced by $`D`$ on the source of $`\mathrm{Hom}(X,V)`$, which is adapted at the identity to the [adapted Hom basis](../definitions/grh_adapted_hom_basis.md) $`(x_V^{-1})^*\otimes I_b`$ by [adaptedness of the splitting induced on the source of a Hom space](grh_is_adapted_hom_source.md). Let $`c_{D_V}`$ be its nonzero [vacuum factor](../definitions/grh_vacuum_factor.md) for this adaptation, and put $`B_y=c_{D_V}`$ if every entry of $`y`$ is in $`\widehat{\mathcal O}_E`$, and $`B_y=0`$ otherwise. With $`\psi_E`$ the [standard adelic additive character](../definitions/grh_std_add_char.md) and $`\gamma_d(u)=\gamma(u/\bar u)\upsilon(u)^{-d}`$ the [twisted base change](../definitions/grh_space_char.md) of $`\gamma`$ for ideles $`u`$, where $`\upsilon`$ is the Weil splitting character, one has

   $`\displaystyle \begin{aligned} \tau(x,k)={}&\psi_E\!\left(\tfrac12\mathrm{tr}\bigl(z(x^*J_Vx)_{\mathbb A}\bigr)\right) \gamma_{|a|}(\det q)^{-1}\bigl(\sqrt{|\det q|_{\mathbb A}}\bigr)^{|a|}B_y\\ &\quad\cdot\theta^{\beta,\gamma}_{W_1,V}\bigl(F_y,x'c^*J_{s,\mathbb A},(g,k)\bigr)\bigl(S_{D,V}(k^{-1}Y)v\bigr). \end{aligned}`$

   Here $`k^{-1}`$ stands for the matrix of $`k^{-1}`$, $`|\cdot|_{\mathbb A}`$ is the idele norm, and $`S_{D,V}(Z)v`$ is the [archimedean slice](../definitions/grh_real_slice.md) of the adapted real mixed model at the infinite components of $`Z`$. The [theta functional on real data](../definitions/grh_theta_on_real_data.md) $`\theta^{\beta,\gamma}_{W_1,V}`$ at translation matrix $`d`$ and group point $`(g,k)`$ sends a Fock vector $`u`$ for $`(W_1,V)`$ to $`\theta_{\mathrm{Hom}(W_1,V)}(\varrho(d)\omega^{W_1,V}_{\beta,\gamma}(g,k)(u\otimes F_y))`$, with the integrated product and entrywise vectorization for the Heisenberg translation $`\varrho(d)`$.

3. For every sign vector $`t'`$ on $`b`$ and every $`T\in\mathrm{Mat}_{b,b}(E)`$, suppose $`T_{\mathbb A}`$ is not [represented](../definitions/grh_represented_by.md) by $`t'`$ and that for every $`Z\in\mathrm{Mat}_{a,b}(\mathbb A)`$, a nonzero slice $`S_{D,V}(Z)v`$ implies that $`Z^*J_{t,\mathbb A}Z`$ is represented by $`t'`$. Here an adelic matrix $`H`$ is represented by $`t'`$ if for each infinite place $`w`$ there exists $`B_w\in\mathrm{Mat}_{b,b}(\mathbb C)`$ such that $`B_w^*\mathrm{diag}(t')B_w=H_w`$. Let $`\Theta=\int_{[U(V)]}\theta^{X,V}_{\beta',\gamma}(f)`$ be the [integral of the theta kernel in the second unitary variable](../definitions/grh_theta_integral.md). Then its central Fourier coefficient vanishes:

```math
\Theta^{D}_{jT}(p)=0.
```

The matrix $`jT`$ is obtained by scalar multiplication by the Weil datum $`j\in E`$. The theta integral is the Bochner integral of the pair theta kernel against $`\mu_V`$, by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The central coefficient $`\Theta^D_R`$ at a rational matrix $`R`$ is the quotient mean of $`M\mapsto\psi_E(\mathrm{tr}(R_{\mathbb A}M))\,\Theta(\mathsf z_D(M)p)`$ over adelic $`b\times b`$ matrices modulo diagonally embedded matrices over $`E`$, using the representatives and Haar probability measure of the [Haar mean over chosen coset representatives](../definitions/grh_quot_mean.md). The central element is $`\mathsf z_D(M)=\mathsf n_D(0,-2j_{\mathbb A}M)`$.

## Proof

Fix $`c,z,q,g`$ and hence $`p`$. Since $`A`$ is disjoint from its conjugate and by the [Schwartz–Bruhat property of the pullback along a map that reads the components](grh_reads_at_is_schwartz_bruhat.md) at $`A`$, the pullback of $`\Phi`$ via entrywise $`\pi`$, viewed as a function on vectorized finite adelic matrices, is Schwartz–Bruhat above the conjugate-disjoint set $`A`$. The datum $`f`$ is its named vacuum vector integrated against $`v`$. With rapidity of $`v`$ and nontriviality of $`F`$, [the integrability criterion for theta kernel terms of an integrated named datum](grh_gap_has_integrable_terms_integrated_name.md) reduces the first conclusion to a left-inverse condition on the transpose of a matrix evaluated wherever this pullback is nonzero. We verify that condition explicitly.

Set $`C=[k_D\mid i_D]`$ and write $`K_{\mathbb A}=x_X^{-1}(k_D)_{\mathbb A}`$ and $`I_{\mathbb A}=x_X^{-1}(i_D)_{\mathbb A}x_{W_1}`$. Here the subscripts on the frame blocks denote the adelic frames before projection to $`F`$. By the coordinate identities for the frame blocks of a splitting, the Levi matrix sends these blocks to $`K_{\mathbb A}q`$ and $`I_{\mathbb A}g`$. The radical matrix fixes $`K_{\mathbb A}`$ and sends $`I_{\mathbb A}`$ to $`I_{\mathbb A}+K_{\mathbb A}c^*J_{s,\mathbb A}`$. Indeed, in the formula for $`\mathsf n_D`$ both blocks are killed by the $`l`$-coordinate map, while the $`i`$-coordinate map kills $`K_{\mathbb A}`$ and sends $`I_{\mathbb A}`$ to the identity. Thus, for the block matrix below,

```math
B=\begin{pmatrix}q&c^*J_{s,\mathbb A}\,g\\0&x_{W_1}g\end{pmatrix},
\qquad
p\,[K_{\mathbb A}\mid I_{\mathbb A}]=x_X^{-1}C_{\mathbb A} B.
```

The factor $`x_{W_1}`$ in $`B`$ comes from $`x_X^{-1}C_{\mathbb A}=[K_{\mathbb A}\mid I_{\mathbb A}x_{W_1}^{-1}]`$. By the definition of the [coordinate matrix](../definitions/grh_coord_matrix.md) $`p^{-1}\tilde C=p^{-1}x_X^{-1}C_{\mathbb A}`$ of $`C`$ with respect to $`X`$ and $`p`$, the displayed identity gives

```math
(p^{-1}\tilde C)\,B=[K_{\mathbb A}\mid I_{\mathbb A}].
```

Now let $`L\in\mathrm{Mat}_{a,m}(\mathbb A_f)`$ satisfy $`\Phi(\pi(L))\ne 0`$. Set $`H=\pi(L(p^{-1}\tilde C)_f)`$ and $`B_F=\pi(B_f)`$. Since the finite projection and $`\pi`$ preserve matrix products and column concatenation, $`HB_FN=\pi(L)[K\mid I]N`$. The formula for $`\Phi`$ and the zero branch of $`\chi^{-1}\mathbf 1_{O^\times}`$ imply that $`\det(HB_FN)\in O^\times`$. In particular this determinant is a unit in $`F`$, so the square matrix $`HB_FN`$ has an inverse over $`F`$ by the adjugate identity. Consequently $`B_FN(HB_FN)^{-1}`$ is a right inverse of $`H`$. Its transpose is a left inverse of $`H^{\mathsf T}`$, since transposition reverses products. This is precisely the required condition that $`H^{\mathsf T}`$ has a left inverse, and the integrability criterion gives the first conclusion.

For the term formula, fix $`x,x',Y`$ satisfying the two stated identities, and fix $`k`$. For an adelic matrix $`Z`$, write $`f[Z]_{D,V}`$ for the mixed-model source term of $`f`$ along $`D`$ at $`Z`$. The group identity $`(p,k)=(\mathsf n_D(c,z),1)(m_D(q,g),k)`$ and the composition law for a representation let us apply [the transformation rule of the source term under radical elements](grh_gap_source_term_radical_elt.md) first, at $`x'`$. It gives the Heisenberg translation by $`x'c^*J_{s,\mathbb A}`$ and the scalar $`\psi_E(\tfrac12\mathrm{tr}(zx'^*J_{t,\mathbb A}x'))`$. By the [adelic Gram matrix in standard coordinates](grh_gram_at_point_eq_map.md), $`x'^*J_{t,\mathbb A}x'=(x^*J_Vx)_{\mathbb A}`$. Apply [the Levi transformation rule for the source mixed term](grh_gap_source_term_levi.md) to $`D`$ for the source $`X`$, reduced source $`W_1`$, and target $`V`$, with characters $`(\beta,\gamma)`$ and datum $`f`$. Here $`q\in\mathrm{GL}_b(\mathbb A)`$ and $`g\in G(E,s)`$ give the Levi element, $`k\in G(E,t)`$ acts on the target, and $`x'`$ is the adelic mixed column. The identity $`\beta'=\beta\,\upsilon_{U(1)}^{|b|}`$ gives the required source twist, and the rule's $`\chi_{\gamma,|a|}`$ is $`\gamma_{|a|}`$ by the twisted base-change formula. The rule gives the factor $`\gamma_{|a|}(\det q)^{-1}(\sqrt{|\det q|_{\mathbb A}})^{|a|}`$ and replaces the remaining source term by

```math
\omega^{W_1,V}_{\beta,\gamma}(g,k)\,f[k^{-1}x'q]_{D,V}.
```

The argument of the source term here is $`\xi_{\mathcal W}Z`$ with $`Z=k^{-1}Y`$, by the identity $`x'q=\xi_{\mathcal W}Y`$ and commutation of the scalar $`\xi_{\mathcal W}`$ with matrix multiplication. The finite part of $`Z`$ is $`y`$. Use the [source term of a local datum for a base-adapted splitting](grh_source_term_local_datum.md) at $`Z`$ with the function $`Q\mapsto\varepsilon(\chi^{-1}\mathbf 1_{O^\times})(\det(QN))`$ on $`\mathrm{Mat}_{a,b\sqcup n}(F)`$. Its agreement premise asks that $`\Phi`$ equal the corresponding standard datum on matrices $`w`$ satisfying $`wK=\pi(y)`$. The assumed formula for $`\Phi`$ gives that agreement for every $`w`$. The lemma therefore identifies $`f[\xi_{\mathcal W}Z]_{D,V}`$ with $`B_y`$ times the local datum for $`(W_1,V)`$ whose real vector is $`S_{D,V}(Z)v`$ and whose finite function is $`\phi_y`$. The finite function comes from substituting $`[\pi(y)\mid w']`$ for $`Q`$ when $`w'`$ is integral, and the lemma gives zero on the other branch. Linearity of the smaller Weil action, Heisenberg translation, and theta functional allows the scalar factors to be taken outside. The definition of $`\theta^{\beta,\gamma}_{W_1,V}`$ identifies the remaining expression, which proves the second conclusion.

For the last conclusion, fix $`t'`$ and $`T`$ with the stated properties. Apply [the expansion of the central coefficient of a theta integral as a sum over rational matrices](grh_gap_centre_coeff_integral_eq_tsum.md), using the first conclusion and the continuous weight identically one. Since $`\bar j=-j`$, substituting $`c=0`$ and $`z=-2j_{\mathbb A}M`$ in the radical matrix gives $`1+\tilde k(M-M^*)\tilde\ell^\vee`$, the central matrix used by the expansion. The definition of the theta integral then identifies the central coefficient with

```math
\sum_{\substack{x\in\mathrm{Mat}_{a,b}(E)\\ x^*J_Vx=T}}^{\!\!\prime}
\int_{G(E,t)}\tau(x,k)\,d\mu_V(k).
```

The prime denotes the sum of the family under item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md). We show that each integrand is pointwise zero. For a matrix $`x`$ in the sum, set $`x'=x_V^{-1}x_{\mathbb A}`$ and $`q_0=\xi_{\mathcal W}^{-1}q`$, an element of $`\mathrm{GL}_b(\mathbb A)`$ since $`\xi_{\mathcal W}`$ is an idele. Set $`Y=x'q_0`$. Then $`x'q=\xi_{\mathcal W}Y`$ as required by the term formula. For any $`k`$, put $`Z=k^{-1}Y`$. The fact that [the matrix of an adelic unitary element preserves the standard form](grh_mat_preserves_std_form.md), applied to $`k^{-1}`$, and the equality $`x'^*J_{t,\mathbb A} x'=T_{\mathbb A}`$ give

```math
Z^*J_{t,\mathbb A}Z=q_0^*x'^*J_{t,\mathbb A} x'q_0=q_0^*T_{\mathbb A}q_0.
```

If $`S_{D,V}(Z)v\ne 0`$, the support hypothesis supplies at every infinite place $`w`$ a matrix $`B_w`$ with $`B_w^*\mathrm{diag}(t')B_w=(q_0)_w^*(T_{\mathbb A})_w(q_0)_w`$. Because $`(q_0)_w`$ is invertible, $`B_w(q_0)_w^{-1}`$ represents $`(T_{\mathbb A})_w`$ by the same sign form. This gives witnesses at every infinite place, contradicting the hypothesis on $`T_{\mathbb A}`$. Thus the real slice is zero for each $`k`$, and the term formula gives $`\tau(x,k)=0`$ by linearity of $`\theta^{\beta,\gamma}_{W_1,V}`$. Every integral in the expansion is zero. The sum of these zeros is zero, including when the index set is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LowRankIdentity.lean#L27-L61)

```lean
/-- For an adapted splitting, rapid v and Schwartz–Bruhat Φ(y) = ε·1_O(y)χ⁻¹(det y(K|I)N), the
terms of the theta kernel of v ⊗ Φ at a point n(c,z)m(q,g) are integrable, and each is an
explicit factor times `thetaOnRealData` of a finite and a real slice, or 0. -/
lemma thetaTerm_stdDatum_spec {P A π} [Nontrivial (@LocProd E _ _ P)] (h : ReadsAt A π) {Φ U v β β'}
  γ χ ε (N : Matrix (b ⊕ n) a (LocProd P)) (hΦ : Φ ∈ schwartzBruhat U) (e : Φ =
  (adaptedFrame h D).stdDatum fun y : Matrix a _ (LocProd P) ↦ ε * invOnUnits χ (y * N).det) (hv :
  IsRapidDatum v) (hβ : β' = β * upsilonU1 ^ card b) c z q g : let f := localDatum X V v Φ h;
    let p := D.radicalElt c z * D.levi (q, g); (D.HasIntegrableTerms V β' γ f p ∧ ∀ x x' (Y :
      Matrix a b (𝔸 E)), V.x⁻¹.1 * Matrix.map x toAdele = x' → x' * q.1 = scaleIdele E • Y →
      ∀ k, let y := k.2⁻¹.1.1 * Y.map snd; (delta% D.thetaTerm V β' γ f p x k) = stdAddChar E
        (toAdele 2⁻¹ * (z * (xᴴ * V.J * x).map toAdele).trace) * (((γ.spaceChar (card a)).1
        q.det : ℂ)⁻¹ * √(ideleAbs q.det) ^ card a * (ite (IsIntMatrix (Ô E) y) (vacuumFactor
        (isAdapted_homSource D V)).1 0 * thetaOnRealData W₁ V β γ (namedVector _ V (fun y' ↦
        ite (IsIntMatrix O y') (ε * invOnUnits χ (fromCols (y.map π) y' * N).det) 0) h) (x' * cᴴ *
        stdForm E s) (g, k) (realSlice D V (k⁻¹.mat * Y) v)))) ∧ ∀ t' T, ¬RepresentedBy t'
      (T.map toAdele) → (∀ x, realSlice D V x v ≠ 0 → RepresentedBy t' (xᴴ * stdForm E t * x)) →
      D.centreCoeff ((j : E) • T) (thetaIntegral X V β' γ f) p = 0 := by
  intro f p; refine (fun O ↦ ⟨O, fun _ T hT hv ↦ ?_⟩) ⟨D.hasIntegrableTerms_integrated_name _ _ _
    h.1 (h.isSchwartzBruhat hΦ) π hv fun y i ↦ ?_, fun x x' Y hx hY k ↦ ?_⟩
  convert ← D.centreCoeff_integral_eq_tsum O.1 T; simp [thetaIntegral]; convert tsum_zero with ⟨x,
    ⟨⟩⟩
  convert integral_zero .. with h; obtain ⟨q, ⟨⟩⟩ := MulAction.surjective (scaleIdele E) q
  rw [O.2 x _ _ rfl (Matrix.mul_smul ..), hT.imp_symm fun o u ↦ (hv _ o u).imp' (· * atRealPlace
    q⁻¹.1 u) fun y e ↦ .trans ?_ congr($(gram_inv_of_gram_eq rfl).map (evalInf u))]; simp; swap
  rw [Matrix.map_mul, Matrix.map_mul, gram_mul, e, gram_mul, G.mat_preserves_stdForm, gram_mul,
    gram_at_point_eq_map]; rfl
  simp [e, IntegralFrame.stdDatum, invOnUnits, χ.apply_eq_zero_iff, -mul_fromCols] at i
  erw [← fromCols_map, ← (?_ : X.coordMatrix p (D.k.fromCols D.i) * fromBlocks q _ 0 _ =
    D.kAdelic.fromCols _), Matrix.map_mul] at i
  exact ⟨_, by simpa [← Matrix.mul_assoc] using
                 congr($(mul_nonsing_inv _ i.2.2.choose_spec.2.2.2)ᵀ)⟩
  erw [Matrix.mul_assoc, G.mat, map_inv, coe_units_inv, inv_mul_eq_iff_eq_mul_of_invertible]
  simp [p, G.ofMat, radicalElt, Splitting.levi, ↓mul_fromCols]
  simp [kAdelic, iAdelic, Space.ratMap]; ac_rfl
  rw [hβ, ← one_mul k, ← mk_mul_mk, ← rep_apply_apply, sourceTerm_radicalElt, gram_at_point_eq_map,
    hx, sourceTerm_levi, k⁻¹.mat.mul_assoc, hY,
    Matrix.mul_smul, h.sourceTerm_localDatum D V hΦ _ _ (imp_intro congr($e ·))]
  simp_rw [one_mul, map_smul, Matrix.map_mul]; rfl
```
