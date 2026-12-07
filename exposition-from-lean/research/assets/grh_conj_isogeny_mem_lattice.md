---
type: lemma
title: "Galois conjugation of isogenies between CM lattices"
status: draft
source:
  kind: note
depends_on: [grh_comp_mul_mem_sections, grh_monomial_section_mem, grh_section_division, grh_theta_mem, grh_theta_eq_zero_iff, grh_phi_theta_cube_spec, grh_phi_theta_cube_sq_add, grh_sections_le_span_monomial_section, lib_sigma_quasi_periodicity, lib_weierstrass_parametrization, lib_weierstrass_second_order_equation, lib_weierstrass_wp_prime_zeros, lib_entire_taylor_expansion, lib_lattice_periodic_entire_constant]
uses_definitions: [grh_cm_lattice, grh_is_isogeny, grh_cm_lattice_theta, grh_cm_lattice_sections, grh_monomial_section, grh_monomial_deg, grh_phi_theta_cube, grh_translated_wp, grh_translated_wp_deriv, grh_twisted_translate, grh_multiplier, lib_normalized_sigma_function, grh_is_appell_humbert]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "conj_isogeny_mem_lattice"
  module: "Lib.CM.MainTheorem.ConjugateCurve"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/MainTheorem/ConjugateCurve.lean"
  lines: "19-36"
---

## Statement

Let $`d,d'\in\mathbb N`$ with $`d`$ a prime, $`d\equiv7\pmod 8`$, let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, and let $`\sigma`$ be a field automorphism of $`\mathbb C`$ fixing $`K`$ pointwise. Let $`C,D`$ be [CM lattices](../definitions/grh_cm_lattice.md) for $`d`$ and $`C',D'`$ CM lattices for $`d'`$; write $`\Lambda_X`$, $`t_X`$, $`a_1(X)`$ for the period lattice, the point of order two and the parameter of a CM lattice $`X`$. Let $`a\in\mathbb C`$ and $`N\in\mathbb N`$, and assume

```math
a_1(C')=\sigma(a_1(C)),\qquad a_1(D')=\sigma(a_1(D)),
```

and that multiplication by $`a`$ is an [isogeny](../definitions/grh_is_isogeny.md) of degree $`N`$ from the period pair of $`C`$ to that of $`D`$. Then:

1. $`\sigma(a)\,l\in\Lambda_{D'}`$ for every $`l\in\Lambda_{C'}`$;
2. if $`\sigma(a)\,t_{C'}\in\Lambda_{D'}`$, then $`a\,t_C\in\Lambda_D`$;
3. if moreover $`d'`$ is a prime with $`d'\equiv7\pmod 8`$, $`a\ne0`$, and multiplication by $`\sigma(a)`$ is an isogeny of degree $`N`$ from the period pair of $`C'`$ to that of $`D'`$, then in $`\mathbb C[[X]]`$

   $`\displaystyle Q_{D,D'}(\sigma(a)X)=Q_{C,C'}(X)^N .`$

Here, for CM lattices $`Y`$ and $`Y'`$, $`Q_{Y,Y'}=T(\theta_{Y'})\cdot T^{\sigma}(\theta_Y)^{-1}`$, where $`\theta`$ is the [normalized CM theta function](../definitions/grh_cm_lattice_theta.md), $`T(f)=\sum_{n\ge0}\frac{f^{(n)}(0)}{n!}X^n`$ is the Taylor series at $`0`$ of a function $`f\colon\mathbb C\to\mathbb C`$ (iterated complex derivatives), $`T^\sigma(f)`$ is $`T(f)`$ with $`\sigma`$ applied to every coefficient, and the inverse is the inverse in $`\mathbb C[[X]]`$ (taken to be $`0`$ when the constant term vanishes).

## Proof

**Notation.** For a CM lattice $`X`$ (for any parameter) write $`\Lambda_X`$, $`t_X`$, $`a_1(X)`$ for its lattice, point of order two and parameter, $`A_X`$ for the area and $`H_X(u,v)=(\pi/A_X)\overline uv`$ for the Hermitian form of its period pair, $`\chi_X`$ for its [multiplier](../definitions/grh_multiplier.md), and $`\Theta_X(m)`$ for its space of degree-$`m`$ [sections](../definitions/grh_cm_lattice_sections.md). Write $`s_X`$ for the [normalized sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) of its period pair (to avoid a clash with the automorphism $`\sigma`$), $`\wp_X`$ and $`g_2(X)`$ for its Weierstrass function and invariant, and $`e_X=\wp_X(t_X)`$. Let $`G_X`$ be the [sigma–theta expression](../definitions/grh_phi_theta_cube.md), and $`M_X(i,j,k)=\theta_X^i(s_X^2)^jG_X^k`$ the [monomial section](../definitions/grh_monomial_section.md), whose [degree](../definitions/grh_monomial_deg.md) is $`i+2j+3k`$. The [translated Weierstrass function](../definitions/grh_translated_wp.md) is $`\xi_X(z)=\wp_X(z+t_X)-e_X`$, and the [translated derivative](../definitions/grh_translated_wp_deriv.md) is $`\eta_X(z)=\tfrac12(\wp_X'(z+t_X)-a_1(X)\xi_X(z))`$. Put $`\Omega_X=\{z\in\mathbb C: z+t_X\notin\Lambda_X\}`$. The CM-lattice axioms used below are $`g_2(X)=12e_X^2-4`$, $`2t_X\in\Lambda_X`$, $`t_X\notin\Lambda_X`$ and $`a_1(X)^2=12e_X`$. For a series $`F`$ and $`c\in\mathbb C`$, $`R_cF=F(cX)`$ is the rescaled series, and $`\sigma_*F`$ applies $`\sigma`$ to every coefficient, so $`T^\sigma(f)=\sigma_*T(f)`$. Throughout, $`b=\sigma(a)`$.

**Claim 1 (Taylor calculus).** Let $`f,g`$ be holomorphic on an open neighbourhood of $`0`$. Then $`[X^n]T(f)=f^{(n)}(0)/n!`$ with genuine complex derivatives, and:

- (a) $`T(f)`$ depends only on the restriction of $`f`$ to a neighbourhood of $`0`$;
- (b) $`T(\lambda f+\mu g)=\lambda T(f)+\mu T(g)`$, $`T(fg)=T(f)T(g)`$, $`T(f^n)=T(f)^n`$, and $`T(1)=1`$;
- (c) $`T(z\mapsto f(cz))=R_cT(f)`$ for $`c\in\mathbb C`$;
- (d) $`[X^n]T(f')=(n+1)[X^{n+1}]T(f)`$;
- (e) the constant coefficient of $`T(f)`$ is $`f(0)`$;
- (f) $`\sigma_*`$ and $`R_c`$ are ring endomorphisms of $`\mathbb C[[X]]`$, with $`\sigma_*(\lambda F)=\sigma(\lambda)\sigma_*F`$, $`\sigma_*R_c=R_{\sigma(c)}\sigma_*`$, and both preserve the constant coefficient up to applying $`\sigma`$. A series with constant coefficient $`1`$ is a unit, and its inverse has constant coefficient $`1`$;
- (g) if $`f,g`$ are entire and $`T(f)=T(g)`$, then $`f=g`$ on $`\mathbb C`$.

*Proof.* (a) The derivatives at $`0`$ depend only on the germ at $`0`$. (b) Derivatives are linear. Leibniz' rule $`(fg)^{(n)}(0)/n!=\sum_{i+j=n}\frac{f^{(i)}(0)}{i!}\frac{g^{(j)}(0)}{j!}`$ is the $`n`$-th coefficient of $`T(f)T(g)`$. Powers follow by induction from $`T(1)=1`$. (c) By induction on $`n`$ and the chain rule, $`\frac{d^n}{dz^n}f(cz)=c^nf^{(n)}(cz)`$. At $`0`$ this gives the coefficient $`c^n[X^n]T(f)`$ of $`R_cT(f)`$. (d) $`\frac{(f')^{(n)}(0)}{n!}=(n+1)\frac{f^{(n+1)}(0)}{(n+1)!}`$. (e) This is the case $`n=0`$. (f) The coefficients of a product are finite sums of products of coefficients, and $`\sigma`$ is additive and multiplicative. Also $`(R_c(FG))_n=\sum_{i+j=n}c^if_i\,c^jg_j`$. Further $`\sigma(c^nf_n)=\sigma(c)^n\sigma(f_n)`$. A series with constant coefficient $`1`$ is invertible by the usual recursive solution of $`FG=1`$. (g) By [Taylor expansion of entire functions](../library/whittaker_modern_analysis/assets/lib_entire_taylor_expansion.md), $`f(z)=\sum_nf^{(n)}(0)z^n/n!`$ for every $`z`$, and likewise for $`g`$. The coefficients agree.

**Claim 2 (basic facts).** Let $`X`$ be any CM lattice.

- (a) $`s_X(z)=0`$ if and only if $`z\in\Lambda_X`$. In particular $`s_X(0)=0`$ and $`s_X(t_X)\ne0`$.
- (b) $`\theta_X(z)=0`$ if and only if $`z+t_X\in\Lambda_X`$. Moreover $`\theta_X(t_X)=0`$ and $`\theta_X(0)=1`$.
- (c) If $`f\in\Theta_X(m)`$ and $`\ell\in\Lambda_X`$, then $`f(\ell)=\kappa f(0)`$ for some $`\kappa\ne0`$.
- (d) Every element of $`\Theta_X(0)`$ is a constant function.
- (e) Each $`M_X(x)`$ is entire and lies in $`\Theta_X(\deg x)`$. In particular $`\theta_X=M_X(1,0,0)\in\Theta_X(1)`$ and $`s_X^2=M_X(0,1,0)\in\Theta_X(2)`$ are entire.
- (f) $`\Omega_X`$ is open and contains $`0`$, and $`\xi_X,\eta_X`$ are holomorphic on $`\Omega_X`$.
- (g) For CM lattices $`Y,Y'`$, the series $`T^\sigma(\theta_Y)`$ has constant coefficient $`1`$. Hence $`T(\theta_{Y'})=Q_{Y,Y'}\,T^\sigma(\theta_Y)`$, and $`Q_{Y,Y'}`$ has constant coefficient $`1`$.

*Proof.* (a) $`s_X`$ is $`\exp(-\tfrac{s}{2}z^2)`$ times the Weierstrass sigma function. By [quasi-periodicity of sigma](../library/lang_elliptic_functions/assets/lib_sigma_quasi_periodicity.md), the zeros of the latter are exactly the lattice points, and the exponential never vanishes. Then use $`0\in\Lambda_X`$ and $`t_X\notin\Lambda_X`$.

(b) The equivalence is [the theta zero criterion](grh_theta_eq_zero_iff.md). Since $`2t_X\in\Lambda_X`$, we get $`\theta_X(t_X)=0`$. Since $`t_X\notin\Lambda_X`$, we get $`\theta_X(0)\neq0`$. By [definition](../definitions/grh_cm_lattice_theta.md), $`\theta_X=F/F(0)`$ with $`F(z)=\exp\bigl(-\tfrac{\pi}{A_X}(z\overline{t_X}+\tfrac12|t_X|^2)\bigr)s_X(z+t_X)`$ and the convention $`u/0=0`$. If $`F(0)=0`$, then $`\theta_X\equiv0`$, which is impossible. So $`F(0)\ne0`$ and $`\theta_X(0)=1`$.

(c) The transformation law at $`z=0`$, with $`H_X(\ell,0)=0`$, reads $`f(\ell)=\chi_X(\ell)^m\exp(\tfrac m2H_X(\ell,\ell))f(0)`$. Here $`\chi_X(\ell)=\pm\exp(2\pi iE(\ell,t_X))\ne0`$.

(d) For $`m=0`$ the law is $`f(z+\ell)=f(z)`$, and $`f`$ is entire. Since $`\Lambda_X`$ is spanned by two $`\mathbb R`$-independent periods, [an entire lattice-periodic function is constant](../library/whittaker_modern_analysis/assets/lib_lattice_periodic_entire_constant.md).

(e) This is [membership of monomial sections](grh_monomial_section_mem.md), with $`\theta^1(s^2)^0G^0=\theta`$ and $`\theta^0(s^2)^1G^0=s^2`$.

(f) $`\Lambda_X-t_X`$ is closed and discrete, and $`0\notin\Lambda_X-t_X`$ because $`t_X\notin\Lambda_X`$. By [item 1 of the Weierstrass parametrization](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md), $`\wp_X`$ is holomorphic off $`\Lambda_X`$.

(g) By (b) and Claim 1(e), the constant coefficient of $`T^\sigma(\theta_Y)`$ is $`\sigma(\theta_Y(0))=1`$. By Claim 1(f) it is a unit, so the inverse in $`Q_{Y,Y'}`$ is the true inverse. The constant coefficient of $`Q_{Y,Y'}`$ is $`\theta_{Y'}(0)\cdot1=1`$.

**Claim 3 (conjugate expansions of $`\xi,\eta`$).** Let $`X,X'`$ be CM lattices with $`a_1(X')=\sigma(a_1(X))`$. Then $`T(\xi_{X'})=T^\sigma(\xi_X)`$ and $`T(\eta_{X'})=T^\sigma(\eta_X)`$.

*Proof.* Fix $`Y\in\{X,X'\}`$ and drop the index $`Y`$. Write $`\alpha=a_1(Y)`$ and $`e=e_Y`$. On $`\Omega_Y`$ the definition of $`\eta`$ gives $`\xi'(z)=\wp'(z+t)=2\eta(z)+\alpha\xi(z)`$. By the [second-order equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_second_order_equation.md), valid since $`z+t\notin\Lambda`$, together with $`g_2=12e^2-4`$ and $`\alpha^2=12e`$,

```math
\wp''(z+t)=6(\xi(z)+e)^2-\tfrac{g_2}2=6\xi(z)^2+12e\,\xi(z)+2=6\xi(z)^2+\alpha^2\xi(z)+2 .
```

Hence

```math
\eta'=\tfrac12\bigl(\wp''(\cdot+t)-\alpha\xi'\bigr)=\tfrac12\bigl(6\xi^2+\alpha^2\xi+2-2\alpha\eta-\alpha^2\xi\bigr)=1+3\xi^2-\alpha\eta .
```

Also $`\xi(0)=0`$, and $`\eta(0)=\tfrac12\wp'(t)=0`$ by the [zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$, since $`t\notin\Lambda`$ and $`2t\in\Lambda`$. Write $`x_n`$ and $`y_n`$ for the coefficients of degree $`n`$ in $`T(\xi)`$ and $`T(\eta)`$, respectively. Claim 1(b),(d), applied on the neighbourhood $`\Omega_Y`$ of $`0`$, give $`x_0=y_0=0`$ and

```math
(n+1)x_{n+1}=2y_n+\alpha x_n,\qquad (n+1)y_{n+1}=\delta_{n0}+3\sum_{i+j=n}x_ix_j-\alpha y_n .
```

Let $`x_n,y_n`$ and $`x'_n,y'_n`$ be these coefficients for $`X`$ and $`X'`$. We show $`x'_n=\sigma(x_n)`$ and $`y'_n=\sigma(y_n)`$ by strong induction on $`n`$. The case $`n=0`$ is $`0=\sigma(0)`$. Assume the equalities for all indices $`\le n`$. Apply $`\sigma`$ to the recursion for $`X`$. The automorphism $`\sigma`$ fixes $`\mathbb Q`$ and maps $`a_1(X)`$ to $`a_1(X')`$, so $`(n+1)\sigma(x_{n+1})=2y'_n+a_1(X')x'_n=(n+1)x'_{n+1}`$, and likewise for $`y`$. Divide by $`n+1`$.

**Claim 4 (expansions of monomial sections).** Let $`X,X'`$ be CM lattices with $`a_1(X')=\sigma(a_1(X))`$, let $`x=(i,j,k)\in\mathbb N^3`$ and $`m=i+2j+3k`$. Then $`T(M_{X'}(x))=Q_{X,X'}^m\,T^\sigma(M_X(x))`$.

*Proof.* For $`Y\in\{X,X'\}`$ and $`z\in\Omega_Y`$, [the sigma–theta identities](grh_phi_theta_cube_spec.md) give $`s_Y(z)^2=\xi_Y(z)\theta_Y(z)^2`$ and $`G_Y(z)=\eta_Y(z)\theta_Y(z)^3`$. Hence

```math
M_Y(x)(z)=\theta_Y(z)^i\bigl(\xi_Y(z)\theta_Y(z)^2\bigr)^j\bigl(\eta_Y(z)\theta_Y(z)^3\bigr)^k=\theta_Y(z)^m\xi_Y(z)^j\eta_Y(z)^k .
```

By Claim 2(f) and Claim 1(a),(b), $`T(M_Y(x))=T(\theta_Y)^mT(\xi_Y)^jT(\eta_Y)^k`$. For $`Y=X'`$, Claim 2(g), Claim 3 and Claim 1(f) give

```math
T(M_{X'}(x))=Q_{X,X'}^m\,T^\sigma(\theta_X)^m\,T^\sigma(\xi_X)^j\,T^\sigma(\eta_X)^k=Q_{X,X'}^m\,\sigma_*\bigl(T(\theta_X)^mT(\xi_X)^jT(\eta_X)^k\bigr)=Q_{X,X'}^m\,T^\sigma(M_X(x)).
```

**Claim 5 (conjugate sections at the half period).** Let $`C`$ and $`C'`$ be CM lattices (for any parameters) with $`a_1(C')=\sigma(a_1(C))`$, and put $`Q=Q_{C,C'}`$, $`t=t_C`$, $`t'=t_{C'}`$. There is $`\mu\in\mathbb C`$, $`\mu\ne0`$, such that the following holds for every $`m\in\mathbb N`$ and every $`f\in\Theta_C(m)`$: there is $`g\in\Theta_{C'}(m)`$ with $`T(g)=Q^mT^\sigma(f)`$ and $`g(t')=\mu^m\sigma(f(t))`$.

*Proof.* By Claim 2(a),(b), $`\theta_C(t)=\theta_{C'}(t')=0`$, $`s_C(t)\ne0`$ and $`s_{C'}(t')\ne0`$. [The cubic relation](grh_phi_theta_cube_sq_add.md) for $`G`$ at these theta zeros gives $`G_C(t)^2=s_C(t)^6\ne0`$ and $`G_{C'}(t')^2=s_{C'}(t')^6\ne0`$. Since $`\sigma`$ is injective, we may put

```math
r=\frac{s_{C'}(t')}{\sigma(s_C(t))},\qquad q=\frac{G_{C'}(t')}{\sigma(G_C(t))}.
```

Both are nonzero, and $`q^2=r^6`$. Let $`\mu=q/r^2\ne0`$. Then $`\mu^2=r^2`$ and $`\mu^3=\mu r^2=q`$, so

```math
\theta_{C'}(t')=0=\mu\,\sigma(\theta_C(t)),\qquad s_{C'}(t')^2=\mu^2\sigma(s_C(t)^2),\qquad G_{C'}(t')=\mu^3\sigma(G_C(t)).
```

Consequently, for every $`x=(i,j,k)`$ of degree $`m`$,

```math
M_{C'}(x)(t')=(\mu\sigma(\theta_C(t)))^i(\mu^2\sigma(s_C(t)^2))^j(\mu^3\sigma(G_C(t)))^k=\mu^m\sigma(M_C(x)(t)),
```

with zeroth powers equal to $`1`$ on both sides. Now let $`f\in\Theta_C(m)`$. By [the spanning theorem](grh_sections_le_span_monomial_section.md), $`f=\sum_{r=1}^n\lambda_rM_C(x_r)`$ for some finite family with $`\lambda_r\in\mathbb C`$ and $`\deg x_r=m`$. Put $`g=\sum_r\sigma(\lambda_r)M_{C'}(x_r)`$. Then $`g\in\Theta_{C'}(m)`$ by Claim 2(e), since $`\Theta_{C'}(m)`$ is a complex subspace. Next, $`g(t')=\sum_r\sigma(\lambda_r)\mu^m\sigma(M_C(x_r)(t))=\mu^m\sigma(f(t))`$. All $`M_C(x_r)`$ and $`M_{C'}(x_r)`$ are entire, so by Claim 1(b),(f) and Claim 4,

```math
T(g)=\sum_r\sigma(\lambda_r)Q^mT^\sigma(M_C(x_r))=Q^m\sigma_*\Bigl(\sum_r\lambda_rT(M_C(x_r))\Bigr)=Q^mT^\sigma(f).
```

**Claim 6 (the key identity).** Put $`Q=Q_{C,C'}`$, $`P=Q_{D,D'}`$, $`L_1=R_bT^\sigma(\theta_D)`$, $`L_2=R_bT^\sigma(s_D^2)`$, $`U(z)=\theta_{D'}(bz)`$ and $`V(z)=s_{D'}(bz)^2`$. There exist $`\mu\ne0`$ and $`F\in\Theta_{C'}(N)`$, $`G\in\Theta_{C'}(2N)`$ with

```math
T(F)=Q^NL_1,\quad T(G)=Q^{2N}L_2,\quad F(0)=1,\quad G(0)=0,\quad G(t_{C'})=\mu^{2N}\sigma\bigl(s_D(at_C)^2\bigr),
```

and moreover $`T(U)=R_b(P)L_1`$, $`T(V)=R_b(P)^2L_2`$, and $`G(z)U(z)^2=V(z)F(z)^2`$ for every $`z\in\mathbb C`$.

*Proof.* The [isogeny](../definitions/grh_is_isogeny.md) hypothesis says $`a\Lambda_C\subseteq\Lambda_D`$ and $`a\overline aA_C=NA_D`$, and $`C,D`$ are CM lattices for the prime $`d\equiv7\pmod8`$. By [pullback of sections along an isogeny](grh_comp_mul_mem_sections.md), applied to $`\theta_D\in\Theta_D(1)`$ and $`s_D^2\in\Theta_D(2)`$ (Claim 2(e)), we get $`f_1(z)=\theta_D(az)\in\Theta_C(N)`$ and $`f_2(z)=s_D(az)^2\in\Theta_C(2N)`$. Claim 5, for $`C,C'`$ with $`a_1(C')=\sigma(a_1(C))`$, gives $`\mu\ne0`$ and $`F\in\Theta_{C'}(N)`$, $`G\in\Theta_{C'}(2N)`$ with $`T(F)=Q^NT^\sigma(f_1)`$, $`T(G)=Q^{2N}T^\sigma(f_2)`$ and $`G(t_{C'})=\mu^{2N}\sigma(f_2(t_C))=\mu^{2N}\sigma(s_D(at_C)^2)`$. By Claim 1(c),(f), $`T^\sigma(f_1)=\sigma_*R_aT(\theta_D)=R_bT^\sigma(\theta_D)=L_1`$, and likewise $`T^\sigma(f_2)=L_2`$. Now compare constant coefficients using Claim 1(e),(f). The constant coefficient of $`Q`$ is $`1`$ (Claim 2(g)), that of $`L_1`$ is $`\sigma(\theta_D(0))=1`$, and that of $`L_2`$ is $`\sigma(s_D(0)^2)=0`$ (Claim 2(a),(b)). So $`F(0)=1`$ and $`G(0)=0`$.

Claim 4 for $`D,D'`$ with $`a_1(D')=\sigma(a_1(D))`$, at $`x=(1,0,0)`$ and $`x=(0,1,0)`$, gives $`T(\theta_{D'})=P\,T^\sigma(\theta_D)`$ and $`T(s_{D'}^2)=P^2\,T^\sigma(s_D^2)`$. By Claim 1(c),(f), $`T(U)=R_bT(\theta_{D'})=R_b(P)L_1`$ and $`T(V)=R_b(P)^2L_2`$. The functions $`F,G`$ are entire because they are sections, and $`U,V`$ are entire by Claim 2(e). By Claim 1(b), $`T(GU^2)=Q^{2N}L_2R_b(P)^2L_1^2=T(VF^2)`$, and Claim 1(g) gives $`GU^2=VF^2`$.

**Part 1.** Let $`\ell\in\Lambda_{C'}`$. By Claim 2(c), $`G(\ell)`$ is a multiple of $`G(0)=0`$, so $`G(\ell)=0`$, while $`F(\ell)`$ is a nonzero multiple of $`F(0)=1`$, so $`F(\ell)\ne0`$. Claim 6 gives $`V(\ell)F(\ell)^2=G(\ell)U(\ell)^2=0`$, so $`V(\ell)=s_{D'}(b\ell)^2=0`$. By Claim 2(a), $`b\ell\in\Lambda_{D'}`$, that is, $`\sigma(a)\,\ell\in\Lambda_{D'}`$.

**Part 2.** Suppose $`bt_{C'}\in\Lambda_{D'}`$. Then $`V(t_{C'})=0`$ by Claim 2(a). Also $`U(t_{C'})\ne0`$. Indeed, otherwise Claim 2(b) gives $`bt_{C'}+t_{D'}\in\Lambda_{D'}`$, and subtracting $`bt_{C'}\in\Lambda_{D'}`$ gives $`t_{D'}\in\Lambda_{D'}`$, which is impossible. Claim 6 gives $`G(t_{C'})U(t_{C'})^2=V(t_{C'})F(t_{C'})^2=0`$, so $`\mu^{2N}\sigma(s_D(at_C)^2)=G(t_{C'})=0`$. Since $`\mu\ne0`$ and $`\sigma`$ is injective, $`s_D(at_C)=0`$, and $`at_C\in\Lambda_D`$ by Claim 2(a).

**Part 3.** Assume $`d'`$ is a prime with $`d'\equiv7\pmod8`$, $`a\ne0`$, and multiplication by $`b`$ is an isogeny of degree $`N`$ from the period pair of $`C'`$ to that of $`D'`$. Then $`b\ne0`$ because $`\sigma`$ is injective.

1. $`U\in\Theta_{C'}(N)`$. This is [pullback along an isogeny](grh_comp_mul_mem_sections.md) for the CM lattices $`C',D'`$ for $`d'`$, applied to $`\theta_{D'}`$, which lies in $`\Theta_{D'}(1)`$ by [membership of theta](grh_theta_mem.md).
2. $`F`$ vanishes on the zeros of $`U`$. If $`U(z)=0`$, then $`bz+t_{D'}\in\Lambda_{D'}`$ by Claim 2(b). Hence $`bz\notin\Lambda_{D'}`$, since otherwise $`t_{D'}\in\Lambda_{D'}`$. So $`V(z)\ne0`$ by Claim 2(a). Claim 6 gives $`V(z)F(z)^2=G(z)U(z)^2=0`$, hence $`F(z)=0`$.
3. For the degree-one [twisted translation](../definitions/grh_twisted_translate.md) of $`D'`$ by $`0`$, we have $`(\mathrm{sh}^{(1)}_0\theta_{D'})(w)=\exp\bigl(-\tfrac{\pi}{A_{D'}}(w\cdot\overline0+0)\bigr)\theta_{D'}(w)=\theta_{D'}(w)`$. Hence $`U(z)=(\mathrm{sh}^{(1)}_0\theta_{D'})(bz)`$.
4. Apply [section division](grh_section_division.md) with the CM lattice $`C'`$, the CM lattice $`D'`$, $`y=0`$, $`m=N`$, $`k=0`$, $`S=\mathbb C\cdot1`$ the constant functions, dividend $`F`$, divisor $`U`$, and scalar $`b`$. Its hypotheses hold: $`\Theta_{C'}(0)\subseteq S`$ by Claim 2(d), $`U\in\Theta_{C'}(N)`$ by step 1, $`F\in\Theta_{C'}(N+0)`$ by Claim 6, $`b\ne0`$, and steps 3 and 2 give the remaining two. So there is a constant $`c_0`$ with $`c_0U(z)=F(z)`$ for all $`z`$. At $`z=0`$ we have $`U(0)=\theta_{D'}(0)=1`$ (Claim 2(b)) and $`F(0)=1`$, so $`c_0=1`$ and $`F=U`$.
5. Hence $`Q^NL_1=T(F)=T(U)=R_b(P)L_1`$. The series $`L_1`$ has constant coefficient $`1`$, so it is a unit (Claim 1(f)). Cancelling it gives $`R_b(Q_{D,D'})=Q_{C,C'}^N`$, that is, $`Q_{D,D'}(\sigma(a)X)=Q_{C,C'}(X)^N`$.

The hypothesis that $`\sigma`$ fixes $`K`$ is not used.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/MainTheorem/ConjugateCurve.lean#L19-L36)

```lean
lemma conj_isogeny_mem_lattice {C' D' : CMLattice d'} {N} (h : C'.a₁ = σ C.a₁) (k : D'.a₁ = σ D.a₁)
  (ha : C.IsIsogeny D.1 a N) : (∀ l ∈ C'.Λ, σ a * l ∈ D'.Λ) ∧ (σ a * C'.t ∈ D'.Λ → a * C.t ∈ D.Λ) ∧
    ∀ [PrimeSevenModEight d'], a ≠ 0 → C'.IsIsogeny D'.1 (σ a) N →
  rescale (σ a) (thetaQuotient D σ D') = thetaQuotient C σ C' ^ N := by
```
