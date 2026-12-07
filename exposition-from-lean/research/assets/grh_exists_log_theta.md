---
type: lemma
title: "A normalized formal logarithm of the CM theta series and its integrality"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_isogeny_of_mul_mem_lattice, grh_monomial_section_mem, grh_comp_mul_mem_sections, grh_norm_monomial_section_le, grh_norm_translate_le_naive_height_pow, grh_sections_le_span_monomial_section, grh_phi_theta_cube_spec, grh_theta_eq_zero_iff, grh_norm_disc_eq_one, grh_norm_a1_le_one, grh_taylor_via_translated_wp_mem_phi_series_ring, grh_deriv_mem_phi_series_ring, lib_weierstrass_parametrization, lib_weierstrass_wp_prime_zeros, lib_weierstrass_second_order_equation, lib_weierstrass_differential_equation, lib_sigma_quasi_periodicity]
uses_definitions: [grh_cm_lattice, grh_cm_lattice_theta, grh_translated_wp, grh_translated_wp_deriv, grh_twisted_translate, grh_is_isogeny, grh_cm_lattice_sections, grh_monomial_section, grh_naive_height, grh_phi_theta_cube, lib_normalized_sigma_function, grh_prime_seven_mod_eight]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.exists_log_theta"
  module: "Lib.CM.KroneckerLimit.LogTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/KroneckerLimit/LogTheta.lean"
  lines: "144-178"
---

## Statement

Let $`p`$ and $`d`$ be primes with $`d\equiv7\pmod 8`$, let $`\iota_p\colon\mathbb C\to\mathbb C_p`$ be a ring homomorphism (a $`p`$-adic place), and let $`\mathfrak o=\{u\in\mathbb C_p:|u|_p\le1\}`$ be the valuation ring. Let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$, with theta function $`\theta_C`$ ([normalized twisted sigma translate](../definitions/grh_cm_lattice_theta.md)), [translated Weierstrass function](../definitions/grh_translated_wp.md) $`\xi_C`$ and [translated Weierstrass derivative](../definitions/grh_translated_wp_deriv.md) $`\eta_C`$. For $`f\colon\mathbb C\to\mathbb C`$ holomorphic near $`0`$, let $`T(f)\in\mathbb C_p[[X]]`$ be its Taylor series at $`0`$ read through $`\iota_p`$, that is $`[X^n]T(f)=\iota_p\bigl(f^{(n)}(0)/n!\bigr)`$, and put

```math
\Theta=T(\theta_C),\qquad \Xi=T(\xi_C),\qquad \Phi=T(\eta_C).
```

The series $`\Phi`$ has constant coefficient $`\iota_p(\eta_C(0))=0`$. Let $`B=\mathfrak o[[\Phi]]=\{g(\Phi):g\in\mathfrak o[[X]]\}\subseteq\mathbb C_p[[X]]`$, the image of $`\mathfrak o[[X]]`$ under substitution of $`\Phi`$ for $`X`$. Let $`\mathcal O_{K_d}\subseteq\mathbb C`$ be the image of the ring of integers of $`K_d=\mathbb Q(i\sqrt d)`$, and let

```math
\mathcal N_d=\overline{\{(\iota_p(a),\iota_p(a\bar a)):a\in\mathcal O_{K_d}\}}\subseteq\mathbb C_p\times\mathbb C_p
```

be the closure. Write $`D`$ for formal differentiation, $`f(aX)=\sum_n a^n[X^n]f\,X^n`$ for $`a\in\mathbb C_p`$, and $`\exp(A)=\sum_{n\ge0}A^n/n!`$ for a series $`A`$ with constant coefficient $`0`$.

Then there exist $`L\in\mathbb C_p[[X]]`$ and $`\lambda\in\mathbb C_p`$ such that

```math
[X^0]L=[X^1]L=0,\qquad \Theta=\exp(-L),\qquad D^2L=\lambda+\Xi,\qquad |\iota_p(i\sqrt d)\,\lambda|_p\le1,
```

where $`\lambda`$ is read as a constant series, and such that for every $`(a,N)\in\mathcal N_d`$ the three series

```math
\Phi(aX),\qquad \exp(NL)\,\Theta(aX),\qquad D\bigl(NL-L(aX)\bigr)
```

lie in $`B`$.

## Proof

**Notation.** Write $`\iota=\iota_p`$, $`|\cdot|=|\cdot|_p`$ on $`\mathbb C_p`$, and $`v(c)=|\iota(c)|`$ for $`c\in\mathbb C`$. Since $`\mathbb C`$ is a field and $`\iota`$ is a unital ring homomorphism, $`\iota`$ is injective, so $`v(c)=0`$ only for $`c=0`$. Moreover $`v`$ is multiplicative and ultrametric, with $`v(c+c')=\max(v(c),v(c'))`$ when $`v(c)\ne v(c')`$, and $`v(n)=|n|\le1`$ for $`n\in\mathbb Z`$. For $`F\in\mathbb C_p[[X]]`$ write $`F_n=[X^n]F`$, and write $`S_aF=F(aX)`$. Let $`P`$ (the period pair of $`C`$), $`\Lambda`$, $`A=\mathrm{area}(P)`$, $`t`$, $`a_1`$, $`\wp=\wp_P`$, $`g_2,g_3`$ be the data of $`C`$. Recall $`t\notin\Lambda`$, $`2t\in\Lambda`$, $`g_2=12\wp(t)^2-4`$ and $`a_1^2=12\wp(t)`$; since $`d\ne0`$, also $`\delta\Lambda\subseteq\Lambda`$ for every $`\delta\in\mathcal O_{K_d}`$. Write $`\sigma`$ for the chosen [normalized sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md), $`H(y,z)=\frac\pi A\bar yz`$, $`\theta=\theta_C`$, $`\xi=\xi_C`$, $`\eta=\eta_C`$, $`G=G_C`$ for the [sigma–theta expression](../definitions/grh_phi_theta_cube.md), $`\Theta_C(m)`$ for the degree-$`m`$ [sections](../definitions/grh_cm_lattice_sections.md), $`M_{(i,j,k)}=\theta^i\sigma^{2j}G^k`$ for the [monomial sections](../definitions/grh_monomial_section.md), and $`h(w)=\max(v(\sigma(w)),v(\theta(w)))`$ for the [naive height](../definitions/grh_naive_height.md). Let $`U=\{z\in\mathbb C:z+t\notin\Lambda\}`$. It is open because $`\Lambda`$ is closed, and $`0\in U`$ because $`t\notin\Lambda`$. Write $`\mathcal O_K=\mathcal O_{K_d}`$, $`\omega=(1+i\sqrt d)/2`$ and $`\mathfrak o`$ for the valuation ring of $`\mathbb C_p`$.

**Claim 1 (formal power series over $`\mathbb C_p`$).**

(a) A series $`F`$ with $`F_0\ne0`$ is a unit of $`\mathbb C_p[[X]]`$. If moreover $`F\in\mathfrak o[[X]]`$ and $`|F_0|=1`$, the inverse lies in $`\mathfrak o[[X]]`$.

(b) If $`DF=0`$ then $`F=F_0`$ is constant.

(c) For $`a\in\mathbb C_p`$, $`S_a`$ is a ring homomorphism, $`(S_aF)_0=F_0`$, and $`D(S_aF)=a\,S_a(DF)`$.

(d) For $`W`$ with $`W_0=0`$, the substitution $`F(W)=\sum_kF_kW^k`$ is well defined: $`[X^n]F(W)=\sum_{k\le n}F_k[X^n]W^k`$, a finite sum. Then $`F\mapsto F(W)`$ is a ring homomorphism fixing constants and sending $`X`$ to $`W`$, and $`F(W)_0=F_0`$. If also $`V_0=0`$, then $`(F(W))(V)=F(W(V))`$.

(e) If $`F_0=0`$ and $`F_1=1`$, there is $`W`$ with $`W_0=0`$, $`W_1=1`$ and $`F(W)=X`$.

(f) For $`E`$ with $`E_0=0`$ put $`\exp(E)=\sum_{n\ge0}E^n/n!`$, a substitution as in (d). Then $`\exp(E)_0=1`$ and $`D\exp(E)=(DE)\exp(E)`$.

(g) Uniqueness: if $`E,E'`$ satisfy $`DE=QE`$, $`DE'=QE'`$ for one series $`Q`$, $`E'_0\ne0`$ and $`E_0=E'_0`$, then $`E=E'`$.

(h) For $`E,E'`$ with zero constant coefficient: $`\exp(E+E')=\exp(E)\exp(E')`$, $`\exp(0)=1`$, $`\exp(nE)=\exp(E)^n`$ for $`n\in\mathbb N`$, and $`S_a\exp(E)=\exp(S_aE)`$.

*Proof.* (a) The equations $`\sum_{i+j=n}F_iH_j=\delta_{n0}`$ are solved recursively by $`H_0=F_0^{-1}`$ and $`H_n=-F_0^{-1}\sum_{i=1}^nF_iH_{n-i}`$. If $`F\in\mathfrak o[[X]]`$ and $`|F_0|=1`$, then $`|F_0^{-1}|=1`$, and by induction every $`H_n`$ lies in the ring $`\mathfrak o`$. (b) $`(DF)_n=(n+1)F_{n+1}=0`$, and $`n+1\ne0`$ in $`\mathbb C_p`$, which has characteristic $`0`$. (c) $`[X^n]S_a(FF')=a^n\sum_{i+j=n}F_iF'_j=\sum_{i+j=n}(a^iF_i)(a^jF'_j)`$, and $`S_a`$ is clearly additive with $`S_a1=1`$. Also $`(S_aF)_0=a^0F_0`$, and $`[X^n]D(S_aF)=(n+1)a^{n+1}F_{n+1}=a\cdot a^n(n+1)F_{n+1}`$. (d) $`W^k\in X^k\mathbb C_p[[X]]`$, which gives finiteness. Additivity, the values on constants and on $`X`$, and $`F(W)_0=F_0`$ are clear. For a fixed $`n`$, the coefficient $`[X^n]F(W)`$ depends only on $`F_{\le n}=\sum_{k\le n}F_kX^k`$, and $`F(W)\equiv F_{\le n}(W)\pmod{X^{n+1}}`$. Since $`(FF')_{\le n}\equiv F_{\le n}F'_{\le n}\pmod{X^{n+1}}`$ and polynomial evaluation is multiplicative, $`(FF')(W)\equiv F(W)F'(W)\pmod{X^{n+1}}`$ for every $`n`$. Associativity: $`(F(W))(V)\equiv(F_{\le n}(W))(V)\pmod{X^{n+1}}`$, because $`F(W)-F_{\le n}(W)\in X^{n+1}\mathbb C_p[[X]]`$ and substitution of $`V`$ maps $`X^{n+1}\mathbb C_p[[X]]`$ into itself. Substitution of $`V`$ is a ring homomorphism, so $`(F_{\le n}(W))(V)=F_{\le n}(W(V))\equiv F(W(V))\pmod{X^{n+1}}`$, using $`W(V)_0=0`$. (e) We need $`[X^n]F(W)=\sum_{k=1}^nF_k[X^n]W^k=\delta_{n1}`$ for $`n\ge1`$. For $`n=1`$ this reads $`W_1=1`$. For $`n\ge2`$ the term $`k=1`$ is $`W_n`$, and for $`k\ge2`$ the coefficient $`[X^n]W^k`$ only involves $`W_1,\dots,W_{n-1}`$. So $`W_n=-\sum_{k=2}^nF_k[X^n]W^k`$ defines $`W`$ recursively. (f) $`\exp(E)_0=1`$ by (d). For each $`n`$, $`[X^n]D\exp(E)=(n+1)\sum_{k\le n+1}[X^{n+1}]E^k/k!=\sum_{k\le n+1}[X^n]D(E^k)/k!`$. Since $`D`$ is a derivation, $`D(E^k)=kE^{k-1}DE`$, so this equals $`\sum_{1\le k\le n+1}[X^n](E^{k-1}DE)/(k-1)!`$. Terms with $`k-1>n`$ vanish, so this is $`[X^n](\exp(E)DE)`$. (g) By (a), $`E'`$ is a unit, and $`D(EE'^{-1})=(DE\cdot E'-E\cdot DE')E'^{-2}=0`$. By (b), $`EE'^{-1}`$ is the constant $`E_0/E'_0=1`$. (h) By (f), both $`\exp(E+E')`$ and $`\exp(E)\exp(E')`$ satisfy $`D(\cdot)=D(E+E')\cdot(\cdot)`$ and have constant coefficient $`1`$, so (g) gives equality. Next, $`\exp(0)=1`$ from the definition, and $`\exp(nE)=\exp(E)^n`$ follows by induction. Finally, $`S_a`$ is a ring homomorphism with $`S_a(E^k)=(S_aE)^k`$, and $`[X^n]S_a\exp(E)=a^n\sum_{k\le n}[X^n]E^k/k!=\sum_{k\le n}[X^n](S_aE)^k/k!`$. $`\square`$

**Claim 2 (Taylor maps).** For a function $`f`$ holomorphic near $`0`$ put $`T_{\mathbb C}(f)=\sum_nf^{(n)}(0)/n!\,X^n\in\mathbb C[[X]]`$, and let $`\iota_*`$ apply $`\iota`$ to the coefficients, so $`T(f)=\iota_*T_{\mathbb C}(f)`$. Then:

(a) $`T(f)`$ depends only on the restriction of $`f`$ to a neighbourhood of $`0`$;

(b) $`T`$ is additive and multiplicative on such germs, and $`T(c)=\iota(c)`$ for constants $`c`$;

(c) $`D\,T(f)=T(f')`$;

(d) $`T(R\circ g)=R^\iota(T(g))`$ for a polynomial $`R\in\mathbb C[X]`$, where $`R^\iota`$ is $`R`$ with $`\iota`$ applied to its coefficients;

(e) $`T(z\mapsto f(\delta z))=S_{\iota(\delta)}T(f)`$ for $`\delta\in\mathbb C`$.

*Proof.* (a) holds because derivatives at $`0`$ are local. (b) follows from the Leibniz formula $`(ff')^{(n)}(0)/n!=\sum_{i+j=n}\frac{f^{(i)}(0)}{i!}\frac{f'^{(j)}(0)}{j!}`$ and from the fact that $`\iota_*`$ is a ring homomorphism. (c) $`(n+1)f^{(n+1)}(0)/(n+1)!=(f')^{(n)}(0)/n!`$, and $`\iota((n+1)c)=(n+1)\iota(c)`$. (d) follows from (b). (e) The $`n`$-th derivative of $`z\mapsto f(\delta z)`$ at $`0`$ is $`\delta^nf^{(n)}(0)`$. $`\square`$

**Claim 3 (Weierstrass facts).** Put $`b=\wp(t)`$. Then $`\wp`$ is holomorphic on $`\mathbb C\setminus\Lambda`$, $`\wp'(t)=0`$, $`\wp''(t)=2`$ and $`g_3=4b^3-g_2b`$. The functions $`\xi`$ and $`\eta`$ are holomorphic on $`U`$, $`\xi'=\wp'(\cdot+t)`$ there, and $`\xi(0)=\xi'(0)=\eta(0)=0`$, $`\eta'(0)=1`$. Consequently $`\Xi_0=0`$, $`\Phi_0=0`$ and $`\Phi_1=1`$.

*Proof.* Holomorphy, evenness and periodicity of $`\wp`$ are part (1) of [the parametrization theorem](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md). Since $`t\notin\Lambda`$ and $`2t\in\Lambda`$, [the zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$ give $`\wp'(t)=0`$. By [the second-order equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_second_order_equation.md), $`\wp''(t)=6b^2-g_2/2=6b^2-6b^2+2=2`$. By [the differential equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_differential_equation.md) at $`t`$, $`0=4b^3-g_2b-g_3`$. Since $`z\mapsto z+t`$ maps $`U`$ into $`\mathbb C\setminus\Lambda`$, the functions $`\xi(z)=\wp(z+t)-b`$ and $`\eta(z)=\frac12(\wp'(z+t)-a_1\xi(z))`$ are holomorphic on $`U`$. Then $`\xi(0)=0`$, $`\xi'(0)=\wp'(t)=0`$, $`\eta(0)=0`$ and $`\eta'(0)=\frac12(\wp''(t)-a_1\xi'(0))=1`$. $`\square`$

**Claim 4 (the theta function).** (a) $`\sigma(t)\ne0`$, $`\theta(z)=e^{-H(t,z)}\sigma(z+t)/\sigma(t)`$ for all $`z`$, so $`\theta`$ is entire, and $`\theta(0)=1`$. (b) $`\theta(-z)=\theta(z)`$, hence $`\theta'(0)=0`$. (c) Put $`c=\theta''(0)`$. Then $`\theta`$ has no zero on $`U`$, and on $`U`$

```math
\theta\,\theta''-\theta'^2=\theta^2\,(c-\xi).
```

*Proof.* By the definition of the sigma function in the [theta definition](../definitions/grh_cm_lattice_theta.md), $`\sigma`$ is the odd entire function with $`\sigma'(0)=1`$ and the transformation law $`\sigma(z+\ell)=\varepsilon_P(\ell)e^{H(\ell,z)+H(\ell,\ell)/2}\sigma(z)`$, where $`\varepsilon_P(\ell)=1`$ if $`\ell/2\in\Lambda`$ and $`-1`$ otherwise. Note $`\ell\in2\Lambda`$ exactly when $`\ell/2\in\Lambda`$. By the [library definition](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) this function is unique, so $`\sigma=\sigma^*_\Lambda=e^{-sz^2/2}\sigma^{\mathrm W}`$, where $`\sigma^{\mathrm W}`$ is the Weierstrass sigma function and $`s=s(\Lambda)`$. Its zeros are exactly the points of $`\Lambda`$.

(a) Since $`t\notin\Lambda`$, the denominator $`e^{-H(t,t)/2}\sigma(t)`$ in the definition of $`\theta`$ is nonzero. Cancelling $`e^{-H(t,t)/2}`$ gives the formula. Then $`\theta`$ is entire, and $`\theta(0)=1`$.

(b) Apply the transformation law with $`\ell=2t\in\Lambda`$, for which $`\varepsilon_P(2t)=-1`$ since $`t\notin\Lambda`$, at the point $`-z-t`$. This gives $`\sigma(t-z)=-e^{H(2t,-z-t)+2H(t,t)}\sigma(-z-t)=-e^{-2H(t,z)}\sigma(-(z+t))=e^{-2H(t,z)}\sigma(z+t)`$ by oddness. Hence $`\theta(-z)=e^{H(t,z)}\sigma(t-z)/\sigma(t)=e^{-H(t,z)}\sigma(z+t)/\sigma(t)=\theta(z)`$. Differentiating at $`0`$ gives $`-\theta'(0)=\theta'(0)`$.

(c) For $`z\in U`$ we have $`\sigma(z+t)\ne0`$, so $`\theta(z)\ne0`$. Order the two periods $`\omega_1,\omega_2`$ of $`P`$ so that $`\mathrm{Im}(\omega_2/\omega_1)>0`$: since they are $`\mathbb R`$-linearly independent, $`\omega_1\ne0`$ and $`\omega_2/\omega_1\notin\mathbb R`$, so $`\mathrm{Im}(\omega_2/\omega_1)\ne0`$, and if $`\mathrm{Im}(\omega_2/\omega_1)<0`$, interchanging $`\omega_1`$ and $`\omega_2`$ replaces $`\omega_2/\omega_1`$ by its reciprocal, whose imaginary part $`-\mathrm{Im}(\omega_2/\omega_1)/|\omega_2/\omega_1|^2`$ is positive, while leaving the lattice $`\Lambda=\mathbb Z\omega_1+\mathbb Z\omega_2`$ and hence the lattice-defined Weierstrass functions $`\sigma^{\mathrm W}`$ and $`\wp`$ unchanged. On $`\mathbb C\setminus\Lambda`$, write $`\zeta=\sigma^{\mathrm W\prime}/\sigma^{\mathrm W}`$. With this positively oriented basis, [quasi-periodicity](../library/lang_elliptic_functions/assets/lib_sigma_quasi_periodicity.md) gives $`-\zeta'=\wp`$. Hence $`\sigma'/\sigma=-sw+\zeta(w)`$ and $`(\sigma'/\sigma)'=-s-\wp`$ on $`\mathbb C\setminus\Lambda`$. On $`U`$, $`\theta'/\theta=-\frac\pi A\bar t+(\sigma'/\sigma)(z+t)`$. Differentiating gives $`(\theta\theta''-\theta'^2)/\theta^2=(\theta'/\theta)'=-s-\wp(z+t)=\kappa-\xi(z)`$, where $`\kappa=-s-b`$. At $`z=0`$, using $`\theta(0)=1`$, $`\theta'(0)=0`$ and $`\xi(0)=0`$, this gives $`c=\kappa`$. $`\square`$

**Claim 5 (the ring $`B`$).** (a) $`B`$ is a subring of $`\mathbb C_p[[X]]`$ containing $`\Phi`$ and every constant $`c`$ with $`|c|\le1`$. (b) There is $`Z`$ with $`Z_0=0`$, $`\Phi(Z)=X`$ and $`Z(\Phi)=X`$. For every $`f`$: $`f\in B`$ if and only if $`f(Z)\in\mathfrak o[[X]]`$. (c) If $`f\in B`$ then $`|f_0|\le1`$. (d) If $`f\in B`$ and $`|f_0|=1`$, there is $`w\in B`$ with $`fw=1`$. (e) $`B`$ is closed in the coefficientwise topology. More precisely, $`B=\bigcap_n\{f:|\sum_{k\le n}f_k\,[X^n]Z^k|\le1\}`$.

*Proof.* By Claim 3, $`\Phi_0=0`$ and $`\Phi_1=1`$. (a) $`B`$ is the image of the subring $`\mathfrak o[[X]]`$ under the ring homomorphism $`g\mapsto g(\Phi)`$ of Claim 1(d), which fixes constants and sends $`X`$ to $`\Phi`$. (b) Claim 1(e) gives $`Z`$ with $`Z_0=0`$, $`Z_1=1`$ and $`\Phi(Z)=X`$. Applied to $`Z`$, it gives $`Y`$ with $`Y_0=0`$ and $`Z(Y)=X`$. By associativity, $`\Phi=\Phi(Z(Y))=(\Phi(Z))(Y)=Y`$, so $`Z(\Phi)=X`$. If $`f=g(\Phi)`$ with $`g\in\mathfrak o[[X]]`$, then $`f(Z)=g(\Phi(Z))=g`$. Conversely, if $`g=f(Z)\in\mathfrak o[[X]]`$, then $`g(\Phi)=f(Z(\Phi))=f`$. (c) $`f_0=f(Z)_0\in\mathfrak o`$. (d) Let $`g=f(Z)\in\mathfrak o[[X]]`$. Then $`g_0=f_0`$ has norm $`1`$. By Claim 1(a), $`g`$ has an inverse $`k\in\mathfrak o[[X]]`$. Put $`w=k(\Phi)\in B`$. Then $`fw=g(\Phi)k(\Phi)=(gk)(\Phi)=1`$. (e) This follows from (b) and the formula for $`[X^n]f(Z)`$ in Claim 1(d). Each set in the intersection is closed, being the preimage of a closed ball under a continuous function of finitely many coefficients. $`\square`$

**Claim 6 (the logarithm).** By Claim 4(a),(b), $`\Theta_0=\iota(\theta(0))=1`$ and $`\Theta_1=\iota(\theta'(0))=0`$, so $`\Theta`$ is a unit by Claim 1(a). Put $`Q=-(D\Theta)\Theta^{-1}`$, and define $`L`$ by $`L_0=0`$ and $`L_{n+1}=Q_n/(n+1)`$. Then $`DL=Q`$, $`L_0=0`$ and $`L_1=Q_0=-\Theta_1\Theta_0^{-1}=0`$. By Claim 1(f), $`\exp(-L)`$ satisfies $`D\exp(-L)=-Q\exp(-L)`$ and has constant coefficient $`1`$. Also $`D\Theta=-Q\Theta`$ and $`\Theta_0=1`$. Claim 1(g) gives

```math
\Theta=\exp(-L).
```

Next, Claim 4(c) on the neighbourhood $`U`$ of $`0`$ and Claim 2(a)–(c) give $`\Theta\,D^2\Theta-(D\Theta)^2=\Theta^2(\iota(c)-\Xi)`$. Since $`D(\Theta^{-1})=-D\Theta\cdot\Theta^{-2}`$, we get

```math
D^2L=-\frac{\Theta D^2\Theta-(D\Theta)^2}{\Theta^2}=\Xi-\iota(c).
```

Put $`\lambda=-\iota(c)=-\iota(\theta''(0))`$. Then $`D^2L=\lambda+\Xi`$, and $`[X^0]D^2L=\lambda`$ because $`\Xi_0=0`$.

**Claim 7 (integrality principle).** Let $`m\in\mathbb N`$ and $`f\in\Theta_C(m)`$ with $`v(f(z))\le h(z)^m`$ for all $`z\in\mathbb C`$. Then $`T(f)=\Theta^mu`$ for some $`u\in B`$.

*Proof.* *Step 7.1 (decomposition).* By [the spanning lemma](grh_sections_le_span_monomial_section.md), $`f=\sum_{(i,j,k)\in S}\lambda_{ijk}\theta^i\sigma^{2j}G^k`$ with $`S`$ finite, $`k\le1`$ and $`i+2j+3k=m`$. For each $`k\in\{0,1\}`$ put $`R_k(X)=\sum_{(i,j):\,(i,j,k)\in S}\lambda_{ijk}X^j`$. For $`z\in U`$, [the sigma–theta identities](grh_phi_theta_cube_spec.md) give $`\sigma(z)^2=\xi(z)\theta(z)^2`$ and $`G(z)=\eta(z)\theta(z)^3`$. Grouping the terms of $`f`$ according to the exponent $`k\in\{0,1\}`$ of $`G`$ and using $`i+2j+3k=m`$, we obtain

```math
f(z)=\theta(z)^m\bigl(R_0(\xi(z))+\eta(z)R_1(\xi(z))\bigr)\qquad(z\in U).\qquad\text{(E)}
```

*Step 7.2 (a good point).* Let $`\mathcal Q(X)=4X^3+a_1^2X^2+4X`$. We claim there is $`x\in\mathbb C`$ with $`v(x)\le1`$ and $`v(e)\le v(P(x))`$ for every $`P\in\{R_0,R_1,\mathcal Q\}`$ and every coefficient $`e`$ of $`P`$. Let $`\mathcal O=\{e\in\mathbb C:v(e)\le1\}`$ and $`\mathfrak m=\{e:v(e)<1\}`$. Then $`\mathcal O`$ is a subring and $`\mathfrak m`$ an ideal. Elements with $`v=1`$ are units of $`\mathcal O`$, so $`\mathfrak m`$ is the unique maximal ideal and $`k=\mathcal O/\mathfrak m`$ is a field. The field $`k`$ is algebraically closed. Indeed, lift a monic $`\bar P\in k[X]`$ of degree $`n\ge1`$ to a monic $`P=X^n+\sum_{i< n}e_iX^i`$ in $`\mathcal O[X]`$, and take a root $`r\in\mathbb C`$. If $`v(r)>1`$, then $`v(e_ir^i)< v(r)^n`$ for all $`i< n`$, so $`v(P(r))=v(r)^n\ne0`$, which is absurd. Hence $`r\in\mathcal O`$ and $`\bar P(\bar r)=0`$. An algebraically closed field is infinite: for $`e_1,\dots,e_q`$ the polynomial $`1+\prod(X-e_l)`$ has a root different from all $`e_l`$. For each nonzero $`P`$ among $`R_0,R_1,\mathcal Q`$, choose a coefficient $`e_P`$ of maximal value. Then $`P^*=e_P^{-1}P\in\mathcal O[X]`$ has nonzero reduction. The product of these reductions has finitely many roots in $`k`$, so some $`\bar x\in k`$ is not a root. Lift it to $`x\in\mathcal O`$. Then $`v(P^*(x))=1`$, so $`v(P(x))=v(e_P)\ge v(e)`$ for every coefficient $`e`$ of $`P`$. For $`P=0`$ the inequality is trivial.

*Step 7.3 ($`v(\mathcal Q(x))\ge1`$).* Suppose $`v(\mathcal Q(x))<1`$. By Step 7.2, $`v(4)<1`$ and $`v(a_1^2)<1`$. Then $`\iota(a_1)^4-64=\iota(a_1^2)^2-16\cdot\iota(4)`$ has norm $`<1`$, which contradicts [the unit discriminant](grh_norm_disc_eq_one.md): $`|\iota(a_1)^4-64|=1`$. Choose $`y\in\mathbb C`$ with $`y^2=\mathcal Q(x)`$. Then $`v(y)\ge1`$.

*Step 7.4 (two points).* By $`g_2=12b^2-4`$, $`a_1^2=12b`$ and $`g_3=4b^3-g_2b`$ (Claim 3), $`4(x+b)^3-g_2(x+b)-g_3=4x^3+12bx^2+(12b^2-g_2)x=\mathcal Q(x)=y^2`$. By part (2) of [the parametrization theorem](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md), there is $`w\notin\Lambda`$ with $`\wp(w)=x+b`$ and $`\wp'(w)=y`$. Put $`z=w-t`$. Then $`z\in U`$, and $`-z\in U`$ since $`-z+t=2t-w\notin\Lambda`$. Evenness and periodicity of $`\wp`$, and oddness and periodicity of $`\wp'`$ ([zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$), give $`\wp(2t-w)=\wp(w)`$ and $`\wp'(2t-w)=-y`$. Hence $`\xi(\pm z)=x`$, $`\eta(z)=\frac{y-a_1x}2`$, $`\eta(-z)=\frac{-y-a_1x}2`$ and $`\eta(z)-\eta(-z)=y`$. Moreover $`(2\eta(z)+a_1x)^2=y^2=4x^3+a_1^2x^2+4x`$, so $`\eta(z)^2+a_1x\,\eta(z)=x^3+x`$. Since $`v(x)\le1`$ and $`v(a_1)\le1`$ ([integrality](grh_norm_a1_le_one.md) of $`a_1`$), this gives $`v(\eta(z))\le1`$. Otherwise $`v(\eta(z))^2>v(\eta(z))\ge v(a_1x\eta(z))`$, so the left side would have value $`v(\eta(z))^2>1\ge v(x^3+x)`$.

*Step 7.5 (integrality of $`R_0`$ and $`R_1`$).* Let $`u'\in\{z,-z\}\subseteq U`$. By [the zeros](grh_theta_eq_zero_iff.md) of $`\theta`$, $`v(\theta(u'))>0`$. From $`\sigma(u')^2=x\theta(u')^2`$ and $`v(x)\le1`$ we get $`h(u')=v(\theta(u'))`$. By (E) and the hypothesis, $`v(\theta(u'))^mv(R_0(x)+\eta(u')R_1(x))\le v(\theta(u'))^m`$, so $`v(R_0(x)+\eta(u')R_1(x))\le1`$ for $`u'=\pm z`$. Subtracting the two expressions gives $`v(y)v(R_1(x))\le1`$, hence $`v(R_1(x))\le1`$. Then $`v(\eta(z)R_1(x))\le1`$, so $`v(R_0(x))\le1`$. By Step 7.2, every coefficient $`e`$ of $`R_0`$ or $`R_1`$ satisfies $`v(e)\le1`$.

*Step 7.6 (series).* On $`U`$, (E) expresses $`f`$ as $`\theta^m(R_0\circ\xi+\eta\cdot R_1\circ\xi)`$, with all factors holomorphic (Claims 3 and 4). By Claim 2,

```math
T(f)=\Theta^m\bigl(R_0^\iota(\Xi)+\Phi\,R_1^\iota(\Xi)\bigr).
```

The polynomials $`R_0^\iota,R_1^\iota`$ have coefficients in $`\mathfrak o`$ by Step 7.5. By [integrality](grh_taylor_via_translated_wp_mem_phi_series_ring.md) of $`\Xi`$, $`\Xi\in B`$, and Claim 5(a) then gives $`u=R_0^\iota(\Xi)+\Phi R_1^\iota(\Xi)\in B`$. $`\square`$

**Claim 8 (pairs from $`\mathcal O_K`$).** For $`\delta\in\mathcal O_K`$, with $`a=\iota(\delta)`$ and $`N=\iota(\delta\bar\delta)`$, both $`S_a\Phi`$ and $`F_{a,N}=\exp(NL)\,S_a\Theta`$ lie in $`B`$.

*Proof.* If $`\delta=0`$, then $`S_0\Phi=\Phi_0=0`$ and $`F_{0,0}=\exp(0)\Theta_0=1`$, both in $`B`$. Let $`\delta\ne0`$. Then $`\delta\Lambda\subseteq\Lambda`$, and [the existence of a degree](grh_exists_is_isogeny_of_mul_mem_lattice.md) gives $`n\in\mathbb N`$ with $`\delta\bar\delta A=nA`$. The area $`A=|\mathrm{Im}(\bar\omega_1\omega_2)|`$ is positive, since the periods are $`\mathbb R`$-linearly independent. Hence $`\delta\bar\delta=n`$, so multiplication by $`\delta`$ is an [isogeny](../definitions/grh_is_isogeny.md) $`P\to P`$ of degree $`n`$ and $`N=\iota(n)=n\cdot1`$.

For $`(i,j,k)\in\{(1,0,0),(0,0,1)\}`$, put $`e=i+2j+3k`$ and $`f_{ijk}(z)=M_{(i,j,k)}(\delta z)`$. [Membership of monomial sections](grh_monomial_section_mem.md) gives $`M_{(i,j,k)}\in\Theta_C(e)`$. Then [composition with an isogeny](grh_comp_mul_mem_sections.md) (with $`C'=C`$) gives $`f_{ijk}\in\Theta_C(en)`$. [The monomial bound](grh_norm_monomial_section_le.md) gives $`v(M_{(i,j,k)}(w))\le h(w)^e`$. Apply [the height bound for pull-backs](grh_norm_translate_le_naive_height_pow.md) with $`C'=C`$, the isogeny $`\delta`$ of degree $`n`$, $`y=0`$ and $`n'=1`$; its twisted translate by $`0`$ is the function itself. This gives $`v(f_{ijk}(z))\le h(z)^{en}`$. By Claim 7 there are $`v_1,u_3\in B`$ with $`T(f_{100})=\Theta^nv_1`$ and $`T(f_{001})=\Theta^{3n}u_3`$.

Since $`f_{100}=\theta(\delta\,\cdot)`$, Claim 2(e) gives $`S_a\Theta=\Theta^nv_1`$. Comparing constant coefficients gives $`(v_1)_0=1`$. By Claim 5(d) there is $`w\in B`$ with $`v_1w=1`$. On the open neighbourhood $`\{z:\delta z\in U\}`$ of $`0`$, the sigma–theta identity gives $`f_{001}(z)=G(\delta z)=\eta(\delta z)\theta(\delta z)^3`$. Claim 2 then gives $`S_a\Phi\,(S_a\Theta)^3=\Theta^{3n}u_3`$, that is, $`S_a\Phi\,\Theta^{3n}v_1^3=\Theta^{3n}u_3`$. Cancelling the unit $`\Theta^{3n}`$ gives $`S_a\Phi=u_3w^3\in B`$. Finally, by Claims 6 and 1(h),

```math
F_{a,N}=\exp(L)^n\,\exp(-L)^n\,v_1=\bigl(\exp(L)\exp(-L)\bigr)^nv_1=\exp(0)^nv_1=v_1\in B.\qquad\square
```

**Claim 9 (closure).** Every $`(a,N)\in\mathcal N_d`$ satisfies $`S_a\Phi\in B`$ and $`F_{a,N}\in B`$.

*Proof.* Let $`\mathcal S`$ be the set of $`(a,N)\in\mathbb C_p^2`$ satisfying both conditions. The $`k`$-th coefficient of $`S_a\Phi`$ is $`a^k\Phi_k`$. The coefficient $`[X^j]\exp(NL)=\sum_{i\le j}N^i[X^j]L^i/i!`$ is a polynomial in $`N`$, and $`[X^k]S_a\Theta=a^k\Theta_k`$. So every coefficient of $`S_a\Phi`$ and of $`F_{a,N}`$ is a polynomial function of $`(a,N)`$. By Claim 5(e), $`\mathcal S`$ is an intersection of sets $`\{(a,N):|P(a,N)|\le1\}`$ with $`P`$ polynomial, hence closed in $`\mathbb C_p^2`$. By Claim 8 it contains every $`(\iota(\delta),\iota(\delta\bar\delta))`$ with $`\delta\in\mathcal O_K`$, so it contains their closure $`\mathcal N_d`$. $`\square`$

**Claim 10 (the derivative).** For $`(a,N)\in\mathcal N_d`$, $`G_{a,N}=D(NL-S_aL)\in B`$.

*Proof.* By Claims 6, 1(c) and 1(h), $`F_{a,N}=\exp(NL)\exp(-S_aL)=\exp(NL-S_aL)`$, whose constant coefficient is $`1`$; here $`L_0=0`$ gives $`(S_aL)_0=0`$. By Claim 9 and Claim 5(d), there is $`w\in B`$ with $`F_{a,N}w=1`$. By Claim 1(f), $`DF_{a,N}=G_{a,N}F_{a,N}`$. By [stability under differentiation](grh_deriv_mem_phi_series_ring.md), $`DF_{a,N}\in B`$. Hence $`G_{a,N}=DF_{a,N}\cdot w\in B`$. $`\square`$

**Claim 11 ($`|\iota(i\sqrt d)\lambda|\le1`$).** The number $`\omega`$ is a root of $`X^2-X+\frac{1+d}4`$, and $`\frac{1+d}4\in\mathbb Z`$ because $`d\equiv7\pmod8`$. So $`\omega`$ is an algebraic integer in $`K_d`$, and $`\omega\in\mathcal O_K`$. Complex conjugation maps $`K_d`$ to itself, since $`\overline{i\sqrt d}=-i\sqrt d`$, and it preserves integrality over $`\mathbb Z`$. So $`\bar\omega\in\mathcal O_K`$. Put $`a_+=\iota(\omega)`$, $`a_-=\iota(\bar\omega)`$ and $`N=\iota(\omega\bar\omega)=\iota(\bar\omega\omega)`$. Then $`(a_+,N),(a_-,N)\in\mathcal N_d`$. By Claim 10 and [stability under differentiation](grh_deriv_mem_phi_series_ring.md), $`DG_{a_-,N}-DG_{a_+,N}\in B`$. By Claim 1(c), $`D^2(S_uL)=u^2S_u(D^2L)`$. With Claim 6, the constant coefficient of $`DG_{u,N}=N\,D^2L-u^2S_u(D^2L)`$ is $`(N-u^2)\lambda`$. So $`DG_{a_-,N}-DG_{a_+,N}`$ has constant coefficient $`(a_+^2-a_-^2)\lambda`$, where $`a_+^2-a_-^2=\iota((\omega-\bar\omega)(\omega+\bar\omega))=\iota(i\sqrt d)`$. Claim 5(c) gives $`|\iota(i\sqrt d)\lambda|\le1`$. $`\square`$

**Conclusion.** The series $`L`$ and the constant $`\lambda=-\iota(\theta''(0))`$ of Claim 6 satisfy $`[X^0]L=[X^1]L=0`$, $`\Theta=\exp(-L)`$ and $`D^2L=\lambda+\Xi`$. Claim 11 gives $`|\iota(i\sqrt d)\lambda|\le1`$. For every $`(a,N)\in\mathcal N_d`$, Claims 9 and 10 give $`\Phi(aX)\in B`$, $`\exp(NL)\Theta(aX)\in B`$ and $`D(NL-L(aX))\in B`$. $`\blacksquare`$

## Formalization

```lean
lemma CMLattice.exists_log_theta {p : ℕ} {d} [Fact p.Prime] [PrimeSevenModEight d] (C :
  CMLattice d) [PadicPlace p] : ∃ L L₂, L.constantCoeff = 0 ∧ coeff 1 L = 0 ∧ taylorVia ιₚ C.θ =
  expSubst (-L) ∧ d⁄dX (d⁄dX L) = .C L₂
  + taylorVia ιₚ C.translatedWp ∧ ‖ιₚ (.I * √d) * L₂‖ ≤ 1 ∧ ∀ x ∈ normPairClosure d, rescale x.1
  (taylorVia ιₚ C.translatedWpDeriv) ∈ C.phiSeriesRing ∧ expSubst (x.2 • L) * rescale x.1
  (taylorVia ιₚ C.θ) ∈ C.phiSeriesRing ∧ d⁄dX (x.2 • L - rescale x.1 L) ∈ C.phiSeriesRing
```
