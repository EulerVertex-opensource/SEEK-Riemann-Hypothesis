---
type: lemma
title: "Galois conjugation of torsion translates of CM theta functions, one finite set at a time"
status: draft
source:
  kind: note
depends_on: [grh_conj_isogeny_mem_lattice, grh_exists_is_isogeny_of_mul_mem_lattice, grh_comp_mul_mem_sections, grh_monomial_section_mem, grh_sections_le_span_monomial_section, grh_section_division, grh_theta_eq_zero_iff, grh_theta_mem, grh_multiplier_eq_neg_sigma_sign, grh_phi_theta_cube_spec, grh_phi_theta_cube_sq_add, grh_weierstrass_equation, lib_weierstrass_parametrization, lib_weierstrass_differential_equation, lib_weierstrass_second_order_equation, lib_weierstrass_wp_prime_zeros, lib_sigma_quasi_periodicity, lib_entire_taylor_expansion, lib_lattice_periodic_entire_constant]
uses_definitions: [grh_cm_lattice, grh_twisted_translate, grh_cm_lattice_theta, grh_cm_lattice_sections, grh_multiplier, grh_sigma_sign, grh_is_isogeny, grh_monomial_section, grh_monomial_deg, grh_phi_theta_cube, grh_translated_wp, grh_translated_wp_deriv, lib_normalized_sigma_function, grh_quad_field_2]
tags: [lean, filled-from-lean, cm-theta]
formal:
  system: lean4
  decl: "CMLattice.exists_taylorVia_twistedTranslate_theta"
  module: "Lib.CM.MainTheorem.ConjugateCurve"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/MainTheorem/ConjugateCurve.lean"
  lines: "77-109"
---

## Statement

Let $`d`$ be a prime with $`d\equiv7\pmod 8`$, let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ with ring of integers $`\mathcal O_K`$, and let $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$ be a field automorphism of $`\mathbb C`$ fixing $`K`$ pointwise. Let $`C`$ and $`D`$ be [CM lattices](../definitions/grh_cm_lattice.md) for $`d`$, with period lattices $`\Lambda_C,\Lambda_D`$ and parameters $`a_1(C),a_1(D)`$, such that

```math
a_1(D)=\sigma\bigl(a_1(C)\bigr).
```

Let $`\Omega\in\mathbb C`$ be such that, for every $`z\in\mathbb C`$, $`z\in\Lambda_C`$ if and only if $`z=\Omega a`$ for some $`a\in\mathcal O_K`$ (viewed in $`\mathbb C`$). Then for every finite subset $`S\subseteq K`$ there is $`v\in\Lambda_D`$ such that for every $`x\in S`$

```math
\sigma_*\mathrm{Tay}_0\bigl(\mathrm{sh}^{(1)}_{x\Omega}\theta_C\bigr)=\mathrm{Tay}_0\bigl(\mathrm{sh}^{(1)}_{xv}\theta_D\bigr).
```

Here $`\mathrm{sh}^{(1)}`$ is the [twisted translate](../definitions/grh_twisted_translate.md) of degree $`1`$ formed with the lattice of $`C`$ on the left and of $`D`$ on the right, $`\theta_C,\theta_D`$ are the [normalized CM theta functions](../definitions/grh_cm_lattice_theta.md), $`\mathrm{Tay}_0f=\sum_{m\ge0}\frac{f^{(m)}(0)}{m!}X^m\in\mathbb C[[X]]`$ is the Taylor series at $`0`$, and $`\sigma_*`$ applies $`\sigma`$ to every coefficient.

## Proof

**Notation.** For a CM lattice $`X`$ write $`\Lambda_X`$, $`t_X`$, $`a_1(X)`$ for its lattice, point of order two and parameter. Write $`A_X>0`$ for the area of its period pair; it is positive because the two periods are $`\mathbb R`$-independent. Put $`H_X(u,w)=(\pi/A_X)\overline u\,w`$ and $`E_X(u,w)=\mathrm{Im}(H_X(u,w)-H_X(w,u))/(2\pi)=\mathrm{Im}(\overline u w)/A_X`$. Write $`\varepsilon_X`$ for the [sigma sign](../definitions/grh_sigma_sign.md) ($`\varepsilon_X(w)=1`$ if $`w/2\in\Lambda_X`$, else $`-1`$), $`\chi_X`$ for the [multiplier](../definitions/grh_multiplier.md), $`\chi_X(\ell)=\varepsilon_X(\ell)\exp(2\pi iE_X(\ell,t_X))`$, and $`\Theta_X(m)`$ for the space of degree-$`m`$ [sections](../definitions/grh_cm_lattice_sections.md). Write $`\mathrm{sh}^X_y=\mathrm{sh}^{(1)}_y`$ for the degree-one [twisted translation](../definitions/grh_twisted_translate.md) of $`X`$, $`(\mathrm{sh}^X_yf)(z)=\exp(-H_X(y,z)-\tfrac12H_X(y,y))f(z+y)`$. Write $`s_X`$ for the [normalized sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) of its period pair (to avoid a clash with the automorphism $`\sigma`$). Write $`\wp_X`$, $`g_2(X)`$, $`g_3(X)`$ for the Weierstrass function and invariants, and $`e_X=\wp_X(t_X)`$. Let $`\xi_X(z)=\wp_X(z+t_X)-e_X`$ be the [translated Weierstrass function](../definitions/grh_translated_wp.md) and $`\eta_X(z)=\tfrac12(\wp_X'(z+t_X)-a_1(X)\xi_X(z))`$ the [translated derivative](../definitions/grh_translated_wp_deriv.md). Let $`G_X`$ be the [sigma–theta expression](../definitions/grh_phi_theta_cube.md), and $`M_X(i,j,k)=\theta_X^i(s_X^2)^jG_X^k`$ the [monomial section](../definitions/grh_monomial_section.md) of [degree](../definitions/grh_monomial_deg.md) $`i+2j+3k`$. Put $`\Omega_X=\{z\in\mathbb C:z+t_X\notin\Lambda_X\}`$. The CM-lattice axioms used are $`g_2(X)=12e_X^2-4`$, $`2t_X\in\Lambda_X`$, $`t_X\notin\Lambda_X`$, $`a_1(X)^2=12e_X`$ and, for $`d\ne0`$, $`a\Lambda_X\subseteq\Lambda_X`$ for $`a\in\mathcal O_K`$.

For a function $`f`$ holomorphic near $`0`$, $`T(f)=\mathrm{Tay}_0f`$. For a series $`F`$ and $`c\in\mathbb C`$, $`R_cF=F(cX)`$. For a field automorphism $`\rho`$ of $`\mathbb C`$, $`\rho_*`$ applies $`\rho`$ to every coefficient. For CM lattices $`X,X'`$ and an automorphism $`\rho`$, put $`Q^\rho_{X,X'}=T(\theta_{X'})\cdot(\rho_*T(\theta_X))^{-1}`$, where the inverse is taken in the formal power series ring over $`\mathbb C`$ (it exists by Claim 2(g)). This is the series $`Q_{X,X'}`$ of [the conjugation of isogenies](grh_conj_isogeny_mem_lattice.md) formed with $`\rho`$.

**Claim 1 (Taylor calculus).** Let $`f,g`$ be holomorphic on an open neighbourhood of $`0`$ and $`\rho`$ a field automorphism of $`\mathbb C`$. Then $`[X^j]T(f)=f^{(j)}(0)/j!`$ and:

- (a) $`T(f)`$ depends only on the restriction of $`f`$ to a neighbourhood of $`0`$;
- (b) $`T(\lambda f+\lambda'g)=\lambda T(f)+\lambda'T(g)`$, $`T(fg)=T(f)T(g)`$, $`T(f^j)=T(f)^j`$, $`T(1)=1`$;
- (c) $`T(z\mapsto f(cz))=R_cT(f)`$ for $`c\in\mathbb C`$;
- (d) $`[X^j]T(f')=(j+1)[X^{j+1}]T(f)`$;
- (e) the constant coefficient of $`T(f)`$ is $`f(0)`$;
- (f) $`\rho_*`$ and $`R_c`$ are ring endomorphisms of $`\mathbb C[[X]]`$, $`\rho_*(\lambda F)=\rho(\lambda)\rho_*F`$, $`\rho_*R_c=R_{\rho(c)}\rho_*`$, and the constant coefficient of $`\rho_*F`$ is $`\rho`$ of that of $`F`$. A series with constant coefficient $`1`$ is a unit;
- (g) if $`f,g`$ are entire and $`T(f)=T(g)`$, then $`f=g`$ on $`\mathbb C`$.

*Proof.* (a) Derivatives at $`0`$ depend only on the germ at $`0`$. (b) Derivatives are linear, and Leibniz' rule $`(fg)^{(j)}(0)/j!=\sum_{i+k=j}\frac{f^{(i)}(0)}{i!}\frac{g^{(k)}(0)}{k!}`$ is the $`j`$-th coefficient of $`T(f)T(g)`$; powers follow by induction from $`T(1)=1`$. (c) By induction on $`j`$ and the chain rule, $`\frac{d^j}{dz^j}f(cz)=c^jf^{(j)}(cz)`$; at $`0`$ this is the coefficient $`c^j[X^j]T(f)`$ of $`R_cT(f)`$. (d) $`\frac{(f')^{(j)}(0)}{j!}=(j+1)\frac{f^{(j+1)}(0)}{(j+1)!}`$. (e) The case $`j=0`$. (f) The coefficients of a product are finite sums of products of coefficients, $`\rho`$ is additive and multiplicative, $`(R_c(FG))_j=\sum_{i+k=j}c^iF_ic^kG_k`$, and $`\rho(c^jF_j)=\rho(c)^j\rho(F_j)`$. A series with constant coefficient $`1`$ is inverted by solving $`FG=1`$ recursively. (g) By [Taylor expansion of entire functions](../library/whittaker_modern_analysis/assets/lib_entire_taylor_expansion.md), $`f(z)=\sum_jf^{(j)}(0)z^j/j!`$ for every $`z`$, and likewise for $`g`$; the coefficients agree.

**Claim 2 (basic facts).** Let $`X`$ be a CM lattice and $`\rho`$ an automorphism of $`\mathbb C`$.

- (a) $`s_X(z)=0`$ if and only if $`z\in\Lambda_X`$. In particular $`s_X(0)=0`$ and $`s_X(t_X)\ne0`$.
- (b) $`\theta_X(z)=0`$ if and only if $`z+t_X\in\Lambda_X`$. Moreover $`\theta_X(t_X)=0`$ and $`\theta_X(0)=1`$.
- (c) Every element of $`\Theta_X(0)`$ is a constant function.
- (d) Each $`M_X(x)`$ is entire and lies in $`\Theta_X(\deg x)`$; in particular $`\theta_X\in\Theta_X(1)`$ and $`s_X^2\in\Theta_X(2)`$ are entire. Every element of $`\Theta_X(m)`$ is entire.
- (e) $`\Omega_X`$ is open and contains $`0`$, and $`\xi_X,\eta_X`$ are holomorphic on $`\Omega_X`$.
- (f) $`\theta_X`$ is not the zero function, so in the definition $`\theta_X=F/F(0)`$ we have $`F(0)\ne0`$, where $`F(z)=\exp(-H_X(t_X,z)-\tfrac12H_X(t_X,t_X))s_X(z+t_X)`$.
- (g) For CM lattices $`Y,Y'`$, the series $`\rho_*T(\theta_Y)`$ has constant coefficient $`1`$. Hence $`T(\theta_{Y'})=Q^\rho_{Y,Y'}\,\rho_*T(\theta_Y)`$, and $`Q^\rho_{Y,Y'}`$ has constant coefficient $`1`$.

*Proof.* (a) By the [definition of the normalized sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md), $`s_X`$ is a nowhere-vanishing exponential times the Weierstrass sigma function, whose zeros are exactly the lattice points by [quasi-periodicity of sigma](../library/lang_elliptic_functions/assets/lib_sigma_quasi_periodicity.md). Use $`0\in\Lambda_X`$, $`t_X\notin\Lambda_X`$. (b) The equivalence is [the theta zero criterion](grh_theta_eq_zero_iff.md). Since $`2t_X\in\Lambda_X`$, $`\theta_X(t_X)=0`$; since $`t_X\notin\Lambda_X`$, $`\theta_X(0)\ne0`$. If $`F(0)=0`$ the definition would give $`\theta_X\equiv0`$, so $`F(0)\ne0`$ and $`\theta_X(0)=F(0)/F(0)=1`$; this also proves (f). (c) For $`m=0`$ the transformation law is $`f(z+\ell)=f(z)`$ with $`f`$ entire, and $`\Lambda_X`$ is spanned by two $`\mathbb R`$-independent periods, so $`f`$ is constant by [the theorem on lattice-periodic entire functions](../library/whittaker_modern_analysis/assets/lib_lattice_periodic_entire_constant.md). (d) This is [membership of monomial sections](grh_monomial_section_mem.md), with $`M_X(1,0,0)=\theta_X`$, $`M_X(0,1,0)=s_X^2`$; sections are entire by definition. (e) $`\Lambda_X-t_X`$ is closed and discrete and does not contain $`0`$. By [item 1 of the Weierstrass parametrization](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md), $`\wp_X`$ is holomorphic off $`\Lambda_X`$, hence so are $`\wp_X'`$ and $`\xi_X,\eta_X`$ on $`\Omega_X`$. (g) By (b) and Claim 1(e),(f), the constant coefficient of $`\rho_*T(\theta_Y)`$ is $`\rho(1)=1`$; it is a unit, and the constant coefficient of $`Q^\rho_{Y,Y'}`$ is $`\theta_{Y'}(0)\cdot1=1`$.

**Claim 3 (conjugate expansions of $`\xi,\eta`$).** Let $`X,X'`$ be CM lattices and $`\rho`$ an automorphism of $`\mathbb C`$ with $`a_1(X')=\rho(a_1(X))`$. Then $`T(\xi_{X'})=\rho_*T(\xi_X)`$ and $`T(\eta_{X'})=\rho_*T(\eta_X)`$.

*Proof.* Fix $`Y\in\{X,X'\}`$, write $`\alpha=a_1(Y)`$, $`e=e_Y`$, $`t=t_Y`$, and drop the index. On $`\Omega_Y`$, $`\xi'(z)=\wp'(z+t)=2\eta(z)+\alpha\xi(z)`$. By the [second-order equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_second_order_equation.md), valid since $`z+t\notin\Lambda`$, and $`g_2=12e^2-4`$, $`\alpha^2=12e`$,

```math
\wp''(z+t)=6(\xi(z)+e)^2-\tfrac{g_2}{2}=6\xi(z)^2+\alpha^2\xi(z)+2,
```

so

```math
\eta'=\tfrac12\bigl(\wp''(\cdot+t)-\alpha\xi'\bigr)=\tfrac12\bigl(6\xi^2+\alpha^2\xi+2-2\alpha\eta-\alpha^2\xi\bigr)=1+3\xi^2-\alpha\eta .
```

Also $`\xi(0)=0`$, and $`\eta(0)=\tfrac12\wp'(t)=0`$ by the [zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$, since $`t\notin\Lambda`$, $`2t\in\Lambda`$. With $`x_j`$ and $`y_j`$ denoting the degree-$`j`$ coefficients of $`T(\xi)`$ and $`T(\eta)`$, respectively, Claim 1(b),(d) on the neighbourhood $`\Omega_Y`$ of $`0`$ (Claim 2(e)) give $`x_0=y_0=0`$ and

```math
(j+1)x_{j+1}=2y_j+\alpha x_j,\qquad (j+1)y_{j+1}=\delta_{j0}+3\sum_{i+k=j}x_ix_k-\alpha y_j .
```

Let $`x_j,y_j`$ and $`x'_j,y'_j`$ be these coefficients for $`X`$ and $`X'`$. By strong induction on $`j`$, $`x'_j=\rho(x_j)`$ and $`y'_j=\rho(y_j)`$: the case $`j=0`$ is $`0=\rho(0)`$, and applying $`\rho`$ (which fixes $`\mathbb Q`$ and maps $`a_1(X)`$ to $`a_1(X')`$) to the recursion for $`X`$ gives the recursion for $`X'`$ at the conjugated values; divide by $`j+1`$.

**Claim 4 (expansions of monomial sections).** In the situation of Claim 3, let $`x=(i,j,k)`$ and $`m=i+2j+3k`$. Then $`T(M_{X'}(x))=(Q^\rho_{X,X'})^m\,\rho_*T(M_X(x))`$.

*Proof.* For $`Y\in\{X,X'\}`$ and $`z\in\Omega_Y`$, [the sigma–theta identities](grh_phi_theta_cube_spec.md) give $`s_Y(z)^2=\xi_Y(z)\theta_Y(z)^2`$ and $`G_Y(z)=\eta_Y(z)\theta_Y(z)^3`$, so $`M_Y(x)(z)=\theta_Y(z)^m\xi_Y(z)^j\eta_Y(z)^k`$ on $`\Omega_Y`$. By Claim 2(e) and Claim 1(a),(b), $`T(M_Y(x))=T(\theta_Y)^mT(\xi_Y)^jT(\eta_Y)^k`$. For $`Y=X'`$, Claim 2(g), Claim 3 and Claim 1(f) give

```math
T(M_{X'}(x))=(Q^\rho_{X,X'})^m\,\rho_*\bigl(T(\theta_X)^mT(\xi_X)^jT(\eta_X)^k\bigr)=(Q^\rho_{X,X'})^m\,\rho_*T(M_X(x)).
```

**Claim 5 (conjugate sections at any point).** Let $`X,X'`$ be CM lattices and $`\rho`$ an automorphism of $`\mathbb C`$ with $`a_1(X')=\rho(a_1(X))`$; put $`Q=Q^\rho_{X,X'}`$, $`t=t_X`$, $`t'=t_{X'}`$. For every $`z\in\mathbb C`$ there are $`y\in\mathbb C`$ and $`\mu\in\mathbb C`$, $`\mu\ne0`$, such that for every $`m\in\mathbb N`$ and every $`f\in\Theta_X(m)`$ there is $`g\in\Theta_{X'}(m)`$ with

```math
T(g)=Q^m\rho_*T(f),\qquad g(z)=\mu^m\rho(f(y)).
```

*Proof.* We first find $`y`$ and $`\mu\ne0`$ with

```math
\theta_{X'}(z)=\mu\,\rho(\theta_X(y)),\qquad s_{X'}(z)^2=\mu^2\rho(s_X(y)^2),\qquad G_{X'}(z)=\mu^3\rho(G_X(y)). \qquad\text{(5.1)}
```

*Case 1: $`z+t'\in\Lambda_{X'}`$.* Take $`y=t`$. By Claim 2(b), $`\theta_{X'}(z)=0=\theta_X(t)`$. Also $`z\notin\Lambda_{X'}`$ (otherwise $`t'=(z+t')-z\in\Lambda_{X'}`$), so $`s_{X'}(z)\ne0`$, and $`s_X(t)\ne0`$, by Claim 2(a). [The cubic relation](grh_phi_theta_cube_sq_add.md) for $`G`$ at these theta zeros gives $`G_{X'}(z)^2=s_{X'}(z)^6\ne0`$ and $`G_X(t)^2=s_X(t)^6\ne0`$. As $`\rho`$ is injective we may put $`r=s_{X'}(z)/\rho(s_X(t))`$ and $`q=G_{X'}(z)/\rho(G_X(t))`$; both are nonzero and $`q^2=r^6`$. Let $`\mu=q/r^2\ne0`$. Then $`\mu^2=q^2/r^4=r^2`$ and $`\mu^3=q\cdot q^2/r^6=q`$, which is (5.1).

*Case 2: $`z+t'\notin\Lambda_{X'}`$.* Put $`X_0=\rho^{-1}(\xi_{X'}(z))`$ and $`Y_0=\rho^{-1}(\eta_{X'}(z))`$. [The Weierstrass equation](grh_weierstrass_equation.md) for $`(\xi,\eta)`$ at $`z`$ gives $`\eta_{X'}(z)^2+a_1(X')\xi_{X'}(z)\eta_{X'}(z)=\xi_{X'}(z)^3+\xi_{X'}(z)`$. Applying $`\rho^{-1}`$, and writing $`\alpha=a_1(X)=\rho^{-1}(a_1(X'))`$, $`e=e_X`$:

```math
Y_0^2+\alpha X_0Y_0=X_0^3+X_0 .
```

Let $`x_1=X_0+e`$ and $`y_1=2Y_0+\alpha X_0`$. Then, using $`\alpha^2=12e`$,

```math
y_1^2=4Y_0^2+4\alpha X_0Y_0+\alpha^2X_0^2=4X_0^3+12eX_0^2+4X_0 .
```

On the other hand, using $`g_2(X)=12e^2-4`$,

```math
4x_1^3-g_2(X)x_1-g_3(X)=4X_0^3+12eX_0^2+4X_0+\bigl(4e^3-g_2(X)e-g_3(X)\bigr).
```

The last bracket is $`\wp_X'(t)^2=0`$, by the [differential equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_differential_equation.md) at $`t\notin\Lambda_X`$ and the [zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$ ($`2t\in\Lambda_X`$). So $`y_1^2=4x_1^3-g_2(X)x_1-g_3(X)`$, and [item 2 of the Weierstrass parametrization](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md) gives $`w\notin\Lambda_X`$ with $`\wp_X(w)=x_1`$, $`\wp_X'(w)=y_1`$. Put $`y=w-t`$. Then $`y+t=w\notin\Lambda_X`$, and

```math
\xi_X(y)=x_1-e=X_0=\rho^{-1}(\xi_{X'}(z)),\qquad \eta_X(y)=\tfrac12(y_1-\alpha X_0)=Y_0=\rho^{-1}(\eta_{X'}(z)).
```

By Claim 2(b), $`\theta_X(y)\ne0`$ and $`\theta_{X'}(z)\ne0`$; put $`\mu=\theta_{X'}(z)/\rho(\theta_X(y))\ne0`$. By [the sigma–theta identities](grh_phi_theta_cube_spec.md) at $`z\in\Omega_{X'}`$ and $`y\in\Omega_X`$,

```math
s_{X'}(z)^2=\xi_{X'}(z)\theta_{X'}(z)^2=\rho(\xi_X(y))\mu^2\rho(\theta_X(y))^2=\mu^2\rho(s_X(y)^2),
```

```math
G_{X'}(z)=\eta_{X'}(z)\theta_{X'}(z)^3=\rho(\eta_X(y))\mu^3\rho(\theta_X(y))^3=\mu^3\rho(G_X(y)),
```

which is (5.1).

*Sections.* By (5.1), for every $`x=(i,j,k)`$ of degree $`m`$,

```math
M_{X'}(x)(z)=(\mu\rho(\theta_X(y)))^i(\mu^2\rho(s_X(y)^2))^j(\mu^3\rho(G_X(y)))^k=\mu^m\rho(M_X(x)(y)),
```

with zeroth powers equal to $`1`$ on both sides. Let $`f\in\Theta_X(m)`$. By [the spanning theorem](grh_sections_le_span_monomial_section.md), $`f=\sum_{r}\lambda_rM_X(x_r)`$, a finite sum with $`\lambda_r\in\mathbb C`$ and $`\deg x_r=m`$. Put $`g=\sum_r\rho(\lambda_r)M_{X'}(x_r)`$; then $`g\in\Theta_{X'}(m)`$ by Claim 2(d). Next $`g(z)=\sum_r\rho(\lambda_r)\mu^m\rho(M_X(x_r)(y))=\mu^m\rho(f(y))`$, and by Claim 1(b),(f) and Claim 4,

```math
T(g)=\sum_r\rho(\lambda_r)Q^m\rho_*T(M_X(x_r))=Q^m\rho_*\Bigl(\sum_r\lambda_rT(M_X(x_r))\Bigr)=Q^m\rho_*T(f).
```

**Claim 6 (the theta quotient is one).** Let $`\tau`$ be an automorphism of $`\mathbb C`$ fixing $`K`$, and $`X,X'`$ CM lattices for $`d`$ with $`a_1(X')=\tau(a_1(X))`$. Then $`Q^\tau_{X,X'}=1`$.

*Proof.* Write $`Q=Q^\tau_{X,X'}`$. Let $`a\in\mathcal O_K`$, $`a\ne0`$. By the CM axiom $`a\Lambda_X\subseteq\Lambda_X`$, and [the existence of the isogeny degree](grh_exists_is_isogeny_of_mul_mem_lattice.md) gives $`N\in\mathbb N`$ with $`a\overline aA_X=NA_X`$, so $`N=a\overline a`$ (as $`A_X>0`$), and multiplication by $`a`$ is an [isogeny](../definitions/grh_is_isogeny.md) $`X\to X`$ of degree $`N`$. Since $`\tau(a)=a`$, $`a\Lambda_{X'}\subseteq\Lambda_{X'}`$ and $`a\overline aA_{X'}=NA_{X'}`$, multiplication by $`\tau(a)`$ is an isogeny $`X'\to X'`$ of degree $`N`$. Part 3 of [the conjugation of isogenies](grh_conj_isogeny_mem_lattice.md), with its $`(C,D,C',D',\sigma)`$ equal to $`(X,X,X',X',\tau)`$ and $`d'=d`$, gives

```math
R_a(Q)=Q^{N}.
```

Suppose $`Q\ne1`$. In this paragraph, write $`Z`$ for the indeterminate. By Claim 2(g), $`Q-1=Z^kW`$ with $`k\ge1`$ and $`W\in\mathbb C[[Z]]`$ of constant coefficient $`w_0\ne0`$. The coefficient of $`Z^k`$ in $`R_a(Q)-1=R_a(Q-1)=a^kZ^kR_a(W)`$ is $`a^kw_0`$. Also $`Q^N-1=(Q-1)\sum_{i< N}Q^i`$, and $`\sum_{i< N}Q^i`$ has constant coefficient $`N`$, so the coefficient of $`Z^k`$ in $`Q^N-1`$ is $`Nw_0`$. Hence $`a^k=N=a\overline a`$. For $`a=2`$ this reads $`2^k=4`$, so $`k=2`$. Now $`\omega=(1+i\sqrt d)/2`$ lies in $`\mathcal O_K`$, being a root of $`Z^2-Z+(1+d)/4\in\mathbb Z[Z]`$ (as $`d\equiv3\pmod4`$). For $`a=\omega`$ we get $`\omega^2=\omega\overline\omega`$, so $`\omega=\overline\omega`$, i.e. $`\sqrt d=0`$, contradicting that $`d`$ is prime. So $`Q=1`$.

**Claim 7 (pullback of twisted translates).** Let $`X`$ be a CM lattice, $`n\ge1`$ an integer and $`y\in\mathbb C`$ with $`ny\in\Lambda_X`$. Then $`h(z)=(\mathrm{sh}^X_y\theta_X)(nz)`$ lies in $`\Theta_X(n^2)`$.

*Proof.* Drop the index $`X`$. $`h`$ is entire since $`\theta`$ is (Claim 2(d)). First, $`E(\Lambda,\Lambda)\subseteq\mathbb Z`$: if $`\omega_1,\omega_2`$ are the periods of $`X`$ and $`\ell=k_1\omega_1+k_2\omega_2`$, $`\ell'=k_3\omega_1+k_4\omega_2`$ with $`k_i\in\mathbb Z`$, then $`\mathrm{Im}(\overline\ell\ell')=(k_1k_4-k_2k_3)\mathrm{Im}(\overline{\omega_1}\omega_2)`$, so $`E(\ell,\ell')=\pm(k_1k_4-k_2k_3)`$. Also $`H(u,w)-H(w,u)=2i\mathrm{Im}H(u,w)=2\pi iE(u,w)`$. Let $`\ell\in\Lambda`$, $`z\in\mathbb C`$, and $`w=nz+y`$. Since $`n\ell\in\Lambda`$, [membership of theta](grh_theta_mem.md) gives $`\theta(w+n\ell)=\chi(n\ell)\exp(H(n\ell,w)+\tfrac12H(n\ell,n\ell))\theta(w)`$, with $`H(n\ell,w)=n^2H(\ell,z)+nH(\ell,y)`$. Hence

```math
h(z+\ell)=e^{-nH(y,z)-nH(y,\ell)-\frac12H(y,y)}\theta(w+n\ell)=h(z)\,\chi(n\ell)\,e^{n^2H(\ell,z)+\frac{n^2}2H(\ell,\ell)}\,e^{n(H(\ell,y)-H(y,\ell))}.
```

The last factor is $`\exp(2\pi iE(\ell,ny))`$. It remains to show $`\chi(n\ell)\exp(2\pi iE(\ell,ny))=\chi(\ell)^{n^2}`$. For the signs: if $`n`$ is even, $`n\ell/2\in\Lambda`$, so $`\varepsilon(n\ell)=1=\varepsilon(\ell)^{n^2}`$. If $`n`$ is odd, $`n\ell/2-\tfrac{n-1}2\ell=\ell/2`$, so $`n\ell/2\in\Lambda`$ iff $`\ell/2\in\Lambda`$, and $`\varepsilon(n\ell)=\varepsilon(\ell)=\varepsilon(\ell)^{n^2}`$. For the exponentials, $`\chi(n\ell)=\varepsilon(n\ell)\exp(2\pi inE(\ell,t))`$ and $`\chi(\ell)^{n^2}=\varepsilon(\ell)^{n^2}\exp(2\pi in^2E(\ell,t))`$, and the remaining ratio is $`\exp(2\pi iE(\ell,ny-n(n-1)t))=1`$ because $`ny-\tfrac{n(n-1)}2\cdot2t\in\Lambda`$ and $`E(\Lambda,\Lambda)\subseteq\mathbb Z`$. So $`h(z+\ell)=\chi(\ell)^{n^2}\exp(n^2H(\ell,z)+\tfrac{n^2}2H(\ell,\ell))h(z)`$.

**Claim 8 (theta symmetries).** Let $`X`$ be a CM lattice. (a) $`\theta_X(-z)=\theta_X(z)`$ for all $`z`$. (b) For every $`s\in\mathbb C`$, $`(\mathrm{sh}^X_{2s}\theta_X)(-s)=\theta_X(s)`$; if moreover $`\theta_X(s)=0`$, then $`(\mathrm{sh}^X_{2s}\theta_X)(0)=-1`$.

*Proof.* Drop the index. (a) With $`F`$ as in Claim 2(f), $`\theta=F/F(0)`$ and $`F(0)\ne0`$, so it suffices that $`F(-z)=F(z)`$. Here $`F(-z)=\exp(H(t,z)-\tfrac12H(t,t))s(t-z)`$. The function $`s`$ is odd and satisfies $`s(w+\ell)=\varepsilon(\ell)\exp(H(\ell,w)+\tfrac12H(\ell,\ell))s(w)`$ for $`\ell\in\Lambda`$ (its [defining properties](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md)). Apply this with $`\ell=2t\in\Lambda`$, $`w=-z-t`$; since $`t\notin\Lambda`$, $`\varepsilon(2t)=-1`$, and $`H(2t,-z-t)+\tfrac12H(2t,2t)=-2H(t,z)`$. So $`s(t-z)=-e^{-2H(t,z)}s(-z-t)=e^{-2H(t,z)}s(z+t)`$, and $`F(-z)=\exp(-H(t,z)-\tfrac12H(t,t))s(z+t)=F(z)`$.

(b) $`H(2s,-s)+\tfrac12H(2s,2s)=-2H(s,s)+2H(s,s)=0`$, so $`(\mathrm{sh}_{2s}\theta)(-s)=\theta(s)`$. If $`\theta(s)=0`$, then $`s+t\in\Lambda`$ (Claim 2(b)), hence $`2s=2(s+t)-2t\in\Lambda`$. The law of [membership of theta](grh_theta_mem.md) at $`z=0`$, $`\ell=2s`$ gives $`\theta(2s)=\chi(2s)\exp(\tfrac12H(2s,2s))\theta(0)`$, so $`(\mathrm{sh}_{2s}\theta)(0)=\exp(-\tfrac12H(2s,2s))\theta(2s)=\chi(2s)`$. By [the multiplier formula on the lattice](grh_multiplier_eq_neg_sigma_sign.md), $`\chi(2s)=-\varepsilon(2t+2s)`$, and $`\varepsilon(2t+2s)=1`$ because $`t+s\in\Lambda`$. So the value is $`-1`$.

**Step 1 (setup).** Let $`\tau=\sigma^{-1}`$; it fixes $`K`$, so $`\tau(a)=a`$ for $`a\in\mathcal O_K\subseteq K`$, and $`a_1(C)=\tau(a_1(D))`$. By Claim 6 (with $`X=D`$, $`X'=C`$), $`Q^\tau_{D,C}=1`$. Hence Claim 2(g) and Claim 4 give $`T(\theta_C)=\tau_*T(\theta_D)`$ and $`T(s_C^2)=\tau_*T(s_D^2)`$.

Choose an integer $`n\ge1`$ with $`nx\in\mathcal O_K`$ for every $`x\in S`$. For each $`x\in S`$, $`x`$ is algebraic over $`\mathbb Q`$; let $`p(X)=X^r+c_{r-1}X^{r-1}+\dots+c_0\in\mathbb Q[X]`$ be monic with $`p(x)=0`$ and $`n_x\ge1`$ an integer with $`n_xc_i\in\mathbb Z`$ for all $`i`$. Then $`n_x^rp(X/n_x)=X^r+n_xc_{r-1}X^{r-1}+\dots+n_x^rc_0\in\mathbb Z[X]`$ is monic and vanishes at $`n_xx`$, so $`n_xx\in\mathcal O_K`$. Take $`n=\prod_{x\in S}n_x`$ ($`n=1`$ if $`S=\emptyset`$); then $`nx\in\mathcal O_K`$ since $`\mathcal O_K`$ is a ring containing $`\mathbb Z`$.

By the hypothesis on $`\Omega`$ with $`a=1`$, $`\Omega\in\Lambda_C`$. Put $`u=\Omega/(2n^2)`$. Claim 5 with $`(X,X',\rho)=(D,C,\tau)`$ at the point $`u`$, together with $`Q^\tau_{D,C}=1`$, gives $`y\in\mathbb C`$ and $`\mu\ne0`$ such that:

(P) for every $`m\in\mathbb N`$ and $`f\in\Theta_D(m)`$ there is $`g\in\Theta_C(m)`$ with $`T(g)=\tau_*T(f)`$ and $`g(u)=\mu^m\tau(f(y))`$.

**Step 2 (the key identity, and the lattice point $`v`$).** *For $`m\in\mathbb N`$, $`f\in\Theta_D(m)`$, an entire $`h`$ with $`T(h)=\tau_*T(f)`$, and $`a\in\mathcal O_K`$:*

```math
h(au)=\mu^{ma\overline a}\,\tau(f(ay)). \qquad\text{(1)}
```

Indeed, $`a\Lambda_D\subseteq\Lambda_D`$, and as in Claim 6 multiplication by $`a`$ is an isogeny $`D\to D`$ of degree $`N=a\overline a\in\mathbb N`$: [existence of the degree](grh_exists_is_isogeny_of_mul_mem_lattice.md) gives $`N\in\mathbb N`$ with $`a\overline aA_D=NA_D`$, and $`A_D>0`$. By [pullback of sections](grh_comp_mul_mem_sections.md), $`f_a(z)=f(az)`$ lies in $`\Theta_D(mN)`$. (P) gives $`g\in\Theta_C(mN)`$ with $`g(u)=\mu^{mN}\tau(f(ay))`$ and, by Claim 1(c),(f) and $`\tau(a)=a`$,

```math
T(g)=\tau_*R_aT(f)=R_a\tau_*T(f)=R_aT(h)=T(z\mapsto h(az)).
```

Both $`g`$ and $`z\mapsto h(az)`$ are entire, so they are equal by Claim 1(g), and evaluating at $`u`$ gives (1).

Apply (1) to $`f=s_D^2\in\Theta_D(2)`$, $`h=s_C^2`$ (Claim 2(d), Step 1) and $`a=2n^2`$. Since $`au=\Omega\in\Lambda_C`$, the left side is $`0`$ by Claim 2(a). As $`\mu\ne0`$ and $`\tau`$ is injective, $`s_D(2n^2y)=0`$, so

```math
v:=2n^2y\in\Lambda_D .
```

**Step 3 (the two sections).** Fix $`x\in S`$ and put $`p=nx\in\mathcal O_K`$. For $`E\in\{C,D\}`$ let $`w_C=\Omega\in\Lambda_C`$, $`w_D=v\in\Lambda_D`$, and

```math
F_E(z)=(\mathrm{sh}^E_{xw_E}\theta_E)(nz).
```

Since $`n(xw_E)=pw_E\in\Lambda_E`$ by the CM axiom, Claim 7 gives $`F_E\in\Theta_E(n^2)`$. By (P) applied to $`F_D`$, there is $`g\in\Theta_C(n^2)`$ with $`T(g)=\tau_*T(F_D)`$. By (1) for the pair $`(F_D,g)`$, and by (1) for the pair $`(\theta_D,\theta_C)`$ (Step 1) with the scalar $`na`$,

```math
g(au)=\mu^{n^2a\overline a}\tau(F_D(ay)),\qquad \theta_C(nau)=\mu^{n^2a\overline a}\tau(\theta_D(nay))\qquad(a\in\mathcal O_K). \qquad\text{(2)}
```

Note also $`xw_C=x\cdot2n^2u=2npu`$ and $`xw_D=2npy`$.

**Step 4 ($`g`$ vanishes on the zeros of $`F_C`$).** Let $`F_C(z)=0`$. The exponential factor is nonzero, so $`\theta_C(nz+x\Omega)=0`$, and by Claim 2(b) $`k:=nz+x\Omega+t_C\in\Lambda_C`$. Since $`2t_C\in\Lambda_C`$, $`n(2k-2t_C)=2n^2z+2p\Omega\in\Lambda_C`$, so by the hypothesis on $`\Omega`$ it equals $`r\Omega`$ with $`r\in\mathcal O_K`$. Then $`2n^2z=(r-2p)\Omega=(r-2p)2n^2u`$, so $`z=au`$ with $`a=r-2p\in\mathcal O_K`$, and $`nz+x\Omega=n(r-2p)u+2npu=nru`$. Thus $`\theta_C(nru)=0`$, and (2) with the scalar $`r`$ gives $`\theta_D(nry)=0`$. Since $`nay+xv=n(r-2p)y+2npy=nry`$, we get $`F_D(ay)=\exp(\cdots)\theta_D(nry)=0`$, and (2) gives $`g(z)=g(au)=0`$.

**Step 5 ($`g=F_C`$).** Apply [section division](grh_section_division.md) with both CM lattices equal to $`C`$, shift $`xw_C=x\Omega`$, $`m=n^2`$, $`k=0`$, $`S_0=\mathbb C\cdot1`$ the constant functions, dividend $`g\in\Theta_C(n^2+0)`$, divisor $`F_C\in\Theta_C(n^2)`$ and scalar $`n\ne0`$. The hypotheses hold: $`\Theta_C(0)\subseteq S_0`$ by Claim 2(c), $`F_C(z)=(\mathrm{sh}^C_{x\Omega}\theta_C)(nz)`$ by definition, and Step 4. So $`g=cF_C`$ for a constant $`c`$.

To show $`c=1`$, put $`s_C=x\Omega/2`$, $`s_D=xv/2`$ and $`a=-p`$. Then $`nau=-npu=-s_C`$ and $`nay=-s_D`$. By Claim 8(b) with $`2s_E=xw_E`$, $`F_C(au)=(\mathrm{sh}^C_{2s_C}\theta_C)(-s_C)=\theta_C(s_C)`$ and $`F_D(ay)=\theta_D(s_D)`$. By (2) and Claim 8(a),

```math
g(au)=\mu^{n^2p\overline p}\tau(\theta_D(s_D)),\qquad \theta_C(s_C)=\theta_C(-s_C)=\mu^{n^2p\overline p}\tau(\theta_D(-s_D))=\mu^{n^2p\overline p}\tau(\theta_D(s_D)).
```

Hence $`g(au)=\theta_C(s_C)=F_C(au)`$. If $`\theta_C(s_C)\ne0`$, then $`cF_C(au)=F_C(au)\ne0`$ gives $`c=1`$. If $`\theta_C(s_C)=0`$, then $`\tau(\theta_D(s_D))=0`$ since $`\mu\ne0`$, so $`\theta_D(s_D)=0`$, and Claim 8(b) gives $`F_C(0)=(\mathrm{sh}^C_{2s_C}\theta_C)(0)=-1`$ and $`F_D(0)=-1`$. Comparing constant coefficients in $`T(g)=\tau_*T(F_D)`$ (Claim 1(e),(f)) gives $`g(0)=\tau(-1)=-1`$, so $`-c=cF_C(0)=g(0)=-1`$ and again $`c=1`$.

**Step 6 (conclusion).** We have $`T(F_C)=T(g)=\tau_*T(F_D)`$, so $`\sigma_*T(F_C)=T(F_D)`$. Write $`U_E=\mathrm{sh}^E_{xw_E}\theta_E`$, which is entire, so $`F_E=U_E(n\,\cdot)`$ and $`T(F_E)=R_nT(U_E)`$ by Claim 1(c). By Claim 1(f) and $`\sigma(n)=n`$, $`R_n\sigma_*T(U_C)=\sigma_*R_nT(U_C)=R_nT(U_D)`$. Comparing the coefficients of $`X^j`$ and cancelling $`n^j\ne0`$ gives

```math
\sigma_*\mathrm{Tay}_0\bigl(\mathrm{sh}^{(1)}_{x\Omega}\theta_C\bigr)=\mathrm{Tay}_0\bigl(\mathrm{sh}^{(1)}_{xv}\theta_D\bigr).
```

The lattice point $`v\in\Lambda_D`$ was chosen in Step 2 independently of $`x`$, so it works for every $`x\in S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/MainTheorem/ConjugateCurve.lean#L77-L109)

```lean
lemma exists_taylorVia_twistedTranslate_theta (e : D.a₁ = σ C.a₁) Ω (H : ∀ {z},
  z ∈ C.latticeModule ↔ ∃ a ∈ quadInt d, Ω * a = z) (S :
  Finset (QuadField d)) : ∃ v ∈ D.latticeModule, ∀ x ∈ S, taylorVia σ
  (C.twistedTranslate 1 (x * Ω) C.θ) = taylorAtZero (D.twistedTranslate 1 (x * v) D.θ) := by
```
