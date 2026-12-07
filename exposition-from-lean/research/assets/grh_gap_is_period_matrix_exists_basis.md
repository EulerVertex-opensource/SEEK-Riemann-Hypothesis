---
type: lemma
title: "A period matrix has a Kisin-type basis matrix with integrality and divisibility properties"
status: draft
source:
  kind: note
depends_on: [lib_ker_theta_generated_by_xi, lib_ainf_p_teichmuller_adic_complete, lib_frobenius_xi_p_unit_amax, lib_witt_vectors_finite_field, grh_b_plus_is_domain, grh_tau_dvd_of_theta_frob_end]
uses_definitions: [lib_ainf, lib_amax_bmax, lib_ainf_cyclotomic_elements, grh_the_prime, grh_lift_chart, grh_chart_s, grh_chart_e, grh_bicommutant, grh_fixes_theta_z, grh_extend_to_b_plus, lib_tilt_oc, lib_fontaine_theta, grh_theta_amax, grh_theta_b_plus, grh_adic_basis, grh_chart_phi, grh_series_equiv, grh_chart_z, grh_amax_image]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.IsPeriodMatrix.exists_basis"
  module: "Lib.PadicHodge.WachKisin.PeriodMatrixBasis"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/PeriodMatrixBasis.lean"
  lines: "81-153"
---

## Statement

Let $`p`$ be [the fixed prime](../definitions/grh_the_prime.md), $`c`$ a [chart](../definitions/grh_lift_chart.md) with [image ring](../definitions/grh_chart_s.md) $`S\subseteq A_{\inf}`$ of its power series map, where $`A_{\inf}`$ is the [period ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md), and $`B^+`$ the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B^+`$, with structure map $`\iota\colon A_{\inf}\to B^+`$. Let $`d`$ be a finite index set, $`U`$ a $`d\times d`$ matrix over $`B^+`$, $`h\in\mathbb N`$ and $`v\in A_{\inf}^\times`$, and assume that $`U`$ is a period matrix for $`c`$ with exponent $`h`$ and unit $`v`$.

Here, we say that $`U`$ is a period matrix for $`c`$ with exponent $`h`$ and unit $`v`$ if: (i) $`UU'=(E\tau)^h\cdot1`$ for some matrix $`U'`$ over $`B^+`$; (ii) $`\varphi(U)=v\,UF`$ for some matrix $`F`$ with entries in $`S_B`$ that has a left inverse over $`B^+`$; (iii) for every $`g`$ that [fixes](../definitions/grh_fixes_theta_z.md) $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$ there is a matrix $`r`$ over $`A_{\inf}`$ with $`\iota(r)\,(g\cdot U)=U`$; (iv) for every $`S`$-linear endomorphism $`f`$ of $`A_{\inf}`$ and every $`y\in(B^+)^d`$, if $`Uy\in E^h(B^+)^d`$ then $`U\widehat f(y)\in E^h(B^+)^d`$, with $`\widehat f`$ the [chosen extension](../definitions/grh_extend_to_b_plus.md) of $`f`$ (applied entrywise). Here $`E\in S`$ is the [element of the chart](../definitions/grh_chart_e.md) associated with $`\xi`$, $`\tau`$ is the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`S_B\subseteq B^+`$ is the [chart bicommutant](../definitions/grh_bicommutant.md), $`\varphi`$ is the Frobenius (applied entrywise), elements of $`A_{\inf}`$ act on $`B^+`$ through $`\iota`$, and $`g`$ acts entrywise.

Then there are a $`d\times d`$ matrix $`Q`$ over $`A_{\inf}`$ and a $`d\times d`$ matrix $`Z`$ over $`B^+`$ such that $`\det Q\ne0`$, every entry of $`Z`$ lies in $`S_B`$,

```math
UZ=E^h\,\iota(Q),
```

and the following two properties hold.

(a) For all $`x\in A_{\inf}^d`$ and $`y\in(B^+)^d`$ such that every entry of $`y`$ lies in $`S_B`$ and $`Uy=E^h\,\iota(x)`$, there is $`s\in S^d`$ with $`Qs=x`$.

(b) For all $`x\in A_{\inf}^d`$ and $`y\in(B^+)^d`$ with $`Uy=E^h\,\iota(x)`$, and all $`\delta\in A_{\inf}`$ and $`l,g\in A_{\inf}^d`$ such that $`p\nmid\delta`$ in $`A_{\inf}`$ and $`l^{\mathsf T}Q=\delta\,g^{\mathsf T}`$, the element $`\delta`$ divides $`l\cdot x=\sum_{i\in d}l_ix_i`$ in $`A_{\inf}`$.

## Proof

We follow the Lean proof. Its auxiliary lemmas (contraction, freeness, approximation, divisibility) are proved below as numbered claims. Hypothesis (iii) is not used. Write $`A=A_{\inf}`$, $`B=B^+`$, and $`|d|`$ for the number of elements of $`d`$.

**Step 0 (conventions and cited input).**

- By the [definition](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) of $`A_{\inf}`$, $`A`$ is $`p`$-torsion free and $`p`$-adically complete and separated. Reduction modulo $`p`$ is a ring isomorphism $`A/pA\cong\mathcal O^\flat`$ sending each Teichmüller lift $`[x]`$ to $`x`$. The Frobenius $`\varphi`$ is a ring automorphism of $`A`$ with $`\varphi([x])=[x^p]`$; put $`\psi=\varphi^{-1}`$.
- By the [definition of the tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md), $`x\mapsto x^\sharp`$ is multiplicative. The map $`s(x)=((x^{1/p^n})^\sharp)_{n\ge0}`$ is a multiplicative bijection from $`\mathcal O^\flat`$ onto the sequences $`(y_n)`$ in $`\mathcal O_C`$ with $`y_{n+1}^p=y_n`$.
- [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta\colon A\to\mathcal O_C`$ is a surjective ring homomorphism with $`\theta([x])=x^\sharp`$.
- By the [definition of the cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`\varepsilon^\sharp=1`$ and $`\varepsilon^{1/p}=(\zeta_p,\zeta_{p^2},\dots)`$, so $`(\varepsilon^{1/p})^\sharp=\zeta_p\ne1`$ by the limit formula for $`\sharp`$; $`\mu=[\varepsilon]-1`$, $`\tau=\varphi^{-1}(\mu)=[\varepsilon^{1/p}]-1`$, $`\xi=\sum_{i< p}[\varepsilon^{1/p}]^i`$, and $`\mu=\xi\tau`$. Hence $`\varphi(\tau)=\mu`$ and $`\varphi^{j+1}(\xi)=\sum_{i< p}[\varepsilon^{p^j}]^i`$.
- From the literature we cite that $`\xi`$ [generates](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) $`\ker\theta`$: $`\ker\theta=\xi A`$ and $`\theta(\varphi(\xi))=p`$. We also cite that $`A`$ [is complete](../library/fontaine_corps_periodes_padiques/assets/lib_ainf_p_teichmuller_adic_complete.md) for $`(p,[\varpi])`$: for $`\varpi\in\mathcal O^\flat`$ nonzero and not a unit and $`J=(p,[\varpi])`$, we have $`\bigcap_kJ^k=0`$, and every sequence $`(a_k)`$ with $`a_{k+1}-a_k\in J^k`$ has a limit $`a`$ with $`a-a_k\in J^k`$ for all $`k`$.
- By the [definition](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\max}`$ and $`B^+`$, $`R:=A[T]/(pT-\xi)\cong A[\xi/p]\subseteq A[1/p]`$, so $`R`$ is $`p`$-torsion free. Moreover $`A_{\max}=\varprojlim_nR/p^nR`$, with projections $`\pi_n`$, is $`p`$-torsion free and $`p`$-adically complete, and $`B=A_{\max}[1/p]`$. Let $`\iota_0\colon A\to A_{\max}`$ be the canonical map and $`X\in A_{\max}`$ the image of $`T`$, so $`pX=\xi`$. Let $`j\colon A_{\max}\to B`$ be the localization map and $`\iota=j\circ\iota_0`$. Write $`[A_{\max}]=j(A_{\max})`$ for the [image](../definitions/grh_amax_image.md) of $`A_{\max}`$. Every element of $`B`$ is $`p^{-m}j(\beta)`$ with $`\beta\in A_{\max}`$.
- We cite that $`\varphi`$ [extends](../library/colmez_theorie_iwasawa_representations/assets/lib_frobenius_xi_p_unit_amax.md) to $`A_{\max}`$ and $`B^+`$: $`\varphi`$ extends to ring endomorphisms of $`A_{\max}`$ and of $`B`$, compatible with $`\iota_0`$ and $`j`$. This is the Frobenius of the statement. Thus $`\varphi(p)=p`$ and $`\varphi([A_{\max}])\subseteq[A_{\max}]`$.
- $`\theta_{\max}`$ [↗](../definitions/grh_theta_amax.md) is a ring homomorphism $`A_{\max}\to\mathcal O_C`$ with $`\theta_{\max}\circ\iota_0=\theta`$ and $`\theta_{\max}(X)=0`$. $`\theta_B`$ [↗](../definitions/grh_theta_b_plus.md) is a ring homomorphism $`B\to\mathbb C_p`$ with $`\theta_B\circ j=\theta_{\max}`$, so $`\theta_B\circ\iota=\theta`$.
- $`B^+`$ [is a domain](grh_b_plus_is_domain.md). By the $`\tau`$-divisibility [criterion](grh_tau_dvd_of_theta_frob_end.md), if $`a\in A`$ and $`\theta(\varphi^{j+1}(a))=0`$ for all $`j\ge0`$, then $`\tau\mid a`$.
- Chart data. In the chart formulas, including Steps 1 and 4, $`X`$ denotes the formal indeterminate of the chart's power series ring. By the [chart axioms](../definitions/grh_lift_chart.md), $`z=\alpha(X)=[\varpi^\flat]`$ is not a unit, and there is $`\eta\in A^\times`$ with $`E\eta=\xi`$, where $`E=\alpha(X^eA(X)+p)=z^e\alpha(A(X))+p`$ ([element](../definitions/grh_chart_e.md) $`E`$, [coordinate](../definitions/grh_chart_z.md) $`z`$). The map $`\alpha\colon W[[X]]\to S`$, with $`W=W(\mathbb F_{p^f})`$, is an [isomorphism](../definitions/grh_series_equiv.md). Also $`\varphi(S)\subseteq S`$ by the [definition](../definitions/grh_chart_phi.md) of $`\varphi|_S`$. Let $`(b_i,\lambda_i)_{i\in J}`$ be the [chosen adic basis](../definitions/grh_adic_basis.md) of $`A`$ over $`S`$, and put $`I=(p,z)\subseteq S`$, so $`I^nA=(p,z)^nA`$.
- Let $`\mathcal G`$ be the set of $`S`$-linear maps $`G\colon B\to B`$ with $`G([A_{\max}])\subseteq[A_{\max}]`$. By [definition](../definitions/grh_bicommutant.md), $`y\in S_B`$ if and only if $`G(yx)=yG(x)`$ for all $`G\in\mathcal G`$ and $`x\in B`$. For $`S`$-linear $`f\colon A\to A`$, the [chosen extension](../definitions/grh_extend_to_b_plus.md) $`\widehat f`$ lies in $`\mathcal G`$ and satisfies $`\widehat f\circ\iota=\iota\circ f`$.

**Step 1 (the rings $`\mathcal O^\flat`$ and $`A`$).**

*(1a)* For $`x\in\mathcal O^\flat`$: $`x^\sharp=0`$ only if $`x=0`$, and $`\mathcal O^\flat`$ is a domain. If $`y\ne0`$ and $`|x^\sharp|\le|y^\sharp|`$, then $`y\mid x`$. In particular, $`x`$ is a unit if and only if $`|x^\sharp|=1`$.
*Proof.* If $`x^\sharp=0`$, then each $`(x^{1/p^n})^\sharp`$ is a $`p^n`$-th root of $`0`$ in the field $`\mathbb C_p`$, so $`s(x)=s(0)`$ and $`x=0`$. If $`xy=0`$, then $`x^\sharp y^\sharp=0`$, so $`x=0`$ or $`y=0`$. Let $`y\ne0`$ with $`|x^\sharp|\le|y^\sharp|`$. Then $`y_n:=(y^{1/p^n})^\sharp\ne0`$, and $`c_n:=(x^{1/p^n})^\sharp/y_n`$ has $`|c_n|=(|x^\sharp|/|y^\sharp|)^{1/p^n}\le1`$ and $`c_{n+1}^p=c_n`$. So $`(c_n)=s(c)`$ for some $`c\in\mathcal O^\flat`$, and $`s(yc)=s(x)`$ gives $`x=yc`$. For a unit $`x`$ we have $`|x^\sharp|\,|(x^{-1})^\sharp|=1`$ with both factors $`\le1`$. Conversely, $`|x^\sharp|=1`$ gives $`x\mid1`$. $`\square`$

*(1b)* $`p`$ is a prime element of $`A`$, since $`A/pA\cong\mathcal O^\flat`$ is a nonzero domain. Since $`A`$ is $`p`$-adically complete, $`1+pA\subseteq A^\times`$, so an element of $`A`$ whose reduction is a unit of $`\mathcal O^\flat`$ is a unit.

*(1c)* $`\xi\ne0`$ and $`\xi\notin pA`$. The reduction $`\bar\xi`$ is a nonzero nonunit of $`\mathcal O^\flat`$, and $`(p,\xi)=(p,[\bar\xi])`$. Hence $`\bigcap_k(p,\xi)^k=0`$, and $`A`$ is $`(p,\xi)`$-adically complete.
*Proof.* $`\theta(\varphi(\xi))=p\ne0`$, so $`\xi\ne0`$. If $`\xi=pb`$, then $`p\theta(b)=0`$, so $`\theta(b)=0`$ and $`b=\xi c`$. Then $`\xi(1-pc)=0`$, and $`1-pc`$ is a unit by (1b), so $`\xi=0`$, which is absurd. Hence $`\bar\xi\ne0`$. Since $`\theta(\xi)=0`$, $`\xi`$ is not a unit, so neither is $`\bar\xi`$ by (1b). Finally $`\xi-[\bar\xi]\in pA`$, and the cited completeness applies with $`\varpi=\bar\xi`$. $`\square`$

*(1d)* $`e\ge1`$, $`z\ne0`$ and $`p\nmid z`$. $`A`$ is $`(p,z)`$-adically separated, i.e. $`\bigcap_nI^nA=0`$. Moreover $`(p,\xi)=(p,z^e)`$ and $`(p,z)^{eN}\subseteq(p,\xi)^N`$ for all $`N`$. Finally $`E\ne0`$ and $`E\mid\xi\mid\mu`$.
*Proof.* $`\alpha(A(X))`$ is a unit. If $`e=0`$, then $`E=\alpha(A(X))+p`$ is a unit by (1b), and so is $`\xi=E\eta`$, a contradiction. If $`z=0`$, then $`E=p`$ and $`\xi=p\eta\in pA`$, contradicting (1c). So $`\varpi^\flat\ne0`$, and $`\varpi^\flat`$ is not a unit since $`[\cdot]`$ is multiplicative; the cited completeness gives separatedness for $`(p,[\varpi^\flat])=(p,z)`$. The reduction of $`z`$ is $`\varpi^\flat\ne0`$, so $`p\nmid z`$. Next, $`(p,\xi)=(p,E)=(p,z^e\alpha(A(X)))=(p,z^e)`$. Take a monomial $`p^az^b`$ with $`a+b=eN`$, and write $`b=eb'+r`$ with $`0\le r< e`$. Then $`a+b'\ge(a+eb')/e=(eN-r)/e>N-1`$, so $`p^az^b\in(p,z^e)^{a+b'}\subseteq(p,\xi)^N`$. Finally $`E\ne0`$ since $`\xi\ne0`$, $`\xi=E\eta`$, and $`\mu=\xi\tau`$. $`\square`$

*(1e)* $`\tau\ne0`$ and $`\mu\ne0`$. Also $`\theta(\varphi^j(\mu))=0`$ for all $`j\ge0`$, and $`\tau\mid\xi-p`$.
*Proof.* $`\theta(\tau)=\zeta_p-1\ne0`$, so $`\tau\ne0`$, and $`\mu=\varphi(\tau)\ne0`$. Next, $`\theta(\varphi^j(\mu))=(\varepsilon^\sharp)^{p^j}-1=0`$. Also $`\theta(\varphi^{j+1}(\xi-p))=\sum_{i< p}(\varepsilon^\sharp)^{p^ji}-p=0`$ for all $`j\ge0`$, so the $`\tau`$-criterion gives $`\tau\mid\xi-p`$. $`\square`$

**Step 2 ($`A_{\max}`$ and $`B`$).**

*(2a)* $`\pi_1`$ is surjective with kernel $`pA_{\max}`$. Hence there is a ring homomorphism $`F\colon A_{\max}\to k[T]`$, with $`k=A/(p,\xi)`$, such that $`\ker F=pA_{\max}`$, $`F(\iota_0(a))=\bar a`$ and $`F(X)=T`$. For every $`\beta\in A_{\max}`$ and $`K\ge1`$ there are $`P\in A[T]`$ and $`w\in A_{\max}`$ with $`\beta=P(X)+p^Kw`$. Also $`\bigcap_np^nA_{\max}=0`$, and $`j`$ is injective.
*Proof.* Surjectivity holds because $`R\to R/pR`$ factors through $`A_{\max}`$. Let $`x=(x_r)\in\ker\pi_1`$. For $`r\ge1`$, $`x_r`$ maps to $`x_1=0`$, so $`x_r`$ is the class of $`pu_r`$ with $`u_r\in R`$. Since $`R`$ is $`p`$-torsion free, $`pu\equiv pu'\pmod{p^{s+1}}`$ implies $`u\equiv u'\pmod{p^s}`$. So $`y_s:=u_{s+1}\bmod p^s`$ is well defined, and the family $`(y_s)`$ is compatible. The $`s`$-th component of $`py`$ is $`pu_{s+1}\bmod p^s`$, which is the image of $`x_{s+1}`$, namely $`x_s`$. So $`x=py`$. In $`A[T]`$ we have $`(p,pT-\xi)=(p,\xi)`$, so $`R/pR\cong k[T]`$; let $`F`$ be $`\pi_1`$ followed by this isomorphism. For the approximation, choose $`P_1`$ with $`\pi_1(\beta-P_1(X))=0`$, so $`\beta=P_1(X)+pw_1`$. Apply the same to $`w_1`$, and induct on $`K`$. If $`\beta\in p^nA_{\max}`$ for all $`n`$, then $`\pi_n(\beta)=0`$ for all $`n`$, so $`\beta=0`$. Since $`A_{\max}`$ is $`p`$-torsion free, $`j`$ is injective. $`\square`$

*(2b) (Monic polynomials.)* Let $`P\in A[T]`$ be monic, $`\beta\in A_{\max}`$ and $`m\ge0`$. If $`p^m\mid P(X)\beta`$ in $`A_{\max}`$, then $`p^m\mid\beta`$.
*Proof.* Induction on $`m`$. If $`p^{m+1}\mid P(X)\beta`$, then $`\bar PF(\beta)=0`$ in $`k[T]`$. A monic polynomial is a nonzerodivisor, so $`F(\beta)=0`$ and $`\beta=p\beta_1`$. Cancelling $`p`$ ($`A_{\max}`$ is $`p`$-torsion free) gives $`p^m\mid P(X)\beta_1`$. Hence $`p^m\mid\beta_1`$, and $`p^{m+1}\mid\beta`$. $`\square`$

*(2c)* For $`a\in A`$: $`p^m\mid\iota_0(a)`$ in $`A_{\max}`$ if and only if $`a\in(p,\xi)^m`$. Consequently $`\iota_0`$ and $`\iota`$ are injective and $`A`$ is a domain. From now on we regard $`A\subseteq A_{\max}\subseteq B`$.
*Proof.* "If": $`(p,\xi)^m`$ is generated by the $`p^{m-i}\xi^i=p^mX^i`$. "Only if", by induction on $`m`$: suppose $`\iota_0(a)=p^{m+1}\beta`$. Since $`\theta`$ is surjective, choose $`c\in A`$ with $`\theta(c)=\theta_{\max}(\beta)`$. Then $`\theta(a-p^{m+1}c)=0`$, so $`a-p^{m+1}c=\xi b`$. In $`A_{\max}`$, $`pX\iota_0(b)=p^{m+1}(\beta-\iota_0(c))`$. Cancelling $`p`$ shows $`p^m\mid X\iota_0(b)`$, so $`p^m\mid\iota_0(b)`$ by (2b), and $`b\in(p,\xi)^m`$ by induction. Hence $`a=p^{m+1}c+\xi b\in(p,\xi)^{m+1}`$. If $`\iota_0(a)=0`$, then $`a\in\bigcap_m(p,\xi)^m=0`$ by (1c). Then $`\iota=j\circ\iota_0`$ is injective by (2a), and $`A`$ is a subring of the domain $`B`$. $`\square`$

*(2d) (Approximation.)* Let $`\nu,b\in A`$ with $`\nu\mid\xi-pb`$. For every $`\beta\in A_{\max}`$ and $`n\ge0`$ there are $`a\in A`$ and $`\gamma\in A_{\max}`$ with $`p^n\beta=a+\nu^n\gamma`$.
*Proof.* Write $`\xi=pb+\nu g`$. In $`A_{\max}`$, $`p(X-b)=\nu g`$. First, for $`\beta`$ and $`n=1`$: put $`\beta_0=\beta`$, and by (2a) write $`\beta_i=P_i(X)+p\beta_{i+1}`$. Write $`P_i(T)=P_i(b)+(T-b)Q_i(T)`$ in $`A[T]`$. Then
```math
p\beta_i=\alpha_i+\nu\gamma_i+p\,(p\beta_{i+1}),\qquad \alpha_i=pP_i(b)\in A,\quad \gamma_i=gQ_i(X).
```
By induction, $`p\beta=\sum_{i< L}p^i\alpha_i+\nu\sum_{i< L}p^i\gamma_i+p^{L}(p\beta_L)`$. Let $`\alpha=\sum_ip^i\alpha_i\in A`$ and $`\gamma=\sum_ip^i\gamma_i\in A_{\max}`$; the series converge by completeness. Then $`p\beta-\alpha-\nu\gamma\in p^LA_{\max}`$ for every $`L`$, so it vanishes by (2a). For general $`n`$, induct: from $`p^n\beta=a+\nu^n\gamma`$ and $`p\gamma=a'+\nu\gamma'`$ we get $`p^{n+1}\beta=(pa+\nu^na')+\nu^{n+1}\gamma'`$. $`\square`$

*(2e)* (e1) For $`y\in B`$ there are $`m`$, $`a\in A`$ and $`w\in A_{\max}`$ with $`p^my=a+\mu w`$. (e2) For $`y\in B`$ and $`M\ge0`$ there are $`m`$, $`a\in A`$ and $`w\in A_{\max}`$ with $`p^my=a+p^{m+M}w`$.
*Proof.* Write $`p^{m_0}y=\beta\in A_{\max}`$. (e1) Apply (2d) with $`(\nu,b)=(\tau,1)`$, allowed by (1e): $`p\beta=a_1+\tau\gamma_1`$. Then apply it with $`(\nu,b)=(\xi,0)`$: $`p\gamma_1=a_2+\xi\gamma_2`$. So $`p^{m_0+2}y=(pa_1+\tau a_2)+\mu\gamma_2`$. (e2) Put $`K=m_0+M+1\ge1`$. By (2a), $`\beta=P(X)+p^Kw`$ for some $`P\in A[T]`$ and $`w\in A_{\max}`$. Choose $`D\in\mathbb N`$ bounding the exponents of $`P`$ (taking $`D=0`$ if $`P=0`$), and write $`P(T)=\sum_{i=0}^Da_iT^i`$ with $`a_i\in A`$. Since $`pX=\xi`$, we have $`a:=p^DP(X)=\sum_{i=0}^Da_ip^{D-i}\xi^i\in A`$. Multiplying $`p^{m_0}y=\beta`$ by $`p^D`$ yields $`p^{D+m_0}y=a+p^{D+K}w=a+p^{(D+m_0)+M}(pw)`$ with $`pw\in A_{\max}`$, so $`m=D+m_0`$ works. $`\square`$

*(2f)* Let $`e'\in A`$ with $`e'\mid\mu`$, let $`n\ge0`$ and $`y\in B`$. If $`e'^ny\in[A_{\max}]`$, then $`p^{2n}y\in[A_{\max}]`$. Consequently, for $`M\in\mathrm{Mat}_d(B)`$ and $`h\ge0`$ there is $`k_M`$ with the following property: if $`y\in[A_{\max}]^d`$, $`w\in B^d`$ and $`My=e'^hw`$, then $`p^{k_M}w\in[A_{\max}]^d`$.
*Proof.* $`\mu^ny\in[A_{\max}]`$. By (1e), $`\xi-p=\tau t`$ with $`t\in A`$, so in $`A_{\max}`$, $`\tau t=p(X-1)`$ and $`\mu t=\xi\tau t=p^2X(X-1)`$. Choose $`m`$ with $`p^my\in[A_{\max}]`$, and $`\beta\in A_{\max}`$ with $`j(\beta)=p^{m+2n}y`$. Then $`j\bigl((X(X-1))^n\beta\bigr)=p^mt^n\mu^ny\in p^m[A_{\max}]`$. Since $`j`$ is injective, $`p^m\mid(X(X-1))^n\beta`$, so $`\beta=p^m\beta'`$ by (2b), and $`p^{2n}y=j(\beta')`$. For the consequence, choose $`k_0`$ with $`p^{k_0}M_{rs}\in[A_{\max}]`$ for all $`r,s`$. Then $`e'^h(p^{k_0}w_r)=\sum_sp^{k_0}M_{rs}y_s\in[A_{\max}]`$, and $`k_M=2h+k_0`$ works. $`\square`$

*(2g)* Let $`H\colon B\to B`$ be additive with $`H([A_{\max}])\subseteq[A_{\max}]`$ and $`H(A)=0`$. Then $`H=0`$.
*Proof.* Let $`y\in B`$ and $`M\ge0`$. By (e2), $`p^my=a+p^{m+M}w`$, so $`p^mH(y)=p^{m+M}H(w)`$, i.e. $`H(y)=p^MH(w)\in p^M[A_{\max}]`$. With $`H(y)=j(c_0)`$ and $`H(y)=p^Mj(c_M)`$, injectivity of $`j`$ gives $`c_0=p^Mc_M`$ for all $`M`$. So $`c_0=0`$ by (2a). $`\square`$

*(2h)* (h1) If $`a\in A`$ and $`\xi^h\mid a`$ in $`B`$, then $`\xi^h\mid a`$ in $`A`$. (h2) If $`c\in B`$ and $`\mu^h\mid\varphi(c)`$ in $`B`$, then $`\tau^h\mid c`$ in $`B`$.
*Proof.* (h1) For $`h=1`$: $`a=\xi c`$ gives $`\theta(a)=\theta_B(\xi)\theta_B(c)=0`$, so $`\xi\mid a`$ in $`A`$. Induction: if $`\xi^{h+1}\mid a`$, then $`a=\xi a'`$, and cancelling $`\xi\ne0`$ in the domain $`B`$ gives $`\xi^h\mid a'`$ in $`B`$, hence in $`A`$. (h2) For $`h=1`$, let $`\varphi(c)=\mu c'`$. Then $`\theta_B(\varphi^{j+1}(c))=\theta(\varphi^j(\mu))\theta_B(\varphi^j(c'))=0`$ for $`j\ge0`$, by (1e). By (e1), $`p^mc=a+\mu w`$. Since $`\theta_B(\varphi^{j+1}(\mu w))=0`$, $`\varphi(p)=p`$, and $`\theta_B\circ\varphi^{j+1}=\theta\circ\varphi^{j+1}`$ on $`A`$, we get $`\theta(\varphi^{j+1}(a))=0`$ for all $`j\ge0`$. So $`\tau\mid a`$ in $`A`$. Since $`\tau\mid\mu`$, $`\tau\mid p^mc`$, hence $`\tau\mid c`$ ($`p`$ is a unit in $`B`$). Induction: if $`\mu^{h+1}\mid\varphi(c)`$, then $`c=\tau c''`$ and $`\varphi(c)=\mu\varphi(c'')`$. Cancelling $`\mu\ne0`$ gives $`\mu^h\mid\varphi(c'')`$, so $`\tau^h\mid c''`$. $`\square`$

*(2i) (Contraction.)* Let $`V\subseteq[A_{\max}]`$, $`u_0\in A`$, $`h\ge0`$. Suppose every $`a\in V`$ has some $`a''\in V`$ with $`\xi^ha=u_0\varphi(a'')`$. Then for every $`a\in V`$ there is $`c\in A`$ with $`c=p^{h+1}a`$ in $`B`$.
*Proof.* For $`a\in V`$ choose $`y_a\in A_{\max}`$ with $`j(y_a)=a`$. We show by induction on $`k`$ the claim $`C(k)`$: for every $`a\in V`$ there are $`c\in A`$ and $`\gamma\in A_{\max}`$ with $`c=p^{h+1}y_a-p^k\tau^{h+1}\gamma`$. For $`C(0)`$, apply (2d) with $`(\nu,b)=(\tau,1)`$ and $`n=h+1`$. Assume $`C(k)`$. Let $`a\in V`$, take $`a''`$ as in the hypothesis, and take $`c,\gamma`$ for $`a''`$. Since $`\varphi(\tau)=\mu`$, applying $`\varphi`$ gives $`\varphi(c)=p^{h+1}\varphi(y_{a''})-p^k\mu^{h+1}\varphi(\gamma)`$. As $`j`$ is injective and commutes with $`\varphi`$, $`u_0\varphi(y_{a''})=\xi^hy_a`$. Using $`\mu=\xi\tau`$ and $`\xi=pX`$,
```math
u_0\varphi(c)=\xi^h\bigl(p^{h+1}y_a-p^{k+1}\tau^{h+1}\gamma'\bigr),\qquad \gamma'=u_0X\varphi(\gamma).
```
By (h1), $`u_0\varphi(c)=\xi^hc'`$ with $`c'\in A`$. Cancelling $`\xi^h`$ in $`B`$ gives $`c'=p^{h+1}y_a-p^{k+1}\tau^{h+1}\gamma'`$, which is $`C(k+1)`$. Now fix $`a`$ and choose $`c_k,\gamma_k`$ for each $`k`$. Then $`c_{k+1}-c_k\in p^kA_{\max}`$, so $`c_{k+1}-c_k\in(p,\xi)^k`$ by (2c). By (1c) there is $`c\in A`$ with $`c-c_k\in(p,\xi)^k\subseteq p^kA_{\max}`$. Then $`c-p^{h+1}y_a=(c-c_k)-p^k\tau^{h+1}\gamma_k\in p^kA_{\max}`$ for all $`k`$, so $`c=p^{h+1}y_a`$ by (2a). $`\square`$

**Step 3 (divisibility from approximation).** Let $`\delta,y\in A`$ with $`p\nmid\delta`$. Suppose that for every $`m`$ there is $`x_m\in A`$ with $`y-\delta x_m\in(p,\xi)^m`$. Then $`\delta\mid y`$.
*Proof.* The reduction $`\bar\delta`$ is nonzero, so $`\bar\delta^\sharp\ne0`$ by (1a). By (1c) and (1a), $`|\bar\xi^\sharp|<1`$. Choose $`N\ge1`$ with $`|\bar\xi^\sharp|^N\le|\bar\delta^\sharp|`$. Then $`\bar\delta\mid\bar\xi^N`$ by (1a), so $`\xi^N\in pA+\delta A`$. The monomial count of (1d), with $`N`$ in place of $`e`$, gives $`(p,\xi)^{Nm}\subseteq(p,\xi^N)^m\subseteq(p,\delta)^m\subseteq p^mA+\delta A`$. Hence $`y=p^mc_m+\delta d_m`$ for every $`m`$. Then $`\delta(d_m-d_{m+1})=p^m(pc_{m+1}-c_m)`$. Since $`p`$ is prime and $`p\nmid\delta`$, we get $`p^m\mid d_m-d_{m+1}`$. Let $`d=\lim d_m`$ ($`A`$ is $`p`$-adically complete). Then $`y-\delta d=p^mc_m+\delta(d_m-d)\in p^mA`$ for all $`m`$, so $`y=\delta d`$. $`\square`$

**Step 4 ($`S`$, $`S_B`$ and the adic basis).**

*(4a)* Put $`\mathbb F_q=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$. It is a finite subring of the domain $`\mathcal O^\flat`$ (by 1a), hence a finite field, hence perfect. By the cited theorem on [Witt vectors of a finite field](../library/serre_local_fields/assets/lib_witt_vectors_finite_field.md), $`W`$ is a complete discrete valuation ring with maximal ideal $`pW`$ and residue field $`\mathbb F_q`$. In $`W[[X]]`$, a series $`\sum f_iX^i`$ lies in $`(p,X)^n`$ if and only if $`f_i\in p^{n-i}W`$ for $`i< n`$. Through $`\alpha`$ (with $`p\mapsto p`$, $`X\mapsto z`$) this gives:
(S1) $`S/I\cong\mathbb F_q`$ is a field;
(S2) $`\bigcap_nI^n=0`$ and $`\bigcap_np^nS=0`$;
(S3) if $`s_{n+1}-s_n\in I^n`$ for all $`n`$, then there is $`s`$ with $`s-s_n\in I^n`$ for all $`n`$;
(S4) $`\bigcap_b(z^bS+pS)=pS`$.
For (S3), each coefficient converges in $`W`$, and the closed ideals $`p^{n-i}W`$ contain the coefficient tails. For (S4), $`f\in X^bW[[X]]+pW[[X]]`$ means $`f_i\in pW`$ for $`i< b`$.

*(4b)* (b1) $`S_B`$ is an $`S`$-subalgebra of $`B`$ containing $`S`$. (b2) $`u:=p^{-1}\in S_B`$, since $`pG(ux)=G(x)`$ for $`G\in\mathcal G`$. (b3) For $`S`$-linear $`f\colon A\to A`$, $`y\in S_B`$ and $`x\in B`$: $`\widehat f(yx)=y\widehat f(x)`$. In particular $`\widehat f`$ commutes with multiplication by $`p^n`$ and by elements of $`S`$, and preserves $`[A_{\max}]`$. (b4) If moreover $`f(A)\subseteq S`$, then $`\widehat f(B)\subseteq S_B`$.
*Proof of (b4).* Let $`G\in\mathcal G`$ and $`w\in[A_{\max}]`$, and put $`H(y)=G(\widehat f(y)w)-\widehat f(y)G(w)`$. $`H`$ is additive and preserves $`[A_{\max}]`$. For $`a\in A`$, $`\widehat f(a)=f(a)\in S`$, so $`H(a)=0`$ by $`S`$-linearity of $`G`$. By (2g), $`H=0`$. For $`x\in B`$, write $`x=p^{-m}w`$ with $`w\in[A_{\max}]`$. Since $`G(w)=p^mG(x)`$, we get $`G(\widehat f(y)x)=p^{-m}\widehat f(y)G(w)=\widehat f(y)G(x)`$. $`\square`$

*(4c)* Let $`\widehat\lambda_i`$ be the extension of $`A\xrightarrow{\lambda_i}S\subseteq A`$; it takes values in $`S_B`$ by (b4).
(c1) For $`a\in A`$ and $`n`$ there is a finite $`\Gamma_0\subseteq J`$ with $`a-\sum_{i\in\Gamma}\lambda_i(a)b_i\in I^nA`$ for every finite $`\Gamma\supseteq\Gamma_0`$.
(c2) If $`\lambda_i(a)=0`$ for all $`i`$, then $`a=0`$.
(c3) For $`y\in B`$ and $`M`$ there is a finite $`\Gamma_0`$ with $`y-\sum_{i\in\Gamma}b_i\widehat\lambda_i(y)\in p^M[A_{\max}]`$ for every finite $`\Gamma\supseteq\Gamma_0`$.
*Proof.* (c1) Write $`L(c)=\sum c(i)b_i`$ for finitely supported $`c\colon J\to S`$. By density, induction on $`n`$ gives $`c_n`$ with $`a-L(c_n)\in I^nA`$. Indeed, if $`a-L(c_n)=\sum_t\iota_ta_t`$ with $`\iota_t\in I^n`$, write $`a_t=L(c'_t)+r_t`$ with $`r_t\in IA`$; then $`a-L(c_n+\sum_t\iota_tc'_t)=\sum_t\iota_tr_t\in I^{n+1}A`$. By $`S`$-linearity and duality, $`\lambda_i(a)-c_n(i)=\lambda_i(a-L(c_n))\in I^n`$. For $`\Gamma\supseteq\Gamma_0:=\mathrm{supp}c_n`$, $`a-\sum_\Gamma\lambda_i(a)b_i=(a-L(c_n))+\sum_\Gamma(c_n(i)-\lambda_i(a))b_i\in I^nA`$. (c2) follows from (c1) and (1d). (c3) By (e2), $`p^my=a+p^{m+M}w`$. By (c1) and (1d), for $`\Gamma\supseteq\Gamma_0`$ we have $`a-\sum_\Gamma\lambda_i(a)b_i\in(p,z)^{e(m+M)}A\subseteq(p,\xi)^{m+M}\subseteq p^{m+M}A_{\max}`$; call it $`p^{m+M}w'`$. By (b3), $`p^m\widehat\lambda_i(y)=\lambda_i(a)+p^{m+M}\widehat\lambda_i(w)`$. Hence
```math
y-\sum_\Gamma b_i\widehat\lambda_i(y)=p^M\Bigl(w+w'-\sum_\Gamma b_i\widehat\lambda_i(w)\Bigr)\in p^M[A_{\max}].\qquad\square
```

**Step 5 (setup).** Let $`U'`$, $`F`$, $`F'`$ be as in (i) and (ii), with $`F'F=1`$.
(5a) $`\det U\cdot\det U'=(E\tau)^{h|d|}\ne0`$ in the domain $`B`$ (by 1d, 1e, 2c). So $`\det U\ne0`$, and $`U`$ is injective on $`B^d`$, because $`\mathrm{adj}(U)U=\det U`$.
(5b) For every $`t\in B^d`$, $`U(U't)=(E\tau)^ht`$. If $`Uy=E^hx`$ with $`x\in A^d`$, then $`U'x=\tau^hy`$, because $`U(U'x)=(E\tau)^hx=U(\tau^hy)`$.
(5c) Since $`E\mid\mu`$ and $`E\tau\mid\xi\tau=\mu`$, (2f) gives constants $`k`$ and $`n`$ such that:
(K) if $`y\in[A_{\max}]^d`$ and $`Uy=E^hw`$, then $`p^kw\in[A_{\max}]^d`$;
(N) if $`y\in[A_{\max}]^d`$ and $`U'y=(E\tau)^hw`$, then $`p^nw\in[A_{\max}]^d`$.

**Step 6 (the contraction set).** Let $`V\subseteq B`$ be the set of the elements $`p^{k+n}w_i`$ for which there exist $`x\in A^d`$, $`y,w\in B^d`$, an $`S`$-linear $`f\colon A\to A`$ and $`i\in d`$ with $`Uy=E^hx`$ and $`U\widehat f(y)=E^hw`$. We check the hypotheses of (2i) with $`u_0=\eta^hv^{-1}`$.

(V1) $`V\subseteq[A_{\max}]`$. By (5b), $`U'(E^hx)=(E\tau)^hy`$, with $`E^hx\in[A_{\max}]^d`$, so $`p^ny\in[A_{\max}]^d`$ by (N). Then $`p^n\widehat f(y)=\widehat f(p^ny)\in[A_{\max}]^d`$ by (b3), and $`U(p^n\widehat f(y))=E^h(p^nw)`$. So $`p^{k+n}w\in[A_{\max}]^d`$ by (K).

(V2) Let $`a=p^{k+n}w_i\in V`$, with data $`x,y,w,f,i`$. Put $`\tilde x=\psi(vE^hx)\in A^d`$, entrywise.
- Let $`t=U'\tilde x`$. By (5b), $`Ut=(E\tau)^h\tilde x`$. Applying $`\varphi`$ gives $`vUF\varphi(t)=\varphi(E\tau)^hvE^hx=\varphi(E\tau)^hvUy`$. Since $`v`$ is a unit and $`U`$ is injective, $`F\varphi(t)=\varphi(E\tau)^hy`$. So $`\varphi(t)=F'F\varphi(t)=\varphi(E)^h\mu^hF'y`$. By (h2), $`t=\tau^hy'`$ for some $`y'\in B^d`$.
- $`Uy'=E^h\tilde x`$: indeed $`\tau^hUy'=Ut=\tau^hE^h\tilde x`$, and $`\tau\ne0`$.
- $`f'=\psi\circ f\circ\varphi`$ is $`S`$-linear, since $`\varphi(S)\subseteq S`$. By (iv) there is $`w'`$ with $`U\widehat{f'}(y')=E^hw'`$. So $`a'':=p^{k+n}w'_i\in V`$.
- $`F\varphi(y')=\varphi(E)^hy`$: applying $`\varphi`$ to $`Uy'=E^h\tilde x`$ gives $`vUF\varphi(y')=\varphi(E)^hvE^hx=\varphi(E)^hvUy`$. Now cancel $`v`$ and use injectivity of $`U`$.
- $`\varphi\circ\widehat{f'}=\widehat f\circ\varphi`$: the difference is additive and preserves $`[A_{\max}]`$. It vanishes on $`A`$, since $`\varphi(\iota\psi f\varphi(a))=\iota f\varphi(a)=\widehat f(\varphi(a))`$. Apply (2g).
- Since $`F_{rs}\in S_B`$ and $`\varphi(E)\in S`$, (b3) gives

  $`\displaystyle \varphi(U\widehat{f'}(y'))=vUF\,\widehat f(\varphi(y'))=vU\,\widehat f(F\varphi(y'))=vU\varphi(E)^h\widehat f(y)=v\varphi(E)^hE^hw.`$

  The left side is also $`\varphi(E^hw')=\varphi(E)^h\varphi(w')`$. Since $`\varphi(E)\ne0`$ ($`\varphi`$ is injective on $`A\subseteq B`$), $`\varphi(w')=vE^hw`$.
- Hence $`\xi^ha=\eta^hE^hp^{k+n}w_i=\eta^hv^{-1}p^{k+n}\varphi(w'_i)=u_0\varphi(a'')`$.

By (2i), every $`a\in V`$ satisfies $`p^{h+1}a\in A`$.

**Step 7 (the module $`P`$, and $`Q`$, $`Z`$).** Let $`P=\{x\in A^d:\exists y\in S_B^d,\ Uy=E^hx\}`$. It is an $`S`$-submodule by (b1). For $`x\in P`$ fix such a $`y_x`$, with $`y_0=0`$.
(7a) If $`x\in A^d`$ and $`px\in P`$, then $`x\in P`$, with witness $`uy_{px}`$ (by b2). Let $`x,x'\in P`$ with $`zx=px'`$. Then $`p\mid zx_r`$, so $`p\mid x_r`$ ($`p`$ prime, $`p\nmid z`$). Hence $`x=px''`$ with $`x''\in P`$.
(7b) For $`x_1,\dots,x_r\in P`$ and $`a_1,\dots,a_r\in A`$: $`\sum a_jx_j=0`$ if and only if $`\sum a_jy_{x_j}=0`$. This holds because $`U\sum a_jy_{x_j}=E^h\sum a_jx_j`$, $`U`$ is injective, and $`E^h\ne0`$ in the domain $`B`$.
(7c) If $`x_1,\dots,x_r\in P`$ are $`S`$-linearly independent, then $`r\le|d|`$. Indeed, let $`\sum a_jx_j=0`$ with $`a_j\in A`$. Then $`\sum_ja_jy_{x_j}=0`$ by (7b). Apply $`\widehat\lambda_i`$ entrywise. Since the entries of $`y_{x_j}`$ lie in $`S_B`$, (b3) gives $`\sum_j\lambda_i(a_j)y_{x_j}=0`$, so $`\sum_j\lambda_i(a_j)x_j=0`$ by (7b), and $`\lambda_i(a_j)=0`$. As this holds for all $`i`$, $`a_j=0`$ by (c2). So the $`x_j`$ are $`A`$-linearly independent in $`A^d`$. Clearing denominators, they are linearly independent over $`\mathrm{Frac}(A)`$, so $`r\le|d|`$.
(7d) If $`x_1,\dots,x_r\in P`$ have $`S/I`$-linearly independent classes in $`P/IP`$, then they are $`S`$-linearly independent. Indeed, we first show by induction on $`b`$: if $`\sum t_jx_j\in pP`$, then $`t_j\in z^bS+pS`$ for all $`j`$. Since $`pP\subseteq IP`$, independence gives $`t_j=pt'_j+zt''_j`$. Then $`z\sum t''_jx_j\in pP`$, so $`\sum t''_jx_j\in pP`$ by (7a), and $`t''_j\in z^bS+pS`$ by induction. Now suppose $`\sum s_jx_j=0`$ with some $`s_j\ne0`$. By (S2), factor out the largest common power: $`s_j=p^as'_j`$ with some $`s'_{j}\notin pS`$. Since $`A^d`$ is $`p`$-torsion free, $`\sum s'_jx_j=0\in pP`$. So every $`s'_j`$ lies in $`\bigcap_b(z^bS+pS)=pS`$ by (S4), a contradiction.
(7e) By (7c) and (7d), $`\dim_{S/I}P/IP\le|d|`$. Choose $`q_1,\dots,q_r\in P`$ ($`r\le|d|`$) lifting a basis. They generate $`P`$. Indeed, let $`y\in P`$. Using $`P=\sum Sq_j+IP`$ repeatedly, as in (c1), we get $`s^{(n)}\in S^r`$ with $`y-\sum s^{(n)}_jq_j\in I^nP`$ and $`s^{(n+1)}-s^{(n)}\in I^n`$. By (S3) there is $`s`$ with $`s-s^{(n)}\in I^n`$. Then $`y-\sum s_jq_j\in I^nP\subseteq(I^nA)^d`$ for all $`n`$, so it vanishes by (1d).

Choose an injection $`\rho\colon\{1,\dots,r\}\to d`$. Let $`Q\in\mathrm{Mat}_d(A)`$ have column $`\rho(j)`$ equal to $`q_j`$ and its other columns $`0`$. Let $`Z`$ have column $`\rho(j)`$ equal to $`y_{q_j}`$ and its other columns $`0`$. Then every entry of $`Z`$ lies in $`S_B`$, and $`UZ=E^h\iota(Q)`$ column by column. The columns of $`Q`$ lie in $`P`$ and generate it.

**Step 8 (property (a)).** If $`y\in S_B^d`$ and $`Uy=E^hx`$, then $`x\in P`$, so $`x=\sum_js_jq_j=Qs`$ with $`s\in S^d`$.

**Step 9 (property (b)).** Let $`Uy=E^hx`$ with $`x\in A^d`$ and $`y\in B^d`$. Let $`p\nmid\delta`$ and $`l^{\mathsf T}Q=\delta g^{\mathsf T}`$, and put $`N=h+1+k+n`$.
(9a) Let $`i\in J`$. By (iv) there is $`w^{(i)}`$ with $`U\widehat\lambda_i(y)=E^hw^{(i)}`$. Each $`p^{k+n}w^{(i)}_r`$ lies in $`V`$, so by Step 6 there is $`z^{(i)}\in A^d`$ with $`z^{(i)}=p^Nw^{(i)}`$. Then $`p^N\widehat\lambda_i(y)\in S_B^d`$ by (4c) and $`U(p^N\widehat\lambda_i(y))=E^hz^{(i)}`$. By Step 8 there is $`s^{(i)}\in S^d`$ with $`Qs^{(i)}=z^{(i)}`$.
(9b) Fix $`m`$. By (c3), applied to the entries of $`y`$ with $`M=m+k`$, there are a finite $`\Gamma`$ (a union of the $`\Gamma_0`$) and $`\omega\in[A_{\max}]^d`$ with $`y-\sum_\Gamma b_i\widehat\lambda_i(y)=p^{m+k}\omega`$. Let $`D=p^Nx-\sum_\Gamma b_iz^{(i)}\in A^d`$ and $`y^\circ=p^Nu^{m+k}(y-\sum_\Gamma b_i\widehat\lambda_i(y))=p^N\omega\in[A_{\max}]^d`$. Then $`Uy^\circ=E^h(u^{m+k}D)`$. By (K), $`u^mD=p^ku^{m+k}D\in[A_{\max}]^d`$. So $`p^m\mid D_r`$ in $`A_{\max}`$, and $`D_r\in(p,\xi)^m`$ by (2c).
(9c) Let $`x_m=g\cdot\sum_\Gamma b_is^{(i)}\in A`$. Then $`\delta x_m=l^{\mathsf T}Q\sum_\Gamma b_is^{(i)}=l\cdot\sum_\Gamma b_iz^{(i)}`$, so $`p^N(l\cdot x)-\delta x_m=l\cdot D\in(p,\xi)^m`$.
(9d) By Step 3, $`\delta\mid p^N(l\cdot x)`$. If $`\delta c=pt`$, then $`p\mid c`$ ($`p`$ prime, $`p\nmid\delta`$), so $`\delta\mid t`$. Applying this $`N`$ times gives $`\delta\mid l\cdot x`$.

**Step 10 ($`\det Q\ne0`$).** Suppose $`\det Q=0`$. Since $`A`$ is a domain, there is $`l\in A^d\setminus\{0\}`$ with $`l^{\mathsf T}Q=0`$: take a nonzero solution over $`\mathrm{Frac}(A)`$ and clear denominators. Fix $`r\in d`$, and put $`x=\tau^he_r`$ and $`y=U'e_r`$. Then $`Uy=(E\tau)^he_r=E^hx`$ by (5b). For every $`m`$, take $`\delta=z^m`$ (so $`p\nmid\delta`$ by 1b, 1d) and $`g=0`$. Step 9 gives $`z^m\mid\tau^hl_r`$ for all $`m`$. So $`\tau^hl_r\in\bigcap_mI^mA=0`$ by (1d), and $`l_r=0`$ since $`\tau\ne0`$. Thus $`l=0`$, a contradiction. Hence $`\det Q\ne0`$, and $`Q`$, $`Z`$ have all the stated properties. $`\blacksquare`$

## Formalization

```lean
lemma exists_basis : ∃ Q Z, Q.det ≠ 0 ∧ (∀ i j, Z i j ∈ c.bicommutant) ∧ U * Z =
  c.E.1 ^ h • Q.map ainfToBPlus ∧ (∀ x y, (∀ i, y i ∈ c.bicommutant) → U *ᵥ y =
  c.E.1 ^ h • ainfToBPlus ∘ x → ∃ s : d → c.S, Q *ᵥ (↑) ∘ s = x) ∧
  ∀ x y, U *ᵥ y = c.E.1 ^ h • ainfToBPlus ∘ x → ∀ δ l g, ¬↑p ∣ δ → l ᵥ* Q = δ • g → δ ∣ l ⬝ᵥ x :=
```
