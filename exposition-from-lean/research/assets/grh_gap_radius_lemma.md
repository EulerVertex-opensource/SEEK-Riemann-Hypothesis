---
type: lemma
title: "Radius lemma: Frobenius twist of a frame is a fixed matrix times a unit over A_max"
status: draft
source:
  kind: note
depends_on: [grh_gap_tau_mul_z_pow_dvd, grh_gap_tau_mul_z_dvd_smul_sub, grh_gap_exists_tau_mul_e_eq_mul_eps_tilt_pow_sub, grh_period_ring_actions]
uses_definitions: [lib_ainf_cyclotomic_elements, lib_amax_bmax, grh_lift_chart, grh_chart_s, grh_chart_z, grh_chart_e, grh_fixes_theta_z, grh_bicommutant, grh_eps_tilt, grh_frob_e, grh_fixes_lambda, lib_ainf, grh_amax_image, grh_extend_to_b_plus, grh_coord0, grh_one_index, grh_chart_phi, grh_frob_gal]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.radius_lemma"
  module: "Lib.PadicHodge.Comparison.CrystallineLimit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Comparison/CrystallineLimit.lean"
  lines: "60-155"
---

## Statement

Let $`p`$ be a prime and let $`c=(f,\alpha,A(X),\varpi^\flat,e)`$ be a [chart](../definitions/grh_lift_chart.md), with [image subalgebra](../definitions/grh_chart_s.md) $`S\subseteq A_{\inf}`$, coordinate $`z=\alpha(X)`$ [↗](../definitions/grh_chart_z.md) and [element](../definitions/grh_chart_e.md) $`E=z^e\alpha(A)+p\in S`$. Write $`\tau=[\varepsilon^{1/p}]-1\in A_{\inf}`$ for the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`B^+`$ for the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`A_{\max}[1/p]`$, and $`\iota=\iota_{B^+/A_{\inf}}\colon A_{\inf}\to B^+`$ for the structure homomorphism.

Let $`t\in G_p`$ (the absolute Galois group of $`\mathbb Q_p`$) [fix](../definitions/grh_fixes_theta_z.md) $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$, and assume $`t\cdot z=[\varepsilon]\,z`$ in $`A_{\inf}`$, where $`\varepsilon`$ is the [distinguished element](../definitions/grh_eps_tilt.md) of $`\mathcal O^\flat`$. Let $`d`$ be a finite index set, let $`Z,Z'\in M_d(B^+)`$ with all entries of $`Z`$ in the [bicommutant](../definitions/grh_bicommutant.md) $`S_B`$ and $`Z'Z=E^h\cdot1`$ for some $`h\in\mathbb N`$, and let $`G\in M_d(A_{\inf})`$ satisfy $`t\cdot Z=Z\,\iota(G)`$. Let $`l\in\mathbb N`$ with $`3e\le p^l`$, and let $`b\in\mathbb N`$. Write $`\varphi`$ for the Frobenius endomorphism, applied entrywise, and $`\varphi^l(E)`$ for the [Frobenius iterate](../definitions/grh_frob_e.md) of $`E`$.

Then there are $`V\in\mathrm{GL}_d(A_{\max})`$, with $`A_{\max}`$ [Colmez's ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), and $`C\in M_d(B^+)`$ such that:

- $`g\cdot C=C`$ for every $`g\in G_p`$ that [fixes](../definitions/grh_fixes_lambda.md) $`W(\mathbb F_{p^f})`$ pointwise;
- $`\varphi^l(Z)=\varphi^l(E)^b\,C\,V`$, with $`V`$ viewed in $`M_d(B^+)`$;
- for all $`A,\delta\in\mathbb N`$ with $`eA\le p^l\delta`$ and every $`x\in S^d`$, the vector $`p^{4\delta}x`$ lies in the $`S`$-span of the set of $`y\in S^d`$ for which there is $`r\in\mathbb N^d`$ with $`\iota(E)^A\mid\bigl(V\,\iota(y)\bigr)_i-r_i`$ in $`B^+`$ for every $`i\in d`$.

## Proof

**Step 0 (notation and standing facts).** Write $`\Lambda=W(\mathbb F_{p^f})`$, $`\iota_\Lambda\colon\Lambda\to A_{\inf}`$ for its structure map, $`\alpha`$ for the chart map and $`U=\alpha(A(X))\in S`$, a unit of $`A_{\inf}`$. By axiom 7 of a [chart](../definitions/grh_lift_chart.md) there is a unit $`v\in A_{\inf}^\times`$ with $`Ev=\xi`$. Write $`\iota_{\max}\colon A_{\max}\to B^+`$ for the localization map, $`I=\iota_{\max}(A_{\max})`$ for its [image](../definitions/grh_amax_image.md), $`x_0=\xi/p\in A_{\max}`$, and $`u=p^{-1}\in B^+`$. We use the following standing facts about the [period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), which are part of the structures in which the statement is formulated.

- (P1) $`A_{\max}`$ is $`p`$-torsion-free and $`p`$-adically complete and separated, and its elements are the convergent sums $`\sum_{n\ge0}a_nx_0^n`$ with $`a_n\in A_{\inf}`$, $`a_n\to0`$ $`p`$-adically. Hence $`\iota_{\max}`$ is injective, $`p`$ is a unit of $`B^+`$, and every $`y\in B^+`$ has $`p^ky\in I`$ for some $`k`$.
- (P2) By parts 1–5 of [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), the [product monoid](../definitions/grh_frob_gal.md) $`M=\mathbb N\times G_p`$ with multiplication $`(n,g)(k,h)=(n+k,gh)`$ (acting on $`A_{\inf}=W(\mathcal O^\flat)`$ by Witt functoriality from the Galois action and Frobenius on $`\mathcal O^\flat`$) acts by unital ring endomorphisms on $`A_{\max}`$ and $`B^+`$, compatibly with the $`A_{\inf}`$-scalars on $`A_{\max}`$ and with the $`A_{\max}`$- and $`A_{\inf}`$-scalars on $`B^+`$. Restricting via $`g\mapsto(0,g)`$ yields $`G_p`$-actions by unital ring endomorphisms on $`A_{\inf}`$, $`A_{\max}`$ and $`B^+`$ (part 7), which are ring automorphisms since $`G_p`$ is a group (with inverse given by $`g^{-1}`$), and are compatible with $`\iota`$ and $`\iota_{\max}`$ (parts 2, 4, 5 and 8, evaluated at $`1`$). Each $`g\in G_p`$ fixes $`p=p\cdot 1`$, hence fixes $`u=p^{-1}`$ in $`B^+`$ (as $`p(g\cdot u)=g\cdot(pu)=1`$). The Frobenius $`\varphi`$ is the action of $`(1,1)\in M`$, hence a unital ring endomorphism of $`A_{\inf}`$, $`A_{\max}`$ and $`B^+`$ satisfying $`\varphi\circ\iota=\iota\circ\varphi`$ (part 5 at $`m=(1,1)`$ and $`x=1`$). Because $`(0,g)(1,1)=(1,g)=(1,1)(0,g)`$ in $`M`$, the $`G_p`$-action commutes with $`\varphi`$ on $`A_{\inf}`$, $`A_{\max}`$ and $`B^+`$, and hence with $`\varphi^l`$ for every $`l\in\mathbb N`$ by induction on $`l`$. Since $`z=[\varpi^\flat]`$ (axiom 8) and the Witt vector Frobenius satisfies $`\varphi[x]=[x^p]=[x]^p`$, we have $`\varphi(z)=z^p`$. By the [Frobenius of the chart](../definitions/grh_chart_phi.md), $`\varphi(S)\subseteq S`$.

Galois elements and $`\varphi`$ act on matrices entrywise, so $`g\cdot(MN)=(g\cdot M)(g\cdot N)`$ and $`\varphi(MN)=\varphi(M)\varphi(N)`$. To lighten notation we often write an element of $`A_{\inf}`$ (for instance $`z,E,\tau,[\varepsilon]`$, or an element of $`S`$) also for its image under $`\iota`$; divisibility in $`A_{\inf}`$ is always stated as such.

**Claim 1 ($`A_{\max}`$ modulo $`p`$).** Put $`\bar R=A_{\inf}/(p,\xi)`$. There is a surjective ring homomorphism $`\rho\colon A_{\max}\to\bar R[X]`$ with kernel $`pA_{\max}`$, with $`\rho(a)=\bar a`$ for $`a\in A_{\inf}`$ and $`\rho(x_0)=X`$.

*Proof.* Let $`R_0=A_{\inf}[x_0]\subseteq A_{\inf}[1/p]`$. It is $`p`$-torsion-free, and $`R_0\cong A_{\inf}[X]/(pX-\xi)`$ by the definition of $`A_{\max}`$, which also gives $`A_{\max}=\varprojlim_nR_0/p^nR_0`$. The projection $`A_{\max}\to R_0/pR_0`$ is surjective, because its composite with the canonical map $`R_0\to A_{\max}`$ is the reduction map. Its kernel is $`pA_{\max}`$. Indeed, if $`(x_n)_n`$ is a compatible sequence with $`x_1=0`$, then $`x_n=py_n`$ with $`y_n\in R_0/p^{n-1}R_0`$ uniquely determined, because $`R_0`$ is $`p`$-torsion-free. The $`y_{n+1}`$ are compatible and define $`y\in A_{\max}`$ with $`py=(x_n)_n`$. (This is the case of a principal ideal in Stacks Project, Tag 05GG.) Finally $`R_0/pR_0\cong A_{\inf}[X]/(p,pX-\xi)=A_{\inf}[X]/(p,\xi)=\bar R[X]`$, with $`x_0\mapsto X`$. $`\square`$

**Claim 2 (regularity).** Let $`a\in A_{\inf}`$ and $`\pi_a=\xi-pa`$.

1. For $`n,s\in\mathbb N`$ and $`w\in A_{\max}`$: if $`p^s`$ divides $`(x_0-a)^nw`$ in $`A_{\max}`$, then $`p^s\mid w`$.
2. $`\iota(\pi_a)`$ is a nonzerodivisor of $`B^+`$.
3. If $`y\in B^+`$ and $`\iota(\pi_a)^n\mid y`$ in $`B^+`$ for every $`n`$, then $`y=0`$.

*Proof.* (1) Induction on $`s`$; the case $`s=0`$ is trivial. Put $`P=(x_0-a)^n`$. If $`p^{s+1}\mid Pw`$, then $`\rho(P)\rho(w)=0`$. Since $`\rho(P)=(X-\bar a)^n`$ is monic, it is a nonzerodivisor of $`\bar R[X]`$, so $`\rho(w)=0`$ and $`w=pw_1`$ by Claim 1. Then $`p^{s+1}\mid pPw_1`$, so $`p^s\mid Pw_1`$ because $`A_{\max}`$ is $`p`$-torsion-free. By induction $`p^s\mid w_1`$, so $`p^{s+1}\mid w`$.

(2) In $`A_{\max}`$ we have $`\pi_a=p(x_0-a)`$. Let $`\pi_ay=0`$ with $`y\in B^+`$, and write $`p^ky=\iota_{\max}(w)`$. Then $`p(x_0-a)w=0`$ in $`A_{\max}`$, so $`(x_0-a)w=0`$. Hence $`p^s\mid(x_0-a)w`$ for every $`s`$, so $`p^s\mid w`$ for every $`s`$ by (1), and $`w=0`$ by separatedness. Thus $`y=0`$.

(3) Suppose $`y\ne0`$, and write $`p^ky=\iota_{\max}(b)`$ with $`b\ne0`$. By separatedness $`b=p^jc`$ with $`c\notin pA_{\max}`$, so $`\rho(c)\ne0`$; let $`D`$ be its degree and put $`n=D+1`$. Write $`y=\pi_a^nw'`$ with $`w'\in B^+`$ and $`p^mw'=\iota_{\max}(w)`$. Then $`\iota_{\max}(p^{m+j}c)=p^{m+k}y=\iota_{\max}\bigl(p^{k+n}(x_0-a)^nw\bigr)`$, so $`p^{m+j}c=p^{k+n}(x_0-a)^nw`$ in $`A_{\max}`$. If $`k+n>m+j`$, torsion-freeness gives $`c\in pA_{\max}`$, which is false. Otherwise put $`s=m+j-k-n`$. Then $`(x_0-a)^nw=p^sc`$, so by (1) $`w=p^sw''`$, and torsion-freeness gives $`c=(x_0-a)^nw''`$. Hence $`\rho(c)=(X-\bar a)^n\rho(w'')`$ with $`\rho(w'')\ne0`$. A monic polynomial of degree $`n`$ times a nonzero polynomial has degree at least $`n=D+1`$. This contradicts $`\deg\rho(c)=D`$. $`\square`$

**Claim 3 (the elements $`z`$, $`E`$, $`\tau`$).**

1. $`e\ge1`$. There is $`r_0\in S`$ with $`E=p+zr_0`$, and there is $`q\in S`$ with $`E^h=p^h+zq`$.
2. $`z^e\in pA_{\max}`$. Hence, for $`n,N\in\mathbb N`$ with $`en\le N`$, $`z^N=p^ny`$ for some $`y\in A_{\max}`$.
3. Every element $`\iota(\tau z^k)`$ ($`k\in\mathbb N`$) is a nonzerodivisor of $`B^+`$. If $`y\in B^+`$ and $`\iota(z)^n\mid y`$ for every $`n`$, then $`y=0`$.

*Proof.* (1) If $`e=0`$, then $`E=U+p`$ is a unit of $`A_{\inf}`$, since $`U`$ is a unit and $`p`$ lies in the Jacobson radical of the $`p`$-adically complete ring $`A_{\inf}`$. But $`Ev=\xi`$, and $`\xi`$ is not a unit because $`\theta(\xi)=\sum_{i< p}\zeta_p^i=0`$. So $`e\ge1`$, and $`r_0=z^{e-1}U`$ works. Then $`E^h-p^h=(E-p)\sum_{i< h}E^ip^{h-1-i}=zq`$ with $`q=r_0\sum_{i< h}E^ip^{h-1-i}\in S`$.

(2) In $`A_{\max}`$, $`Ev=\xi=px_0`$, so $`z^eU=E-p=p(x_0v^{-1}-1)`$ and $`z^e=pU^{-1}(x_0v^{-1}-1)`$. Then $`z^N=z^{N-en}(z^e)^n\in p^nA_{\max}`$.

(3) First, $`\pi_v=\xi-pv=(E-p)v=z^e\,Uv`$ with $`Uv\in A_{\inf}^\times`$ and $`e\ge1`$. If $`zy=0`$, then $`\pi_vy=0`$, so $`y=0`$ by Claim 2(2). If $`z^n\mid y`$ for all $`n`$, then $`\pi_v^n=z^{en}(Uv)^n`$ divides $`y`$ for all $`n`$, so $`y=0`$ by Claim 2(3). Next, $`\xi-p=\sum_{i=1}^{p-1}([\varepsilon^{1/p}]^i-1)`$ is divisible by $`\tau=[\varepsilon^{1/p}]-1`$ in $`A_{\inf}`$, say $`\xi-p=\tau\kappa`$. If $`\tau y=0`$, then $`\pi_1y=\kappa\tau y=0`$, so $`y=0`$. Products of nonzerodivisors are nonzerodivisors. $`\square`$

**Claim 4 (two decompositions in $`A_{\max}`$).** Let $`b\in A_{\max}`$.

1. For every $`M\in\mathbb N`$ there are $`a\in A_{\inf}`$ and $`w\in A_{\max}`$ with $`p^Mb=a+E^Mw`$.
2. There are $`a\in A_{\inf}`$ and $`w\in A_{\max}`$ with $`pb=a+zw`$.

*Proof.* Write $`b=\sum_na_nx_0^n`$ as in (P1). (1) We have $`p^Mb=\sum_{n< M}a_np^{M-n}\xi^n+\xi^M\sum_{n\ge M}a_nx_0^{n-M}`$, and $`\xi^M=E^Mv^M`$. (2) We have $`\xi=Ev=pv+zg`$ with $`g=vz^{e-1}U\in A_{\inf}`$, using $`e\ge1`$. Put $`y_1=x_0-v\in A_{\max}`$, so that $`py_1=zg`$. Then $`x_0^n=v^n+y_1Q_n`$ with $`Q_n=\sum_{k=1}^n\binom nkv^{n-k}y_1^{k-1}\in A_{\max}`$. So $`px_0^n=pv^n+zgQ_n`$ and

```math
pb=\sum_na_npv^n+z\,g\sum_na_nQ_n .
```

Both sums converge, because $`a_n\to0`$ and $`A_{\inf}`$, $`A_{\max}`$ are $`p`$-adically complete. The image in $`A_{\max}`$ of the first sum, computed in $`A_{\inf}`$, is its sum in $`A_{\max}`$, because $`A_{\inf}\to A_{\max}`$ maps $`p^kA_{\inf}`$ into $`p^kA_{\max}`$ and $`A_{\max}`$ is separated. $`\square`$

**Claim 5 (the extended coordinate).** Let $`\lambda_0\colon A_{\inf}\to S`$ be the [distinguished coordinate](../definitions/grh_coord0.md), at the [index](../definitions/grh_one_index.md) $`i_0`$. It is $`S`$-linear with $`\lambda_0(s)=s`$ for $`s\in S`$. Let $`\widehat\lambda\colon B^+\to B^+`$ be the [chosen extension](../definitions/grh_extend_to_b_plus.md) of $`\lambda_0`$ followed by $`S\subseteq A_{\inf}`$. So $`\widehat\lambda`$ is $`S`$-linear, $`\widehat\lambda(\iota(a))=\iota(\lambda_0(a))`$ for $`a\in A_{\inf}`$, and $`\widehat\lambda(I)\subseteq I`$. Then:

1. $`\iota(S)\subseteq S_B`$ and $`u\in S_B`$.
2. $`\widehat\lambda(yx)=y\,\widehat\lambda(x)`$ for $`y\in S_B`$ and $`x\in B^+`$. In particular $`\widehat\lambda(y)=y`$ for $`y\in S_B`$.
3. $`\widehat\lambda(x)\in S_B`$ for every $`x\in B^+`$.

*Proof.* Let $`G`$ be any $`S`$-linear endomorphism of $`B^+`$ with $`G(I)\subseteq I`$. (1) $`G(sx)=sG(x)`$ for $`s\in S`$ by linearity. Also $`pG(ux)=G(x)`$, so $`G(ux)=uG(x)`$. (2) Apply the definition of the [bicommutant](../definitions/grh_bicommutant.md) to $`G=\widehat\lambda`$. With $`x=1`$ this gives $`\widehat\lambda(y)=y\,\iota(\lambda_0(1))=y`$.

(3) Fix $`x\in B^+`$ and $`w\in I`$, and put $`H(x')=G(\widehat\lambda(x')w)-\widehat\lambda(x')G(w)`$. This $`H`$ is additive. It maps $`I`$ into $`I`$, because $`\widehat\lambda`$ and $`G`$ preserve $`I`$ and $`I`$ is a subring. For $`a\in A_{\inf}`$, $`H(\iota(a))=G(\lambda_0(a)w)-\lambda_0(a)G(w)=0`$ by $`S`$-linearity. We claim $`H=0`$. Let first $`x'=\iota_{\max}(b)\in I`$ with $`b=\sum a_nx_0^n`$, and fix $`m`$. Choose $`N`$ with $`a_n\in p^mA_{\inf}`$ for $`n\ge N`$. Then $`b=p^{-N}a'+p^mb'`$ with $`a'=\sum_{n< N}a_np^{N-n}\xi^n\in A_{\inf}`$ and $`b'\in A_{\max}`$. Here $`p^NH(p^{-N}\iota(a'))=H(\iota(a'))=0`$ and $`B^+`$ is torsion-free, so $`H(p^{-N}\iota(a'))=0`$, and $`H(x')=p^mH(\iota_{\max}(b'))\in p^mI`$. As $`H(x')\in I`$ and this holds for every $`m`$, separatedness gives $`H(x')=0`$. A general $`x'`$ has $`p^kx'\in I`$, and $`H(x')=p^{-k}H(p^kx')=0`$. Thus $`G(\widehat\lambda(x)w)=\widehat\lambda(x)G(w)`$ for $`w\in I`$. For a general $`w=p^{-k}w'`$ with $`w'\in I`$ this follows by (1). So $`\widehat\lambda(x)\in S_B`$. $`\square`$

**Claim 6.** For every $`y\in S_B`$ there are $`m\in\mathbb N`$, $`w\in\Lambda`$ and $`x\in S_B`$ with $`p^my=\iota_\Lambda(w)+zx`$.

*Proof.* Write $`p^ky=\iota_{\max}(b)`$. Claim 4(2) gives $`pb=a+zw_1`$, so $`p^{k+1}y=\iota(a)+z\,\iota_{\max}(w_1)`$. Apply $`\widehat\lambda`$. By Claim 5(2), $`\widehat\lambda(p^{k+1}y)=p^{k+1}y`$, and $`S`$-linearity gives $`p^{k+1}y=\iota(\lambda_0(a))+z\,\widehat\lambda(\iota_{\max}(w_1))`$. Write $`\lambda_0(a)=\alpha(F)`$ with $`F\in\Lambda[[X]]`$, and $`F=F(0)+XF_1`$. As $`\alpha`$ is a $`\Lambda`$-algebra map, $`\lambda_0(a)=\iota_\Lambda(F(0))+z\,\alpha(F_1)`$. So $`m=k+1`$, $`w=F(0)`$ and $`x=\alpha(F_1)+\widehat\lambda(\iota_{\max}(w_1))`$ work; $`x\in S_B`$ by Claim 5(1) and (3). $`\square`$

**Step 1 (the evaluation map).** Since $`3e\le p^l`$, Claim 3(2) gives $`T\in A_{\max}`$ with $`z^{p^l}=p^3T`$ in $`A_{\max}`$. Define $`\mathrm{ev}_0\colon S[[X]]\to A_{\max}`$ by $`\mathrm{ev}_0(\sum_nc_nX^n)=\sum_nc_n(pT)^n`$. The series converges because $`c_n(pT)^n\in p^nA_{\max}`$ and $`A_{\max}`$ is $`p`$-adically complete. The map is additive, $`S`$-linear, sends $`X`$ to $`pT`$, and is multiplicative. Indeed, for the truncations at degree $`N`$, the product of the truncated sums of two arbitrary series $`H_1,H_2\in S[[X]]`$ and the truncated sum of their product differ by an element of $`p^NA_{\max}`$, because every term involved has degree at least $`N`$ in $`pT`$. So $`\mathrm{ev}_0`$ is an $`S`$-algebra homomorphism. Put $`\mathrm{ev}=\iota_{\max}\circ\mathrm{ev}_0\colon S[[X]]\to B^+`$, applied entrywise to matrices. Then:

```math
\iota(z)^{p^l}=p^2\,\mathrm{ev}(X).\qquad\text{(1.1)}
```

(1.2) If $`w\in B^+`$ and $`\mathrm{ev}(X)^K\mid w`$, then $`\iota(z)^K\mid w`$, because $`\mathrm{ev}(X)^K=u^{2K}z^{p^lK}`$ with $`u`$ a unit and $`K\le p^lK`$.

**Step 2 (the matrices $`M`$ and $`W`$).** Let $`Z''\in M_d(B^+)`$ have entries $`Z''_{ij}=\widehat\lambda(u^hZ'_{ij})\in S_B`$ (Claim 5(3)). Multiply $`\sum_kZ'_{ik}Z_{kj}=E^h\delta_{ij}`$ by $`u^h`$ and apply $`\widehat\lambda`$. Since $`Z_{kj}\in S_B`$ and $`u^hE^h\delta_{ij}\in S_B`$, Claim 5(2) gives $`Z''Z=u^hE^h\cdot1`$. By Claim 3(1), $`u^hE^h=1+z\,u^hq`$. By Claim 6, for each $`(i,j)`$ there are $`m_{ij}\in\mathbb N`$, $`w_{ij}\in\Lambda`$ and $`y_{ij}\in S_B`$ with $`p^{m_{ij}}Z''_{ij}=\iota_\Lambda(w_{ij})+zy_{ij}`$. Put

```math
M_{ij}=u^{m_{ij}}\,\iota_\Lambda(w_{ij}),\qquad Y'_{ij}=u^{m_{ij}}y_{ij},\qquad W=u^hq\cdot1-Y'Z .
```

Then $`Z''=M+zY'`$, and:

(2.1) $`MZ=Z''Z-zY'Z=1+zW`$, and all entries of $`W`$ lie in $`S_B`$, since $`S_B`$ is a subalgebra containing $`u`$, $`q`$, $`y_{ij}`$ and $`Z_{kj}`$.

(2.2) $`g\cdot M=M`$ for every $`g\in G_p`$ fixing $`\Lambda`$ pointwise, because $`g`$ fixes $`u`$ and each $`\iota_\Lambda(w_{ij})`$.

(2.3) $`t`$ fixes $`\Lambda`$ (first half of $`t`$ [fixing](../definitions/grh_fixes_theta_z.md) $`\Lambda`$ and $`\theta(z)`$). So $`t\cdot(MZ)=M\,(t\cdot Z)=MZ\,\iota(G)`$.

**Step 3 ($`G\equiv1`$ modulo $`\tau z`$).** For all $`i,j`$, $`\tau z\mid(G-1)_{ij}`$ in $`A_{\inf}`$. Indeed $`Z'(t\cdot Z-Z)=Z'Z(\iota(G)-1)=E^h(\iota(G)-1)`$, so

```math
\sum_kZ'_{ik}\,(t\cdot Z_{kj}-Z_{kj})=\iota\bigl(E^h(G-1)_{ij}\bigr).
```

By [the divisibility of Galois differences](grh_gap_tau_mul_z_dvd_smul_sub.md) on $`S_B`$, $`\iota(\tau z)`$ divides each $`t\cdot Z_{kj}-Z_{kj}`$, hence the left side. So $`\iota(\tau z)\mid\iota(E^h(G-1)_{ij})`$, and [the cancellation](grh_gap_tau_mul_z_pow_dvd.md) of $`E^h`$ (with $`n=1`$) gives $`\tau z\mid(G-1)_{ij}`$ in $`A_{\inf}`$.

**Step 4 (one approximation step).** Fix a row index $`i`$. Call a pair $`(k,w)`$, with $`k\in\mathbb N`$ and $`w=(w_j)_{j\in d}\in S_B^d`$, a *state* if there are $`q'\in\mathbb N`$ and $`a\in A_{\inf}^d`$ with

```math
\iota(a_j)=q'\,(MZ)_{ij}-z^{k+1}w_j\qquad(j\in d).
```

We claim: for every state $`(k,w)`$ there are $`s\in S^d`$ and $`w'\in S_B^d`$ such that $`(k+1,w')`$ is a state and

```math
\iota(s_j)=p^{\nu+1}w_j-z\,w'_j\qquad(j\in d),\qquad \nu=v_p(k+1).\qquad\text{(4.1)}
```

*Proof.* By [the lemma](grh_gap_exists_tau_mul_e_eq_mul_eps_tilt_pow_sub.md) on $`\tau E`$ with $`k+1\ne0`$, there are $`\gamma,\beta\in A_{\inf}`$ with $`\tau E(p^\nu+\beta z)=\gamma([\varepsilon]^{k+1}-1)`$. Fix $`j`$. By Step 3, $`\iota(\tau z)`$ divides $`\sum_lw_l\,\iota((G-1)_{lj})`$. By [the Galois-difference lemma](grh_gap_tau_mul_z_dvd_smul_sub.md), it also divides $`t\cdot w_j-w_j`$. So there is $`D\in B^+`$ with

```math
\sum_lw_l\,(G-1)_{lj}-[\varepsilon]^{k+1}(t\cdot w_j-w_j)=\tau z\,D .
```

Consider $`c=\sum_la_lG_{lj}-t\cdot a_j\in A_{\inf}`$. By (2.3), $`t\cdot(MZ)_{ij}=\sum_l(MZ)_{il}G_{lj}`$. Also $`t\cdot z^{k+1}=[\varepsilon]^{k+1}z^{k+1}`$ by hypothesis, and $`t`$ fixes $`q'`$. Hence in $`B^+`$

```math
c=z^{k+1}\Bigl([\varepsilon]^{k+1}\,t\cdot w_j-\sum_lw_lG_{lj}\Bigr)=z^{k+1}\bigl(([\varepsilon]^{k+1}-1)w_j-\tau zD\bigr),
```

where we used $`\sum_lw_lG_{lj}=w_j+[\varepsilon]^{k+1}(t\cdot w_j-w_j)+\tau zD`$. Multiply by $`\gamma`$ and use $`\gamma([\varepsilon]^{k+1}-1)=\tau E(p^\nu+\beta z)`$ and $`E=p+zr_0`$:

```math
\gamma c=\tau z^{k+1}\,Y,\qquad Y=p^{\nu+1}w_j-z\bigl(\gamma D-(p^\nu r_0+\beta E)w_j\bigr).
```

So $`\iota(\tau z^{k+1})\mid\iota(E^0\gamma c)`$, and [the cancellation lemma](grh_gap_tau_mul_z_pow_dvd.md) gives $`x\in A_{\inf}`$ with $`\gamma c=\tau z^{k+1}x`$. Then $`\iota(\tau z^{k+1})(\iota(x)-Y)=0`$, so $`\iota(x)=Y`$ by Claim 3(3). Apply $`\widehat\lambda`$. Since $`w_j\in S_B`$, Claim 5(2) and $`S`$-linearity give

```math
\iota(\lambda_0(x))=p^{\nu+1}w_j-z\,\widehat\lambda\bigl(\gamma D-(p^\nu r_0+\beta E)w_j\bigr).
```

Put $`s_j=\lambda_0(x)\in S`$ and $`w'_j=\widehat\lambda(\gamma D-(p^\nu r_0+\beta E)w_j)`$, which lies in $`S_B`$ by Claim 5(3). This is (4.1). Finally $`(k+1,w')`$ is a state, with $`q''=p^{\nu+1}q'`$ and $`a'_j=p^{\nu+1}a_j+z^{k+1}s_j`$:

```math
\iota(a'_j)=p^{\nu+1}\bigl(q'(MZ)_{ij}-z^{k+1}w_j\bigr)+z^{k+1}\bigl(p^{\nu+1}w_j-zw'_j\bigr)=q''(MZ)_{ij}-z^{k+2}w'_j.\qquad\square
```

**Step 5 (the series $`F`$).** By (2.1), $`(0,(W_{ij})_j)`$ is a state, with $`q'=1`$ and $`a_j=\delta_{ij}`$. Applying Step 4 repeatedly gives states $`(k,w^{(k)})`$ with $`w^{(0)}_j=W_{ij}`$, and $`s^{(k)}\in S^d`$ satisfying (4.1) with $`w=w^{(k)}`$ and $`w'=w^{(k+1)}`$. Put $`c_k=k-v_p(k!)+2`$ and $`a_k=(k+1)-v_p((k+1)!)`$. These are natural numbers since $`v_p(n!)\le n`$, and $`c_0=2`$, $`a_k+2=c_{k+1}`$, $`a_k+v_p(k+1)+1=c_k`$. Apply $`\varphi^l`$ to (4.1), using (P2) and (1.1): $`\varphi^l(z)=z^{p^l}=p^2\mathrm{ev}(X)`$. Multiplying by $`p^{a_k}`$ gives

```math
p^{c_k}\varphi^l(w^{(k)}_j)=p^{a_k}\,\iota(\varphi^l(s^{(k)}_j))+\mathrm{ev}(X)\,p^{c_{k+1}}\varphi^l(w^{(k+1)}_j).
```

Define $`F_{ij}=\sum_kp^{a_k}\varphi^l(s^{(k)}_j)X^k\in S[[X]]`$, with coefficients in $`S`$ by (P2), and $`F_{ij}^{\ge K}=\sum_{k\ge K}p^{a_k}\varphi^l(s^{(k)}_j)X^{k-K}`$. By induction on $`K`$,

```math
p^2\varphi^l(W_{ij})=\sum_{k< K}\mathrm{ev}(X)^kp^{a_k}\iota(\varphi^l(s^{(k)}_j))+\mathrm{ev}(X)^Kp^{c_K}\varphi^l(w^{(K)}_j),
```

while $`\mathrm{ev}(F_{ij})`$ equals the same finite sum plus $`\mathrm{ev}(X)^K\mathrm{ev}(F^{\ge K}_{ij})`$. So $`\mathrm{ev}(X)^K`$ divides $`\mathrm{ev}(F_{ij})-p^2\varphi^l(W_{ij})`$ for every $`K`$. By (1.2) and Claim 3(3),

```math
\mathrm{ev}(F_{ij})=p^2\varphi^l(W_{ij})\qquad(i,j\in d).\qquad\text{(5.1)}
```

**Step 6 ($`V`$ and $`C`$).** Put $`F=(F_{ij})`$ and $`V_0=1+XF\in M_d(S[[X]])`$. Its determinant lies in $`1+XS[[X]]`$, hence is a unit, so $`V_0`$ is invertible. By (2.1), (1.1) and (5.1),

```math
\varphi^l(M)\varphi^l(Z)=\varphi^l(1+zW)=1+z^{p^l}\varphi^l(W)=1+\mathrm{ev}(X)\,\mathrm{ev}(F)=\mathrm{ev}(V_0).
```

So $`\varphi^l(M)`$ has a right inverse in $`M_d(B^+)`$, and being square over a commutative ring it is invertible. Let $`\epsilon=1+X\,p\,\varphi^l(r_0)\in S[[X]]`$, a unit, and put $`V_1=\epsilon^{-b}V_0\in\mathrm{GL}_d(S[[X]])`$. Put

```math
V=\mathrm{ev}_0(V_1)\in\mathrm{GL}_d(A_{\max}),\qquad C=\bigl(p^b\varphi^l(M)\bigr)^{-1}\in M_d(B^+).
```

Since $`\mathrm{ev}_0`$ is a ring homomorphism, $`V`$ is invertible, and its image in $`M_d(B^+)`$ is $`\mathrm{ev}(V_1)`$. By Claim 3(1), (P2) and (1.1), $`\varphi^l(E)=p+z^{p^l}\varphi^l(r_0)=p\,\mathrm{ev}(\epsilon)`$, so $`\varphi^l(E)^b=p^b\mathrm{ev}(\epsilon)^b`$. Therefore

```math
\varphi^l(Z)=\varphi^l(M)^{-1}\mathrm{ev}(\epsilon)^b\mathrm{ev}(V_1)=\bigl(p^b\varphi^l(M)\bigr)^{-1}p^b\mathrm{ev}(\epsilon)^b\,\mathrm{ev}(V_1)=\varphi^l(E)^b\,C\,V .
```

This is the second assertion. For the first, let $`g\in G_p`$ fix $`\Lambda`$ pointwise. By (P2) and (2.2), $`g\cdot(p^b\varphi^l(M))=p^b\varphi^l(g\cdot M)=p^b\varphi^l(M)`$. Since $`g`$ acts by a ring automorphism, $`g\cdot C=(g\cdot p^b\varphi^l(M))^{-1}=C`$.

**Step 7 ($`\widehat\lambda`$ fixes the image of $`\mathrm{ev}`$).** For every $`\Delta\in\mathbb N`$ and $`G_1\in S[[X]]`$ there are $`s\in S`$ and $`G'\in S[[X]]`$ with

```math
p^{2\Delta}\,\mathrm{ev}(G_1)=\iota(s)+z^{p^l\Delta}\,\mathrm{ev}(G').\qquad\text{(7.1)}
```

For $`\Delta=0`$ take $`s=0`$ and $`G'=G_1`$. Given (7.1) for $`\Delta`$, write $`G'=c_0+XG''`$ with $`c_0\in S`$. Then by (1.1)

```math
p^{2\Delta+2}\mathrm{ev}(G_1)=p^2\iota(s)+p^2c_0z^{p^l\Delta}+z^{p^l\Delta}z^{p^l}\mathrm{ev}(G''),
```

which is (7.1) for $`\Delta+1`$ with $`p^2(s+c_0z^{p^l\Delta})\in S`$ and $`G''`$. Consequently $`\widehat\lambda(\mathrm{ev}(G_1))=\mathrm{ev}(G_1)`$. Indeed, apply $`\widehat\lambda`$ to (7.1). Since $`\widehat\lambda(\iota(s))=\iota(s)`$ and $`\widehat\lambda`$ is $`S`$-linear, $`p^{2\Delta}(\widehat\lambda(\mathrm{ev}G_1)-\mathrm{ev}G_1)=z^{p^l\Delta}(\widehat\lambda(\mathrm{ev}G')-\mathrm{ev}G')`$. As $`p`$ is a unit, $`z^{\Delta}`$ divides $`\widehat\lambda(\mathrm{ev}G_1)-\mathrm{ev}G_1`$ for every $`\Delta`$. Claim 3(3) concludes.

**Step 8 (the span property).** Let $`A,\delta\in\mathbb N`$ with $`eA\le p^l\delta`$, and let $`x\in S^d`$. Let $`\mathcal Y\subseteq S^d`$ be the set in the statement, and $`\mathcal T`$ its $`S`$-span. By Claim 3(2), $`z^{p^l\delta}=p^Ay_0`$ with $`y_0\in A_{\max}`$. Write $`\equiv`$ for congruence modulo the ideal $`\iota(E)^AB^+`$, entrywise for matrices.

(8.1) For every $`G_1\in S[[X]]`$ there is $`N(G_1)\in S`$ with $`\iota(N(G_1))\equiv p^{2\delta}\mathrm{ev}(G_1)`$. Indeed, take $`s,G'`$ from (7.1) with $`\Delta=\delta`$, and apply Claim 4(1) to $`b=y_0\,\mathrm{ev}_0(G')`$ with $`M=A`$: $`p^Ab=a_1+E^Aw`$ with $`a_1\in A_{\inf}`$, $`w\in A_{\max}`$. Then $`z^{p^l\delta}\mathrm{ev}(G')=\iota_{\max}(p^Ab)=\iota(a_1)+E^A\iota_{\max}(w)`$. Apply $`\widehat\lambda`$. The left side is fixed, by $`S`$-linearity and Step 7. Then $`z^{p^l\delta}\mathrm{ev}(G')=\iota(\lambda_0(a_1))+E^A\widehat\lambda(\iota_{\max}(w))`$. With (7.1), $`p^{2\delta}\mathrm{ev}(G_1)\equiv\iota(s+\lambda_0(a_1))`$, so $`N(G_1)=s+\lambda_0(a_1)`$ works. For a matrix $`H`$ over $`S[[X]]`$, write $`N(H)\in M_d(S)`$ for the entrywise choice. Then $`\iota(N(H))\equiv p^{2\delta}\mathrm{ev}(H)`$.

(8.2) Let $`N\in M_d(S)`$ and $`r\in\mathbb N`$ with $`\mathrm{ev}(V_1)\,\iota(N)\equiv r\cdot1`$. Then $`Nx'\in\mathcal T`$ for every $`x'\in S^d`$. Indeed, for each column $`y=N_{\cdot k}\in S^d`$ we have $`(\mathrm{ev}(V_1)\iota(y))_{i}=(\mathrm{ev}(V_1)\iota(N))_{ik}\equiv r\delta_{ik}`$. So $`y\in\mathcal Y`$, witnessed by $`(r\delta_{ik})_i\in\mathbb N^d`$. Hence $`Nx'=\sum_kx'_kN_{\cdot k}\in\mathcal T`$.

Put $`N_1=N(V_1)`$ and $`N_2=N(V_1^{-1})`$. Congruences modulo an ideal are compatible with sums and products, and $`\mathrm{ev}`$ is a ring homomorphism, so

```math
\mathrm{ev}(V_1)\,\iota\bigl(p^{4\delta}\cdot1-N_2N_1\bigr)\equiv p^{4\delta}\mathrm{ev}(V_1)-\mathrm{ev}(V_1)\,p^{2\delta}\mathrm{ev}(V_1)^{-1}\,p^{2\delta}\mathrm{ev}(V_1)=0
```

and $`\mathrm{ev}(V_1)\iota(N_2)\equiv p^{2\delta}\cdot1`$. By (8.2), with $`r=0`$ and with $`r=p^{2\delta}`$,

```math
p^{4\delta}x=\bigl(p^{4\delta}\cdot1-N_2N_1\bigr)x+N_2\,(N_1x)\in\mathcal T .
```

Since $`\mathrm{ev}(V_1)`$ is $`V`$ viewed in $`M_d(B^+)`$, this is the third assertion. $`\blacksquare`$

## Formalization

```lean
lemma radius_lemma (ht : t • c.z = teichmuller p epsTilt * c.z.1) {Z Z' : Matrix d d BPlus} {h}
  (hZ : ∀ i j, Z i j ∈ c.bicommutant) (e : Z' * Z = c.E ^ h • 1) {G} (hG : t • Z =
  Z * Matrix.map G ainfToBPlus) {l} (hl : 3 * c.e ≤ p ^ l) b : ∃ (V : (Matrix d d Amax)ˣ) (C :
  Matrix d d _), (∀ g : Gp p, FixesLambda c.f g → g • C = C) ∧ Z.map frobEnd^[l] =
  (c.frobE l).1 ^ b • (C * V.1.map (algebraMap ..)) ∧ ∀ A δ, c.e * A ≤ p ^ l * δ → ∀ x : d
  → c.S, p ^ (4 * δ) • x ∈ Submodule.span c.S {y | ∃ r : d → ℕ, ∀ i, ainfToBPlus c.E ^ A ∣ (V.1.map
  (algebraMap _ BPlus) *ᵥ fun i ↦ ainfToBPlus (y i)) i - r i} :=
```
