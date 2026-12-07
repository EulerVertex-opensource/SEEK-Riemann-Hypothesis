---
type: lemma
title: "Frobenius-fixed elements of B_max lying in B_dR^+ are in Q_p"
status: draft
source:
  kind: note
depends_on: [grh_pow_smul_mem_range_bplus, grh_b_plus_is_domain, lib_frobenius_xi_p_unit_amax, lib_tilt_cp_valuation_ring_alg_closed, lib_ainf_p_teichmuller_adic_complete, grh_period_ring_actions]
uses_definitions: [lib_amax_bmax, grh_frob_gal, lib_bdr, grh_bd_r_plus_2, lib_ainf, lib_tilt_oc, lib_ainf_cyclotomic_elements, lib_fontaine_theta, grh_hodge_fil]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Bcris.exists_padic_eq_of_frobEnd_fixed"
  module: "Lib.PadicHodge.PeriodRings.FundamentalKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/FundamentalKernel.lean"
  lines: "29-38"
---

## Statement

Let $`p`$ be prime and let $`B`$ be [Colmez’s period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$, with the action of the [monoid](../definitions/grh_frob_gal.md) $`\varphi^{\mathbb N}\times G_p`$ by ring endomorphisms; write $`\varphi\colon B\to B`$ for the action of $`(\varphi,1)`$. Regard $`B`$ inside the [de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md) $`B_{\mathrm{dR}}`$ through the canonical embedding, and $`B_{\mathrm{dR}}^+`$ (the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md)) inside $`B_{\mathrm{dR}}`$.

If $`y\in B`$ satisfies $`\varphi(y)=y`$ and the image of $`y`$ in $`B_{\mathrm{dR}}`$ equals the image of some $`x\in B_{\mathrm{dR}}^+`$, then there is $`a\in\mathbb Q_p`$ whose image in $`B`$ is $`y`$.

## Proof

**Notation and conventions.** Let $`\mathcal O^\flat`$ be the [tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md) of $`\mathcal O_C`$, $`C=\mathbb C_p`$, and let $`A_{\inf}=W(\mathcal O^\flat)`$ be [Fontaine's ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) with Teichmüller lifts $`[x]`$ and Witt vector Frobenius $`\varphi`$. We use the following facts from that definition. Every element of $`A_{\inf}`$ is uniquely $`\sum_{n\ge0}p^n[x_n]`$ with $`x_n\in\mathcal O^\flat`$. Reduction modulo $`p`$ is the map $`\sum p^n[x_n]\mapsto x_0`$, an isomorphism $`A_{\inf}/p\cong\mathcal O^\flat`$. The ring $`A_{\inf}`$ is $`p`$-torsion free and $`p`$-adically complete and separated. Finally, $`\varphi(\sum p^n[x_n])=\sum p^n[x_n^p]`$, and in particular $`\varphi([x])=[x^p]`$. By [the structure of the tilt](../library/fontaine_padic_galois_representations/assets/lib_tilt_cp_valuation_ring_alg_closed.md), $`\mathcal O^\flat`$ is an integral domain of characteristic $`p`$. Take the [cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md)
```math
\mu=[\varepsilon]-1,\qquad \tau=[\varepsilon^{1/p}]-1,\qquad \xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i,\qquad \mu=\xi\tau .
```
By [the definition of the period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), $`\xi`$ generates $`\ker\theta`$, where $`\theta`$ is [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md). Put $`R=A_{\inf}[\xi/p]\subseteq A_{\inf}[1/p]`$, which is the ring $`A_{\inf}[X]/(pX-\xi)`$. Then $`A_{\max}=\varprojlim_k R/p^kR`$ is its $`p`$-adic completion, with projections $`\pi_k\colon A_{\max}\to R/p^kR`$. The ring $`A_{\max}`$ is $`p`$-torsion free and $`p`$-adically complete and separated, and its elements are exactly the convergent sums $`\sum_{n\ge0}b_nX^n`$ with $`b_n\in A_{\inf}`$, $`b_n\to0`$ $`p`$-adically, where $`X=\xi/p`$. Thus $`\xi=pX`$ in $`A_{\max}`$. Write $`\iota\colon A_{\inf}\to A_{\max}`$ for the canonical map. Then $`\pi_k(\iota(a))=a\bmod p^kR`$. Note that $`\iota(p^kA_{\inf})\subseteq p^kA_{\max}`$. Let $`B^+=A_{\max}[1/p]`$ and $`B=B^+[1/\mu]`$. Since $`A_{\max}`$ is $`p`$-torsion free, $`A_{\max}\to B^+`$ is injective. The $`\mathbb Q_p`$-algebra structure of $`B^+`$ is the localization of $`\mathbb Z_p\to A_{\inf}\to A_{\max}\to B^+`$, and that of $`B`$ goes through $`B^+`$.

By parts 1–5 of [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), the monoid $`\varphi^{\mathbb N}\times G_p`$ acts by unital ring endomorphisms on $`A_{\max}`$ and on $`B^+=A_{\max}[1/p]`$, compatibly with $`A_{\inf}`$- and $`A_{\max}`$-scalars; in particular, the action of $`(\varphi,1)`$ gives the unique ring endomorphism $`\varphi`$ extending the Witt vector Frobenius of $`A_{\inf}`$ to $`A_{\max}`$ and $`B^+`$ (see also [Frobenius](../library/colmez_theorie_iwasawa_representations/assets/lib_frobenius_xi_p_unit_amax.md) on $`A_{\max}`$), and the canonical maps $`A_{\inf}\to A_{\max}\to B^+`$ commute with $`\varphi`$. To extend $`\varphi`$ from $`B^+`$ to the localization $`B=B^+[1/\mu]`$, we verify that the image of $`\varphi(\mu)`$ in $`B`$ is a unit. In $`A_{\inf}`$, since $`(\varepsilon^{1/p})^p=\varepsilon`$ and $`\varphi([x])=[x^p]`$, we have $`\varphi(\tau)=\varphi([\varepsilon^{1/p}]-1)=[\varepsilon]-1=\mu`$; applying $`\varphi`$ to $`\mu=\xi\tau`$ therefore yields $`\varphi(\mu)=\varphi(\xi)\varphi(\tau)=\varphi(\xi)\mu`$. By [Frobenius](../library/colmez_theorie_iwasawa_representations/assets/lib_frobenius_xi_p_unit_amax.md) on $`A_{\max}`$, in $`A_{\max}`$ the image of $`\varphi(\xi)`$ equals $`pv`$ for a unit $`v\in A_{\max}^\times`$. Since $`A_{\inf}\to A_{\max}\to B^+`$ commutes with $`\varphi`$, the image in $`B`$ of $`\varphi(\mu)\in B^+`$ equals $`pv\mu`$ (writing $`p,v,\mu`$ for their images in $`B`$). Here $`p`$ is a unit in $`B^+=A_{\max}[1/p]`$ (hence in $`B`$), $`v`$ is a unit in $`A_{\max}`$ (hence in $`B^+`$ and $`B`$), and $`\mu`$ is a unit in $`B=B^+[1/\mu]`$, so $`\varphi(\mu)`$ is a unit in $`B`$. By the universal property of the localization $`B=B^+[1/\mu]`$, the composite $`B^+\xrightarrow{\varphi}B^+\to B`$ extends uniquely to a ring endomorphism $`\varphi\colon B\to B`$ such that the localization map $`B^+\to B`$ commutes with $`\varphi`$. By construction of the action on $`B=B^+[1/\mu]`$ as the localization of the action on $`B^+`$, this unique localized endomorphism is the action of $`(\varphi,1)`$ on $`B`$, so all canonical maps $`A_{\inf}\to A_{\max}\to B^+\to B`$ commute with $`\varphi`$. Because $`(\varphi^n,1)=(\varphi,1)^n`$ in $`\varphi^{\mathbb N}\times G_p`$, the action of $`(\varphi^n,1)`$ is the $`n`$-fold iterate $`\varphi^n`$.

Let $`J=(p,\xi)\subseteq A_{\inf}`$. Since $`\iota(\xi)=pX`$, we have $`\iota(J^k)\subseteq p^kA_{\max}`$ for all $`k`$.

**Claim 1.** $`\varepsilon\ne1`$ and $`\varepsilon^{1/p}\ne1`$ in $`\mathcal O^\flat`$, and $`\mu\ne0`$ in $`A_{\inf}`$. Moreover $`\bar\xi:=\xi\bmod p\in\mathcal O^\flat`$ is nonzero and not a unit.

*Proof.* The coordinate of $`\varepsilon`$ of index $`2`$ is the class of $`\zeta_{p^2}`$ in $`\mathcal O_C/p`$. Since the additive valuation of $`\zeta_{p^2}-1`$, normalized to take the value $`1`$ at $`p`$, is $`1/(p(p-1))<1`$, this class is not $`1`$, so $`\varepsilon\ne1`$. Hence also $`\varepsilon^{1/p}\ne1`$, since its $`p`$-th power is $`\varepsilon`$. The reduction of $`\mu`$ modulo $`p`$ is $`\varepsilon-1\ne0`$, so $`\mu\ne0`$. The reduction of $`\xi`$ is $`\sum_{i=0}^{p-1}(\varepsilon^{1/p})^i=(\varepsilon^{1/p}-1)^{p-1}`$. This uses the identity $`(T-1)^{p-1}=\sum_{i< p}T^i`$ in $`\mathbb F_p[T]`$, obtained by cancelling $`T-1`$ in $`(T-1)^p=T^p-1=(T-1)\sum_{i< p}T^i`$. So $`\bar\xi\ne0`$, as $`\mathcal O^\flat`$ is a domain. Suppose $`\bar\xi`$ were a unit. Then $`\xi u=1-pd`$ for some $`u,d\in A_{\inf}`$, and $`1-pd`$ is a unit of the $`p`$-adically complete ring $`A_{\inf}`$ (geometric series). Hence $`\xi`$ would be a unit and $`\theta(\xi)`$ a unit of $`\mathcal O_C`$, contradicting $`\theta(\xi)=0`$. $`\square`$

**Claim 2.** $`J=(p,[\bar\xi])`$. Consequently, by [completeness](../library/fontaine_corps_periodes_padiques/assets/lib_ainf_p_teichmuller_adic_complete.md) of $`A_{\inf}`$ for the $`(p,[\varpi])`$-adic topology applied with $`\varpi=\bar\xi`$ (Claim 1), we have $`\bigcap_kJ^k=0`$. Moreover, every sequence $`(a_k)`$ in $`A_{\inf}`$ with $`a_{k+1}-a_k\in J^k`$ for all $`k`$ has an element $`a`$ with $`a-a_k\in J^k`$ for all $`k`$.

*Proof.* Both $`\xi`$ and $`[\bar\xi]`$ reduce to $`\bar\xi`$ modulo $`p`$, so $`\xi-[\bar\xi]\in pA_{\inf}`$. Hence $`(p,\xi)=(p,[\bar\xi])`$. $`\square`$

**Claim 3.** Let $`a\in A_{\inf}`$ and $`k\ge0`$. If $`\iota(a)\in p^kA_{\max}`$, then $`a\in J^k`$. In particular $`\iota`$ is injective.

*Proof.* If $`\iota(a)=p^kw`$, then $`a\bmod p^kR=\pi_k(\iota(a))=p^k\pi_k(w)=0`$. So $`a\in p^kR`$, that is, $`a=p^k\sum_{n=0}^Nb_n\xi^np^{-n}`$ in $`A_{\inf}[1/p]`$ with $`b_n\in A_{\inf}`$. Put $`S_1=\sum_{n\le\min(k,N)}b_n\xi^np^{k-n}`$, which lies in $`J^k`$. Put $`s=\sum_{k< n\le N}b_n\xi^{n-k-1}p^{k-n}\in A_{\inf}[1/p]`$. Then $`a-S_1=\xi^{k+1}s`$ lies in $`A_{\inf}`$. We show $`s\in A_{\inf}`$. Let $`e\ge0`$ be least with $`s'=p^es\in A_{\inf}`$, and suppose $`e\ge1`$. Then $`\xi^{k+1}s'=p^e(a-S_1)\in pA_{\inf}`$. Reducing modulo $`p`$ gives $`\bar\xi^{k+1}\bar s'=0`$ in the domain $`\mathcal O^\flat`$, so $`\bar s'=0`$ by Claim 1. Hence $`s'=pd`$ with $`d\in A_{\inf}`$, and $`p^{e-1}s=d\in A_{\inf}`$ because $`A_{\inf}[1/p]`$ has no $`p`$-torsion. This contradicts the minimality of $`e`$. So $`s\in A_{\inf}`$, and $`a=S_1+\xi^{k+1}s\in J^k`$. If $`\iota(a)=0`$, then $`a\in\bigcap_kJ^k=0`$ by Claim 2. $`\square`$

**Claim 4.** For every $`w\in A_{\max}`$ there are $`a\in A_{\inf}`$ and $`z\in A_{\max}`$ with $`pw=\iota(a)+\tau z`$.

*Proof.* We have $`\xi-p=\sum_{i=1}^{p-1}([\varepsilon^{1/p}]^i-1)=\tau g`$ with $`g=\sum_{i=1}^{p-1}\sum_{j< i}[\varepsilon^{1/p}]^j\in A_{\inf}`$. In $`A_{\max}`$ this reads $`p(X-1)=\tau g`$. Hence, for all $`n\ge0`$,
```math
pX^n=p+p(X-1)h_n=p+\tau g\,h_n,\qquad h_n=\sum_{j< n}X^j .
```
Write $`w=\sum_nb_nX^n`$ with $`b_n\to0`$ $`p`$-adically. The series $`a=\sum_npb_n`$ converges in $`A_{\inf}`$, and $`z=g\sum_nb_nh_n`$ converges in $`A_{\max}`$, since $`\iota(b_n)h_n\in p^jA_{\max}`$ whenever $`b_n\in p^jA_{\inf}`$. For each $`N`$ the identity $`p\sum_{n\le N}b_nX^n=\iota(\sum_{n\le N}pb_n)+\tau g\sum_{n\le N}b_nh_n`$ holds by the display. As $`N\to\infty`$, the three partial sums tend to $`pw`$, $`\iota(a)`$ and $`\tau z`$; for the middle one this uses $`\iota(p^jA_{\inf})\subseteq p^jA_{\max}`$. Limits are unique by $`p`$-adic separatedness, so $`pw=\iota(a)+\tau z`$. $`\square`$

**Step 1 (a preimage in $`B^+`$).** For every $`n`$, the action of $`(\varphi^n,1)`$ on $`y`$ is $`\varphi^n(y)=y`$. Its image in $`B_{\mathrm{dR}}`$ is the image of $`x\in B_{\mathrm{dR}}^+`$, which lies in $`\mathrm{Fil}^{0}B_{\mathrm{dR}}=\{j(a)t^0\mid a\in B_{\mathrm{dR}}^+\}`$ by [the de Rham filtration](../definitions/grh_hodge_fil.md), where $`j\colon B_{\mathrm{dR}}^+\hookrightarrow B_{\mathrm{dR}}`$ is the canonical inclusion. Apply [the pole bound](grh_pow_smul_mem_range_bplus.md) with exponent $`a=0`$ and $`\nu=\mu`$; its hypothesis $`\mu\mid\nu`$ holds trivially. It gives $`c\in B^+`$ whose image in $`B`$ is $`\mu^0y=y`$.

**Step 2 ($`\varphi(c)=c`$).** The image of $`\varphi(c)-c`$ in $`B`$ is $`\varphi(y)-y=0`$. By the definition of the localization $`B=B^+[1/\mu]`$, we get $`\mu^k(\varphi(c)-c)=0`$ in $`B^+`$ for some $`k`$. The image of $`\mu`$ in $`B^+`$ is nonzero, because $`\mu\ne0`$ (Claim 1), $`\iota`$ is injective (Claim 3) and $`A_{\max}\to B^+`$ is injective. Since $`B^+`$ [is an integral domain](grh_b_plus_is_domain.md), it follows that $`\varphi(c)=c`$.

**Step 3 (clearing $`p`$).** Since $`B^+=A_{\max}[1/p]`$, there are $`m\in\mathbb N`$ and $`y_1\in A_{\max}`$ with $`p^mc=y_1`$ in $`B^+`$. The element $`p^mc`$ is fixed by $`\varphi`$, since $`\varphi(p)=p`$ and $`\varphi(c)=c`$. As $`A_{\max}\to B^+`$ is injective and commutes with $`\varphi`$, we get $`\varphi(y_1)=y_1`$ in $`A_{\max}`$.

**Step 4 (contraction).** By Claim 4, $`py_1=\iota(a_0)+\tau z_0`$ with $`a_0\in A_{\inf}`$ and $`z_0\in A_{\max}`$. Define $`a_k=\varphi^k(a_0)\in A_{\inf}`$ and $`z_{k+1}=X\varphi(z_k)\in A_{\max}`$. We show by induction that
```math
py_1=\iota(a_k)+\tau p^kz_k\qquad(k\ge0).
```
The case $`k=0`$ is the choice of $`a_0,z_0`$. Suppose the identity holds for $`k`$, and apply $`\varphi`$ to it. We have $`\varphi(y_1)=y_1`$ and $`\varphi\iota=\iota\varphi`$. Also $`\varphi(\tau)=[\varepsilon]-1=\mu`$, because $`\varphi([\varepsilon^{1/p}])=[\varepsilon]`$, and $`\mu=\tau\xi=\tau pX`$ in $`A_{\max}`$. Hence $`py_1=\iota(a_{k+1})+\tau pX\,p^k\varphi(z_k)=\iota(a_{k+1})+\tau p^{k+1}z_{k+1}`$.

**Step 5 (the limit).** Subtracting the identities for $`k`$ and $`k+1`$ gives $`\iota(a_{k+1}-a_k)=\tau p^k(z_k-pz_{k+1})\in p^kA_{\max}`$. So $`a_{k+1}-a_k\in J^k`$ by Claim 3. By Claim 2 there is $`\alpha\in A_{\inf}`$ with $`\alpha-a_k\in J^k`$ for every $`k`$, and then $`\iota(\alpha)-\iota(a_k)\in p^kA_{\max}`$. Therefore
```math
py_1-\iota(\alpha)=\tau p^kz_k+\bigl(\iota(a_k)-\iota(\alpha)\bigr)\in p^kA_{\max}\qquad\text{for all }k,
```
and $`p`$-adic separatedness of $`A_{\max}`$ gives $`py_1=\iota(\alpha)`$. Then $`\iota(\varphi(\alpha))=\varphi(py_1)=py_1=\iota(\alpha)`$, so $`\varphi(\alpha)=\alpha`$ by injectivity of $`\iota`$ (Claim 3).

**Step 6 (Frobenius-fixed Witt vectors).** Write $`\alpha=\sum_np^n[x_n]`$ with $`x_n\in\mathcal O^\flat`$. Then $`\sum_np^n[x_n^p]=\varphi(\alpha)=\alpha`$, so $`x_n^p=x_n`$ for all $`n`$ by uniqueness of the expansion. The polynomial $`T^p-T`$ has at most $`p`$ roots in the domain $`\mathcal O^\flat`$, and the $`p`$ elements $`j\cdot1`$ ($`0\le j< p`$) are roots. So $`x_n=j_n\cdot1`$ with $`j_n\in\{0,\dots,p-1\}`$. We use the elementary congruence: if $`u\equiv u'\pmod{p^r}`$ with $`r\ge1`$ in a commutative ring, then $`u^p\equiv u'^p\pmod{p^{r+1}}`$. This follows from expanding $`(u+p^rd)^p`$: the term with $`i=1`$ is divisible by $`p\cdot p^r`$, and the terms with $`i\ge2`$ are divisible by $`p^{ri}`$ with $`ri\ge r+1`$. For $`0\le j< p`$ we have $`j^p\equiv j\pmod p`$, so by the congruence $`j^{p^{n+1}}\equiv j^{p^n}\pmod{p^{n+1}}`$. Hence $`T_j=\lim_nj^{p^n}\in\mathbb Z_p`$ exists, with $`T_j^p=T_j`$ and $`T_j\equiv j\pmod p`$. Let $`t_j`$ be the image of $`T_j`$ in $`A_{\inf}`$, and let $`x=j\cdot1`$. Then $`t_j\equiv j\equiv[x]\pmod p`$, because $`[x]`$ reduces to $`x`$. Also $`[x]^p=[x^p]=[x]`$, the Teichmüller map being multiplicative. By the congruence, $`[x]=[x]^{p^n}\equiv t_j^{p^n}=t_j\pmod{p^{n+1}}`$ for every $`n`$, so $`[x]=t_j`$ by $`p`$-adic separatedness. Now put $`b=\sum_np^nT_{j_n}\in\mathbb Z_p`$. The ring map $`\mathbb Z_p\to A_{\inf}`$ sends $`p^N\mathbb Z_p`$ into $`p^NA_{\inf}`$. Comparing partial sums and using separatedness, the image of $`b`$ in $`A_{\inf}`$ is $`\sum_np^nt_{j_n}=\sum_np^n[x_n]=\alpha`$.

**Step 7 (conclusion).** By Steps 3, 5 and 6, $`p^{m+1}c=py_1=\iota(\alpha)`$ is the image of $`b\in\mathbb Z_p`$ in $`B^+`$. Let $`a=b/p^{m+1}\in\mathbb Q_p`$. The $`\mathbb Q_p`$-algebra structure of $`B^+`$ is the localization of the map from $`\mathbb Z_p`$, so the image of $`a`$ in $`B^+`$ is (image of $`b`$)$`\cdot p^{-(m+1)}=c`$. Mapping to $`B`$, the image of $`a`$ in $`B`$ is the image of $`c`$, which is $`y`$ by Step 1. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/FundamentalKernel.lean#L29-L38)

```lean
/-- Kernel in the fundamental exact sequence: an element y of B with φ(y) = y whose image in
B_dR lies in B_dR^+ belongs to Q_p.

Known result: Fontaine's period rings and the fundamental exact sequence. -/
lemma Bcris.exists_padic_eq_of_frobEnd_fixed {y : Bcris} (h : frobEnd y = y) {x : BdRPlus} (hx :
  (y : BdR) = x) : ∃ a : ℚ_[p], a = y := by
```
