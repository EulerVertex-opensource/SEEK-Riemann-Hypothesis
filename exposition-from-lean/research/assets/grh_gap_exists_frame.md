---
type: lemma
title: "A period matrix yields a Kisin-type frame"
status: draft
source:
  kind: note
depends_on: [grh_gap_is_period_matrix_exists_basis, grh_gap_frob_end_mem_bicommutant, grh_frob_e_dvd_iff, grh_b_plus_is_domain, grh_tau_dvd_of_theta_frob_end, lib_ax_sen_tate, lib_tilt_cp_valuation_ring_alg_closed, lib_ker_theta_generated_by_xi, grh_period_ring_actions]
uses_definitions: [lib_ainf, lib_amax_bmax, lib_ainf_cyclotomic_elements, grh_the_prime, grh_lift_chart, grh_chart_e, grh_bicommutant, grh_fixes_theta_z, grh_extend_to_b_plus, lib_tilt_oc, lib_fontaine_theta, grh_chart_s, grh_chart_z, grh_chart_phi, grh_frob_e, grh_series_equiv, grh_adic_basis, grh_coord0, grh_theta_b_plus, grh_amax_image]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.IsPeriodMatrix.exists_frame"
  module: "Lib.PadicHodge.WachKisin.PeriodMatrixFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/PeriodMatrixFrame.lean"
  lines: "53-128"
---

## Statement

Let $`p`$ be [the fixed prime](../definitions/grh_the_prime.md), $`c`$ a [chart](../definitions/grh_lift_chart.md) with image ring $`S\subseteq A_{\inf}`$ of its power series map, where $`A_{\inf}`$ is the [period ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md), and $`B^+`$ the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B^+`$. Let $`d`$ be a finite index set, $`U`$ a $`d\times d`$ matrix over $`B^+`$, $`h\in\mathbb N`$ and $`v\in A_{\inf}^\times`$, and assume that $`U`$ is a period matrix for $`c`$ with exponent $`h`$ and unit $`v`$.

Here, for a finite index set $`d`$, a $`d\times d`$ matrix $`U`$ over $`B^+`$, $`h\in\mathbb N`$ and a unit $`v\in A_{\inf}^\times`$, we say that $`U`$ is a period matrix for $`c`$ with exponent $`h`$ and unit $`v`$ if: (i) $`UU'=(E\tau)^h\cdot1`$ for some matrix $`U'`$ over $`B^+`$; (ii) $`\varphi(U)=v\,UF`$ for some matrix $`F`$ with entries in $`S_B`$ that has a left inverse over $`B^+`$; (iii) for every $`g`$ that [fixes](../definitions/grh_fixes_theta_z.md) $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$ there is a matrix $`r`$ over $`A_{\inf}`$ with $`\iota_{B^+/A_{\inf}}(r)\,(g\cdot U)=U`$; (iv) for every $`S`$-linear endomorphism $`f`$ of $`A_{\inf}`$ and every $`y\in(B^+)^d`$, if $`Uy\in E^h(B^+)^d`$ then $`U\widehat f(y)\in E^h(B^+)^d`$, with $`\widehat f`$ the [chosen extension](../definitions/grh_extend_to_b_plus.md) of $`f`$. Here $`E\in S`$ is the [element of the chart](../definitions/grh_chart_e.md) associated with $`\xi`$, $`\tau`$ is the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`S_B\subseteq B^+`$ is the [chart bicommutant](../definitions/grh_bicommutant.md), $`\varphi`$ is the Frobenius (applied entrywise), and $`\iota_{B^+/A_{\inf}}`$ is the structure map.

Then there are $`d\times d`$ matrices $`Q,L`$ over $`A_{\inf}`$, $`Z,Z'`$ over $`B^+`$ and $`B`$ over $`S`$ such that

```math
QL=\tau^h\cdot1,\qquad UZ=E^h\,\iota_{B^+/A_{\inf}}(Q),\qquad Z'Z=E^h\cdot1,\qquad \varphi(Q)=v\,Q\,B,
```

every entry of $`Z`$ lies in $`S_B`$, and for every $`g`$ that fixes $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$ there is a matrix $`G`$ over $`A_{\inf}`$ with $`g\cdot Z=Z\,\iota_{B^+/A_{\inf}}(G)`$.

## Proof

**Conventions.** Write $`\iota=\iota_{B^+/A_{\inf}}`$, and let $`I\subseteq B^+`$ be the [image](../definitions/grh_amax_image.md) of $`A_{\max}`$. Elements of $`A_{\inf}`$, in particular of $`S`$, act on $`B^+`$ through $`\iota`$. In identities in $`B^+`$ we write $`E^h`$ for $`\iota(E)^h`$. Let $`\pi\colon A_{\inf}\to\mathcal O^\flat`$ be the zeroth Witt coordinate, where $`\mathcal O^\flat`$ is the [tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md), and let $`R=\pi|_S\colon S\to\mathcal O^\flat`$. For $`k\ge0`$ let $`\mathrm{co}_k\colon\mathcal O^\flat\to\mathcal O_C/p`$ be the $`k`$-th component of an element of $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p`$. Put $`\theta_n=\theta\circ\varphi^{-n}\colon A_{\inf}\to\mathcal O_C`$, and let $`G_S`$ be the set of $`g\in G_p`$ with $`g\cdot s=s`$ for all $`s\in S`$. For a vector or matrix $`M`$ over $`\mathcal O^\flat`$, $`M^{(p^n)}`$ is the entrywise $`p^n`$-th power. Maps and group elements are applied to matrices entrywise. By the [chart axioms](../definitions/grh_lift_chart.md) and the [definition](../definitions/grh_chart_e.md) of $`E`$, there is $`v_c\in A_{\inf}^\times`$ with $`Ev_c=\xi`$. Let $`(b_i,\lambda_i)_{i\in J}`$ be the [chosen adic basis](../definitions/grh_adic_basis.md) of $`A_{\inf}`$ over $`S`$, with $`\mathfrak m_S=(p,z)\subseteq S`$, and let $`\lambda_0`$ be the [distinguished coordinate](../definitions/grh_coord0.md), which is $`S`$-linear with $`\lambda_0(s)=s`$ for $`s\in S`$.

**Standard facts.**

- (F1) Since $`\mathcal O^\flat`$ is a perfect domain of characteristic $`p`$ ([valuation ring property](../library/fontaine_padic_galois_representations/assets/lib_tilt_cp_valuation_ring_alg_closed.md)), the Witt vector ring $`A_{\inf}=W(\mathcal O^\flat)`$ is $`p`$-torsion-free and $`p`$-adically separated and complete (Serre, *Local Fields*, Ch. II, §§5–6). The map $`\pi`$ is a ring homomorphism with kernel $`pA_{\inf}`$. Moreover $`\pi([x])=x`$, and $`a`$ is a unit if and only if $`\pi(a)`$ is. The Frobenius $`\varphi`$ is a ring automorphism with $`\varphi(p)=p`$ and $`\pi\circ\varphi=(\cdot)^p\circ\pi`$. The group $`G_p`$ acts on $`\mathcal O^\flat`$ and on $`A_{\inf}`$ by ring automorphisms commuting with $`\varphi`$, with $`\pi(g\cdot a)=g\cdot\pi(a)`$ and $`g[x]=[gx]`$. $`A_{\inf}`$ is a domain: write nonzero $`a,b`$ as $`p^ka',p^lb'`$ with $`\pi(a')\pi(b')\ne0`$, so $`ab=p^{k+l}a'b'\ne0`$.
- (F2) $`\mathcal O^\flat`$ is a valuation ring for a real valuation $`v_R`$ ([same result](../library/fontaine_padic_galois_representations/assets/lib_tilt_cp_valuation_ring_alg_closed.md)). For a nonunit $`t`$ we have $`v_R(t)>0`$, hence $`\bigcap_nt^n\mathcal O^\flat=0`$. Each $`\mathrm{co}_k`$ is a ring homomorphism, $`\mathrm{co}_{k+n}(x^{p^n})=\mathrm{co}_k(x)`$, the $`p^n`$-th root of $`x`$ has components $`(\mathrm{co}_{k+n}(x))_k`$, and $`x`$ is determined by its components.
- (F3) [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta`$ is a surjective $`G_p`$-equivariant ring homomorphism with $`\theta([x])=x^\sharp`$ and $`\theta(w)\bmod p=\mathrm{co}_0(\pi(w))`$ (the case $`n=0`$ of its ghost description). Hence $`\theta_n`$ is surjective and $`G_p`$-equivariant, and by (F1), (F2)

  $`\displaystyle \theta_n(a)\bmod p=\mathrm{co}_0\bigl(\pi(a)^{1/p^n}\bigr)=\mathrm{co}_n(\pi(a))\qquad(a\in A_{\inf}).`$

- (F4) By parts 1–5 of [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), the product monoid $`\mathbb N\times G_p`$ acts by unital ring endomorphisms on $`A_{\max}`$ (compatibly with $`A_{\inf}`$-scalars) and on $`B^+=A_{\max}[1/p]`$ (compatibly with both $`A_{\max}`$-scalars and $`A_{\inf}`$-scalars), where $`(1,1)`$ acts as $`\varphi`$ and $`(0,g)`$ acts as $`g`$ on $`A_{\inf}`$. Taking $`(1,1)`$ gives the ring endomorphism $`\varphi`$, and restricting along $`g\mapsto(0,g)`$ by parts 7–8 gives $`G_p`$-actions on $`A_{\max}`$ and $`B^+`$ by ring endomorphisms (hence automorphisms, with inverse given by $`g^{-1}`$) preserving the same scalar compatibilities. For every $`m\in\mathbb N\times G_p`$ (in particular $`\varphi`$ and each $`g\in G_p`$), $`a\in A_{\inf}`$, and $`x\in B^+`$, $`A_{\inf}`$-scalar compatibility on $`B^+`$ (parts 5 and 8) reads $`m(\iota(a)x)=\iota(m\cdot a)\,m(x)`$; setting $`x=1`$ (using $`m(1)=1`$) yields $`\varphi\circ\iota=\iota\circ\varphi`$ and $`g\circ\iota=\iota\circ g`$ (and similarly for $`A_{\inf}\to A_{\max}`$ by parts 2 and 8). Writing $`j\colon A_{\max}\to B^+`$ for the canonical localization map so that $`I=j(A_{\max})`$, $`A_{\max}`$-scalar compatibility on $`B^+`$ (parts 4 and 8) applied to $`j(a)=a\cdot1`$ ($`a\in A_{\max}`$) gives $`\varphi(j(a))=j(\varphi(a))\in I`$ and $`g(j(a))=j(g\cdot a)\in I`$ (since $`\varphi(a),g\cdot a\in A_{\max}`$ by parts 1 and 7), so both $`\varphi`$ and every $`g\in G_p`$ map $`I`$ into $`I`$. [The map](../definitions/grh_theta_b_plus.md) $`\theta_{B^+}`$ is a ring homomorphism with $`\theta_{B^+}\circ\iota=\theta`$. The ring $`B^+`$ is a domain by [the domain lemma](grh_b_plus_is_domain.md).
- (F5) By [the description](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) of $`\ker\theta`$, $`\ker\theta=\xi A_{\inf}`$ and $`\delta=(\varphi(\xi)-\xi^p)/p`$ is a unit of $`A_{\inf}`$. By the [cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`\mu=\xi\tau`$, and $`\xi-p=\sum_{i< p}([\varepsilon^{1/p}]^i-1)=\tau c`$ for some $`c\in A_{\inf}`$. Also $`\theta(\varphi^{-k}\tau)=\zeta_{p^{k+1}}-1`$.
- (F6) The chart map is an isomorphism $`\alpha\colon W[[X]]\to S`$, $`W=W(\mathbb F_{p^f})`$ ([series isomorphism](../definitions/grh_series_equiv.md)). Here $`z=\alpha(X)=[\varpi^\flat]`$ is a nonunit ([coordinate](../definitions/grh_chart_z.md)), and $`\varphi(S)\subseteq S`$ ([Frobenius of the chart](../definitions/grh_chart_phi.md)). Hence $`\varphi^n(E)\in S`$ ([Frobenius iterates](../definitions/grh_frob_e.md)). By [divisibility](grh_frob_e_dvd_iff.md) by $`\varphi^n(E)`$, for $`a\in A_{\inf}`$ we have $`\varphi^n(E)\mid a\iff\theta_n(a)=0`$. In particular $`\theta(E)=0`$. If $`G`$ is $`S`$-linear, then $`G(\iota(s)x)=\iota(s)G(x)`$, so $`\iota(S)\subseteq S_B`$ by the [definition](../definitions/grh_bicommutant.md) of $`S_B`$; and $`S_B`$ is a subring of $`B^+`$.

**Claim 1.** $`\pi(\tau)`$ is a nonzero nonunit and $`\pi(\xi)\ne0`$. The map $`\iota`$ is injective; in particular $`\iota(E)\ne0`$ and $`\iota(\tau)\ne0`$.

*Proof.* $`\theta(\tau)=\zeta_p-1`$ is a nonunit of $`\mathcal O_C`$, so $`\tau`$ and hence $`\pi(\tau)`$ are nonunits (F1). If $`\pi(\tau)=0`$, then $`\tau=pb`$ and $`\zeta_{p^2}-1=\theta(\varphi^{-1}\tau)\in p\mathcal O_C`$, which is false since $`|\zeta_{p^2}-1|=p^{-1/(p(p-1))}>p^{-1}`$. Next, $`\pi(\mu)=\varepsilon-1`$, and $`\varepsilon\ne1`$, since otherwise injectivity of Frobenius on the perfect ring $`\mathcal O^\flat`$ would give $`\varepsilon^{1/p}=1`$, i.e. $`\pi(\tau)=0`$. So $`\pi(\xi)\pi(\tau)=\pi(\mu)\ne0`$, and $`\pi(\xi)\ne0`$.

Next, if $`\tau^n\mid a`$ for all $`n`$, then $`a=0`$. Indeed, suppose $`a\ne0`$ and write $`a=p^ka'`$ with $`\pi(a')\ne0`$ (F1). If $`\tau^nb=p^ka'`$ with $`k\ge1`$, then $`\pi(\tau)^n\pi(b)=0`$, so $`\pi(b)=0`$, $`b=pb'`$ and $`\tau^nb'=p^{k-1}a'`$. Repeating this, $`\tau^n\mid a'`$ for all $`n`$, so $`\pi(a')\in\bigcap_n\pi(\tau)^n\mathcal O^\flat=0`$ (F2), a contradiction.

Now let $`\iota(a)=0`$. Note that $`\theta_{B^+}(\iota(\tau))=\theta(\tau)\ne0`$, so $`\iota(\tau)\ne0`$. We show by induction that $`a=\tau^na_n`$ with $`\iota(a_n)=0`$. From $`\iota(\tau)^n\iota(a_n)=0`$ and (F4) we get $`\iota(a_n)=0`$. Then for all $`j`$, $`\theta(\varphi^{j+1}a_n)=\theta_{B^+}(\varphi^{j+1}\iota(a_n))=0`$, so $`\tau\mid a_n`$ by [divisibility](grh_tau_dvd_of_theta_frob_end.md) by $`\tau`$ from Frobenius iterates. Hence $`a=0`$. Finally, $`E\ne0`$ because $`Ev_c=\xi`$ and $`\pi(\xi)\ne0`$.

**Claim 2.** (a) If $`y\in S_B`$ is a unit of $`B^+`$, then $`y^{-1}\in S_B`$. (b) $`q:=\iota(p)^{-1}\in S_B`$. (c) $`\iota(\varphi(E))`$ is a unit of $`B^+`$, and $`u:=\iota(\varphi(E))^{-1}\in S_B`$.

*Proof.* (a) Let $`G`$ be $`S`$-linear with $`G(I)\subseteq I`$. Then $`G(x)=G(y\cdot y^{-1}x)=yG(y^{-1}x)`$, so $`G(y^{-1}x)=y^{-1}G(x)`$. (b) $`p\in S`$, so $`\iota(p)\in S_B`$ (F6), and it is a unit of $`B^+`$. (c) In $`A_{\max}`$ put $`x=\xi/p`$. By (F5), $`\varphi(\xi)=\xi^p+p\delta=p(\delta+p^{p-1}x^p)`$. Since $`\delta`$ is a unit, $`p^{p-1}\in pA_{\max}`$ and $`A_{\max}`$ is $`p`$-adically complete, the factor $`\delta(1+\delta^{-1}p^{p-1}x^p)`$ is a unit (geometric series). So $`\iota(\varphi(\xi))`$ is a unit of $`B^+`$. From $`\varphi(E)\varphi(v_c)=\varphi(\xi)`$, the element $`\iota(\varphi(E))`$ divides a unit, so it is a unit. As $`\varphi(E)\in S`$, (a) and (F6) give $`u\in S_B`$.

**Claim 3.** For every $`y\in B^+`$ there are $`n\in\mathbb N`$, $`a\in A_{\inf}`$ and $`w\in B^+`$ with $`p^ny=\iota(a)+\iota(\mu)^hw`$. The same then holds for every $`n'\ge n`$, with $`p^{n'-n}a`$ and $`p^{n'-n}w`$.

*Proof.* First let $`b\in A_{\max}`$. By the [definition](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\max}`$, $`b=\sum_na_nx^n`$ with $`x=\xi/p,\ a_n\in A_{\inf}`$ and $`a_n\to0`$ $`p`$-adically. With $`c`$ from (F5) and $`S_n=\sum_{i=0}^{n-2}x^i`$ ($`S_1=0`$), we have in $`A_{\max}`$, for $`n\ge1`$,

```math
\mu cS_n=\xi(\xi-p)S_n=p^2x(x-1)S_n=p^2(x^n-x),\qquad\text{so}\qquad p^2x^n=p\xi+\mu cS_n .
```

Summing termwise, which is allowed by $`p`$-adic completeness of $`A_{\inf}`$ and $`A_{\max}`$, gives $`p^2b=a+\mu w`$ with $`a=p^2a_0+p\xi\sum_{n\ge1}a_n\in A_{\inf}`$ and $`w=c\sum_{n\ge1}a_nS_n\in A_{\max}`$. Applying this to $`w`$ and iterating $`h`$ times gives $`p^{2h}b=a'+\mu^hw'`$ with $`a'\in A_{\inf}`$ and $`w'\in A_{\max}`$: from $`p^{2m}b=a_m+\mu^mw_m`$ and $`p^2w_m=a''+\mu w''`$ we get $`p^{2m+2}b=(p^2a_m+\mu^ma'')+\mu^{m+1}w''`$. For $`y\in B^+`$ choose $`k`$ and $`b\in A_{\max}`$ with $`p^ky=j(b)`$, where $`j\colon A_{\max}\to B^+`$ is the localization map from (F4). Applying $`j`$ to the preceding identity gives $`p^{k+2h}y=\iota(a')+\iota(\mu)^hj(w')`$.

**Claim 4.** Let $`y\in A_{\inf}`$ and $`n\ge0`$. If an $`S`$-submodule $`P\subseteq A_{\inf}`$ contains $`\mathfrak m_S^nA_{\inf}`$ and every $`\lambda_i(y)b_i`$, then $`y\in P`$.

*Proof.* Let $`\Lambda`$ be the $`S`$-span of the $`b_i`$. Density says $`A_{\inf}=\Lambda+\mathfrak m_SA_{\inf}`$. Hence $`A_{\inf}=\Lambda+\mathfrak m_S^kA_{\inf}`$ for all $`k`$, by induction: $`\Lambda+\mathfrak m_S^k(\Lambda+\mathfrak m_SA_{\inf})\subseteq\Lambda+\mathfrak m_S^{k+1}A_{\inf}`$. Write $`y=\sum_ja_jb_j+r`$ with $`a`$ finitely supported and $`r\in\mathfrak m_S^nA_{\inf}`$. Applying the $`S`$-linear map $`\lambda_i`$ and using duality gives $`\lambda_i(y)-a_i=\lambda_i(r)\in\mathfrak m_S^n`$. For a finite $`F\supseteq\mathrm{supp}a`$,

```math
y=\sum_{i\in F}\lambda_i(y)b_i+\Bigl(r-\sum_{i\in F}(\lambda_i(y)-a_i)b_i\Bigr),
```

and the bracket lies in $`\mathfrak m_S^nA_{\inf}\subseteq P`$. So $`y\in P`$.

**Claim 5.** Let $`n\ge0`$, let $`f\colon A_{\inf}\to S`$ be $`S`$-linear, $`\alpha_0\in S`$ and $`r\in A_{\inf}`$ with $`\theta_n(\alpha_0)\mid\theta_n(r)`$ in $`\mathcal O_C`$. Then there is $`x\in S`$ with $`\varphi^n(E)\mid f(r)-\alpha_0x`$ in $`A_{\inf}`$. Hence $`\theta_n(f(r))=\theta_n(\alpha_0)\theta_n(x)`$.

*Proof.* By surjectivity of $`\theta_n`$ (F3), $`\theta_n(r)=\theta_n(\alpha_0)\theta_n(a)`$ for some $`a\in A_{\inf}`$. Then $`\theta_n(r-\alpha_0a)=0`$, so $`r-\alpha_0a=\varphi^n(E)b`$ (F6). Applying $`f`$, with $`\alpha_0,\varphi^n(E)\in S`$, gives $`f(r)-\alpha_0f(a)=\varphi^n(E)f(b)`$. Take $`x=f(a)`$. The last assertion follows from $`\theta_n(\varphi^n(E))=\theta(E)=0`$.

**Claim 6.** If $`a\in A_{\inf}`$ and $`\theta_n(a)=0`$ for all $`n\ge0`$, then $`a=0`$.

*Proof.* By (F3), $`\mathrm{co}_n(\pi(a))=0`$ for all $`n`$, so $`\pi(a)=0`$ (F2) and $`a=pa_1`$. Since $`\mathcal O_C`$ is torsion-free, $`\theta_n(a_1)=0`$ for all $`n`$. Iterating, $`a\in\bigcap_kp^kA_{\inf}=0`$.

**Claim 7.** Let $`y\in\mathcal O^\flat`$ be fixed by every $`g\in G_S`$. For every $`N\ge0`$ there is $`n_0`$ such that for every $`n\ge n_0`$ some $`s\in S`$ satisfies $`\mathrm{co}_N(y)=\mathrm{co}_n(\pi(s))`$.

*Proof.* (i) Put $`T_n=\theta_n(S)`$, a subring of $`\mathcal O_C`$. Since $`\theta_n(s)=\theta_{n+1}(\varphi(s))`$ and $`\varphi(S)\subseteq S`$, we have $`T_n\subseteq T_{n+1}`$. We claim that $`T_n`$ is a finitely generated $`\mathbb Z_p`$-module. Let $`G_n\in W[[X]]`$ with $`\alpha(G_n)=\varphi^n(E)`$. Then $`\pi(\varphi^n(E))=\pi(E)^{p^n}=(\pi(\xi)\pi(v_c)^{-1})^{p^n}\ne0`$ (Claim 1). So $`G_n\notin pW[[X]]`$, and its reduction in $`\mathbb F_{p^f}[[X]]`$ is $`X^{N_n}`$ times a unit. That is, the coefficients of $`X^k`$ in $`G_n`$ lie in $`pW`$ for $`k< N_n`$, and the coefficient of $`X^{N_n}`$ is a unit of $`W`$. By the Weierstrass division theorem over the complete discrete valuation ring $`W`$ (Washington, *Introduction to Cyclotomic Fields*, Prop. 7.2), every $`F\in W[[X]]`$ is $`F=HG_n+\sum_{k< N_n}r_kX^k`$ with $`r_k\in W`$. Applying $`\theta_n\circ\alpha`$ and using $`\theta_n(\varphi^n(E))=0`$, we get $`\theta_n(\alpha(F))=\sum_{k< N_n}\theta_n(\alpha(r_k))\theta_n(z)^k`$. Set $`\psi=(\theta_n\circ\alpha)|_W\colon W\to\mathcal O_C`$. This ring homomorphism is $`\mathbb Z_p`$-linear: for $`u\in\mathbb Z_p\subseteq W`$ and an integer $`u_m\equiv u\pmod{p^m}`$, one has $`\psi(u)-u_m=\psi(u-u_m)\in p^m\mathcal O_C`$, hence $`\psi(u)-u\in p^m\mathcal O_C`$ for every $`m`$, giving $`\psi(u)=u`$. Also $`W`$ is free of rank $`f`$ over $`\mathbb Z_p`$ (Serre, *Local Fields*, Ch. II, §5). So $`T_n`$ is generated over $`\mathbb Z_p`$ by the finitely many elements $`\theta_n(\alpha(w_j))\theta_n(z)^k`$, with $`w_j`$ a $`\mathbb Z_p`$-basis of $`W`$.

(ii) Hence every element of $`T_n`$ is integral over $`\mathbb Z_p`$ (Atiyah–Macdonald, Prop. 5.1), so it lies in $`\overline{\mathbb Q}_p`$. Moreover $`T_n[1/p]`$ is a domain of finite dimension over $`\mathbb Q_p`$, hence a field. So $`K=\bigcup_nT_n[1/p]`$ is a subfield of $`\overline{\mathbb Q}_p`$.

(iii) Let $`H=\mathrm{Gal}(\overline{\mathbb Q}_p/K)`$, a closed subgroup of $`G_p`$. Then $`H\subseteq G_S`$: for $`g\in H`$ and $`s\in S`$, $`\theta_n(gs-s)=g\theta_n(s)-\theta_n(s)=0`$ for all $`n`$, so $`gs=s`$ by Claim 6.

(iv) Fix $`N`$ and put $`x=\theta_N([y])\in\mathcal O_C`$. For $`g\in H\subseteq G_S`$ we have $`g[y]=[gy]=[y]`$, so $`gx=x`$. By the [Ax–Sen–Tate theorem](../library/ax_zeros_polynomials/assets/lib_ax_sen_tate.md), $`x`$ lies in the closure of $`\overline{\mathbb Q}_p^H`$. By infinite Galois theory, $`\overline{\mathbb Q}_p^H=K`$. So there is $`x'\in K`$ with $`|x-x'|<|p|`$. Then $`x'\in\mathcal O_C`$ and $`x-x'\in p\mathcal O_C`$. Choose $`a,n_0`$ and $`s_0\in S`$ with $`p^ax'=\theta_{n_0}(s_0)`$. For $`n\ge n_0`$, $`p^ax'=\theta_n(s_n)`$ with $`s_n=\varphi^{n-n_0}(s_0)\in S`$.

(v) For $`n\ge n_0`$, apply Claim 5 with $`f=\lambda_0`$, $`\alpha_0=p^a`$ and $`r=s_n`$. This is allowed since $`\theta_n(p^a)=p^a`$ divides $`p^ax'`$ in $`\mathcal O_C`$. It gives $`s\in S`$ with $`p^ax'=\theta_n(\lambda_0(s_n))=p^a\theta_n(s)`$, so $`x'=\theta_n(s)`$. By (F3) and $`\pi([y])=y`$,

```math
\mathrm{co}_N(y)=x\bmod p=x'\bmod p=\theta_n(s)\bmod p=\mathrm{co}_n(\pi(s)).
```

**Claim 8.** Let $`\rho\colon S\to D`$ be a ring homomorphism to a nonzero commutative ring and $`X\subseteq S^d`$. Assume that for $`t\in S^d`$, if $`\rho(t\cdot x)=0`$ for all $`x\in X`$, then $`\rho(t_l)=0`$ for all $`l`$. Then there is $`N\in M_d(S)`$ with every row in $`X`$ and $`\rho(\det N)\ne0`$.

*Proof.* Among the $`N`$ with $`\rho(\det N)\ne0`$ (for example $`N=1`$), choose one whose set of rows lying in $`X`$ is maximal under inclusion. Suppose row $`k`$ is not in $`X`$, and let $`t_l=\mathrm{adj}(N)_{lk}`$. For $`x\in X`$ let $`N'`$ be $`N`$ with row $`k`$ replaced by $`x`$. The cofactors along row $`k`$ do not involve row $`k`$, so Laplace expansion gives $`\det N'=t\cdot x`$. If $`\rho(t\cdot x)\ne0`$, then $`N'`$ contradicts maximality. So $`\rho(t\cdot x)=0`$ for all $`x\in X`$, hence $`\rho(t_l)=0`$ for all $`l`$, and $`\rho(\det N)=\sum_l\rho(N_{kl})\rho(t_l)=0`$, a contradiction.

**Claim 9.** Let $`V`$ be a valuation ring and a domain, and let $`M\in M_d(V)`$ with $`\det M=0`$. Then there are $`a\in V^d`$ and $`\nu\in d`$ with $`a_\nu=1`$ and $`Ma=0`$, such that $`\gamma(a)=a`$ for every ring endomorphism $`\gamma`$ of $`V`$ with $`M\gamma(a)=0`$.

*Proof.* Over $`\mathrm{Frac}V`$ the matrix $`M`$ has a nonzero kernel vector; clearing denominators gives $`0\ne w\in V^d`$ with $`Mw=0`$. Choose such a $`w`$ with support minimal under inclusion. The ideals $`w_iV`$ are totally ordered, so we may pick $`\nu`$ with $`w_\nu\mid w_i`$ for all $`i`$, and put $`a=w/w_\nu\in V^d`$. Then $`a_\nu=1`$, $`Ma=0`$ (domain), and $`\mathrm{supp}a=\mathrm{supp}w`$. If $`M\gamma(a)=0`$, then $`b=\gamma(a)-a\in\ker M`$, $`b_\nu=0`$, and $`b_i=0`$ for $`i\notin\mathrm{supp}a`$. So $`\mathrm{supp}b\subsetneq\mathrm{supp}w`$, and minimality forces $`b=0`$.

**Step 1 (data).** By the hypothesis, (i) gives $`U'`$ with $`UU'=E^h\iota(\tau)^h\cdot1`$, (ii) gives $`F`$ over $`S_B`$ with $`\varphi(U)=\iota(v)UF`$, and (iii) gives $`\rho_g`$ for each $`g`$ fixing $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$. By [the basis lemma for period matrices](grh_gap_is_period_matrix_exists_basis.md) there are $`Q`$ over $`A_{\inf}`$ and $`Z`$ over $`S_B`$ with $`\det Q\ne0`$ and $`UZ=E^h\iota(Q)`$, satisfying its properties (a) and (b). We have $`\det U\cdot\det U'=\iota(E\tau)^{h|d|}\ne0`$ (where $`|d|`$ is the cardinality of the index set $`d`$) by Claim 1 and (F4). So $`\det U\ne0`$, and $`Uw=0`$ implies $`\det U\,w=\mathrm{adj}(U)Uw=0`$, hence $`w=0`$. Similarly $`\iota(\det Q)\ne0`$ by Claim 1, so $`\iota(Q)w=0`$ implies $`w=0`$.

**Step 2 (Frobenius).** Applying $`\varphi`$ to $`UZ=E^h\iota(Q)`$ gives $`\iota(v)UF\varphi(Z)=\iota(\varphi(E))^h\iota(\varphi(Q))`$. Multiplying by $`\iota(v)^{-1}(\iota(E)u)^h`$ and using $`u\,\iota(\varphi(E))=1`$ yields

```math
U\,Y_\varphi=E^h\,\iota\bigl(v^{-1}\varphi(Q)\bigr),\qquad Y_\varphi=(\iota(E)u)^hF\varphi(Z).
```

The entries of $`\varphi(Z)`$ lie in $`S_B`$ by [Frobenius stability](grh_gap_frob_end_mem_bicommutant.md) of $`S_B`$. Together with $`\iota(E),u\in S_B`$ (F6, Claim 2) and the entries of $`F`$, this shows that every entry of $`Y_\varphi`$ lies in $`S_B`$. Property (a), applied column by column, gives a matrix $`B`$ over $`S`$ with $`QB=v^{-1}\varphi(Q)`$, that is, $`\varphi(Q)=v\,Q\,B`$.

**Step 3 (Galois).** Let $`g\in G_p`$ fix $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$. We have $`\theta(gE)=g\theta(E)=0`$, so $`gE\in\xi A_{\inf}=EA_{\inf}`$, say $`gE=Er_g`$. Applying $`g`$ to $`UZ=E^h\iota(Q)`$ gives $`(gU)(gZ)=E^h\iota(r_g^h\,gQ)`$. Multiplying by $`\iota(\rho_g)`$ yields

```math
U\,(g\cdot Z)=E^h\,\iota(P_g),\qquad P_g=r_g^h\,\rho_g\,(g\cdot Q).
```

Now let $`g\in G_S`$. Then $`g`$ fixes $`W(\mathbb F_{p^f})\subseteq S`$ and $`\theta(z)=\theta(gz)=g\theta(z)`$, so the above applies. Also $`g`$ acts on $`B^+`$ $`S`$-linearly with $`g(I)\subseteq I`$ (F4). So $`g(Z_{ij}x)=Z_{ij}\,g(x)`$ for $`Z_{ij}\in S_B`$, and with $`x=1`$, $`gZ=Z`$. Hence $`E^h\iota(Q)=E^h\iota(P_g)`$, and $`Q=P_g`$ by Claim 1 and (F4).

**Step 4 ($`p\nmid\det Q`$).** Suppose $`p\mid\det Q`$, and put $`M_0=\pi(Q)`$, so $`\det M_0=\pi(\det Q)=0`$.

(4a) By Claim 9 for $`V=\mathcal O^\flat`$ (F2), there are $`a\in(\mathcal O^\flat)^d`$ and $`\nu`$ with $`a_\nu=1`$ and $`M_0a=0`$, and with $`\gamma(a)=a`$ for each ring endomorphism $`\gamma`$ satisfying $`M_0\gamma(a)=0`$.

(4b) Every $`g\in G_S`$ fixes each $`a_i`$. Indeed, by Step 3, $`Q=r_g^h\rho_g\,gQ`$, so $`M_0=\pi(r_g^h\rho_g)\,g(M_0)`$. Hence $`M_0\,g(a)=\pi(r_g^h\rho_g)\,g(M_0a)=0`$, and (4a) applies to $`\gamma=g`$.

(4c) Let $`X=\{(\lambda_i(Q_{jl}))_{l\in d}:i\in J,\ j\in d\}\subseteq S^d`$. We check the hypothesis of Claim 8 for $`\rho=R`$. Let $`t\in S^d`$ with $`R(t\cdot x)=0`$ for $`x\in X`$. By $`S`$-linearity, $`t\cdot(\lambda_i(Q_{jl}))_l=\lambda_i(y_j)`$ with $`y=Qt`$. Fix $`j`$ and $`n`$, and let $`P=\{a'\in A_{\inf}:\pi(a')\in\pi(z)^n\mathcal O^\flat\}`$. This is an $`S`$-submodule containing $`\mathfrak m_S^nA_{\inf}`$, because $`\pi(p)=0`$. It also contains each $`\lambda_i(y_j)b_i`$, since $`\pi(\lambda_i(y_j))=0`$. By Claim 4, $`y_j\in P`$. Now $`\pi(z)`$ is a nonunit (F1, F6), so (F2) gives $`\pi(y_j)=0`$. Hence $`Qt=pw`$ with $`w\in A_{\inf}^d`$. The vector $`y'=Z\,q\,\iota(t)`$ has entries in $`S_B`$, and

```math
Uy'=E^h\iota(Q)\,q\,\iota(t)=E^h\,q\,\iota(pw)=E^h\iota(w).
```

By property (a), $`w=Qs`$ with $`s\in S^d`$. So $`Q(t-ps)=0`$, hence $`t=ps`$ ($`\det Q\ne0`$ in the domain $`A_{\inf}`$), and $`R(t_l)=0`$. Claim 8 now gives $`N\in M_d(S)`$ with $`R(\det N)\ne0`$ and rows $`N_k=(\lambda_{\sigma(k)}(Q_{\eta(k)l}))_l`$ for some maps $`\sigma\colon d\to J`$ and $`\eta\colon d\to d`$.

(4d) We show $`R(\det B)\ne0`$. Otherwise $`p\mid\det B`$. From $`\varphi(\det Q)=v^{|d|}\det Q\det B`$ we get by induction $`p^n\mid\det Q`$ for all $`n`$: if $`p^n\mid\det Q`$, then $`p^{n+1}\mid\varphi(\det Q)`$, and applying the automorphism $`\varphi^{-1}`$ (which fixes $`p`$) gives $`p^{n+1}\mid\det Q`$. So $`\det Q=0`$ (F1), a contradiction. Hence $`K:=R(\det B)\,R(\det N)\ne0`$ in the domain $`\mathcal O^\flat`$.

(4e) For every $`n`$ there is $`C_n\in M_d(S)`$ with $`K\,R(\det C_n)\mid K^{p^n}`$ and $`M_0R(C_n)a^{(p^n)}=0`$. For $`n=0`$ take $`C_0=1`$. Given $`C_n`$, put $`C_{n+1}=B\,\varphi(C_n)`$. By (F1), $`\pi(\varphi(Q))=M_0^{(p)}=\pi(v)M_0R(B)`$ and $`R(\varphi(C_n))=R(C_n)^{(p)}`$. Applying the $`p`$-th power map, a ring endomorphism of $`\mathcal O^\flat`$, to $`M_0R(C_n)a^{(p^n)}=0`$ gives $`\pi(v)M_0R(B)R(\varphi(C_n))a^{(p^{n+1})}=0`$. Since $`\pi(v)`$ is a unit, $`M_0R(C_{n+1})a^{(p^{n+1})}=0`$. Moreover

```math
K\,R(\det C_{n+1})=K\,R(\det B)\,R(\det C_n)^p ,
```

and $`KR(\det B)\mid K^2\mid K^p`$. From $`(KR(\det C_n))^p\mid K^{p^{n+1}}`$ we get $`KR(\det C_{n+1})\mid K^pR(\det C_n)^p\mid K^{p^{n+1}}`$.

(4f) Fix $`M\ge0`$. By (4b) and Claim 7 (with $`N=M`$), applied to each of the finitely many $`a_i`$, there are $`n`$ and $`s\in S^d`$ with $`\mathrm{co}_M(a_i)=\mathrm{co}_{M+n}(\pi(s_i))`$ for all $`i`$. Let $`C=C_n`$ and $`\kappa=\mathrm{co}_{M+n}`$, so $`\kappa(x^{p^n})=\mathrm{co}_M(x)`$ (F2). Then $`\kappa(R(s_l))=\kappa(a_l^{p^n})`$. Applying $`\kappa`$ to $`M_0R(C)a^{(p^n)}=0`$ gives $`\kappa(\pi((QCs)_j))=0`$ for all $`j`$. Fix $`k`$ and put $`r=(QCs)_{\eta(k)}`$. By (F3), $`\theta_{M+n}(r)\in p\mathcal O_C`$. So Claim 5 (with $`f=\lambda_{\sigma(k)}`$ and $`\alpha_0=p`$) gives $`\theta_{M+n}(\lambda_{\sigma(k)}(r))\in p\mathcal O_C`$, that is, $`\kappa(\pi(\lambda_{\sigma(k)}(r)))=0`$. By $`S`$-linearity, $`\lambda_{\sigma(k)}(r)=\sum_l\lambda_{\sigma(k)}(Q_{\eta(k)l})(Cs)_l=(NCs)_k`$. Let $`\mathsf X=\kappa(R(NC))`$ over $`\mathcal O_C/p`$ and $`\mathsf y=(\kappa(R(s_l)))_l`$. Then $`\mathsf X\mathsf y=0`$ and $`\mathsf y_\nu=\mathrm{co}_M(a_\nu)=1`$. So $`\det\mathsf X\cdot\mathsf y=\mathrm{adj}(\mathsf X)\mathsf X\mathsf y=0`$ gives $`\det\mathsf X=0`$, i.e. $`\kappa(R(\det N)R(\det C))=0`$, hence $`\kappa(KR(\det C))=0`$. Since $`KR(\det C)\mid K^{p^n}`$, we get $`\mathrm{co}_M(K)=\kappa(K^{p^n})=0`$. This holds for every $`M`$, so $`K=0`$, contradicting (4d). Therefore $`p\nmid\det Q`$.

**Step 5 (division by $`Q`$).** If $`X'`$ is a $`d\times d`$ matrix over $`A_{\inf}`$ and $`Y`$ one over $`B^+`$ with $`UY=E^h\iota(X')`$, then $`X'=QL'`$ for some $`L'`$ over $`A_{\inf}`$. Indeed, for column $`i`$ and row $`k`$ apply property (b) with $`x=X'_{\cdot i}`$, $`y=Y_{\cdot i}`$, $`\delta=\det Q`$ (so $`p\nmid\delta`$ by Step 4), $`l=\mathrm{adj}(Q)_{k\cdot}`$ and $`g=e_k`$; here $`l^{\mathsf T}Q=\delta e_k^{\mathsf T}`$. This gives $`\mathrm{adj}(Q)X'=\delta A'`$ with $`A'`$ over $`A_{\inf}`$. Then $`\delta QA'=Q\mathrm{adj}(Q)X'=\delta X'`$, and cancelling $`\delta\ne0`$ in the domain $`A_{\inf}`$ gives $`X'=QA'`$.

**Step 6 (the matrix $`L`$).** Since $`UU'=E^h\iota(\tau^h\cdot1)`$, Step 5 gives $`L`$ over $`A_{\inf}`$ with $`QL=\tau^h\cdot1`$.

**Step 7 (the matrix $`Z'`$).** By Claim 3 applied to the finitely many entries of $`U`$, with a common exponent $`n`$, we have $`p^nU=\iota(A)+\iota(\mu)^hW`$ with $`A`$ over $`A_{\inf}`$ and $`W`$ over $`B^+`$. Since $`\mu=\xi\tau=Ev_c\tau`$, we get $`\iota(\mu)^hW=\iota(v_c)^hUU'W`$, so

```math
\iota(A)=U\bigl(p^n\cdot1-\iota(v_c)^hU'W\bigr),\qquad\text{hence}\qquad U\,E^h\bigl(p^n\cdot1-\iota(v_c)^hU'W\bigr)=E^h\iota(A).
```

By Step 5, $`A=QL_1`$ with $`L_1`$ over $`A_{\inf}`$. Using $`\iota(\mu)^h=E^h\iota(v_c)^h\iota(\tau)^h`$ and $`\iota(\tau)^h\cdot1=\iota(Q)\iota(L)`$, we get

```math
U=p^{-n}\bigl(\iota(Q)\iota(L_1)+E^h\iota(v_c)^h\iota(Q)\iota(L)W\bigr)=\iota(Q)\,Z',\qquad Z'=p^{-n}\bigl(\iota(L_1)+E^h\iota(v_c)^h\iota(L)W\bigr).
```

Then $`\iota(Q)Z'Z=UZ=E^h\iota(Q)`$, so $`\iota(Q)(Z'Z-E^h\cdot1)=0`$. By Step 1 (applied to each column), $`Z'Z=E^h\cdot1`$.

**Step 8 (Galois matrices and conclusion).** Let $`g`$ fix $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$. By Step 3, $`U(g\cdot Z)=E^h\iota(P_g)`$. By Step 5, $`P_g=QG`$ with $`G`$ over $`A_{\inf}`$. Then

```math
U(g\cdot Z)=E^h\iota(Q)\iota(G)=UZ\,\iota(G),
```

and since $`U`$ is injective (Step 1), $`g\cdot Z=Z\,\iota(G)`$.

To sum up: $`QL=\tau^h\cdot1`$ (Step 6); the entries of $`Z`$ lie in $`S_B`$, and $`UZ=E^h\iota(Q)`$ (Step 1); $`Z'Z=E^h\cdot1`$ (Step 7); $`\varphi(Q)=v\,QB`$ with $`B`$ over $`S`$ (Step 2); and $`g\cdot Z=Z\,\iota(G)`$ (Step 8). $`\blacksquare`$

## Formalization

```lean
lemma IsPeriodMatrix.exists_frame {U h v} (hU : c.IsPeriodMatrix U h v) : ∃ (Q L Z Z' :
  Matrix d d _) (B : Matrix d d c.S), Q * L = tau ^ h • 1 ∧ (∀ i j, Z i j ∈ c.bicommutant) ∧ U * Z =
  c.E.1 ^ h • Q.map ainfToBPlus ∧ Z' * Z = c.E.1 ^ h • 1 ∧ Q.map frobEnd = v • (Q * B.map (↑)) ∧
  ∀ g, c.FixesThetaZ g → ∃ G, g • Z = Z * .map G ainfToBPlus :=
```
