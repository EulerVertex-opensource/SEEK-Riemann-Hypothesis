---
type: lemma
title: "Index bound for a single mark operator on integral columns"
status: draft
source:
  kind: note
depends_on: [grh_has_type_mark_operator, grh_induced_place_eq_or_star_iff, grh_gap_m_dvd_order_of, grh_induced_place_neg_pow_mul_of_odd, grh_place_of_int_pow, grh_chi_k_eq_one_of_dvd, grh_p_mem_induced_place, grh_phi_mul, grh_frob_ext, grh_q_eq_pow, lib_dedekind_localization_at_prime, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_log_upper_of_le, grh_has_log_bound_jet_exponent_bound, grh_nat_le_of_has_log_bound, grh_le_of_has_log_bound, grh_lt_of_has_log_bound]
uses_definitions: [grh_parameters_2, grh_data_2, grh_is_marked, grh_integral_columns, grh_column, grh_hecke_split, grh_ceil_log_m, grh_index_dvd, grh_data_a, grh_tops, grh_data_x_2, grh_data_b, grh_is_served, grh_is_small_nonsplit, grh_data_o0, grh_data_place_of_int, grh_place_mul_equiv, grh_data_phi, grh_place_embedding, grh_gal_of_place_int, grh_frob_elem, grh_twisting_data_p, grh_data_k, grh_data_n1, grh_parameters_c, grh_data_x1, grh_formalization_conventions, grh_data_e, grh_f_natural]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsMarked.hasType_markOperator"
  module: "New.Columns.MarkedPrimeType"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/MarkedPrimeType.lean"
  lines: "15-67"
---

## Statement

Let $`P`$ be admissible parameters ([Definition A.363](../definitions/grh_parameters_2.md)) and $`D`$ admissible data ([Definition A.373](../definitions/grh_data_2.md)) for $`P`$, with $`m`$ theta lifts, CM field $`E`$, scale $`x`$ ([Definition A.347](../definitions/grh_data_x_2.md)) and scale $`b`$ ([Definition A.350](../definitions/grh_data_b.md)), and write $`L=\log b`$ for the stored logarithm of $`b`$. Let $`p`$ be a prime number and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$, with valuation ring $`\mathcal O_{\iota_p}`$. Let $`\Lambda`$ be a finite set of finite places of $`E`$ that is marked (Definition 3.37 of the paper) for $`D`$ at $`p`$, and let $`\mathfrak l\in\Lambda`$. Let $`A_{\mathfrak l}=a\cdot\#\{\tau\in\mathrm{Tops}:\mathfrak P_\tau=\mathfrak l\}`$ be the mark exponent of $`\mathfrak l`$, where $`a`$ is the natural number $`a`$ ([Definition A.356](../definitions/grh_data_a.md)) of $`D`$, $`\mathrm{Tops}`$ is the set of tops ([Definition A.359](../definitions/grh_tops.md)) and $`\mathfrak P_\tau`$ is the prime of $`E`$ above $`p`$ induced by $`\iota_p\circ\Phi_\tau`$. Let $`T_{\mathfrak l}=p^{A_{\mathfrak l}}\,T_{\mathfrak l,r_p}`$ be the mark operator of $`\mathfrak l`$, the $`\mathcal O_{\iota_p}`$-linear endomorphism of the column space $`\mathcal C_D`$ ([Definition A.389](../definitions/grh_column.md)) given by $`p^{A_{\mathfrak l}}`$ times the Hecke operator at the split place $`\mathfrak l`$ ([Definition A.285](../definitions/grh_hecke_split.md)) of index $`r_p`$, the ceiling logarithm of $`m`$ to base $`p`$ (Definition 3.36 of the paper), restricted to $`\mathcal C_D`$. Write $`M=\mathcal C_{\mathrm{int},\iota}`$ for the module of integral columns ([Definition A.493](../definitions/grh_integral_columns.md)). Then for every $`s\in\mathbb N`$ one has $`T_{\mathfrak l}(M)\subseteq M`$, and there is $`l\in\mathbb N`$ with

```math
l\le\Bigl(128\,A_{\mathfrak l}\,\frac{L}{mp}+\frac{s}{x^{14}}+x^{40}\Bigr)\dim_{\mathbb C}\mathcal C_D
```

such that the index ([Definition A.296](../definitions/grh_index_dvd.md)) of $`T_{\mathfrak l}(M)+p^sM`$ in $`M`$ divides $`p^l`$ over $`\mathcal O_{\iota_p}`$:

```math
[M:T_{\mathfrak l}(M)+p^sM]\mid p^l.
```

## Proof

Construct a twisting datum on the tops lying above $`\mathfrak l`$ or $`\overline{\mathfrak l}`$ to apply the result [Index bound for a mark operator given twisting data on the tops above a marked prime](grh_has_type_mark_operator.md), whose conclusion is the stated bound.

**Notation.** Write $`X=\log x`$, $`B=\log b=L`$ and $`X_1=\log x_1`$ for the stored logarithms of $`D`$. Write $`s_D`$ for the exponent of $`D`$, to keep it apart from the $`s\in\mathbb N`$ of the statement, and $`N_1=N_1(s_D)=N_0\,3^{\ell_3(s_D)+5}2^{s_D}`$ for its cyclotomic order. Let $`d`$ be the prime of $`P`$, $`K=\mathbb Q(i\sqrt d)`$, and $`\mathcal O_E`$ the ring of integers of $`E=K(\zeta)`$, where $`\zeta`$ is the chosen primitive $`N_1`$-th root of unity. Let $`\Phi`$ be the group of infinite places of $`E`$, with the cyclotomic isomorphism $`\mathrm{cyc}\colon\Phi\to(\mathbb Z/N_1\mathbb Z)^\times`$. Let $`\rho\colon\Phi\to(\mathbb Z/N_0\mathbb Z)^\times`$ be $`\mathrm{cyc}`$ followed by reduction modulo $`N_0`$. It is a group homomorphism, and by definition $`\mathrm{Tops}=\{\sigma:\rho(\sigma)=1\}`$ ([Definition A.359](../definitions/grh_tops.md)). For $`\nu\in\mathbb Z`$, $`\sigma_\nu\in\Phi`$ is the place attached to $`\nu`$. For $`v\in\Phi`$, $`\gamma_v\in\mathrm{Gal}(E/K)`$ is the automorphism attached to $`v`$.

The field $`E=E_D`$ is the parameter field at $`s_D`$ ([Definition A.351](../definitions/grh_data_e.md)). Let $`\lambda\colon E\hookrightarrow\mathbb C`$ be the fixed $`K`$-embedding used to label its infinite places (Definition 2.10 of the paper). The labeling sends $`\gamma\in\mathrm{Gal}(E/K)`$ to the place of $`\lambda\circ\gamma`$. In the fixed CM type of $`E_D`$ specified in [Definition A.448](../definitions/grh_f_natural.md), the chosen representative of each infinite place extends $`K\subset\mathbb C`$. These are the embeddings used in [Compatibility of infinite-place embeddings with Galois composition](grh_phi_mul.md). Indeed, the two representatives of a place are complex conjugates and their restrictions to the imaginary quadratic field $`K`$ are distinct. Hence the representative extending the inclusion is unique and is $`\Phi_v=\lambda\circ\gamma_v`$ for every $`v`$. The induced place $`w_{\iota_p}(v)`$ used in the marking (Definition 3.37 of the paper) is defined by composing $`\iota_p`$ with this same $`\Phi_v`$. The mark exponent $`A_{\mathfrak l}`$ uses the same induced-place map (Definition 3.44 of the paper). It is $`a`$ times the number of tops $`v`$ with $`w_{\iota_p}(v)=\mathfrak l`$. Since $`v\mapsto\gamma_v`$ is a group isomorphism, for all $`v,u\in\Phi`$,

```math
\Phi_{vu}=\lambda\circ\gamma_{vu}=\lambda\circ\gamma_v\circ\gamma_u=\Phi_v\circ\gamma_u.
```

Define $`\mathfrak P_v`$ to be the finite place with prime ideal $`\{a\in\mathcal O_E:\lVert\iota_p(\Phi_v(a))\rVert<1\}`$, the inverse image of the maximal ideal of the valuation ring of $`\mathbb C_p`$ under $`\iota_p\circ\Phi_v`$ on $`\mathcal O_E`$. Thus $`\mathfrak P_v=w_{\iota_p}(v)`$. The composite sends $`\mathcal O_E`$ into that ring by integrality, and the inverse image contains $`p`$ since $`\lVert p\rVert<1`$. Write $`u\mapsto\bar u`$ for complex conjugation of the CM field $`E`$. It is a ring automorphism of $`E`$ with $`\bar{\bar u}=u`$, and it maps $`\mathcal O_E`$ onto itself, since it carries roots of monic integer polynomials to roots of the same polynomials. For a finite place $`w`$, $`\overline w=\{a\in\mathcal O_E:\bar a\in w\}`$, and $`\overline{\overline w}=w`$. On $`\mathbb C_p`$, the norm $`\lVert\cdot\rVert`$ is multiplicative and ultrametric, $`\lVert n\rVert\le1`$ for $`n\in\mathbb Z`$, $`\lVert p\rVert=p^{-1}`$, and $`\lVert n\rVert=1`$ when $`p\nmid n`$. Since $`\iota_p`$ is a unital ring homomorphism, $`\iota_p(n)=n`$ for $`n\in\mathbb Z`$, and $`\mathcal O_{\iota_p}=\{z\in\mathbb C:\lVert\iota_p(z)\rVert\le1\}`$. For $`i\in\mathbb Z/N\mathbb Z`$ write $`i^\#\in\{0,\dots,N-1\}`$ for its representative.

**Step 0 (consequences of marking).** The set $`\Lambda`$ contains $`\mathfrak l`$, so it is nonempty. The definition of a marked set (Definition 3.37 of the paper) gives the following facts.
- (0a) $`p`$ is served (Definition 3.36 of the paper). Hence $`\chi_K(p)=-1`$, the number $`\delta:=o_0(p)`$ is odd (so $`\delta\ge1`$), and $`\delta\le r_p`$.
- (0b) There is a top $`\tau\in\mathrm{Tops}`$ with $`\mathfrak P_\tau=\mathfrak l`$. Fix such a $`\tau`$.
- (0c) $`\overline{\mathfrak l}\notin\Lambda`$, so $`\overline{\mathfrak l}\ne\mathfrak l`$.
- (0d) $`p`$ is small and nonsplit (Definition 3.36 of the paper), so $`p<x_1=e^{X_1}`$.

These facts have the following consequences.
- (0e) $`p\nmid N_1`$. Otherwise $`\chi_K(p)=1`$ by Lemma 2.6 of the paper, contradicting (0a).
- (0f) $`p\ge13`$. Otherwise $`p\in\{2,3,5,7,11\}`$, and each of these divides $`18480=2^4\cdot3\cdot5\cdot7\cdot11`$, which divides $`N_0`$ and hence $`N_1`$. This contradicts (0e).
- (0g) $`p\nmid d`$. Otherwise $`p=d`$ (both are prime) and $`\chi_K(p)=(d/d)=0\ne-1`$. With (0e) and the primality of $`p`$, this gives $`p\nmid N_1d`$.
- (0h) The image of $`p`$ lies in $`\mathfrak l=\mathfrak P_\tau`$ because the induced prime contains $`p`$, by The induced prime ideal contains $`p`$ [↗](grh_p_mem_induced_place.md).
- (0i) Write $`o`$ for the order of $`\sigma_{-p}`$ in $`\Phi`$. Then $`m\mid o`$ by A served prime gives an order divisible by $`m`$ [↗](grh_gap_m_dvd_order_of.md). As $`m=2^{e'+1}`$ for some $`e'\in\mathbb N`$ ([Definition A.373](../definitions/grh_data_2.md)), $`2\mid o`$.
- (0j) By (0e), the residue of $`-p`$ (and of $`-(p^j)`$ for every $`j\in\mathbb N`$) modulo $`N_1`$ is a unit. Hence $`\sigma_{-p}=\mathrm{cyc}^{-1}(-p)`$, and $`\delta=o_0(p)`$ is the order of $`\rho(\sigma_{-p})`$.

**Step 1 (the letters).** The group $`\Phi`$ is finite and abelian, being isomorphic to $`(\mathbb Z/N_1\mathbb Z)^\times`$. In particular, $`\#\Phi\le N_1`$ and $`o\ge1`$. Since $`\rho`$ is a homomorphism, $`\rho(\sigma_{-p})^o=1`$, so $`\delta\mid o`$. Put

```math
c:=\sigma_{-p}^{\,\delta},\qquad N:=\mathrm{ord}(c)=\frac{o}{\gcd(o,\delta)}=\frac o\delta,\qquad\text{so } o=\delta N,\ N\ge1 .
```

By the power rule [The infinite place attached to an integer respects natural powers](grh_place_of_int_pow.md), $`c=\sigma_{(-p)^\delta}=\sigma_{-(p^\delta)}`$, because $`\delta`$ is odd. Define

```math
t\colon\mathbb Z/N\mathbb Z\to\Phi,\qquad t(i)=c^{\,i^\#}\tau .
```

(1a) $`t(i+1)=\sigma_{-(p^\delta)}\,t(i)`$. Indeed $`(i+1)^\#\equiv i^\#+1\pmod N`$ and $`c^N=1`$, so $`c^{(i+1)^\#}=c^{i^\#+1}=c\cdot c^{i^\#}`$.

(1b) $`t`$ is injective. If $`c^{i^\#}\tau=c^{j^\#}\tau`$, then $`c^{i^\#-j^\#}=1`$, so $`N\mid i^\#-j^\#`$. Since $`|i^\#-j^\#|<N`$, this forces $`i^\#=j^\#`$, that is, $`i=j`$.

**Step 2 (induced places on the orbit of $`\tau`$).**

*Claim 2.* For every $`n\in\mathbb N`$, $`\mathfrak P_{\sigma_{-p}^n\tau}=\mathfrak l`$ if $`n`$ is even, and $`\mathfrak P_{\sigma_{-p}^n\tau}=\overline{\mathfrak l}`$ if $`n`$ is odd.

*Proof of Claim 2.* Proceed by induction on $`n`$. For $`n=0`$ this is (0b). For the inductive step, [Conjugation of the induced prime by an odd power of the class of an inert prime's negative](grh_induced_place_neg_pow_mul_of_odd.md) applies to the fixed representatives $`\Phi_{\upsilon}=\lambda\circ\gamma_{\upsilon}`$ with $`e=1`$ and $`\chi_K(p)=-1`$, and gives $`\mathfrak P_{\sigma_{-p}\upsilon}=\overline{\mathfrak P_\upsilon}`$ for every $`\upsilon\in\Phi`$. Apply it to $`\upsilon=\sigma_{-p}^n\tau`$, and use $`\overline{\overline{\mathfrak l}}=\mathfrak l`$.

*Claim 3.* For $`\sigma\in\Phi`$, $`\sigma\in t(\mathbb Z/N\mathbb Z)`$ if and only if $`\sigma\in\mathrm{Tops}`$ and $`\mathfrak P_\sigma\in\{\mathfrak l,\overline{\mathfrak l}\}`$.

*Proof of Claim 3.* ($`\Rightarrow`$) Let $`\sigma=t(i)=\sigma_{-p}^{\delta i^\#}\tau`$. Then $`\rho(\sigma)=(\rho(\sigma_{-p})^\delta)^{i^\#}\rho(\tau)=1`$ by (0j) and $`\tau\in\mathrm{Tops}`$, so $`\sigma`$ is a top. By Claim 2, $`\mathfrak P_\sigma\in\{\mathfrak l,\overline{\mathfrak l}\}`$.

($`\Leftarrow`$) Since $`\mathfrak l=\mathfrak P_\tau`$, one has $`\mathfrak P_\sigma=\mathfrak P_\tau`$ or $`\mathfrak P_\sigma=\overline{\mathfrak P_\tau}`$. By Places inducing a prime or its conjugate at an inert prime are the $`(-p)`$-power translates [↗](grh_induced_place_eq_or_star_iff.md), applied with $`\chi_K(p)=-1`$, there is $`n\in\mathbb N`$ with $`\sigma=\sigma_{-p}^n\tau`$. Then $`1=\rho(\sigma)=\rho(\sigma_{-p})^n`$, so $`\delta\mid n`$ by (0j). Write $`n=\delta j`$. Then $`\sigma=c^j\tau=c^{\,j\bmod N}\tau=t(i)`$ for the class $`i`$ of $`j`$ in $`\mathbb Z/N\mathbb Z`$.

Let $`Q(\sigma)`$ be the predicate that $`\sigma\in\mathrm{Tops}`$ and ($`\mathfrak P_\sigma=\mathfrak l`$ or $`\mathfrak P_\sigma=\overline{\mathfrak l}`$). By (1b) and Claim 3, $`t`$ is a bijection from $`\mathbb Z/N\mathbb Z`$ onto $`\{\sigma\in\Phi:Q(\sigma)\}`$.

**Step 3 (parity and counts).** Call $`i\in\mathbb Z/N\mathbb Z`$ *even* if $`\mathfrak P_{t(i)}=\mathfrak l`$. By Claim 3, $`\mathfrak P_{t(i)}\in\{\mathfrak l,\overline{\mathfrak l}\}`$ for every $`i`$, and $`\mathfrak l\ne\overline{\mathfrak l}`$ by (0c). So $`i`$ is not even exactly when $`\mathfrak P_{t(i)}=\overline{\mathfrak l}`$.

(3a) *$`i+1`$ is even if and only if $`i`$ is not even.* By (1a) and [Conjugation of the induced prime by an odd power of the class of an inert prime's negative](grh_induced_place_neg_pow_mul_of_odd.md) with the odd exponent $`e=\delta`$, one gets $`\mathfrak P_{t(i+1)}=\mathfrak P_{\sigma_{-(p^\delta)}t(i)}=\overline{\mathfrak P_{t(i)}}`$. Since conjugation of finite places is an involution, $`\mathfrak P_{t(i+1)}=\mathfrak l`$ if and only if $`\mathfrak P_{t(i)}=\overline{\mathfrak l}`$, that is, if and only if $`i`$ is not even.

(3b) *$`A_{\mathfrak l}=a\cdot\#\{i:i\text{ even}\}`$.* One shows $`\{\sigma\in\mathrm{Tops}:\mathfrak P_\sigma=\mathfrak l\}=t(\{i:i\text{ even}\})`$. If $`i`$ is even, then $`t(i)`$ is a top by Claim 3 and $`\mathfrak P_{t(i)}=\mathfrak l`$. Conversely, a top $`\sigma`$ with $`\mathfrak P_\sigma=\mathfrak l`$ satisfies $`Q(\sigma)`$, so $`\sigma=t(i)`$ for some $`i`$ by Claim 3, and this $`i`$ is even. Since $`t`$ is injective, both sets have the same number of elements. The definition of $`A_{\mathfrak l}`$ then gives the claim.

(3c) *Put $`\ell:=\#\{i:i\text{ even}\}`$. Then $`\ell+\ell=N`$.* The translation $`i\mapsto i+1`$ is a bijection of $`\mathbb Z/N\mathbb Z`$. By (3a) it maps the set of non-even letters onto the set of even letters, so both sets have $`\ell`$ elements. Together they make up all $`N`$ letters.

**Step 4 (the ring $`W`$ and the maps $`\iota_i`$).** Let $`W=\{x\in E:v_{\mathfrak l}(x)\le1\}`$. Localizing the Dedekind domain at its prime gives the following properties [Neukirch, *Algebraic Number Theory*, Ch. I, §11, Cor. (11.2), p. 66, and Def. (11.3), p. 67].
- $`W=\{a/b:a\in\mathcal O_E,\ b\in\mathcal O_E\setminus\mathfrak l\}`$.
- $`W`$ is a local ring containing $`\mathcal O_E`$.
- every $`b\in\mathcal O_E\setminus\mathfrak l`$ is a unit of $`W`$.
- the residue field of $`W`$ has $`\#(\mathcal O_E/\mathfrak l)`$ elements.

*Claim 4 (integrality).* Let $`\varphi\colon E\to\mathbb C`$ be a ring homomorphism with $`\{a\in\mathcal O_E:\lVert\iota_p\varphi(a)\rVert<1\}=\mathfrak l`$. Then $`\lVert\iota_p\varphi(x)\rVert\le1`$ for every $`x\in W`$.

*Proof of Claim 4.* First let $`a\in\mathcal O_E`$. It satisfies $`a^n+\sum_{j<n}c_ja^j=0`$ for some $`n\ge1`$ and $`c_j\in\mathbb Z`$. Put $`y=\iota_p\varphi(a)`$, so that $`y^n=-\sum_{j<n}c_jy^j`$. Suppose $`\lVert y\rVert>1`$. Then $`\lVert c_jy^j\rVert\le\lVert y\rVert^j\le\lVert y\rVert^{n-1}<\lVert y\rVert^n`$ for all $`j<n`$, and the ultrametric inequality gives $`\lVert y\rVert^n\le\max_j\lVert c_jy^j\rVert<\lVert y\rVert^n`$, which is absurd. So $`\lVert y\rVert\le1`$.

Now let $`x\in W`$ and write $`x=a/b`$ with $`a\in\mathcal O_E`$ and $`b\in\mathcal O_E\setminus\mathfrak l`$. By the first part, $`\lVert\iota_p\varphi(b)\rVert\le1`$. Since $`b\notin\mathfrak l`$, also $`\lVert\iota_p\varphi(b)\rVert\not<1`$, so $`\lVert\iota_p\varphi(b)\rVert=1`$. From $`\iota_p\varphi(x)\,\iota_p\varphi(b)=\iota_p\varphi(a)`$ one gets $`\lVert\iota_p\varphi(x)\rVert=\lVert\iota_p\varphi(a)\rVert\le1`$.

For $`i\in\mathbb Z/N\mathbb Z`$ define $`\varphi_i\colon E\to\mathbb C`$ by $`\varphi_i=\Phi_{t(i)}`$ if $`i`$ is even, and $`\varphi_i(x)=\Phi_{t(i)}(\bar x)`$ otherwise. Its prime $`\{a\in\mathcal O_E:\lVert\iota_p\varphi_i(a)\rVert<1\}`$ is $`\mathfrak l`$ in both cases.
- for even $`i`$ it is $`\mathfrak P_{t(i)}=\mathfrak l`$.
- for $`i`$ not even it is $`\{a:\bar a\in\mathfrak P_{t(i)}\}=\overline{\mathfrak P_{t(i)}}=\overline{\overline{\mathfrak l}}=\mathfrak l`$.

By Claim 4, $`\varphi_i`$ maps $`W`$ into $`\mathcal O_{\iota_p}`$. Let $`\iota_i\colon W\to\mathcal O_{\iota_p}`$ be this restriction. It is a unital ring homomorphism, and by construction it satisfies hypothesis 3 of the index bound invoked above.

**Step 5 (Frobenius congruence).** Let $`R=\mathcal O_{\iota_p}/p\mathcal O_{\iota_p}`$, and let $`\pi\colon\mathcal O_{\iota_p}\to R`$ be the quotient map.

(5a) *$`R`$ has characteristic $`p`$, and $`p`$ is not a unit of $`\mathcal O_{\iota_p}`$.* For $`n\in\mathbb Z`$, $`n\cdot1_R=0`$ if and only if $`n/p\in\mathcal O_{\iota_p}`$, that is, if and only if $`\lVert n\rVert\le p^{-1}`$. This holds when $`p\mid n`$, and fails when $`p\nmid n`$, because then $`\lVert n\rVert=1`$. Taking $`n=1`$ shows $`1\notin p\mathcal O_{\iota_p}`$, so $`p`$ is not a unit.

(5b) *Frobenius.* Since $`R`$ is commutative of prime characteristic $`p`$, the map $`F(y)=y^p`$ is a ring endomorphism of $`R`$. The binomial coefficients $`\binom pj`$ with $`0<j<p`$ are divisible by $`p`$, and $`F`$ is multiplicative with $`F(1)=1`$. Its $`\delta`$-th iterate is $`F^\delta(y)=y^{p^\delta}`$.

(5c) *Complex conjugation commutes with $`\mathrm{Gal}(E/K)`$.* Let $`\gamma\in\mathrm{Gal}(E/K)`$. Both $`\gamma(\zeta)`$ and $`\overline{\zeta}`$ are $`N_1`$-th roots of unity in $`E`$. The $`N_1`$ distinct powers of $`\zeta`$ are all the roots of $`X^{N_1}-1`$ in the field $`E`$, so $`\gamma(\zeta)=\zeta^u`$ and $`\overline\zeta=\zeta^{u'}`$ for some integers $`u,u'`$. Hence $`\gamma(\overline\zeta)=\zeta^{uu'}=\overline{\gamma(\zeta)}`$. Also $`\overline{i\sqrt d}`$ is a root of $`X^2+d`$, so it equals $`\pm i\sqrt d\in K`$ and is fixed by $`\gamma`$. Hence $`\gamma(\overline{i\sqrt d})=\overline{i\sqrt d}=\overline{\gamma(i\sqrt d)}`$. The two ring homomorphisms $`\gamma\circ\overline{\phantom x}`$ and $`\overline{\phantom x}\circ\gamma`$ fix $`\mathbb Q`$ and agree on the generators $`\zeta`$ and $`i\sqrt d`$ of $`E=\mathbb Q(i\sqrt d,\zeta)`$, so they are equal.

(5d) *For $`a\in\mathcal O_E`$ and $`i\in\mathbb Z/N\mathbb Z`$ we have $`\varphi_{i+1}(\bar a)=\varphi_i(\gamma(a))`$, where $`\gamma=\gamma_u`$ for $`u=\sigma_{-(p^\delta)}`$.* By (1a) and commutativity of $`\Phi`$, $`t(i+1)=t(i)\,u`$. By the composition identity for the fixed CM-type embeddings used to define the induced places, $`\Phi_{t(i+1)}(x)=\Phi_{t(i)}(\gamma(x))`$ for all $`x\in E`$. Consider the two cases.
- If $`i`$ is even, then $`i+1`$ is not even by (3a), and $`\varphi_{i+1}(\bar a)=\Phi_{t(i+1)}(\bar{\bar a})=\Phi_{t(i)}(\gamma(a))=\varphi_i(\gamma(a))`$.
- If $`i`$ is not even, then $`i+1`$ is even, and $`\varphi_{i+1}(\bar a)=\Phi_{t(i)}(\gamma(\bar a))=\Phi_{t(i)}(\overline{\gamma(a)})=\varphi_i(\gamma(a))`$, using (5c).

(5e) *Frobenius compatibility on the ring of integers.* Apply [A two-generator criterion for Frobenius compatibility on the ring of integers](grh_frob_ext.md). $`p`$ is prime with $`p\nmid N_1`$ by (0e), and $`R`$ is a commutative ring of characteristic $`p`$ by (5a). Let $`\phi=\pi\circ\iota_i|_{\mathcal O_E}\colon\mathcal O_E\to R`$, a unital ring homomorphism. Take the place $`v=u=\sigma_{-(p^\delta)}`$, $`n=\delta`$, and take the automorphism of $`\mathcal O_E`$ and the sign of that lemma to be complex conjugation and $`-1`$. The place named there is the place attached to $`-p^n=-(p^\delta)`$, which is $`u=v`$ itself, so the first condition $`\phi(\gamma_v\zeta)=\phi(\gamma_u\zeta)`$ holds trivially. The second condition holds because $`\chi_K(p)^\delta\cdot(-1)=(-1)^\delta(-1)=1`$, as $`\delta`$ is odd. The equivalence therefore gives

```math
\phi(\gamma(a))=\phi(\bar a)^{p^\delta}\qquad\text{for all }a\in\mathcal O_E .
```

(5f) Combining (5d) and (5e) gives the following identity for every $`a\in\mathcal O_E`$.

```math
\pi\bigl(\iota_{i+1}(\bar a)\bigr)=\pi\bigl(\iota_i(\gamma(a))\bigr)=\phi(\gamma(a))=\phi(\bar a)^{p^\delta}=F^\delta\bigl(\pi(\iota_i(\bar a))\bigr).
```

As $`a\mapsto\bar a`$ is a bijection of $`\mathcal O_E`$, the ring homomorphisms $`\pi\circ\iota_{i+1}`$ and $`F^\delta\circ\pi\circ\iota_i`$ from $`W`$ to $`R`$ agree on $`\mathcal O_E`$.

(5g) *Extension to $`W`$.* Let $`f,g\colon W\to R`$ be ring homomorphisms agreeing on $`\mathcal O_E`$, and let $`x=a/b\in W`$ with $`a\in\mathcal O_E`$ and $`b\in\mathcal O_E\setminus\mathfrak l`$. Since $`b`$ is a unit of $`W`$, $`f(b)=g(b)`$ is a unit of $`R`$. Then $`f(x)=f(a)f(b)^{-1}=g(a)g(b)^{-1}=g(x)`$. Hence $`\pi(\iota_{i+1}(x))=\pi(\iota_i(x))^{p^\delta}`$ for every $`x\in W`$, that is,

```math
p\ \text{divides}\ \iota_{i+1}(x)-\iota_i(x)^{p^\delta}\ \text{in}\ \mathcal O_{\iota_p}\qquad(i\in\mathbb Z/N\mathbb Z,\ x\in W).
```

**Step 6 (the twisting datum).**
- *Residue field.* By Step 4, the residue field of $`W`$ has $`q_{\mathfrak l}=\#(\mathcal O_E/\mathfrak l)`$ elements. Using (0h) and (0g), we apply [The norm of a finite place is a prime power with exponent equal to the Frobenius order](grh_q_eq_pow.md) to obtain $`q_{\mathfrak l}=p^{\mathrm{ord}(\mathrm{Frob}_p)}`$. Since $`\chi_K(p)=-1`$ and the class of $`-p`$ is a unit by (0j), the Frobenius pair is $`\mathrm{Frob}_p=(\sigma_{-p},-1)\in\Phi\times\mathbb Z`$. For $`n\ge1`$, $`(\sigma_{-p},-1)^n=(1,1)`$ if and only if $`o\mid n`$ and $`2\mid n`$, that is, if and only if $`o\mid n`$, because $`2\mid o`$ by (0i). Hence $`\mathrm{ord}(\mathrm{Frob}_p)=o`$, and the residue field of $`W`$ has $`p^{o}=p^{\delta N}=(p^\delta)^N`$ elements.
- *Square root of $`p`$.* Choose $`\xi\in\mathbb C`$ with $`\xi^2=p`$. Then $`\lVert\iota_p(\xi)\rVert^2=\lVert p\rVert=p^{-1}\le1`$, so $`\xi\in\mathcal O_{\iota_p}`$.
- $`5\le13\le p\le p^\delta`$ by (0f) and $`\delta\ge1`$.

Together with Steps 3(a), 4 and 5, this shows that $`T=(p,\delta,(\iota_i)_i,\text{parity},\xi)`$ is a twisting datum for $`(N,W,\mathcal O_{\iota_p})`$, with $`p_T=p`$ and $`q_T=p^\delta`$. The first four hypotheses of the index bound hold.
1. $`p_T=p`$ is not a unit, by (5a).
2. $`t`$ is a bijection onto $`\{\sigma\in\Phi:Q(\sigma)\}`$ with $`Q`$ as required, by Step 2.
3. the formula for $`\iota_i`$ holds by Step 4.
4. $`A_{\mathfrak l}=a\cdot\#\{\text{even}\}`$, by (3b).

**Step 7 (size conditions).** Put $`\kappa=x^{-14}`$, $`y=x^{40}`$ and $`z_0=128A_{\mathfrak l}\,B/(mp)`$. The size conditions for $`(q_T,\delta,N,k,a,r_p,\ell,\kappa,y,z_0)`$ with $`q_T=p^\delta`$ are verified using magnitudes from the definition of admissible data ([Definition A.373](../definitions/grh_data_2.md)).

(M1) $`c_P\ge N_0\ge18480`$, where $`c_P`$ is the parameter constant (Definition 2.2 of the paper). Each of its summands is nonnegative: $`C_P\in\mathbb N`$, $`2d+6>0`$, and the absolute values and the sum of absolute values are $`\ge0`$. One summand is $`N_0`$.

(M2) Using the totalized real logarithm, the scale conditions give $`\log B\ge10^{12}c_P\ge1.8\cdot10^{16}`$. Hence $`X\ge100\log B\ge10^{18}`$, then $`X_1\ge10^6X>0`$ and $`B\ge10^6X_1\ge10^{12}X>0`$. With $`B`$ and $`X_1`$ positive, exponentiating $`\log B\le X/100`$ and $`6\log X_1\le\log B`$ gives $`B\le e^{X/100}`$ and $`X_1^6\le B`$. Finally $`c_P\le10^{-12}\log B\le10^{-14}X`$.

(M3) For $`u\ge10^{18}`$ one has $`e^u\ge u^3/6\ge10^{17}u^2\ge u^2`$ and $`e^u\ge10^{17}u^2\ge10^{35}u`$. This is applied to $`u=X`$ and its multiples.

(M4) $`e^{X/2}\le m\le2e^{X/2}`$, $`m=2^{e'+1}`$, $`s_D=22(e'+1)`$, so $`2^{s_D}=m^{22}\le2^{22}e^{11X}`$, and $`1\le s_D\le32X`$.

(M5) $`e^{5X}\le r\le3e^{5X}`$. Since $`m\le2e^{X/2}\le e^{5X}\le r`$, the rank ([Definition A.353](../definitions/grh_data_k.md)) is $`k=r+1-m`$, so $`k\le r\le3e^{5X}`$ and $`k\ge e^{5X}-2e^{X/2}\ge e^{5X}/2`$, because $`4e^{X/2}\le e^{5X}`$. In particular $`k\ge1`$.

(M6) $`N\le\#\Phi\le N_1\le e^{12X}`$. The first two inequalities hold because the order of an element divides the group order and $`\#\Phi=\#(\mathbb Z/N_1\mathbb Z)^\times`$. For the third, $`3^{\ell_3(s_D)}\le s_D`$ since $`s_D\ge1`$, and by (M1), (M2), (M4), (M3),

```math
N_1\le c_P\cdot243\,s_D\cdot2^{s_D}\le10^{-14}X\cdot243\cdot32X\cdot2^{22}e^{11X}\le X^2e^{11X}\le e^{12X},
```

since $`243\cdot32\cdot2^{22}<3.3\cdot10^{10}<10^{14}`$.

(M7) $`e^{X+B}\le a\le2e^{X+B}`$. By the definition of $`a`$ ([Definition A.356](../definitions/grh_data_a.md)), $`a=N_1\lceil xb/N_1\rceil`$, so $`xb\le a<xb+N_1\le e^{X+B}+e^{12X}\le2e^{X+B}`$, using $`12X\le X+B`$.

(M8) $`1\le\delta\le r_p\le s_D\le32X`$ and $`m\le p^{r_p}`$. Indeed $`r_p`$ is the least $`j`$ with $`m\le p^j`$, and $`m\le m^{22}=2^{s_D}\le p^{s_D}`$.

(M9) $`2B\le m\le o=\delta N`$. By parts 1 and 4 of [Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum](grh_has_log_bound_scales.md), $`B`$ has upper exponent $`\log B`$ and $`m`$ has lower exponent $`X/2`$. The constant and product rules, parts 2 and 5 of [Arithmetic rules and constants for logarithmic bounds](grh_has_log_bound_rules.md), give $`2B`$ upper exponent $`2+\log B<X/2`$ by (M2). [Lemma A.343](grh_le_of_has_log_bound.md) gives $`2B\le m`$. Also $`m\mid o`$ with $`o\ge1`$.

For the remaining logarithmic comparisons, an upper exponent $`u`$ for $`F`$ means $`|F|\le e^u`$, and a lower exponent $`v`$ means $`e^v\le F`$. Put $`u_N=11X+(\log B)/5+c_P`$, $`u_r=\log X_1`$ and $`u_k=5X+3`$. Part 11 of the logarithmic scale bounds gives $`u_N`$ as an upper exponent of $`\#\Phi`$. Since $`N\le\#\Phi`$, [Monotonicity of the logarithmic upper bound for natural numbers](grh_has_log_upper_of_le.md) gives the same exponent for $`N`$. The [Logarithmic upper bound for the ceiling logarithm at a prime](grh_has_log_bound_jet_exponent_bound.md) applies since $`p`$ is prime, giving $`u_r`$ for $`r_p`$, and $`\delta\le r_p`$ gives it for $`\delta`$ by the same monotonicity. Parts 2, 7 and 18 of the logarithmic scale bounds give $`u_r`$ for $`X_1`$, upper and lower exponents $`u_k`$ and $`5X-2`$ for $`k`$, and upper and lower exponents $`B+X+1`$ and $`B+X`$ for $`a`$. By (M2), $`11X\le u_N<12X`$ and $`0<u_r\le X/600`$.

Using the arithmetic rules and the scale bounds just cited, we check the ten size conditions.
1. $`0<r_p`$ by (M8).
2. $`2r_p\le k`$. The arithmetic rules for logarithmic bounds (constant, product and cast rules, parts 2, 5 and 12) give upper exponent $`2+u_r<5X-2`$, the lower exponent for $`k`$. [Lemma A.345](grh_nat_le_of_has_log_bound.md) gives $`2r_p\le k`$.
3. $`\kappa=x^{-14}\le1`$. The arithmetic rules for logarithmic bounds (exponential, power and reciprocal rules, parts 4, 10 and 7) give upper exponent $`-14X<0`$, the lower exponent for $`1`$ by part 3. [Lemma A.343](grh_le_of_has_log_bound.md) gives $`\kappa\le1`$.
4. $`1\le y`$. The arithmetic rules for logarithmic bounds (one, exponential and power rules, parts 3, 4 and 10) give upper exponent $`0`$ for $`1`$ and lower exponent $`40X>0`$ for $`y`$. [Lemma A.343](grh_le_of_has_log_bound.md) gives $`1\le y`$.
5. $`\ell+\ell=N`$ by (3c).
6. $`N(a(k(\ell+2)))+a+k<q_T^{\,\ell}`$. Since $`\ell\le N`$, replace $`\ell+2`$ on the left by $`N+2`$. The arithmetic rules for logarithmic bounds (constant, product, sum and cast rules, parts 2, 5, 6, 12 and 13) give $`N+2`$ upper exponent $`u_N+1`$. The leading product then has upper exponent $`2u_N+B+X+u_k+2`$, which exceeds the upper exponents of $`a`$ and $`k`$. The two sums give upper exponent $`2u_N+B+X+u_k+4<B+30X+7<2B`$ by (M2). The exponential rule (part 4) gives lower exponent $`2B`$ for $`e^{2B}`$, so [Strict comparison of reals from an upper and a lower logarithmic bound](grh_lt_of_has_log_bound.md) bounds the left side strictly by $`e^{2B}`$. On the other side, $`p\ge13>9`$, $`2\ell=N`$ and $`e<3`$ give

   $`\displaystyle q_T^{\,\ell}=p^{\delta\ell}\ge9^{\delta\ell}=3^{\delta N}\ge e^{\delta N}\ge e^{m}\ge e^{2B}`$

   by (M9).
7. $`6\bigl(2(k+k^2)(\delta N)N+2\bigr)+2\le y`$. By the arithmetic rules for logarithmic bounds (constant, product, sum, power and cast rules, parts 2, 5, 6 and 10–14 where applicable), $`k+k^2`$ has upper exponent $`2u_k+1`$. Multiplying by $`2(\delta N)N`$ gives $`2+2u_k+1+u_r+2u_N`$. The inner sum adds $`1`$ to this exponent, multiplication by $`6`$ adds $`6`$, and the outer sum adds $`1`$, since in each sum the preceding exponent exceeds the exponent $`2`$ of the added constant. Thus the upper exponent is $`11+2u_k+u_r+2u_N<40X`$ by (M2) and the bounds on $`u_N,u_r`$. The lower exponent for $`y`$ is $`40X`$, so [Lemma A.343](grh_le_of_has_log_bound.md) applies.
8. $`2(N+2)k/y\le\kappa`$. Since $`N+2`$ has upper exponent $`u_N+1`$ and $`y`$ has lower exponent $`40X`$, the arithmetic rules for logarithmic bounds (constant, product, reciprocal and quotient rules, parts 2, 5, 7 and 9) give upper exponent $`3+u_N+u_k-40X<-14X`$ by (M2). The lower exponent for $`\kappa`$ is $`-14X`$ by the exponential rule (part 4), so [Lemma A.343](grh_le_of_has_log_bound.md) applies.
9. $`\bigl(y+N(k+1)\bigr)k\,q_T^{\,3r_p}+k+2\le y^{-1}a`$. By (0d) and positivity, $`\log(q_T^{\,3r_p})\le3\delta r_p X_1`$. Using the constant and product rules (parts 2 and 5), the latter has upper exponent $`3+3u_r`$. By the lower bound for $`B`$ in part 1 of the logarithmic scale bounds and the constant, reciprocal and quotient rules (parts 2, 8 and 9), $`B/2`$ has lower exponent $`\log B-2`$. The inequality $`u_r\le(\log B)/6`$ from (M2) gives $`3+3u_r\le3+(\log B)/2<\log B-2`$. [Lemma A.343](grh_le_of_has_log_bound.md) followed by exponentiation gives $`q_T^{\,3r_p}\le e^{B/2}`$.

   Replace $`q_T^{\,3r_p}`$ by $`e^{B/2}`$ on the left. By the arithmetic rules for logarithmic bounds (constants, exponentials, products, sums and reciprocals, parts 2–6 and 8), $`N(k+1)`$ has upper exponent $`u_N+u_k+1<40X`$, so $`y+N(k+1)`$ has upper exponent $`40X+1`$. The leading product has upper exponent $`40X+1+u_k+B/2`$, greater than $`u_k`$ and $`2`$. The two sums therefore give upper exponent $`45X+B/2+6`$, while $`y^{-1}a`$ has lower exponent $`B-39X`$. The former is smaller because $`B/2>84X+6`$ by (M2), so [Lemma A.343](grh_le_of_has_log_bound.md) applies.
10. $`Na\bigl(q_T^{-2r_p}+r_p^2/(kq_T)\bigr)\le z_0`$. Since $`p\ge2`$, $`\delta\ge1`$ and $`r_p\ge1`$, one has $`q_T^{\,2r_p}=p^{2\delta r_p}\ge p^{r_p+1}\ge pm`$ by (M8), and $`kq_T\ge kp`$. It suffices to bound $`1/(pm)+r_p^2/(kp)`$ by $`64B/(mp)`$. Multiplying by $`kmp>0`$ reduces this to $`k+r_p^2m\le64Bk`$.

    By the product, power and sum rules (parts 5, 10 and 6) and the upper exponent for $`m`$ from part 4 of the logarithmic scale bounds, the left side has upper exponent $`\max(u_k,2u_r+X/2+2)+1=5X+4`$. The constant and product rules (parts 2 and 5) and the lower exponent for $`B`$ from part 1 of the logarithmic scale bounds give lower exponent $`\log B+5X-2`$ for $`64Bk`$. It is strictly larger since $`\log B>6`$ by (M2), so [Lemma A.343](grh_le_of_has_log_bound.md) applies. Finally $`Na>0`$ by (M7) and $`N\ge1`$, and $`Na\cdot64B/(mp)=128A_{\mathfrak l}B/(mp)=z_0`$ since $`N=2\ell`$ and $`A_{\mathfrak l}=a\ell`$ by (3b) and (3c).

**Step 8 (conclusion).** All hypotheses of the index bound invoked above hold for $`\Lambda`$, $`\mathfrak l`$, $`N\ge1`$, $`\ell`$, $`\kappa=x^{-14}`$, $`y=x^{40}`$, $`z=z_0`$, the predicate $`Q`$, the ring $`W`$, the twisting datum $`T`$ and the bijection $`t`$.
- $`W`$ is the $`\mathfrak l`$-adic valuation ring (Step 4).
- $`T`$ is a twisting datum with $`p_T=p`$ not a unit (Steps 5 and 6).
- hypotheses 2 to 4 hold (Steps 2, 3 and 4).
- the size conditions hold (Step 7).

So for every $`s\in\mathbb N`$ one has $`T_{\mathfrak l}(M)\subseteq M`$, and there is $`l\in\mathbb N`$ with

```math
l\le\Bigl(z_0+\frac{s}{x^{14}}+x^{40}\Bigr)\dim_{\mathbb C}\mathcal C_D=\Bigl(128\,A_{\mathfrak l}\,\frac{L}{mp}+\frac{s}{x^{14}}+x^{40}\Bigr)\dim_{\mathbb C}\mathcal C_D
```

and $`[M:T_{\mathfrak l}(M)+p^sM]\mid p^l`$, since $`p_T=p`$. This is the statement.


*Results from the literature on which this result depends:* Localization of a Dedekind domain at a prime is the valuation ring of the prime [Neukirch, *Algebraic Number Theory*, Ch. I, §11, Cor. (11.2), p. 66, and Def. (11.3), p. 67].

## Formalization

```lean
theorem IsMarked.hasType_markOperator {P p} {D : Data P} [h₀ : Fact p.Prime] [PadicPlace p] {Λ}
    (hΛ : D.IsMarked Λ) s {l} (hl : l ∈ Λ) :
  HasType ↑p D.integralColumns s (hΛ.markOperator ⟨l, hl⟩) ((128 * D.markExponent l *
  (D.logB / (D.m * p)) + 1 / D.x ^ 14 * s + D.x ^ 40) * finrank ℂ D.Column) := by
```
