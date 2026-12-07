---
type: lemma
title: "Approximation of a Poincaré period by archimedean convolution"
status: draft
source:
  kind: note
depends_on: [grh_integral_decay_le, grh_norm_ds_coeff_le_pow, grh_le_prod_op_norm, grh_sum_vec_at_point, grh_one_le_first_minimum, grh_inf_le_first_minimum_sum, grh_std_form_sum, grh_mem_and_norm_le_of_vec_at_point, grh_sum_mem_gamma, grh_move_vec_at_point, grh_rat_embed_mul_vec_vec_at_point, grh_first_minimum_le, grh_mem_kf, grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u, grh_measure_preserving_haar_u, lib_haar_measure_uniqueness, grh_gap_analytic_at_ds_coeff]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_stably_unram, grh_hc_param_2, grh_space_move, grh_g_inf_2, grh_u_inl, grh_space_sum, grh_signed_space, grh_space_quot_measure, grh_vec_at_point, grh_to_unitary, grh_arch_coords, grh_g_mat, grh_space_gamma, grh_haar_u, grh_ds_coeff, grh_flensted_jensen, grh_num_inf_places, grh_principal_level, grh_u_sign, grh_ds_coeff_smooth, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_poincare_period_sub_le"
  module: "New.DiscreteSeries.RestrictionLemma"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/RestrictionLemma.lean"
  lines: "25-124"
  statement_hash: "704e5e57a3e4"
  proof_hash: "175548676a2e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathcal I`$ for the set of infinite places and $`f=|\mathcal I|`$. Let $`n`$ be a finite index set, let $`s:n\to\{\pm1\}`$, and let $`V=(J,p)`$ be a pointed Hermitian space with these signs. Thus $`J`$ is a matrix over $`E`$, $`p`$ is an invertible adelic matrix, and $`p^*Jp`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles, with $`J`$ embedded adelically. Assume $`E`$ contains a primitive $`5040`$th root of unity.

Write $`D_s=\mathrm{diag}(s)`$ and $`U_s=U(D_s)(\mathbb C)`$, $`G_\infty=\prod_{w\in\mathcal I}U_s`$, and $`G=G_\infty\times G_f`$, where $`G_f`$ is the unitary group of the identity matrix on the index set $`n`$ over the finite adeles of $`E`$. For a pointed space $`Y=(J_Y,p_Y)`$, write $`\Gamma_Y=p_Y^{-1}U(J_Y)(E)p_Y`$ for its rational subgroup in the corresponding adelic coordinates. Use the compact-dual Haar measure $`d\mu_{D_s}`$ (the [Cayley-chart measure](../definitions/grh_haar_u.md)) on each factor $`U_s`$, product measure on the archimedean and adelic products, and finite adelic Haar measure giving the standard integral subgroup mass one. For a finite index set $`I`$, let $`K_I(a)`$ be the principal congruence subgroup, the subgroup of the integral finite adelic unitary group on $`I`$ whose matrices are congruent to the identity entrywise modulo $`a\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the ring of everywhere-integral finite adeles. Let $`d\mu_V`$ be the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G`$ obtained from Haar measure by weighting with the chosen cutoff for the left action of $`\Gamma_V`$ with counting measure.

Fix $`F:G\to\mathbb C`$, $`S,R,d\in\mathbb R`$, $`a\in\mathcal O_E`$, and $`A\in\mathbb N`$. Assume $`F`$ is continuous, left $`\Gamma_V`$-invariant, and right invariant under some open subgroup of $`G_f`$. Assume also that $`|F(h)|\le S`$ for every $`h\in G`$ and that $`a\ne0`$. Let $`n^+=n\sqcup\{*\}`$, $`m=|n|+1`$, and $`s^+=s\sqcup(+1)`$. For each $`w\in\mathcal I`$, take a doubled Harish–Chandra parameter $`l_w:n^+\to\mathbb Z`$ for the signs $`s^+`$. Assume $`F(h(1,k))=F(h)`$ for every $`k\in K_n(a)`$ and $`h\in G`$, and assume $`R\le|\Phi_w(a)|`$ for every $`w\in\mathcal I`$. Suppose $`2fm+2\le A`$ and $`8m^2< A`$. At every $`w`$, assume $`l_w`$ has distinct entries, each $`l_w(i)+m-1`$ is even, and $`|l_w(i)-l_w(j)|\ge 2(500m^3+2A)`$ whenever $`s^+(i)\ne s^+(j)`$. Assume $`R\ge0`$.

Take $`x\in G`$. Let $`V_x=V\cdot x=(J,px)`$ be the [translate](../definitions/grh_space_move.md) of $`V`$ by $`x`$, and let $`\lambda(x)`$ be its first minimum cut off at one. This is the infimum of the set consisting of $`1`$ together with the Euclidean lengths of the archimedean coordinates of $`(px)^{-1}y`$ for all nonzero $`y\in E^n`$ whose coordinates in $`(px)^{-1}y`$ are integral at the finite adeles. Assume $`d^2\le R\lambda(x)`$, $`f\le d`$, and $`10\le d`$.

Take $`\omega,\alpha\in G_\infty^+=\prod_{w\in\mathcal I}U_{s^+}`$. Write $`\iota`$ for the block inclusion $`h\mapsto\mathrm{diag}(h,1)`$ at all places, and $`\iota_\infty`$ for its archimedean version. For $`g\in G_\infty^+`$ and $`r\in G_\infty`$, put
```math
\phi(g)=\prod_{w\in\mathcal I}\overline{\psi_{l_w/2}(\alpha_w^{-1}g_w\omega_w)},\qquad \psi_g(r)=\phi(g\iota_\infty(r)).
```
Here $`\psi_{l_w/2}(M)`$ is the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md), the [normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md) $`\mathrm{FJ}_{l_w/2}`$ evaluated at $`(B,B^{-1}M)`$, where $`B`$ keeps the entries of $`M`$ with matching row and column signs and sets the other entries to zero. For complex matrices, use the operator norm induced by the Euclidean norm. Set
```math
L=\prod_{w\in\mathcal I}\left[(2(\|\alpha_w\|\,\|\omega_w\|)^2)^A\left(16^A\mathrm{vol}_{U_s}\{u\in U_s:\|u-I\|\le1\}\right)\right].
```
Let $`Z=V\oplus\langle1\rangle`$, where the positive line has Gram matrix and marked point both equal to $`1`$. Set $`v=\mathrm{vol}_{G_f}(K_n(a))`$. For $`\gamma\in\Gamma_Z`$ and $`h\in G`$, put
```math
X(\gamma,h)=\iota(x)^{-1}\gamma\iota(h),\qquad K(\gamma,h)=\phi(X(\gamma,h)_\infty)\,\mathbf 1_{K_{n^+}(a)}(X(\gamma,h)_f).
```
Then $`\psi_1`$ is integrable on $`G_\infty`$, and
```math
\left|\int_G\sum_{\gamma\in\Gamma_Z}K(\gamma,h)F(h)\,d\mu_V(h)-v\int_{G_\infty}\psi_1(r)F(x(r,1))\,dr\right|\le vLS\,\frac{10}{d}.
```
The second integral is the archimedean right convolution $`(R_\infty(\psi_1)F)(x)`$. The Bochner integrals, unconditional sum, and real-valued volumes use items 16–18 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

For $`g\in G_\infty^+`$, let $`D(g)=\prod_w\|g_w\|`$, and at a single place write $`j(u)=\mathrm{diag}(u,1)`$ for $`u\in U_s`$. We first prove that whenever $`t>0`$ and $`D(g\iota_\infty(r))\ge t`$ for every $`r\in G_\infty`$, the function $`\psi_g`$ is integrable and
```math
\int_{G_\infty}|\psi_g(r)|\,dr\le L t^{-A}.
```
To see this, put $`u_w=g_wj(r_w)`$ and $`q_w=\|\alpha_w\|\,\|\omega_w\|`$. The gap hypothesis permits the exponent $`2A`$ in [the operator-norm decay of the normalized Flensted–Jensen coefficient](grh_norm_ds_coeff_le_pow.md). Submultiplicativity applied to $`u_w=\alpha_w(\alpha_w^{-1}u_w\omega_w)\omega_w^{-1}`$, and invariance of the operator norm under inversion applied to $`\omega_w`$, give
```math
\left|\psi_{l_w/2}(\alpha_w^{-1}u_w\omega_w)\right|
\le\left(\frac{2q_w}{\|u_w\|}\right)^{2A}
=(2q_w^2)^A\|u_w\|^{-A}\left(\frac{2}{\|u_w\|}\right)^A.
```
Complex conjugation preserves the absolute value. Multiplying over $`w`$ bounds $`|\psi_g(r)|`$ by $`t^{-A}\prod_w (2q_w^2)^A(2/\|u_w\|)^A`$. Since $`D_s^*=D_s`$ and $`D_s^2=I`$, the designated volume on $`U_s`$ is $`\mu_{D_s}`$ by [the Cayley-chart volume formula, part 1](grh_compact_dual_haar_measure.md), and it is [a left Haar measure](grh_is_haar_measure_haar_u.md), hence finite on compact sets. For $`b\in U_s`$, right translation by $`b`$ is a bijection and $`b^*D_s b=D_s`$. Taking the left multiplier and scalar both equal to $`1`$ in [measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) therefore gives right invariance. Inversion consequently takes $`\mu_{D_s}`$ to a left Haar measure on the locally compact Hausdorff group $`U_s`$. By [Haar uniqueness](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md) this is a positive multiple of $`\mu_{D_s}`$, and applying inversion twice shows that the multiplier is $`1`$. At each $`w`$, invariance of the operator norm under inversion gives $`\|g_wj(r_w)\|=\|j(r_w^{-1})g_w^{-1}\|`$. Apply [the integral bound for inverse powers of the operator norm](grh_integral_decay_le.md) to the [block embedding](../definitions/grh_u_inl.md), which is a homeomorphism onto a closed subgroup (the off-diagonal blocks vanish and the last diagonal entry is $`1`$, with inverse given by upper-left block projection) and hence proper, the translate $`g_w^{-1}`$, and the exponent $`A>8m^2`$. This proves integrability of the local factor $`(2/\|u_w\|)^A`$ and bounds its integral by $`16^A`$ times the volume of $`\{u\in U_s:\|j(u)-I\|\le1\}`$. The latter set is the ball used in $`L`$, by the operator norm of a block-diagonal matrix applied to $`\mathrm{diag}(u-I,0)`$. The ball is compact since the unitary group is closed in the complex matrix space and the ball is bounded. For fixed $`g`$ and $`w`$, the map $`r\mapsto\alpha_w^{-1}g_wj(r_w)\omega_w`$ is continuous into $`U_{s^+}`$ by continuity of coordinate projection, block inclusion, and group translations. For the doubled parameter $`l_w`$ with signs $`s^+`$, the coefficient is [analytic at each matrix](grh_gap_analytic_at_ds_coeff.md) in $`U_{s^+}`$ and has a [smooth restriction](../definitions/grh_ds_coeff_smooth.md) to $`U_{s^+}`$. Composing this restriction with the translated block inclusion, taking complex conjugates, and multiplying over the finite set of places gives a continuous $`\psi_g`$. Thus $`\psi_g`$ is almost everywhere strongly measurable for product Haar measure. Fubini bounds the integral of the product majorant by $`Lt^{-A}`$, so domination gives integrability of $`\psi_g`$ and the asserted bound. The index set $`n^+`$ is nonempty, so [the bounds for the product of archimedean operator norms](grh_le_prod_op_norm.md) give $`D(g\iota_\infty(r))\ge1`$ for every $`r`$. Thus all $`\psi_g`$ are integrable, including $`\psi_1`$.

By [membership in the rational subgroup of a block-diagonal sum](grh_sum_mem_gamma.md), $`\iota(\Gamma_V)`$ is a subgroup of $`\Gamma_Z`$. Choose representatives $`C`$ for the cosets $`c\iota(\Gamma_V)`$ with $`1\in C`$. Then each element of $`\Gamma_Z`$ has a unique expression $`c\iota(\delta)`$ with $`c\in C`$ and $`\delta\in\Gamma_V`$. The rational subgroups are discrete and are countable by second countability of the ambient groups. Let $`W\subseteq C`$ consist of those $`c`$ for which some $`k_c\in G`$ has $`X(c,k_c)_f\in K_{n^+}(a)`$. The identity belongs to $`W`$ and we take $`k_1=x`$. For $`c\in W`$, put $`g_c=X(c,k_c)_\infty`$. For $`(r,b)\in G_\infty\times G_f`$, multiplicativity of the block inclusion gives $`X(c,k_c(r,b))=X(c,k_c)\iota(r,b)`$. Since $`X(c,k_c)_f`$ belongs to the congruence subgroup, its left multiplication cancels in the membership test. A block matrix $`\mathrm{diag}(b,1)`$ is integral and congruent to the identity at level $`a`$ exactly when $`b`$ is, by the entrywise definition of the principal congruence subgroup and the entrywise membership criterion for the integral subgroup. Consequently
```math
K(c,k_c(r,b))=\psi_{g_c}(r)\,\mathbf 1_{K_n(a)}(b).
```
Because $`a\ne0`$, $`K_n(a)`$ is open by openness of the principal congruence subgroup. It is contained in the standard compact subgroup of mass one, so its indicator is integrable. The factorization, product measure, and left invariance of Haar measure now give Haar integrability of $`K(c,\cdot)`$. The bounded continuous function $`F`$ then gives Haar integrability of $`P_c(h)=K(c,h)F(h)`$.

Let $`e`$ be the coordinate vector of the positive line. Write $`p_Z=\mathrm{diag}(p,1)`$ for the point of $`Z`$ and $`Z_x=Z\cdot\iota(x)`$ for the space with point $`p_Z\iota(x)`$. For $`c\in W`$, choose the rational unitary matrix $`\widetilde c`$ represented by $`c=p_Z^{-1}\widetilde c\,p_Z`$, and set $`y_c=\widetilde c\,e\in E^{n^+}`$. Write $`b_c=((p_Z\iota(x))^{-1}y_c)_\infty`$ for the [archimedean coordinates](../definitions/grh_arch_coords.md) of $`y_c`$ at the moved point, with their Euclidean norm. As both $`p_Z`$ and $`\iota(h)`$ fix $`e`$, the coordinates of $`y_c`$ at that point are
```math
(p_Z\iota(x))^{-1}y_c=X(c,h)e\qquad(h\in G),
```
where rational vectors on the left are embedded in the adeles. This coordinate identity comes from [the behaviour of adelic coordinates under a change of point](grh_move_vec_at_point.md) and [their equivariance under the rational unitary group](grh_rat_embed_mul_vec_vec_at_point.md). In particular $`b_1`$ is a copy of $`e`$ at each infinite place, so $`\|b_1\|=\sqrt f\le d`$.

For distinct $`c,c'\in W`$, the vectors $`y_c,y_{c'}`$ are distinct. Indeed, equality would imply $`c'^{-1}c`$ fixes $`e`$. A unitary matrix fixing $`e`$ preserves its orthogonal complement: for a vector $`z`$ perpendicular to $`e`$, the pairing of $`(c'^{-1}c)z`$ with $`e`$ equals that of $`z`$ with $`e`$. The matrix therefore has block form $`\mathrm{diag}(h,1)`$ at all places, as also expressed by the block-column criteria for block-diagonal embeddings. By [membership in the rational subgroup of a block-diagonal sum](./grh_sum_mem_gamma.md), its rationality implies $`h\in\Gamma_V`$. This contradicts the choice of distinct representatives.

At the finite adeles the coordinate vector of $`y_c`$ is congruent to $`e`$ modulo $`a\widehat{\mathcal O}_E`$ by evaluating the coordinate identity at $`k_c`$. The same holds for $`y_{c'}`$ at $`k_{c'}`$. Hence $`u=a^{-1}(y_c-y_{c'})`$ is a nonzero vector of the base lattice of $`Z_x`$: its moved finite coordinates are integral after cancellation of the image of $`a`$, a unit in the finite adele ring because nonzero algebraic integers map to units in the finite adele ring. The space $`Z_x`$ is the direct sum of $`V_x`$ and the positive line with marked point $`1`$. The latter has first minimum $`1`$ by [the lower bound for the first minimum when all signs agree](grh_one_le_first_minimum.md) and the cutoff at $`1`$. Since also $`\lambda(x)\le1`$, [the lower bound for the capped first minimum of a moved direct sum](grh_inf_le_first_minimum_sum.md) bounds the first minimum of $`Z_x`$ below by $`\lambda(x)`$. Now, since [the capped first minimum is at most the length of every nonzero lattice vector](grh_first_minimum_le.md), $`\|((p_Z\iota(x))^{-1}u)_\infty\|\ge\lambda(x)`$. At place $`w`$, the archimedean coordinates of $`y_c-y_{c'}`$ are those of $`u`$ scaled by $`\Phi_w(a)`$. Using $`|\Phi_w(a)|\ge R\ge0`$ in the Euclidean norm yields
```math
\|b_c-b_{c'}\|\ge R\|((p_Z\iota(x))^{-1}u)_\infty\|\ge R\lambda(x)\ge d^2.
```
For $`c\in W\setminus\{1\}`$, the triangle inequality therefore gives $`\|b_c\|\ge d^2-d\ge d^2/2`$. Put $`N=2fm`$, the real dimension of the ambient space, and $`\rho=d^2/2>0`$. For $`c\in W\setminus\{1\}`$ write $`u_c=\|b_c\|/\rho\ge1`$. For $`t\ge1`$, let $`M(t)`$ count the indices with $`u_c\le t`$. Their centers are at least $`\rho`$ apart, so the open balls of radius $`\rho/2`$ around them are disjoint and lie in the ball about zero of radius $`\rho t+\rho/2`$. Comparing $`N`$-dimensional volumes gives $`M(t)\le(1+2t)^N\le 3^Nt^N`$. Writing $`u_c^{-A}=A\int_{u_c}^\infty t^{-A-1}\,dt`$ and summing by Tonelli gives
```math
\sum_{c\in W\setminus\{1\}}u_c^{-A}
=A\int_1^\infty M(t)t^{-A-1}\,dt
\le 3^N\frac{A}{A-N}.
```
Since $`A-N\ge2`$, we have $`A/(A-N)\le 1+A/2\le(3/2)^A`$ by the binomial theorem. Thus the series is summable, and rescaling gives
```math
\sum_{c\in W\setminus\{1\}}\|b_c\|^{-A}
\le \rho^{-A}3^N(3/2)^A\le(5/\rho)^A
=\left(\frac{10}{d^2}\right)^A.
```

For $`c\in W\setminus\{1\}`$ and any $`r\in G_\infty`$, take $`h=k_c(r,1)`$ in the coordinate identity. Its archimedean matrix is $`g_c\iota_\infty(r)`$. At every place its operator norm is bounded by $`D(g_c\iota_\infty(r))`$ by the [bounds for the product of archimedean operator norms](./grh_le_prod_op_norm.md). Applying the matrices to the copies of $`e`$ and taking the Euclidean norm over all places gives $`\|b_c\|\le D(g_c\iota_\infty(r))\|b_1\|\le dD(g_c\iota_\infty(r))`$. The first integral estimate thus applies to $`\psi_{g_c}`$ with $`t=\|b_c\|/d>0`$. Left translation by $`k_c`$, the factorization of $`K`$, and $`|F|\le S`$ give, with $`dh`$ denoting Haar measure on $`G`$,
```math
\int_G|P_c(h)|\,dh\le vLS d^A\|b_c\|^{-A}.
```
Together with integrability of $`P_1`$, the packing estimate proves $`\sum_{c\in W}\int_G|P_c(h)|\,dh<\infty`$.

For the unfolding, the cutoff identity, unfolding the orbit measure along the group action, gives, for a Haar-integrable function $`P`$,
```math
\int_G\sum_{\delta\in\Gamma_V}P(\delta h)\,d\mu_V(h)=\int_G P(h)\,dh.
```
To see that a measurable cutoff exists for counting measure on $`\Gamma_V`$ acting by left multiplication on $`G`$, use discreteness of $`\Gamma_V`$ to choose an open neighborhood $`U`$ of $`1`$ in $`G`$ with $`UU^{-1}\cap\Gamma_V=\{1\}`$. The right translates $`Ug`$ ($`g\in G`$) form an open cover of $`G`$, and each meets any left $`\Gamma_V`$-orbit in at most one point (if $`u_1g=\delta u_2g`$ with $`u_1,u_2\in U`$ and $`\delta\in\Gamma_V`$, then $`\delta=u_1u_2^{-1}\in UU^{-1}\cap\Gamma_V=\{1\}`$). By second countability of $`G`$, extract a countable subcover $`(U_j)_{j\ge 0}`$ of such open translates and set $`B=\bigcup_{j\ge 0}\bigl(U_j\setminus\bigcup_{i< j}\Gamma_V U_i\bigr)`$. Since each saturation $`\Gamma_V U_i`$ is open, $`B`$ is a Borel subset of $`G`$, and every left $`\Gamma_V`$-orbit meets $`B`$ in a unique point (in the first $`U_j`$ it meets). Because the action is free, $`\mathbf 1_B`$ is Borel measurable and satisfies $`\sum_{\delta\in\Gamma_V}\mathbf 1_B(\delta h)=1`$ for every $`h\in G`$, so it is a measurable cutoff. Hence the density $`\beta`$ chosen in the definition of $`\mu_V`$ is also a measurable cutoff, satisfying $`\sum_{\delta\in\Gamma_V}\beta(\delta^{-1}h)=1`$ for every $`h\in G`$. Writing $`d\mu_V(h)=\beta(h)\,dh`$, changing variables by left translation in each summand, and applying this orbit-sum identity then yields the displayed unfolding formula. Tonelli applied to $`|P|`$ justifies the identity for complex $`P`$. Since $`F`$ is left $`\Gamma_V`$-invariant and $`X(c\iota(\delta),h)=X(c,\delta h)`$, one has $`K(c\iota(\delta),h)F(h)=P_c(\delta h)`$. Terms with $`c\notin W`$ vanish by the definition of $`W`$. Applying the cutoff identity first to $`|P_c|`$ and summing over $`c`$, the finite total of Haar norm integrals proves absolute summability for $`\mu_V`$-almost every $`h`$ and justifies reindexing and interchanging integration with the sum. The period therefore equals $`\sum_{c\in W}\int_G P_c(h)\,dh`$.

For the identity representative $`k_1=x`$ and $`g_1=1`$. On the support of the finite indicator, the specified level of $`F`$ gives $`F(x(r,b))=F(x(r,1))`$. Integrating the factorization for $`c=1`$ over $`b`$ gives the term $`v\int_{G_\infty}\psi_1(r)F(x(r,1))\,dr`$. The absolute value of the sum of the other terms is at most
```math
 vLS d^A\sum_{c\in W\setminus\{1\}}\|b_c\|^{-A}\le vLS\left(\frac{10}{d}\right)^A\le vLS\,\frac{10}{d}.
```
Here $`v,L\ge0`$, $`S\ge0`$ by the bound on $`|F(x)|`$, and the last inequality uses $`A\ge1`$ and $`0<10/d\le1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/RestrictionLemma.lean#L25-L124)

```lean
/-- For F automorphic of level K(a), |F| ≤ S, |a| ≥ R at infinity, max(f, 10) ≤ d, d² ≤ Rλ(x),
gap bounds, φ = conj ψ_l(α⁻¹·ω): φ is integrable on U(V)_∞, and the period of F against ∑_γ
(φ ⊗ 1_{K(a)})(x⁻¹γh), γ rational on V ⊕ ⟨1⟩, is vR(φ)F(x) up to 10vLS/d, v = vol K(a);
λ(x) = `firstMinimum` of V moved by x, and L is the product named in the statement. -/
lemma norm_poincare_period_sub_le {E n s} [Field E] [CMType E] [Fintype n] {V : Space E n s}
  [StablyUnram E] {F S a R A d} (hF : V.IsAutomorphic F) (hS : ∀ g, ‖F g‖ ≤ S) (ha : a ≠ 0) {l : _ →
    @HCParam (n ⊕ Unit) (s ⊕ᵥ 1)} (hl : HasLevel F (principalLevel n a)) (hR : ∀ w,
  R ≤ ‖Φ w a.val‖) (hA : 2 * numInfPlaces E * (card n + 1) + 2 ≤
  A) (hB : 8 * (card n + 1) ^ 2 < A) (hg : ∀ w, (l w).HasLargeGap (2 * A)) (R0 : 0 ≤ R) x (hx :
  d ^ 2 ≤ R * (V.move x).firstMinimum) (hd : numInfPlaces E ≤ d) (hD : 10 ≤ d)
  (ω α : GInf ..) : let φ (g : GInf ..) := ∏ w, conj ((l w).dsCoeff ((α w)⁻¹ * g w * ω w :))
  let ψ g (r : GInf E s) := φ (g * inl s _ ∘ r)
  let L := ∏ w, (2 * (‖(α w).1.1‖ * ‖(ω w).1.1‖) ^ 2) ^ A *
    (16 ^ A * volume.real {r : USign s | ‖r.1.1 - 1‖ ≤ 1})
  let Z := V.sum (signedSpace (n := Unit) E 1); let i := sum.comp (.inl ..)
    let v :=
      volume.real (SetLike.coe (principalLevel n a)); let X (γ : Z.Γ) h := (i x)⁻¹ * γ.1 * i h
      let K γ h := φ (X γ h).1 * indicator (principalLevel (n ⊕ Unit) a) 1 (X γ h).2
      Integrable (ψ 1) ∧ ‖∫ h, ∑' γ, K γ h * F h ∂V.quotMeasure - v • realConv (ψ 1) F x‖ ≤
        v * L * S * (10 / d) := by
  intro φ ψ L Z j v X K
  have hL g t (h : 0 < t) (e : ∀ r : _ → _, t ≤ ∏ w, ‖(g w * inl s _ (r w)).1.1‖) :
    Integrable (ψ g) ∧ ∫ r, ‖ψ g r‖ ≤ L * t⁻¹ ^ A := open Finset in by
    have k w := integral_decay_le volume isProperMap_inl (by simpa) (g w)⁻¹
    refine have i := (Integrable.fintype_prod (k · |>.1.comp_inv.const_mul _)).mul_const _
      have N := ae_of_all _ fun r ↦ ?_; ⟨i.mono' (Continuous.aestronglyMeasurable (by fun_prop)) N,
      (integral_mono_of_nonneg (.of_forall (by simp)) i N).trans <| by
      simp_rw [integral_mul_const, L, prod_mul_distrib, integral_const_mul]; gcongr
      simpa [← fromBlocks_one', sub_eq_add_neg, fromBlocks_neg, fromBlocks_add, mul_pow] using
        (integral_fintype_prod_eq_prod _).trans_le (prod_le_prod₀ (by positivity [·, ·]) fun w _ ↦
        (integral_inv_eq_self ..).trans_le (k w).2)⟩
    grw [e r, ← prod_inv_distrib, ← Finset.prod_pow, ← prod_mul_distrib, norm_prod]; gcongr
    nth_grw 1 [Complex.norm_conj, norm_dsCoeff_le_pow (hg _) (by bound), pow_mul, ← mul_pow,
      ← mul_pow, map_inv, ← _root_.mul_inv_rev, U.norm_inv, ← U.norm_inv (ω _)]
    gcongr; have (x : type_of% (α ‹_›).1) := x.norm_pos; simp only [field, *]
    grw [← mul_pow, ← mul_pow, mul_comm ‖_‖, ← norm_mul₃_le]; simp [mul_assoc]
  have H g := (hL g 1 one_pos (by simp [↓le_prod_opNorm])).1; use H 1
  choose y hy using
    (fun ⟨_, g, rfl⟩ ↦ ⟨g.1.1 *ᵥ (0 ⊕ᵥ 1), by simp [↓move_vecAtPoint, ↓← ratEmbed_mulVec_vecAtPoint,
    funext_iff, Z, j, ↓sum_vecAtPoint, Space.vecAtPoint, signedSpace, entrywise]⟩ :
    ∀ γ : Z.Γ, ∃ y, ∀ k u, (Z.move u).vecAtPoint y = (u⁻¹ * γ * j k).mat *ᵥ Pi.single (.inr ()) 1)
  have ⟨C, hC, h1⟩ := (j.range.subgroupOf Z.Γ).exists_isComplement_left 1
  let W := {γ : C | ∃ k, (X γ k).2 ∈ principalLevel _ a}
  have key {u k} (hu : (X u k).2 ∈ principalLevel _ a) h :
      K u (k * h) = ψ (X u k).1 h.1 * indicator (principalLevel n a) 1 h.2 := by
    simp [K, X, ← mul_assoc, indicator]; congr!
    erw [mul_mem_cancel_left hu]; simp [principalLevel, mem_Kf, ← mat_snd, j,
      (show ∃ y ∈ Ô E, 0 = · * y by use 0; simp)]
  have M {W} [RCLike W] {f : _ → W} hf := ((measurePreserving_orbitMeasure.comp
    (measurePreserving_swap (ν := V.quotMeasure))).fubini (f := f) hf).elim fun i e ↦
    And.intro i.prod_right_ae (e ▸ hasSum_integral_measure i.integral_prod_left)
  let f (γ : W) := (Z.move (j x)).archCoords (y γ); let o : W := ⟨⟨_, h1⟩, x, by simp [X]⟩
  choose k h using @mem _ W
  have sep : Pairwise (d ^ 2 ≤ ‖f · - f ·‖) := fun γ γ' ne ↦ by
    obtain ⟨w, hw⟩ := MulAction.surjective₀ (a.ext.mt ha) (y γ - y γ')
    grw [← map_sub, ← hw, hx, ((le_inf le_rfl (by grw [← one_le_firstMinimum]; simp)).trans
      inf_le_firstMinimum_sum).trans ((Z.move (j x)).firstMinimum_le (fun i ↦ ?_) fun e ↦
      ne (val_injective (hC.leftQuotientEquiv.symm.injective (QuotientGroup.eq.2 ((((mem_range_sum
      stdForm_sum).1 (by simp)).2 ?_).imp' toUnitary.symm fun _ ↦ (toUnitary.injective <| .trans (by
      ext : 2; exact (mat_sum _).trans (by simp; rfl)) ·)))))), ← norm_smul_of_nonneg R0]
    simp [norm_eq, archCoords, -algebraMap_smul, mul_pow]; grw [← hR]
    choose t ht e using (h · |>.2 i (.inr ())); convert sub_mem (ht γ) (ht γ')
    use (isUnit_algebraMap_finAdele ha).mul_left_cancel (by
      simpa [mul_sub, ← e, fun γ ↦ hy γ.1 (k γ), X,
                        -mat_mul, ↓map_smulₛₗ] using! congr(((Z.move _).vecAtPoint $hw i).2))
    simpa [mat, ← ext_iff, hy _ 1, e, eq_sub_iff_add_eq, Unique.forall_iff] using
      (congr((Z.move γ).vecAtPoint $hw ·))
  obtain ⟨m, _, _, O : ‖f o‖ ≤ d⟩ := (isOpen_principalLevel (n := n) ha).measurableSet,
    C.to_countable.to_subtype, (norm_nonneg _).trans (hS x), by simp [hd.trans', hy _ x, o, f,
    archCoords, -mat_mul, sum_prod_type, norm_eq, NeZero.one_le]
  have N (γ : Elem {o}ᶜ) : d ^ 2 / 2 ≤ ‖f γ‖ := by nlinarith [(sep γ.2).trans (norm_sub_le ..)]
  have T := tsum_inv_pow_le_of_separated (by bound) (by nlinarith [@sep · · <| coe_ne_coe.2 ·]) N
    (by simpa [← mul_assoc])
  have J γ := ((integrable_congr (ae_of_all volume (key (h γ)))).2 ((H _).mul_prod (((
    integrableOn_const (by simp)).mono_set principalLevel_le_Kf).integrable_indicator
    m))).comp_mul_left (k γ)⁻¹
  simp [Subgroup.smul_def, -Subtype.forall] at M J
  have I γ := (J γ).mul_bdd hF.1.aestronglyMeasurable (.of_forall hS)
  have b (γ : Elem {o}ᶜ) : _ ≤ v * L * S * d ^ A * ‖f γ‖⁻¹ ^ A := (integral_mono (I γ).norm
    ((J γ).norm.mul_const S) (by grw [norm_mul, hS ·])).trans <| by
    rw [integral_mul_const, ← integral_mul_left_eq_self _ (k γ)]
    simp [key, h, volume_eq_prod, norm_indicator_eq_indicator_norm]
    grw [integral_prod_mul (‖ψ _ ·‖), (hL _ (‖f γ‖ / d) (by grw [← N]; bound) fun r ↦ by
      grw [(mem_and_norm_le_of_vecAtPoint _ _ _ (X γ (k γ * (r, 1))).mat 1
        (le_prod_opNorm (X γ _).1).2 _).2,
        O] <;> simp [hy 1 x, hy γ (k γ * (r, 1)), X, o, -mulVec_single, mul_assoc, field]
      rfl).2] <;> simp [m]; linear_combination
  convert! (((hasSum_singleton ..).hasSum_iff_compl.1 ((hasSum_integral_of_summable_integral_norm
    (fun p : _ × _ ↦ (M (I p.1)).1 p.2) ((summable_prod_of_nonneg (by positivity [·])).2 ⟨(I ·
    |>.norm |> M |>.2.summable), .compl_add (.of_nonneg_of_le (by simp; positivity [·])
    ((M (I _).norm).2.tsum_eq.trans_le <| b ·) (T.1.mul_left _)) .of_finite⟩)).prod_fiberwise
    (I · |> M |>.2))).norm_le_of_bounded (T.1.hasSum.mul_left _) (b · |>.trans'
    (norm_integral_le_integral_norm _))).trans _ with h
  rw [← (hC.1.comp (val_injective.prodMap (g := fun δ : V.Γ ↦
    ⟨⟨_, by simp [Z, sum_mem_Γ]⟩, δ, rfl⟩) _)).tsum_eq (hC.2.forall.2 _)]
  simp [hF.2, K, X, mul_assoc]; rfl
  simp_intro _ [isClosedEmbedding_sum.1.2.eq_iff]
  rintro ⟨σ, ⟨_, e⟩, δ, ⟨⟩⟩ m; exists ⟨⟨σ, δ * h, by
    simp [K, X, mul_assoc] at m ⊢; tauto⟩, δ, ((sum_mem_Γ ..).1 e).1⟩
  erw [← integral_mul_left_eq_self _ x, ← mul_smul_one, ← integral_indicator_const _ m,
    ← integral_prod_mul]
  simp [key, indicator, X, o]; congr! 3
  simp [← hl _ ‹_› (x * (_, 1)), mul_assoc]
  grw [mul_assoc, T.2, ← mul_pow, pow_le_of_le_one _ _ (by omega)] <;> field_simp <;> linarith
```
