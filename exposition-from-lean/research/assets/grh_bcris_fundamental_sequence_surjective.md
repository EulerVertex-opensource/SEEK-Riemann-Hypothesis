---
type: lemma
title: "Surjectivity in the fundamental exact sequence for B_max"
status: draft
source:
  kind: note
depends_on: [lib_frobenius_xi_p_unit_amax, lib_bdr_plus_complete_dvr, lib_tilt_cp_valuation_ring_alg_closed]
uses_definitions: [lib_amax_bmax, grh_frob_gal, lib_bdr, grh_bd_r_plus_2, lib_tilt_oc, lib_ainf, grh_eps_root, lib_ainf_cyclotomic_elements, lib_bdr_plus, lib_fontaine_theta]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Bcris.fundamental_sequence_surjective"
  module: "Lib.PadicHodge.PeriodRings.BdR"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/BdR.lean"
  lines: "209-222"
---

## Statement

Let $`p`$ be prime and let $`B`$ be [Colmez’s period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$, with the action of the [monoid](../definitions/grh_frob_gal.md) $`\varphi^{\mathbb N}\times G_p`$ by ring endomorphisms; write $`\varphi\colon B\to B`$ for the action of $`(\varphi,1)`$. Regard $`B`$ inside the [de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md) $`B_{\mathrm{dR}}`$ through the canonical embedding, and $`B_{\mathrm{dR}}^+`$ (the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md)) inside $`B_{\mathrm{dR}}`$.

For every $`a\in B`$ and every $`\beta\in B_{\mathrm{dR}}`$ there are $`y\in B`$ and $`x\in B_{\mathrm{dR}}^+`$ such that
```math
\varphi(y)-y=a\qquad\text{and}\qquad x=y-\beta\ \text{ in }B_{\mathrm{dR}}.
```

## Proof

The proof first moves $`\beta`$ into $`B`$ modulo $`B_{\mathrm{dR}}^+`$ by approximation. Writing $`y_0\in B`$ for the approximant and $`a_1=a-(\varphi(y_0)-y_0)`$ for the residual, the proof reduces the equation $`\varphi(q)-q=a_1`$ for $`q\in B`$ to two explicit Frobenius equations, one in $`A_{\inf}`$ and one in $`A_{\max}`$.

**Notation and conventions.** Let $`\mathcal O_C^\flat`$ be the [tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md) and let $`A_{\inf}=W(\mathcal O_C^\flat)`$ be [Fontaine's ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md). It is $`p`$-adically complete and separated, $`A_{\inf}/pA_{\inf}=\mathcal O_C^\flat`$, and its Frobenius satisfies $`\varphi(\sum p^n[x_n])=\sum p^n[x_n^p]`$. Let $`\varepsilon^{1/p}\in\mathcal O_C^\flat`$ be the [fixed root](../definitions/grh_eps_root.md) and $`\varepsilon=(\varepsilon^{1/p})^p`$. Put
```math
T=[\varepsilon^{1/p}],\qquad \tau=T-1,\qquad \xi=\sum_{i=0}^{p-1}T^i,\qquad \mu=[\varepsilon]-1 ,
```
the [cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) of $`A_{\inf}`$. Let $`A_{\max}`$ [↗](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) be the $`p`$-adic completion of $`A_{\inf}[X]/(pX-\xi)`$, and write $`X\in A_{\max}`$ for the image of $`X`$, so $`pX=\xi`$. Then $`B^+=A_{\max}[1/p]`$ and $`B=B^+[1/\mu]`$. By the cited definition, $`A_{\max}`$ is $`p`$-adically complete and separated. Its elements are exactly the sums $`\sum_{n\ge0}a_nX^n`$, $`p`$-adic limits of their partial sums, with $`a_n\in A_{\inf}`$ and $`a_n\to0`$ $`p`$-adically. All canonical maps $`A_{\inf}\to A_{\max}\to B^+\to B`$ are ring homomorphisms. We use the same letter for an element and its images. A ring homomorphism $`f\colon R\to S`$ between $`p`$-adically complete separated rings satisfies $`f(p^kR)\subseteq p^kS`$, so it commutes with $`p`$-adic limits.

Let $`\kappa\colon B^+\to B_{\mathrm{dR}}^+`$ be the canonical map into the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md), the $`\xi`$-adic completion of $`B^+`$. By the identification recorded there, the composite $`A_{\inf}[1/p]\to B^+\to B_{\mathrm{dR}}^+`$ is the canonical map into the standard ring $`B_{\mathrm{dR}}^+`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md). Its map $`\theta_{\mathrm{dR}}\colon B_{\mathrm{dR}}^+\to C`$ restricts on $`A_{\inf}[1/p]`$ to [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta`$, which is surjective onto $`C`$. By [the structure theorem](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md) for $`B_{\mathrm{dR}}^+`$, $`B_{\mathrm{dR}}^+`$ is a discrete valuation ring with residue map $`\theta_{\mathrm{dR}}`$ and maximal ideal $`\ker\theta_{\mathrm{dR}}=\xi B_{\mathrm{dR}}^+`$. In particular it is a domain, $`\xi`$ is a uniformizer, and an element $`z`$ with $`\theta_{\mathrm{dR}}(z)\ne0`$ is a unit. $`B_{\mathrm{dR}}`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md) is its fraction field, with inclusion $`i\colon B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$. The canonical embedding $`j\colon B\to B_{\mathrm{dR}}`$ is the map induced from $`i\circ\kappa\colon B^+\to B_{\mathrm{dR}}`$ by the universal property of the localization $`B=B^+[1/\mu]`$ (the image of $`\mu=\xi\tau`$ in $`B_{\mathrm{dR}}`$ is a unit, because $`\xi\ne0`$ in the domain $`B_{\mathrm{dR}}^+`$ and $`\tau`$ is a unit of $`B_{\mathrm{dR}}^+`$ by (S4)). Thus $`j`$ is a ring homomorphism with
```math
j|_{B^+}=i\circ\kappa. \qquad\text{(J)}
```

**Frobenius.** By [the structure](../library/colmez_theorie_iwasawa_representations/assets/lib_frobenius_xi_p_unit_amax.md) of $`\varphi(\xi)`$ in $`A_{\max}`$, $`\varphi(\xi)=pv`$ with $`v\in A_{\max}^\times`$. The Witt vector Frobenius of $`A_{\inf}`$ extends to a ring endomorphism $`\varphi`$ of $`A_{\max}`$, and then to $`B^+=A_{\max}[1/p]`$, since $`\varphi(p)=p`$. By (S2) below, $`\varphi(\mu)=\varphi(\xi)\mu=pv\mu`$ is a unit in $`B`$, so $`\varphi`$ extends further to a ring endomorphism of $`B=B^+[1/\mu]`$. This is the action of $`(\varphi,1)`$ in the statement. We use only two consequences. On each of $`A_{\inf},A_{\max},B^+,B`$, $`\varphi`$ is a ring endomorphism, and it commutes with the canonical maps. In particular $`\varphi(p)=p`$, and $`\varphi(p^kz)=p^k\varphi(z)`$.

**Setup facts.**

(S1) $`\mu=\xi\tau`$ in $`A_{\inf}`$. Indeed $`\xi\tau=(\sum_{i< p}T^i)(T-1)=T^p-1=[(\varepsilon^{1/p})^p]-1=\mu`$, by multiplicativity of the Teichmüller lift.

(S2) $`\varphi(\tau)=\mu`$ and $`\varphi(\mu)=\varphi(\xi)\mu`$. Indeed $`\varphi(T)=[(\varepsilon^{1/p})^p]=[\varepsilon]`$, so $`\varphi(\tau)=[\varepsilon]-1=\mu`$. Applying $`\varphi`$ to (S1) gives $`\varphi(\mu)=\varphi(\xi)\varphi(\tau)=\varphi(\xi)\mu`$.

(S3) $`\tau\mid\xi-p`$ in $`A_{\inf}`$. Indeed $`\xi-p=\sum_{i< p}(T^i-1)`$ and $`T^i-1=(T-1)(1+T+\dots+T^{i-1})`$.

(S4) Units. $`p`$ is a unit in $`B^+`$, hence in $`B`$ and in $`B_{\mathrm{dR}}^+`$. The element $`\mu`$ is a unit in $`B`$ by definition of the localization, so by (S1) its factors $`\xi`$ and $`\tau`$ are units in $`B`$. In $`B_{\mathrm{dR}}^+`$ we have $`\theta_{\mathrm{dR}}(\tau)=\theta(T)-1=(\varepsilon^{1/p})^\sharp-1\ne0`$, since $`(\varepsilon^{1/p})^\sharp`$ is a primitive $`p`$-th root of unity. So $`\tau`$ is a unit in $`B_{\mathrm{dR}}^+`$.

**Claim 1 (approximation in $`B_{\mathrm{dR}}^+`$).** For every $`x\in B_{\mathrm{dR}}^+`$ and $`k\ge0`$ there are $`v\in B^+`$ and $`x_0\in B_{\mathrm{dR}}^+`$ with $`x-\kappa(v)=\xi^kx_0`$.

*Proof.* Induction on $`k`$. For $`k=0`$ take $`v=0`$, $`x_0=x`$. Suppose $`x-\kappa(v)=\xi^kx_0`$. Since $`\theta\colon A_{\inf}[1/p]\to C`$ is surjective, choose $`r\in A_{\inf}[1/p]`$ with $`\theta(r)=\theta_{\mathrm{dR}}(x_0)`$. Then $`\theta_{\mathrm{dR}}(x_0-\kappa(r))=0`$, so $`x_0-\kappa(r)=\xi x_1`$ with $`x_1\in B_{\mathrm{dR}}^+`$. Hence $`x-\kappa(v+\xi^kr)=\xi^{k+1}x_1`$, and $`v+\xi^kr\in B^+`$. $`\square`$

**Claim 2 (Frobenius equations in $`A_{\inf}`$).** For all $`\sigma,x\in A_{\inf}`$ there is $`c\in A_{\inf}`$ with $`\varphi(c)-\sigma c=x`$.

*Proof.* (a) *Modulo $`p`$.* Let $`R=A_{\inf}/pA_{\inf}=\mathcal O_C^\flat`$. Reducing $`\varphi(\sum p^n[x_n])=\sum p^n[x_n^p]`$ modulo $`p`$ shows that $`\varphi`$ induces $`\bar z\mapsto\bar z^{\,p}`$ on $`R`$. By [the structure of the tilt](../library/fontaine_padic_galois_representations/assets/lib_tilt_cp_valuation_ring_alg_closed.md), $`R`$ is a valuation ring, with valuation $`v_R`$, whose fraction field $`K`$ is algebraically closed. Let $`\bar\sigma,\bar x\in R`$. The polynomial $`Y^p-\bar\sigma Y-\bar x`$ has a root $`\alpha\in K`$. If $`v_R(\alpha)<0`$, then $`v_R(\alpha^p)=pv_R(\alpha)< v_R(\alpha)\le v_R(\bar\sigma\alpha)`$ and $`v_R(\alpha^p)<0\le v_R(\bar x)`$. This contradicts $`\alpha^p=\bar\sigma\alpha+\bar x`$. Hence $`\alpha\in R`$. So for all $`\sigma,x\in A_{\inf}`$ there is $`z\in A_{\inf}`$ with $`\varphi(z)-\sigma z\equiv x\pmod{pA_{\inf}}`$.

(b) *Successive approximation.* We construct $`c_0,c_1,\dots\in A_{\inf}`$ with $`c_{k+1}-c_k\in p^kA_{\inf}`$ and $`\varphi(c_k)-\sigma c_k-x\in p^kA_{\inf}`$. Put $`c_0=0`$. Given $`c_k`$, write $`\varphi(c_k)-\sigma c_k-x=p^kr_k`$. By (a) choose $`z`$ with $`\varphi(z)-\sigma z\equiv-r_k\pmod p`$, and put $`c_{k+1}=c_k+p^kz`$. Then
```math
\varphi(c_{k+1})-\sigma c_{k+1}-x=p^k\bigl(r_k+\varphi(z)-\sigma z\bigr)\in p^{k+1}A_{\inf}.
```
The sequence $`(c_k)`$ is $`p`$-adically Cauchy, so it has a limit $`c\in A_{\inf}`$, with $`c-c_k\in p^kA_{\inf}`$. Then
```math
\varphi(c)-\sigma c-x=\varphi(c-c_k)-\sigma(c-c_k)+\bigl(\varphi(c_k)-\sigma c_k-x\bigr)\in p^kA_{\inf}
```
for every $`k`$, so it vanishes by separatedness. $`\square`$

**Claim 3.** For every $`y\in A_{\max}`$ and $`b\in A_{\inf}`$ there are $`a\in A_{\inf}`$ and $`y'\in A_{\max}`$ with $`y=a+(X-b)y'`$.

*Proof.* Write $`y=\sum_na_nX^n`$ with $`a_n\to0`$. For each $`n`$, the binomial theorem applied to $`X^n=((X-b)+b)^n`$ gives $`X^n=b^n+(X-b)Q_n`$, where $`Q_n=\sum_{i=1}^n\binom ni(X-b)^{i-1}b^{n-i}\in A_{\max}`$. Since $`a_n\to0`$, also $`a_nb^n\to0`$ in $`A_{\inf}`$ and $`a_nQ_n\to0`$ in $`A_{\max}`$. So $`a=\sum_na_nb^n\in A_{\inf}`$ and $`y'=\sum_na_nQ_n\in A_{\max}`$ converge. For each $`N`$ we have the exact identity
```math
\sum_{n\le N}a_nX^n=\sum_{n\le N}a_nb^n+(X-b)\sum_{n\le N}a_nQ_n .
```
Letting $`N\to\infty`$ in $`A_{\max}`$ gives $`y=a+(X-b)y'`$. Here the map $`A_{\inf}\to A_{\max}`$ commutes with $`p`$-adic limits, multiplication by $`X-b`$ is $`p`$-adically continuous, and limits are unique by separatedness. $`\square`$

**Claim 4.** Let $`\nu\in A_{\inf}`$, and suppose $`\nu\mid\xi-pb`$ for some $`b\in A_{\inf}`$. Then for every $`n\ge0`$ and $`y\in A_{\max}`$ there are $`a\in A_{\inf}`$ and $`z\in A_{\max}`$ with $`p^ny=a+\nu^nz`$.

*Proof.* Write $`\xi-pb=\nu g`$ with $`g\in A_{\inf}`$. In $`A_{\max}`$ we get $`p(X-b)=\xi-pb=\nu g`$. *Case $`n=1`$:* by Claim 3, $`y=a_0+(X-b)y'`$, so $`py=pa_0+\nu gy'`$. *Induction:* $`n=0`$ holds with $`a=0`$, $`z=y`$. If $`p^ny=a+\nu^nz`$, apply the case $`n=1`$ to $`z`$: $`pz=a'+\nu z'`$. Then $`p^{n+1}y=(pa+\nu^na')+\nu^{n+1}z'`$, and $`pa+\nu^na'\in A_{\inf}`$. $`\square`$

**Claim 5.** For every $`\beta'\in B^+`$ and $`n\ge0`$ there are $`N\ge0`$, $`e\in A_{\inf}`$ and $`w\in B^+`$ with $`\beta'=e/p^N+\mu^nw`$ in $`B^+`$.

*Proof.* Write $`\beta'=y/p^M`$ with $`y\in A_{\max}`$. By (S3), Claim 4 applies with $`\nu=\tau`$, $`b=1`$: $`p^ny=a_1+\tau^nz`$. Since $`\xi\mid\xi-p\cdot0`$, it applies with $`\nu=\xi`$, $`b=0`$, to $`z`$: $`p^nz=a_2+\xi^nz'`$. With (S1),
```math
p^{2n}y=(p^na_1+\tau^na_2)+\mu^nz' .
```
Take $`N=2n+M`$, $`e=p^na_1+\tau^na_2`$ and $`w=z'/p^N`$. $`\square`$

**Claim 6.** For every $`w\in B^+`$ there is $`d\in B^+`$ with $`d-\varphi(\xi)\varphi(d)=w`$.

*Proof.* First let $`w_0\in A_{\max}`$. Define the additive map $`L\colon A_{\max}\to A_{\max}`$, $`L(z)=\varphi(\xi)\varphi(z)=pv\varphi(z)`$. Then $`L(p^kA_{\max})\subseteq p^{k+1}A_{\max}`$, so $`L^k(w_0)\in p^kA_{\max}`$, and $`d_0=\sum_{k\ge0}L^k(w_0)`$ converges in $`A_{\max}`$. Let $`S_K=\sum_{k\le K}L^k(w_0)`$. Then $`S_K-L(S_K)=w_0-L^{K+1}(w_0)`$ and $`d_0-S_K\in p^{K+1}A_{\max}`$. Hence
```math
d_0-L(d_0)-w_0=(d_0-S_K)-L(d_0-S_K)-L^{K+1}(w_0)\in p^{K+1}A_{\max}
```
for every $`K`$. So $`d_0-L(d_0)=w_0`$ by separatedness. For general $`w\in B^+`$ write $`w=w_0/p^r`$ with $`w_0\in A_{\max}`$, take $`d_0`$ as above, and put $`d=d_0/p^r\in B^+`$. Since $`\varphi`$ is a ring endomorphism of $`B^+`$ with $`\varphi(p)=p`$, extending $`\varphi`$ on $`A_{\max}`$, we get $`d-\varphi(\xi)\varphi(d)=(d_0-\varphi(\xi)\varphi(d_0))/p^r=w`$. $`\square`$

**Assembly.** Fix $`a\in B`$ and $`\beta\in B_{\mathrm{dR}}`$.

*Step 1 (moving $`\beta`$ into $`B`$).* Since $`B_{\mathrm{dR}}=\mathrm{Frac}B_{\mathrm{dR}}^+`$, write $`\beta=i(b_0)/i(z)`$ with $`b_0,z\in B_{\mathrm{dR}}^+`$ and $`z\ne0`$. Since $`B_{\mathrm{dR}}^+`$ is a discrete valuation ring with uniformizer $`\xi`$, $`z=\xi^ku`$ for some $`k\ge0`$ and some unit $`u`$. By Claim 1, applied to $`b_0u^{-1}`$ and $`k`$, there are $`v\in B^+`$ and $`x_0\in B_{\mathrm{dR}}^+`$ with $`b_0u^{-1}=\kappa(v)+\xi^kx_0`$. Put $`y_0=v/\xi^k\in B`$, which makes sense by (S4). By (J), $`j(y_0)=i(\kappa(v))/i(\xi)^k`$, and $`i(\xi)\ne0`$. Hence
```math
\beta=\frac{i(b_0u^{-1})}{i(\xi)^k}=\frac{i(\kappa(v))+i(\xi)^ki(x_0)}{i(\xi)^k}=j(y_0)+i(x_0),\qquad\text{i.e.}\qquad j(y_0)-\beta=-i(x_0). \qquad\text{(1)}
```

*Step 2 (the remaining Frobenius equation).* Put $`a_1=a-(\varphi(y_0)-y_0)\in B`$. Since $`B=B^+[1/\mu]`$, there are $`m\ge0`$ and $`b\in B^+`$ with $`a_1=b/\mu^m`$. By Claim 5, with $`n=m+1`$, $`b=e/p^N+\mu^{m+1}w`$ with $`e\in A_{\inf}`$ and $`w\in B^+`$. So, in $`B`$,
```math
a_1=\frac{e}{p^N\mu^m}+\mu w. \qquad\text{(2)}
```
By Claim 2 with $`\sigma=\xi^m`$, choose $`c\in A_{\inf}`$ with $`\varphi(c)-\xi^mc=e`$. By Claim 6, choose $`d\in B^+`$ with $`d-\varphi(\xi)\varphi(d)=w`$. Put $`s=p^N\tau^m`$, a unit in $`B`$ by (S4). By (S2), (S1) and $`\varphi(p)=p`$, $`\varphi(s)=p^N\mu^m=\xi^m s`$. Hence, in $`B`$,
```math
\varphi\Bigl(\frac cs\Bigr)-\frac cs=\frac{\varphi(c)}{\xi^ms}-\frac{\xi^mc}{\xi^ms}=\frac{e}{\xi^ms}=\frac{e}{p^N\mu^m}.
```
By (S2), $`\varphi(\mu d)=\varphi(\xi)\mu\varphi(d)`$, so
```math
\varphi(-\mu d)-(-\mu d)=\mu\bigl(d-\varphi(\xi)\varphi(d)\bigr)=\mu w .
```
With (2), the element $`q=c/s-\mu d\in B`$ satisfies $`\varphi(q)-q=a_1`$.

*Step 3 ($`q`$ lies in $`B_{\mathrm{dR}}^+`$).* By (S4), $`\kappa(s)=p^N\tau^m`$ is a unit in $`B_{\mathrm{dR}}^+`$. Put $`q^+=\kappa(c)\kappa(s)^{-1}-\kappa(\mu)\kappa(d)\in B_{\mathrm{dR}}^+`$. The elements $`c,s,\mu,d`$ lie in $`B^+`$, and by (J) $`j`$ agrees with $`i\circ\kappa`$ on them. Since $`j`$ and $`i`$ are ring homomorphisms (so they preserve inverses of units), $`j(q)=j(c)j(s)^{-1}-j(\mu)j(d)=i(q^+)`$.

*Step 4 (conclusion).* Put $`y=y_0+q\in B`$ and $`x=q^+-x_0\in B_{\mathrm{dR}}^+`$. Additivity of $`\varphi`$ gives $`\varphi(y)-y=(\varphi(y_0)-y_0)+a_1=a`$. By (1) and Step 3,
```math
j(y)-\beta=\bigl(j(y_0)-\beta\bigr)+j(q)=-i(x_0)+i(q^+)=i(x).
```
So $`\varphi(y)-y=a`$ and $`x=y-\beta`$ in $`B_{\mathrm{dR}}`$, as claimed. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/BdR.lean#L209-L222)

```lean
/-- Surjectivity in the fundamental exact sequence: for a in B and β in B_dR there is y in B
with φ(y) − y = a and y − β in B_dR^+.

Known result: Fontaine's period rings and the fundamental exact sequence. -/
lemma Bcris.fundamental_sequence_surjective a β : ∃ y : Bcris, ∃ x : BdRPlus, frobEnd y - y = a ∧
  (x : BdR) = y - β := by
```
