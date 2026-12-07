---
type: lemma
title: "The translated Weierstrass series is an integral series in the formal parameter"
status: draft
source:
  kind: note
depends_on: [grh_weierstrass_equation, grh_norm_a1_le_one, lib_weierstrass_parametrization]
uses_definitions: [grh_cm_lattice, grh_translated_wp, grh_translated_wp_deriv]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.taylorVia_translatedWp_mem_phiSeriesRing"
  module: "Lib.CM.LocalHeight.IntegralParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IntegralParameter.lean"
  lines: "293-298"
---

## Statement

Let $`d`$ be a prime with $`d\equiv7\pmod 8`$, let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$ with [translated Weierstrass function](../definitions/grh_translated_wp.md) $`\xi_C`$ and [translated Weierstrass derivative](../definitions/grh_translated_wp_deriv.md) $`\eta_C`$. Let $`p`$ be a prime, $`\iota_p\colon\mathbb C\to\mathbb C_p`$ a ring homomorphism (a $`p`$-adic place), and $`\mathfrak o\subseteq\mathbb C_p`$ the valuation ring. For $`f\colon\mathbb C\to\mathbb C`$ let $`T(f)\in\mathbb C_p[[X]]`$ be its Taylor series at $`0`$ read through $`\iota_p`$, $`[X^n]T(f)=\iota_p(f^{(n)}(0)/n!)`$; put $`\Xi=T(\xi_C)`$ and $`\Phi=T(\eta_C)`$, a series with constant coefficient $`0`$, and let $`B=\mathfrak o[[\Phi]]=\{g(\Phi):g\in\mathfrak o[[X]]\}`$. Then

```math
\Xi\in B .
```

## Proof

Write $`L`$ for the period pair of $`C`$, $`\Lambda`$ for its period lattice, $`t,a_1`$ for its two distinguished numbers, $`\xi=\xi_C`$, $`\eta=\eta_C`$, and $`\alpha=\iota_p(a_1)`$. Recall $`\mathfrak o=\{x\in\mathbb C_p:|x|_p\le1\}`$, a subring of $`\mathbb C_p`$.

**Claim 1 (holomorphy near $`0`$).** The set $`D=\{z\in\mathbb C:z+t\notin\Lambda\}`$ is an open neighbourhood of $`0`$, and $`\xi,\eta`$ are holomorphic on $`D`$.

*Proof.* $`\Lambda`$ is a lattice, hence a closed subset of $`\mathbb C`$, so $`D`$, the preimage of the open set $`\mathbb C\setminus\Lambda`$ under the continuous map $`z\mapsto z+t`$, is open; $`0\in D`$ because $`t\notin\Lambda`$ (an axiom of a CM lattice). By [the Weierstrass parametrization theorem](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md), part 1, $`\wp_L`$ is holomorphic on $`\mathbb C\setminus\Lambda`$; hence so is its derivative $`\wp_L'`$. Therefore $`z\mapsto\wp_L(z+t)`$ and $`z\mapsto\wp_L'(z+t)`$ are holomorphic on $`D`$, and so are $`\xi(z)=\wp_L(z+t)-\wp_L(t)`$ and $`\eta(z)=\tfrac12(\wp_L'(z+t)-a_1\xi(z))`$. $`\square`$

For a function $`f\colon\mathbb C\to\mathbb C`$ that is holomorphic on an open neighbourhood of $`0`$, put $`\tau(f)=\sum_{n\ge0}\frac{f^{(n)}(0)}{n!}X^n\in\mathbb C[[X]]`$. The derivatives $`f^{(n)}(0)`$ depend only on the restriction of $`f`$ to any open neighbourhood of $`0`$. Write $`\iota_*\colon\mathbb C[[X]]\to\mathbb C_p[[X]]`$ for coefficientwise application of $`\iota_p`$; it is a ring homomorphism because $`\iota_p`$ is. By definition $`T(f)=\iota_*(\tau(f))`$.

**Claim 2 ($`\tau`$ is a ring homomorphism).** For $`f,g`$ holomorphic on a common open neighbourhood $`U`$ of $`0`$ and $`c\in\mathbb C`$: $`\tau(f+g)=\tau(f)+\tau(g)`$, $`\tau(c)=c`$, and $`\tau(fg)=\tau(f)\tau(g)`$.

*Proof.* Additivity and constants are clear from linearity of differentiation. For products, the general Leibniz rule $`(fg)^{(n)}=\sum_{k=0}^n\binom nk f^{(k)}g^{(n-k)}`$ on $`U`$ follows by induction on $`n`$ from the product rule together with $`\binom{n}{k-1}+\binom nk=\binom{n+1}k`$. Dividing by $`n!`$ at $`z=0`$ gives $`\frac{(fg)^{(n)}(0)}{n!}=\sum_{k=0}^n\frac{f^{(k)}(0)}{k!}\frac{g^{(n-k)}(0)}{(n-k)!}`$, which is the $`n`$-th coefficient of $`\tau(f)\tau(g)`$. $`\square`$

**Claim 3 (the curve equation for the series, and constant terms).** One has
```math
\Phi^2+\alpha\,\Xi\,\Phi=\Xi^3+\Xi\quad\text{in }\mathbb C_p[[X]],
```
and $`[X^0]\Xi=[X^0]\Phi=0`$.

*Proof.* By [the Weierstrass equation for the translated coordinates](../assets/grh_weierstrass_equation.md), $`\eta(z)^2+a_1\xi(z)\eta(z)=\xi(z)^3+\xi(z)`$ for every $`z\in D`$. So the functions $`F=\eta^2+a_1\xi\eta`$ and $`G=\xi^3+\xi`$, both holomorphic on $`D`$ by Claim 1, coincide on the open neighbourhood $`D`$ of $`0`$; hence all their derivatives at $`0`$ agree and $`\tau(F)=\tau(G)`$. By Claim 2 this reads $`\tau(\eta)^2+a_1\tau(\xi)\tau(\eta)=\tau(\xi)^3+\tau(\xi)`$. Applying the ring homomorphism $`\iota_*`$ (which sends the constant $`a_1`$ to $`\alpha`$) gives the displayed identity. For the constant terms: $`[X^0]\Xi=\iota_p(\xi(0))=\iota_p(\wp_L(t)-\wp_L(t))=0`$. Taking $`z=0\in D`$ in the Weierstrass equation and using $`\xi(0)=0`$ gives $`\eta(0)^2=0`$, so $`\eta(0)=0`$ and $`[X^0]\Phi=\iota_p(\eta(0))=0`$. $`\square`$

**Claim 4 ($`\alpha`$ is integral).** $`\alpha\in\mathfrak o`$.

*Proof.* This is the $`p`$-adic [integrality](../assets/grh_norm_a1_le_one.md) of $`a_1`$: $`|\iota_p(a_1)|_p\le1`$. $`\square`$

**Claim 5 (an integral root of the cubic).** There is $`G=\sum_{n\ge0}g_nX^n\in\mathfrak o[[X]]`$ with $`g_0=0`$ and
```math
G=X^2+\alpha XG-G^3 .
```

*Proof.* Define $`g_n`$ recursively: $`g_0=0`$ and, for $`n\ge1`$,
```math
g_n=\delta_{n,2}+\alpha\,g_{n-1}-\sum_{\substack{i+j+k=n\\ i,j,k\ge1}}g_ig_jg_k ,
```
where $`\delta_{n,2}`$ is $`1`$ for $`n=2`$ and $`0`$ otherwise. This is a valid recursion, since in the sum each index is at most $`n-2`$. By induction each $`g_n\in\mathfrak o`$, because $`\mathfrak o`$ is a subring containing $`\alpha`$ (Claim 4). Now compare coefficients of $`X^n`$ in $`X^2+\alpha XG-G^3`$. They are $`\delta_{n,2}+\alpha g_{n-1}-\sum_{i+j+k=n}g_ig_jg_k`$ for $`n\ge1`$, and $`-g_0^3=0`$ for $`n=0`$. Every term of the cubic sum with an index equal to $`0`$ vanishes because $`g_0=0`$, so the coefficient equals $`g_n`$ for all $`n`$. $`\square`$

**Claim 6 (substitution).** Let $`\Psi\in\mathbb C_p[[X]]`$ have $`[X^0]\Psi=0`$. For $`h=\sum h_nX^n\in\mathfrak o[[X]]`$ put $`h(\Psi)=\sum_{n\ge0}h_n\Psi^n`$, the coefficients $`h_n`$ read in $`\mathbb C_p`$. This is well defined, and $`h\mapsto h(\Psi)`$ is a ring homomorphism $`\mathfrak o[[X]]\to\mathbb C_p[[X]]`$ with $`X\mapsto\Psi`$ and $`[X^0]h(\Psi)=h_0`$.

*Proof.* Since $`\Psi\in X\,\mathbb C_p[[X]]`$, we have $`\Psi^n\in X^n\mathbb C_p[[X]]`$. So the coefficient of $`X^m`$ in $`\sum_nh_n\Psi^n`$ is the finite sum $`\sum_{n\le m}h_n[X^m]\Psi^n`$, and $`[X^0]h(\Psi)=h_0`$. Additivity and $`1\mapsto1`$, $`X\mapsto\Psi`$ are immediate. For multiplicativity fix $`m`$ and work in $`R_m=\mathbb C_p[[X]]/(X^{m+1})`$. There $`\Psi^n\equiv0`$ for $`n>m`$, so for every $`h`$ the image of $`h(\Psi)`$ is the polynomial evaluation $`\sum_{n\le m}h_n\bar\Psi^n=h_{\le m}(\bar\Psi)`$, where $`h_{\le m}`$ is the truncation of $`h`$. The truncations satisfy $`(hk)_{\le m}\equiv h_{\le m}k_{\le m}`$ modulo $`X^{m+1}`$ in $`\mathfrak o[X]`$. Polynomial evaluation at $`\bar\Psi`$ is multiplicative and kills $`X^{m+1}`$ because $`\bar\Psi^{m+1}=0`$. Hence $`(hk)(\Psi)\equiv h(\Psi)k(\Psi)`$ modulo $`X^{m+1}`$ for every $`m`$, that is, $`(hk)(\Psi)=h(\Psi)k(\Psi)`$. $`\square`$

**Claim 7 (units).** A series $`V\in\mathbb C_p[[X]]`$ with $`[X^0]V=1`$ is a unit.

*Proof.* Write $`V=\sum v_nX^n`$ with $`v_0=1`$. Define $`w_0=1`$ and $`w_n=-\sum_{k=1}^nv_kw_{n-k}`$ for $`n\ge1`$. Then $`W=\sum w_nX^n`$ satisfies $`VW=1`$ coefficientwise. $`\square`$

**Conclusion.** By Claim 3, $`\Phi`$ has zero constant term, so Claim 6 applies with $`\Psi=\Phi`$. Put $`U=G(\Phi)\in B`$, with $`G`$ from Claim 5. Then $`[X^0]U=g_0=0`$. Applying the ring homomorphism of Claim 6 to the identity of Claim 5 (the constant $`\alpha\in\mathfrak o`$ goes to $`\alpha`$ and $`X`$ to $`\Phi`$) gives
```math
U=\Phi^2+\alpha\Phi U-U^3 .
```
The identity of Claim 3 rearranges to $`\Xi=\Phi^2+\alpha\Phi\,\Xi-\Xi^3`$. Subtracting the two and factoring $`U^3-\Xi^3=(U-\Xi)(U^2+U\Xi+\Xi^2)`$ yields
```math
(U-\Xi)\bigl(1-\alpha\Phi+U^2+U\Xi+\Xi^2\bigr)=0 .
```
The second factor has constant coefficient $`1`$, because $`\Phi`$, $`U`$ and $`\Xi`$ all have constant coefficient $`0`$ (Claims 3 and 6). By Claim 7 it is a unit, so $`U-\Xi=0`$. Hence $`\Xi=G(\Phi)`$ with $`G\in\mathfrak o[[X]]`$, that is, $`\Xi\in B`$. $`\blacksquare`$

*Remark on the Lean route.* The Lean proof gets the root $`G`$ from the Henselian property of $`\mathfrak o[[X]]`$ for the ideal $`(X)`$, applied to the monic cubic $`Y^3+(1-\alpha X)Y-X^2`$, whose reduction $`Y^3+Y`$ has the simple root $`0`$. It then concludes with the uniqueness of roots in the local ring $`\mathbb C_p[[X]]`$ whose difference is a non-unit. Claim 5 is that Hensel lift written out as an explicit coefficient recursion, and Claim 7 together with the factorization is the uniqueness step.

## Formalization

```lean
lemma CMLattice.taylorVia_translatedWp_mem_phiSeriesRing : taylorVia ιₚ C.translatedWp ∈
  C.phiSeriesRing
```
