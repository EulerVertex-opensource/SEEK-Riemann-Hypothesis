---
type: lemma
title: "Stable-range Rallis inner product formula as a coset sum"
status: draft
source:
  kind: note
depends_on: [grh_inner_product_formula, grh_exists_dual_datum, grh_has_sum_partial_integral_coset, grh_coe_form_lift, grh_inner_eq_petersson, grh_gap_mem_rapid_functions, grh_exists_level_pair_weil, grh_lift_mul_right, grh_pair_weil_integrated, grh_pair_weil_integrated_fin, grh_pair_weil_integrated_all, grh_data_inner_integrated, grh_proj_real_of_mem_finite_part, grh_kf_le_local_level, grh_gap_real_conv_translate, grh_measure_preserving_haar_u, grh_integral_quot_measure_tsum, lib_haar_measure_uniqueness, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_is_edge_2, grh_real_pair_weil, grh_aut_char, grh_has_weight, grh_is_sharp, grh_space_form, grh_form_lift, grh_pair_theta_ker, grh_integrated, grh_coset_term, grh_space_petersson, grh_space_quot_measure, grh_coset_rep, grh_weil_data, grh_pair_fock, grh_space_hom, grh_local_level, grh_vacuum_coeff, grh_fin_multiplier, grh_is_half_edge, grh_is_cusp_kernel, grh_pair_weil, grh_real_inner, grh_proj_real, grh_space_finite_part, grh_is_clean, grh_proj_on, grh_weil_matrix_coeff, grh_data_inner, grh_space_lift, grh_is_arrow, grh_space_is_form, grh_rapid_functions, grh_subgroup_qms, grh_haar_u, grh_supported_on, grh_poly_vector, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "rallis_inner_product_euler"
  module: "Lib.Weil.CompactLift.RallisFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/RallisFormula.lean"
  lines: "250-266"
  statement_hash: "a795a30ac7b3"
  proof_hash: "9f005425c834"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$ be sign functions, and let $`S`$ and $`T`$ be the corresponding pointed Hermitian spaces. Write $`G_{S,\infty}=G_\infty(E,s)`$ and $`G_{T,\infty}=G_\infty(E,t)`$ for their archimedean groups, and $`G_{S,f}=G_f(E,n)`$ for the source finite adelic group. Let $`\gamma,\gamma':V_E^\infty\to\mathbb Z`$ on the set $`V_E^\infty`$ of infinite places, let $`v\in\mathcal F_{s,t}`$, the [Fock space of the pair](../definitions/grh_pair_fock.md), and let $`e:G_{S,\infty}\to\mathbb C`$ and $`e':G_{T,\infty}\to\mathbb C`$. Suppose $`v`$ is an [edge](../definitions/grh_is_edge_2.md) for the [real pair Weil representation](../definitions/grh_real_pair_weil.md) $`\omega^\infty_{\gamma,\gamma'}`$ from $`e`$ to $`e'`$, and $`2|n|<|m|`$.

There is a complex number $`A\ne0`$ with the following property. For every pair of automorphic characters $`a,b`$ of the norm-one adeles of $`E`$, every pair of families $`\psi,\psi'`$ of complex-valued multiplicative characters of the residue fields $`k_w`$ indexed by finite places $`w`$, every set $`S_0`$ of finite places, every subgroup $`J\le G_{S,f}`$, every $`F\in\mathcal S(\mathrm{Hom}(S,T))`$ in the adelic Weil model of the [Hom space](../definitions/grh_space_hom.md), and every $`c\in\mathbb C`$, assume that $`a`$ has weight and tame part $`(\gamma,\psi)`$, that $`b`$ has weight and tame part $`(\gamma',\psi')`$, and that $`F`$ is [sharp](../definitions/grh_is_sharp.md) for $`(b,S_0,J,c)`$. Set $`f=I_{\mathrm{Hom}(S,T)}(v)F`$, the [integrated Heisenberg action](../definitions/grh_integrated.md), and let $`L:\mathcal A(S,e)\to\mathcal A(T,e')`$ be the form lift with datum $`f`$ and kernel $`\mathcal K^{S,T}_{a,b}`$, the [theta kernel for the pair](../definitions/grh_pair_theta_ker.md), where $`\mathcal A(V,e)`$ is the space of [forms of type](../definitions/grh_space_form.md) $`e`$. For every $`y\in\mathcal A(S,e)`$ fixed by right translation by $`(1,j)`$ for each $`j\in J`$, one has $`Ly=0\Rightarrow y=0`$. Moreover, for every $`y'\in\mathcal A(S,e)`$, the family

```math
\bigl(Ac\,\rho(r_\xi)\,\langle y',R(r_\xi)y\rangle_S\bigr)_{\xi\in G_{S,f}/H},\qquad H=K_{S_0^c},
```

has sum $`\langle Ly',Ly\rangle_T`$ in the sense that its finite subsums converge along the directed set of finite subsets of $`G_{S,f}/H`$. Here $`H=K_{S_0^c}`$ is the [local level subgroup](../definitions/grh_local_level.md) of elements whose local component is in $`\mathrm{GL}_n(\mathcal O_w)`$ at every $`w\in S_0^c`$. The element $`r_\xi`$ is the [coset representative](../definitions/grh_coset_rep.md) obtained from the chosen representative of the left coset $`\xi`$ by keeping its components at $`S_0^c`$ and their conjugates and setting all other components to the identity. The operator $`R(u)`$ acts by $`R(u)y(g)=y(g(1,u))`$, and $`\rho(u)=c^{\mathrm{vac}}_{|m|,b}(u)=(b(\det_f(u))\Delta_f(u)^{|m|})^{-1}`$ is the [vacuum coefficient](../definitions/grh_vacuum_coeff.md), with $`\det_f`$ the determinant of a finite unitary element, $`\Delta_f`$ the [finite multiplier](../definitions/grh_fin_multiplier.md), and complex inversion at zero defined to be zero. The pairings are Petersson products, conjugate-linear in the first argument. The displayed family consists of the [vacuum-weighted Petersson terms](../definitions/grh_coset_term.md) $`\langle y',y\rangle_\xi`$ scaled by $`Ac`$.

## Proof

**Notation.** Write $`G=G_S=G_\infty\times G_f`$ with $`G_\infty=G_{S,\infty}`$ and $`G_f=G_{S,f}`$. Let $`\mu_\infty`$ be the product of the Cayley-chart Haar measures on $`G_\infty`$, $`\mu_f`$ the Haar measure on $`G_f`$ giving mass one to the integral subgroup $`K_0`$, and $`\mu_G=\mu_\infty\otimes\mu_f`$. Write $`\mu_S,\mu_T`$ for the [cutoff-weighted measures](../definitions/grh_space_quot_measure.md), so $`\mu_U=\beta_U\mu_{G_U}`$ for the chosen weight $`\beta_U\colon G_U\to[0,\infty]`$. Put $`\Omega=\omega^\infty_{\gamma,\gamma'}`$, and write $`\langle\ ,\ \rangle_{\mathcal F}`$ for the [Fock pairing](../definitions/grh_real_inner.md) and $`\langle\ ,\ \rangle_S,\langle\ ,\ \rangle_T`$ for the Petersson products. For a function $`y`$ on $`G`$ and $`h\in G`$, $`y(\cdot\,h)`$ denotes $`z\mapsto y(zh)`$. An element $`u\in G_f`$ acts through $`(1,u)`$. For a set $`A`$ of finite places and $`\Phi:G\to\mathbb C`$ put

```math
\mathcal P_A(\Phi)=\int_{\{g:\ g_f\in K_A\}}\Phi\,d\mu_G=\int_{G_\infty\times K_A}\Phi\,d\mu_G .
```

Each $`K_A`$ contains $`K_0`$ by [the integral subgroup lies in every local level subgroup](grh_kf_le_local_level.md). So $`K_A`$ is an open, hence closed, subgroup and the domain is measurable. For $`A=\varnothing`$ we have $`K_\varnothing=G_f`$, so $`\mathcal P_\varnothing(\Phi)=\int_G\Phi\,d\mu_G`$. All complex-valued integrals are Bochner integrals, equal to $`0`$ for non-integrable integrands by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md); a constant factor can be pulled out of such an integral unconditionally. Integrals of $`[0,\infty]`$-valued densities such as $`\beta_U`$ are nonnegative Lebesgue integrals.

**Step 0 (the constant).** *Claim 0: for $`U=S,T`$, the chosen weight $`\beta_U`$ is measurable with $`\sum_{\delta\in\Gamma_U}\beta_U(\delta g)=1`$ for all $`g\in G_U`$, and $`0<\mu_U(G_U)<\infty`$.*

Conjugation by the adelic frame of $`U`$ maps $`\Gamma_U`$ continuously and injectively into the rational matrices over $`E`$ inside the adelic matrices, which are discrete since $`E`$ is discrete in $`\mathbb A_E`$. Hence $`\Gamma_U`$ is a discrete subgroup of the locally compact, second-countable Hausdorff group $`G_U`$, and in particular $`\Gamma_U`$ is countable. By part 3 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), the left-multiplication action of $`\Gamma_U`$ on $`G_U`$ admits a measurable cutoff for counting measure. By the definition of the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) and item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md), the chosen weight $`\beta_U`$ is therefore measurable and satisfies $`\sum_{\delta\in\Gamma_U}\beta_U(\delta g)=1`$ for every $`g\in G_U`$. By part 5 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), $`\mu_U(G_U)<\infty`$. For positivity, take a compact neighbourhood $`C`$ of $`1`$ in $`G_U`$, so $`0<\mu_{G_U}(C)<\infty`$. By Tonelli's theorem for nonnegative integrals over the countable group $`\Gamma_U`$ and left invariance of $`\mu_{G_U}`$,

```math
0<\mu_{G_U}(C)=\int_C\sum_{\delta\in\Gamma_U}\beta_U(\delta g)\,d\mu_{G_U}=\sum_{\delta\in\Gamma_U}\int_{\delta C}\beta_U\,d\mu_{G_U}.
```

Each summand is at most the nonnegative integral $`\int_{G_U}\beta_U\,d\mu_{G_U}=\mu_U(G_U)`$. If $`\mu_U(G_U)`$ were $`0`$, every summand would vanish, a contradiction. $`\square`$

Put

```math
I_e=\int_{G_\infty}\langle v,\Omega(x,1)v\rangle_{\mathcal F}\,\frac{\overline{e(x)}}{e(1)}\,dx,\qquad A=\mu_T(G_T)\,I_e .
```

Condition 2 of the [edge](../definitions/grh_is_edge_2.md) property gives $`I_e\ne0`$, and Claim 0 gives $`\mu_T(G_T)\ne0`$, so $`A\ne0`$. Also $`A`$ depends only on $`T,\gamma,\gamma',v,e`$. Now fix $`a,b,\psi,\psi',S_0,J,F,c`$ as in the statement, with $`a`$ of weight $`(\gamma,\psi)`$, $`b`$ of weight $`(\gamma',\psi')`$ and $`F`$ [sharp](../definitions/grh_is_sharp.md) for $`(b,S_0,J,c)`$. Put $`\varphi=I(v)F`$ and $`\mathcal K=\mathcal K^{S,T}_{a,b}`$, write $`\Theta(\phi,y)`$ for the [theta lift](../definitions/grh_space_lift.md) for $`\mathcal K`$, and fix $`y\in\mathcal A(S,e)`$ with $`y(g(1,j))=y(g)`$ for all $`g\in G`$ and $`j\in J`$. Recall from the definition of [cusp kernels](../definitions/grh_is_cusp_kernel.md) that $`e`$ is continuous and integrable, $`e(1)\ne0`$, $`e(z^{-1})=\overline{e(z)}`$, and $`|e|`$ is bounded.

**Step 1 (the datum is an arrow).** *Claim 1: for every $`z\in\mathcal A(S,e)`$, $`z\in\mathcal A^{\mathrm{rd}}(S)`$ and $`\Theta(\varphi,z)\in\mathcal A(T,e')`$. Consequently $`Lz=\Theta(\varphi,z)`$ as functions on $`G_T`$.*

The source kernel $`e`$ is a cusp kernel of order $`0`$ (edge condition 1). So $`z\in\mathcal A^{\mathrm{rd}}(S)`$ by [forms of cusp-kernel type are rapidly decreasing](grh_gap_mem_rapid_functions.md). For the lift, use condition 3 of the half edge for $`\Omega`$ from $`e`$ to $`e'`$, with the polynomial vector $`0`$ (the zero polynomial), which gives some $`\alpha`$; we only need the first conclusion. Take $`V=\mathrm{Hom}(S,T)`$, $`f=F`$ and the theta kernel $`\mathcal K`$, whose representation is $`\omega_{a,b}`$ ([pair theta kernel](../definitions/grh_pair_theta_ker.md)). The required compatibility $`\omega_{a,b}((x,1),(x',1))I(u)h=I(\Omega(x,x')u)h`$ is [equivariance of the integrated action at the infinite places](grh_pair_weil_integrated.md), since $`a,b`$ have weights $`\gamma,\gamma'`$. The function $`z`$ is a form of type $`e`$. Hence $`\Theta(\varphi,z)`$ is a form of type $`e'`$ as soon as it is right invariant under an open subgroup of $`G_{T,f}`$. By sharpness condition 2, $`F`$ lies in the finite part. So [existence of a level](grh_exists_level_pair_weil.md) gives open subgroups $`K\le G_f`$ and $`K'\le G_{T,f}`$ with $`\omega_{a,b}((1,k),(1,k'))F=F`$ for $`k\in K`$, $`k'\in K'`$. For $`k'\in K'`$ and $`h\in G_T`$, [right translation of the lift](grh_lift_mul_right.md) and [commutation with finite Weil operators](grh_pair_weil_integrated_fin.md) give

```math
\Theta(\varphi,z)(h(1,k'))=\Theta\bigl(\omega_{a,b}(1,(1,k'))I(v)F,z\bigr)(h)=\Theta\bigl(I(v)\,\omega_{a,b}(1,(1,k'))F,z\bigr)(h)=\Theta(\varphi,z)(h).
```

So $`\varphi`$ is an [arrow](../definitions/grh_is_arrow.md) from $`e`$ to $`e'`$ for $`\mathcal K`$, and [the form lift of an arrow is the theta lift](grh_coe_form_lift.md) gives $`Lz=\Theta(\varphi,z)`$. $`\square`$

**Step 2 (real translates).** *Claim 2: for $`F_1,F_2\in\mathcal A(S,e)`$ and $`x\in G_\infty`$,*

```math
\bigl\langle F_1,F_2(\cdot\,(x,1))\bigr\rangle_S=\frac{\overline{e(x)}}{e(1)}\,\langle F_1,F_2\rangle_S .
```

(2a) *Right invariance.* Let $`H:G\to\mathbb C`$ be bounded, measurable and left $`\Gamma_S`$-invariant, and let $`z\in G_\infty`$. Then $`\int H(g(z,1))\,d\mu_S=\int H\,d\mu_S`$. To see this, note that by [the Cayley-chart measures are preserved by unitary translations](grh_measure_preserving_haar_u.md) (with $`J'=J`$, $`a=1`$, $`\varepsilon=1`$ and $`b`$ a unitary element), each Cayley-chart measure is right invariant. Hence $`\mu_G`$ is invariant under right translation by $`(z,1)`$, and

```math
\int H(g(z,1))\beta_S(g)\,d\mu_G(g)=\int H(g)\,\beta'(g)\,d\mu_G(g),\qquad \beta'(g)=\beta_S(g(z^{-1},1)).
```

Also $`\sum_\delta\beta'(\delta g)=1`$, and $`H\beta'`$ is $`\mu_G`$-integrable because $`\int\beta'\,d\mu_G=\mu_S(G)<\infty`$ (Claim 0). Since $`\sum_\delta(H\beta')(\delta g)=H(g)`$, [the unfolding identity](grh_integral_quot_measure_tsum.md) gives $`\int H\,d\mu_S=\int H\beta'\,d\mu_G`$, which proves (2a).

(2b) *Inversion invariance.* Each Cayley-chart measure is a Haar measure on its unitary group, and it is both left and right invariant: apply the same lemma with $`b=1`$ and $`a`$ unitary, respectively with $`a=1`$ and $`b`$ unitary. Hence $`\mu_\infty`$ is a left and right invariant Haar measure on $`G_\infty`$. Let $`\tilde\mu(B)=\mu_\infty(B^{-1})`$. It is left invariant by right invariance of $`\mu_\infty`$, and nonzero and Radon since inversion is a homeomorphism. By [uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md), $`\tilde\mu=\lambda\mu_\infty`$ with $`\lambda>0`$. Evaluating on a symmetric compact neighbourhood $`C=C^{-1}`$ of $`1`$ gives $`\lambda=1`$. So $`\int k(z^{-1})\,dz=\int k(z)\,dz`$ for all $`k`$ on $`G_\infty`$.

(2c) *Self-adjointness.* Let $`F_1,H`$ be bounded, continuous and left $`\Gamma_S`$-invariant, and put $`(R_\infty(e)H)(g)=\int e(z)H(g(z,1))\,dz`$. Then $`\langle F_1,R_\infty(e)H\rangle_S=\langle R_\infty(e)F_1,H\rangle_S`$. The function $`(g,z)\mapsto\overline{F_1(g)}e(z)H(g(z,1))`$ is bounded by $`\|F_1\|_\infty\|H\|_\infty|e(z)|`$, which is $`\mu_S\otimes\mu_\infty`$-integrable since $`\mu_S`$ is finite and $`e`$ is integrable. So Fubini applies. Using (2a) for the $`\Gamma_S`$-invariant function $`g\mapsto\overline{F_1(g(z^{-1},1))}H(g)`$ and the element $`z`$, then (2b), and finally $`e(z^{-1})=\overline{e(z)}`$:

```math
\begin{aligned}
\langle F_1,R_\infty(e)H\rangle_S&=\int e(z)\int\overline{F_1(g)}H(g(z,1))\,d\mu_S\,dz=\int e(z)\int\overline{F_1(g(z^{-1},1))}H(g)\,d\mu_S\,dz\\
&=\int H(g)\,\overline{\int\overline{e(z)}\,F_1(g(z^{-1},1))\,dz}\,d\mu_S=\int H(g)\,\overline{\int e(z)F_1(g(z,1))\,dz}\,d\mu_S=\langle R_\infty(e)F_1,H\rangle_S .
\end{aligned}
```

*Proof of Claim 2.* Put $`H=F_2(\cdot\,(x,1))`$, which is bounded, continuous and left $`\Gamma_S`$-invariant. By [the rank-one formula](grh_gap_real_conv_translate.md), $`R_\infty(e)H=\frac{\overline{e(x)}}{e(1)}F_2`$. Since $`F_1`$ has type $`e`$ and $`e`$ is integrable, $`R_\infty(e)F_1=F_1`$. Hence, by (2c),

```math
\frac{\overline{e(x)}}{e(1)}\langle F_1,F_2\rangle_S=\langle F_1,R_\infty(e)H\rangle_S=\langle R_\infty(e)F_1,H\rangle_S=\langle F_1,F_2(\cdot\,(x,1))\rangle_S.\qquad\square
```

**Step 3 (the sharp partial integral).** *Claim 3: $`c\ne0`$, and for every function $`y':G\to\mathbb C`$ and every $`u\in G_f`$,*

```math
\mathcal P_{S_0^c}\Bigl(g\mapsto c^b_\varphi(g)\,\bigl\langle y',y(\cdot\,(1,u)g)\bigr\rangle_S\Bigr)=c\int_{G_\infty}\langle v,\Omega(x,1)v\rangle_{\mathcal F}\,\bigl\langle y',y(\cdot\,(x,1)(1,u))\bigr\rangle_S\,dx,
```

*where $`c^b_\varphi(g)=\langle\varphi,\omega_{1,b}(g,1)\varphi\rangle_V`$ is the [Weil matrix coefficient](../definitions/grh_weil_matrix_coeff.md).*

(3a) *Factorization.* The trivial character $`1`$ has weight $`0`$ with trivial tame characters. By [equivariance of the integrated action](grh_pair_weil_integrated_all.md) for the characters $`(1,b)`$,

```math
\omega_{1,b}((x,h),1)I(v)F=I\bigl(\omega^\infty_{0,\gamma'}(x,1)v\bigr)\bigl(\omega_{1,b}((1,h),1)F\bigr)\qquad(x\in G_\infty,\ h\in G_f).
```

By the definition of the [real pair Weil representation](../definitions/grh_real_pair_weil.md), the scalar factor of $`\omega^\infty_{\gamma_1,\gamma'}(x,1)`$ is $`\prod_w(\det1)^{\gamma_1(w)}(\det x_w)^{-\gamma'(w)}`$, which does not depend on $`\gamma_1`$. So $`\omega^\infty_{0,\gamma'}(x,1)=\Omega(x,1)`$. By [the pairing of integrated vectors](grh_data_inner_integrated.md), $`\langle I(v)f,I(w)f'\rangle_V=\langle v,w\rangle_{\mathcal F}\langle P^\infty f,P^\infty f'\rangle_V`$, where $`P^\infty=I(\varphi^\circ)`$ is the [real vacuum projection](../definitions/grh_proj_real.md). Now $`P^\infty F=F`$ by [the real projection fixes the finite part](grh_proj_real_of_mem_finite_part.md), using sharpness condition 2. Also $`P^\infty\omega_{1,b}((1,h),1)F=\omega_{1,b}((1,h),1)P^\infty F=\omega_{1,b}((1,h),1)F`$ by [commutation with finite Weil operators](grh_pair_weil_integrated_fin.md). Hence

```math
c^b_\varphi((x,h))=\langle v,\Omega(x,1)v\rangle_{\mathcal F}\;c^b_F((1,h)),
```

and for $`h\in K_{S_0^c}`$ sharpness condition 4 gives $`c^b_F((1,h))=\langle F,F\rangle_V\,\mathbf 1_{J\cap K_0}(h)`$.

(3b) *The mass of $`J\cap K_0`$.* By [existence of a level](grh_exists_level_pair_weil.md) for $`(1,b)`$, there is an open $`K\le G_f`$ with $`\omega_{1,b}((1,k),1)F=F`$ for $`k\in K`$. For $`k\in K\cap K_0\subseteq K_{S_0^c}`$ this gives $`c^b_F((1,k))=\langle F,F\rangle_V\ne0`$ (sharpness condition 1), so $`k\in J\cap K_0`$ by condition 4. Thus $`J\cap K_0`$ contains the open subgroup $`K\cap K_0`$ and is open. The group $`K_0`$ is compact and is the disjoint union of the cosets of $`J\cap K_0`$, which are open, so $`d=[K_0:J\cap K_0]`$ is finite. Then $`\mu_f(J\cap K_0)=1/d`$ because $`\mu_f(K_0)=1`$. Sharpness condition 5 gives $`c=\langle F,F\rangle_V/d`$, which is nonzero by condition 1.

(3c) *The integral.* Let $`g=(x,h)`$ with $`h\in K_{S_0^c}`$. If $`h\in J\cap K_0`$, then $`(1,u)(x,h)=(x,1)(1,u)(1,h)`$ and the right $`J`$-invariance of $`y`$ give $`y(z(1,u)g)=y(z(x,1)(1,u))`$ for all $`z`$. Together with (3a), the restriction of the integrand to $`G_\infty\times K_{S_0^c}`$ equals $`\Psi(x)\,\mathbf 1_{J\cap K_0}(h)`$, where

```math
\Psi(x)=\langle F,F\rangle_V\,\langle v,\Omega(x,1)v\rangle_{\mathcal F}\,\langle y',y(\cdot\,(x,1)(1,u))\rangle_S .
```

Since $`J\cap K_0\subseteq K_0\subseteq K_{S_0^c}`$, the partial integral is $`\int\Psi(x)\mathbf 1_{J\cap K_0}(h)\,d(\mu_\infty\otimes\mu_f)`$. The indicator $`\mathbf 1_{J\cap K_0}`$ is $`\mu_f`$-integrable with positive integral $`1/d`$. If $`\Psi`$ is $`\mu_\infty`$-integrable, then $`(x,h)\mapsto\Psi(x)\mathbf 1_{J\cap K_0}(h)`$ is $`\mu_\infty\otimes\mu_f`$-integrable and Fubini's theorem gives $`\frac{1}{d}\int_{G_\infty}\Psi(x)\,dx`$. Conversely, if $`(x,h)\mapsto\Psi(x)\mathbf 1_{J\cap K_0}(h)`$ is $`\mu_\infty\otimes\mu_f`$-integrable, then by Fubini's theorem its $`x`$-section is $`\mu_\infty`$-integrable for $`\mu_f`$-almost every $`h`$; since $`\mu_f(J\cap K_0)=1/d>0`$, some $`h\in J\cap K_0`$ has integrable $`x`$-section, which is $`\Psi`$ itself. Hence if $`\Psi`$ is not $`\mu_\infty`$-integrable, neither function is integrable, so both complex Bochner integrals vanish by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Pulling out the constant $`\langle F,F\rangle_V`$ unconditionally, the partial integral is $`\frac{\langle F,F\rangle_V}{d}\int_{G_\infty}\langle v,\Omega(x,1)v\rangle_{\mathcal F}\langle y',y(\cdot\,(x,1)(1,u))\rangle_S\,dx`$, which with (3b) is the claim. $`\square`$

**Step 4 (injectivity).** Suppose $`Ly=0`$. By Claim 1, $`\Theta(\varphi,y)=0`$ and $`y\in\mathcal A^{\mathrm{rd}}(S)`$. Sharpness condition 6 says $`\varphi`$ is [clean](../definitions/grh_is_clean.md). Put $`k(g)=c^b_\varphi(g)\langle y,y(\cdot\,g)\rangle_S`$. By [the doubling formula](grh_inner_product_formula.md) with $`f=f'=\varphi`$ and $`y'=y`$ (here $`2|n|<|m|`$ is used), $`k`$ is $`\mu_G`$-integrable.

For a finite set $`R`$ of finite places, put $`A_R=R\setminus S_0`$. It is finite and disjoint from $`S_0`$, so $`P^{A_R}_V\varphi=\varphi`$ by sharpness condition 3. [The dual datum](grh_exists_dual_datum.md) gives $`f'_R`$ with $`c^b_{\varphi,f'_R}(g)=\mathbf 1_{K_{A_R}}(g_f)\,c^b_\varphi(g)`$. The doubling formula with $`(f,f')=(\varphi,f'_R)`$ and $`y'=y`$ then gives

```math
0=\bigl\langle\Theta(f'_R,y),\Theta(\varphi,y)\bigr\rangle_T=\mu_T(G_T)\int\mathbf 1_{K_{A_R}}(g_f)\,k(g)\,d\mu_G=\mu_T(G_T)\,\mathcal P_{A_R}(k).
```

So $`\mathcal P_{A_R}(k)=0`$ by Claim 0. The finite places of $`E`$ are countable; enumerate them and let $`R_N`$ be the first $`N`$. The sets $`G_\infty\times K_{A_{R_N}}`$ decrease, and their intersection is $`G_\infty\times K_{S_0^c}`$, because every $`w\notin S_0`$ lies in $`A_{R_N}`$ for $`N`$ large. By dominated convergence (dominating function $`|k|`$), $`\mathcal P_{S_0^c}(k)=\lim_N\mathcal P_{A_{R_N}}(k)=0`$. Claim 3 with $`y'=y`$ and $`u=1`$ gives $`c\int\langle v,\Omega(x,1)v\rangle_{\mathcal F}\langle y,y(\cdot(x,1))\rangle_S\,dx=0`$, and $`c\ne0`$. By Claim 2 with $`F_1=F_2=y`$, the integrand is $`\langle v,\Omega(x,1)v\rangle_{\mathcal F}\frac{\overline{e(x)}}{e(1)}\langle y,y\rangle_S`$. Hence $`I_e\langle y,y\rangle_S=0`$, so $`\langle y,y\rangle_S=0`$. By [the inner product on forms is the Petersson product](grh_inner_eq_petersson.md), $`\langle y,y\rangle_{\mathbb C}=0`$ in the inner product space $`\mathcal A(S,e)`$, so $`y=0`$.

**Step 5 (coset representatives).** Put $`H=K_{S_0^c}`$. *Claim 5: for every $`g\in G_f`$ there is a unique $`\xi\in G_f/H`$ with $`r_\xi^{-1}g\in H`$.* Let $`h_\xi`$ be the chosen representative of $`\xi`$. By the definition of the [coset representative](../definitions/grh_coset_rep.md), $`(r_\xi)_w=(h_\xi)_w`$ for every $`w\in S_0^c`$. Since components are multiplicative, $`(r_\xi^{-1}g)_w=(h_\xi^{-1}g)_w`$ for $`w\in S_0^c`$. Hence $`r_\xi^{-1}g\in H\iff h_\xi^{-1}g\in H\iff gH=\xi`$. So $`\xi=gH`$ is the unique such coset. $`\square`$

**Step 6 (the coset sum).** Fix $`y'\in\mathcal A(S,e)`$. By Claim 1, $`y,y'\in\mathcal A^{\mathrm{rd}}(S)`$ and $`Ly=\Theta(\varphi,y)`$, $`Ly'=\Theta(\varphi,y')`$. Put $`\kappa(g)=\langle y',y(\cdot\,g)\rangle_S`$. By [the doubling formula](grh_inner_product_formula.md) with $`f=f'=\varphi`$ (clean by sharpness condition 6, and $`2|n|<|m|`$), $`c^b_\varphi\kappa`$ is $`\mu_G`$-integrable and

```math
\langle Ly',Ly\rangle_T=\mu_T(G_T)\int_Gc^b_\varphi\kappa\,d\mu_G .
```

Apply [the coset decomposition](grh_has_sum_partial_integral_coset.md) with the following data: $`B=\varnothing`$, $`A=D=S_0^c`$, $`\iota=G_f/H`$, $`t_\xi=r_\xi`$ (which lies in the group of elements supported on $`S_0^c\cup\overline{S_0^c}`$), $`f=\varphi`$, and the function $`\kappa`$. The hypotheses hold. First, $`P^{S_0^c}_V\varphi=\varphi`$ by sharpness condition 3. Second, $`c^b_\varphi\kappa`$ is integrable. Third, every subgroup lies in $`K_\varnothing=G_f`$. Fourth, $`K_{S_0^c}=K_{S_0^c}\cap K_\varnothing`$. Fifth, uniqueness of the representatives is Claim 5. Since $`\mathcal P_\varnothing`$ is the full integral, the family

```math
\Bigl(c^{\mathrm{vac}}_{|m|,b}(r_\xi)\,\mathcal P_{S_0^c}\bigl(g\mapsto c^b_\varphi(g)\,\kappa((1,r_\xi)g)\bigr)\Bigr)_{\xi\in G_f/H}
```

has sum $`\int_Gc^b_\varphi\kappa\,d\mu_G`$. Here $`\kappa((1,r_\xi)g)=\langle y',y(\cdot\,(1,r_\xi)g)\rangle_S`$. So Claim 3 with $`u=r_\xi`$ evaluates the partial integral as $`c\int\langle v,\Omega(x,1)v\rangle_{\mathcal F}\langle y',(R(r_\xi)y)(\cdot\,(x,1))\rangle_S\,dx`$, using $`y(z(x,1)(1,r_\xi))=(R(r_\xi)y)(z(x,1))`$. The right translate $`R(r_\xi)y`$ lies in $`\mathcal A(S,e)`$. It is continuous, bounded and left $`\Gamma_S`$-invariant. It is right invariant under the open subgroup $`r_\xi K_yr_\xi^{-1}`$, where $`K_y`$ is a level of $`y`$, since $`(R(r_\xi)y)(g(1,k))=y(g(1,r_\xi)(1,r_\xi^{-1}kr_\xi))`$. And $`R_\infty(e)`$ commutes with $`R(r_\xi)`$, because $`(h,1)`$ and $`(1,r_\xi)`$ commute. So Claim 2 with $`F_1=y'`$ and $`F_2=R(r_\xi)y`$ gives

```math
\mathcal P_{S_0^c}\bigl(g\mapsto c^b_\varphi(g)\kappa((1,r_\xi)g)\bigr)=c\,I_e\,\langle y',R(r_\xi)y\rangle_S .
```

Thus $`\bigl(c\,I_e\,\rho(r_\xi)\langle y',R(r_\xi)y\rangle_S\bigr)_\xi`$ has sum $`\int_Gc^b_\varphi\kappa\,d\mu_G`$, with $`\rho=c^{\mathrm{vac}}_{|m|,b}`$. Multiplying by $`\mu_T(G_T)`$ (a constant multiple of a convergent family converges to the multiple of its sum) and using $`A=\mu_T(G_T)I_e`$, we get that $`\bigl(Ac\,\rho(r_\xi)\langle y',R(r_\xi)y\rangle_S\bigr)_\xi`$ has sum $`\langle Ly',Ly\rangle_T`$. By the definition of the [vacuum-weighted Petersson term](../definitions/grh_coset_term.md), $`\rho(r_\xi)\langle y',R(r_\xi)y\rangle_S=\langle y',y\rangle_\xi`$. Together with Step 4, this proves the statement. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/RallisFormula.lean#L250-L266)

```lean
/-- Rallis inner product formula, rk T > 2 rk S, v an edge from type e: there is A ≠ 0 such
that, for F sharp for J of mass c, the lift L by v ⊗ F kills no nonzero J-invariant form y,
and ⟨Ly', Ly⟩ = Ac∑ρ(γ)⟨y', R(γ)y⟩ over cosets off S₀ (`cosetTerm`).

Known result: Rallis inner product formula by doubling. -/
lemma rallis_inner_product_euler {γ v e e'} (K : IsEdge (realPairWeil γ γ') e e' v) (hM : 2 * card
  n < card m) : ∃ A ≠ 0, ∀ (a b : AutChar E) {ψ ψ' S₀ J F c} [a.HasWeight γ ψ] [b.HasWeight γ' ψ'],
  IsSharp b S₀ F J c → ∀ y : S.Form e, HasLevel y
  J → let L := formLift (pairThetaKer S T a b) e e' (integrated _ v F); (L y = 0 → y = 0) ∧ ∀ y',
    HasSum (A * c * cosetTerm (card m) b S₀ᶜ y' y ·) (T.petersson (L y') (L y)) :=
  ⟨T.quotMeasure.real univ * _, by simpa using K.inner_ne_zero, fun a b ↦
  fun hF y hJ ↦ have A := (K.isArrow a b hF.mem_finitePart).1
  by simp [A.coe_formLift]; use fun e ↦ by
       simpa [y.2.petersson_real_translate K.isCuspKernel_source y.2, ← mul_assoc, K.inner_ne_zero,
                            ← inner_eq_petersson] using (integral_eq_zero_of_lift_eq_zero hF v hJ
         (A y).1 hM (A.coe_formLift y ▸ congr($e.1)) γ (A y).1), fun y' ↦ (inner_product_formula hM
    _ _ (hF.clean v) (A y).1 (A y').1).rec fun I e ↦ e ▸ .congr_fun (.mul_left _ (by
    simpa [↓hF.partialIntegral_eq v hJ γ, y'.2.petersson_real_translate K.isCuspKernel_source
      (y.2.comp_mul_right _), ← mul_assoc] using hasSum_partialIntegral_coset ∅ cosetRep
      (hF.vacuum_off _ v disjoint_compl_right) I nofun (left_eq_inf.2 nofun) ((existsUnique_congr
      (by simp +contextual [cosetRep, Quotient.eq_mk_iff_out, QuotientGroup.leftRel_apply])).1 <|
      @existsUnique_eq _ ⟦·⟧))) fun _ ↦ by rw [cosetTerm]; ring!⟩
```
