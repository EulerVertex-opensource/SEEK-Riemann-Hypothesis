---
type: lemma
title: "Integral factorization of a rescaled torsion translate of CM theta"
status: draft
source:
  kind: note
depends_on: [grh_comp_mul_mem_sections, grh_theta_mem, grh_norm_translate_le_naive_height_pow, grh_sections_le_span_monomial_section, grh_phi_theta_cube_spec, grh_theta_eq_zero_iff, grh_norm_disc_eq_one, grh_naive_height_spec, grh_taylor_via_translated_wp_mem_phi_series_ring, lib_weierstrass_parametrization, lib_weierstrass_wp_prime_zeros, lib_weierstrass_differential_equation]
uses_definitions: [grh_cm_lattice, grh_cm_lattice_theta, grh_twisted_translate, grh_translated_wp_deriv, grh_is_isogeny, grh_translated_wp, grh_cm_lattice_sections, grh_multiplier, grh_monomial_section, grh_phi_theta_cube, grh_naive_height, lib_normalized_sigma_function]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.rescale_translate_eq_theta_pow_mul"
  module: "Lib.CM.LocalHeight.IsogenyIntegrality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IsogenyIntegrality.lean"
  lines: "140-145"
---

## Statement

Let $`d`$ be a prime with $`d\equiv7\pmod 8`$, let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$ with period pair $`L_C`$, period lattice $`\Lambda_C`$, theta function $`\theta_C`$ ([normalized twisted sigma translate](../definitions/grh_cm_lattice_theta.md)) and [translated Weierstrass derivative](../definitions/grh_translated_wp_deriv.md) $`\eta_C`$. Let $`p`$ be a prime, $`\iota_p\colon\mathbb C\to\mathbb C_p`$ a ring homomorphism (a $`p`$-adic place), and $`\mathfrak o\subseteq\mathbb C_p`$ the valuation ring. For $`f\colon\mathbb C\to\mathbb C`$ let $`T(f)\in\mathbb C_p[[X]]`$ be its Taylor series at $`0`$ read through $`\iota_p`$, $`[X^n]T(f)=\iota_p(f^{(n)}(0)/n!)`$; put $`\Theta=T(\theta_C)`$ and $`\Phi=T(\eta_C)`$, a series with constant coefficient $`0`$, and let $`B=\mathfrak o[[\Phi]]=\{g(\Phi):g\in\mathfrak o[[X]]\}`$. For $`a\in\mathbb C_p`$ and $`f\in\mathbb C_p[[X]]`$ write $`f(aX)=\sum_na^n[X^n]f\,X^n`$.

Let $`\delta,y\in\mathbb C`$ and $`N\in\mathbb N`$ be such that multiplication by $`\bar\delta`$ is an [isogeny](../definitions/grh_is_isogeny.md) $`L_C\to L_C`$ of degree $`N`$, $`\delta\ne0`$, and $`\delta y\in\Lambda_C`$. Then there is $`u\in B`$ with

```math
T\bigl(\mathrm{sh}^{(1)}_y\theta_C\bigr)\bigl(\iota_p(\bar\delta)X\bigr)=\Theta^N\,u ,
```

where $`\mathrm{sh}^{(1)}_y`$ is the [twisted translate](../definitions/grh_twisted_translate.md).

## Proof

**Notation.** Write $`\iota=\iota_p`$, $`|\cdot|`$ for the norm of $`\mathbb C_p`$, and $`v(c)=|\iota(c)|`$ for $`c\in\mathbb C`$. Since $`\mathbb C`$ is a field and $`\iota`$ is a unital ring homomorphism, $`\iota`$ is injective, so $`v(c)=0`$ only for $`c=0`$. The function $`v`$ is multiplicative and ultrametric, $`v(c+c')\le\max(v(c),v(c'))`$, and $`v(n)=|n|\le1`$ for $`n\in\mathbb Z`$. Let $`L`$ be the period pair of $`C`$, with periods $`\omega_1,\omega_2`$ (linearly independent over $`\mathbb R`$), period lattice $`\Lambda=\Lambda_C=\mathbb Z\omega_1+\mathbb Z\omega_2`$, area $`A=|\mathrm{Im}(\bar\omega_1\omega_2)|`$, Weierstrass function $`\wp=\wp_L`$ and invariants $`g_2,g_3`$. Let $`t`$ and $`a_1`$ be the data of $`C`$, so that $`2t\in\Lambda`$, $`t\notin\Lambda`$, $`g_2=12\wp(t)^2-4`$ and $`a_1^2=12\wp(t)`$. Put $`b=\wp(t)`$ and $`H(u,z)=\frac\pi A\bar uz`$. Write $`\sigma`$ for the [normalized sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) of $`L`$, $`\theta=\theta_C`$, $`\xi=\xi_C`$ for the [translated Weierstrass function](../definitions/grh_translated_wp.md), $`\eta=\eta_C`$, $`G=G_C`$ for the [sigma–theta expression](../definitions/grh_phi_theta_cube.md), $`\chi=\chi_C`$ for the [multiplier](../definitions/grh_multiplier.md), $`\Theta_C(m)`$ for the space of degree-$`m`$ [sections](../definitions/grh_cm_lattice_sections.md), and $`h(w)=\max(v(\sigma(w)),v(\theta(w)))`$ for the [naive height](../definitions/grh_naive_height.md). By the definition of the [twisted translate](../definitions/grh_twisted_translate.md), $`(\mathrm{sh}^{(1)}_yf)(z)=e^{-H(y,z)-H(y,y)/2}f(z+y)`$. Let $`U=\{z\in\mathbb C:z+t\notin\Lambda\}`$. It is open because $`\Lambda`$ is discrete and closed, and $`0\in U`$ because $`t\notin\Lambda`$. For $`F\in\mathbb C_p[[X]]`$ write $`F_n=[X^n]F`$, and put $`\Xi=T(\xi)`$.

**Claim 1 (arithmetic of the isogeny).** (a) $`A>0`$. (b) $`\delta\bar\delta=N`$ in $`\mathbb C`$, and $`N\ne0`$. (c) $`Ny\in\Lambda`$. (d) For $`\ell,w\in\Lambda`$, $`\mathrm{Im}(\bar\ell w)\in A\mathbb Z`$.

*Proof.* (a) If $`\mathrm{Im}(\bar\omega_1\omega_2)=0`$, then $`r=\bar\omega_1\omega_2\in\mathbb R`$. Since $`\omega_1\ne0`$ by linear independence, $`\omega_2=(r/|\omega_1|^2)\,\omega_1`$ is a real multiple of $`\omega_1`$, which contradicts linear independence. (b) By the definition of an [isogeny](../definitions/grh_is_isogeny.md), multiplication by $`\bar\delta`$ maps $`\Lambda`$ into $`\Lambda`$ and $`\bar\delta\delta A=NA`$ in $`\mathbb C`$. Cancelling $`A\ne0`$ gives $`\delta\bar\delta=N`$. Since $`\delta\ne0`$, $`N=|\delta|^2\ne0`$. (c) $`Ny=\bar\delta(\delta y)`$ with $`\delta y\in\Lambda`$, and $`\bar\delta\Lambda\subseteq\Lambda`$. (d) Write $`\ell=a\omega_1+b'\omega_2`$ and $`w=c\omega_1+d'\omega_2`$ with $`a,b',c,d'\in\mathbb Z`$. Then $`\bar\ell w=ac|\omega_1|^2+b'd'|\omega_2|^2+ad'\,\bar\omega_1\omega_2+b'c\,\overline{\bar\omega_1\omega_2}`$. Its imaginary part is $`(ad'-b'c)\mathrm{Im}(\bar\omega_1\omega_2)=\pm(ad'-b'c)A`$. $`\square`$

**Claim 2 (the pulled-back translate is a section of degree $`N`$).** Put $`g=\mathrm{sh}^{(1)}_y\theta`$ and $`F(z)=g(\bar\delta z)`$. Then $`F\in\Theta_C(N)`$.

*Proof.* By [membership](grh_theta_mem.md) of $`\theta`$ in degree one, $`\theta\in\Theta_C(1)`$, and in particular $`\theta`$ is entire. Apply [pull-back of sections under multiplication](grh_comp_mul_mem_sections.md) with $`C'=C`$, $`a=\bar\delta`$, the degree $`N`$, $`k=1`$ and the section $`\theta`$. Its hypotheses are the two isogeny conditions. So $`F_0(z)=\theta(\bar\delta z)`$ lies in $`\Theta_C(N)`$, which means that for all $`\ell\in\Lambda`$ and $`z\in\mathbb C`$,

```math
F_0(z+\ell)=\chi(\ell)^N\exp\!\bigl(NH(\ell,z)+\tfrac N2H(\ell,\ell)\bigr)F_0(z).
```

Put $`a=y/\bar\delta`$, which is defined because $`\delta\ne0`$. Then $`\bar\delta(z+a)=\bar\delta z+y`$, so

```math
F(z)=\exp\!\bigl(-H(y,\bar\delta z)-\tfrac12H(y,y)\bigr)F_0(z+a).
```

Hence $`F`$ is entire, as a product of an exponential of an affine function and an entire function. Fix $`\ell\in\Lambda`$ and $`z\in\mathbb C`$. Since $`H`$ is additive in its second argument,

```math
\begin{aligned}
F(z+\ell)&=\exp\!\bigl(-H(y,\bar\delta z)-H(y,\bar\delta\ell)-\tfrac12H(y,y)\bigr)F_0(z+a+\ell)\\
&=\chi(\ell)^N\exp\!\bigl(NH(\ell,z)+\tfrac N2H(\ell,\ell)\bigr)\exp\!\bigl(NH(\ell,a)-H(y,\bar\delta\ell)\bigr)F(z).
\end{aligned}
```

Put $`w=\delta y\in\Lambda`$. By Claim 1(b), $`Na=\delta\bar\delta y/\bar\delta=w`$. So $`NH(\ell,a)=\frac\pi A\bar\ell w`$ and $`H(y,\bar\delta\ell)=\frac\pi A\bar y\bar\delta\ell=\frac\pi A\bar w\ell`$. The last exponent is therefore

```math
\frac\pi A\bigl(\bar\ell w-\overline{\bar\ell w}\bigr)=\frac{2\pi i}{A}\mathrm{Im}(\bar\ell w),
```

which lies in $`2\pi i\mathbb Z`$ by Claim 1(d). So the extra factor is $`1`$, and $`F`$ satisfies the transformation law of $`\Theta_C(N)`$. $`\square`$

**Claim 3 (height bound).** For every $`z\in\mathbb C`$, $`v(F(z))\le h(z)^N`$.

*Proof.* Apply [Tate's height bound for torsion translates](grh_norm_translate_le_naive_height_pow.md) with $`C'=C`$, $`a=\bar\delta`$, the degree $`N`$, the function $`\theta`$, $`m=1`$, the point $`y`$ and $`n=N`$. Its hypotheses hold. The lattice and area conditions are the isogeny hypothesis. Next, $`n=N\ne0`$ and $`Ny\in\Lambda`$ by Claim 1(b),(c). Finally, $`v(\theta(w))\le h(w)=h(w)^1`$ for all $`w`$, by the definition of $`h`$. Its conclusion is $`v\bigl((\mathrm{sh}^{(1)}_y\theta)(\bar\delta z)\bigr)\le h(z)^{1\cdot N}`$, that is, $`v(F(z))\le h(z)^N`$. $`\square`$

**Claim 4 (integrality principle).** Let $`m\in\mathbb N`$ and $`f\in\Theta_C(m)`$ with $`v(f(z))\le h(z)^m`$ for every $`z\in\mathbb C`$. Then $`T(f)=\Theta^mu`$ for some $`u\in B`$.

*Proof.* *Step 4.0 (preliminaries).*

(i) *Weierstrass facts.* By part (1) of [the parametrization theorem](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md), $`\wp`$ is holomorphic on $`\mathbb C\setminus\Lambda`$, even, and $`\Lambda`$-periodic. Hence so is $`\wp'`$, which is odd ([zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$). Since $`t\notin\Lambda`$ and $`2t\in\Lambda`$, the same result gives $`\wp'(t)=0`$. By [the differential equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_differential_equation.md) at $`t`$, $`0=4b^3-g_2b-g_3`$, so $`g_3=4b^3-g_2b`$. Since $`z\mapsto z+t`$ maps $`U`$ into $`\mathbb C\setminus\Lambda`$, the functions $`\xi(z)=\wp(z+t)-b`$ and $`\eta(z)=\frac12(\wp'(z+t)-a_1\xi(z))`$ are holomorphic on $`U`$. Also $`\xi(0)=0`$ and $`\eta(0)=\frac12\wp'(t)=0`$, so $`\Xi_0=\Phi_0=0`$.

(ii) *Taylor calculus.* For $`f_1`$ holomorphic on a neighbourhood of $`0`$, $`T(f_1)`$ is defined by $`T(f_1)_n=\iota(f_1^{(n)}(0)/n!)`$. It depends only on the restriction of $`f_1`$ to a neighbourhood of $`0`$, because derivatives at $`0`$ are local. The map $`T`$ is additive and multiplicative, and $`T(c)=\iota(c)`$ for constants. This follows from the Leibniz formula $`(f_1f_2)^{(n)}(0)/n!=\sum_{i+j=n}\frac{f_1^{(i)}(0)}{i!}\frac{f_2^{(j)}(0)}{j!}`$, because applying $`\iota`$ coefficientwise is a ring homomorphism $`\mathbb C[[X]]\to\mathbb C_p[[X]]`$. Consequently $`T(R\circ f_1)=R^\iota(T(f_1))`$ for every polynomial $`R\in\mathbb C[X]`$, where $`R^\iota`$ is $`R`$ with $`\iota`$ applied to its coefficients.

(iii) *The ring $`B`$.* For $`W\in\mathbb C_p[[X]]`$ with $`W_0=0`$ and $`g_1\in\mathbb C_p[[X]]`$, put $`g_1(W)=\sum_kg_{1,k}W^k`$. Since $`W^k\in X^k\mathbb C_p[[X]]`$, we have $`[X^n]g_1(W)=\sum_{k\le n}g_{1,k}[X^n]W^k`$, a finite sum. The map $`g_1\mapsto g_1(W)`$ is additive, fixes constants and sends $`X`$ to $`W`$. It is multiplicative. For any series $`s\in\mathbb C_p[[X]]`$, write $`s_{\le n}=\sum_{k\le n}s_kX^k`$. Then $`s(W)\equiv s_{\le n}(W)\pmod{X^{n+1}}`$. For any $`q\in\mathbb C_p[[X]]`$, we have $`(g_1q)_{\le n}\equiv g_{1,\le n}q_{\le n}\pmod{X^{n+1}}`$. Evaluation of polynomials at $`W`$ is multiplicative and preserves congruences modulo $`X^{n+1}`$. Hence $`(g_1q)(W)\equiv g_1(W)q(W)\pmod{X^{n+1}}`$ for every $`n`$. The valuation ring $`\mathfrak o`$ is a subring of $`\mathbb C_p`$ by the ultrametric inequality, so $`\mathfrak o[[X]]`$ is a subring of $`\mathbb C_p[[X]]`$. Since $`\Phi_0=0`$, the set $`B`$ is the image of $`\mathfrak o[[X]]`$ under the ring homomorphism $`g_1\mapsto g_1(\Phi)`$. So $`B`$ is a subring of $`\mathbb C_p[[X]]`$ that contains $`\Phi`$ and every constant $`c`$ with $`|c|\le1`$. By [integrality](grh_taylor_via_translated_wp_mem_phi_series_ring.md) of $`\Xi`$, $`\Xi\in B`$.

*Step 4.1 (decomposition).* By [monomial spanning of sections](grh_sections_le_span_monomial_section.md), there are a finite set $`S`$ of triples $`(i,j,k)\in\mathbb N^3`$ with $`k\le1`$ and $`i+2j+3k=m`$, and scalars $`\lambda_{ijk}\in\mathbb C`$, such that $`f=\sum_{(i,j,k)\in S}\lambda_{ijk}\theta^i\sigma^{2j}G^k`$ (the [monomial sections](../definitions/grh_monomial_section.md)). For $`e=0,1`$ put $`R_e(X)=\sum_{(i,j,e)\in S}\lambda_{ije}X^j\in\mathbb C[X]`$. For $`z\in U`$, [the sigma–theta identities](grh_phi_theta_cube_spec.md) give $`\sigma(z)^2=\xi(z)\theta(z)^2`$ and $`G(z)=\eta(z)\theta(z)^3`$. So $`\theta^i\sigma^{2j}G^k=\theta^{i+2j+3k}\xi^j\eta^k=\theta^m\xi^j\eta^k`$ at $`z`$, and

```math
f(z)=\theta(z)^m\bigl(R_0(\xi(z))+\eta(z)R_1(\xi(z))\bigr)\qquad(z\in U).\qquad\text{(E)}
```

*Step 4.2 (a good point).* Let $`\mathcal Q(X)=4X^3+a_1^2X^2+4X`$. We show there is $`x\in\mathbb C`$ with $`v(x)\le1`$ and $`v(e)\le v(P(x))`$ for every $`P\in\{R_0,R_1,\mathcal Q\}`$ and every coefficient $`e`$ of $`P`$. Let $`\mathcal O=\{e\in\mathbb C:v(e)\le1\}`$ and $`\mathfrak m=\{e\in\mathbb C:v(e)<1\}`$. By the ultrametric inequality and multiplicativity, $`\mathcal O`$ is a subring of $`\mathbb C`$ and $`\mathfrak m`$ is an ideal of $`\mathcal O`$. An element $`e\in\mathcal O\setminus\mathfrak m`$ has $`v(e)=1`$, hence $`v(e^{-1})=1`$, so $`e`$ is a unit of $`\mathcal O`$. Thus $`\mathfrak m`$ is the unique maximal ideal, and $`k=\mathcal O/\mathfrak m`$ is a field. We write $`\bar e`$ for the reduction of $`e\in\mathcal O`$. The field $`k`$ is algebraically closed. Indeed, lift a monic $`\bar P\in k[X]`$ of degree $`n\ge1`$ to a monic $`P=X^n+\sum_{i< n}e_iX^i`$ with $`e_i\in\mathcal O`$, and take a root $`r\in\mathbb C`$ of $`P`$. If $`v(r)>1`$, then $`v(e_ir^i)\le v(r)^i< v(r)^n`$ for all $`i< n`$, so $`v(P(r))=v(r)^n\ne0`$, which is absurd. Hence $`r\in\mathcal O`$ and $`\bar P(\bar r)=0`$. An algebraically closed field is infinite: for $`e_1,\dots,e_q\in k`$ with $`q\ge1`$, the polynomial $`1+\prod_l(X-e_l)`$ has a root, and that root differs from every $`e_l`$.

For each nonzero $`P`$ among $`R_0,R_1,\mathcal Q`$, choose a coefficient $`e_P`$ of $`P`$ with maximal value $`v(e_P)`$. Then $`e_P\ne0`$, and $`P^*=e_P^{-1}P\in\mathcal O[X]`$ has a coefficient equal to $`1`$, so its reduction $`\bar P^*\in k[X]`$ is nonzero. The product of these finitely many nonzero reductions is a nonzero polynomial over the field $`k`$. So it has finitely many roots, and since $`k`$ is infinite some $`\bar x\in k`$ is not a root. Lift it to $`x\in\mathcal O`$. For each nonzero $`P`$, $`P^*(x)\in\mathcal O`$ has nonzero reduction $`\bar P^*(\bar x)`$, so $`v(P^*(x))=1`$. Then $`v(P(x))=v(e_P)\ge v(e)`$ for every coefficient $`e`$ of $`P`$. For $`P=0`$ the inequality is trivial.

*Step 4.3 ($`v(\mathcal Q(x))\ge1`$).* Suppose $`v(\mathcal Q(x))<1`$. By Step 4.2 applied to the coefficients $`a_1^2`$ and $`4`$ of $`\mathcal Q`$, $`v(a_1^2)<1`$ and $`v(4)<1`$. Then

```math
\iota(a_1)^4-64=\iota(a_1^2)^2+(-16)\,\iota(4)
```

has norm at most $`\max\bigl(v(a_1^2)^2,|{-16}|\,v(4)\bigr)<1`$. This contradicts [the unit discriminant](grh_norm_disc_eq_one.md), $`|\iota(a_1)^4-64|=1`$. Choose $`y_0\in\mathbb C`$ with $`y_0^2=\mathcal Q(x)`$. Then $`v(y_0)^2=v(\mathcal Q(x))\ge1`$, so $`v(y_0)\ge1`$; in particular $`y_0\ne0`$.

*Step 4.4 (two points).* Using $`g_2=12b^2-4`$, $`a_1^2=12b`$ and $`g_3=4b^3-g_2b`$ from Step 4.0(i),

```math
4(x+b)^3-g_2(x+b)-g_3=4x^3+12bx^2+(12b^2-g_2)x=\mathcal Q(x)=y_0^2.
```

By part (2) of [the parametrization theorem](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md), there is $`w\in\mathbb C\setminus\Lambda`$ with $`\wp(w)=x+b`$ and $`\wp'(w)=y_0`$. Put $`z=w-t`$. Then $`z+t=w\notin\Lambda`$, so $`z\in U`$. Also $`-z+t=2t-w\notin\Lambda`$, since $`2t\in\Lambda`$ and $`w\notin\Lambda`$, so $`-z\in U`$. By periodicity (with $`-w\notin\Lambda`$), evenness of $`\wp`$ and oddness of $`\wp'`$, $`\wp(2t-w)=\wp(-w)=\wp(w)`$ and $`\wp'(2t-w)=\wp'(-w)=-y_0`$. Hence

```math
\xi(z)=\xi(-z)=x,\qquad \eta(z)=\frac{y_0-a_1x}2,\qquad \eta(-z)=\frac{-y_0-a_1x}2,\qquad \eta(z)-\eta(-z)=y_0.
```

*Step 4.5 (integrality of $`R_0`$ and $`R_1`$).* Let $`z'\in\{z,-z\}\subseteq U`$. By [the zeros](grh_theta_eq_zero_iff.md) of $`\theta`$, $`\theta(z')\ne0`$, so $`v(\theta(z'))>0`$. From $`\sigma(z')^2=\xi(z')\theta(z')^2=x\theta(z')^2`$ (Step 4.1) and $`v(x)\le1`$ we get $`v(\sigma(z'))\le v(\theta(z'))`$, hence $`h(z')=v(\theta(z'))`$. By (E) and the hypothesis on $`f`$,

```math
v(\theta(z'))^m\,v\bigl(R_0(x)+\eta(z')R_1(x)\bigr)=v(f(z'))\le v(\theta(z'))^m,
```

so $`v(R_0(x)+\eta(z')R_1(x))\le1`$ for $`z'=z`$ and for $`z'=-z`$. The difference of the two expressions is $`(\eta(z)-\eta(-z))R_1(x)=y_0R_1(x)`$. By the ultrametric inequality, $`v(y_0)v(R_1(x))\le1`$, so $`v(R_1(x))\le1`$ because $`v(y_0)\ge1`$. Next, by [the naive height bounds](grh_naive_height_spec.md), $`v(G(z))\le h(z)^3=v(\theta(z))^3`$. With $`G(z)=\eta(z)\theta(z)^3`$ (Step 4.1), this gives $`v(\eta(z))\le1`$. Therefore $`v(R_0(x))\le\max\bigl(v(R_0(x)+\eta(z)R_1(x)),v(\eta(z))v(R_1(x))\bigr)\le1`$. By Step 4.2, every coefficient $`e`$ of $`R_0`$ or of $`R_1`$ satisfies $`v(e)\le1`$. So $`R_0^\iota`$ and $`R_1^\iota`$ have coefficients in $`\mathfrak o`$.

*Step 4.6 (series).* On the neighbourhood $`U`$ of $`0`$, (E) writes $`f`$ as $`\theta^m\bigl(R_0\circ\xi+\eta\cdot(R_1\circ\xi)\bigr)`$. Here $`\theta`$ is entire (Claim 2) and $`\xi,\eta`$ are holomorphic on $`U`$ (Step 4.0(i)). By Step 4.0(ii),

```math
T(f)=\Theta^m\,u,\qquad u=R_0^\iota(\Xi)+\Phi\,R_1^\iota(\Xi).
```

By Step 4.5 the coefficients of $`R_0^\iota,R_1^\iota`$ lie in $`\mathfrak o`$. Since $`\Xi\in B`$, $`\Phi\in B`$, and $`B`$ is a subring containing those constants (Step 4.0(iii)), we get $`u\in B`$. $`\square`$

**Claim 5 (Taylor series of a rescaled function).** Let $`g_1`$ be entire and $`c\in\mathbb C`$. Then $`T(z\mapsto g_1(cz))=T(g_1)(\iota(c)X)`$.

*Proof.* By the chain rule, the $`n`$-th derivative of $`z\mapsto g_1(cz)`$ at $`0`$ is $`c^ng_1^{(n)}(0)`$. Since $`\iota`$ is a ring homomorphism, the coefficient of $`X^n`$ is $`\iota(c^ng_1^{(n)}(0)/n!)=\iota(c)^n\,T(g_1)_n`$, which is the coefficient of $`X^n`$ in $`T(g_1)(\iota(c)X)`$. $`\square`$

**Conclusion.** By Claims 2 and 3, $`F\in\Theta_C(N)`$ and $`v(F(z))\le h(z)^N`$ for all $`z`$. Claim 4 with $`f=F`$ and $`m=N`$ gives $`u\in B`$ with $`T(F)=\Theta^Nu`$. The function $`g=\mathrm{sh}^{(1)}_y\theta`$ is entire, as the product of $`e^{-H(y,z)-H(y,y)/2}`$ and $`\theta(z+y)`$. So Claim 5 with $`g_1=g`$ and $`c=\bar\delta`$ gives $`T(F)=T(g)(\iota(\bar\delta)X)`$. Hence

```math
T\bigl(\mathrm{sh}^{(1)}_y\theta_C\bigr)\bigl(\iota_p(\bar\delta)X\bigr)=\Theta^N\,u,\qquad u\in B.
```

$`\blacksquare`$

## Formalization

```lean
lemma CMLattice.rescale_translate_eq_theta_pow_mul {δ y N} (h : C.IsIsogeny C.1 (conj δ) N) (h0 :
  δ ≠ 0) (hy : δ * y ∈ C.Λ) : ∃ u ∈ C.phiSeriesRing, (taylorVia ιₚ (C.twistedTranslate 1 y
  C.θ)).rescale (ιₚ (conj δ)) = taylorVia ιₚ C.θ ^ N * u
```
