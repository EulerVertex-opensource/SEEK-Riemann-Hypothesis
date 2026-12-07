---
type: lemma
title: "An admissible representation has a basis of fixed periods"
status: draft
source:
  kind: note
depends_on: [grh_exists_witt_coeff_of_is_chart_of, grh_exists_kummer_chart, grh_b_plus_is_domain, lib_infinite_galois_theory, lib_bdr_plus_complete_dvr]
uses_definitions: [grh_the_prime, grh_over_gp, grh_is_admissible_2, grh_fixed_periods, lib_amax_bmax, grh_frob_gal, grh_kummer_chart, grh_is_chart_of, grh_lift_chart, grh_bd_r_plus_2, lib_ainf, lib_ainf_cyclotomic_elements, lib_fontaine_theta, lib_bdr_plus]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsAdmissible.exists_basis"
  module: "Lib.PadicHodge.Crystalline.RegularityFrobenius"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/RegularityFrobenius.lean"
  lines: "80-87"
---

## Statement

Let $`p`$ be [the fixed prime](../definitions/grh_the_prime.md) and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$ via $`j\colon\Gamma\to G_p`$. Let $`F`$ be a filter on $`\Gamma`$ such that every member of $`F`$ contains $`j^{-1}(U)`$ for some neighbourhood $`U`$ of $`1`$ in $`G_p`$. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, let $`T`$ be an $`R`$-module with a $`\mathbb Z_p`$-module structure compatible with $`\mathbb Z_p\to R`$, and let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$. Write $`B=B_{\mathrm{cris}}=B^+[1/\mu]`$ for [Colmez's ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$ and $`(B\otimes_{\mathbb Z_p}T)^F`$ for the [set of periods fixed along](../definitions/grh_fixed_periods.md) $`F`$. If $`\rho`$ is [admissible along](../definitions/grh_is_admissible_2.md) $`F`$, then there are a subset $`s\subseteq(B\otimes_{\mathbb Z_p}T)^F`$ and a basis $`(v_i)_{i\in s}`$ of the $`B`$-module $`B\otimes_{\mathbb Z_p}T`$ ($`B`$ acting on the left factor) such that $`v_i\in(B\otimes_{\mathbb Z_p}T)^F`$ for every $`i\in s`$.

## Proof

The idea is Fontaine's regularity argument. Take a maximal $`B`$-linearly independent set $`s`$ of fixed periods. If a fixed period $`y`$ were outside $`\mathrm{span}_Bs`$, a relation $`by=\sum w_xx`$ with $`b\ne0`$, moved by the Galois action, would show that each ratio $`w_x/b`$ is Galois-compatible, hence lies in $`B`$; cancelling $`b`$ then puts $`y`$ in the span after all.

**Step 0 (notation).** Write $`M=B\otimes_{\mathbb Z_p}T`$, a $`B`$-module through the left factor. The group $`G_p`$ acts on $`B`$ through the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md), $`g`$ acting as $`(\varphi^0,g)`$, by ring endomorphisms that fix the image of $`\mathbb Z_p`$. Since $`(\varphi^0,g^{-1})(\varphi^0,g)=(\varphi^0,1)`$ acts as the identity, every $`g\in G_p`$ acts by a ring automorphism. For $`g\in\Gamma`$ let $`A_g\colon M\to M`$ be the additive map of the [definition of fixed periods](../definitions/grh_fixed_periods.md), $`A_g(b'\otimes t)=(j(g)\cdot b')\otimes\rho(g)t`$. For $`c\in B`$ and $`x\in M`$ we have the identity (0.1):

```math
A_g(cx)=(j(g)\cdot c)\,A_g(x).
```

Both sides are additive in $`x`$. On a pure tensor $`x=b'\otimes t`$ both equal $`(j(g)\cdot c)(j(g)\cdot b')\otimes\rho(g)t`$, because $`j(g)`$ acts multiplicatively on $`B`$. Put $`P=(B\otimes_{\mathbb Z_p}T)^F=\{x\in M:\{g\in\Gamma:A_g(x)=x\}\in F\}`$. The hypothesis on $`F`$ reads:

(H$`_F`$) for every $`E\in F`$ there is a neighbourhood $`U_0`$ of $`1`$ in $`G_p`$ with $`j^{-1}(U_0)\subseteq E`$.

We write $`\iota\colon A_{\inf}\to B^+`$ for the structure map, and also use $`\iota`$ for its composite with $`B^+\to B`$.

**Claim 1.** (a) The image of $`p`$ in $`B`$ is a unit, so $`B`$ is a $`\mathbb Q_p`$-algebra extending its $`\mathbb Z_p`$-algebra structure. (b) $`\iota(\mu)\ne0`$ in $`B^+`$, where $`\mu=[\varepsilon]-1`$. (c) $`B`$ is an integral domain.

*Proof.* (a) By [definition](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B^+=A_{\max}[1/p]`$ is the localization at the powers of $`p`$, so $`p`$ is a unit of $`B^+`$. Hence it is also a unit of $`B=B^+[1/\mu]`$. A $`\mathbb Z_p`$-algebra in which $`p`$ is invertible is uniquely a $`\mathbb Q_p=\mathbb Z_p[1/p]`$-algebra.

(b) Let $`\kappa\colon B^+\to B_{\mathrm{dR}}^+`$ be the completion map of the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md), a ring homomorphism. By the identification recorded in that definition, $`\kappa\circ\iota`$ is the canonical map $`A_{\inf}\to A_{\inf}[1/p]\to B_{\mathrm{dR}}^+`$ into the [standard ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md). Its composite with $`\theta\colon B_{\mathrm{dR}}^+\to C`$ is [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta`$. By the [definition of the cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`\mu=\xi\tau`$ in $`A_{\inf}`$ with $`\tau=[\varepsilon^{1/p}]-1`$. By [the structure theorem](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md) for $`B_{\mathrm{dR}}^+`$, $`B_{\mathrm{dR}}^+`$ is a discrete valuation ring with residue map $`\theta`$. Its maximal ideal $`\mathfrak m=\ker\theta`$ is generated by $`\kappa\iota(\xi)`$. A discrete valuation ring is not a field, so $`\mathfrak m\ne0`$ and hence $`\kappa\iota(\xi)\ne0`$. Since $`\varepsilon`$ corresponds to the system $`(1,\zeta_p,\zeta_{p^2},\dots)`$, we have $`(\varepsilon^{1/p})^\sharp=\zeta_p`$. So $`\theta(\kappa\iota(\tau))=\zeta_p-1\ne0`$. Thus $`\kappa\iota(\tau)\notin\mathfrak m`$, and it is a unit of the local ring $`B_{\mathrm{dR}}^+`$. Therefore $`\kappa\iota(\mu)=\kappa\iota(\xi)\,\kappa\iota(\tau)\ne0`$, and so $`\iota(\mu)\ne0`$.

(c) The ring $`B^+`$ is a domain by [the domain lemma](grh_b_plus_is_domain.md). Every element of $`B=B^+[1/\mu]`$ has the form $`x/\mu^k`$ with $`x\in B^+`$, and $`x/\mu^k=0`$ if and only if $`\mu^mx=0`$ for some $`m`$. By (b) and the domain property, this happens if and only if $`x=0`$. In particular $`1\ne0`$ in $`B`$. If $`(x/\mu^k)(y/\mu^l)=0`$, then $`xy=0`$ in $`B^+`$, so $`x=0`$ or $`y=0`$. $`\square`$

**Claim 2.** $`M`$ is torsion-free over $`B`$: if $`c\in B\setminus\{0\}`$, $`x\in M`$ and $`cx=0`$, then $`x=0`$.

*Proof.* Put $`V=\mathbb Q_p\otimes_{\mathbb Z_p}T`$, a $`\mathbb Q_p`$-vector space. The map $`(b',t)\mapsto b'\otimes(1\otimes t)`$ is $`\mathbb Z_p`$-bilinear, so it induces an additive $`\Phi\colon M\to B\otimes_{\mathbb Q_p}V`$, and $`\Phi`$ is $`B`$-linear (check on pure tensors).

Conversely, fix $`b'\in B`$. The map $`(\lambda,t)\mapsto(\lambda b')\otimes t`$ is $`\mathbb Z_p`$-bilinear on $`\mathbb Q_p\times T`$, so it induces a $`\mathbb Z_p`$-linear $`\psi_{b'}\colon V\to M`$. By Claim 1(a), $`M`$ is a $`\mathbb Q_p`$-vector space through $`B`$. A $`\mathbb Z_p`$-linear map between $`\mathbb Q_p`$-vector spaces is $`\mathbb Q_p`$-linear: from $`p^n\psi(p^{-n}v)=\psi(v)`$ and the invertibility of $`p^n`$ on the target we get $`\psi(p^{-n}v)=p^{-n}\psi(v)`$. Also $`\psi_{b'+b''}=\psi_{b'}+\psi_{b''}`$, as one checks on generators. Hence $`(b',v)\mapsto\psi_{b'}(v)`$ is $`\mathbb Q_p`$-bilinear and induces $`\Psi\colon B\otimes_{\mathbb Q_p}V\to M`$.

On generators, $`\Psi\Phi(b'\otimes t)=\psi_{b'}(1\otimes t)=b'\otimes t`$. Likewise $`\Phi\Psi(b'\otimes(\lambda\otimes t))=(\lambda b')\otimes(1\otimes t)=b'\otimes(\lambda\otimes t)`$, since $`\lambda\in\mathbb Q_p`$ moves across $`\otimes_{\mathbb Q_p}`$. So $`\Phi`$ is an isomorphism of $`B`$-modules.

The vector space $`V`$ has a basis $`(e_k)_{k\in K}`$. Since tensor products commute with direct sums, $`B\otimes_{\mathbb Q_p}V\cong\bigoplus_{k\in K}B`$ as $`B`$-modules. In $`\bigoplus_kB`$, $`c\,(x_k)_k=0`$ means $`cx_k=0`$ for every $`k`$, so every $`x_k=0`$ by Claim 1(c). Transporting through $`\Phi`$ proves the claim. $`\square`$

**Claim 3 (Witt ratio).** Let $`a,b\in B`$ with $`b\ne0`$. Suppose $`N`$ is a neighbourhood of $`1`$ in $`G_p`$ such that $`b\,(h\cdot a)=(h\cdot b)\,a`$ for every $`h\in N`$. Then $`a=bc`$ for some $`c\in B`$.

*Proof.* By [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), applied to $`\overline{\mathbb Q}_p/\mathbb Q_p`$, the cosets $`\sigma\mathrm{Gal}(\overline{\mathbb Q}_p/M')`$ with $`M'`$ finite over $`\mathbb Q_p`$ form a basis of the topology of $`G_p`$. So $`N`$ contains such a coset $`O`$ with $`1\in O`$. Then $`\sigma^{-1}\in\mathrm{Gal}(\overline{\mathbb Q}_p/M')`$, so $`O=U:=\mathrm{Gal}(\overline{\mathbb Q}_p/M')`$, which is an open subgroup of $`G_p`$ contained in $`N`$.

The inclusion $`\mathrm{incl}\colon U\to G_p`$ is a homomorphism with open image $`U`$, so $`(U,\mathrm{incl})`$ is a [group](../definitions/grh_over_gp.md) over $`G_p`$. By [the existence of a Kummer chart](grh_exists_kummer_chart.md) there is a [Kummer chart](../definitions/grh_kummer_chart.md) for $`(U,\mathrm{incl})`$, with underlying [chart](../definitions/grh_lift_chart.md) $`c_0`$, positive integer $`f`$, coefficient map $`\iota_f\colon W(\mathbb F_{p^f})\to A_{\inf}`$, coordinate $`z`$, and subgroup $`U'\le U`$. By the definition of a Kummer chart, $`c_0`$ is a chart for $`\mathrm{incl}|_{U'}`$. That is, every $`h\in G_p`$ that fixes $`\iota_f(W(\mathbb F_{p^f}))`$ pointwise and fixes $`\theta(z)`$ lies in $`U'`$. Since $`U'\subseteq U=\mathrm{incl}(U)`$, $`c_0`$ is also a [chart](../definitions/grh_is_chart_of.md) for $`\mathrm{incl}`$.

Now apply [the Witt-coefficient lemma](grh_exists_witt_coeff_of_is_chart_of.md) to the group $`U`$ over $`G_p`$, the chart $`c_0`$, and the elements $`b'=b\ne0`$ and $`a`$ (playing the role of its $`b`$). Its hypothesis $`b\,(\mathrm{incl}(g)\cdot a)=(\mathrm{incl}(g)\cdot b)\,a`$ for every $`g\in U`$ holds because $`U\subseteq N`$. It gives $`m\in\mathbb N`$ and $`w\in W(\mathbb F_{p^f})`$ with $`p^ma=\iota_f(w)\,b`$ in $`B`$. By Claim 1(a), $`a=b\,c`$ with $`c=p^{-m}\iota_f(w)\in B`$. $`\square`$

**Claim 4 (regularity along $`F`$).** Let $`a,b\in B`$ with $`b\ne0`$, and $`E\in F`$ such that $`b\,(j(g)\cdot a)=(j(g)\cdot b)\,a`$ for every $`g\in E`$. Then $`a=bc`$ for some $`c\in B`$.

*Proof.* By (H$`_F`$) there is a neighbourhood $`U_0`$ of $`1`$ in $`G_p`$ with $`j^{-1}(U_0)\subseteq E`$. The image $`j(\Gamma)`$ is open and contains $`1`$, so $`N=U_0\cap j(\Gamma)`$ is a neighbourhood of $`1`$. Each $`h\in N`$ is $`h=j(g)`$ for some $`g\in\Gamma`$, and $`g\in j^{-1}(U_0)\subseteq E`$ because $`j(g)=h\in U_0`$. Hence $`b\,(h\cdot a)=(h\cdot b)\,a`$ for all $`h\in N`$, and Claim 3 applies. $`\square`$

**Claim 5 (a maximal independent set).** Call $`s\subseteq P`$ independent if the family $`(x)_{x\in s}`$ is $`B`$-linearly independent in $`M`$: every finitely supported $`(c_x)_{x\in s}`$ with $`\sum_xc_xx=0`$ is zero. There is an independent $`s\subseteq P`$, maximal for inclusion among independent subsets of $`P`$. For every $`y\in P\setminus s`$ there is $`b\in B\setminus\{0\}`$ with $`by\in\mathrm{span}_Bs`$.

*Proof.* The empty set is independent. Let $`\mathcal C`$ be a nonempty chain of independent subsets. A relation $`\sum c_xx=0`$ on $`\bigcup\mathcal C`$ has finite support. Each of its finitely many indices lies in some member of $`\mathcal C`$, and the largest of these members contains the whole support. So all $`c_x=0`$, and $`\bigcup\mathcal C`$ is independent. By Zorn's lemma a maximal independent $`s`$ exists.

Let $`y\in P\setminus s`$. Then $`s\cup\{y\}\supsetneq s`$ is not independent, so there is a finitely supported $`(c_x)_{x\in s\cup\{y\}}`$, not all zero, with $`c_yy+\sum_{x\in s}c_xx=0`$. If $`c_y=0`$, this is a nonzero relation on $`s`$, which is impossible. So $`b:=c_y\ne0`$ and $`by=\sum_{x\in s}(-c_x)x\in\mathrm{span}_Bs`$. $`\square`$

**Claim 6.** $`P\subseteq\mathrm{span}_Bs`$.

*Proof.* Let $`y\in P`$. If $`y\in s`$, there is nothing to prove. Otherwise, by Claim 5 there are $`b\ne0`$, a finite $`S_0\subseteq s`$ and $`w_x\in B`$ $`(x\in S_0)`$ with

```math
by=\sum_{x\in S_0}w_xx .
```

The sets $`\{g:A_g(y)=y\}`$ and $`\{g:A_g(x)=x\}`$ for $`x\in S_0`$ lie in $`F`$, because $`y`$ and the $`x`$ are in $`P`$. Let $`E`$ be their intersection; it lies in $`F`$, since $`F`$ is closed under finite intersections. Fix $`g\in E`$. By (0.1), $`A_g(by)=(j(g)\cdot b)A_g(y)=(j(g)\cdot b)\,y`$. Also by (0.1) and additivity, $`A_g(\sum w_xx)=\sum(j(g)\cdot w_x)\,x`$. Hence $`\sum_x(j(g)\cdot w_x)\,x=(j(g)\cdot b)\,y`$. Multiplying by $`b`$ and substituting $`by=\sum w_xx`$ gives

```math
\sum_{x\in S_0}\bigl(b\,(j(g)\cdot w_x)-(j(g)\cdot b)\,w_x\bigr)\,x=0 .
```

Since $`s`$ is independent, $`b\,(j(g)\cdot w_x)=(j(g)\cdot b)\,w_x`$ for every $`x\in S_0`$ and every $`g\in E`$. By Claim 4 there are $`c_x\in B`$ with $`w_x=bc_x`$. Then $`b\,\bigl(y-\sum_xc_xx\bigr)=by-\sum_xw_xx=0`$. By Claim 2, $`y=\sum_{x\in S_0}c_xx\in\mathrm{span}_Bs`$. $`\square`$

**Conclusion.** By Claim 6, the submodule $`\mathrm{span}_Bs`$ contains $`P`$. Hence it contains $`\mathrm{span}_BP`$, which is all of $`M`$ because $`\rho`$ is [admissible along](../definitions/grh_is_admissible_2.md) $`F`$. Thus the family $`(x)_{x\in s}`$ is $`B`$-linearly independent (Claim 5) and spans $`M`$. It is therefore a basis $`(v_i)_{i\in s}`$ of the $`B`$-module $`B\otimes_{\mathbb Z_p}T`$ with $`v_i=i`$, and $`s\subseteq P`$. Every $`v_i`$ lies in $`(B\otimes_{\mathbb Z_p}T)^F`$. $`\blacksquare`$

## Formalization

```lean
lemma IsAdmissible.exists_basis (h : IsAdmissible ρ F) : ∃ s : Set (fixedPeriods ρ Bcris F), ∃ v :
  Basis s Bcris _, ∀ i, v i ∈ fixedPeriods ρ Bcris F :=
```
