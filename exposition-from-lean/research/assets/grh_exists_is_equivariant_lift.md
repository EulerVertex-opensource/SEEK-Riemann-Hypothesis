---
type: lemma
title: "An equivariant lift for the difference of two theta integrals"
status: draft
source:
  kind: note
depends_on: [grh_exists_linear_theta_integral, grh_split_tame_char_reads_at, grh_matching_pairs_exists_linear_factor, grh_local_char_apply_of_is_unit, grh_mem_matching_pairs, grh_centre_coeff_sub, grh_matching_pairs_translate_mem, grh_theta_integral_pair_weil, grh_pair_weil_integrated_fin, grh_pair_weil_name_on, grh_det_on_star, grh_space_char_rank_twist, grh_local_char_det, grh_exists_at_places_eq, grh_gap_is_target_bounded, grh_upsilon_u1_det_of_mem_kf, grh_reads_at_star, grh_reads_at_is_schwartz_bruhat, grh_nu_det_of_mem_kf, grh_is_unit_iff_residue_at_ne_zero, grh_exists_mul_height_pow_le, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_is_rapid_datum, grh_is_equivariant_lift, grh_local_char_2, grh_is_partner, grh_split_tame_char_chi, grh_theta_large, grh_theta_small, grh_local_datum, grh_space_char, grh_theta_integral, grh_pair_theta, grh_rank_twist, grh_pair_weil, grh_weil_data, grh_split_tame_char, grh_space_quot_measure, grh_name, grh_integrated, grh_det_on_2, grh_matching_pairs, grh_int_gl_2, grh_residue_at_2, grh_space_height]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isEquivariantLift"
  module: "New.Exchange.ExchangeDifference"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/ExchangeDifference.lean"
  lines: "26-60"
  statement_hash: "48ac42007bcf"
  proof_hash: "c418ce5d7802"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\upsilon`$ for its splitting Hecke character and $`\upsilon_{U(1)}`$ for the restriction to the norm-one ideles. Let $`n,a,b`$ be finite index sets with sign functions $`s,t,t'`$ taking values in $`\mathbb Z^\times=\{\pm1\}`$. Let $`W,V,V'`$ be the corresponding pointed Hermitian spaces over $`E`$, indexed by $`n,a,b`$ and with signs $`s,t,t'`$, respectively. A pointed space has a Gram matrix over $`E`$ and an adelic frame in which the form is the indicated diagonal sign matrix at each infinite place and the identity at the finite places.

Let $`\mu`$ be an integer-valued function on the infinite places and let $`\mathfrak c`$ be a [split tame character](../definitions/grh_split_tame_char.md) of weight $`\mu`$, with automorphic character $`\nu`$ of $`U(1)`$, tame residue characters $`\psi_w`$, and nonempty finite set $`S=\{w:\psi_w\ne1\}`$ disjoint from its conjugate $`\bar S`$. Its weight $`\mu`$ is positive at every infinite place. Put $`F=\prod_{w\in S}E_w`$, $`O=\prod_{w\in S}\mathcal O_{E_w}`$, and $`\eta=\nu^{\mathrm{BC}}`$, where $`\nu^{\mathrm{BC}}(z)=\nu(z/\bar z)`$. For a Hecke character $`\xi`$ and $`j\in\mathbb Z`$, write $`\mathrm{loc}_S(\xi,j)`$ for the multiplicative character of $`F`$ given on $`z\in F^\times`$ by $`\xi(\tilde z)|\tilde z|_{\mathbb A}^{j/2}`$, where $`\tilde z`$ has the components of $`z`$ on $`S`$ and is $`1`$ elsewhere. Its value on nonunits is zero. Write $`\chi=\mathrm{loc}_S(\eta,0)`$.

Fix a bijection $`\sigma:b\sqcup a\to n`$, and assume $`2\mid N`$, where $`N=|n|`$. Put $`A=|a|`$ and $`B=|b|`$. Take Fock vectors $`v,v'`$ for the signs of $`\mathrm{Hom}(W,V)`$ and $`\mathrm{Hom}(W,V')`$, respectively. The sign at an infinite place in coordinate $`(i,j)`$ is $`t_i s_j`$ or $`t'_i s_j`$, respectively. Assume both vectors are [rapid](../definitions/grh_is_rapid_datum.md), meaning that their weighted $`L^1`$ moments $`\int (1+\|y\|_\infty)^m|v(y)|\,d\mu_{\mathrm{Fock}}(y)`$, and the corresponding moments for $`v'`$, are finite for every $`m\in\mathbb N`$, using the normalized real measure of the respective Fock space. Fix $`c\in\mathbb C`$.

Write $`G=G(E,s)=\prod_{w\mid\infty}U(\mathrm{diag}s)(\mathbb C)\times G_f(E,n)`$, where $`G_f(E,n)`$ consists of the matrices in $`\mathrm{GL}_n(\mathbb A_{E,f})`$ with $`g^*g=1`$. Write $`g_S`$ for the matrix of components at $`S`$. Write $`K_f=G_f(E,n)\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles. Set
```math
\rho=\mathrm{loc}_S(\upsilon^B,B)^{-1}.
```
Here the inverse character is reciprocal on units and zero on nonunits.

There exist a complex subspace $`M`$ of the space of all functions $`\mathrm{Mat}_{n,b}(F)\to\mathbb C`$ and a complex-linear map $`\mathcal D`$ from that entire function space to the space of all functions $`G\to\mathbb C`$ with the following properties.

- Every $`\Psi\in M`$ is locally constant, compactly supported, and vanishes on matrices without a left inverse over $`F`$. The function $`\mathcal D\Psi`$ is continuous and left invariant under the rational unitary subgroup $`\Gamma_W`$ in the frame of $`W`$.
- For every $`\Psi\in M`$ and every $`g\in G_f(E,n)`$ whose components outside $`S\cup\bar S`$ are the identity, the function $`\Psi_g(Y)=\Psi(g_SY)`$ belongs to $`M`$. For every $`x\in G`$,

  $`\displaystyle (\mathcal D\Psi_g)(x(1,g))=\rho(\det g_S)(\mathcal D\Psi)(x).`$

- For every $`\Psi\in M`$, every $`k\in K_f`$ whose components at $`S`$ are the identity, and every $`x\in G`$, one has $`(\mathcal D\Psi)(x(1,k))=(\mathcal D\Psi)(x)`$.

These same $`M`$ and $`\mathcal D`$ work for every pair of functions $`\Phi:\mathrm{Mat}_{a,n}(F)\to\mathbb C`$ and $`\Psi:\mathrm{Mat}_{n,b}(F)\to\mathbb C`$ such that $`\Psi`$ is locally constant and the pair is integral with respect to $`O,\sigma,\chi`$ in the following sense. For $`k\in\mathrm{GL}_n(O)`$, let $`X_k`$ be the rows of $`k^{-1}`$ indexed by the $`a`$ summand through $`\sigma`$ and let $`Y_k`$ be the columns of $`k`$ indexed by the $`b`$ summand. The function $`\Phi`$ vanishes outside the set of $`X_k`$, the function $`\Psi`$ vanishes outside the set of $`Y_k`$, and $`\Phi(X_k)=\chi(\det k)\Psi(Y_k)`$ for every such $`k`$. Then $`\Psi\in M`$ and, as functions on $`G`$,
```math
\mathcal D\Psi=\theta^{\mathrm{lg}}_{\mathfrak c}(v,\Phi)-c\,\theta^{\mathrm{sm}}_{\mathfrak c}(v',\Psi).
```
The [large term](../definitions/grh_theta_large.md), for the pair $`(W,V)`$, is the theta integral over the unitary quotient of $`V`$, with both pair characters $`\nu^{-1}\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$ and local datum given by $`v`$ and $`\Phi`$ read at $`S`$. The [small term](../definitions/grh_theta_small.md), for the pair $`(W,V')`$, is the theta integral over the unitary quotient of $`V'`$, with pair characters $`\nu\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$ and $`\upsilon_{U(1)}^B`$ in that order. Its local datum uses $`v'`$ and $`Z\mapsto\Psi(Z^{\mathsf T})`$, read by conjugating the finite adelic entries and then taking their components at $`S`$. In each datum the other finite places carry the vacuum of the corresponding model. The large and small theta integrals use the [cutoff-weighted measures](../definitions/grh_space_quot_measure.md) $`\mu_V`$ and $`\mu_{V'}`$, respectively. Each integral is zero when its integrand is nonintegrable.

## Proof

Write $`\pi`$ for entrywise evaluation at $`S`$ and $`\pi^\star`$ for entrywise evaluation at $`S`$ after conjugation. These two operations [read the components](grh_split_tame_char_reads_at.md) at $`S`$ and, by [the reading property at conjugate places](grh_reads_at_star.md), at $`\bar S`$. Thus the local place sets of the two read maps are $`S`$ and $`\bar S`$. Put $`\lambda=\nu^{-1}\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$, $`\lambda'=\nu\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$, and $`\beta'=\upsilon_{U(1)}^B`$. Let $`L(\Phi)`$ be the large local datum and let $`L'(f)`$ be the small local datum with local function $`f:\mathrm{Mat}_{b,n}(F)\to\mathbb C`$. The input to $`L'`$ for the small theta integral is $`\Psi^{\mathsf T}`$, where $`\Psi^{\mathsf T}(Z)=\Psi(Z^{\mathsf T})`$. Both datum maps are complex-linear on the full local function spaces. Indeed, for $`(T,P)\in\{(V,S),(V',\bar S)\}`$, pullback along the read map at $`P`$ is linear, the [naming map](../definitions/grh_name.md) $`\mathcal N_P`$ is linear in the resulting function, evaluation of that operator at the vacuum is linear, and the [integrated representation](../definitions/grh_integrated.md) $`I_{\mathrm{Hom}(W,T)}`$ on $`\mathcal S(\mathrm{Hom}(W,T))`$ is linear in the resulting vector for fixed Fock datum.

Write $`I_T^{\alpha,\beta}(f)`$ for the [theta integral](../definitions/grh_theta_integral.md) $`\int_{[U(T)]}\theta^{W,T}_{\alpha,\beta}(f)`$ with source $`W`$, target $`T`$, and pair characters $`(\alpha,\beta)`$. Let $`\mathcal B_L`$ be the Schwartz–Bruhat space on $`\mathrm{Mat}_{a,n}(F)`$ with functions vanishing unless the transpose of the argument has a left inverse. Let $`\mathcal B_R`$ be the Schwartz–Bruhat space on $`\mathrm{Mat}_{n,b}(F)`$ with functions vanishing unless the argument has a left inverse. By the [target-boundedness of data read](grh_gap_is_target_bounded.md) at $`S`$, $`L(\Phi)`$ is target-bounded for $`\Phi\in\mathcal B_L`$. Here target-boundedness is the polynomial bound in the source height, uniform in the target variable and the pair characters. The stability of $`\mathcal B_R`$ under transposition into the corresponding space for $`\mathrm{Mat}_{b,n}(F)`$ and the same boundedness result for the conjugate read map show that $`L'(\Psi^{\mathsf T})`$ is target-bounded for $`\Psi\in\mathcal B_R`$. The required nontriviality of $`F`$ follows from $`S\ne\varnothing`$.

Apply [the existence of a linear extension of the theta integral](grh_exists_linear_theta_integral.md) to the pairs $`(W,V)`$ and $`(W,V')`$ with characters $`(\lambda,\lambda)`$ and $`(\lambda',\beta')`$. It gives linear maps $`\Lambda,\Lambda'`$ on the respective full adelic datum spaces that agree with the indicated integrals on target-bounded data. In particular, the linear maps $`\mathcal L(\Phi)=\Lambda(L(\Phi))`$ and $`\mathcal R(\Psi)=\Lambda'(L'(\Psi^{\mathsf T}))`$ agree on $`\mathcal B_L`$ and $`\mathcal B_R`$ with the large and small theta integrals, respectively.

For the finite transformation laws, define the [space character](../definitions/grh_space_char.md) $`\chi_{\gamma,m}=\gamma^{\mathrm{BC}}\upsilon^{-m}`$. For a place set $`P`$, write $`\det_{P}(k)`$ for the [determinant idele](../definitions/grh_det_on_2.md), with components $`\det k`$ on $`P`$ and $`1`$ elsewhere. Consider a datum with a locally constant, compactly supported local function $`f`$ read by $`\pi_P`$ at a conjugation-disjoint set $`P`$, with source rank $`N`$ and target rank $`m`$. For finite unitary elements $`k,h`$ in the source and target groups supported on $`P\cup\bar P`$, respectively, the pair Weil operator at $`((1,k),(1,h))`$ replaces the local function by $`Z\mapsto f(\pi_P(h)^{-1}Z\pi_P(k))`$ and multiplies the resulting datum by
```math
\frac{\chi_{\alpha,N}(\det_{P}(h))}{\chi_{\beta,m}(\det_{P}(k))}\,\frac{|\det_{P}(k)|_{\mathbb A}^{m/2}}{|\det_{P}(h)|_{\mathbb A}^{N/2}}.
```
This is [the action of the pair Weil operator on named vectors](grh_pair_weil_name_on.md) applied to the vacuum, with the pullback of $`f`$ Schwartz–Bruhat above $`P`$ by [the Schwartz–Bruhat property of read functions](grh_reads_at_is_schwartz_bruhat.md). The finite operator commutes with integration against the real Fock vector by [the compatibility of finite Weil operators with integration](grh_pair_weil_integrated_fin.md), so the formula holds for the full local datum. The read map is applied entrywise to the matrices. By [the equivariance of the theta integral](grh_theta_integral_pair_weil.md), applying the operator to a datum has the effect on its theta integral of right translation of the source argument by $`(1,k)`$. Scalars can be taken out by homogeneity of the integral. The character values and norms in the denominators are nonzero because they are evaluated on ideles.

Set $`\omega_N=\mathrm{loc}_S(\eta,N)`$. We first verify the covariance required by [the linear factorization through matching pairs](grh_matching_pairs_exists_linear_factor.md). Given $`u\in\mathrm{GL}_a(F)`$, lift it by [the existence of unitary elements with prescribed components](grh_exists_at_places_eq.md) to an element $`h`$ of the finite unitary group for $`V`$, supported on $`S\cup\bar S`$ with $`h_S=u`$. Apply the finite formula to a large datum with local function $`\Phi\in\mathcal B_L`$, using source element $`1`$ and target element $`h^{-1}`$. The new local function is $`Z\mapsto\Phi(uZ)`$, which is in $`\mathcal B_L`$. Indeed, multiplication by $`u`$ is a homeomorphism of the matrix space and preserves the condition that the transpose has a left inverse, since $`(uZ)^{\mathsf T}=Z^{\mathsf T}u^{\mathsf T}`$. If $`d=\det_{S}(h)`$, then $`\chi_{\lambda,N}=\eta^{-1}`$ by [the space character of a rank twist](grh_space_char_rank_twist.md) and the evenness of $`N`$. The scalar is therefore $`\eta(d)|d|_{\mathbb A}^{N/2}=\omega_N(\det u)`$, using [the local character of a determinant](grh_local_char_det.md). Since the source element is the identity, the equivariance of the theta integral leaves the integral unchanged. Agreement of $`\mathcal L`$ with the integral on both inputs gives
```math
\omega_N(\det u)\,\mathcal L(\Phi(u\,\cdot))=\mathcal L(\Phi).
```

To verify tameness of $`\omega_N`$, let $`R=\prod_{w\in S}k_w`$ be the finite product of the residue fields and let $`r:O\to R`$ be [componentwise reduction](../definitions/grh_residue_at_2.md). Each residue map is surjective and has kernel generated by a local uniformizer $`\varpi_w`$. Thus $`r`$ is surjective with kernel $`\varpi O`$, where $`\varpi=(\varpi_w)_{w\in S}`$. On $`R^\times`$ define $`\xi(z)=\prod_{w\in S}\psi_w(z_w)^{-1}`$ and extend $`\xi`$ by zero off $`R^\times`$. For $`x\in O^\times`$, [the integral-unit formula](grh_local_char_apply_of_is_unit.md) at exponent $`N`$ gives $`\xi(r(x))=\omega_N(x)^{-1}`$. For $`x\in O\setminus O^\times`$, some residue coordinate vanishes by the [unit criterion for the product of local integer rings](grh_is_unit_iff_residue_at_ne_zero.md), so $`\xi(r(x))=0`$.

For each nonzero $`q\in R`$, choose $`w\in S`$ with $`q_w\ne0`$. The [split tame character](../definitions/grh_split_tame_char.md) has $`\psi_w\ne1`$ at this place, so there is a unit $`u\in k_w^\times`$ with $`\psi_w(u)\ne1`$. Take $`d\in R`$ with $`d_w=(u-1)/q_w`$ and $`d_v=0`$ for $`v\ne w`$. Then $`1+dq`$ has coordinate $`u`$ at $`w`$ and $`1`$ elsewhere. Its character value is $`\psi_w(u)^{-1}`$, which is nonzero and different from $`1`$. This proves the required primitivity of $`\xi`$.

Apply the linear factorization through matching pairs to $`\mathcal L`$ with this character and $`\sigma`$. With $`P_0=\mathcal M_{\omega_N,\sigma}`$ the space of [matching Schwartz–Bruhat pairs](../definitions/grh_matching_pairs.md), it gives a complex-linear map $`J`$ from the full right function space to the functions on $`G`$, with $`J(\Psi)=\mathcal L(\Phi)`$ for every $`(\Phi,\Psi)\in P_0`$. Define $`M`$ as the image of $`P_0`$ under the second projection and set $`\mathcal D=J-c\mathcal R`$. Every matching pair lies in $`\mathcal B_L\times\mathcal B_R`$ by definition. Thus $`M\subseteq\mathcal B_R`$, and for each $`(\Phi,\Psi)\in P_0`$,
```math
\mathcal D\Psi=\theta^{\mathrm{lg}}_{\mathfrak c}(v,\Phi)-c\,\theta^{\mathrm{sm}}_{\mathfrak c}(v',\Psi).
```
To see that both theta integrals are continuous and left $`\Gamma_W`$-invariant, let $`T\in\{V,V'\}`$, let $`(\alpha,\beta)`$ be the corresponding pair characters, and let $`f\in\mathcal S(\mathrm{Hom}(W,T))`$ be a target-bounded datum, so there exist $`C\in\mathbb R`$ and $`m_0\in\mathbb N`$ with $`|\theta^{W,T}_{\alpha,\beta}(f)(x,h)|\le C\,\mathrm{ht}_W(x)^{m_0}`$ for all $`x\in G`$ and $`h\in G_T`$, where $`\mathrm{ht}_W`$ is the [height](../definitions/grh_space_height.md) of $`W`$. For any $`\gamma\in\Gamma_W`$, rational invariance of the pair theta kernel in the first variable (using that $`\beta`$ is trivial on rational norm-one points) gives $`\theta^{W,T}_{\alpha,\beta}(f)(\gamma x,h)=\theta^{W,T}_{\alpha,\beta}(f)(x,h)`$ for all $`x\in G`$ and $`h\in G_T`$, so integrating over $`G_T`$ against $`\mu_T`$ preserves left $`\Gamma_W`$-invariance. For continuity, since $`G=G_\infty\times G_f`$ is locally compact and first-countable (as $`G_\infty`$ is a closed subset of a finite-dimensional normed space and $`K_f`$ is a compact open subgroup of $`G_f`$ with a countable congruence neighbourhood basis), every $`x_0\in G`$ has a compact neighbourhood $`K\subseteq G`$. Applying [the uniform bound for scaled powers of the height on compact translates](grh_exists_mul_height_pow_le.md) to $`W`$, $`K`$, $`m_0`$, and $`C`$ (at $`\gamma=1\in\Gamma_W`$) yields a constant $`D\in\mathbb R`$ such that $`|\theta^{W,T}_{\alpha,\beta}(f)(x,h)|\le C\,\mathrm{ht}_W(x)^{m_0}\le D`$ for all $`(x,h)\in K\times G_T`$. By [part 5 of cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), $`\mu_T`$ has finite total mass on $`G_T`$, so the constant $`D`$ is $`\mu_T`$-integrable. Because $`(x,h)\mapsto\theta^{W,T}_{\alpha,\beta}(f)(x,h)`$ is jointly continuous (hence continuous in $`x`$ for each $`h`$ and Borel measurable in $`h`$ for each $`x`$), the dominated convergence theorem implies that $`x\mapsto\int_{G_T}\theta^{W,T}_{\alpha,\beta}(f)(x,h)\,d\mu_T(h)`$ is continuous on $`K`$, hence at every $`x_0\in G`$. Continuity and left $`\Gamma_W`$-invariance are preserved by the linear combination $`\mathcal D\Psi=\theta^{\mathrm{lg}}_{\mathfrak c}(v,\Phi)-c\,\theta^{\mathrm{sm}}_{\mathfrak c}(v',\Psi)`$, proving automorphy for every $`\Psi\in M`$ by choosing a matching pair $`(\Phi,\Psi)\in P_0`$ projecting to it.

To prove equivariance at $`S`$, take $`(\Phi,\Psi)\in P_0`$ and $`g\in G_f(E,n)`$ supported on $`S\cup\bar S`$. Put $`u=g_S`$ and $`d=\det_{S}(g)`$. Apply [the translation invariance of matching pairs](grh_matching_pairs_translate_mem.md) with $`u^{-1}`$. It gives the matching pair
```math
\bigl(\Phi_g,\Psi_g\bigr)=\bigl(\omega_N(\det u^{-1})\,\Phi(\,\cdot\,u^{-1}),\ \Psi(u\,\cdot)\bigr).
```
In particular $`\Psi_g\in M`$. In the large datum use the source element $`g`$ and target identity. The finite formula replaces $`\Phi_g(Z)`$ by $`\Phi_g(Zu)=\omega_N(\det u^{-1})\Phi(Z)`$. Since $`N=A+B`$ by $`\sigma`$, we have $`\chi_{\lambda,A}=\chi_{\lambda,N}\upsilon^B=\eta^{-1}\upsilon^B`$. The resulting total scalar multiplying the original large datum is
```math
\frac{|d|_{\mathbb A}^{A/2}}{\eta(d)^{-1}\upsilon(d)^B}\,\eta(d)^{-1}|d|_{\mathbb A}^{-N/2}=\upsilon(d)^{-B}|d|_{\mathbb A}^{-B/2}.
```
The second factor before simplification is $`\omega_N(\det u^{-1})`$ by the local character of a determinant and multiplicativity. The simplified scalar is $`\rho(\det u)`$.

For the small datum use the same source element $`g`$ and target identity, with $`P=\bar S`$ and the conjugate read map. Unitarity gives $`\pi^\star(g)^{\mathsf T}u=1`$, so $`\pi^\star(g)=u^{-\mathsf T}`$. Under the finite formula the new local function is therefore $`Z\mapsto\Psi_g((Zu^{-\mathsf T})^{\mathsf T})=\Psi(Z^{\mathsf T})`$. Since the base change of $`\upsilon_{U(1)}`$ is $`\upsilon^2`$, $`\chi_{\beta',B}=\upsilon^{2B}\upsilon^{-B}=\upsilon^B`$. Also [the conjugate of a determinant idele](grh_det_on_star.md) gives $`\det_{\bar S}(g)=\overline{d^{-1}}`$. The conjugation rules for $`\upsilon`$ and for the idelic absolute value give $`\upsilon(\overline{d^{-1}})=\upsilon(d)`$ and $`|\overline{d^{-1}}|_{\mathbb A}=|d|_{\mathbb A}^{-1}`$. The small scalar is consequently $`|d|_{\mathbb A}^{-B/2}/\upsilon(d)^B=\rho(\det u)`$. Right translation of the two integrals for $`(\Phi_g,\Psi_g)`$ by $`(1,g)`$ now yields the same scalar times their respective integrals for $`(\Phi,\Psi)`$. Taking the difference gives the required formula for $`(\mathcal D\Psi_g)(x(1,g))`$.

Next let $`k\in K_f`$ with $`k_S=1`$. Then $`\pi(k)=\pi^\star(k)=1`$, the second equality again following from unitarity (since $`k_{\bar w}=(k_w^*)^{-1}=1`$ for $`w\in S`$, so $`k`$ has identity component at every place in $`S\cup\bar S`$). For each of the two pairs $`(W,T)`$ with $`T\in\{V,V'\}`$ and place set $`P\in\{S,\bar S\}`$, let $`u=\rho_{\mathrm{Hom}}((1,k),1)`$ act on the Hom model $`\mathcal S(\mathrm{Hom}(W,T))`$ by $`X\mapsto Xk^{-1}`$ with identity archimedean component. Because $`k\in K_f`$ is integral and unitary, right multiplication by $`k^{-1}`$ preserves the standard finite adelic lattice (and hence the scaled vacuum lattice), the vacuum phase, the Heisenberg bicharacter, and Haar measure. To see that its finite multiplier equals $`1`$, let $`s`$ be the chosen saturating matrix for $`u`$; its defining conditions give integral $`s`$ and $`s^{-1}=L+M_0u`$ with $`L`$ and $`M_0`$ integral. Since $`u`$ is integral, $`s^{-1}`$ is integral as well, so $`\det(s)`$ is an integral finite idele unit in $`\widehat{\mathcal O}_E^\times`$. Extending $`\det(s)`$ by $`1`$ at every infinite place yields an idele of idelic norm $`1`$ whose value under the splitting character $`\upsilon`$ of the [Weil datum](../definitions/grh_weil_data.md) is $`\prod_{w\mid\infty}1/|1|=1`$, so the full finite multiplier is $`1`$. Changing variables in the Weil integral and using the reproducing identity therefore shows that the untwisted Weil operator $`\omega_{\mathrm{Hom}(W,T)}(u)`$ acts by $`f\mapsto f\circ u^{-1}`$ and fixes the vacuum $`\varphi^\circ`$. By Heisenberg covariance, this untwisted operator commutes with every Heisenberg translation and with the lattice average in the naming operator $`\mathcal N_P`$, since every translation vector appearing in $`\mathcal N_P`$ is supported on $`P\cup\bar P=S\cup\bar S`$, where $`u`$ acts as the identity. Hence $`\omega_{\mathrm{Hom}(W,T)}(u)`$ fixes each named vacuum vector. By [the compatibility of finite Weil operators with integration](grh_pair_weil_integrated_fin.md), $`\omega_{\alpha,\beta}((1,k),1)`$ commutes with archimedean integration against the real Fock vector, so it acts on each of the two local data simply by multiplication by the inverse of its second pair character evaluated on $`\det_{\!f}k`$, the determinant of $`(1,k)`$. The equality $`\nu(\det_{\!f}k)=\chi(\det k_S)=1`$ follows from [the value](grh_nu_det_of_mem_kf.md) of $`\nu`$ on determinants of $`K_f`$, and $`\upsilon_{U(1)}(\det_{\!f}k)=1`$ follows from [the triviality](grh_upsilon_u1_det_of_mem_kf.md) of $`\upsilon_{U(1)}`$ on such determinants. Both second characters, $`\lambda`$ and $`\beta'`$, therefore have value $`1`$. The two theta integrals are invariant under the required right translation by the equivariance of the theta integral, and so is their difference.

Finally, take an integral partner pair from the statement. Every $`k\in\mathrm{GL}_n(O)`$ has determinant in $`O^\times`$. [The value of the local character on units](grh_local_char_apply_of_is_unit.md) gives the same value $`\prod_{w\in S}\psi_w(\det k\bmod w)`$ on this determinant for exponents $`0`$ and $`N`$. Thus the support and value conditions for an integral partner hold with $`\omega_N`$ in place of $`\chi`$. Since $`\Psi`$ is locally constant, [the membership of partner pairs in the matching pairs](grh_mem_matching_pairs.md) with the tame structure for $`\omega_N`$ puts $`(\Phi,\Psi)`$ in $`P_0`$. Its second projection lies in $`M`$, and the identity proved on $`P_0`$ gives the asserted value of $`\mathcal D\Psi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/ExchangeDifference.lean#L26-L60)

```lean
/-- For W of even rank, rapid v, v′ and c ∈ ℂ, there are a space M of data and a linear 𝒟
satisfying `IsEquivariantLift` such that for integral partners Φ, Ψ with Ψ locally constant, Ψ
∈ M and 𝒟Ψ = `thetaLarge` Φ − c·`thetaSmall` Ψ. -/
lemma exists_isEquivariantLift σ (hn : 2 ∣ card n) {v v'} (hv : IsRapidDatum v) (hv' :
  IsRapidDatum v') (c : ℂ) : ∃ M 𝒟, IsEquivariantLift
  𝔠 W (localChar _ (υ ^ card b) (card b))⁻¹ M 𝒟 ∧ ∀ {Φ Ψ}, IsLocallyConstant Ψ →
  IsPartner O σ 𝔠.χ Φ Ψ → Ψ ∈ M ∧ 𝒟 Ψ = thetaLarge W V 𝔠 v Φ - c • thetaSmall W V' 𝔠 v' Ψ := by
  obtain ⟨⟨Λ, H⟩, ⟨Λ', H'⟩, r, r'⟩ := exists_linear_thetaIntegral W V ..,
    exists_linear_thetaIntegral W V' .., 𝔠.readsAt, 𝔠.readsAt.star
  have e := matchingPairs.exists_linear_factor _ σ (𝔠.tameLocalChar (card n))
    (Λ ∘ₗ ⟨⟨(localDatum W V v · r), ?_⟩, ?_⟩) fun g Φ hΦ ↦ ?_
  let l := e.choose - c • Λ' ∘ₗ ⟨⟨fun Ψ ↦ localDatum W V' v' (Ψ ·ᵀ) r', ?_⟩, ?_⟩
  have e {p} m : l _ = _ := congr($((e.choose_spec p m).trans (H (r.isTargetBounded hv m.1.1) :)) -
    c • $(H' (r'.isTargetBounded hv' m.1.2.transpose_mem_schwartzBruhat)))
  refine ⟨.map (.snd ..) _, _, ⟨fun _ ⟨_, m, e⟩ ↦ e ▸ m.1.2, ?_, ?_, ?_⟩, fun h ⟨p, q, _⟩ ↦ (fun m ↦
    ⟨⟨_, m, rfl⟩, e m⟩) (IsPartner.mem_matchingPairs (𝔠.tameLocalChar _) ⟨p, q, by simp_all [intGL,
    localChar_apply_of_isUnit, ← val_det_apply, GeneralLinearGroup.map_det]⟩ h)⟩ <;> rintro _ ⟨p, m,
    rfl⟩ <;> erw [e m]
  simpa using (Space.Splitting.centreCoeff_sub (W₀ := W) (p :=
    n) (r.isTargetBounded hv m.1.1).isAutFunction_thetaIntegral
    (r'.isTargetBounded hv' m.1.2.transpose_mem_schwartzBruhat).isAutFunction_thetaIntegral c 1).1
  intro g hg; have q := matchingPairs.translate_mem _ σ m (atPlaces _ g⁻¹); use ⟨_, q,
    rfl⟩; erw [e q]
  any_goals simp only [sub_def, Pi.smul_apply, ← thetaIntegral_pairWeil (_, 1, 1)]
  simp +contextual [localDatum, ↓pairWeil_integrated_fin, ↓pairWeil_name_on r.1 (hΨ :=
    r.isSchwartzBruhat q.1.1), ↓pairWeil_name_on r'.1 (hΨ :=
    r'.isSchwartzBruhat q.1.2.transpose_mem_schwartzBruhat), Gf.mem_supportedOn.1 hg, ↓detOn_star,
    AutChar.spaceChar, ← Pi.smul_def,
    eq_mul_inv_of_mul_eq (spaceChar_rankTwist hn), -smul_eq_mul, ↓localChar_det, υ_star, -coe_comp]
  simp [sq, mul_pow, ← card_congr σ, field, pow_add, thetaIntegral, pairTheta]
  simp_all [↓r.pairWeil_localDatum_of_mem_Kf m.1.1, ↓r'.pairWeil_localDatum_of_mem_Kf
    m.1.2.transpose_mem_schwartzBruhat, rankTwist, -coe_comp]
  any_goals simp [localDatum, ← add_def, ← Pi.smul_def, -smul_eq_mul]
  ext x; obtain ⟨⟨k, _, rfl⟩, d, _⟩ := 𝔠.exists_atPlaces_eq g, r.isTargetBounded hv hΦ,
    r.isSchwartzBruhat hΦ
  erw [H d, ← mul_one x, ← thetaIntegral_pairWeil (1, ↑k⁻¹),
    ← H (Exists₂.imp (by simp_all [pairTheta, pairWeil, rep_apply_apply, ← map_mul]) d),
    pairWeil_integrated_fin, pairWeil_name_on] <;> simp_all [r.1, spaceChar_rankTwist]
```
