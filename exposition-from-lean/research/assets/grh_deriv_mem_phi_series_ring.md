---
type: lemma
title: "Integral series in the formal parameter are stable under differentiation"
status: draft
source:
  kind: note
depends_on: [grh_taylor_via_translated_wp_mem_phi_series_ring, grh_norm_a1_le_one, lib_weierstrass_parametrization, lib_weierstrass_second_order_equation, lib_weierstrass_wp_prime_zeros]
uses_definitions: [grh_cm_lattice, grh_translated_wp_deriv, grh_translated_wp]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.deriv_mem_phiSeriesRing"
  module: "Lib.CM.LocalHeight.IntegralParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IntegralParameter.lean"
  lines: "302-306"
---

## Statement

Let $`d`$ be a prime with $`d\equiv7\pmod 8`$, let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$ with [translated Weierstrass derivative](../definitions/grh_translated_wp_deriv.md) $`\eta_C`$. Let $`p`$ be a prime, $`\iota_p\colon\mathbb C\to\mathbb C_p`$ a ring homomorphism (a $`p`$-adic place), and $`\mathfrak o\subseteq\mathbb C_p`$ the valuation ring. Let $`\Phi\in\mathbb C_p[[X]]`$ be the Taylor series of $`\eta_C`$ at $`0`$ read through $`\iota_p`$, $`[X^n]\Phi=\iota_p(\eta_C^{(n)}(0)/n!)`$, a series with constant coefficient $`0`$, and let $`B=\mathfrak o[[\Phi]]=\{g(\Phi):g\in\mathfrak o[[X]]\}`$. Then for every $`f\in\mathbb C_p[[X]]`$,

```math
f\in B\ \Longrightarrow\ \frac{d}{dX}f\in B .
```

## Proof

Throughout, $`D=\frac{d}{dX}`$ is the formal derivative, $`D\bigl(\sum_n c_nX^n\bigr)=\sum_{n\ge0}(n+1)c_{n+1}X^n`$, over any commutative ring. Write $`\Lambda`$ for the period lattice of $`C`$, $`\wp`$ for its Weierstrass function, $`t,a_1`$ for the two numbers of $`C`$, $`\xi=\xi_C`$ for the [translated Weierstrass function](../definitions/grh_translated_wp.md), $`\xi(z)=\wp(z+t)-\wp(t)`$, and $`\eta=\eta_C=\tfrac12(\wp'(z+t)-a_1\xi(z))`$. For a germ $`h`$ holomorphic at $`0`$ (represented by a function holomorphic on an open neighbourhood of $`0`$), put $`T_{\mathbb C}(h)=\sum_n\frac{h^{(n)}(0)}{n!}X^n\in\mathbb C[[X]]`$, and let $`\iota_*\colon\mathbb C[[X]]\to\mathbb C_p[[X]]`$ apply $`\iota_p`$ to every coefficient. As shown in Claim 4(b), $`\xi`$ and $`\eta`$ are holomorphic near $`0`$, so $`\Phi=\iota_*T_{\mathbb C}(\eta)`$ and $`\Xi=\iota_*T_{\mathbb C}(\xi)`$ are well defined.

**Claim 0 (the substitution).** The constant coefficient of $`\Phi`$ is $`\iota_p(\eta(0))=\iota_p(\wp'(t)/2)`$, since $`\xi(0)=0`$. Because $`t+t\in\Lambda`$ and $`t\notin\Lambda`$, the [zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$ give $`\wp'(t)=0`$, so $`\Phi`$ has constant coefficient $`0`$. For $`F\in\mathbb C_p[[X]]`$ with constant coefficient $`0`$ we have $`F^n\in X^n\mathbb C_p[[X]]`$. So for $`G=\sum_n g_nX^n\in\mathbb C_p[[X]]`$ the series $`G(F)=\sum_n g_nF^n`$ is well defined: its coefficient of $`X^N`$ is the finite sum of the $`X^N`$-coefficients of $`g_nF^n`$ over $`n\le N`$. This is the substitution in the definition of $`B`$, applied to $`g\in\mathfrak o[[X]]`$ viewed in $`\mathbb C_p[[X]]`$.

**Claim 1 (truncation).** Fix $`F`$ with constant coefficient $`0`$ and $`N\ge0`$. For $`G\in\mathbb C_p[[X]]`$ put $`G_{\le N}=\sum_{n\le N}g_nX^n`$, a polynomial. For a polynomial $`P`$, $`P(F)`$ is ordinary polynomial evaluation. Then:

- (a) $`G(F)\equiv G_{\le N}(F)\pmod{X^{N+1}}`$;
- (b) if $`X^{N+1}\mid G`$, then $`X^{N+1}\mid G(F)`$.

Proof. $`G(F)-G_{\le N}(F)=\sum_{n>N}g_nF^n`$ and $`F^n\in X^{N+1}\mathbb C_p[[X]]`$ for $`n>N`$. This proves (a). For (b), $`G_{\le N}=0`$, so (b) is a special case of (a).

**Claim 2 (substitution is a ring homomorphism).** For $`F`$ with constant coefficient $`0`$, the map $`G\mapsto G(F)`$ is a ring homomorphism $`\mathbb C_p[[X]]\to\mathbb C_p[[X]]`$. It sends each constant $`c`$ to $`c`$, and $`X`$ to $`F`$.

Proof. Additivity, $`c(F)=c`$ and $`X(F)=F`$ are clear from the definition. For products, fix $`N`$. Since $`(GH)_{\le N}\equiv G_{\le N}H_{\le N}\pmod{X^{N+1}}`$, Claim 1(b), applied to the difference, together with additivity gives $`(GH)_{\le N}(F)\equiv(G_{\le N}H_{\le N})(F)\pmod{X^{N+1}}`$. Evaluation of polynomials at $`F`$ is multiplicative. With Claim 1(a) this gives, modulo $`X^{N+1}`$,

```math
(GH)(F)\equiv(GH)_{\le N}(F)\equiv G_{\le N}(F)\,H_{\le N}(F)\equiv G(F)\,H(F).
```

As $`N`$ is arbitrary, $`(GH)(F)=G(F)H(F)`$.

**Consequences for $`B`$.** The valuation ring $`\mathfrak o=\{x\in\mathbb C_p:|x|\le1\}`$ is a subring of $`\mathbb C_p`$, so $`\mathfrak o[[X]]`$ is a subring of $`\mathbb C_p[[X]]`$. By Claim 2, $`B`$ is its image under a ring homomorphism, so $`B`$ is a subring of $`\mathbb C_p[[X]]`$. It contains every constant $`c`$ with $`|c|\le1`$, as the image of the constant series $`c\in\mathfrak o[[X]]`$. It also contains $`\Phi=X(\Phi)`$.

**Claim 3 (formal chain rule).** For $`F`$ with constant coefficient $`0`$ and $`G\in\mathbb C_p[[X]]`$, $`D(G(F))=(DG)(F)\cdot DF`$.

Proof. First, $`D`$ is a derivation. For arbitrary series $`A=\sum_{i\ge0}a_iX^i`$ and $`W=\sum_{j\ge0}w_jX^j`$ in $`\mathbb C_p[[X]]`$, we have $`D(AW)=D(A)W+AD(W)`$. Indeed, the $`X^N`$-coefficient of $`D(AW)`$ is $`(N+1)\sum_{i+j=N+1}a_iw_j=\sum_{i+j=N+1}(i+j)a_iw_j`$. Splitting $`(i+j)a_iw_j=ia_iw_j+ja_iw_j`$ gives the $`X^N`$-coefficients of $`D(A)W`$ and $`AD(W)`$. By induction on $`n`$, $`D(F^n)=nF^{n-1}DF`$ for $`n\ge1`$, and $`D(F^0)=0`$. By linearity the claim holds for every polynomial $`G`$.

For general $`G`$ fix $`N`$. The $`X^N`$-coefficient of $`D(A)`$ is $`(N+1)`$ times the $`X^{N+1}`$-coefficient of $`A`$, so it depends only on $`A`$ modulo $`X^{N+2}`$. By Claim 1(a), $`G(F)\equiv G_{\le N+1}(F)\pmod{X^{N+2}}`$, hence

```math
[X^N]\,D(G(F))=[X^N]\,D(G_{\le N+1}(F))=[X^N]\bigl((DG_{\le N+1})(F)\cdot DF\bigr),
```

using the polynomial case. Now $`DG_{\le N+1}=(DG)_{\le N}`$, so by Claim 1(a), $`(DG_{\le N+1})(F)\equiv(DG)(F)\pmod{X^{N+1}}`$. Multiplying by $`DF`$ preserves this congruence, so the right-hand side equals $`[X^N]\bigl((DG)(F)\cdot DF\bigr)`$. As $`N`$ is arbitrary, the claim follows.

**Claim 4 (the derivative of $`\Phi`$).** $`D\Phi=1+3\,\Xi^2-\iota_p(a_1)\,\Phi`$.

Proof. (a) For every germ $`h`$ holomorphic at $`0`$, $`h'`$ is again a germ holomorphic at $`0`$ and $`D\,T_{\mathbb C}(h)=T_{\mathbb C}(h')`$. The $`X^n`$-coefficient of the left side is $`(n+1)\frac{h^{(n+1)}(0)}{(n+1)!}=\frac{h^{(n+1)}(0)}{n!}`$, and $`h^{(n+1)}=(h')^{(n)}`$.

(b) The set $`U=\{z\in\mathbb C:z+t\notin\Lambda\}`$ is open, because $`\Lambda`$ is discrete and closed. It contains $`0`$, because $`t\notin\Lambda`$. By the [Weierstrass parametrization](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md) (part 1), $`\wp`$ is holomorphic on $`\mathbb C\setminus\Lambda`$. Hence so are $`\wp'`$ and $`\wp''`$, and $`\xi`$ and $`\eta`$ are holomorphic on $`U`$. On $`U`$ we have $`\xi'(z)=\wp'(z+t)=2\eta(z)+a_1\xi(z)`$. The [second-order equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_second_order_equation.md) gives $`\wp''(z+t)=6\wp(z+t)^2-g_2/2`$. Put $`e=\wp(t)`$, so $`\wp(z+t)=\xi(z)+e`$. The [CM lattice](../definitions/grh_cm_lattice.md) conditions are $`g_2=12e^2-4`$ and $`a_1^2=12e`$. Hence on $`U`$:

```math
\eta'=\tfrac12\bigl(\wp''(z+t)-a_1\xi'\bigr)=3(\xi+e)^2-\tfrac{g_2}{4}-a_1\eta-\tfrac{a_1^2}{2}\xi
=3\xi^2+6e\xi+3e^2-3e^2+1-a_1\eta-6e\xi=1+3\xi^2-a_1\eta .
```

(c) Two functions that agree on an open neighbourhood of $`0`$ have the same iterated derivatives at $`0`$, hence the same $`T_{\mathbb C}`$. On functions holomorphic near $`0`$, $`T_{\mathbb C}`$ is a ring homomorphism. It sends constants to constants and is additive, and the Leibniz formula $`(fg)^{(n)}(0)/n!=\sum_{i+j=n}\frac{f^{(i)}(0)}{i!}\frac{g^{(j)}(0)}{j!}`$ makes it multiplicative. Hence, by (a) and (b), $`D\,T_{\mathbb C}(\eta)=T_{\mathbb C}(\eta')=1+3\,T_{\mathbb C}(\xi)^2-a_1\,T_{\mathbb C}(\eta)`$.

(d) Since $`\iota_p`$ is a ring homomorphism, $`\iota_*`$ is a ring homomorphism sending the constant $`a_1`$ to $`\iota_p(a_1)`$. It commutes with $`D`$, because $`\iota_p((n+1)c)=(n+1)\iota_p(c)`$. Applying $`\iota_*`$ to (c) gives $`D\Phi=1+3\Xi^2-\iota_p(a_1)\Phi`$.

**Claim 5.** $`D\Phi\in B`$.

Proof. We know $`1\in B`$ and $`\Phi\in B`$. By [the integrality of the translated Weierstrass series](grh_taylor_via_translated_wp_mem_phi_series_ring.md), $`\Xi\in B`$. By [the integrality](grh_norm_a1_le_one.md) of $`a_1`$, $`|\iota_p(a_1)|\le1`$, so the constant $`\iota_p(a_1)`$ lies in $`B`$. Since $`B`$ is a subring, Claim 4 gives $`D\Phi\in B`$.

**Conclusion.** Let $`f\in B`$ and choose $`G=\sum_ng_nX^n\in\mathfrak o[[X]]`$ with $`f=G(\Phi)`$. The coefficients $`(n+1)g_{n+1}`$ of $`DG`$ lie in $`\mathfrak o`$, since $`|n+1|_p\le1`$ and $`\mathfrak o`$ is a ring. So $`DG\in\mathfrak o[[X]]`$ and $`(DG)(\Phi)\in B`$. Differentiating in $`\mathfrak o[[X]]`$ and then including into $`\mathbb C_p[[X]]`$ gives the same series as including first, since the inclusion is the identity on coefficients. By Claim 3 with $`F=\Phi`$,

```math
\frac{d}{dX}f=(DG)(\Phi)\cdot D\Phi,
```

a product of two elements of $`B`$ (Claim 5). Hence $`\frac{d}{dX}f\in B`$. $`\blacksquare`$

## Formalization

```lean
lemma CMLattice.deriv_mem_phiSeriesRing : f ∈ C.phiSeriesRing → d⁄dX f ∈ C.phiSeriesRing
```
