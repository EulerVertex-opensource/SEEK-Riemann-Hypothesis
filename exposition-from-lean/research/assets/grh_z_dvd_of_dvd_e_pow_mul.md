---
type: lemma
title: "Divisibility by the chart coordinate is insensitive to powers of the chart element"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_extend_to_b_plus, lib_witt_vectors_char_p_components, lib_witt_vectors_finite_field, lib_teichmuller_multiplicative, lib_ker_theta_generated_by_xi]
uses_definitions: [grh_the_prime, grh_lift_chart, grh_chart_z, grh_chart_e, grh_chart_s, grh_series_equiv, grh_adic_basis, lib_ainf, lib_tilt_oc, lib_ainf_cyclotomic_elements, lib_amax_bmax, lib_fontaine_theta]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.z_dvd_of_dvd_E_pow_mul"
  module: "Lib.PadicHodge.WachKisin.ChartScalars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/ChartScalars.lean"
  lines: "232-241"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) and let $`c`$ be a [chart](../definitions/grh_lift_chart.md), with [chart coordinate](../definitions/grh_chart_z.md) $`z\in A_{\inf}`$ and [chart element](../definitions/grh_chart_e.md) $`E\in A_{\inf}`$. Put $`B^+=A_{\max}[1/p]`$ and write $`\iota\colon A_{\inf}\to B^+`$ for the structure map. Let $`k\in\mathbb N`$ and $`a\in A_{\inf}`$. If

```math
\iota(z)\ \big|\ \iota(E^k a)\qquad\text{in }B^+,
```

then $`z\mid a`$ in $`A_{\inf}`$.

## Proof

We show that the ideal $`I=\{x\in A_{\inf}:\iota(z)\mid\iota(x)\}`$ equals $`zA_{\inf}`$, then remove the powers of $`E`$ one at a time. To prove $`I\subseteq(p,z)A_{\inf}`$, we extend the coordinates of the chosen adic basis to $`B^+`$ and use that $`S`$ is local. Claim 3 uses a residue homomorphism to show that $`\iota(z)`$ is a nonunit of $`B^+`$.

**Notation.** The [chart](../definitions/grh_lift_chart.md) $`c`$ consists of a positive integer $`f`$, the ring $`\Lambda=W(\mathbb F)`$ with $`\mathbb F=\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$, a $`\Lambda`$-algebra homomorphism $`\alpha\colon\Lambda[[X]]\to A_{\inf}`$, a unit $`U\in\Lambda[[X]]^\times`$, an element $`\varpi^\flat\in\mathcal O^\flat`$ and an exponent $`e\in\mathbb N`$. Its axioms say that $`z=\alpha(X)`$ is not a unit of $`A_{\inf}`$, that $`\alpha(X)=[\varpi^\flat]`$, and that $`\alpha(X^eU+p)`$ is associated to $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$ (the [cyclotomic element](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md)). Here $`A_{\inf}=W(\mathcal O^\flat)`$ is the [Witt ring of the tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md), and $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$ is the [tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md), a perfect ring of characteristic $`p`$. Let $`S=\alpha(\Lambda[[X]])`$ be the [image subalgebra](../definitions/grh_chart_s.md). The [series isomorphism](../definitions/grh_series_equiv.md) identifies $`\Lambda[[X]]`$ with $`S`$, and $`z`$ is the [image](../definitions/grh_chart_z.md) of $`X`$. By [its definition](../definitions/grh_chart_e.md), the chart element is $`E=z^e\alpha(U)+p\in S`$. Put $`\mathfrak m_S=pS+zS`$. Let $`(b_i,\lambda_i)_{i\in J}`$ be the [chosen](../definitions/grh_adic_basis.md) $`\mathfrak m_S`$-adic basis of $`A_{\inf}`$ over $`S`$; each $`\lambda_i\colon A_{\inf}\to S`$ is $`S`$-linear. It satisfies density: for every $`y\in A_{\inf}`$ there is a finitely supported $`\phi\colon J\to S`$ with $`y-\sum_j\phi(j)b_j\in\mathfrak m_SA_{\inf}`$. It also satisfies duality: $`\lambda_i(\sum_j\phi(j)b_j)=\phi(i)`$. Let $`P=A_{\inf}[X]/(pX-\xi)`$, so that $`A_{\max}=\varprojlim_mP/p^mP`$ and $`B^+=A_{\max}[1/p]`$ (the [period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md)). Then $`\iota`$ is the composite $`A_{\inf}\to P\to A_{\max}\to B^+`$, and $`p`$ is a unit of $`B^+`$. $`S`$ acts on $`B^+`$ through $`\iota`$, so $`s\cdot y=\iota(s)y`$. Write $`C=\mathbb C_p`$, $`\mathcal O_C=\{|c|\le1\}`$, $`\mathfrak m_C=\{|c|<1\}`$ and $`k_C=\mathcal O_C/\mathfrak m_C`$. Here $`k_C`$ is a field of characteristic $`p`$: an element with $`|c|=1`$ has $`c^{-1}\in\mathcal O_C`$, and $`p\in\mathfrak m_C`$. Witt vectors are written componentwise. By [Teichmüller multiplicativity](../library/serre_local_fields/assets/lib_teichmuller_multiplicative.md), $`0=(0,0,\dots)`$, $`1=(1,0,0,\dots)`$, $`[x]=(x,0,0,\dots)`$, $`[xy]=[x][y]`$, and $`W(h)([x])=[h(x)]`$ for a ring homomorphism $`h`$.

**Claim 1 (Witt vectors of a perfect ring).** Let $`R`$ be a perfect ring of characteristic $`p`$. (a) For $`x,y\in W(R)`$ and $`m\ge0`$, we have $`x-y\in p^mW(R)`$ if and only if $`x_j=y_j`$ for all $`j< m`$. (b) $`W(R)`$ is $`p`$-torsion free. (c) $`\bigcap_mp^mW(R)=0`$. Moreover, if $`(w_m)_{m\ge1}`$ satisfies $`w_{m+1}-w_m\in p^mW(R)`$ for all $`m`$, then there is $`w`$ with $`w-w_m\in p^mW(R)`$ for all $`m`$. (d) If $`R\ne0`$, then $`p^j\cdot1\ne0`$ in $`W(R)`$ for every $`j`$.

*Proof.* We use the [componentwise structure of Witt vectors](../library/serre_local_fields/assets/lib_witt_vectors_char_p_components.md). By item 4 there, $`p^mW(R)=\{d:d_0=\dots=d_{m-1}=0\}`$ and $`px=VF(x)=(0,x_0^p,x_1^p,\dots)`$. (a) Suppose $`x=y+d`$ with $`d\in p^mW(R)`$. For $`j< m`$, item 1 gives $`x_j=S_j(y_0,\dots,y_j,d_0,\dots,d_j)=S_j(y_0,\dots,y_j,0,\dots,0)=(y+0)_j=y_j`$. Conversely, if $`x_j=y_j`$ for $`j< m`$, then $`(x-y)_j=D_j(x_0,\dots,x_j,y_0,\dots,y_j)=D_j(x_0,\dots,x_j,x_0,\dots,x_j)=(x-x)_j=0`$ for $`j< m`$, so $`x-y\in p^mW(R)`$. (b) If $`px=0`$, then $`x_j^p=0`$ for all $`j`$, so $`x_j=0`$ because Frobenius is injective on $`R`$. (c) An element of $`\bigcap_mp^mW(R)`$ has all components $`0`$. For the second assertion, (a) gives $`(w_{m+1})_j=(w_m)_j`$ for $`j< m`$, hence $`(w_{m'})_j=(w_m)_j`$ whenever $`j< m\le m'`$. Put $`w_j:=(w_{j+1})_j`$. For $`j< m`$ we have $`j+1\le m`$, so $`(w_m)_j=(w_{j+1})_j=w_j`$, and $`w-w_m\in p^mW(R)`$ by (a). (d) We have $`1=(1,0,\dots)\ne0`$ because $`1\ne0`$ in $`R`$. So $`p^j\cdot1\ne0`$ by (b). $`\square`$

**Claim 2 (the tilt).** (a) $`\mathcal O^\flat`$ is a domain. (b) The map $`\pi\colon\mathcal O^\flat\to k_C`$, $`(x_n)_n\mapsto(x_0\bmod\mathfrak m_C)`$, is a ring homomorphism. If $`\pi(x)\ne0`$, then $`x`$ is a unit of $`\mathcal O^\flat`$.

*Proof.* (a) By the definition of the tilt, $`x\mapsto x^\sharp`$ is multiplicative, and $`x\mapsto((x^{1/p^n})^\sharp)_n`$ is a bijection onto the $`p`$-power compatible sequences in $`\mathcal O_C`$, sending $`0`$ to the zero sequence. If $`x^\sharp=0`$, then $`((x^{1/p^n})^\sharp)^{p^n}=x^\sharp=0`$, so $`(x^{1/p^n})^\sharp=0`$ in the field $`C`$ for every $`n`$, and therefore $`x=0`$. If $`xy=0`$, then $`x^\sharp y^\sharp=0`$, so $`x=0`$ or $`y=0`$. (b) $`\pi`$ is the projection to the $`0`$-th coordinate, a ring homomorphism because the operations are coordinatewise, followed by $`\mathcal O_C/p\to\mathcal O_C/\mathfrak m_C`$. Let $`\pi(x)\ne0`$ and choose lifts $`\hat x_n\in\mathcal O_C`$ of $`x_n`$. Then $`|\hat x_0|=1`$. Since $`x_n^{p^n}=x_0`$, we have $`\hat x_n^{p^n}-\hat x_0\in p\mathcal O_C`$, so $`|\hat x_n^{p^n}|=1`$ by the ultrametric inequality ($`|p|<1`$), and hence $`|\hat x_n|=1`$. Thus $`x_n`$ is a unit of $`\mathcal O_C/p`$; let $`y_n=x_n^{-1}`$. Then $`y_{n+1}^p=(x_{n+1}^p)^{-1}=x_n^{-1}=y_n`$, so $`y=(y_n)\in\mathcal O^\flat`$ and $`xy=1`$. $`\square`$

**Claim 3 ($`\iota(z)`$ is not a unit of $`B^+`$).** *Proof.* Let $`R=\pi(\mathcal O^\flat)\subseteq k_C`$. It is a subring of a field, hence a domain, of characteristic $`p`$, and $`R\ne0`$. Frobenius is injective on $`R`$ because $`R`$ is a domain of characteristic $`p`$. It is surjective because $`\pi(x)=\pi(x^{1/p})^p`$, using that $`\mathcal O^\flat`$ is perfect. So $`R`$ is perfect. Let $`g=W(\pi)\colon A_{\inf}\to W(R)`$ ([functoriality](../library/serre_local_fields/assets/lib_witt_vectors_char_p_components.md), item 2).

*$`g(z)=0`$.* We have $`g(z)=g([\varpi^\flat])=[\pi(\varpi^\flat)]`$. If $`\pi(\varpi^\flat)\ne0`$, Claim 2(b) gives $`w`$ with $`\varpi^\flat w=1`$. Then $`z[w]=[\varpi^\flat w]=[1]=1`$, so $`z`$ would be a unit of $`A_{\inf}`$, contrary to the chart axiom. Hence $`g(z)=[0]=0`$.

*$`g(\xi)=p`$.* Put $`t=\pi(\varepsilon^{1/p})`$. Then $`t^p=\pi(\varepsilon)`$, which is the reduction of the $`0`$-th coordinate $`\zeta_1=1`$ of $`\varepsilon`$, so $`t^p=1`$. Hence $`(t-1)^p=t^p-1=0`$ in the domain $`R`$, and $`t=1`$. Therefore $`g(\xi)=\sum_{i=0}^{p-1}[t]^i=\sum_{i=0}^{p-1}1=p\cdot1`$.

*Extension to $`B^+`$.* The homomorphism $`A_{\inf}[X]\to W(R)`$ that applies $`g`$ to coefficients and sends $`X\mapsto1`$ kills $`pX-\xi`$, since $`p-g(\xi)=0`$. So it induces $`\bar h\colon P\to W(R)`$ with $`\bar h(p^mP)\subseteq p^mW(R)`$. Hence it induces compatible homomorphisms $`h_m\colon P/p^mP\to W(R)/p^mW(R)`$. For $`y=(y_m)_m\in A_{\max}`$, choose $`w_m\in W(R)`$ lifting $`h_m(y_m)`$. Compatibility gives $`w_{m+1}-w_m\in p^mW(R)`$. By Claim 1(c) there is a $`w`$ with $`w-w_m\in p^mW(R)`$ for all $`m`$; it is unique by separatedness and does not depend on the lifts. Put $`G_0(y)=w`$. Sums and products of such $`w`$'s satisfy the congruences for $`y+y'`$ and $`yy'`$, so uniqueness makes $`G_0\colon A_{\max}\to W(R)`$ a ring homomorphism. For $`a\in A_{\inf}`$ we may take $`w_m=g(a)`$ for all $`m`$, so $`G_0`$ maps the image of $`a`$ to $`g(a)`$; in particular $`G_0(p)=p`$. Let $`L=W(R)[1/p]`$. Since $`G_0(p)`$ is invertible in $`L`$, the universal property of localization gives a ring homomorphism $`G\colon B^+\to L`$ with $`G(\iota(a))=g(a)/1`$ for $`a\in A_{\inf}`$. Moreover $`L\ne0`$: $`1/1=0`$ in $`L`$ would mean $`p^j\cdot1=0`$ in $`W(R)`$ for some $`j`$, which is excluded by Claim 1(d).

If $`\iota(z)y=1`$ for some $`y\in B^+`$, then $`1=G(\iota(z))G(y)=(g(z)/1)G(y)=0`$ in $`L`$, a contradiction. $`\square`$

**Claim 4 ($`S`$ is local with maximal ideal $`\mathfrak m_S`$).** Every $`s\in S\setminus\mathfrak m_S`$ is a unit of $`S`$.

*Proof.* The Frobenius $`x\mapsto x^p`$ is a ring endomorphism of $`\mathcal O^\flat`$, and $`\mathbb F`$ is the fixed subring of its $`f`$-th power. Let $`x\in\mathbb F`$ be nonzero. Then $`x(x^{p^f-1}-1)=0`$, so $`x^{p^f-1}=1`$ by Claim 2(a), and $`x^{p^f-2}\in\mathbb F`$ is an inverse of $`x`$. Thus $`\mathbb F`$ is a field of characteristic $`p`$. It is perfect: $`x=(x^{p^{f-1}})^p`$ with $`x^{p^{f-1}}\in\mathbb F`$ (recall $`f\ge1`$). By [the structure of Witt vectors of a perfect field](../library/serre_local_fields/assets/lib_witt_vectors_finite_field.md), $`\Lambda=W(\mathbb F)`$ is a discrete valuation ring with maximal ideal $`p\Lambda`$. Hence every $`a\in\Lambda\setminus p\Lambda`$ is a unit.

A power series $`F=\sum a_nX^n\in\Lambda[[X]]`$ with $`a_0`$ a unit is invertible. Its inverse is $`\sum b_nX^n`$, with $`b_0=a_0^{-1}`$ and $`b_n=-a_0^{-1}\sum_{i=1}^na_ib_{n-i}`$: the coefficient of $`X^n`$ in the product is $`\sum_{i=0}^na_ib_{n-i}`$, which is $`1`$ for $`n=0`$ and $`0`$ for $`n\ge1`$.

Let $`s\in S`$ and choose $`F`$ with $`\alpha(F)=s`$. Write $`F=a_0+XH`$. If $`a_0=pa'\in p\Lambda`$, then $`s=p\,\alpha(a')+z\,\alpha(H)\in\mathfrak m_S`$, because $`\alpha`$ is a $`\Lambda`$-algebra homomorphism. Otherwise $`a_0`$ is a unit, so $`F`$ is invertible, and $`s=\alpha(F)`$ is a unit of $`S`$. $`\square`$

**Claim 5 ($`e\ge1`$).** *Proof.* Suppose $`e=0`$. Then $`E=\alpha(U)+p`$, and $`Ev=\xi`$ for some unit $`v\in A_{\inf}^\times`$. Let $`\theta\colon A_{\inf}\to\mathcal O_C`$ be [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md), a ring homomorphism. By [the description of its kernel](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md), $`\theta(\xi)=0`$. Since $`\theta(v)`$ is a unit, $`\theta(E)=0`$, that is, $`\theta(\alpha(U))=-p`$. But $`\alpha(U)`$ is a unit of $`A_{\inf}`$, so $`\theta(\alpha(U))`$ is a unit of $`\mathcal O_C`$, while $`-p`$ is not, since $`|p^{-1}|>1`$. $`\square`$

**Claim 6 (coordinate criterion).** If $`x\in A_{\inf}`$ and $`\lambda_i(x)\in\mathfrak m_S`$ for every $`i\in J`$, then $`x\in\mathfrak m_SA_{\inf}=pA_{\inf}+zA_{\inf}`$.

*Proof.* The submodule $`\mathfrak m_SA_{\inf}`$ is spanned by the products $`sa`$ with $`s=ps_1+zs_2\in\mathfrak m_S`$ and $`a\in A_{\inf}`$. Since $`sa=p(s_1a)+z(s_2a)`$, it equals $`pA_{\inf}+zA_{\inf}`$. It is mapped into $`\mathfrak m_S`$ by every $`\lambda_i`$, because $`\lambda_i(\sum s_ka_k)=\sum s_k\lambda_i(a_k)`$. By density, choose $`\phi`$ with $`x-\sum_j\phi(j)b_j\in\mathfrak m_SA_{\inf}`$. By duality, $`\lambda_i(x)-\phi(i)=\lambda_i(x-\sum_j\phi(j)b_j)\in\mathfrak m_S`$, so $`\phi(i)\in\mathfrak m_S`$ for every $`i`$. Hence $`\sum_j\phi(j)b_j\in\mathfrak m_SA_{\inf}`$, and $`x\in\mathfrak m_SA_{\inf}`$. $`\square`$

**Claim 7.** Let $`I=\{x\in A_{\inf}:\iota(z)\mid\iota(x)\text{ in }B^+\}`$. Then $`I\subseteq pA_{\inf}+zA_{\inf}`$.

*Proof.* Let $`x\in I`$, say $`\iota(x)=\iota(z)y`$ with $`y\in B^+`$, and fix $`i\in J`$. The composite $`f_i`$ of $`\lambda_i`$ with the inclusion $`S\subseteq A_{\inf}`$ is an $`S`$-linear map $`A_{\inf}\to A_{\inf}`$. By [the existence of extensions](grh_gap_exists_extend_to_b_plus.md) to $`B^+`$, there is an $`S`$-linear $`G_i\colon B^+\to B^+`$ with $`G_i(\iota(a))=\iota(f_i(a))`$ for all $`a`$. Then

```math
\iota(\lambda_i(x))=G_i(\iota(x))=G_i(z\cdot y)=z\cdot G_i(y)=\iota(z)\,G_i(y).
```

Suppose $`\lambda_i(x)\notin\mathfrak m_S`$. By Claim 4, $`u=\lambda_i(x)`$ is a unit of $`S`$, hence of $`A_{\inf}`$, so $`\iota(u)`$ is a unit of $`B^+`$. Then $`\iota(z)\cdot G_i(y)\iota(u)^{-1}=1`$, which contradicts Claim 3. So $`\lambda_i(x)\in\mathfrak m_S`$ for every $`i`$, and Claim 6 gives $`x\in pA_{\inf}+zA_{\inf}`$. $`\square`$

**Claim 8 ($`I=zA_{\inf}`$).** *Proof.* $`I`$ is an ideal of $`A_{\inf}`$, being the preimage of the ideal $`\iota(z)B^+`$ under a ring homomorphism, and it contains $`zA_{\inf}`$. If $`px\in I`$, then $`\iota(z)\mid p\,\iota(x)`$, so $`\iota(z)\mid\iota(x)`$ because $`p`$ is a unit of $`B^+`$; thus $`x\in I`$. Now let $`x\in I`$ and put $`x_0=x`$. Given $`x_n\in I`$, Claim 7 gives $`x_n=zc_n+px_{n+1}`$ with $`c_n,x_{n+1}\in A_{\inf}`$. Then $`px_{n+1}=x_n-zc_n\in I`$, so $`x_{n+1}\in I`$. With $`C_n=\sum_{j< n}p^jc_j`$, induction gives $`x=zC_n+p^nx_n`$ for all $`n`$: the case $`n=0`$ is trivial, and $`zC_n+p^n(zc_n+px_{n+1})=zC_{n+1}+p^{n+1}x_{n+1}`$. Since $`C_{n+1}-C_n=p^nc_n`$, Claim 1(c) with $`R=\mathcal O^\flat`$ (perfect) gives $`C\in A_{\inf}`$ with $`C-C_n\in p^nA_{\inf}`$ for all $`n\ge1`$. Then $`x-zC=z(C_n-C)+p^nx_n\in p^nA_{\inf}`$ for every $`n`$, so $`x=zC`$ by Claim 1(c). $`\square`$

**Conclusion.** We show by induction on $`k`$ that for every $`a\in A_{\inf}`$, $`E^ka\in I`$ implies $`a\in I`$. For $`k=0`$ there is nothing to prove. Suppose the assertion holds for $`k`$ and let $`E^{k+1}a\in I`$. Then

```math
E^{k+1}a=z^e\alpha(U)\,E^ka+p\,E^ka .
```

The first summand lies in $`zA_{\inf}\subseteq I`$, since $`e\ge1`$ by Claim 5. Hence $`p\,E^ka\in I`$, so $`E^ka\in I`$ by Claim 8, and $`a\in I`$ by the induction hypothesis. The hypothesis of the statement says $`E^ka\in I`$, so $`a\in I=zA_{\inf}`$ by Claim 8, that is, $`z\mid a`$ in $`A_{\inf}`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/ChartScalars.lean#L232-L241)

```lean
/-- For a chart and a in A_inf: if z divides E^k a in B^+, then z divides a in A_inf. -/
lemma z_dvd_of_dvd_E_pow_mul {k a} (h : ainfToBPlus c.z ∣ ainfToBPlus (c.E ^ k * a)) : ↑c.z ∣ a :=
  dvd_of_mem_of_constantCoeff_dvd
  (I := (span {ainfToBPlus c.z}).comap ainfToBPlus) (by simp) (by simp) (fun _ h ↦
  mem_span_pair_iff.1 (by simpa [image_pair, -smul_def] using
  c.adicBasis.mem_of_coord le_rfl fun i ↦ Submodule.smul_mem_smul (((pow_one _).trans
  (c.seriesEquiv.isLocalRing.eq_maximalIdeal inferInstance)).ge fun u ↦ one_ne_zero
  (c.eq_zero_of_z_pow_dvd (by simp [isUnit_of_dvd_unit ((mem_span_singleton.1 h).imp' _ fun _ e ↦ by
  simpa using! congr(c.extendedCoord i $e)) (u.map (algebraMap ..))]))) ⟨⟩)) a (by induction k <;>
                             simp_all [pow_succ', E, add_mul, dvd_add_right, Dvd.dvd.mul_right])
```

Here `c : Lift.Chart` is a section variable.
