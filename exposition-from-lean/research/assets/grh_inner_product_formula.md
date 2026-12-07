---
type: lemma
title: "Rallis inner product formula in doubling form for clean data in Weil's range"
status: draft
source:
  kind: note
depends_on: [grh_exists_rat_norm_le_height, grh_pair_weil_box_prod_source, grh_theta_box_prod_source, grh_pair_weil_neg_source, grh_exists_theta_neg_source, grh_siegel_weil, grh_theta_normalised_torus_le, grh_zero_term_graph_splitting, grh_exists_graph_eq_of_zero_term_ne_zero, grh_rat_embed_injective, grh_data_inner_omega, lib_adelic_quotient_finite_volume_reductive, lib_fubini_tonelli, lib_tonelli_nonnegative, grh_gap_zero_term_congr]
uses_definitions: [grh_weil_data, grh_space_2, grh_space_hom, grh_aut_char, grh_is_clean, grh_rapid_functions, grh_weil_matrix_coeff, grh_pair_weil, grh_data_inner, grh_space_petersson, grh_space_lift, grh_pair_theta_ker, grh_space_quot_measure, grh_theta_kernel, grh_theta_kernel_swap, grh_space_gamma, grh_rat_embed, grh_space_height, grh_space_is_rapid, grh_is_cutoff, grh_space_sum, grh_space_neg, grh_g_neg, grh_norm_neg_one_idele, grh_std_map, grh_box_prod, grh_upsilon_u1, grh_space_theta, grh_splitting, grh_std_space_2, grh_splitting_zero_term, grh_splitting_levi, grh_dyadic_diag, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "inner_product_formula"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "150-195"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,m,t)`$. Write $`G_S=G(E,s)`$ and $`G_T=G(E,t)`$ for their adelic unitary groups, and $`\mu_{G_S}`$ for the Haar measure on $`G_S`$ that is the product of the Cayley-chart Haar measures at the infinite places and the Haar measure on $`G_f(E,n)`$ giving mass one to the integral subgroup. Put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md), with adelic vacuum model $`\mathcal S(V)`$ and [pairing](../definitions/grh_data_inner.md) $`\langle\ ,\ \rangle_V`$. Let $`a,b`$ be [automorphic characters](../definitions/grh_aut_char.md) of the norm-one adeles of $`E`$, and assume

```math
2|n|<|m|.
```

Let $`f\in\mathcal S(V)`$ be [clean](../definitions/grh_is_clean.md), let $`f'\in\mathcal S(V)`$ be arbitrary, and let $`y,y'\in\mathcal A^{\mathrm{rd}}(S)`$ be [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md). For $`g\in G_S`$ put

```math
k(g)=c^b_{f,f'}(g)\,\bigl\langle y',\,y(\,\cdot\,g)\bigr\rangle_S ,
```

where $`c^b_{f,f'}(g)=\langle f',\omega_{1,b}(g,1)f\rangle_V`$ is the [Weil matrix coefficient](../definitions/grh_weil_matrix_coeff.md) for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{1,b}`$, and $`\langle y',y(\cdot\,g)\rangle_S`$ is the [Petersson product](../definitions/grh_space_petersson.md) on $`S`$ of $`y'`$ with the right translate $`z\mapsto y(zg)`$. Then $`k`$ is $`\mu_{G_S}`$-integrable, and

```math
\bigl\langle\Theta_{a,b}(f',y'),\,\Theta_{a,b}(f,y)\bigr\rangle_T=\mu_T(G_T)\int_{G_S}k(g)\,d\mu_{G_S}(g).
```

Here $`\Theta_{a,b}(\varphi,y)`$ is the [theta lift](../definitions/grh_space_lift.md) for the [theta kernel of the pair](../definitions/grh_pair_theta_ker.md) $`\mathcal K^{S,T}_{a,b}`$, $`\langle\ ,\ \rangle_T`$ is the Petersson product on $`T`$, and $`\mu_T(G_T)`$ is the total mass, read as a real number, of the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) $`\mu_T`$ on $`G_T`$.

## Proof

The idea is Rallis's doubling argument. The product $`\overline{\theta_{f'}y'}\,\theta_fy`$, where $`\theta_{f'}y'`$ and $`\theta_fy`$ denote the integrands of the theta lifts for $`(f',y')`$ and $`(f,y)`$, respectively, at independent source points and a common target point, is a single theta function on $`\mathrm{Hom}(S\oplus S^-,T)`$; the Siegel–Weil formula turns its integral over $`G_T`$ into a sum of zero terms over the Lagrangians of $`S\oplus S^-`$; for clean $`f`$ only the graphs of rational isometries contribute, and the resulting sum over $`\Gamma_S`$ unfolds the second quotient integral into an integral over all of $`G_S`$.

**Notation.** Write $`G=G_S=G(E,s)`$, $`\mu=\mu_{G_S}`$, $`\Gamma=\Gamma_S`$, $`\Lambda=U(J_S)(E)=\{\delta\in\mathrm{GL}_n(E):\delta^*J_S\delta=J_S\}`$, and $`\iota\colon\Lambda\to G`$, $`\iota(\delta)=x_S^{-1}\delta x_S`$, for the [rational embedding](../definitions/grh_rat_embed.md); by definition $`\Gamma=\iota(\Lambda)`$ ([image of the rational group](../definitions/grh_space_gamma.md)). Let $`\nu`$ be the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) of $`S`$ on $`G`$: $`\nu=\beta\mu`$ with $`\beta\colon G\to[0,\infty]`$ the chosen cutoff for counting measure on $`\Gamma`$. By [definition of the Petersson product](../definitions/grh_space_petersson.md), $`\langle F,F'\rangle_S=\int_G\overline{F}F'\,d\nu`$, and likewise $`\langle\ ,\ \rangle_T`$ uses $`\mu_T`$. Put $`X=\mathcal S(V)`$ with its $`L^1`$ norm $`\|\cdot\|`$, let $`\theta=\theta_V`$ be the [theta functional](../definitions/grh_space_theta.md) of $`V`$ (a continuous linear functional, with norm $`\|\theta\|`$), write $`\omega=\omega_{a,b}`$ and, for $`p\in G`$,

```math
W(p)=\omega_{1,b}(p,1),
```

a continuous linear operator on $`X`$. Write $`\langle\ ,\ \rangle_V`$ for the [data pairing](../definitions/grh_data_inner.md). By the [definition of the theta lift](../definitions/grh_space_lift.md) for the [pair theta kernel](../definitions/grh_pair_theta_ker.md) $`\mathcal K^{S,T}_{a,b}`$, whose representation is $`\omega`$ and whose functional is $`\theta`$,

```math
\Theta_{a,b}(\varphi,z)(h)=\int_G\theta\bigl(\omega(g,h)\varphi\bigr)\,z(g)\,d\nu(g)\qquad(\varphi\in X,\ h\in G_T).
```

All integrals of complex-valued functions are Bochner integrals; every one of them below is shown to have an integrable integrand.

**Step 0 (standing facts).**

(0a) *The groups and measures.* At each infinite place the factor of $`G`$ or $`G_T`$ is $`U(D)`$, where $`D=\mathrm{diag}(s)`$ or $`D=\mathrm{diag}(t)`$, respectively. It is a closed subgroup of the corresponding complex general linear group, since it is the inverse image of $`\{D\}`$ under the continuous map $`u\mapsto u^*Du`$. Each factor is therefore locally compact, Hausdorff and second countable. The corresponding finite adelic unitary group has these properties as well, so they pass to the finite products defining $`G`$ and $`G_T`$. As recorded in the statement, $`\mu`$ is a Haar measure; it is left invariant and $`\sigma`$-finite. Since $`x_S^*J_{S,\mathbb A}x_S=J_{s,\mathbb A}`$, conjugation $`g\mapsto x_Sgx_S^{-1}`$ is an isomorphism of topological groups from $`G`$ onto the adelic points of the unitary group of the nondegenerate Hermitian matrix $`J_S`$ (see (0c)), a connected reductive group over the maximal totally real subfield of $`E`$; it carries $`\Gamma`$ onto the rational points and $`\mu`$ to a Haar measure. By [finite volume of adelic quotients of unitary groups](../library/borel_finiteness_properties/assets/lib_adelic_quotient_finite_volume_reductive.md), $`\Gamma`$ is discrete in $`G`$ and $`\Gamma\backslash G`$ has finite volume for $`\mu`$ (any Haar measure may be used, since Haar measures differ by a positive scalar). A discrete subgroup of a second-countable locally compact group is countable and has a Borel fundamental domain $`\mathcal D`$, so $`G=\bigsqcup_{\gamma\in\Gamma}\gamma\mathcal D`$ and $`\mu(\mathcal D)=\mathrm{vol}(\Gamma\backslash G)<\infty`$. The indicator of $`\mathcal D`$ is a [cutoff](../definitions/grh_is_cutoff.md) for counting measure on $`\Gamma`$, so a cutoff exists and the chosen $`\beta`$ is one:

```math
\beta\ \text{is measurable and}\ \sum_{\gamma\in\Gamma}\beta(\gamma g)=1\qquad(g\in G).
```

In particular $`0\le\beta\le1`$ (the term $`\gamma=1`$). Using the decomposition, Tonelli for the countable sum, the left invariance of $`\mu`$ under each $`\gamma`$, and the cutoff identity,

```math
\nu(G)=\int_G\beta\,d\mu=\sum_{\gamma\in\Gamma}\int_{\mathcal D}\beta(\gamma g)\,d\mu(g)=\int_{\mathcal D}\sum_{\gamma\in\Gamma}\beta(\gamma g)\,d\mu(g)=\mu(\mathcal D)<\infty .
```

So $`\nu`$ is a finite measure. The same argument for $`T`$ shows that $`\mu_T`$ is a finite measure, so $`\mu_T(G_T)`$ is a finite real number. Continuous functions on $`G`$, $`G\times G`$ or $`G\times G\times G_T`$ are measurable for the product $`\sigma`$-algebras, since these spaces are second countable. Tonelli's and Fubini's theorems ([nonnegative form](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md), [integrable form](../library/folland_real_analysis/assets/lib_fubini_tonelli.md)) apply to all products of $`\nu,\mu,\mu_T`$ and counting measure on the countable set $`\Gamma`$, which are $`\sigma`$-finite.

(0b) *The rational embedding.* $`\iota`$ is a group homomorphism, injective by [injectivity of the rational embedding](grh_rat_embed_injective.md), with image $`\Gamma`$; so $`\iota\colon\Lambda\to\Gamma`$ is a bijection and $`\iota(\delta)^{-1}=\iota(\delta^{-1})`$.

(0c) *The Gram matrix of $`S`$ is Hermitian and invertible.* The diagonal embedding $`E\to\mathbb A_E`$ is an injective ring homomorphism commuting with the involutions (CM conjugation commutes with every complex embedding of the CM field $`E`$). From $`x_S^*J_{S,\mathbb A}x_S=J_{s,\mathbb A}`$ we get $`J_{S,\mathbb A}=(x_S^*)^{-1}J_{s,\mathbb A}x_S^{-1}`$, which is Hermitian because $`J_{s,\mathbb A}`$ is; so $`(J_S^*)_{\mathbb A}=(J_{S,\mathbb A})^*=J_{S,\mathbb A}`$ and, by injectivity, $`J_S^*=J_S`$. Also $`(\det J_S)_{\mathbb A}=\det J_{S,\mathbb A}`$ is a unit of $`\mathbb A_E`$, so $`\det J_S\ne0`$.

(0d) *Representation identities.* By the [definition of the twisted Weil representation](../definitions/grh_pair_weil.md), for any pair of spaces (here $`(S,T)`$, and below also $`(D,T)`$) and characters $`c,d`$, $`\omega_{c,d}(g,h)=c(\det h)\,d(\det g)^{-1}\,\omega_V(\rho_{\mathrm{Hom}}(g,h))`$ is multiplicative in $`(g,h)`$ and $`\omega_{c,d}(1,1)=1`$; characters take the value $`1`$ at $`\det1=1`$. Hence:

- $`\omega_{c,d}(1,h)`$ does not depend on $`d`$, and $`\omega(p,1)=a(1)b(\det p)^{-1}\omega_V(\rho_{\mathrm{Hom}}(p,1))=W(p)`$;
- since $`(p,h)=(1,h)(p,1)`$, $`\omega(p,h)=\omega(1,h)\,W(p)`$; and $`W(pq)=W(p)W(q)`$, $`W(1)=1`$.

By properties 3 and 4 of the pair theta kernels $`\mathcal K^{S,T}_{a,b}`$ and $`\mathcal K^{S,T}_{1,b}`$ ([theta kernel](../definitions/grh_theta_kernel.md)): $`((g,h),\varphi)\mapsto\omega(g,h)\varphi`$ and $`(p,\varphi)\mapsto W(p)\varphi`$ are jointly continuous, and for $`\gamma\in\Gamma`$ (taking the identity, which lies in the subgroup $`\Gamma_T`$, in the second slot)

```math
\theta\bigl(\omega(\gamma g,h)\varphi\bigr)=\theta\bigl(\omega(g,h)\varphi\bigr)\qquad(g\in G,\ h\in G_T,\ \varphi\in X). \qquad\text{(0.1)}
```

(0e) *Claim 1: the data pairing.* $`\langle\ ,\ \rangle_V`$ is conjugate-linear in the first and linear in the second variable, with $`|\langle\varphi,\psi\rangle_V|\le\|\varphi\|\,\|\psi\|`$ ([data pairing](../definitions/grh_data_inner.md)), and for every $`p\in G`$,

```math
\langle W(p)\varphi,W(p)\psi\rangle_V=\langle\varphi,\psi\rangle_V .
```

*Proof.* Put $`\lambda=b(\det p)^{-1}`$, a complex number of modulus one, and $`U=\omega_V(\rho_{\mathrm{Hom}}(p,1))`$. Then $`\langle\lambda U\varphi,\lambda U\psi\rangle_V=\bar\lambda\lambda\langle U\varphi,U\psi\rangle_V=\langle\varphi,\psi\rangle_V`$, the last step by [invariance of the data pairing under the Weil representation](grh_data_inner_omega.md). $`\square`$

(0f) *The automorphic functions.* By the [definition of rapidly decreasing functions](../definitions/grh_rapid_functions.md), $`y`$ and $`y'`$ are continuous, left $`\Gamma`$-invariant, and for every $`B\in\mathbb N`$ there is $`C_B(y)`$ with $`|y(g)|\mathrm{ht}_S(g)^B\le C_B(y)`$ for all $`g`$ (and likewise for $`y'`$), where $`\mathrm{ht}_S\ge0`$ is the [height](../definitions/grh_space_height.md). With $`B=0`$: $`|y|\le C_0(y)`$ and $`|y'|\le C_0(y')`$.

**Step 1 (rational translates with controlled operator norm).** The [swapped kernel](../definitions/grh_theta_kernel_swap.md) $`K=(\mathcal K^{S,T}_{1,b})^{\mathrm{swap}}`$ is a theta kernel for $`(T,S)`$ on the Banach space $`X`$, with $`\omega_K(h,g)=\omega_{1,b}(g,h)`$. Apply [polynomial growth of operator norms at rational translates](grh_exists_rat_norm_le_height.md) to $`K`$ with the fixed element $`1\in G_T`$, and fix one admissible exponent $`B\in\mathbb N`$. For every $`g\in G`$ choose $`\eta(g)\in\Gamma`$ with

```math
\|W(p_g)\|\le2^B\mathrm{ht}_S(g)^B,\qquad p_g:=\eta(g)g .
```

Put $`F_g=y(g)\,W(p_g)f`$ and $`F'_x=y'(x)\,W(p_x)f'`$ for $`g,x\in G`$. By (0f) with this $`B`$,

```math
\|F_g\|\le|y(g)|\,2^B\mathrm{ht}_S(g)^B\|f\|\le M\|f\|,\qquad \|F'_x\|\le M'\|f'\|, \qquad\text{(1.1)}
```

where $`M=2^BC_B(y)`$ and $`M'=2^BC_B(y')`$.

*Claim 2.* For all $`g\in G`$ and $`h\in G_T`$, $`\theta(\omega(g,h)f)\,y(g)=\theta(\omega(1,h)F_g)`$, and similarly with $`f',y',F'`$.

*Proof.* By (0d), $`\omega(1,h)F_g=y(g)\,\omega(1,h)W(p_g)f=y(g)\,\omega(\eta(g)g,h)f`$, and by (0.1) with $`\gamma=\eta(g)\in\Gamma`$, $`\theta(\omega(\eta(g)g,h)f)=\theta(\omega(g,h)f)`$. $`\square`$

**Step 2 (the lifts as integrals over $`G\times G`$).** Fix $`h\in G_T`$ and put $`u_h(g)=\theta(\omega(g,h)f)y(g)`$ and $`u'_h(x)=\theta(\omega(x,h)f')y'(x)`$. These are continuous (joint continuity of $`\omega`$, continuity of $`\theta`$, $`y`$, $`y'`$), and by Claim 2 and (1.1),

```math
|u_h(g)|\le\|\theta\|\,\|\omega(1,h)\|\,M\|f\|,\qquad |u'_h(x)|\le\|\theta\|\,\|\omega(1,h)\|\,M'\|f'\| .
```

Being bounded and measurable on the finite measure space $`(G,\nu)`$, they are $`\nu`$-integrable, and $`\Theta_{a,b}(f,y)(h)=\int u_h\,d\nu`$, $`\Theta_{a,b}(f',y')(h)=\int u'_h\,d\nu`$. The complex conjugate of an integral is the integral of the conjugate, and by Fubini for the bounded function $`(x,g)\mapsto\overline{u'_h(x)}u_h(g)`$ on the finite measure space $`(G\times G,\nu\otimes\nu)`$,

```math
\overline{\Theta_{a,b}(f',y')(h)}\,\Theta_{a,b}(f,y)(h)=\int_{G\times G}Q(x,g,h)\,d(\nu\otimes\nu)(x,g),\qquad Q(x,g,h):=\overline{u'_h(x)}\,u_h(g). \qquad\text{(2.1)}
```

By Claim 2, $`Q(x,g,h)=\overline{\theta(\omega(1,h)F'_x)}\,\theta(\omega(1,h)F_g)`$, and $`Q`$ is continuous on $`G\times G\times G_T`$.

**Step 3 (doubling).** Let $`S^-`$ be the [negation](../definitions/grh_space_neg.md) of $`S`$ (Gram matrix $`-J_S`$, signs $`-s`$, frame $`\varepsilon_{\mathbb A}x_S`$, with $`\varepsilon_{\mathbb A}`$ the [chosen idele with finite component of norm](../definitions/grh_norm_neg_one_idele.md) $`-1`$) and $`D=S\oplus S^-`$ the [direct sum](../definitions/grh_space_sum.md), indexed by $`n\sqcup n`$ with signs $`s\sqcup(-s)`$ and Gram matrix $`J_D=\mathrm{diag}(J_S,-J_S)`$. Let $`\boxtimes`$ be the [box product](../definitions/grh_box_prod.md) $`\mathcal S(\mathrm{Hom}(S,T))\times\mathcal S(\mathrm{Hom}(S^-,T))\to\mathcal S(\mathrm{Hom}(D,T))`$ along $`(m\times n)\sqcup(m\times n)\to m\times(n\sqcup n)`$; it is a bounded bilinear map, so $`\|\varphi\boxtimes\psi\|\le K_\boxtimes\|\varphi\|\,\|\psi\|`$ for a constant $`K_\boxtimes`$. Let $`N`$, $`(N\varphi)(Y)=\overline{\varphi(\varepsilon_{\mathbb A}^{-1}Y)}`$, be the negation transport; it is the [semilinear transport](../definitions/grh_std_map.md) for complex conjugation, hence conjugate-linear and isometric. Let $`c=c_{S,T}`$ be the same phase fixed in [the graph zero-term formula](grh_zero_term_graph_splitting.md) and [the clean-data graph criterion](grh_exists_graph_eq_of_zero_term_ne_zero.md), chosen using [the conjugation property of the negation transport](grh_exists_theta_neg_source.md): $`|c|=1`$ and $`\theta_{\mathrm{Hom}(S^-,T)}(cN\psi)=\overline{\theta(\psi)}`$ for all $`\psi\in X`$. The doubled datum is $`\Delta(\varphi',\varphi)=\varphi\boxtimes(cN\varphi')`$; it is linear in $`\varphi`$, conjugate-linear in $`\varphi'`$, and $`\|\Delta(\varphi',\varphi)\|\le K_\boxtimes\|\varphi\|\,\|\varphi'\|`$. Put

```math
d_{x,g}=\Delta(F'_x,F_g),\qquad \|d_{x,g}\|\le K_1:=K_\boxtimes MM'\|f\|\,\|f'\| \qquad\text{(3.1)}
```

by (1.1). Let $`\upsilon_1`$ be the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md) and $`\omega^D=\omega^{D,T}_{\upsilon_1^{|n|},1}`$; since $`|n\sqcup n|=2|n|`$, this is the representation $`\omega^{\mathrm{sp}}`$ of the pair $`(D,T)`$ appearing in the Siegel–Weil formula below ($`\lfloor2|n|/2\rfloor=|n|`$).

*Claim 3.* For all $`x,g\in G`$ and $`h\in G_T`$, $`Q(x,g,h)=\theta_{\mathrm{Hom}(D,T)}\bigl(\omega^D(1,h)\,d_{x,g}\bigr)`$.

*Proof.* Put $`a_-=a^{-1}\upsilon_1^{|n|}`$ and $`b_-=b^{-1}\upsilon_1^{|m|}`$, so that $`\upsilon_1^{|n|}=a\,a_-`$. The identity of $`G(E,s\sqcup(-s))`$ is the block-diagonal element with blocks $`1\in G(E,s)`$ and $`1^-=1\in G(E,-s)`$ ([sign reversal](../definitions/grh_g_neg.md)). By (0d) the source character at the identity is irrelevant, so $`\omega^D(1,h)=\omega^{D,T}_{aa_-,b_-}(1,h)`$, and [the pair action respects box products in the source](grh_pair_weil_box_prod_source.md) (with target characters $`a,a_-`$ and common source character $`b_-`$) gives

```math
\omega^D(1,h)\bigl(F_g\boxtimes cNF'_x\bigr)=\omega^{S,T}_{a,b_-}(1,h)F_g\;\boxtimes\;\omega^{S^-,T}_{a_-,b_-}(1^-,h)\bigl(cNF'_x\bigr).
```

Again by (0d), $`\omega^{S,T}_{a,b_-}(1,h)=\omega(1,h)`$. By linearity and [the intertwining property of the negation transport](grh_pair_weil_neg_source.md) at $`g=1`$, $`\omega^{S^-,T}_{a_-,b_-}(1^-,h)(cNF'_x)=c\,N(\omega(1,h)F'_x)`$. Applying [theta factorization for a sum in the source](grh_theta_box_prod_source.md) and then the defining property of $`c`$,

```math
\theta_{\mathrm{Hom}(D,T)}\bigl(\omega^D(1,h)d_{x,g}\bigr)=\theta(\omega(1,h)F_g)\cdot\theta_{\mathrm{Hom}(S^-,T)}\bigl(cN(\omega(1,h)F'_x)\bigr)=\theta(\omega(1,h)F_g)\,\overline{\theta(\omega(1,h)F'_x)},
```

which is $`Q(x,g,h)`$. $`\square`$

**Step 4 (Siegel–Weil and the majorant).**

*Claim 4.* The matrices $`k_1=\begin{pmatrix}1\\-1\end{pmatrix}`$, $`l_1=\begin{pmatrix}1\\1\end{pmatrix}\tfrac12J_S^{-1}`$ in $`E^{(n\sqcup n)\times n}`$, with the empty matrix, form a complete splitting $`P_1`$ of $`D`$ indexed by $`n`$, i.e. a [splitting](../definitions/grh_splitting.md) of $`D`$ relative to the [standard space](../definitions/grh_std_space_2.md) $`I_\varnothing`$ on the empty index set.

*Proof.* By (0c), $`J_S^{-1}`$ exists and $`(J_S^{-1})^*=J_S^{-1}`$; also $`(\tfrac12)^*=\tfrac12`$. Then

```math
k_1^*J_Dk_1=J_S+(-1)(-J_S)(-1)=0,\qquad l_1^*J_Dl_1=\tfrac14J_S^{-1}\bigl(J_S-J_S\bigr)J_S^{-1}=0,\qquad l_1^*J_Dk_1=\tfrac12J_S^{-1}\bigl(J_S+(-J_S)(-1)\bigr)=1_n .
```

The three conditions involving the empty matrix are equalities of empty matrices, and $`|n\sqcup n|=0+2|n|`$. $`\square`$

Since $`2|n|<|m|`$, the [Siegel–Weil formula](grh_siegel_weil.md) applies to the space $`D`$, the space $`T`$ and the complete splitting $`P_1`$ indexed by $`n`$. With $`Z_L`$ the zero term along a Lagrangian $`L`$ of $`D`$ (as defined there), it gives

```math
C_Z:=\sum_L\|Z_L\|<\infty, \qquad\text{(4.1)}
```

and, for every $`\varphi\in\mathcal S(\mathrm{Hom}(D,T))`$, $`\mu_T`$-integrability of $`h\mapsto\theta_{\mathrm{Hom}(D,T)}(\omega^D(1,h)\varphi)`$ with

```math
\int_{G_T}\theta_{\mathrm{Hom}(D,T)}\bigl(\omega^D(1,h)\varphi\bigr)\,d\mu_T(h)=\mu_T(G_T)\sum_LZ_L(\varphi). \qquad\text{(4.2)}
```

The series is absolutely convergent, since $`\sum_L|Z_L(\varphi)|\le\sum_L\|Z_L\|\,\|\varphi\|=C_Z\|\varphi\|`$.

[The integrable majorant along the normalised torus](grh_theta_normalised_torus_le.md), applied to the same data, gives a measurable $`N_T\colon G_T\to[0,\infty]`$ with $`\int N_T\,d\mu_T<\infty`$ and $`|\theta_{\mathrm{Hom}(D,T)}(\omega^D(1,h)A_x\varphi)|\le N_T(h)\|\varphi\|`$ for all $`h`$, all $`x\colon n\to\mathbb N`$ and all $`\varphi`$.

*Claim 5.* For the zero exponent $`x=0`$ the operator $`A_x`$ is the identity.

*Proof.* The scalar is $`((2^{d_\infty})^0)^{-|m|}=1`$; the [dyadic diagonal matrix](../definitions/grh_dyadic_diag.md) with all exponents $`0`$ is the identity; the [Levi homomorphism](../definitions/grh_splitting_levi.md) sends $`(1,1)`$ to $`1`$; and $`\omega^D(1,1)`$ is the identity operator. $`\square`$

Hence $`|\theta_{\mathrm{Hom}(D,T)}(\omega^D(1,h)\varphi)|\le N_T(h)\|\varphi\|`$, and with Claim 3 and (3.1),

```math
|Q(x,g,h)|\le K_1N_T(h)\qquad(x,g\in G,\ h\in G_T). \qquad\text{(4.3)}
```

**Step 5 (exchanging the $`T`$-integral with the $`S`$-integrals).** By (4.3) and Tonelli, $`\int_{G\times G\times G_T}|Q|\,d(\nu\otimes\nu\otimes\mu_T)\le K_1\,\nu(G)^2\int N_T\,d\mu_T<\infty`$, and $`Q`$ is continuous, hence measurable. By Fubini, $`h\mapsto\int_{G\times G}Q(x,g,h)\,d(\nu\otimes\nu)`$ is $`\mu_T`$-integrable and its integral may be computed in the other order. By (2.1) and the definition of the Petersson product on $`T`$, then Claim 3 and (4.2) with $`\varphi=d_{x,g}`$,

```math
\bigl\langle\Theta_{a,b}(f',y'),\Theta_{a,b}(f,y)\bigr\rangle_T=\int_{G\times G}\int_{G_T}Q(x,g,h)\,d\mu_T(h)\,d(\nu\otimes\nu)(x,g)=\int_{G\times G}\mu_T(G_T)\sum_LZ_L(d_{x,g})\,d(\nu\otimes\nu)(x,g). \qquad\text{(5.1)}
```

**Step 6 (only graph Lagrangians contribute).** For $`\delta\in\Lambda`$ let $`L_\delta=\{(\delta v,-v):v\in E^n\}`$, the Lagrangian of $`D`$ described in [the zero-term formula along graphs](grh_zero_term_graph_splitting.md). Put $`\Phi(x,z)=c^b_{f,f'}(z)\,\overline{y'(x)}\,y(xz)`$ on $`G\times G`$, where $`c^b_{f,f'}(z)=\langle f',W(z)f\rangle_V`$ is the [Weil matrix coefficient](../definitions/grh_weil_matrix_coeff.md). By (0d), (0e) and (0f), $`\Phi`$ is continuous. For $`x,g\in G`$ define

```math
\varepsilon_{x,g}\colon\Lambda\to\Gamma,\qquad \varepsilon_{x,g}(\delta)=\eta(x)^{-1}\,\iota(\delta)\,\eta(g),
```

a bijection, as a composite of the bijection $`\iota`$ of (0b) with left multiplication by $`\eta(x)^{-1}\in\Gamma`$ and right multiplication by $`\eta(g)\in\Gamma`$.

*Claim 6.* $`\delta\mapsto L_{\delta^{-1}}`$ is injective on $`\Lambda`$.

*Proof.* Suppose $`L_{\delta_1^{-1}}=L_{\delta_2^{-1}}`$ and let $`v\in E^n`$. Then $`(\delta_1^{-1}v,-v)=(\delta_2^{-1}w,-w)`$ for some $`w\in E^n`$; comparing second components, $`w=v`$, so $`\delta_1^{-1}v=\delta_2^{-1}v`$. As $`v`$ is arbitrary, $`\delta_1^{-1}=\delta_2^{-1}`$ and $`\delta_1=\delta_2`$. $`\square`$

For each Lagrangian $`L`$ of $`D`$, let $`k,k'`$ be the isotropic frames of two complete splittings with Lagrangian $`L`$. Their columns lie in $`L=L^\perp`$, so $`k'^*J_Dk=0`$. As in [Part 2 of the Siegel–Weil proof](grh_siegel_weil.md), the induced splittings of $`\mathrm{Hom}(D,T)`$ have isotropic frames $`K=J_T^{-1}\otimes(k^*J_D)^{\mathsf T}`$ and $`K'=J_T^{-1}\otimes(k'^*J_D)^{\mathsf T}`$. With $`J_H=J_T\otimes(J_D^{-1})^{\mathsf T}`$ the Gram matrix on the Hom space, the Hermitian identities for $`J_D,J_T`$ (as in (0c)) and Kronecker multiplication give

```math
K^*J_HK'=J_T^{-1}\otimes(k'^*J_Dk)^{\mathsf T}=0.
```

Both inclusions are the same empty matrix, so [zero-term congruence](grh_gap_zero_term_congr.md) gives equality of the induced zero-term operators. Composing with the same theta functional on $`\mathrm{Hom}(I_\varnothing,T)`$ identifies the $`Z_L`$ of (4.2) with the zero terms in both the graph formula of Claim 7 and the graph criterion of Claim 8.

*Claim 7.* For all $`x,g\in G`$ and $`\delta\in\Lambda`$, $`Z_{L_{\delta^{-1}}}(d_{x,g})=\Phi\bigl(x,\,x^{-1}\varepsilon_{x,g}(\delta)\,g\bigr)`$.

*Proof.* [The zero-term formula along graphs](grh_zero_term_graph_splitting.md), applied to $`\delta^{-1}\in\Lambda`$ and the data $`F_g,F'_x`$, gives $`Z_{L_{\delta^{-1}}}(\Delta(F'_x,F_g))=c^b_{F_g,F'_x}(\iota(\delta))=\langle F'_x,W(\iota(\delta))F_g\rangle_V`$. Pull out the scalars (conjugate-linearity in the first slot), insert $`1=W(p_x^{-1})W(p_x)`$ by Claim 1 with $`p=p_x^{-1}`$, and use multiplicativity of $`W`$:

```math
Z_{L_{\delta^{-1}}}(d_{x,g})=\overline{y'(x)}\,y(g)\,\bigl\langle W(p_x)f',W(\iota(\delta))W(p_g)f\bigr\rangle_V=\overline{y'(x)}\,y(g)\,\bigl\langle f',W\bigl(p_x^{-1}\iota(\delta)p_g\bigr)f\bigr\rangle_V .
```

Now $`p_x^{-1}\iota(\delta)p_g=x^{-1}\eta(x)^{-1}\iota(\delta)\eta(g)g=x^{-1}\varepsilon_{x,g}(\delta)g=:z`$, and since $`\varepsilon_{x,g}(\delta)\in\Gamma`$ and $`y`$ is left $`\Gamma`$-invariant, $`y(g)=y(\varepsilon_{x,g}(\delta)g)=y(xz)`$. So the right side is $`c^b_{f,f'}(z)\overline{y'(x)}y(xz)=\Phi(x,z)`$. $`\square`$

*Claim 8 (vanishing off graphs).* If $`L`$ is a Lagrangian of $`D`$ that is not of the form $`L_{\delta^{-1}}`$, $`\delta\in\Lambda`$, then $`Z_L(d_{x,g})=0`$ for all $`x,g`$.

*Proof.* By linearity of $`\Delta`$ in its second argument and of $`Z_L`$, $`Z_L(d_{x,g})=y(g)\,Z_L\bigl(\Delta(F'_x,\omega_{1,b}(p_g,1)f)\bigr)`$. If this were nonzero, then $`Z_L(\Delta(F'_x,\omega_{1,b}(p_g,1)f))\ne0`$, and since $`f`$ is clean, [the graph criterion for clean data](grh_exists_graph_eq_of_zero_term_ne_zero.md) (with characters $`1,b`$, group element $`p_g`$ and second datum $`F'_x`$) would give $`\delta\in\Lambda`$ with $`L=L_{\delta^{-1}}`$. $`\square`$

*Consequence.* Fix $`x,g`$. The family $`(Z_L(d_{x,g}))_L`$ is absolutely summable with $`\sum_L|Z_L(d_{x,g})|\le C_ZK_1`$ by (4.1) and (3.1). By Claim 8 it vanishes off the image of the injective map $`\delta\mapsto L_{\delta^{-1}}`$ (Claim 6), so its sum equals the sum over $`\Lambda`$; by Claim 7 and reindexing along the bijection $`\varepsilon_{x,g}`$,

```math
\sum_LZ_L(d_{x,g})=\sum_{\delta\in\Lambda}\Phi\bigl(x,x^{-1}\varepsilon_{x,g}(\delta)g\bigr)=\sum_{\gamma\in\Gamma}\Phi(x,x^{-1}\gamma g)=:\Sigma(x,g),
```

```math
\sum_{\gamma\in\Gamma}\bigl|\Phi(x,x^{-1}\gamma g)\bigr|=\sum_{\delta\in\Lambda}\bigl|Z_{L_{\delta^{-1}}}(d_{x,g})\bigr|\le\sum_L|Z_L(d_{x,g})|\le C_ZK_1. \qquad\text{(6.1)}
```

The function $`\Sigma`$ is measurable: enumerating the countable set $`\Gamma`$, it is the pointwise limit of finite partial sums of continuous functions (the series converges absolutely everywhere by (6.1)). It is bounded by $`C_ZK_1`$, hence $`\nu\otimes\nu`$-integrable, and (5.1) becomes

```math
\bigl\langle\Theta_{a,b}(f',y'),\Theta_{a,b}(f,y)\bigr\rangle_T=\mu_T(G_T)\int_{G\times G}\Sigma\,d(\nu\otimes\nu). \qquad\text{(6.2)}
```

**Step 7 (unfolding).**

*Claim 9.* (i) For measurable $`\psi\colon G\to[0,\infty]`$, $`\int_G\sum_{\gamma\in\Gamma}\psi(\gamma g)\,d\nu(g)=\int_G\psi\,d\mu`$. (ii) If $`\psi\colon G\to\mathbb C`$ is measurable, $`\int_G|\psi|\,d\mu<\infty`$ and $`\sum_{\gamma}|\psi(\gamma g)|<\infty`$ for every $`g`$, then $`g\mapsto\sum_\gamma\psi(\gamma g)`$ is $`\nu`$-integrable and $`\int_G\sum_\gamma\psi(\gamma g)\,d\nu(g)=\int_G\psi\,d\mu`$.

*Proof.* (i) Using $`\nu=\beta\mu`$, Tonelli for the countable sum, the substitution $`g\mapsto\gamma^{-1}g`$ (left invariance of $`\mu`$), Tonelli again, the reindexing $`\gamma\mapsto\gamma^{-1}`$ of $`\Gamma`$, and the cutoff identity of (0a):

```math
\int_G\sum_\gamma\psi(\gamma g)\beta(g)\,d\mu(g)=\sum_\gamma\int_G\psi(g)\beta(\gamma^{-1}g)\,d\mu(g)=\int_G\psi(g)\sum_{\gamma}\beta(\gamma g)\,d\mu(g)=\int_G\psi\,d\mu .
```

(ii) By (i) for $`|\psi|`$, $`\int_G\sum_\gamma|\psi(\gamma g)|\,d\nu(g)=\int|\psi|\,d\mu<\infty`$. The function $`g\mapsto\sum_\gamma\psi(\gamma g)`$ is measurable (limit of partial sums) and dominated by $`\sum_\gamma|\psi(\gamma g)|`$, so it is $`\nu`$-integrable. Repeating the chain of (i) with $`\psi`$ in place of $`|\psi|`$, every exchange of $`\sum_\gamma`$ and $`\int`$ is justified by Fubini for $`\mu\otimes(\text{counting measure})`$, because the corresponding expression with $`|\psi|`$ (and $`0\le\beta\le1`$) is the finite number $`\int|\psi|\,d\mu`$. $`\square`$

Fix $`x\in G`$ and apply Claim 9(i) to $`\psi_x(z)=|\Phi(x,x^{-1}z)|`$, which is continuous. By left invariance of $`\mu`$ under $`x^{-1}`$ and (6.1),

```math
\int_G|\Phi(x,z)|\,d\mu(z)=\int_G\psi_x\,d\mu=\int_G\sum_{\gamma\in\Gamma}|\Phi(x,x^{-1}\gamma g)|\,d\nu(g)\le C_ZK_1\,\nu(G).
```

Integrating over $`x`$ against $`\nu`$ and using Tonelli for the measurable function $`|\Phi|`$ on $`(G\times G,\nu\otimes\mu)`$,

```math
\int_{G\times G}|\Phi|\,d(\nu\otimes\mu)\le C_ZK_1\,\nu(G)^2<\infty,
```

so $`\Phi`$ is $`\nu\otimes\mu`$-integrable. For every $`x`$ the function $`z\mapsto\Phi(x,x^{-1}z)`$ is $`\mu`$-integrable by the display above and satisfies the summability hypothesis of Claim 9(ii) by (6.1); hence, again with left invariance of $`\mu`$,

```math
\int_G\Sigma(x,g)\,d\nu(g)=\int_G\Phi(x,x^{-1}z)\,d\mu(z)=\int_G\Phi(x,z)\,d\mu(z).
```

Integrating over $`x`$ and using Fubini twice (for the bounded measurable $`\Sigma`$ on $`\nu\otimes\nu`$, and for the integrable $`\Phi`$ on $`\nu\otimes\mu`$),

```math
\int_{G\times G}\Sigma\,d(\nu\otimes\nu)=\int_G\int_G\Phi(x,z)\,d\mu(z)\,d\nu(x)=\int_{G\times G}\Phi\,d(\nu\otimes\mu)=\int_G\int_G\Phi(x,z)\,d\nu(x)\,d\mu(z). \qquad\text{(7.1)}
```

**Step 8 (identification of $`k`$ and conclusion).** Fix $`z\in G`$. The function $`x\mapsto\overline{y'(x)}\,y(xz)`$ is continuous and bounded by $`C_0(y')C_0(y)`$, hence $`\nu`$-integrable, and its integral is the Petersson product $`\langle y',y(\cdot\,z)\rangle_S`$ of $`y'`$ with the right translate $`x\mapsto y(xz)`$. Therefore

```math
\int_G\Phi(x,z)\,d\nu(x)=c^b_{f,f'}(z)\,\bigl\langle y',y(\cdot\,z)\bigr\rangle_S=k(z)\qquad(z\in G).
```

Since $`\Phi`$ is $`\nu\otimes\mu`$-integrable, Fubini shows that $`z\mapsto\int_G\Phi(x,z)\,d\nu(x)=k(z)`$ is $`\mu`$-integrable, which is the first assertion, and that $`\int_Gk\,d\mu`$ is the last expression in (7.1). Combining (6.2) and (7.1),

```math
\bigl\langle\Theta_{a,b}(f',y'),\Theta_{a,b}(f,y)\bigr\rangle_T=\mu_T(G_T)\int_{G\times G}\Phi\,d(\nu\otimes\mu)=\mu_T(G_T)\int_{G_S}k(g)\,d\mu_{G_S}(g),
```

where $`\mu_T(G_T)`$ is the total mass read as a real number by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), using finiteness from (0a). $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L150-L195)

```lean
lemma inner_product_formula (h : 2 * card n < card m) a b {f} (hf : IsClean f) {y y'} (hy :
  y ∈ S.rapidFunctions) (hy' : y' ∈ S.rapidFunctions) (f' :=
  f) : let k g := weilMatrixCoeff b f f' g * S.petersson y' (rightRegular ℂ _ ℂ g y); Integrable k ∧
    T.petersson (lift (pairThetaKer S T a b) f' y') (lift (pairThetaKer S T a b) f y) =
    T.quotMeasure.real .univ * ∫ g, k g
```
