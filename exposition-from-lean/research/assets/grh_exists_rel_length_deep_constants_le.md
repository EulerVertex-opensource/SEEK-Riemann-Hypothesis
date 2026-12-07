---
type: lemma
title: "Colength of the constants that lift to deep points when there are few low jumps"
status: draft
source:
  kind: note
depends_on: [grh_kills_cokernel_of_is_unramified, grh_points_over_nonempty_of_kills_cokernel, grh_points_over_nonempty_of_no_multiple_near, grh_mem_with_exponents_of_le, grh_mem_with_exponents_of_deep, grh_exists_comb_of_jump_multiplicity_le, grh_rel_length_deep_constants_le, lib_ax_sen_tate, lib_tate_cp_galois_invariants]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_is_unramified, grh_pairing_side, grh_kummer_chart_letter, grh_step_back, grh_no_multiple_near, grh_is_in_jump_window, grh_jump_multiplicity, grh_ext_lattice, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_different_exp, grh_kills_cokernel, grh_jump, grh_hodge_tate_maps]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.exists_relLength_deepConstants_le"
  module: "New.Lift.FewLowJumps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/FewLowJumps.lean"
  lines: "101-143"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) with $`p\ge5`$, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with positive integer $`f`$ that is [unramified](../definitions/grh_kummer_chart_is_unramified.md). Let $`O`$ be coefficient data for $`k`$, and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over $`O`$ with kernel lattice $`Y`$, jump sets $`U_j`$ at the [letters](../definitions/grh_kummer_chart_letter.md) $`j\in\mathbb F_{p^f}^\times`$, and lattice $`C`$. Write $`i^{p^{-m}}`$ for the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`m`$ times.

Write $`L^{\mathrm{ext}}_S`$ for the [extension jump lattice](../definitions/grh_ext_lattice.md) of $`S`$, $`X=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S`$ for its ambient module, on which the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$ acts by the [semilinear action](../definitions/grh_semilinear_act.md), $`\mathfrak M^{\mathrm{loc}}=\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$ for its [localized Kisin module](../definitions/grh_kisin_loc.md), $`X^{c}_i`$ for the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`c`$ of $`L^{\mathrm{ext}}_S`$ at the letter $`i`$, and $`\pi_W\colon X\to W(C^\flat)\otimes_{\mathbb Z_p}C`$ for the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$. Let $`\mathrm{pr}_i(1\otimes C)\subseteq W(C^\flat)\otimes_{\mathbb Z_p}C`$ be the image of the $`\mathbb Z_p`$-linear map $`c\mapsto\mathrm{pr}_i(1\otimes c)`$, the [constant](../definitions/grh_constant_at.md) at $`i`$.

For $`t\in\mathbb Z`$ let $`r_t\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ be the family $`r_t(0,u)=t-u`$ and $`r_t(m,u)=-u`$ for $`m\ge1`$. For a letter $`i`$, $`t\in\mathbb Z`$ and a family $`c\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, let $`\mathcal D_i(t,c)\subseteq W(C^\flat)\otimes_{\mathbb Z_p}C`$ be the $`\mathbb Z_p`$-submodule of the deep constants

```math
\mathcal D_i(t,c)=\bigl\{\pi_W(x)\ :\ x\in\mathfrak M^{\mathrm{loc}}\cap X^{r_t}_i,\ \pi_W(x)\in\mathrm{pr}_i(1\otimes C),\ g\cdot x-x\in X^{c}_i\ \text{for all }g\in\Gamma'\bigr\}.
```

Let $`a,\eta,w\in\mathbb N`$, and for every letter $`j`$ let $`b_j,n_j,r_j\in\mathbb N`$ and a sign $`\varepsilon_j\in\{\pm1\}`$ be given. Assume that for every letter $`j`$:

1. $`b_j+w+\eta\le(p-3)a`$ and $`6(a+\eta+w)< b_j`$;
2. [no nonzero multiple](../definitions/grh_no_multiple_near.md) of $`p`$ lies within $`6(a+\eta+w)`$ of $`0`$, $`b_j`$ or $`-b_j`$;
3. $`U_j`$ [lies in the jump window](../definitions/grh_is_in_jump_window.md) $`(\eta,\varepsilon_j,b_j,w)`$;
4. with $`m_Y(j,u)`$ the [jump multiplicity](../definitions/grh_jump_multiplicity.md) of $`Y`$,

```math
\sum_{u=-\eta}^{\eta}f\,m_Y(j,u)\le n_j,\qquad \sum_{u\in U_j}f\,m_Y(j,u)\le r_j .
```

For a letter $`i`$ define the family $`D_i\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ by $`D_i=r_{2a+\eta}`$ if $`\varepsilon_i=1`$, and if $`\varepsilon_i=-1`$ by

```math
D_i(0,u)=b_i+w+2a,\qquad D_i(1,u)=w+1-u+\begin{cases}2a&\text{if }|u|\le\eta,\\0&\text{otherwise,}\end{cases}\qquad D_i(m,u)=-u\quad(m\ge2).
```

Then for every letter $`i`$, with $`i'=i^{p^{-1}}`$,

```math
\mathrm{length}_{\mathbb Z_p}\Bigl(\mathrm{pr}_i(1\otimes C)\big/\bigl(\mathrm{pr}_i(1\otimes C)\cap\mathcal D_i(0,D_i)\bigr)\Bigr)\le(2a+1)\,n_i+3(w+1)\,r_{i'}+6a\,n_{i'} .
```

## Proof

Write $`W=w`$ for the window width. Fix the letter $`i`$ and put $`i'=i^{p^{-1}}`$, $`K=\mathrm{pr}_i(1\otimes C)`$ and $`N=6(a+\eta+W)`$. For $`t\in\mathbb Z`$ and a family $`c`$, let $`\mathcal A_i(t,c)\subseteq\mathfrak M^{\mathrm{loc}}`$ be the set of $`x\in\mathfrak M^{\mathrm{loc}}\cap X^{r_t}_i`$ with $`\pi_W(x)\in K`$ and $`g\cdot x-x\in X^c_i`$ for all $`g\in\Gamma'`$, so that $`\mathcal D_i(t,c)=\pi_W(\mathcal A_i(t,c))`$. It is a $`\mathbb Z_p`$-submodule: $`X^{c}_i`$ and $`X^{r_t}_i`$ are $`A_{\inf}`$-submodules, $`\pi_W`$ is linear, $`K`$ is the image of a $`\mathbb Z_p`$-linear map, and each $`g`$ acts additively and commutes with multiplication by elements of $`\mathbb Z_p`$, so $`x\mapsto g\cdot x-x`$ is $`\mathbb Z_p`$-linear. For $`\mathbb Z_p`$-submodules $`M,M'`$ of a module write $`\ell(M,M')=\mathrm{length}_{\mathbb Z_p}(M/(M\cap M'))\in\mathbb N\cup\{\infty\}`$. Since $`k`$ is unramified, $`\delta_k=0`$, so $`\mathrm{cost}(m,y)=v_p(y)+3m`$ for the cost function in [the depth-raising lemma](grh_rel_length_deep_constants_le.md). All jump sets of $`L^{\mathrm{ext}}_S`$ are those of $`S`$ ([extension jump lattice](../definitions/grh_ext_lattice.md): $`U^E_j=U_j`$).

**Step 0 (three facts on lengths).** Let $`M,M',M''`$ be $`\mathbb Z_p`$-submodules of a $`\mathbb Z_p`$-module $`V`$.

- (L0) $`\ell(M,M')=0`$ if and only if $`M\subseteq M'`$.
- (L1) If $`\varphi\colon M_0\to V`$ is $`\mathbb Z_p`$-linear and $`M\subseteq M_0`$, then $`\ell(\varphi(M),M')=\ell(M,\varphi^{-1}(M'))`$. Indeed, $`x\mapsto\varphi(x)`$ induces a surjection $`M\to\varphi(M)/(\varphi(M)\cap M')`$ whose kernel is $`M\cap\varphi^{-1}(M')`$.
- (L2) If $`\ell(M,M')\le\alpha`$ and $`\ell(M',M'')\le\beta`$ with $`\alpha,\beta\in\mathbb N`$, then $`\ell(M,M'')\le\alpha+\beta`$. Indeed, let $`q\colon V\to V/M''`$. Then $`M/(M\cap M'')\cong q(M)`$, and $`0\to q(M\cap M')\to q(M)\to q(M)/q(M\cap M')\to0`$ is exact. The first term lies in $`q(M')\cong M'/(M'\cap M'')`$, so has length $`\le\beta`$. The third is a quotient of $`M/(M\cap M')`$ (the surjection $`M\to q(M)/q(M\cap M')`$ kills $`M\cap M'`$), so has length $`\le\alpha`$. Additivity of length on short exact sequences gives the claim.

**Claim A (colength bound from unit relations).** Let $`V`$ be a $`\mathbb Z_p`$-module, let $`L,L'\subseteq V`$ be $`\mathbb Z_p`$-submodules, and let $`e,m\in\mathbb N`$. Assume (A1) $`p^ex\in L'`$ for every $`x\in L`$, and (A2) for all $`x_0,\dots,x_m\in L`$ with $`px_j\in L'`$ for every $`j`$, there are $`c_0,\dots,c_m\in\mathbb Z_p`$ and an index $`j_0`$ with $`c_{j_0}=1`$ and $`\sum_jc_jx_j\in L'`$. Then $`\ell(L,L')\le e\,m`$.

Proof of Claim A. We fix $`L`$ and $`m`$ and induct on $`e`$, for all $`L'`$ at once. For $`e=0`$, (A1) says $`L\subseteq L'`$, so $`\ell(L,L')=0`$ by (L0). Let $`e\ge0`$, assume the claim for $`e`$, and let $`L,L'`$ satisfy (A1) with $`e+1`$ and (A2). Put $`T=\{x\in L:px\in L'\}`$, a $`\mathbb Z_p`$-submodule of $`L`$.

- The pair $`(L,T)`$ satisfies (A1) with $`e`$: for $`x\in L`$, $`p^ex\in L`$ and $`p\cdot p^ex=p^{e+1}x\in L'`$, so $`p^ex\in T`$.
- The pair $`(L,T)`$ satisfies (A2): let $`x_0,\dots,x_m\in L`$ with $`px_j\in T`$, that is $`px_j\in L`$ and $`p^2x_j\in L'`$. Applying (A2) for $`(L,L')`$ to the elements $`px_j`$ gives $`c_j\in\mathbb Z_p`$ with $`c_{j_0}=1`$ and $`p\sum_jc_jx_j=\sum_jc_j(px_j)\in L'`$. As $`\sum_jc_jx_j\in L`$, it lies in $`T`$.

By the induction hypothesis, $`\ell(L,T)\le e\,m`$. Next, $`Q=T/(T\cap L')`$ is killed by $`p`$, since $`px\in L'`$ for $`x\in T`$. So $`Q`$ is a vector space over $`\mathbb F_p=\mathbb Z_p/p\mathbb Z_p`$ whose $`\mathbb Z_p`$-submodules are its $`\mathbb F_p`$-subspaces, and its length is $`\dim_{\mathbb F_p}Q\in\mathbb N\cup\{\infty\}`$. If this dimension were at least $`m+1`$, there would be $`x_0,\dots,x_m\in T`$ with $`\mathbb F_p`$-linearly independent classes in $`Q`$. They lie in $`L`$ and satisfy $`px_j\in L'`$, so (A2) gives $`c_j`$ with $`c_{j_0}=1`$ and $`\sum_jc_jx_j\in L'\cap T`$. Then $`\sum_j\bar c_j[x_j]=0`$ in $`Q`$ with $`\bar c_{j_0}=1\ne0`$, a contradiction. Hence $`\ell(T,L')=\dim_{\mathbb F_p}Q\le m`$, and (L2) gives $`\ell(L,L')\le e\,m+m=(e+1)m`$. This proves Claim A.

**Claim B (nonzero jumps of the extension).** Let $`\rho_Y`$ be the representation of $`\Gamma`$ on $`Y`$, let $`\alpha\colon C\to Z^1_f(Y)`$ be the $`O`$-linear map of $`S`$, and let $`\rho_E`$ be the representation of $`L^{\mathrm{ext}}_S`$ on $`E=Y\times C`$, $`\rho_E(g)(y,c)=(\rho_Y(g)y+\alpha(c)(g),c)`$ ([extension jump lattice](../definitions/grh_ext_lattice.md)). Let $`\gamma\colon O\to\mathbb C_p`$ be a $`\mathbb Z_p`$-algebra homomorphism and $`u\in\mathbb Z`$ with $`u\ne0`$. Then $`\mathrm{HT}_u(\rho_Y,\gamma)`$ is finite-dimensional over $`\overline{\mathbb Q}_p`$, and $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_E,\gamma)\le\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_Y,\gamma)`$, for the spaces of [Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md) of weight $`u`$ and the [jump multiplicities](../definitions/grh_jump.md).

Proof of Claim B. Write $`\chi=\chi_{G_p}\circ j`$, where $`j\colon\Gamma\to G_p`$ is the structure map, which has open image. We use one topological fact twice: (T) if $`U`$ is an open neighbourhood of $`1`$ in $`G_p`$, then $`j(\Gamma)\cap U`$ is an open neighbourhood of $`1`$ in the profinite group $`G_p`$, so it contains an open subgroup $`H`$. By Galois theory $`H=\mathrm{Gal}(\overline{\mathbb Q}_p/K)`$ with $`K=\overline{\mathbb Q}_p^H`$ finite over $`\mathbb Q_p`$, and every $`\sigma\in H`$ has the form $`\sigma=j(g)`$ with $`j(g)\in U`$, and then $`\chi(g)`$ is the cyclotomic character of $`\sigma`$.

(i) *Finiteness.* The $`O`$-module $`Y`$ is finite free; let $`y_1,\dots,y_n`$ generate it. An additive $`\gamma`$-semilinear map $`h\colon Y\to\mathbb C_p`$ satisfies $`h(\sum_sr_sy_s)=\sum_s\gamma(r_s)h(y_s)`$, so it is determined by its values at the $`y_s`$, and $`\Phi\colon h\mapsto(h(y_1),\dots,h(y_n))`$ is an injective $`\overline{\mathbb Q}_p`$-linear map $`\mathrm{HT}_u(\rho_Y,\gamma)\to\mathbb C_p^n`$. We show that if $`h_1,\dots,h_k\in\mathrm{HT}_u(\rho_Y,\gamma)`$ are $`\overline{\mathbb Q}_p`$-linearly independent, then $`\Phi(h_1),\dots,\Phi(h_k)`$ are $`\mathbb C_p`$-linearly independent; hence $`k\le n`$ and $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_Y,\gamma)\le n`$. Suppose not. Among the nontrivial relations $`\sum_lc_l\Phi(h_l)=0`$ with $`c_l\in\mathbb C_p`$ choose one with the fewest nonzero coefficients, scaled so that $`c_{l_0}=1`$. The map $`h=\sum_lc_lh_l`$ is additive and $`\gamma`$-semilinear and vanishes at every $`y_s`$, so $`h=0`$. By the definition of $`\mathrm{HT}_u`$ there is an open neighbourhood $`U`$ of $`1`$ in $`G_p`$ (the intersection of the finitely many neighbourhoods for the pairs $`(h_l,y_s)`$) such that $`h_l(\rho_Y(g)y_s)=\chi(g)^{-u}j(g)(h_l(y_s))`$ for all $`l,s`$ and all $`g`$ with $`j(g)\in U`$. Fix such a $`g`$. Applying the field automorphism $`j(g)`$ of $`\mathbb C_p`$ to $`\sum_lc_lh_l(y_s)=0`$ and multiplying by $`\chi(g)^{-u}\in\mathbb Z_p^\times`$ gives $`\sum_lj(g)(c_l)\,h_l(\rho_Y(g)y_s)=0`$, while $`h=0`$ gives $`\sum_lc_l\,h_l(\rho_Y(g)y_s)=0`$. Subtracting, the additive $`\gamma`$-semilinear map $`\sum_l(j(g)(c_l)-c_l)h_l`$ vanishes at the elements $`\rho_Y(g)y_s`$, which generate $`Y`$ over $`O`$ because $`\rho_Y(g)`$ is an $`O`$-linear automorphism. So it is $`0`$, and $`\sum_l(j(g)(c_l)-c_l)\Phi(h_l)=0`$ is a relation whose nonzero coefficients occur only where $`c_l\ne0`$ and whose coefficient at $`l_0`$ is $`0`$. By minimality it is trivial: $`j(g)(c_l)=c_l`$ for all $`l`$. With $`H`$ as in (T), every $`c_l`$ is fixed by $`H`$, so $`c_l\in\mathbb C_p^H=\overline{\mathbb Q}_p^H\subseteq\overline{\mathbb Q}_p`$ by the [Ax–Sen–Tate theorem](../library/ax_zeros_polynomials/assets/lib_ax_sen_tate.md). Then $`\sum_lc_lh_l`$ is a nontrivial $`\overline{\mathbb Q}_p`$-linear combination with $`\Phi(\sum_lc_lh_l)=0`$, so $`\sum_lc_lh_l=0`$ by injectivity of $`\Phi`$, contradicting the independence of the $`h_l`$.

(ii) *Restriction.* Let $`\iota\colon Y\to E`$, $`y\mapsto(y,0)`$. Since $`\alpha(0)=0`$, $`\rho_E(g)\iota(y)=\iota(\rho_Y(g)y)`$. Hence for $`h\in\mathrm{HT}_u(\rho_E,\gamma)`$ the map $`h\circ\iota`$ is additive and $`\gamma`$-semilinear, and $`h(\iota(\rho_Y(g)y))=h(\rho_E(g)\iota(y))=\chi(g)^{-u}j(g)(h(\iota(y)))`$ for $`j(g)`$ near $`1`$; so $`h\circ\iota\in\mathrm{HT}_u(\rho_Y,\gamma)`$, and $`h\mapsto h\circ\iota`$ is $`\overline{\mathbb Q}_p`$-linear. It is injective. Let $`h\circ\iota=0`$, let $`c\in C`$ and put $`z=h(0,c)`$. For every $`g`$, $`\rho_E(g)(0,c)=(\alpha(c)(g),c)`$, so $`h(\rho_E(g)(0,c))=h(\alpha(c)(g),0)+h(0,c)=z`$. The condition defining $`\mathrm{HT}_u(\rho_E,\gamma)`$ at $`(0,c)`$ gives an open neighbourhood $`U`$ of $`1`$ with $`z=\chi(g)^{-u}j(g)(z)`$ whenever $`j(g)\in U`$. With $`H=\mathrm{Gal}(\overline{\mathbb Q}_p/K)`$ as in (T), this says $`\chi_{\mathrm{cyc}}(\sigma)^{-u}\sigma(z)=z`$ for all $`\sigma\in G_K`$, that is, $`z\in\mathbb C_p(-u)^{G_K}`$. Since $`-u\ne0`$, [Tate's theorem](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md) gives $`z=0`$. Hence $`h(y,c)=h(y,0)+h(0,c)=0`$ for all $`(y,c)\in E`$, so $`h=0`$.

By (i) and (ii), $`\mathrm{HT}_u(\rho_E,\gamma)`$ embeds $`\overline{\mathbb Q}_p`$-linearly into the finite-dimensional space $`\mathrm{HT}_u(\rho_Y,\gamma)`$. So both dimensions are actual dimensions (the convention for infinite dimension does not arise), and the inequality holds. This proves Claim B.

**Step 1 (constants lift).** Let $`s\in\mathbb N`$, put $`\sigma=\max(a-s,0)`$, and let $`I_s=I(r_{-\sigma},r_{2a+\eta})`$ be the improved family of [the improved-exponent lemma](grh_mem_with_exponents_of_deep.md). At levels $`m\ge1`$ both families equal $`-u`$, so $`I_s(m,u)=-u`$ (if $`-u>0`$ it is $`-u`$, otherwise $`\min(-u,0)=-u`$). At level $`0`$,

```math
I_s(0,u)=\begin{cases}2a+\eta-u&\text{if }-\sigma-u>0,\\ \min(2a+\eta-u,0)&\text{otherwise.}\end{cases}
```

*Claim.* If $`d\in C`$ and $`t\in\mathbb Z`$ satisfy $`t-u\le I_s(0,u)`$ for every $`u\in U_i`$, then $`p^s\mathrm{pr}_i(1\otimes d)\in\mathcal D_i(t,r_{2a+\eta})`$.

Proof of the claim. (a) Every $`u\in U_j`$, for any letter $`j`$, satisfies $`u\le(p-3)(s+\sigma)`$. By hypothesis 3, either $`u\le\eta`$, or $`\varepsilon_j=1`$ and $`u\le b_j+W`$, or $`\varepsilon_j=-1`$ and $`u\le-b_j<0`$. In each case $`u\le b_j+W+\eta\le(p-3)a\le(p-3)(s+\sigma)`$ by hypothesis 1, since $`s+\sigma\ge a`$. As $`k`$ is unramified and $`p\ge5`$, [the cokernel killer for unramified charts](grh_kills_cokernel_of_is_unramified.md) shows that $`p^sE_k^\sigma`$ [kills the cokernel](../definitions/grh_kills_cokernel.md) at $`i`$.
(b) By [points from a cokernel killer](grh_points_over_nonempty_of_kills_cokernel.md) there is a point of $`S`$ over $`p^sd`$ at $`i`$ with exponents $`r_{-\sigma}`$ and depth $`r_{-\sigma}`$.
(c) Apply [deepening near no multiple](grh_points_over_nonempty_of_no_multiple_near.md) of $`p`$ with $`\kappa=s`$, $`n=N`$, $`b=b_i`$, $`\ell=o=r_{-\sigma}`$, $`h=r_{2a+\eta}`$. Hypothesis 2 at $`i`$ gives its gap hypothesis. For its range hypothesis let $`m\in\mathbb N`$, $`u\in U_{i^{p^{-m}}}`$ and $`r_{-\sigma}(m,u)\le y< r_{2a+\eta}(m,u)`$. For $`m\ge1`$ both sides are $`-u`$, so no such $`y`$ exists. For $`m=0`$ we have $`u\in U_i`$ and $`-a\le-\sigma\le y+u<2a+\eta`$. If $`|u|\le\eta`$, then $`|y|\le2a+2\eta\le N`$. If $`\varepsilon_i=1`$ and $`b_i\le u\le b_i+W`$, then $`|y+b_i|\le2a+\eta+W\le N`$. If $`\varepsilon_i=-1`$ and $`b_i\le-u\le b_i+W`$, then $`|y-b_i|\le2a+\eta+W\le N`$. So $`y\in W_N(b_i)\cup W_N(-b_i)`$ in all cases. Since $`\delta_k=0`$, we get a point $`x`$ of $`S`$ over $`p^{s}d`$ at $`i`$ with exponents $`I_s`$ and depth $`r_{2a+\eta}`$.
(d) The point $`x`$ lies in $`\mathfrak M^{\mathrm{loc}}`$, $`\pi_W(x)=p^s\mathrm{pr}_i(1\otimes d)\in K`$, and $`g\cdot x-x\in X^{r_{2a+\eta}}_i`$ for all $`g\in\Gamma'`$. Moreover $`r_t\le I_s`$ on all pairs $`(m,u)`$ with $`u\in U_{i^{p^{-m}}}`$: at $`m\ge1`$ both are $`-u`$, and at $`m=0`$ this is the assumption. By [monotonicity in the exponents](grh_mem_with_exponents_of_le.md), $`x\in X^{r_t}_i`$. Hence $`x\in\mathcal A_i(t,r_{2a+\eta})`$, and $`p^s\mathrm{pr}_i(1\otimes d)=\pi_W(x)\in\mathcal D_i(t,r_{2a+\eta})`$.

**Step 2 (low jumps, induction).** Write $`\mathcal D(t)=\mathcal D_i(t,r_{2a+\eta})`$ and $`\mathcal A(t)=\mathcal A_i(t,r_{2a+\eta})`$. We show by induction on $`t`$ that for all integers $`-\eta\le t\le0`$,

```math
\ell(K,\mathcal D(t))\le a\sum_{u=-\eta}^{t-1}f\,m_Y(i,u).
```

*Base $`t=-\eta`$.* Let $`\kappa=\mathrm{pr}_i(1\otimes d)\in K`$. Apply Step 1 with $`s=0`$ (so $`\sigma=a`$) and $`t=-\eta`$. For $`u\in U_i`$: if $`-a-u>0`$, then $`I_0(0,u)=2a+\eta-u\ge-\eta-u`$. Otherwise $`u\ge-a`$, so $`u`$ is not in the negative far window ($`u\le-b_i<-a`$ is impossible since $`b_i>a`$), hence $`u\ge-\eta`$; then $`-\eta-u\le0`$ and $`-\eta-u\le2a+\eta-u`$, so $`-\eta-u\le I_0(0,u)`$. Thus $`\kappa\in\mathcal D(-\eta)`$, so $`K\subseteq\mathcal D(-\eta)`$ and $`\ell(K,\mathcal D(-\eta))=0`$ by (L0). The right side is the empty sum.

*Step $`t\to t+1`$,* for $`-\eta\le t`$ and $`t+1\le0`$. By the induction hypothesis and (L2) it suffices to show $`\ell(\mathcal D(t),\mathcal D(t+1))\le a\,f\,m_Y(i,t)`$, since $`\sum_{u=-\eta}^{t-1}+\;(\text{term }u=t)=\sum_{u=-\eta}^{t}`$. By (L1) applied to $`\pi_W`$ on $`\mathfrak M^{\mathrm{loc}}`$, $`\ell(\mathcal D(t),\mathcal D(t+1))=\ell(\mathcal A(t),L')`$ with $`L'=\{x\in\mathfrak M^{\mathrm{loc}}:\pi_W(x)\in\mathcal D(t+1)\}`$. We apply Claim A with $`V=\mathfrak M^{\mathrm{loc}}`$, $`L=\mathcal A(t)`$, $`L'`$ as above, $`e=a`$ and $`m=f\,m_Y(i,t)`$.

- *Hypothesis (A1).* Let $`x\in\mathcal A(t)`$, so $`\pi_W(x)=\mathrm{pr}_i(1\otimes d)`$ for some $`d\in C`$. Apply Step 1 with $`s=a`$ (so $`\sigma=0`$, and $`I_a(0,u)`$ is $`2a+\eta-u`$ if $`u<0`$ and $`\min(2a+\eta-u,0)`$ if $`u\ge0`$) and with $`t+1`$ in place of $`t`$. If $`u<0`$, then $`t+1-u\le-u\le2a+\eta-u`$. If $`u\ge0`$, then $`t+1-u\le0`$ and $`t+1-u\le2a+\eta-u`$. So $`\pi_W(p^ax)=p^a\mathrm{pr}_i(1\otimes d)\in\mathcal D(t+1)`$, that is, $`p^ax\in L'`$.
- *Hypothesis (A2).* Let $`x_0,\dots,x_m\in\mathcal A(t)`$ (the condition $`px_j\in L'`$ is not needed). Since $`t\le-1`$, $`t\ne0`$. The lattice $`L^{\mathrm{ext}}_S`$ has the representation $`\rho_\alpha(g)(y,c)=(\rho(g)y+\alpha(c)(g),c)`$ on $`Y\times C`$, where $`\alpha\colon C\to Z^1_f(Y)`$ is the $`O`$-linear map of $`S`$. So for every $`\gamma`$, Claim B (with $`\rho_E=\rho_\alpha`$ and $`u=t\ne0`$) gives $`\dim\mathrm{HT}_t(\rho_\alpha,\gamma)\le\dim\mathrm{HT}_t(\rho_Y,\gamma)`$. Summing over the $`\gamma`$ with $`\gamma(\zeta)=\theta([i])`$ (the same index set for both lattices, as they share the coefficient data) gives $`m_{L^{\mathrm{ext}}_S}(i,t)\le m_Y(i,t)`$. Now apply [the unit-combination lemma](grh_exists_comb_of_jump_multiplicity_le.md) to $`L=L^{\mathrm{ext}}_S`$, $`o=r_t`$, $`u=t`$, $`n=m_Y(i,t)`$, $`b=0`$, $`l=i`$ (so $`l^{p^{-0}}=i`$), and the $`x_j`$, which lie in $`\mathfrak M^{\mathrm{loc}}\cap X^{r_t}_i`$. Its order hypothesis holds: for $`v\in U_i`$ with $`v< t`$, $`r_t(0,t)=0< t-v=r_t(0,v)`$. We get $`c_j\in\mathbb Z_p`$ with some $`c_{j_0}=1`$ and $`y=\sum_jc_jx_j=y_1+y_2`$, where $`y_1\in\mathfrak M^{\mathrm{loc}}\cap X^{r_t^{+E}}_i`$ and $`y_2\in\mathfrak M^{\mathrm{loc}}\cap X^{\rho}_i`$ with $`\rho=r_t^{+(0,t)}`$. Since $`\rho\le r_t^{+E}`$ everywhere, the monotonicity lemma gives $`y_1\in X^\rho_i`$, so $`y\in\mathfrak M^{\mathrm{loc}}\cap X^\rho_i`$. Moreover $`\pi_W(y)=\sum_jc_j\pi_W(x_j)\in K`$ and $`g\cdot y-y=\sum_jc_j(g\cdot x_j-x_j)\in X^{r_{2a+\eta}}_i`$ for all $`g\in\Gamma'`$. By the improved-exponent lemma, $`y\in X^{I(\rho,r_{2a+\eta})}_i`$. We check $`r_{t+1}\le I(\rho,r_{2a+\eta})`$. At levels $`m\ge1`$ both families in $`I`$ are $`-u`$, so it equals $`-u=r_{t+1}(m,u)`$. At level $`0`$, $`\rho(0,u)=t-u+[u=t]`$ and $`r_{2a+\eta}(0,u)=2a+\eta-u`$. If $`u=t`$, then $`\rho(0,t)=1>0`$ and $`I=2a+\eta-t\ge1=r_{t+1}(0,t)`$. If $`u< t`$, then $`\rho(0,u)>0`$ and $`I=2a+\eta-u\ge t+1-u`$ because $`t+1\le0`$. If $`u>t`$, then $`u\ge t+1`$ and $`I=\min(2a+\eta-u,0)\ge t+1-u`$. The monotonicity lemma gives $`y\in X^{r_{t+1}}_i`$, so $`y\in\mathcal A(t+1)`$ and $`y\in L'`$.

Hence $`\ell(\mathcal A(t),L')\le a\,f\,m_Y(i,t)`$, which completes the induction.

**Step 3 (bound at $`t=0`$).** Taking $`t=0`$ in Step 2, and using that all terms are nonnegative and hypothesis 4,

```math
\ell(K,\mathcal D_i(0,r_{2a+\eta}))\le a\sum_{u=-\eta}^{-1}f\,m_Y(i,u)\le a\sum_{u=-\eta}^{\eta}f\,m_Y(i,u)\le a\,n_i .
```

If $`\varepsilon_i=1`$, then $`D_i=r_{2a+\eta}`$ and $`a\,n_i\le(2a+1)n_i+3(W+1)r_{i'}+6a\,n_{i'}`$, which proves the statement. From now on let $`\varepsilon_i=-1`$. Put $`B_0=b_i+W+2a>0`$. By division with remainder there is $`q\in\mathbb Z`$ with $`B_0\le qp< B_0+p`$; in particular $`qp>0`$. Let $`e\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ be the family $`e(0,u)=qp`$ and $`e(m,u)=-u`$ for $`m\ge1`$. Since $`\varepsilon_i=-1`$, hypothesis 3 says every $`u\in U_i`$ has $`|u|\le\eta`$ or $`b_i\le-u\le b_i+W`$.

**Step 4 (raise level $`0`$ to $`qp`$).** We apply [the depth-raising lemma](grh_rel_length_deep_constants_le.md) at level $`0`$ (so the letter there is $`i^{p^{-0}}=i`$), with $`c=r_{2a+\eta}`$, $`c'=e`$, $`A=0`$, $`B=a+1`$; its hypotheses on $`\eta,n,r`$ are hypothesis 4 here, and $`k`$ is unramified.

1. The interval $`(c(0,v),c(0,v)+p^0)`$ contains no integer.
2. $`-u\le c(m,u)`$: at $`m=0`$, $`c(0,u)=2a+\eta-u`$; at $`m\ge1`$, $`c(m,u)=-u`$. For $`m\ne0`$, $`e(m,u)=-u=c(m,u)`$.
3. $`e(0,\cdot)`$ is constant, hence nonincreasing.
4. Let $`u\in U_i`$; the sum is over $`2a+\eta-u\le y< qp`$ of $`\mathrm{cost}(0,y)=v_p(y)`$. If $`|u|\le\eta`$, the lower end is $`\ge2a\ge0`$, so with $`M=qp\in\mathbb N`$ the sum is at most $`\sum_{y=0}^{M}v_p(y)=\sum_{y=1}^Mv_p(y)=v_p(M!)`$. By Legendre's formula $`(p-1)v_p(M!)=M-s_p(M)\le M`$, where $`s_p(M)\ge0`$ is the digit sum (Mathlib `sub_one_mul_padicValNat_factorial`). By hypothesis 1, $`M\le B_0+p-1\le(p-3)a-\eta+2a+p-1\le(p-1)(a+1)`$, so $`v_p(M!)\le a+1`$. If $`|u|>\eta`$, then $`b_i\le-u\le b_i+W`$, and every $`y`$ in the range satisfies $`y\ge2a+\eta+b_i>0`$. If $`p\mid y`$, then $`p\mid qp-y`$ and $`qp-y\ge1`$, so $`qp-y\ge p`$ and $`y\le qp-p< B_0`$. Then $`b_i\le y< b_i+W+2a`$, so $`|y-b_i|\le N`$ and $`y\in W_N(b_i)`$, and hypothesis 2 at $`i`$ forces $`y=0`$, a contradiction. So $`v_p(y)=0`$ and the sum is $`0`$.

The lemma gives $`\ell(\mathcal D_i(0,r_{2a+\eta}),\mathcal D_i(0,e))\le0\cdot r_i+(a+1)n_i`$.

**Step 5 (raise level $`1`$ to $`D_i`$).** We apply the depth-raising lemma at level $`1`$ (so the letter there is $`i'`$), with $`c=e`$, $`c'=D_i`$, $`A=3(W+1)`$, $`B=6a`$. Write $`\lambda(u)=1`$ if $`|u|\le\eta`$ and $`\lambda(u)=0`$ otherwise, so $`D_i(1,u)=W+1-u+2a\lambda(u)`$.

1. For every $`v`$, the integers strictly between $`e(0,v)=qp`$ and $`qp+p`$ are not divisible by $`p`$.
2. At $`m=0`$ and $`u\in U_i`$: $`-u\le\max(\eta,b_i+W)\le B_0\le qp=e(0,u)`$, and $`D_i(0,u)=B_0\le qp`$. At $`m\ge1`$: $`e(m,u)=-u`$, and for $`m\ge2`$, $`D_i(m,u)=-u`$.
3. Let $`u< v`$ in $`U_{i'}`$; hypothesis 3 at $`i'`$ gives $`|z|\le\eta`$ or $`b_{i'}\le\varepsilon_{i'}z\le b_{i'}+W`$ for each $`z\in\{u,v\}`$. If $`\lambda(u)=\lambda(v)`$, then $`D_i(1,v)< D_i(1,u)`$. If $`\lambda(u)=1`$ and $`\lambda(v)=0`$, then $`D_i(1,v)=W+1-v< W+1-u\le D_i(1,u)`$. If $`\lambda(u)=0`$ and $`\lambda(v)=1`$, then $`u< v\le\eta< b_{i'}`$ forces $`u\le-b_{i'}`$, so $`v-u\ge b_{i'}-\eta>2a`$ (as $`b_{i'}>N\ge2a+\eta`$), and $`D_i(1,v)=W+1-v+2a< W+1-u=D_i(1,u)`$. So $`D_i(1,\cdot)`$ is nonincreasing on $`U_{i'}`$.
4. Let $`u\in U_{i'}`$. The sum runs over the $`W+1+2a\lambda(u)`$ integers $`y`$ with $`-u\le y\le-u+W+2a\lambda(u)`$, and $`\mathrm{cost}(1,y)=v_p(y)+3`$. Each such $`y`$ lies in $`W_N(b_{i'})\cup W_N(-b_{i'})`$: if $`\lambda(u)=1`$, then $`|y|\le\eta+W+2a\le N`$; if $`b_{i'}\le u\le b_{i'}+W`$, then $`|y+b_{i'}|\le W`$; if $`b_{i'}\le-u\le b_{i'}+W`$, then $`0\le y-b_{i'}\le2W`$. By hypothesis 2 at $`i'`$, $`p\mid y`$ implies $`y=0`$, so $`v_p(y)=0`$ in all cases and $`\mathrm{cost}(1,y)\le3`$. The sum is at most $`3(W+1+2a\lambda(u))=3(W+1)+6a\lambda(u)`$.

The lemma gives $`\ell(\mathcal D_i(0,e),\mathcal D_i(0,D_i))\le3(W+1)r_{i'}+6a\,n_{i'}`$.

**Step 6 (conclusion).** Applying (L2) to Steps 3, 4 and 5,

```math
\ell(K,\mathcal D_i(0,D_i))\le a\,n_i+(a+1)n_i+3(W+1)r_{i'}+6a\,n_{i'}=(2a+1)n_i+3(W+1)r_{i'}+6a\,n_{i'},
```

which is the claimed bound, since $`\ell(K,\mathcal D_i(0,D_i))`$ is the length of $`\mathrm{pr}_i(1\otimes C)/(\mathrm{pr}_i(1\otimes C)\cap\mathcal D_i(0,D_i))`$. $`\blacksquare`$

## Formalization

```lean
lemma exists_relLength_deepConstants_le i : relLength (S.constantAt i).range
  (S.deepConstants i 0 (if ε i = 1 then raisedAtE (2 * a + η) else fun l u ↦
  if l = 1 then W + 1 - u + if |u| ≤ η then 2 * a else 0 else if l = 0 then b i + W + 2 * a else
  -u)) ≤ ↑((2 * a + 1) * n i + (3 * (W + 1) * r (i.stepBack 1) + 6 * a * n (i.stepBack 1))) :=
```
