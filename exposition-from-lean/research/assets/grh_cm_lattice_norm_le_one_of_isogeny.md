---
type: lemma
title: "Multipliers between CM lattices are p-adically integral"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_isogeny_of_mul_mem_lattice, grh_monomial_section_mem, grh_comp_mul_mem_sections, grh_norm_monomial_section_le, grh_norm_translate_le_naive_height_pow, grh_sections_le_span_monomial_section, grh_phi_theta_cube_spec, grh_theta_eq_zero_iff, grh_norm_disc_eq_one, lib_weierstrass_parametrization, lib_weierstrass_wp_prime_zeros, lib_weierstrass_second_order_equation, lib_weierstrass_differential_equation]
uses_definitions: [grh_cm_lattice, grh_is_isogeny, grh_cm_lattice_sections, grh_monomial_section, grh_naive_height, grh_cm_lattice_theta, grh_translated_wp, grh_translated_wp_deriv, grh_phi_theta_cube, lib_normalized_sigma_function]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.norm_le_one_of_isogeny"
  module: "Lib.CM.LocalHeight.IsogenyIntegrality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IsogenyIntegrality.lean"
  lines: "163-165"
---

## Statement

Let $`d`$ be a prime with $`d\equiv7\pmod 8`$, let $`p`$ be a prime, and let $`\iota_p\colon\mathbb C\to\mathbb C_p`$ be a ring homomorphism. Let $`C`$ and $`C'`$ be [CM lattices](../definitions/grh_cm_lattice.md) for $`d`$, with period lattices $`\Lambda_C`$ and $`\Lambda_{C'}`$, and let $`a\in\mathbb C`$ satisfy $`ax\in\Lambda_{C'}`$ for every $`x\in\Lambda_C`$. Then

```math
|\iota_p(a)|_p\le1 .
```

## Proof

**Notation.** Write $`\iota=\iota_p`$ and $`v(c)=|\iota(c)|_p`$ for $`c\in\mathbb C`$. Since $`\mathbb C`$ is a field and $`\iota`$ is a unital ring homomorphism, $`\iota`$ is injective. Hence $`v(c)=0`$ only for $`c=0`$. Moreover $`v`$ is multiplicative and ultrametric, $`v(c+c')\le\max(v(c),v(c'))`$, with equality when $`v(c)\ne v(c')`$, and $`v(n)=|n|_p\le1`$ for every $`n\in\mathbb Z`$. For a CM lattice $`D\in\{C,C'\}`$, write $`L_D`$ for its period pair, $`\Lambda_D`$ for its lattice, $`t_D,a_{1,D}`$ for its two complex numbers, $`\wp_D`$ and $`g_2(D),g_3(D)`$ for the Weierstrass function and invariants of $`\Lambda_D`$, $`\sigma_D`$ for its [sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md), $`\theta_D`$ for its [theta function](../definitions/grh_cm_lattice_theta.md), $`\xi_D`$ for its [translated Weierstrass function](../definitions/grh_translated_wp.md), $`\eta_D`$ for its [translated Weierstrass derivative](../definitions/grh_translated_wp_deriv.md), $`G_D`$ for its [sigma–theta expression](../definitions/grh_phi_theta_cube.md), $`M^D_{(i,j,k)}=\theta_D^i\sigma_D^{2j}G_D^k`$ for its [monomial sections](../definitions/grh_monomial_section.md), $`\Theta_D(m)`$ for its degree-$`m`$ [sections](../definitions/grh_cm_lattice_sections.md), and $`h_D(w)=\max(v(\sigma_D(w)),v(\theta_D(w)))`$ for its [naive height](../definitions/grh_naive_height.md). Objects of $`C`$ carry no index, and objects of $`C'`$ carry a tilde: $`\Lambda=\Lambda_C`$, $`\tilde\Lambda=\Lambda_{C'}`$, $`t=t_C`$, $`\tilde t=t_{C'}`$, and so on. Recall $`t\notin\Lambda`$, $`2t\in\Lambda`$, $`g_2(C)=12\wp(t)^2-4`$ and $`a_1^2=12\wp(t)`$, and likewise for $`C'`$.

**Step 1 (an isogeny).** By [the existence of a degree](grh_exists_is_isogeny_of_mul_mem_lattice.md), applied to the period pairs $`L_C,L_{C'}`$ and the hypothesis $`a\Lambda\subseteq\tilde\Lambda`$, there is $`N\in\mathbb N`$ such that multiplication by $`a`$ is an [isogeny](../definitions/grh_is_isogeny.md) $`L_C\to L_{C'}`$ of degree $`N`$. That is, $`a\Lambda\subseteq\tilde\Lambda`$ and $`a\bar a\mathrm{area}(L_C)=N\mathrm{area}(L_{C'})`$. Put $`m=3N`$.

**Step 2 (a section of degree $`m`$).** By the definition of monomial sections, $`\tilde M_{(0,0,1)}=\tilde G`$. By [membership of monomial sections](grh_monomial_section_mem.md) for $`C'`$ and the triple $`(0,0,1)`$, of weighted degree $`3`$, we have $`\tilde G\in\Theta_{C'}(3)`$. Define $`f\colon\mathbb C\to\mathbb C`$ by $`f(z)=\tilde G(az)`$. By [composition with an isogeny](grh_comp_mul_mem_sections.md), whose hypotheses are those of Step 1 ($`d`$ prime with $`d\equiv7\pmod8`$), applied with $`k=3`$ and $`g=\tilde G`$, we get $`f\in\Theta_C(3N)=\Theta_C(m)`$.

**Step 3 (height bound).** By [the bound on monomial sections](grh_norm_monomial_section_le.md) for $`C'`$ and the triple $`(0,0,1)`$, $`v(\tilde G(w))\le\tilde h(w)^3`$ for every $`w\in\mathbb C`$. Apply [the height bound for isogeny pull-backs](grh_norm_translate_le_naive_height_pow.md) to $`C,C',a,N`$ from Step 1, to the function $`\tilde G`$ with exponent $`3`$, and to $`y=0`$, $`n=1`$. The conditions $`n\ne0`$ and $`ny=0\in\tilde\Lambda`$ hold. The twisted translate by $`0`$ is $`(\mathrm{sh}^{(3)}_{C',0}\tilde G)(w)=\exp(0)\tilde G(w)=\tilde G(w)`$. So the conclusion reads

```math
v(f(z))\le h(z)^{m}\qquad(z\in\mathbb C).
```

**Step 4 (elementary facts about $`\wp,\xi,\eta,\theta`$).** Let $`D\in\{C,C'\}`$, and drop the index $`D`$ in this step. Put $`b=\wp(t)`$.

*Claim 4.1.* $`\wp`$ and $`\wp'`$ are holomorphic on the open set $`\mathbb C\setminus\Lambda`$. Moreover $`\wp'(t)=0`$, $`\wp''(t)=2`$, and $`g_3=4b^3-g_2b`$.

*Proof.* Holomorphy is part (1) of [the parametrization theorem](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md). Since $`t\notin\Lambda`$ and $`2t\in\Lambda`$, [the zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$ give $`\wp'(t)=0`$. By [the second-order equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_second_order_equation.md) and $`g_2=12b^2-4`$, we get $`\wp''(t)=6b^2-g_2/2=6b^2-6b^2+2=2`$. By [the differential equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_differential_equation.md) at $`t`$, $`0=\wp'(t)^2=4b^3-g_2b-g_3`$. $`\square`$

*Claim 4.2.* On the open set $`U_D=\{z:z+t\notin\Lambda\}`$, which contains $`0`$, the functions $`\xi(z)=\wp(z+t)-b`$ and $`\eta(z)=\tfrac12(\wp'(z+t)-a_1\xi(z))`$ are holomorphic. Moreover $`\xi(0)=0`$, $`\xi'(0)=0`$, $`\eta(0)=0`$ and $`\eta'(0)=1`$.

*Proof.* Holomorphy follows from Claim 4.1, since $`z\mapsto z+t`$ maps $`U_D`$ into $`\mathbb C\setminus\Lambda`$. The set $`U_D`$ is open because $`\Lambda`$ is closed, and $`0\in U_D`$ because $`t\notin\Lambda`$. Next, $`\xi(0)=b-b=0`$ and $`\xi'(0)=\wp'(t)=0`$. Then $`\eta(0)=\tfrac12(\wp'(t)-a_1\cdot0)=0`$ and $`\eta'(0)=\tfrac12(\wp''(t)-a_1\xi'(0))=\tfrac12\cdot2=1`$. $`\square`$

*Claim 4.3.* $`\theta`$ is entire and $`\theta(0)=1`$.

*Proof.* By definition $`\theta(z)=F(z)/F(0)`$ with $`F(z)=\exp(-\tfrac{\pi}{A}(z\bar t+\tfrac{|t|^2}2))\sigma(z+t)`$, which is entire because $`\sigma`$ is entire. If $`F(0)=0`$, the convention $`u/0=0`$ would give $`\theta\equiv0`$. But $`0+t\notin\Lambda`$, so $`\theta(0)\ne0`$ by [the zeros](grh_theta_eq_zero_iff.md) of $`\theta`$. Hence $`F(0)\ne0`$, $`\theta=F/F(0)`$ is entire, and $`\theta(0)=1`$. $`\square`$

**Step 5 (decomposition of $`f`$).** By [the spanning lemma](grh_sections_le_span_monomial_section.md), $`f\in\Theta_C(m)`$ is a finite complex linear combination

```math
f=\sum_{(i,j,k)\in S}\lambda_{ijk}\,\theta^i\sigma^{2j}G^k,
```

with $`S\subseteq\mathbb N^3`$ finite, each $`(i,j,k)\in S`$ satisfying $`k\le1`$ and $`i+2j+3k=m`$, and $`\lambda_{ijk}\in\mathbb C`$. Define polynomials $`R_0,R_1\in\mathbb C[X]`$ by $`R_k(X)=\sum_{(i,j,k)\in S}\lambda_{ijk}X^j`$ for $`k=0,1`$. Let $`z\in\mathbb C`$ with $`z+t\notin\Lambda`$. [The sigma–theta identities](grh_phi_theta_cube_spec.md) give $`\sigma(z)^2=\xi(z)\theta(z)^2`$ and $`G(z)=\eta(z)\theta(z)^3`$. Hence $`\theta(z)^i\sigma(z)^{2j}G(z)^k=\theta(z)^{i+2j+3k}\xi(z)^j\eta(z)^k=\theta(z)^m\xi(z)^j\eta(z)^k`$ for $`k\in\{0,1\}`$, so

```math
f(z)=\theta(z)^m\bigl(R_0(\xi(z))+\eta(z)R_1(\xi(z))\bigr)\qquad(z+t\notin\Lambda).\qquad\text{(E)}
```

**Step 6 ($`a=R_1(0)`$).** Let $`U=\{z\in\mathbb C:z+t\notin\Lambda,\ az+\tilde t\notin\tilde\Lambda\}`$. It is open because $`\Lambda`$ and $`\tilde\Lambda`$ are closed, and $`0\in U`$ because $`t\notin\Lambda`$ and $`\tilde t\notin\tilde\Lambda`$. Put $`g(z)=R_0(\xi(z))+\eta(z)R_1(\xi(z))`$, which is holomorphic on $`U`$ by Claim 4.2. For $`z\in U`$, (E) gives $`f(z)=\theta(z)^mg(z)`$. The sigma–theta identities for $`C'`$ at the point $`az`$, which satisfies $`az+\tilde t\notin\tilde\Lambda`$, give $`f(z)=\tilde G(az)=\tilde\eta(az)\tilde\theta(az)^3`$. Hence

```math
\theta(z)^m g(z)=\tilde\theta(az)^3\,\tilde\eta(az)\qquad(z\in U),
```

and both sides are holomorphic on $`U`$ by Claims 4.2 and 4.3. Evaluating at $`z=0`$ and using $`\theta(0)=\tilde\theta(0)=1`$ and $`\tilde\eta(0)=0`$ gives $`g(0)=0`$. Differentiating at $`z=0`$ gives

```math
(\theta^m)'(0)\,g(0)+\theta(0)^mg'(0)=a\bigl(3\tilde\theta(0)^2\tilde\theta'(0)\tilde\eta(0)+\tilde\theta(0)^3\tilde\eta'(0)\bigr).
```

The left side equals $`g'(0)`$, because $`g(0)=0`$ and $`\theta(0)=1`$; this also covers $`m=0`$. The right side equals $`a`$, because $`\tilde\eta(0)=0`$, $`\tilde\theta(0)=1`$ and $`\tilde\eta'(0)=1`$. Finally, $`g'(z)=R_0'(\xi(z))\xi'(z)+\eta'(z)R_1(\xi(z))+\eta(z)R_1'(\xi(z))\xi'(z)`$. With $`\xi(0)=\xi'(0)=\eta(0)=0`$ and $`\eta'(0)=1`$ this gives $`g'(0)=R_1(0)`$. Therefore

```math
a=R_1(0),
```

the constant coefficient of $`R_1`$. It remains to show $`v(R_1(0))\le1`$.

**Step 7 (a point where the polynomials attain their coefficient size).** Let $`Q(X)=4X^3+a_1^2X^2+4X\in\mathbb C[X]`$.

*Claim 7.* There is $`x\in\mathbb C`$ with $`v(x)\le1`$ such that $`v(c)\le v(P(x))`$ for every $`P\in\{R_1,Q\}`$ and every coefficient $`c`$ of $`P`$.

*Proof.* Let $`\mathcal O=\{c\in\mathbb C:v(c)\le1\}`$ and $`\mathfrak m=\{c:v(c)<1\}`$. By the properties of $`v`$, $`\mathcal O`$ is a subring of $`\mathbb C`$ and $`\mathfrak m`$ is an ideal of it. An element $`u`$ with $`v(u)=1`$ has $`v(u^{-1})=1`$, so it is a unit of $`\mathcal O`$. Hence $`\mathfrak m`$ is the unique maximal ideal, and $`k=\mathcal O/\mathfrak m`$ is a field. Write $`c\mapsto\bar c`$ for the reduction map.

First, $`k`$ is algebraically closed. Let $`\bar P\in k[X]`$ be monic of degree $`n\ge1`$, and lift its coefficients to obtain a monic $`P=X^n+\sum_{i< n}c_iX^i\in\mathcal O[X]`$. Since $`\mathbb C`$ is algebraically closed, $`P`$ has a root $`r\in\mathbb C`$. If $`v(r)>1`$, then $`v(c_ir^i)\le v(r)^i< v(r)^n`$ for every $`i< n`$. By the strict ultrametric inequality $`v(P(r))=v(r)^n>0`$, which contradicts $`P(r)=0`$. So $`r\in\mathcal O`$ and $`\bar P(\bar r)=0`$. An algebraically closed field is infinite: if its elements were $`e_1,\dots,e_q`$, the polynomial $`1+\prod_l(X-e_l)`$ would have no root. So $`k`$ is infinite.

Let $`\mathcal P`$ be the set of nonzero polynomials among $`R_1,Q`$; it contains $`Q`$. For $`P\in\mathcal P`$, choose a coefficient $`c_P`$ of maximal value $`v(c_P)>0`$. Then $`P^\ast=c_P^{-1}P`$ has all coefficients in $`\mathcal O`$, and one of them equals $`1`$, so its reduction $`\bar P^\ast\in k[X]`$ is nonzero. The product $`\prod_{P\in\mathcal P}\bar P^\ast`$ is a nonzero polynomial over the field $`k`$, so it has finitely many roots. Since $`k`$ is infinite, some $`\bar x\in k`$ is not a root. Lift $`\bar x`$ to $`x\in\mathcal O`$. For $`P\in\mathcal P`$ we have $`P^\ast(x)\in\mathcal O`$ and $`\overline{P^\ast(x)}=\bar P^\ast(\bar x)\ne0`$, so $`v(P^\ast(x))=1`$. Hence $`v(P(x))=v(c_P)\ge v(c)`$ for every coefficient $`c`$ of $`P`$. If $`R_1=0`$, its coefficients are $`0`$ and the inequality for $`R_1`$ is trivial. $`\square`$

**Step 8 ($`v(Q(x))\ge1`$).** Suppose $`v(Q(x))<1`$. By Claim 7 applied to the coefficients $`4`$ (of $`X^1`$) and $`a_1^2`$ (of $`X^2`$), $`v(4)<1`$ and $`v(a_1^2)<1`$. Then $`\iota(a_1)^4-64=\iota(a_1^2)^2-16\,\iota(4)`$, where $`v(a_1^2)^2<1`$ and $`|16|_p\,v(4)<1`$. The ultrametric inequality gives $`|\iota(a_1)^4-64|_p<1`$, which contradicts [the unit discriminant](grh_norm_disc_eq_one.md) ($`d`$ prime with $`d\equiv7\pmod 8`$, $`p`$ prime): $`|\iota(a_1)^4-64|_p=1`$. Hence $`v(Q(x))\ge1`$. Since $`\mathbb C`$ is algebraically closed, choose $`y\in\mathbb C`$ with $`y^2=Q(x)`$. Then $`v(y)^2=v(Q(x))\ge1`$, so $`v(y)\ge1`$, and in particular $`y\ne0`$.

**Step 9 (two points with the same $`\xi`$).** Put $`b=\wp(t)`$. By $`g_2=12b^2-4`$, $`a_1^2=12b`$ and $`g_3=4b^3-g_2b`$ (Claim 4.1),

```math
4(x+b)^3-g_2(x+b)-g_3=4x^3+12bx^2+(12b^2-g_2)x=4x^3+a_1^2x^2+4x=Q(x)=y^2 .
```

By part (2) of [the parametrization theorem](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md), there is $`w\in\mathbb C\setminus\Lambda`$ with $`\wp(w)=x+b`$ and $`\wp'(w)=y`$. Put $`z=w-t`$. Then $`z+t=w\notin\Lambda`$. Also $`-z+t=2t-w\notin\Lambda`$, since $`2t\in\Lambda`$ and $`w\notin\Lambda`$. Periodicity and evenness of $`\wp`$ (part (1) of the parametrization theorem), together with periodicity and oddness of $`\wp'`$ ([the zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$), give $`\wp(2t-w)=\wp(-w)=\wp(w)`$ and $`\wp'(2t-w)=\wp'(-w)=-y`$. Therefore

```math
\xi(z)=\xi(-z)=x,\qquad \eta(z)=\frac{y-a_1x}{2},\qquad \eta(-z)=\frac{-y-a_1x}{2},\qquad \eta(z)-\eta(-z)=y .
```

**Step 10 ($`v(R_1(x))\le1`$).** Let $`u\in\{z,-z\}`$, so $`u+t\notin\Lambda`$. By [the zeros](grh_theta_eq_zero_iff.md) of $`\theta`$, $`\theta(u)\ne0`$, so $`v(\theta(u))>0`$. The sigma–theta identity $`\sigma(u)^2=\xi(u)\theta(u)^2=x\theta(u)^2`$ and $`v(x)\le1`$ give $`v(\sigma(u))\le v(\theta(u))`$, so $`h(u)=v(\theta(u))`$. By (E) and Step 3,

```math
v(\theta(u))^m\,v\bigl(R_0(x)+\eta(u)R_1(x)\bigr)=v(f(u))\le h(u)^m=v(\theta(u))^m .
```

Dividing by $`v(\theta(u))^m>0`$ gives $`v(R_0(x)+\eta(u)R_1(x))\le1`$ for $`u=z`$ and for $`u=-z`$. Subtracting the two expressions gives $`(\eta(z)-\eta(-z))R_1(x)=yR_1(x)`$, so $`v(y)v(R_1(x))\le1`$ by the ultrametric inequality. Since $`v(y)\ge1`$, we get $`v(R_1(x))\le1`$.

**Step 11 (conclusion).** By Step 6, $`a=R_1(0)`$ is a coefficient of $`R_1`$. By Claim 7 and Step 10,

```math
|\iota_p(a)|_p=v(R_1(0))\le v(R_1(x))\le1 .
```

(If $`a=0`$, the bound is also immediate.) $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/LocalHeight/IsogenyIntegrality.lean#L163-L165)

```lean
lemma CMLattice.norm_le_one_of_isogeny {C' a} (h : ∀ x ∈ C.Λ, a * x ∈ @Λ d C') : ‖ιₚ a‖ ≤ 1 := by
```
