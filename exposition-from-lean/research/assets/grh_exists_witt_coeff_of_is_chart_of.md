---
type: lemma
title: 'Galois-compatible ratios in $B_{\max}$ are Witt coefficients up to a power of p'
status: draft
source:
  kind: note
depends_on: [grh_gap_dvd_extend_to_bplus, lib_infinite_galois_theory, lib_bdr_galois_invariants, lib_witt_vectors_finite_field, grh_period_ring_actions, grh_is_unit_smul_of_dvd_mu]
uses_definitions: [lib_amax_bmax, lib_ainf, grh_the_prime, grh_over_gp, grh_lift_chart, grh_is_chart_of, grh_chart_s, grh_chart_z, grh_adic_basis, grh_one_index, grh_extend_to_b_plus, grh_bicommutant, grh_amax_image, grh_bd_r_plus_2, grh_eps_root, lib_bdr, lib_bdr_plus, lib_fontaine_theta, lib_ainf_cyclotomic_elements, grh_series_equiv, lib_tilt_oc]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_witt_coeff_of_isChartOf"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "54-82"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$ with structure homomorphism $`j\colon\Gamma\to G_p`$, where $`G_p`$ is the absolute Galois group of $`\mathbb Q_p`$, and let $`c`$ be a [chart](../definitions/grh_lift_chart.md) that is a [chart](../definitions/grh_is_chart_of.md) for $`j`$, with positive integer $`f`$. Write $`\mathbb F_{p^f}=\{x\in\mathcal O_{C_p}^\flat : x^{p^f}=x\}`$, let $`W(\mathbb F_{p^f})`$ be its ring of $`p`$-typical Witt vectors, and let $`\iota_f\colon W(\mathbb F_{p^f})\to A_{\inf}`$ be the coefficient map into $`A_{\inf}`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md). Let $`b,b'\in B_{\max}=A_{\max}[1/p,1/\mu]`$ (Colmez's [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md)) with $`b'\neq0`$, and suppose that

```math
b'\cdot\bigl(j(g)\cdot b\bigr)=\bigl(j(g)\cdot b'\bigr)\cdot b\qquad\text{for every }g\in\Gamma .
```

Then there are $`m\in\mathbb N`$ and $`w\in W(\mathbb F_{p^f})`$ such that $`p^m b=\iota_f(w)\,b'`$ in $`B_{\max}`$, where $`\iota_f(w)`$ is viewed in $`B_{\max}`$ through the canonical map $`A_{\inf}\to B_{\max}`$.

## Proof

**Step 0 (notation and standing facts).** Write $`\Lambda=W(\mathbb F_{p^f})`$, $`\iota_\Lambda=\iota_f\colon\Lambda\to A_{\inf}`$ for the coefficient map of the statement, $`\alpha\colon\Lambda[[X]]\to A_{\inf}`$ for the chart map, $`S=\alpha(\Lambda[[X]])`$ for its [image](../definitions/grh_chart_s.md), and $`z=\alpha(X)=[\varpi^\flat]\in S`$ for the [image of the variable](../definitions/grh_chart_z.md). Let $`U=\alpha(A(X))\in S`$, a unit of $`A_{\inf}`$, and $`E=\alpha(X^eA(X)+p)=z^eU+p\in S`$. By axiom 7 of a [chart](../definitions/grh_lift_chart.md) there is $`v\in A_{\inf}^\times`$ with $`Ev=\xi`$. For the [cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) put $`\tau=[\varepsilon^{1/p}]-1`$ and $`\mu=[\varepsilon]-1`$. Then $`\mu=\tau\xi`$, and

```math
\xi-p=\sum_{i=1}^{p-1}\bigl([\varepsilon^{1/p}]^i-1\bigr)=\tau\kappa_0
```

for some $`\kappa_0\in A_{\inf}`$. The element $`\zeta=\theta([\varepsilon^{1/p}])`$ is a primitive $`p`$-th root of unity ([the chosen root](../definitions/grh_eps_root.md)), so $`\theta(\xi)=\sum_{i< p}\zeta^i=0`$, where $`\theta`$ is [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md).

Let $`x_0=\xi/p\in A_{\max}`$. Write $`\iota_{\max}\colon A_{\max}\to B^+=B_{\max}^+=A_{\max}[1/p]`$ for the localization map, $`\iota\colon A_{\inf}\to B^+`$ for the structure map (through $`A_{\max}`$), and $`I=\iota_{\max}(A_{\max})`$ for the [image](../definitions/grh_amax_image.md) of $`A_{\max}`$. The ring of the statement is $`B=B_{\max}=B^+[1/\mu]`$ ([period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md)). Let $`B_{\mathrm{dR}}^+=\varprojlim_nB^+/\xi^nB^+`$ be the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md), with completion map $`\kappa\colon B^+\to B_{\mathrm{dR}}^+`$. Let $`B_{\mathrm{dR}}=\mathrm{Frac}B_{\mathrm{dR}}^+`$ be the [de Rham field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md); $`B_{\mathrm{dR}}^+`$ is a discrete valuation ring, so $`B_{\mathrm{dR}}^+\subseteq B_{\mathrm{dR}}`$. We use the following standing facts about these structures.

- (P1) $`A_{\inf}`$ is $`p`$-torsion-free and $`p`$-adically complete and separated ($`A_{\inf}`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md)). $`A_{\max}`$ is $`p`$-torsion-free and $`p`$-adically complete and separated. It equals $`\varprojlim_nR_0/p^nR_0`$ for $`R_0=A_{\inf}[x_0]\cong A_{\inf}[X]/(pX-\xi)`$, and its elements are the convergent sums $`\sum_{n\ge0}a_nx_0^n`$ with $`a_n\in A_{\inf}`$ and $`a_n\to0`$ $`p`$-adically. Hence $`\iota_{\max}`$ is injective, $`p`$ is a unit of $`B^+`$, $`B^+\ne0`$ is a $`\mathbb Q_p`$-algebra, and every $`y\in B^+`$ has $`p^ky\in I`$ for some $`k`$.
- (P2) Parts 1–5 and 7–8 of [the period-ring actions](grh_period_ring_actions.md) give compatible $`G_p`$-actions on $`A_{\inf}`$, $`A_{\max}`$ and $`B^+`$. For $`g\in G_p`$, apply [the unit criterion for translates of divisors](grh_is_unit_smul_of_dvd_mu.md) of $`\mu`$ to $`(0,g)`$ and $`a=\mu`$, since $`\mu\mid\mu`$. Thus $`g(\mu)`$ maps to a unit of $`B`$, so $`g`$ extends uniquely to $`B=B^+[1/\mu]`$. Uniqueness gives the group law and the inverse extension from $`g^{-1}`$. On the completion, parts 9–10 of the period-ring actions apply with $`B^+`$ acting on itself by multiplication: evaluating scalar compatibility at $`1`$ gives $`g(\kappa(y))=\kappa(g(y))`$ for $`y\in B^+`$. The action extends to the fraction field $`B_{\mathrm{dR}}`$ by acting on numerator and denominator (parts 13 and 15). For the map $`\kappa_B`$ of Claim 4, the ring maps $`g\circ\kappa_B`$ and $`\kappa_B\circ g`$ therefore agree on $`B^+`$. By uniqueness of the map out of $`B^+[1/\mu]`$, they agree on $`B`$. $`\overline{\mathbb Q}_p`$ embeds $`G_p`$-equivariantly into $`B_{\mathrm{dR}}^+`$ ($`B_{\mathrm{dR}}^+`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md)). The structure maps preserve $`\mathbb Z_p`$-scalars. On $`B^+`$ the scalar map extends to $`\mathbb Q_p`$ because $`p`$ is invertible, and the maps $`B^+\to B`$, $`B^+\to B_{\mathrm{dR}}^+`$ and the two maps from these rings to $`B_{\mathrm{dR}}`$ respect these scalars. See part 6 of [the scalar structures on the period rings](grh_period_ring_actions.md).
- (P3) Let $`\mathfrak m=(p,z)\subseteq S`$. Claim 6a applies the adic basis construction to $`\{1\}\subset A_{\inf}`$. Under the [power series isomorphism](../definitions/grh_series_equiv.md), $`S`$ is complete at its maximal ideal $`\mathfrak m`$. The ring $`A_{\inf}`$ is $`p`$-torsion-free, $`z`$ acts injectively modulo $`p`$ because its reduction is nonzero in the domain $`\mathcal O_C^\flat`$, and the class of $`1`$ modulo $`\mathfrak m A_{\inf}`$ is nonzero because the reduction of $`z`$ is a nonunit. Thus the singleton extends to an adic basis containing $`1`$, and duality on $`s\cdot 1`$ gives the distinguished coordinate value $`s`$ for every $`s\in S`$. Accordingly, let $`(b_i,\lambda_i)_{i\in J}`$ be the [chosen adic basis](../definitions/grh_adic_basis.md) of $`A_{\inf}`$ over $`S`$ for $`\mathfrak m`$, and let $`i_0\in J`$ be the [chosen index](../definitions/grh_one_index.md), with $`\lambda_{i_0}(s)=s`$ for $`s\in S`$. Each $`\lambda_i\colon A_{\inf}\to S`$ is $`S`$-linear. Put $`L=\{\sum_jf_jb_j\}`$, the finite $`S`$-combinations. Density says $`A_{\inf}=L+\mathfrak mA_{\inf}`$, and duality says $`\lambda_i(\sum_jf_jb_j)=f_i`$. For $`i\in J`$ let $`\widehat\lambda_i\colon B^+\to B^+`$ be the [chosen extension](../definitions/grh_extend_to_b_plus.md) of $`\lambda_i`$ followed by $`S\subseteq A_{\inf}`$. So $`\widehat\lambda_i`$ is $`S`$-linear, $`\widehat\lambda_i(\iota(a))=\iota(\lambda_i(a))`$ for $`a\in A_{\inf}`$, and $`\widehat\lambda_i(I)\subseteq I`$. $`S`$ acts on $`B^+`$ through $`\iota`$. Let $`S_B`$ be the [bicommutant](../definitions/grh_bicommutant.md). Thus $`y\in S_B`$ if and only if $`G(yx)=yG(x)`$ for every $`x\in B^+`$ and every $`S`$-linear $`G\colon B^+\to B^+`$ with $`G(I)\subseteq I`$.

Additive maps commute with multiplication by integers; this is used without comment. We often write an element of $`A_{\inf}`$ for its image under $`\iota`$ when no confusion arises.

**Claim 1 ($`A_{\max}`$ modulo $`p`$).** Put $`\bar R=A_{\inf}/(p,\xi)`$. There is a surjective ring homomorphism $`\rho\colon A_{\max}\to\bar R[X]`$ with kernel $`pA_{\max}`$, $`\rho(a)=\bar a`$ for $`a\in A_{\inf}`$ and $`\rho(x_0)=X`$.

*Proof.* The projection $`A_{\max}\to R_0/pR_0`$ is surjective, because its composite with $`R_0\to A_{\max}`$ is the reduction map. Its kernel is $`pA_{\max}`$. Indeed, let $`(x_n)_n`$ be a compatible sequence, $`x_n\in R_0/p^nR_0`$, with $`x_1=0`$. Then $`x_n=py_n`$ with $`y_n\in R_0/p^{n-1}R_0`$ uniquely determined, because $`R_0\subseteq A_{\inf}[1/p]`$ is $`p`$-torsion-free. The $`y_{n+1}`$ are compatible, so they define $`y\in A_{\max}`$ with $`py=(x_n)_n`$. Finally $`R_0/pR_0\cong A_{\inf}[X]/(p,pX-\xi)=A_{\inf}[X]/(p,\xi)=\bar R[X]`$, with $`x_0\mapsto X`$. $`\square`$

**Claim 2 (regularity).** Let $`a\in A_{\inf}`$ and $`\pi_a=\xi-pa`$.

1. For $`n,s\in\mathbb N`$ and $`w\in A_{\max}`$: if $`p^s\mid(x_0-a)^nw`$ in $`A_{\max}`$, then $`p^s\mid w`$.
2. $`\iota(\pi_a)`$ is a nonzerodivisor of $`B^+`$.
3. If $`y\in B^+`$ and $`\iota(\pi_a)^n\mid y`$ for every $`n`$, then $`y=0`$.

*Proof.* (1) Induction on $`s`$; $`s=0`$ is trivial. Put $`P=(x_0-a)^n`$. If $`p^{s+1}\mid Pw`$, then $`\rho(P)\rho(w)=0`$. The polynomial $`\rho(P)=(X-\bar a)^n`$ is monic, hence a nonzerodivisor of $`\bar R[X]`$, so $`\rho(w)=0`$ and $`w=pw_1`$ by Claim 1. Then $`p^{s+1}\mid pPw_1`$, so $`p^s\mid Pw_1`$ by $`p`$-torsion-freeness. By induction $`p^s\mid w_1`$, so $`p^{s+1}\mid w`$.

(2) In $`A_{\max}`$, $`\pi_a=p(x_0-a)`$. Let $`\pi_ay=0`$ with $`y\in B^+`$, and write $`p^ky=\iota_{\max}(w)`$. Then $`p(x_0-a)w=0`$ in $`A_{\max}`$, so $`(x_0-a)w=0`$. Hence $`p^s\mid(x_0-a)w`$ for all $`s`$, so $`p^s\mid w`$ for all $`s`$ by (1). Thus $`w=0`$ by separatedness, and $`y=0`$.

(3) Suppose $`y\ne0`$, and write $`p^ky=\iota_{\max}(b)`$ with $`b\ne0`$. By separatedness $`b=p^jc`$ with $`c\notin pA_{\max}`$, so $`\rho(c)\ne0`$. Let $`D`$ be its degree, and put $`n=D+1`$. Write $`y=\pi_a^nw'`$ with $`w'\in B^+`$, and $`p^mw'=\iota_{\max}(w)`$. Then

```math
\iota_{\max}(p^{m+j}c)=p^{m+k}y=\iota_{\max}\bigl(p^{k+n}(x_0-a)^nw\bigr),
```

so $`p^{m+j}c=p^{k+n}(x_0-a)^nw`$ in $`A_{\max}`$. If $`k+n>m+j`$, torsion-freeness gives $`c\in pA_{\max}`$, which is false. Otherwise put $`s=m+j-k-n`$. Then $`(x_0-a)^nw=p^sc`$, so $`w=p^sw''`$ by (1), and torsion-freeness gives $`c=(x_0-a)^nw''`$. Hence $`\rho(c)=(X-\bar a)^n\rho(w'')`$ with $`\rho(w'')\ne0`$, a polynomial of degree at least $`n=D+1`$. This is a contradiction. $`\square`$

**Claim 3 ($`z`$, $`\xi`$ and $`\mu`$).**

1. $`e\ge1`$, and $`\pi_v=\xi-pv=z^eUv`$.
2. $`\iota(z)`$, $`\iota(\xi)`$ and $`\iota(\mu)`$ are nonzerodivisors of $`B^+`$. In particular $`\iota(z)^n`$ and $`\iota(\mu)`$ are nonzero.
3. If $`y\in B^+`$ and $`\iota(z)^n\mid y`$ for all $`n`$, then $`y=0`$. If $`\iota(\xi)^n\mid y`$ for all $`n`$, then $`y=0`$.

*Proof.* (1) Suppose $`e=0`$, so $`E=U+p`$. From $`Ev=\xi`$ and $`\theta(\xi)=0`$, with $`v`$ a unit, we get $`\theta(E)=0`$, so $`\theta(U)=-p`$. But $`U`$ is a unit of $`A_{\inf}`$, so $`\theta(U)`$ is a unit of $`\mathcal O_{C_p}`$, while $`p`$ is not. Hence $`e\ge1`$, and $`\xi-pv=(E-p)v=z^eUv`$.

(2) If $`zy=0`$, then $`\pi_vy=z^{e-1}Uv\cdot zy=0`$, so $`y=0`$ by Claim 2(2) with $`a=v`$. For $`\xi=\pi_0`$, use Claim 2(2) with $`a=0`$. If $`\tau y=0`$, then $`\pi_1y=(\xi-p)y=\kappa_0\tau y=0`$, so $`y=0`$ by Claim 2(2) with $`a=1`$. Products of nonzerodivisors are nonzerodivisors, so $`\mu=\tau\xi`$ is one. A nonzerodivisor of the nonzero ring $`B^+`$ is nonzero.

(3) If $`z^{en}\mid y`$, then $`\pi_v^n=z^{en}(Uv)^n`$ divides $`y`$, since $`Uv`$ is a unit. So the first assertion follows from Claim 2(3) with $`a=v`$, and the second from Claim 2(3) with $`a=0`$. $`\square`$

**Claim 4 (embeddings into $`B_{\mathrm{dR}}`$).** The map $`\kappa\colon B^+\to B_{\mathrm{dR}}^+`$ is injective. There is a unique ring homomorphism $`\kappa_B\colon B\to B_{\mathrm{dR}}`$ extending $`\kappa`$, namely $`\kappa_B(y\mu^{-d})=\kappa(y)\kappa(\mu)^{-d}`$, and it is injective.

*Proof.* The kernel of $`\kappa`$ is $`\bigcap_n\xi^nB^+`$, which is $`0`$ by Claim 3(3). Since $`\mu\ne0`$ in $`B^+`$ (Claim 3(2)), $`\kappa(\mu)`$ is a nonzero element of the field $`B_{\mathrm{dR}}`$, hence invertible. The universal property of the localization $`B=B^+[1/\mu]`$ gives a unique $`\kappa_B`$ extending $`\kappa`$, with the stated formula; it is the canonical map $`B\to B_{\mathrm{dR}}`$. If $`\kappa_B(y\mu^{-d})=0`$, then $`\kappa(y)=0`$, so $`y=0`$. $`\square`$

**Claim 5 (approximation and separation).**

1. If $`y\in B^+`$ and for every $`m`$ there is $`w_m\in A_{\max}`$ with $`y=p^m\iota_{\max}(w_m)`$, then $`y=0`$.
2. For $`y\in B^+`$ and $`m\in\mathbb N`$ there are $`k\in\mathbb N`$, $`a\in A_{\inf}`$ and $`w\in A_{\max}`$ with $`p^ky=\iota(a)+p^{k+m}\iota_{\max}(w)`$.

*Proof.* (1) $`y=\iota_{\max}(w_0)`$, and $`\iota_{\max}(w_0)=\iota_{\max}(p^mw_m)`$ gives $`w_0=p^mw_m`$ for all $`m`$ by injectivity. So $`w_0=0`$ by separatedness.

(2) Write $`p^{k_0}y=\iota_{\max}(b)`$ with $`b=\sum_na_nx_0^n`$ as in (P1), and put $`M=k_0+m`$. Choose $`N`$ with $`a_n\in p^MA_{\inf}`$ for $`n\ge N`$, and write $`a_n=p^Ma_n'`$ there. Then $`a_n'\to0`$, and $`b'=\sum_{n\ge N}a'_nx_0^n\in A_{\max}`$ satisfies $`\sum_{n\ge N}a_nx_0^n=p^Mb'`$ (compare partial sums). Also $`p^N\sum_{n< N}a_nx_0^n=\sum_{n< N}a_np^{N-n}\xi^n`$, the image of some $`a\in A_{\inf}`$. Hence $`p^Nb=a+p^{N+M}b'`$, and $`p^{N+k_0}y=\iota(a)+p^{(N+k_0)+m}\iota_{\max}(b')`$. Take $`k=N+k_0`$ and $`w=b'`$. $`\square`$

**Claim 6 (decomposition modulo $`z`$).** For $`b\in A_{\max}`$ there are $`a\in A_{\inf}`$ and $`w\in A_{\max}`$ with $`pb=a+zw`$.

*Proof.* By Claim 3(1), $`\xi=Ev=pv+zg`$ with $`g=z^{e-1}Uv\in A_{\inf}`$. Put $`y_1=x_0-v\in A_{\max}`$, so that $`py_1=\xi-pv=zg`$. Then $`x_0^n=(v+y_1)^n=v^n+y_1Q_n`$ with $`Q_n=\sum_{k=1}^n\binom nkv^{n-k}y_1^{k-1}\in A_{\max}`$, so $`px_0^n=pv^n+zgQ_n`$. Write $`b=\sum_na_nx_0^n`$. Then

```math
pb=\sum_na_npv^n+z\,g\sum_na_nQ_n .
```

Both sums converge, because $`a_n\to0`$ and $`A_{\inf}`$, $`A_{\max}`$ are $`p`$-adically complete. The first sum, computed in $`A_{\inf}`$, maps to its sum in $`A_{\max}`$, because $`A_{\inf}\to A_{\max}`$ maps $`p^kA_{\inf}`$ into $`p^kA_{\max}`$ and $`A_{\max}`$ is separated. $`\square`$

**Claim 6a (existence of the adic basis).** There exist an $`\mathfrak m`$-adic basis $`(b_i,\lambda_i)_{i\in J}`$ of $`A_{\inf}`$ over $`S`$ and an index $`i_0\in J`$ with $`\lambda_{i_0}(s)=s`$ for every $`s\in S`$.

*Proof.* This proof uses only Step 0, Claim 3(1), and Claim 9 (none of which use (P3)).

(a) *Properties of $`\mathcal O_C^\flat`$, $`A_{\inf}`$, and $`z`$.* By [the tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md), $`\mathcal O_C^\flat`$ is a perfect ring of characteristic $`p`$, the map $`x\mapsto x^\sharp\in\mathcal O_C`$ is multiplicative, and $`x\mapsto((x^{1/p^n})^\sharp)_{n\ge0}`$ identifies $`\mathcal O_C^\flat`$ multiplicatively and bijectively with the sequences $`(y_n)_{n\ge0}`$ in $`\mathcal O_C`$ satisfying $`y_{n+1}^p=y_n`$. Since $`y_n^{p^n}=y_0=x^\sharp`$ and $`\mathcal O_C`$ is a domain, $`x=0`$ if and only if $`x^\sharp=0`$; in particular $`1\ne0`$ in $`\mathcal O_C^\flat`$ and $`\mathcal O_C^\flat`$ is a domain. Moreover, for $`x,y\in\mathcal O_C^\flat`$ with sequences $`(x_n),(y_n)`$, since $`\mathcal O_C=\{a\in\mathbb C_p:|a|\le1\}`$ is a valuation ring we may assume $`|y^\sharp|\le|x^\sharp|`$. If $`x=0`$ then $`y=0=x\cdot0`$; if $`x\ne0`$ then $`|y_n|^{p^n}=|y^\sharp|\le|x^\sharp|=|x_n|^{p^n}`$ gives $`|y_n|\le|x_n|`$, so $`q_n=y_n/x_n\in\mathcal O_C`$ satisfies $`q_{n+1}^p=q_n`$ and defines $`q\in\mathcal O_C^\flat`$ with $`xq=y`$. Thus $`\mathcal O_C^\flat`$ is a valuation ring, hence a local domain with maximal ideal $`\mathfrak m^\flat=\mathcal O_C^\flat\setminus(\mathcal O_C^\flat)^\times`$ and residue field $`k^\flat=\mathcal O_C^\flat/\mathfrak m^\flat`$.

By $`A_{\inf}`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md), $`A_{\inf}/pA_{\inf}=\mathcal O_C^\flat`$ via the zeroth Witt coordinate (sending $`[u]`$ to $`u`$), so $`pA_{\inf}`$ is a prime ideal of $`A_{\inf}`$. Since $`A_{\inf}`$ is also $`p`$-torsion-free and $`p`$-adically separated, $`A_{\inf}`$ is a domain: any nonzero $`a,b\in A_{\inf}`$ write as $`a=p^ra'`$, $`b=p^sb'`$ with $`p\nmid a'`$ and $`p\nmid b'`$, whence $`p\nmid a'b'`$ and $`ab=p^{r+s}a'b'\ne0`$. By Step 0 and [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md), $`(\varepsilon^{1/p})^\sharp=\theta([\varepsilon^{1/p}])=\zeta\ne1=1^\sharp`$, so $`\varepsilon^{1/p}\ne1`$ in $`\mathcal O_C^\flat`$. In the characteristic-$`p`$ domain $`\mathcal O_C^\flat`$, $`(\varepsilon^{1/p}-1)\sum_{i=0}^{p-1}(\varepsilon^{1/p})^i=(\varepsilon^{1/p})^p-1=(\varepsilon^{1/p}-1)^p`$, so $`\xi\bmod p=(\varepsilon^{1/p}-1)^{p-1}\ne0`$ and $`p\nmid\xi`$ in $`A_{\inf}`$. By Claim 3(1), $`e\ge1`$ and $`\xi-pv=z^eUv`$. If $`p\mid z`$ in $`A_{\inf}`$ then $`p\mid z^eUv+pv=\xi`$, a contradiction; hence $`p\nmid z`$ in $`A_{\inf}`$, and in particular $`z\ne0`$. Next, $`z=[\varpi^\flat]`$ is a nonunit of $`A_{\inf}`$ (chart axioms 4 and 8). Hence $`\varpi^\flat`$ is a nonunit of $`\mathcal O_C^\flat`$ (if $`\varpi^\flat u=1`$ then $`z[u]=[\varpi^\flat u]=1`$), so $`\varpi^\flat\in\mathfrak m^\flat`$. Also $`1\notin\mathfrak mA_{\inf}=(p,z)A_{\inf}`$, since reducing $`1=pa+zb`$ modulo $`p`$ would give $`1=\varpi^\flat\bar b`$ in $`\mathcal O_C^\flat`$.

(b) *Injectivity of $`\alpha\colon\Lambda[[X]]\to A_{\inf}`$.* Let $`q\colon A_{\inf}=W(\mathcal O_C^\flat)\to W(k^\flat)`$ be the ring homomorphism induced by $`\mathcal O_C^\flat\twoheadrightarrow k^\flat`$. Since $`\varpi^\flat\in\mathfrak m^\flat`$, we have $`q(z)=q([\varpi^\flat])=[0]=0`$. By Claim 9, $`\mathbb F_{p^f}=\{x\in\mathcal O_C^\flat:x^{p^f}=x\}`$ is a finite field, so the composite $`\mathbb F_{p^f}\hookrightarrow\mathcal O_C^\flat\twoheadrightarrow k^\flat`$ is a ring homomorphism between fields, hence injective. Acting coordinatewise on Witt vectors, $`q\circ\iota_\Lambda\colon\Lambda=W(\mathbb F_{p^f})\to W(k^\flat)`$ is therefore injective. Now suppose $`F\in\Lambda[[X]]`$ is nonzero with $`\alpha(F)=0`$. Let $`r\in\mathbb N`$ be the least index with nonzero coefficient in $`F`$, and write $`F=X^rG`$ with $`G\in\Lambda[[X]]`$ and $`G(0)\ne0`$. Then $`z^r\alpha(G)=\alpha(F)=0`$ in the domain $`A_{\inf}`$, so $`\alpha(G)=0`$ as $`z\ne0`$. Writing $`G=G(0)+XG_1`$ gives $`\iota_\Lambda(G(0))+z\,\alpha(G_1)=0`$ in $`A_{\inf}`$. Applying $`q`$ yields $`q(\iota_\Lambda(G(0)))=0`$, whence $`G(0)=0`$ by injectivity of $`q\circ\iota_\Lambda`$, a contradiction. Thus $`\alpha`$ is injective and restricts to the $`\Lambda`$-algebra isomorphism $`\Lambda[[X]]\xrightarrow{\sim}S`$ sending $`X`$ to $`z`$ ([the power series algebra isomorphism](../definitions/grh_series_equiv.md) onto $`S`$).

(c) *Maximality of $`\mathfrak m`$ and $`\mathfrak m`$-adic completeness of $`S`$.* By Claim 9 and [Witt vectors of a finite field](../library/serre_local_fields/assets/lib_witt_vectors_finite_field.md), $`\Lambda=W(\mathbb F_{p^f})`$ is a complete discrete valuation ring with maximal ideal $`p\Lambda`$ and residue field $`\mathbb F_{p^f}`$. Under $`\Lambda[[X]]\xrightarrow{\sim}S`$, the ideal $`\mathfrak m=(p,z)`$ corresponds to $`(p,X)\subseteq\Lambda[[X]]`$. The ring homomorphism $`\Lambda[[X]]\to\Lambda/p\Lambda\cong\mathbb F_{p^f}`$, $`F\mapsto F(0)\bmod p\Lambda`$, is surjective with kernel $`(p,X)`$ (writing $`F=F(0)+XF_1`$), so $`S/\mathfrak m\cong\mathbb F_{p^f}`$ is a field and $`\mathfrak m`$ is maximal in $`S`$. Moreover, for $`n\ge1`$ and $`F=\sum_{j\ge0}c_jX^j\in\Lambda[[X]]`$, we have $`F\in(p,X)^n`$ if and only if $`c_j\in p^{n-j}\Lambda`$ for all $`0\le j< n`$: in any sum $`\sum_{r=0}^np^{n-r}X^rG_r`$, the coefficient of $`X^j`$ ($`j< n`$) receives terms only from $`r\le j`$, each in $`p^{n-r}\Lambda\subseteq p^{n-j}\Lambda`$; conversely, if $`c_j=p^{n-j}d_j`$ for $`j< n`$, then $`F=\sum_{j=0}^{n-1}p^{n-j}X^jd_j+X^n\sum_{m\ge0}c_{n+m}X^m\in(p,X)^n`$. If $`F\in\bigcap_{n\ge1}(p,X)^n`$, then for every $`j\ge0`$ and $`k\ge1`$, taking $`n=j+k`$ gives $`c_j\in p^k\Lambda`$, so $`c_j=0`$ and $`F=0`$. Given a compatible sequence $`(\bar F_n)_{n\ge1}\in\varprojlim_{n\ge1}\Lambda[[X]]/(p,X)^n`$ with lifts $`F_n\in\Lambda[[X]]`$, we have $`F_{n+1}-F_n\in(p,X)^n`$, so for each $`j\ge0`$ and $`m\ge n>j`$ telescoping gives $`(F_m)_j-(F_n)_j\in p^{n-j}\Lambda`$. By $`p`$-adic completeness of $`\Lambda`$, there is $`c_j\in\Lambda`$ with $`c_j-(F_n)_j\in p^{n-j}\Lambda`$ for all $`n>j`$. Then $`F=\sum_{j\ge0}c_jX^j`$ satisfies $`F-F_n\in(p,X)^n`$ for every $`n\ge1`$. Thus $`\Lambda[[X]]\xrightarrow{\sim}\varprojlim_n\Lambda[[X]]/(p,X)^n`$, so $`S`$ is $`\mathfrak m`$-adically complete and separated.

(d) *Construction of the adic basis and coordinate fixing $`S`$.* Since $`S/\mathfrak m`$ is a field and $`1\notin\mathfrak mA_{\inf}`$ by (a), the class of $`1`$ in the $`(S/\mathfrak m)`$-vector space $`A_{\inf}/\mathfrak mA_{\inf}`$ is nonzero. Extend it to an $`(S/\mathfrak m)`$-basis $`(\bar b_i)_{i\in J}`$ of $`A_{\inf}/\mathfrak mA_{\inf}`$ with $`i_0\in J`$ indexing the class of $`1`$, and lift each $`\bar b_i`$ to $`b_i\in A_{\inf}`$, taking $`b_{i_0}=1`$. Let $`F=\bigoplus_{i\in J}Se_i`$ be the free $`S`$-module on $`J`$ and let $`\beta\colon F\to A_{\inf}`$ be the $`S`$-linear map $`\sum_if_ie_i\mapsto\sum_if_ib_i`$. Because $`(\bar b_i)_{i\in J}`$ spans $`A_{\inf}/\mathfrak mA_{\inf}`$, we have density $`A_{\inf}=\beta(F)+\mathfrak mA_{\inf}`$. Because $`(\bar b_i)_{i\in J}`$ is $`(S/\mathfrak m)`$-linearly independent, any $`x=\sum_if_ie_i\in F`$ with $`\beta(x)\in\mathfrak mA_{\inf}`$ has $`f_i\in\mathfrak m`$ for all $`i`$, so $`x\in\mathfrak mF=(p,z)F`$.

We note a general induction step for $`a,t\in S`$: if (i) $`\beta(x)\in(a,t)A_{\inf}`$ implies $`x\in(a,t)F`$ for all $`x\in F`$, and (ii) $`aw=ty`$ implies $`y\in aA_{\inf}`$ for all $`y,w\in A_{\inf}`$, then for every $`n\in\mathbb N`$ and $`x\in F`$, $`\beta(x)\in(t^n,a)A_{\inf}`$ implies $`x\in(t^n,a)F`$. Indeed, $`n=0`$ is trivial since $`(1,a)=S`$; assuming the statement for $`n`$ and writing $`\beta(x)=t^{n+1}v+au`$ with $`v,u\in A_{\inf}`$, we have $`\beta(x)\in(a,t)A_{\inf}`$, so (i) gives $`x=tc+au'`$ with $`c,u'\in F`$. Then $`a(u-\beta(u'))=t(\beta(c)-t^nv)`$, so (ii) gives $`\beta(c)-t^nv=aw`$ for some $`w\in A_{\inf}`$, whence $`\beta(c)\in(t^n,a)A_{\inf}`$. By the induction hypothesis $`c=t^nc'+au''`$ with $`c',u''\in F`$, and therefore $`x=t^{n+1}c'+a(u'+tu'')\in(t^{n+1},a)F`$.

Apply this first with $`a=p`$ and $`t=z`$: (i) was just verified, and (ii) ($`pw=zy\Rightarrow y\in pA_{\inf}`$) holds because $`pA_{\inf}`$ is prime and $`p\nmid z`$ by (a). Thus for every $`n\in\mathbb N`$, $`\beta(x)\in(z^n,p)A_{\inf}`$ implies $`x\in(z^n,p)F`$. Apply it a second time for fixed $`n\in\mathbb N`$ with $`a=z^n`$ and $`t=p`$: (i) is the implication just proved, while (ii) ($`z^nw=py\Rightarrow y\in z^nA_{\inf}`$) follows by induction on $`k\in\mathbb N`$ from $`z^{k+1}w=py`$: writing $`z(z^kw)=py`$ gives $`z^kw=pc`$ for some $`c\in A_{\inf}`$ (by $`p`$-primality and $`p\nmid z`$), the induction hypothesis gives $`c=z^kc'`$, and $`p`$-torsion-freeness of $`A_{\inf}`$ cancels $`p`$ from $`py=z(pc)=p(z^{k+1}c')`$ to give $`y=z^{k+1}c'`$. Therefore $`\beta(x)\in(p^n,z^n)A_{\inf}`$ implies $`x\in(p^n,z^n)F`$ for every $`n\in\mathbb N`$. Since $`\mathfrak m^{2n}=(p,z)^{2n}\subseteq(p^n,z^n)\subseteq\mathfrak m^n`$ (every generator $`p^jz^{2n-j}`$ with $`0\le j\le2n`$ has $`j\ge n`$ or $`2n-j\ge n`$), we conclude that for every $`n\in\mathbb N`$ and $`x\in F`$,

```math
\beta(x)\in\mathfrak m^{2n}A_{\inf}\implies x\in\mathfrak m^nF .
```

From $`A_{\inf}=\beta(F)+\mathfrak mA_{\inf}`$ and the fact that $`\beta(F)`$ is an $`S`$-submodule, induction on $`m\ge1`$ gives $`A_{\inf}=\beta(F)+\mathfrak m^mA_{\inf}`$ (if $`s\in\mathfrak m^m`$ and $`y=\beta(x)+\sum_kt_ky_k`$ with $`t_k\in\mathfrak m`$, then $`sy=\beta(sx)+\sum_k(st_k)y_k\in\beta(F)+\mathfrak m^{m+1}A_{\inf}`$). Fix $`i\in J`$ and let $`\pi_i\colon F\to S`$ be the $`i`$-th coordinate projection $`\sum_jf_je_j\mapsto f_i`$. For each $`n\ge1`$ and $`y\in A_{\inf}`$, choose $`x_n\in F`$ with $`y-\beta(x_n)\in\mathfrak m^{2n}A_{\inf}`$ and set $`\bar\lambda_{i,n}(y)=\pi_i(x_n)\bmod\mathfrak m^n\in S/\mathfrak m^n`$. If also $`y-\beta(x_n')\in\mathfrak m^{2n}A_{\inf}`$, then $`\beta(x_n-x_n')\in\mathfrak m^{2n}A_{\inf}`$, so $`x_n-x_n'\in\mathfrak m^nF`$ and $`\pi_i(x_n)-\pi_i(x_n')\in\mathfrak m^n`$; hence $`\bar\lambda_{i,n}\colon A_{\inf}\to S/\mathfrak m^n`$ is well-defined and $`S`$-linear. Since $`\mathfrak m^{2(n+1)}A_{\inf}\subseteq\mathfrak m^{2n}A_{\inf}`$, the maps $`\bar\lambda_{i,n}`$ are compatible with the transition projections $`S/\mathfrak m^{n+1}\to S/\mathfrak m^n`$. Because $`S`$ is $`\mathfrak m`$-adically complete and separated by (c), they determine a unique $`S`$-linear map $`\lambda_i\colon A_{\inf}\to S`$ with $`\lambda_i(y)\bmod\mathfrak m^n=\bar\lambda_{i,n}(y)`$ for all $`n\ge1`$ and $`y\in A_{\inf}`$. For any $`x=\sum_jf_je_j\in F`$, taking $`x_n=x`$ at every level gives $`\lambda_i(\beta(x))-f_i\in\mathfrak m^n`$ for all $`n\ge1`$, whence $`\lambda_i(\sum_jf_jb_j)=f_i`$ by $`\mathfrak m`$-adic separatedness of $`S`$. Thus $`(b_i,\lambda_i)_{i\in J}`$ is an $`\mathfrak m`$-adic basis of $`A_{\inf}`$ over $`S`$. Finally, for every $`s\in S`$, since $`b_{i_0}=1`$ we have $`s=sb_{i_0}=\beta(se_{i_0})`$, so duality gives $`\lambda_{i_0}(s)=s`$. $`\square`$

**Claim 7 (adic approximation).**

1. For $`a\in A_{\inf}`$ and $`n\in\mathbb N`$ there is a finite $`F\subseteq J`$ with $`a-\sum_{i\in F}\lambda_i(a)b_i\in\mathfrak m^nA_{\inf}`$.
2. Every element of $`\mathfrak m^{en}A_{\inf}`$ maps to $`p^nA_{\max}`$.

*Proof.* (1) First, $`A_{\inf}=L+\mathfrak m^nA_{\inf}`$ for every $`n`$, by induction. The case $`n=1`$ is density. If it holds for $`n`$, let $`s\in\mathfrak m^n`$ and $`x\in A_{\inf}`$, and write $`x=l+\sum_kt_kx_k`$ with $`l\in L`$, $`t_k\in\mathfrak m`$. Then $`sx=sl+\sum_k(st_k)x_k\in L+\mathfrak m^{n+1}A_{\inf}`$, since $`L`$ is an $`S`$-submodule. So $`\mathfrak m^nA_{\inf}\subseteq L+\mathfrak m^{n+1}A_{\inf}`$, and the case $`n+1`$ follows. Now write $`a=\sum_jf_jb_j+r`$ with $`f`$ finitely supported and $`r\in\mathfrak m^nA_{\inf}`$. By $`S`$-linearity $`\lambda_i(\mathfrak m^nA_{\inf})\subseteq\mathfrak m^n`$. By duality, $`\lambda_i(a)-f_i=\lambda_i(r)\in\mathfrak m^n`$. Let $`F`$ be the support of $`f`$. Then

```math
a-\sum_{i\in F}\lambda_i(a)b_i=r+\sum_{i\in F}\bigl(f_i-\lambda_i(a)\bigr)b_i\in\mathfrak m^nA_{\inf}.
```

(2) $`\mathfrak m^e`$ is generated by the $`p^rz^{e-r}`$ with $`0\le r\le e`$. For $`r\ge1`$ these lie in $`pA_{\inf}`$. For $`r=0`$, $`z^e=U^{-1}(E-p)=U^{-1}(v^{-1}\xi-p)\in pA_{\inf}+\xi A_{\inf}`$. Hence $`\mathfrak m^{en}A_{\inf}\subseteq(pA_{\inf}+\xi A_{\inf})^n`$, which is generated by the $`p^r\xi^{n-r}`$. In $`A_{\max}`$, $`p^r\xi^{n-r}=p^nx_0^{n-r}\in p^nA_{\max}`$. $`\square`$

**Claim 8 (extended coordinates and $`S_B`$).**

1. If $`H\colon B^+\to B^+`$ is additive, $`H(I)\subseteq I`$, and $`H(\iota(a))=0`$ for all $`a\in A_{\inf}`$, then $`H=0`$.
2. $`\widehat\lambda_i(x)\in S_B`$ for all $`i\in J`$ and $`x\in B^+`$.
3. $`\iota(S)\subseteq S_B`$. For $`y\in S_B`$, $`x\in B^+`$ and $`i\in J`$, $`\widehat\lambda_i(yx)=y\widehat\lambda_i(x)`$, and $`\widehat\lambda_{i_0}(y)=y`$.
4. If $`v'\in S_B`$ is a nonzerodivisor of $`B^+`$, $`u\in B^+`$ and $`v'u\in S_B`$, then $`u\in S_B`$.
5. If $`y\in B^+`$ and $`\widehat\lambda_i(y)=0`$ for every $`i\in J`$, then $`y=0`$.
6. For $`y\in S_B`$ there is $`m_0`$ such that for every $`m\ge m_0`$ there are $`w\in\Lambda`$ and $`x\in B^+`$ with $`p^my=\iota(\iota_\Lambda(w))+\iota(z)x`$.

*Proof.* (1) Let $`x'\in B^+`$ and $`m\in\mathbb N`$. Claim 5(2) gives $`p^kx'=\iota(a)+p^{k+m}\iota_{\max}(w)`$. Then $`p^kH(x')=p^{k+m}H(\iota_{\max}(w))`$, so $`H(x')=p^mH(\iota_{\max}(w))`$, with $`H(\iota_{\max}(w))\in I`$. This holds for every $`m`$, so $`H(x')=0`$ by Claim 5(1).

(2) Let $`G`$ be $`S`$-linear with $`G(I)\subseteq I`$. Fix $`w\in I`$, and put $`H(x')=G(\widehat\lambda_i(x')w)-\widehat\lambda_i(x')G(w)`$. It is additive, and $`H(I)\subseteq I`$ because $`\widehat\lambda_i`$ and $`G`$ preserve $`I`$ and $`I`$ is a subring. For $`a\in A_{\inf}`$, $`H(\iota(a))=G(\lambda_i(a)\cdot w)-\lambda_i(a)\cdot G(w)=0`$ by $`S`$-linearity, since $`\lambda_i(a)\in S`$. By (1), $`H=0`$. For a general $`w\in B^+`$ choose $`k`$ with $`p^kw\in I`$. Then $`p^kG(\widehat\lambda_i(x)w)=G(\widehat\lambda_i(x)p^kw)=p^k\widehat\lambda_i(x)G(w)`$, and $`p^k`$ is a unit. So $`\widehat\lambda_i(x)\in S_B`$.

(3) For $`s\in S`$, $`G(\iota(s)x)=s\cdot G(x)=\iota(s)G(x)`$ by $`S`$-linearity. The second assertion is the definition of $`S_B`$ applied to $`G=\widehat\lambda_i`$. With $`x=1=\iota(1)`$ and $`i=i_0`$, $`\widehat\lambda_{i_0}(y)=y\,\iota(\lambda_{i_0}(1))=y`$, since $`1\in S`$.

(4) For $`G`$ as above and $`x\in B^+`$, $`v'G(ux)=G(v'ux)=v'uG(x)`$. Cancel $`v'`$.

(5) Fix $`m`$. Claim 5(2) gives $`p^ky=\iota(a)+p^{k+m}\iota_{\max}(w)`$. By Claim 7 there is a finite $`F`$ with $`a-\sum_{i\in F}\lambda_i(a)b_i\in\mathfrak m^{e(k+m)}A_{\inf}`$, whose image in $`B^+`$ is $`p^{k+m}\iota_{\max}(w')`$ with $`w'\in A_{\max}`$. Let $`T(x)=x-\sum_{i\in F}\iota(b_i)\widehat\lambda_i(x)`$. It is additive, $`T(I)\subseteq I`$, $`T(y)=y`$ by hypothesis, and $`T(\iota(a))=\iota\bigl(a-\sum_{i\in F}\lambda_i(a)b_i\bigr)=p^{k+m}\iota_{\max}(w')`$. Hence

```math
p^ky=T(p^ky)=p^{k+m}\bigl(\iota_{\max}(w')+T(\iota_{\max}(w))\bigr),
```

and $`T(\iota_{\max}(w))=\iota_{\max}(w'')`$ for some $`w''\in A_{\max}`$. So $`y=p^m\iota_{\max}(w'+w'')`$ for every $`m`$, and $`y=0`$ by Claim 5(1).

(6) Write $`p^ky=\iota_{\max}(b)`$. Claim 6 gives $`pb=a+zw_1`$, so $`p^{k+1}y=\iota(a)+\iota(z)\iota_{\max}(w_1)`$. Apply $`\widehat\lambda_{i_0}`$. By (3), $`\widehat\lambda_{i_0}(p^{k+1}y)=p^{k+1}y`$. By $`S`$-linearity,

```math
p^{k+1}y=\iota(\lambda_{i_0}(a))+\iota(z)\,\widehat\lambda_{i_0}(\iota_{\max}(w_1)).
```

Write $`\lambda_{i_0}(a)=\alpha(F)`$ with $`F\in\Lambda[[X]]`$, and $`F=F(0)+XF_1`$. Since $`\alpha`$ is a $`\Lambda`$-algebra map, $`\alpha(F)=\iota_\Lambda(F(0))+z\alpha(F_1)`$. So $`p^{k+1}y=\iota\iota_\Lambda(F(0))+\iota(z)x_1`$ with $`x_1=\iota(\alpha(F_1))+\widehat\lambda_{i_0}(\iota_{\max}(w_1))`$. Take $`m_0=k+1`$. For $`m\ge m_0`$, multiply by $`p^{m-m_0}`$, using $`p^{m-m_0}\iota_\Lambda(F(0))=\iota_\Lambda(p^{m-m_0}F(0))`$. $`\square`$

**Claim 9 (the coefficient ring).** Every nonzero $`w\in\Lambda`$ is $`p^rt`$ with $`r\in\mathbb N`$ and $`t\in\Lambda^\times`$. $`\Lambda`$ has a finite $`\mathbb Z_p`$-basis $`e_1,\dots,e_s`$, and $`\iota_\Lambda`$ is compatible with $`\mathbb Z_p`$.

*Proof.* Let $`k=\mathbb F_{p^f}=\{x\in\mathcal O_{C_p}^\flat:x^{p^f}=x\}`$. It contains $`0`$ and $`1`$ and is closed under products. It is closed under sums and negatives, because $`x\mapsto x^{p^f}`$ is a ring endomorphism of the characteristic-$`p`$ ring $`\mathcal O_{C_p}^\flat`$. A nonzero $`x\in k`$ satisfies $`x^{p^f-1}=1`$, since $`\mathcal O_{C_p}^\flat`$ is a domain, so $`x^{p^f-2}\in k`$ is its inverse. The domain $`\mathcal O_{C_p}^\flat`$ contains at most $`p^f`$ roots of $`X^{p^f}-X`$, so $`k`$ is a finite field, hence perfect. By [Witt vectors of a finite field](../library/serre_local_fields/assets/lib_witt_vectors_finite_field.md), $`\Lambda=W(k)`$ is a discrete valuation ring with maximal ideal $`p\Lambda`$, which gives the first assertion. The same result shows that $`\Lambda`$ is a free $`\mathbb Z_p`$-module of finite rank. The map $`\iota_\Lambda`$ is induced by $`k\subseteq\mathcal O_{C_p}^\flat`$ and is functorial in the coefficient ring, so it is compatible with $`W(\mathbb F_p)=\mathbb Z_p`$. $`\square`$

**Step 1 (descent to an algebraic number).** Let $`H=j(\Gamma)`$, an open subgroup of $`G_p`$ ([groups](../definitions/grh_over_gp.md) over $`G_p`$), hence closed. By [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`K=\overline{\mathbb Q}_p^{H}`$ is a finite extension of $`\mathbb Q_p`$ and $`H=\mathrm{Gal}(\overline{\mathbb Q}_p/K)=G_K`$. By Claim 4, $`\kappa_B(b')\ne0`$. Put $`x=\kappa_B(b)\kappa_B(b')^{-1}\in B_{\mathrm{dR}}`$. For $`g\in\Gamma`$ and $`\sigma=j(g)`$, (P2) gives $`\sigma x=\kappa_B(\sigma b)\kappa_B(\sigma b')^{-1}`$, with $`\kappa_B(\sigma b')=\sigma\kappa_B(b')\ne0`$. Applying $`\kappa_B`$ to the hypothesis gives $`\kappa_B(b')\kappa_B(\sigma b)=\kappa_B(\sigma b')\kappa_B(b)`$, so $`\sigma x=x`$. Thus $`x`$ is fixed by $`G_K`$. By [the Galois invariants](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_galois_invariants.md) of $`B_{\mathrm{dR}}`$, $`x`$ is the image of some $`a\in K`$. We write $`a`$ also for its image in $`B_{\mathrm{dR}}^+\subseteq B_{\mathrm{dR}}`$. Then

```math
\kappa_B(b)=a\,\kappa_B(b').
```

**Step 2 (common denominator).** Write $`b=B_0\mu^{-d}`$ and $`b'=B_1\mu^{-d}`$ in $`B`$, with $`B_0,B_1\in B^+`$ and a common $`d`$. Since $`b'\ne0`$, $`B_1\ne0`$. Multiplying Step 1 by $`\kappa_B(\mu)^d`$ gives $`\kappa(B_0)=a\,\kappa(B_1)`$ in $`B_{\mathrm{dR}}`$, hence in $`B_{\mathrm{dR}}^+`$.

**Step 3 (a nonzero coordinate).** By Claim 8(5) and $`B_1\ne0`$, there is $`i\in J`$ with $`y_1:=\widehat\lambda_i(B_1)\ne0`$. Put $`y_0=\widehat\lambda_i(B_0)`$. Apply [the divisibility lemma for chart extensions](../assets/grh_gap_dvd_extend_to_bplus.md). Use the index set $`\{0,1\}`$, the coefficients $`a_0=1`$ and $`a_1=-a`$ (both in $`K=\overline{\mathbb Q}_p^{j(\Gamma)}`$), the $`S`$-linear endomorphism $`f=(S\subseteq A_{\inf})\circ\lambda_i`$ of $`A_{\inf}`$ (whose chosen extension is $`\widehat\lambda_i`$), and the family $`(B_0,B_1)`$. Its hypothesis that $`c`$ is a [chart](../definitions/grh_is_chart_of.md) for $`j`$ holds. It gives

```math
\kappa(B_0)-a\,\kappa(B_1)\ \bigm|\ \kappa(y_0)-a\,\kappa(y_1)\qquad\text{in }B_{\mathrm{dR}}^+.
```

The divisor is $`0`$ by Step 2, so $`\kappa(y_0)=a\,\kappa(y_1)`$.

**Step 4 (removing the power of $`z`$).** Let $`\mathcal N`$ be the set of $`n\in\mathbb N`$ with $`\iota(z)^n\mid y_0`$ and $`\iota(z)^n\mid y_1`$. It contains $`0`$ and is downward closed. It is bounded, since otherwise $`y_1=0`$ by Claim 3(3). Let $`n=\max\mathcal N`$, and write $`y_\ell=\iota(z)^n\gamma_\ell`$ ($`\ell=0,1`$) with $`\gamma_\ell\in B^+`$. Then $`\iota(z)`$ does not divide both $`\gamma_0`$ and $`\gamma_1`$, since otherwise $`n+1\in\mathcal N`$. Next, $`\kappa(z)^n\kappa(\gamma_1)=\kappa(y_1)\ne0`$ by Claim 4, so $`\kappa(z)^n\ne0`$. Cancelling it in the field $`B_{\mathrm{dR}}`$ from $`\kappa(z)^n\kappa(\gamma_0)=a\kappa(z)^n\kappa(\gamma_1)`$ gives

```math
\kappa(\gamma_0)=a\,\kappa(\gamma_1).
```

Moreover $`\gamma_\ell\in S_B`$. Indeed, $`\iota(z)^n=\iota(z^n)\in S_B`$ by Claim 8(3), and it is a nonzerodivisor by Claim 3(2). Also $`\iota(z)^n\gamma_\ell=y_\ell\in S_B`$ by Claim 8(2). So Claim 8(4) applies.

**Step 5 (Witt coefficients).** Apply Claim 8(6) to $`\gamma_0`$ and $`\gamma_1`$, and take $`M`$ at least both thresholds. This gives $`w_\ell\in\Lambda`$ and $`u_\ell\in B^+`$ with

```math
p^M\gamma_\ell=\iota(\iota_\Lambda(w_\ell))+\iota(z)u_\ell\qquad(\ell=0,1).
```

Put $`\omega_\ell=\kappa(\iota(\iota_\Lambda(w_\ell)))`$, $`\bar z=\kappa(\iota(z))`$ and $`\bar u_\ell=\kappa(u_\ell)`$. Multiplying Step 4 by $`p^M`$ gives $`\omega_0+\bar z\bar u_0=a\omega_1+a\bar z\bar u_1`$, that is,

```math
D:=a\,\omega_1-\omega_0=\bar z\,(\bar u_0-a\bar u_1).
```

**Step 6 ($`D=0`$).** Suppose $`D\ne0`$.

(i) Let $`h`$ be the degree of the minimal polynomial of $`a`$ over $`\mathbb Q_p`$, and let $`e_1,\dots,e_s`$ be the $`\mathbb Z_p`$-basis of $`\Lambda`$ from Claim 9. Let $`P\subseteq B_{\mathrm{dR}}`$ be the $`\mathbb Q_p`$-span of the elements $`a^q\kappa(\iota\iota_\Lambda(e_r))`$, $`0\le q< h`$, $`1\le r\le s`$. The embedding $`\overline{\mathbb Q}_p\to B_{\mathrm{dR}}^+`$ is a $`\mathbb Q_p`$-algebra map, and $`\kappa\circ\iota\circ\iota_\Lambda`$ is a ring map compatible with $`\mathbb Z_p`$ (P2, Claim 9). Hence the following hold. $`a^h`$ is a $`\mathbb Q_p`$-combination of $`1,\dots,a^{h-1}`$. Each product $`\kappa\iota\iota_\Lambda(e_r)\kappa\iota\iota_\Lambda(e_{r'})=\kappa\iota\iota_\Lambda(e_re_{r'})`$ is a $`\mathbb Z_p`$-combination of the $`\kappa\iota\iota_\Lambda(e_{r''})`$. And $`1=\kappa\iota\iota_\Lambda(1)`$ and $`\omega_0,\omega_1`$ are $`\mathbb Z_p`$-combinations of them. So $`P`$ is a finite-dimensional $`\mathbb Q_p`$-subalgebra of $`B_{\mathrm{dR}}`$ containing $`1`$, $`a`$, $`\omega_0`$, $`\omega_1`$, and $`D\in P`$. For $`0\ne D\in P`$, multiplication by $`D`$ is an injective $`\mathbb Q_p`$-linear endomorphism of $`P`$, because $`B_{\mathrm{dR}}`$ is a field. It is therefore surjective, so $`D^{-1}\in P`$.

(ii) Let $`\pi_1,\dots,\pi_d`$ be a $`\mathbb Q_p`$-basis of $`P`$; $`d\ge1`$ since $`1\in P`$. As $`D\ne0`$, Step 5 gives $`\bar z\ne0`$ and $`\bar z^{-1}=D^{-1}(\bar u_0-a\bar u_1)`$. For each $`k`$,

```math
\bar z^{-1}\pi_k=(\pi_kD^{-1})\,\bar u_0-(\pi_kD^{-1}a)\,\bar u_1 ,
```

with $`\pi_kD^{-1},\pi_kD^{-1}a\in P`$. Expand these in the basis $`(\pi_l)`$ with coefficients in $`\mathbb Q_p`$, which lies in $`\kappa(B^+)`$ because $`B^+`$ is a $`\mathbb Q_p`$-algebra and $`\kappa`$ is $`\mathbb Q_p`$-linear. This gives $`\bar z^{-1}\pi_k=\sum_lc_{kl}\pi_l`$ with $`c_{kl}\in\kappa(B^+)`$.

(iii) Let $`C=(c_{kl})`$ and $`\Delta(X)=\det(X\cdot1_d-C)`$, a monic polynomial of degree $`d`$ with coefficients $`\delta_q=\kappa(\beta_q)`$, $`\beta_q\in B^+`$. In the commutative ring $`B_{\mathrm{dR}}`$, $`(\bar z^{-1}1_d-C)(\pi_l)_l=0`$. Multiplying by the adjugate matrix gives $`\Delta(\bar z^{-1})\pi_k=0`$ for all $`k`$. Some $`\pi_k\ne0`$, so $`\Delta(\bar z^{-1})=0`$. Multiplying $`\bar z^{-d}+\sum_{q< d}\delta_q\bar z^{-q}=0`$ by $`\bar z^{d-1}`$ gives

```math
\bar z^{-1}=-\sum_{q< d}\delta_q\bar z^{\,d-1-q}=\kappa(\beta),\qquad \beta=-\sum_{q< d}\beta_q\,\iota(z)^{d-1-q}\in B^+ .
```

Then $`\kappa(\iota(z)\beta)=1=\kappa(1)`$, so $`\iota(z)\beta=1`$ by Claim 4. Thus $`\iota(z)`$ is a unit of $`B^+`$ and divides both $`\gamma_0`$ and $`\gamma_1`$, contradicting Step 4. Hence $`D=0`$:

```math
a\,\omega_1=\omega_0 .
```

**Step 7 ($`w_1\ne0`$).** Suppose $`w_1=0`$. Then $`\omega_0=a\omega_1=0`$, so $`\iota(\iota_\Lambda(w_0))=0`$ by Claim 4. Step 5 then gives $`p^M\gamma_\ell=\iota(z)u_\ell`$ for $`\ell=0,1`$, so $`\gamma_\ell=\iota(z)\,p^{-M}u_\ell`$. Thus $`\iota(z)`$ divides both, contradicting Step 4.

**Step 8 (conclusion).** By Claim 9, $`w_1=p^rt`$ with $`r\in\mathbb N`$ and $`t\in\Lambda^\times`$. Put $`w=t^{-1}w_0\in\Lambda`$ and $`\omega=\kappa(\iota(\iota_\Lambda(w)))`$. Step 6 gives $`p^ra\,\kappa\iota\iota_\Lambda(t)=\omega_0`$. Multiplying by $`\kappa\iota\iota_\Lambda(t^{-1})`$ gives $`p^ra=\omega`$. By Step 1, writing $`\iota_\Lambda(w)`$ also for its image in $`B`$ under $`A_{\inf}\to B^+\to B`$,

```math
\kappa_B(p^rb)=p^ra\,\kappa_B(b')=\omega\,\kappa_B(b')=\kappa_B\bigl(\iota_\Lambda(w)\,b'\bigr).
```

Since $`\kappa_B`$ is injective (Claim 4), $`p^rb=\iota_f(w)\,b'`$ in $`B_{\max}`$. This is the statement with $`m=r`$. $`\blacksquare`$

## Formalization

```lean
lemma exists_witt_coeff_of_isChartOf (hc : c.IsChartOf 𝒥.toGp) {b b' : Bcris} (h₀ : b' ≠ 0) (h :
  ∀ g, b' * 𝒥.toGp g • b =
  toGp g • b' * b) : ∃ m, ∃ w : WittFq c.f, p ^ m * b = (w : Ainf) * b' := by
```
