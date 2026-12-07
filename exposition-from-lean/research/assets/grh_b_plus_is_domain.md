---
type: lemma
title: "The period ring B+ is an integral domain"
status: draft
source:
  kind: note
depends_on: [lib_ker_theta_generated_by_xi]
uses_definitions: [grh_the_prime, lib_amax_bmax, lib_ainf, lib_ainf_cyclotomic_elements, lib_tilt_oc, lib_fontaine_theta]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "instIsDomainBPlus"
  module: "Lib.PadicHodge.PeriodRings.BdRPlus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/BdRPlus.lean"
  lines: "142-142"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`A_{\inf}=W(\mathcal O^\flat)`$ be the [ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) of $`p`$-typical Witt vectors of the tilt of the ring of integers of $`\mathbb C_p`$, let $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i\in A_{\inf}`$ be the [cyclotomic element](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), let $`A_{\max}`$ be the $`p`$-adic [completion](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\inf}[X]/(pX-\xi)`$, and let $`B^+=A_{\max}[1/p]`$ be its localization at the powers of $`p`$. Then $`B^+`$ is an integral domain: $`1\ne0`$ in $`B^+`$, and $`xy=0`$ in $`B^+`$ implies $`x=0`$ or $`y=0`$.

## Proof

**Notation and standard input.** Write $`C=\mathbb C_p`$ and $`\mathcal O_C=\{c\in C:|c|\le1\}`$, with $`|p|=p^{-1}`$. Let $`\theta\colon A_{\inf}\to\mathcal O_C`$ be [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md), a surjective ring homomorphism, and let $`\varphi`$ be the Witt vector Frobenius, a ring endomorphism of $`A_{\inf}`$. By the [definition](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) of $`A_{\inf}`$, $`A_{\inf}`$ is $`p`$-torsion free and $`p`$-adically complete and separated, and $`A_{\inf}/pA_{\inf}\cong\mathcal O_C^\flat`$ as rings. From the literature we cite [the theorem](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) that $`\xi`$ generates $`\ker\theta`$:
```math
\ker\theta=\xi A_{\inf},\qquad \theta(\varphi(\xi))=p .
```
Put $`A=A_{\inf}[X]/(pX-\xi)`$. Then $`A_{\max}=\varprojlim_nA/p^nA`$, with projections $`\mathrm{pr}_n\colon A_{\max}\to A/p^nA`$ and canonical map $`\kappa\colon A\to A_{\max}`$. We write $`X`$ for $`\kappa`$ of the class of $`X`$, and $`a`$ for $`\kappa(a)`$ when $`a\in A_{\inf}`$. In $`A_{\max}`$ we have $`pX=\xi`$. Let $`\iota\colon A_{\max}\to B:=B^+=A_{\max}[1/p]`$ be the localization map. Every element of $`B`$ has the form $`\iota(b)p^{-N}`$ with $`b\in A_{\max}`$ and $`N\ge0`$, and $`\iota(b)=0`$ if and only if $`p^jb=0`$ for some $`j`$.

**Claim 0.** (a) $`\mathcal O_C^\flat`$ is a domain. (b) $`\xi\notin pA_{\inf}`$. (c) The natural map $`\mathcal O_C\to\varprojlim_m\mathcal O_C/p^m\mathcal O_C`$ is bijective.

*Proof.* (a) By the [definition of the tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md), $`x\mapsto x^\sharp`$ is multiplicative, and $`x\mapsto((x^{1/p^n})^\sharp)_{n\ge0}`$ is a bijection onto the $`p`$-power compatible sequences in $`\mathcal O_C`$. It sends $`0`$ to the zero sequence. Suppose $`x^\sharp=0`$. Then $`((x^{1/p^n})^\sharp)^{p^n}=x^\sharp=0`$, so $`(x^{1/p^n})^\sharp=0`$ in the field $`C`$ for every $`n`$, and therefore $`x=0`$. Now if $`xy=0`$, then $`x^\sharp y^\sharp=0^\sharp=0`$ in $`C`$, so $`x^\sharp=0`$ or $`y^\sharp=0`$, that is, $`x=0`$ or $`y=0`$.

(b) Suppose $`\xi=pb`$. Then $`0=\theta(\xi)=p\theta(b)`$, so $`\theta(b)=0`$ since $`\mathcal O_C`$ is torsion free. Hence $`b=\xi c`$ for some $`c`$, because $`\ker\theta=\xi A_{\inf}`$. This gives $`\xi(1-pc)=0`$. The element $`1-pc`$ is a unit of $`A_{\inf}`$, with inverse $`\sum_{i\ge0}(pc)^i`$, which converges because $`A_{\inf}`$ is $`p`$-adically complete. So $`\xi=0`$. But then $`p=\theta(\varphi(\xi))=0`$, which is absurd.

(c) Injectivity holds because $`\bigcap_mp^m\mathcal O_C=\{c:|c|\le p^{-m}\ \forall m\}=0`$. For surjectivity, take lifts $`c_m\in\mathcal O_C`$ of a compatible family. Then $`|c_{m+1}-c_m|\le p^{-m}`$, so $`(c_m)`$ is Cauchy in the complete field $`C`$. Its limit $`c`$ lies in the closed set $`\mathcal O_C`$, and $`|c-c_m|\le\max_{j\ge m}|c_{j+1}-c_j|\le p^{-m}`$ by the ultrametric inequality. So $`c\equiv c_m\pmod{p^m}`$ for all $`m`$. $`\square`$

**Claim 1 (structure of $`A_{\max}`$).**
(a) $`p`$ is a nonzerodivisor on $`A`$; hence $`p^ju\in p^mA`$ with $`j\le m`$ implies $`u\in p^{m-j}A`$.
(b) For $`x\in A_{\max}`$ and $`n\ge0`$: $`\mathrm{pr}_n(x)=0`$ if and only if $`x\in p^nA_{\max}`$.
(c) $`p`$ is a nonzerodivisor on $`A_{\max}`$, so $`\iota`$ is injective; moreover $`\bigcap_np^nA_{\max}=0`$.
(d) If $`Q_n\in A_{\max}`$ satisfy $`Q_{n+1}-Q_n\in p^nA_{\max}`$ for all $`n`$, then there is $`Q\in A_{\max}`$ with $`Q-Q_n\in p^nA_{\max}`$ for all $`n`$.
(e) Every $`y\in A_{\max}`$ can be written $`y=\kappa(P)+pw`$ with $`P\in A_{\inf}[X]`$ and $`w\in A_{\max}`$.
(f) Put $`k=A_{\inf}/(p,\xi)`$. There is a ring homomorphism $`F\colon A_{\max}\to k[X]`$ with $`\ker F=pA_{\max}`$, $`F(X)=X`$, and $`F(\kappa(P))=\bar P`$ (coefficients reduced).
(g) If $`p^m\mid X^nd`$ in $`A_{\max}`$, then $`p^m\mid d`$.

*Proof.* (a) Suppose $`pg\in(pX-\xi)`$ in $`A_{\inf}[X]`$, say $`pg=(pX-\xi)h`$ with $`h=\sum h_iX^i`$. The $`i`$-th coefficient $`ph_{i-1}-\xi h_i`$ lies in $`pA_{\inf}`$, so $`\xi h_i\in pA_{\inf}`$. In $`A_{\inf}/p\cong\mathcal O_C^\flat`$, which is a domain by Claim 0(a), the class of $`\xi`$ is nonzero by Claim 0(b). Hence $`h_i\in pA_{\inf}`$ for every $`i`$, and $`h=ph'`$. Then $`p\bigl(g-(pX-\xi)h'\bigr)=0`$ in the $`p`$-torsion-free ring $`A_{\inf}[X]`$, so $`g\in(pX-\xi)`$. For the second assertion, if $`p^ju=p^mv`$, then $`p^j(u-p^{m-j}v)=0`$, so $`u=p^{m-j}v`$.

(b) The implication from right to left is clear. Conversely, let $`x=(x_r)_r`$ with $`x_n=0`$. For $`r\ge n`$, the element $`x_r`$ maps to $`x_n=0`$, so $`x_r`$ is the class of $`p^nu_r`$ for some $`u_r\in A`$. By (a), the class $`y_s:=u_{s+n}\bmod p^sA`$ does not depend on the choice of $`u_{s+n}`$, and the family $`(y_s)`$ is compatible: $`p^nu_{s+n+1}\equiv p^nu_{s+n}\pmod{p^{s+n}}`$ gives $`u_{s+n+1}\equiv u_{s+n}\pmod{p^s}`$. So $`y=(y_s)\in A_{\max}`$. The $`s`$-th component of $`p^ny`$ is $`p^nu_{s+n}\bmod p^s`$, which is the image of $`x_{s+n}`$, namely $`x_s`$. Hence $`x=p^ny`$.

(c) If $`px=0`$, then for each $`m`$ a lift $`u`$ of $`x_{m+1}`$ satisfies $`pu\in p^{m+1}A`$. So $`u\in p^mA`$ by (a), and $`x_m=0`$. Thus $`x=0`$. Since $`\iota(b)=0`$ means $`p^jb=0`$, $`\iota`$ is injective. If $`x\in\bigcap_np^nA_{\max}`$, then $`\mathrm{pr}_n(x)=0`$ for all $`n`$, so $`x=0`$.

(d) For $`m\ge n`$ we have $`\mathrm{pr}_n(Q_m)=\mathrm{pr}_n(Q_n)`$ by (b). So $`Q:=(\mathrm{pr}_n(Q_n))_n`$ is compatible, and $`\mathrm{pr}_m(Q-Q_n)=0`$ for $`m\le n`$. Hence $`Q-Q_n\in p^nA_{\max}`$ by (b).

(e) Choose $`P`$ whose class in $`A/pA`$ is $`\mathrm{pr}_1(y)`$. Then $`\mathrm{pr}_1(y-\kappa(P))=0`$, and we apply (b) with $`n=1`$.

(f) In $`A_{\inf}[X]`$ we have $`(p,pX-\xi)=(p,\xi)`$. Hence $`A/pA=A_{\inf}[X]/(p,\xi)\cong k[X]`$. Let $`F`$ be $`\mathrm{pr}_1`$ followed by this isomorphism. Then $`\ker F=\ker\mathrm{pr}_1=pA_{\max}`$ by (b), and $`F(\kappa(P))=\bar P`$; in particular $`F(X)=X`$.

(g) We argue by induction on $`m`$; the case $`m=0`$ is trivial. Suppose $`p^{m+1}\mid X^nd`$. Then $`F(X^nd)=X^nF(d)=0`$. Multiplication by $`X^n`$ is injective on $`k[X]`$, so $`F(d)=0`$, and $`d=pd'`$ by (f). From $`p^{m+1}u=pX^nd'`$, cancelling $`p`$ by (c) gives $`p^mu=X^nd'`$. So $`p^m\mid d'`$ by induction, and $`p^{m+1}\mid d`$. $`\square`$

**Claim 2 (extension principle).** Let $`g\colon A_{\inf}\to\mathcal O_C`$ be a ring homomorphism and $`x\in\mathcal O_C`$ with $`g(\xi)=px`$. Then there is a ring homomorphism $`G\colon B\to C`$ with $`G(\iota(\kappa(a)))=g(a)`$ for $`a\in A_{\inf}`$ and $`G(\iota(X))=x`$.

*Proof.* The ring homomorphism $`A_{\inf}[X]\to\mathcal O_C`$ given by $`g`$ on coefficients and $`X\mapsto x`$ kills $`pX-\xi`$, since $`g(p)x-g(\xi)=px-px=0`$. So it induces $`g_A\colon A\to\mathcal O_C`$. As $`g_A(p^mA)\subseteq p^m\mathcal O_C`$, we get compatible ring maps $`A/p^mA\to\mathcal O_C/p^m\mathcal O_C`$, hence a ring map $`A_{\max}\to\varprojlim_m\mathcal O_C/p^m=\mathcal O_C`$ by Claim 0(c). Call it $`G_0`$. It satisfies $`G_0\circ\kappa=g_A`$. Since $`G_0(p)=g(p)=p`$ is a unit of $`C`$, the universal property of the localization extends $`G_0`$ to $`G\colon B\to C`$. $`\square`$

Apply Claim 2 twice.
- With $`g=\theta`$ and $`x=0`$ (allowed because $`\theta(\xi)=0`$) we obtain $`\theta_B\colon B\to C`$, with $`\theta_B(a)=\theta(a)`$ for $`a\in A_{\inf}`$ and $`\theta_B(X)=0`$. Let $`\theta_{A_{\max}}=\theta_B\circ\iota`$; it takes values in $`\mathcal O_C`$.
- With $`g=\theta\circ\varphi`$ and $`x=1`$ (allowed because $`\theta(\varphi(\xi))=p`$) we obtain $`\psi\colon B\to C`$ with $`\psi(\xi)=p`$. Hence $`\psi(1)=1\ne0`$ and $`\psi(\xi^k)=p^k\ne0`$, so **$`1\ne0`$ in $`B`$ and $`\xi^k\ne0`$ in $`B`$ for every $`k\ge0`$.**

**Claim 3 (kernel and image of the extended Fontaine map).** $`\ker\theta_B=\xi B`$, and $`\theta_B(B)=C`$.

*Proof.* Step 1. Let $`y\in A_{\max}`$ with $`\theta_{A_{\max}}(y)=0`$. We show that $`y=Xr+py''`$ with $`r,y''\in A_{\max}`$ and $`\theta_{A_{\max}}(y'')=0`$. By Claim 1(e), write $`y=\kappa(P)+pw`$, and write $`P=P(0)+XQ`$ with $`Q\in A_{\inf}[X]`$. Since $`\theta`$ is surjective, choose $`a'\in A_{\inf}`$ with $`\theta(a')=\theta_{A_{\max}}(w)`$. Using $`\theta_{A_{\max}}(X)=0`$ we get $`0=\theta_{A_{\max}}(y)=\theta(P(0))+p\theta(a')=\theta(P(0)+pa')`$. So $`P(0)+pa'=\xi b`$ for some $`b\in A_{\inf}`$. Since $`\xi=pX`$ in $`A_{\max}`$,
```math
y=\xi b-pa'+X\kappa(Q)+pw=X\bigl(pb+\kappa(Q)\bigr)+p\,(w-a'),
```
and $`\theta_{A_{\max}}(w-a')=\theta(a')-\theta(a')=0`$.

Step 2. Starting from $`y_0=y`$, iterate Step 1 to get $`y_i=Xr_i+py_{i+1}`$ with $`\theta_{A_{\max}}(y_i)=0`$. Put $`R_n=\sum_{i< n}p^ir_i`$. By induction, $`y=XR_n+p^ny_n`$. Since $`R_{n+1}-R_n\in p^nA_{\max}`$, Claim 1(d) gives $`R`$ with $`R-R_n\in p^nA_{\max}`$. Then $`y-XR=X(R_n-R)+p^ny_n\in p^nA_{\max}`$ for every $`n`$, so $`y=XR`$ by Claim 1(c). Thus $`\ker\theta_{A_{\max}}\subseteq XA_{\max}`$.

Step 3. Let $`y=\iota(b)p^{-N}\in B`$ with $`\theta_B(y)=0`$. Then $`\theta_{A_{\max}}(b)=p^N\theta_B(y)=0`$, so $`b=XR`$ and $`y=\iota(\xi)\,\iota(R)p^{-N-1}\in\xi B`$. Conversely, $`\theta_B(\xi)=\theta(\xi)=0`$. Finally, every element of $`C`$ has the form $`c\,p^{-N}`$ with $`c\in\mathcal O_C=\theta(A_{\inf})`$, so $`\theta_B`$ is surjective. $`\square`$

**Claim 4 ($`\xi`$-adic separation).** If $`y\in B`$ and $`\xi^n\mid y`$ in $`B`$ for every $`n`$, then $`y=0`$.

*Proof.* Suppose $`y\ne0`$ and write $`y=\iota(b)p^{-N}`$. Then $`b\ne0`$. By Claim 1(c), $`b\notin p^{k+1}A_{\max}`$ for some $`k`$; take the least such $`k`$. Then $`b=p^kc`$ with $`p\nmid c`$. In $`B`$ we have $`\iota(c)=p^{N-k}y`$, since $`p`$ is a unit there, so $`\xi^n\mid\iota(c)`$ for every $`n`$. As $`\iota(\xi)^n=p^n\iota(X)^n`$ with $`p`$ a unit, $`\iota(c)=\iota(X)^n\,\iota(d)p^{-m}`$ for some $`d\in A_{\max}`$ and $`m\ge0`$. Then $`\iota(p^mc-X^nd)=0`$, so $`p^mc=X^nd`$ because $`\iota`$ is injective (Claim 1(c)). Claim 1(g) gives $`d=p^me`$. Cancelling $`p^m`$ (Claim 1(c)) gives $`c=X^ne`$. Applying $`F`$: $`F(c)=X^nF(e)`$ for every $`n`$, and $`F(c)\ne0`$ because $`p\nmid c`$ (Claim 1(f)). Let $`D=\deg F(c)`$ and take $`n=D+1`$. Then $`F(e)\ne0`$, and since $`X^{n}`$ is monic, $`\deg X^nF(e)=n+\deg F(e)>D`$. This is a contradiction. $`\square`$

**Claim 5 (conclusion).** We already know that $`1\ne0`$ in $`B`$. Let $`x,y\in B`$ be nonzero. By Claim 4 the set of $`m\ge0`$ with $`\xi^m\mid x`$ is bounded. It contains $`0`$; let $`m`$ be its largest element and write $`x=\xi^mx'`$. Then $`\xi\nmid x'`$, since otherwise $`\xi^{m+1}\mid x`$. Likewise $`y=\xi^ny'`$ with $`\xi\nmid y'`$. By Claim 3, $`\theta_B(x')\ne0`$ and $`\theta_B(y')\ne0`$. So $`z:=x'y'`$ has $`\theta_B(z)=\theta_B(x')\theta_B(y')\ne0`$, because $`C`$ is a field. Since $`\theta_B`$ is surjective, pick $`w\in B`$ with $`\theta_B(w)=\theta_B(z)^{-1}`$. Then $`\theta_B(1-zw)=0`$, so $`1-zw=\xi s`$ for some $`s\in B`$ by Claim 3.

Suppose $`xy=0`$ and put $`k=m+n`$. Then $`\xi^kz=0`$, so
```math
\xi^k=\xi^k(zw+\xi s)=w\,\xi^kz+\xi^{k+1}s=\xi^{k+1}s .
```
Substituting this identity into itself repeatedly gives $`\xi^k=\xi^{k+j}s^j`$ for every $`j\ge0`$, by induction: $`\xi^{k+j}s^j=\xi^j s^j\xi^k=\xi^js^j\xi^{k+1}s=\xi^{k+j+1}s^{j+1}`$. Hence $`\xi^N\mid\xi^k`$ for every $`N`$, and Claim 4 gives $`\xi^k=0`$ in $`B`$. This contradicts Claim 2. Therefore $`xy\ne0`$, and $`B^+`$ is an integral domain. $`\blacksquare`$

## Formalization

```lean
instance : IsDomain BPlus := .of_faithfulSMul _ BdRPlus
```
