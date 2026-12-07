---
type: lemma
title: "Adelic mass near a quadric reduces to the places of T (integral scaling s)"
status: draft
source:
  kind: note
depends_on: [grh_enorm_integral_codifferent, grh_lintegral_gauss_sum_le_ideal_zeta, lib_uniqueness_invariant_measures, lib_integral_image_measure, lib_tonelli_nonnegative]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_semilocal_field, grh_place_2, grh_integral_place, grh_integral_place_r, grh_std_lattice_2, grh_ideal_zeta, grh_volud4, lib_standard_additive_character_adeles]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.mass_near_quadric_off_places_le"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "330-365"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md), and let $`\kappa`$ be a finite index set with $`k=|\kappa|`$. Write $`\mathbb A_{E,f}`$ for the finite adeles of $`E`$, $`x\mapsto\bar x`$ for the involution induced by complex conjugation, $`\widehat{\mathcal O}_E`$ for the everywhere integral finite adeles, and $`\psi_f`$ for the finite part of the [standard additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md). Give $`\mathbb A_{E,f}`$ the Haar measure with $`\mathrm{vol}(\widehat{\mathcal O}_E)=\mathrm{vol}_{\widehat{\mathcal O}}(E)=2^{r_2}/\sqrt{|D_E|}`$ ([this constant](../definitions/grh_volud4.md)) and $`\mathbb A_{E,f}^\kappa`$ the product measure. Let $`\mathbb A^+=\{z\in\mathbb A_{E,f}:\bar z=z\}`$ carry the Haar measure for which $`\{z\in\mathbb A^+:\psi_f(zx)=1\ \forall x\in\widehat{\mathcal O}_E\}`$ has measure $`1`$. For a natural number $`s`$ put $`C_s=\{z\in\mathbb A^+:\psi_f(szx)=1\text{ for all }x\in\widehat{\mathcal O}_E\}`$.

Let $`T`$ be a finite set of finite places of $`E`$ stable under conjugation, and let $`A=\prod_{w\in T}E_w`$ with its [semilocal field](../definitions/grh_semilocal_field.md) structure: the product topology, the distinguished compact open subring $`R=\prod_{w\in T}\mathcal O_w`$ ([the subring](../definitions/grh_integral_place_r.md) $`R`$), the Haar measure $`\mathrm{vol}_A`$ with $`\mathrm{vol}_A(R)=1`$ (and the product measure on $`A^\kappa`$), and the involution $`(\bar a)_w=\overline{a_{\bar w}}`$ induced from $`\mathbb A_{E,f}`$. Let $`P`$ be an [integral place structure](../definitions/grh_integral_place.md) on $`A`$, with skew unit $`\delta`$ and Haar measure $`\mathrm{vol}_{A^-}`$ on the skew elements $`A^-=\{\Gamma\in A:\bar\Gamma=-\Gamma\}`$. Let $`a\mapsto a_T`$ be the evaluation $`\mathbb A_{E,f}\to A`$ at the places of $`T`$ (also entrywise on vectors), let $`\hat a\in\mathbb A_{E,f}`$ be the extension by zero of $`a\in A`$, and let $`\mathbb A_{E,f}^{\mathrm{int},T}`$ be the ring of finite adeles integral at every finite place outside $`T`$.

Let $`s\in\mathbb N`$ and $`m,\beta\in\mathbb A_{E,f}`$ with $`sm=1`$ (in $`\mathbb A_{E,f}`$), $`\bar\beta=\beta`$ and $`\mathrm{vol}(C_s)<\infty`$, and let $`\mu\in\mathbb N`$ with $`\zeta_{\widehat{\mathcal O}_E}(\mu)\le 2`$ (the [ideal zeta sum](../definitions/grh_ideal_zeta.md)) and $`2(\mu+1)\le k`$. Then there is $`v\in[0,\infty)`$ such that

```math
\mathrm{vol}(C_s)\,\Bigl(\mathrm{vol}_{A^-}\{\Gamma\in A^-:\ m_T\,(\delta^{-1}\Gamma)\in R\}\cdot v\Bigr)\le\zeta_{\widehat{\mathcal O}_E}(\mu)\,\mathrm{vol}_{\widehat{\mathcal O}}(E)^{k}
```

in $`[0,\infty]`$, and for every $`a\in A`$ and every measurable $`f\colon A^\kappa\to[0,\infty]`$,

```math
\int_{\{x\in\mathbb A_{E,f}^\kappa:\ m(x^{\mathrm H}x-(\beta+\hat a))\in\widehat{\mathcal O}_E\}}\mathbf 1\bigl[x\in(\mathbb A_{E,f}^{\mathrm{int},T})^\kappa\bigr]\,f(x_T)\,dx
=v\int_{\{y\in A^\kappa:\ m_T(y^{\mathrm H}y-(\beta_T+a))\in R\}}f(y)\,dy .
```

Here $`x^{\mathrm H}x=\sum_{i\in\kappa}\bar x_ix_i`$, and similarly on $`A^\kappa`$.

## Proof

**Notation.** Write $`\mathbb A=\mathbb A_{E,f}`$, $`\widehat{\mathcal O}=\widehat{\mathcal O}_E`$, $`\mathbb A^T=\mathbb A_{E,f}^{\mathrm{int},T}`$, $`c_E=\mathrm{vol}_{\widehat{\mathcal O}}(E)`$ and $`\zeta=\zeta_{\widehat{\mathcal O}}(\mu)`$. For $`x\in\mathbb A`$ and a finite place $`w`$, $`x_w\in E_w`$ is the component of $`x`$ at $`w`$, and $`\mathcal O_w\subseteq E_w`$ is the valuation ring. Thus $`\widehat{\mathcal O}=\{x:x_w\in\mathcal O_w\text{ for all }w\}`$ and $`\mathbb A^T=\{x:x_w\in\mathcal O_w\text{ for all }w\notin T\}`$. For a vector $`x=(x_i)_{i\in\kappa}\in\mathbb A^\kappa`$ we write $`x_T=((x_i)_T)_i\in A^\kappa`$, and for $`a=(a_i)_i\in A^\kappa`$ we write $`\hat a=(\widehat{a_i})_i\in\mathbb A^\kappa`$. The measures are: $`\mathrm{vol}`$ on $`\mathbb A`$ and on $`\mathbb A^\kappa`$, $`\mathrm{vol}_A`$ on $`A`$ and on $`A^\kappa`$, $`\nu=\mathrm{vol}_{A^-}`$ on $`A^-`$, and $`\lambda^+`$ on $`\mathbb A^+`$. All integrals of $`[0,\infty]`$-valued functions and all products of measures are taken in $`[0,\infty]`$.

The involution of $`\mathbb A`$ comes from complex conjugation $`c`$ of $`E`$. For each finite place $`w`$, $`c`$ carries the valuation of $`\bar w=c(w)`$ to that of $`w`$, so it extends to an isometric field isomorphism $`c_w\colon E_{\bar w}\to E_w`$ with $`c_w(\mathcal O_{\bar w})=\mathcal O_w`$, and $`(\bar x)_w=c_w(x_{\bar w})`$. Hence the involution is a ring automorphism of $`\mathbb A`$ that maps $`\widehat{\mathcal O}`$ onto itself and is continuous (it permutes the components by isometries). Since $`T`$ is stable under conjugation, $`w\notin T`$ implies $`\bar w\notin T`$, so the involution also maps $`\mathbb A^T`$ onto itself. The involution of $`A`$ is given by the same formula on the components in $`T`$, so

```math
(\bar x)_T=\overline{x_T}\quad(x\in\mathbb A),\qquad \widehat{\bar a}=\overline{\hat a}\quad(a\in A). \qquad\text{(0)}
```

Evaluation $`x\mapsto x_T`$ is a continuous ring homomorphism. Extension by zero $`a\mapsto\hat a`$ is additive and multiplicative, satisfies $`(\hat a)_T=a`$ and $`(\hat a)_w=0`$ for $`w\notin T`$, and is continuous: it takes values in the open subset $`\prod_{w\in T}E_w\times\prod_{w\notin T}\mathcal O_w`$ of $`\mathbb A`$, which carries the product topology, and its components there are the coordinate maps and the constant $`0`$. By the definition of an [integral place structure](../definitions/grh_integral_place.md), $`\delta`$ is a unit of $`A`$ with $`\bar\delta=-\delta`$, $`\delta\in R`$, $`\nu`$ is an additive Haar measure on $`A^-`$, and

```math
\nu(R^-)=1,\qquad R^-:=\{\Gamma\in A^-:\Gamma\in R\}. \qquad\text{(1)}
```

By the definition of a [semilocal field](../definitions/grh_semilocal_field.md), $`A`$ is a locally compact Polish ring and $`\mathrm{vol}_A`$ is an additive Haar measure with $`\mathrm{vol}_A(R)=1`$. So $`\mathrm{vol}_A(R^\kappa)=1`$ for the product measure on $`A^\kappa`$.

**Claim 1 (local-global bookkeeping).**
(a) For $`y\in\mathbb A`$: $`y\in\widehat{\mathcal O}`$ if and only if $`y_T\in R`$ and $`y\in\mathbb A^T`$.
(b) $`\widehat{\mathcal O}\subseteq\mathbb A^T`$, both are open subrings of $`\mathbb A`$, and $`\hat a\in\mathbb A^T`$ for every $`a\in A`$.
(c) If $`y,y'\in\mathbb A`$ satisfy $`y_w=y'_w`$ for all $`w\notin T`$, then $`y\in\mathbb A^T`$ if and only if $`y'\in\mathbb A^T`$.
(d) Let $`x,x'\in\mathbb A^\kappa`$ with $`(x_i)_w=(x'_i)_w`$ for all $`i\in\kappa`$ and all $`w\notin T`$, and let $`\gamma\in\mathbb A`$. Then $`m(x^{\mathrm H}x-\gamma)`$ and $`m(x'^{\mathrm H}x'-\gamma)`$ have the same components at every $`w\notin T`$.
(e) For $`a\in A`$ and $`y\in\mathbb A`$, the adeles $`m(y-\hat a)`$ and $`my`$ have the same components at every $`w\notin T`$, and $`(m(y-\hat a))_T=m_T(y_T-a)`$.

*Proof.* (a) $`R=\prod_{w\in T}\mathcal O_w`$, so $`y_T\in R`$ says $`y_w\in\mathcal O_w`$ for $`w\in T`$, and $`y\in\mathbb A^T`$ says the same for $`w\notin T`$. Together they say $`y\in\widehat{\mathcal O}`$. (b) Both sets are intersections of preimages of the subrings $`\mathcal O_w`$ under the ring homomorphisms $`y\mapsto y_w`$, hence subrings, and $`\widehat{\mathcal O}\subseteq\mathbb A^T`$ is clear. $`\widehat{\mathcal O}=\prod_w\mathcal O_w`$ is open by the definition of the restricted product topology. $`\mathbb A^T`$ is an additive subgroup containing $`\widehat{\mathcal O}`$, so it is the union of the open cosets $`y+\widehat{\mathcal O}`$, $`y\in\mathbb A^T`$, hence open. Finally $`(\hat a)_w=0\in\mathcal O_w`$ for $`w\notin T`$. (c) Membership in $`\mathbb A^T`$ only involves the components at $`w\notin T`$. (d) Let $`w\notin T`$. The component at $`w`$ of $`m(x^{\mathrm H}x-\gamma)`$ is $`m_w\bigl(\sum_ic_w((x_i)_{\bar w})\,(x_i)_w-\gamma_w\bigr)`$. Since $`\bar w\notin T`$, the hypothesis gives $`(x_i)_{\bar w}=(x'_i)_{\bar w}`$ and $`(x_i)_w=(x'_i)_w`$, so the two components agree. (e) For $`w\notin T`$, $`(m\hat a)_w=m_w\cdot0=0`$. And $`(m(y-\hat a))_T=m_T(y_T-(\hat a)_T)=m_T(y_T-a)`$ because evaluation is a ring homomorphism. $`\square`$

**Claim 2 (second countability and measurability).** $`\mathbb A`$, $`\mathbb A^\kappa`$, $`A`$, $`A^\kappa`$, $`A^-`$ and $`\mathbb A^+`$ are second countable. Consequently, on a product $`X\times Y`$ of two of these spaces, every open set lies in the product of the Borel $`\sigma`$-algebras, and addition $`A^\kappa\times A^\kappa\to A^\kappa`$ is measurable for the product $`\sigma`$-algebra.

*Proof.* $`A`$ is Polish, that is separable and metrizable, hence second countable; so are $`A^\kappa`$ and the subspace $`A^-`$. For $`\mathbb A`$: each $`E_w`$ is a finite-dimensional normed vector space over $`\mathbb Q_p`$ ($`p`$ the residue characteristic), hence separable and metrizable. For each finite set $`S'`$ of finite places the open subset $`U_{S'}=\prod_{w\in S'}E_w\times\prod_{w\notin S'}\mathcal O_w`$ carries the product topology, a countable product of second countable spaces, so it is second countable. There are countably many finite places, hence countably many $`S'`$, and $`\mathbb A=\bigcup_{S'}U_{S'}`$. The union of countable bases of the open sets $`U_{S'}`$ is a countable base of $`\mathbb A`$. Finite products and subspaces of second countable spaces are second countable. If $`X,Y`$ have countable bases $`\mathcal B_X,\mathcal B_Y`$, every open $`W\subseteq X\times Y`$ is the countable union of the boxes $`U\times V\subseteq W`$ with $`U\in\mathcal B_X`$, $`V\in\mathcal B_Y`$, so it lies in the product $`\sigma`$-algebra. Addition on $`A^\kappa`$ is continuous, so the preimage of an open set is open in $`A^\kappa\times A^\kappa`$, hence in the product $`\sigma`$-algebra. $`\square`$

**Claim 3 (the set $`G`$ and the constant $`v`$).** Put

```math
G=\bigl\{x\in\mathbb A^\kappa:\ x_i\in\mathbb A^T\text{ for all }i\in\kappa,\ \ m(x^{\mathrm H}x-\beta)\in\mathbb A^T\bigr\},\qquad X_0=\{x\in G:\ x_T\in R^\kappa\},\qquad v=\mathrm{vol}(X_0).
```

(a) $`G`$ and $`X_0`$ are open subsets of $`\mathbb A^\kappa`$. (b) $`G+\hat a=G`$ for every $`a\in A^\kappa`$. (c) $`X_0\subseteq\widehat{\mathcal O}^\kappa`$, and $`v\le c_E^{\,k}<\infty`$.

*Proof.* (a) $`\mathbb A^T`$ is open (Claim 1(b)), and the maps $`x\mapsto x_i`$, $`x\mapsto m(x^{\mathrm H}x-\beta)`$ and $`x\mapsto x_T`$ are continuous: they are built from the ring operations, the continuous involution and evaluation at $`T`$. $`R^\kappa`$ is open in $`A^\kappa`$. So $`G`$ and $`X_0`$ are finite intersections of open sets.
(b) Let $`x\in G`$ and $`a\in A^\kappa`$. Each $`x_i+\widehat{a_i}`$ lies in the subring $`\mathbb A^T`$ by Claim 1(b). The vectors $`x+\hat a`$ and $`x`$ have the same components at every $`w\notin T`$, because $`(\widehat{a_i})_w=0`$ there. By Claim 1(d) with $`\gamma=\beta`$, $`m((x+\hat a)^{\mathrm H}(x+\hat a)-\beta)`$ and $`m(x^{\mathrm H}x-\beta)`$ agree at every $`w\notin T`$, so by Claim 1(c) the former lies in $`\mathbb A^T`$. Hence $`x+\hat a\in G`$. The same argument with $`-a`$ gives $`x-\hat a\in G`$. So $`G+\hat a\subseteq G`$ and $`G-\hat a\subseteq G`$, that is $`G+\hat a=G`$.
(c) If $`x\in X_0`$, then for each $`i`$, $`x_i\in\mathbb A^T`$ and $`(x_i)_T\in R`$, so $`x_i\in\widehat{\mathcal O}`$ by Claim 1(a). Hence $`v\le\mathrm{vol}(\widehat{\mathcal O}^\kappa)=\mathrm{vol}(\widehat{\mathcal O})^k=c_E^{\,k}<\infty`$. $`\square`$

**Claim 4 (pushforward to $`T`$).** For every Borel set $`Y\subseteq A^\kappa`$,

```math
\mathrm{vol}\bigl(G\cap\{x:x_T\in Y\}\bigr)=v\mathrm{vol}_A(Y).
```

Consequently, for every measurable $`g\colon A^\kappa\to[0,\infty]`$, $`\int_Gg(x_T)\,dx=v\int_{A^\kappa}g\,dy`$.

*Proof.* The map $`\pi\colon\mathbb A^\kappa\to A^\kappa`$, $`x\mapsto x_T`$, is continuous, hence Borel measurable, so $`\Lambda(Y)=\mathrm{vol}(G\cap\pi^{-1}(Y))`$ is a measure on the Borel sets of $`A^\kappa`$: it is the image of the restriction of $`\mathrm{vol}`$ to the open set $`G`$ under $`\pi`$.

*$`\Lambda`$ is translation invariant.* Let $`a\in A^\kappa`$ and $`Y`$ Borel. Since $`\pi`$ is additive with $`\pi(\hat a)=a`$, we have $`\pi(x)\in Y+a`$ iff $`\pi(x-\hat a)\in Y`$, that is $`\pi^{-1}(Y+a)=\pi^{-1}(Y)+\hat a`$. Together with $`G=G+\hat a`$ (Claim 3(b)) this gives $`G\cap\pi^{-1}(Y+a)=(G\cap\pi^{-1}(Y))+\hat a`$. The measure $`\mathrm{vol}`$ on $`\mathbb A^\kappa`$ is translation invariant: it is the product of $`k`$ copies of the translation-invariant, $`\sigma`$-finite Haar measure of $`\mathbb A`$ ($`\mathbb A`$ is the countable union of the translates $`e+\widehat{\mathcal O}`$, $`e\in E`$, each of finite measure). The image of the product measure under a translation $`x\mapsto x+b`$ agrees with the product measure on boxes $`\prod_iB_i`$, because each factor is translation invariant, and two $`\sigma`$-finite measures agreeing on the boxes agree. Hence $`\Lambda(Y+a)=\Lambda(Y)`$.

*$`\Lambda`$ is $`\sigma`$-finite.* The cosets of the open subgroup $`R^\kappa`$ of $`A^\kappa`$ are pairwise disjoint nonempty open sets. In the second countable space $`A^\kappa`$ (Claim 2) each of them contains a basic open set, and distinct cosets contain distinct basic sets, so there are countably many cosets $`a_j+R^\kappa`$, $`j\in\mathbb N`$, covering $`A^\kappa`$. By translation invariance and Claim 3(c), $`\Lambda(a_j+R^\kappa)=\Lambda(R^\kappa)=\mathrm{vol}(X_0)=v<\infty`$.

*Comparison.* The measure $`\mathrm{vol}_A`$ on $`A^\kappa`$ is translation invariant (product of Haar measures, as above) and $`\sigma`$-finite (the same countable cover has $`\mathrm{vol}_A(a_j+R^\kappa)=1`$). Addition on $`A^\kappa`$ is measurable for the product $`\sigma`$-algebra and negation is continuous (Claim 2). By [the uniqueness of invariant measures](../library/halmos_measure_theory/assets/lib_uniqueness_invariant_measures.md), applied to the $`\sigma`$-finite invariant measures $`\Lambda`$ and $`\mathrm{vol}_A`$ with $`E_0=R^\kappa`$, $`0<\mathrm{vol}_A(R^\kappa)=1<\infty`$, we get $`\Lambda(Y)=\Lambda(R^\kappa)\mathrm{vol}_A(Y)=v\mathrm{vol}_A(Y)`$ for every Borel $`Y`$.

*Integrals.* By [the integral against an image measure](../library/halmos_measure_theory/assets/lib_integral_image_measure.md) (part 1), $`\int_Gg(\pi(x))\,dx=\int_{A^\kappa}g\,d\Lambda`$. Since $`\Lambda=v\mathrm{vol}_A`$, the right side is $`v\int g\,dy`$: this holds for indicator functions by the formula for $`\Lambda`$, hence for nonnegative simple functions by linearity, and for measurable $`g\ge0`$ by monotone convergence along simple functions increasing to $`g`$. $`\square`$

**Claim 5 (the transfer identity).** For $`a\in A`$ and measurable $`f\colon A^\kappa\to[0,\infty]`$ the identity of the statement holds.

*Proof.* Put $`D_a=\{x\in\mathbb A^\kappa:m(x^{\mathrm H}x-(\beta+\hat a))\in\widehat{\mathcal O}\}`$ and $`Y_a=\{y\in A^\kappa:m_T(y^{\mathrm H}y-(\beta_T+a))\in R\}`$. Both are open (preimages of the open sets $`\widehat{\mathcal O}`$, $`R`$ under continuous maps), hence Borel. We show

```math
D_a\cap(\mathbb A^T)^\kappa=G\cap\pi^{-1}(Y_a). \qquad\text{(2)}
```

Let $`x\in(\mathbb A^T)^\kappa`$ and $`y=m(x^{\mathrm H}x-\beta-\hat a)`$. By Claim 1(a), $`x\in D_a`$ iff $`y_T\in R`$ and $`y\in\mathbb A^T`$. By Claim 1(e) (with $`x^{\mathrm H}x-\beta`$ in place of $`y`$) and (0), $`y_T=m_T(x_T^{\mathrm H}x_T-\beta_T-a)`$, so $`y_T\in R`$ iff $`x_T\in Y_a`$. Also by Claim 1(e), $`y`$ agrees with $`m(x^{\mathrm H}x-\beta)`$ at every $`w\notin T`$, so by Claim 1(c), $`y\in\mathbb A^T`$ iff $`m(x^{\mathrm H}x-\beta)\in\mathbb A^T`$, that is (as $`x\in(\mathbb A^T)^\kappa`$) iff $`x\in G`$. Since $`G\subseteq(\mathbb A^T)^\kappa`$, this proves (2). Therefore the left side of the identity equals

```math
\int\mathbf 1_{D_a\cap(\mathbb A^T)^\kappa}(x)\,f(x_T)\,dx=\int_G\mathbf 1_{Y_a}(x_T)\,f(x_T)\,dx=v\int_{A^\kappa}\mathbf 1_{Y_a}f\,dy=v\int_{Y_a}f\,dy,
```

by Claim 4 applied to the measurable function $`g=\mathbf 1_{Y_a}f`$. $`\square`$

**Claim 6 (the skew parameter).** For $`\Gamma\in A^-`$ put $`\alpha(\Gamma)=\beta-\widehat{\delta^{-1}\Gamma+\beta_T}\in\mathbb A`$, and let

```math
Z=\{(x,\Gamma)\in\mathbb A^\kappa\times A^-:\ m(x^{\mathrm H}x-\alpha(\Gamma))\in\widehat{\mathcal O}\},\qquad Z_x=\{\Gamma:(x,\Gamma)\in Z\},\qquad Z^\Gamma=\{x:(x,\Gamma)\in Z\}.
```

(a) $`\overline{\alpha(\Gamma)}=\alpha(\Gamma)`$ and $`\alpha(\Gamma)_T=-\delta^{-1}\Gamma`$. (b) $`Z`$ is open in $`\mathbb A^\kappa\times A^-`$ and lies in the product of the Borel $`\sigma`$-algebras. (c) Let $`S'=\{\Gamma\in A^-:m_T(\delta^{-1}\Gamma)\in R\}`$. For every $`x\in X_0`$, $`\nu(S')\le\nu(Z_x\cap R^-)`$.

*Proof.* (a) From $`\bar\delta=-\delta`$ we get $`\overline{\delta^{-1}}=(\bar\delta)^{-1}=-\delta^{-1}`$, so for $`\Gamma\in A^-`$, $`\overline{\delta^{-1}\Gamma}=(-\delta^{-1})(-\Gamma)=\delta^{-1}\Gamma`$. Also $`\overline{\beta_T}=(\bar\beta)_T=\beta_T`$ by (0). Hence $`\delta^{-1}\Gamma+\beta_T`$ is self-adjoint, and so is its extension by zero, by (0). With $`\bar\beta=\beta`$ this gives $`\overline{\alpha(\Gamma)}=\alpha(\Gamma)`$. Moreover $`\alpha(\Gamma)_T=\beta_T-(\delta^{-1}\Gamma+\beta_T)=-\delta^{-1}\Gamma`$.
(b) The map $`(x,\Gamma)\mapsto m(x^{\mathrm H}x-\alpha(\Gamma))`$ is continuous (ring operations, the involution, multiplication by $`\delta^{-1}`$ in $`A`$, and the continuous extension by zero), and $`\widehat{\mathcal O}`$ is open. So $`Z`$ is open, and Claim 2 puts it in the product $`\sigma`$-algebra.
(c) Let $`x\in X_0`$ and put $`c_x=\delta\,(x_T^{\mathrm H}x_T)`$. Since $`x_T^{\mathrm H}x_T`$ is self-adjoint and $`\bar\delta=-\delta`$, $`c_x\in A^-`$. As $`\nu`$ is a Haar measure on $`A^-`$, it is translation invariant, so $`\nu(S')=\nu(\{\Gamma\in A^-:\Gamma+c_x\in S'\})`$. We show that every $`\Gamma\in A^-`$ with $`\Gamma+c_x\in S'`$ lies in $`Z_x\cap R^-`$.

The condition $`\Gamma+c_x\in S'`$ reads $`m_T\,\delta^{-1}(\Gamma+\delta x_T^{\mathrm H}x_T)=m_T(x_T^{\mathrm H}x_T+\delta^{-1}\Gamma)\in R`$. Put $`y=m(x^{\mathrm H}x-\alpha(\Gamma))=m(x^{\mathrm H}x-\beta)+m\,\widehat{(\delta^{-1}\Gamma+\beta_T)}`$. Its $`T`$-component is $`m_T(x_T^{\mathrm H}x_T+\delta^{-1}\Gamma)`$ by (0) and (a), which lies in $`R`$. Its components at $`w\notin T`$ are those of $`m(x^{\mathrm H}x-\beta)`$ (Claim 1(e)), and $`m(x^{\mathrm H}x-\beta)\in\mathbb A^T`$ since $`x\in G`$; so $`y\in\mathbb A^T`$ by Claim 1(c). By Claim 1(a), $`y\in\widehat{\mathcal O}`$, that is $`\Gamma\in Z_x`$.

Next we show $`\Gamma\in R`$. **Here we use that $`s`$ is a natural number:** $`sy=y+\dots+y`$ ($`s`$ summands) lies in the additive group $`\widehat{\mathcal O}`$. As $`sm=1`$, $`sy=x^{\mathrm H}x-\alpha(\Gamma)`$. By Claim 3(c), $`x\in\widehat{\mathcal O}^\kappa`$, and $`\widehat{\mathcal O}`$ is a subring stable under the involution, so $`x^{\mathrm H}x\in\widehat{\mathcal O}`$. Hence $`\alpha(\Gamma)=x^{\mathrm H}x-sy\in\widehat{\mathcal O}`$, and by Claim 1(a) and (a), $`-\delta^{-1}\Gamma=\alpha(\Gamma)_T\in R`$. Since $`\delta\in R`$, $`\Gamma=-\delta\cdot(-\delta^{-1}\Gamma)\in R`$. So $`\Gamma\in R^-`$.

Thus $`\{\Gamma:\Gamma+c_x\in S'\}\subseteq Z_x\cap R^-`$, and monotonicity gives $`\nu(S')\le\nu(Z_x\cap R^-)`$. All sets involved are Borel: $`S'`$ and $`R^-`$ are open in $`A^-`$, and $`Z_x`$ is open by (b). $`\square`$

**Claim 7 (the pointwise Gauss bound).** For every $`\Gamma\in A^-`$,

```math
\lambda^+(C_s)\,\mathrm{vol}(\widehat{\mathcal O}^\kappa\cap Z^\Gamma)\le\zeta\,c_E^{\,k}.
```

*Proof.* Put $`\gamma=\alpha(\Gamma)`$; it is self-adjoint by Claim 6(a). Let $`\mu_0`$ be the restriction of $`\mathrm{vol}`$ to $`\widehat{\mathcal O}^\kappa`$, a finite measure since $`\mathrm{vol}(\widehat{\mathcal O}^\kappa)=c_E^{\,k}<\infty`$, and put $`h(z)=\int\psi_f(\tfrac12z(x^{\mathrm H}x-\gamma))\,d\mu_0(x)`$ for $`z\in\mathbb A^+`$. [Fourier inversion over the scaled codifferent](grh_enorm_integral_codifferent.md) applies with $`M=s\in\mathbb N`$, $`m`$, $`\beta=\gamma`$ and $`\mu=\mu_0`$. Its hypotheses are $`sm=1`$, $`\bar\gamma=\gamma`$, $`\lambda^+(C_s)<\infty`$ and finiteness of $`\mu_0`$, and all of them hold. It gives

```math
\Bigl|\int_{C_s}h\,d\lambda^+\Bigr|=\lambda^+(C_s)\,\mu_0\{x:m(x^{\mathrm H}x-\gamma)\in\widehat{\mathcal O}\}=\lambda^+(C_s)\mathrm{vol}(\widehat{\mathcal O}^\kappa\cap Z^\Gamma).
```

The modulus of a Bochner integral is at most the integral of the modulus (if $`h`$ is not integrable on $`C_s`$, the Bochner integral is $`0`$ by convention and the bound is trivial). Enlarging the domain of a nonnegative integral from $`C_s`$ to $`\mathbb A^+`$ can only increase it. Hence

```math
\lambda^+(C_s)\mathrm{vol}(\widehat{\mathcal O}^\kappa\cap Z^\Gamma)\le\int_{C_s}|h|\,d\lambda^+\le\int_{\mathbb A^+}|h(b)|\,db\le\zeta\,c_E^{\,k},
```

where the last step is [the integrated Gauss sum bound](grh_lintegral_gauss_sum_le_ideal_zeta.md) with $`n=\kappa`$ and $`\Gamma`$ replaced by $`\gamma`$. Its hypotheses $`\zeta\le2`$ and $`2(\mu+1)\le k=|\kappa|`$ are those of the statement. Its inner integral is exactly $`h(b)`$, since $`\mu_0`$ is $`\mathrm{vol}`$ restricted to $`\widehat{\mathcal O}^\kappa`$. $`\square`$

**Claim 8 (the volume bound).** $`\lambda^+(C_s)\bigl(\nu(S')\,v\bigr)\le\zeta\,c_E^{\,k}`$.

*Proof.* The function $`(x,\Gamma)\mapsto\mathbf 1_Z(x,\Gamma)\mathbf 1_{\widehat{\mathcal O}^\kappa}(x)\mathbf 1_{R^-}(\Gamma)`$ is measurable for the product $`\sigma`$-algebra by Claim 6(b). The measures $`\mathrm{vol}`$ on $`\mathbb A^\kappa`$ and $`\nu`$ on $`A^-`$ are $`\sigma`$-finite; for $`\nu`$, the cosets of the open subgroup $`R^-`$ of the second countable space $`A^-`$ are countably many (as in Claim 4) and have measure $`1`$ by (1). By [Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md), $`x\mapsto\nu(Z_x\cap R^-)`$ is measurable and

```math
\int_{\widehat{\mathcal O}^\kappa}\nu(Z_x\cap R^-)\,dx=\int_{R^-}\mathrm{vol}(\widehat{\mathcal O}^\kappa\cap Z^\Gamma)\,d\nu(\Gamma). \qquad\text{(3)}
```

Now we compute, in $`[0,\infty]`$. Since $`v=\mathrm{vol}(X_0)`$ with $`X_0`$ open, $`\nu(S')\,v=\int_{X_0}\nu(S')\,dx`$. By Claim 6(c) and $`X_0\subseteq\widehat{\mathcal O}^\kappa`$ (Claim 3(c)),

```math
\nu(S')\,v\le\int_{X_0}\nu(Z_x\cap R^-)\,dx\le\int_{\widehat{\mathcal O}^\kappa}\nu(Z_x\cap R^-)\,dx=\int_{R^-}\mathrm{vol}(\widehat{\mathcal O}^\kappa\cap Z^\Gamma)\,d\nu(\Gamma),
```

using (3) in the last step. Multiplying by $`\lambda^+(C_s)\in[0,\infty)`$ is monotone and may be moved inside the integral of a nonnegative measurable function. Claim 7 then gives

```math
\lambda^+(C_s)\bigl(\nu(S')\,v\bigr)\le\int_{R^-}\lambda^+(C_s)\mathrm{vol}(\widehat{\mathcal O}^\kappa\cap Z^\Gamma)\,d\nu(\Gamma)\le\int_{R^-}\zeta\,c_E^{\,k}\,d\nu=\zeta\,c_E^{\,k}\,\nu(R^-)=\zeta\,c_E^{\,k},
```

by (1). $`\square`$

**Conclusion.** Take $`v=\mathrm{vol}(X_0)`$; it is finite by Claim 3(c). Claim 8 is the asserted inequality, because $`S'=\{\Gamma\in A^-:m_T(\delta^{-1}\Gamma)\in R\}`$, $`\nu=\mathrm{vol}_{A^-}`$, $`\lambda^+(C_s)=\mathrm{vol}(C_s)`$, $`\zeta=\zeta_{\widehat{\mathcal O}_E}(\mu)`$ and $`c_E=\mathrm{vol}_{\widehat{\mathcal O}}(E)`$. Claim 5 is the transfer identity for every $`a\in A`$ and every measurable $`f`$. $`\blacksquare`$

*Remark (why $`s\in\mathbb N`$ matters).* Integrality of $`s`$ is used once, in Claim 6(c): it gives $`sy\in\widehat{\mathcal O}`$ for $`y\in\widehat{\mathcal O}`$, which confines the skew parameter $`\Gamma`$ to $`R`$. Then $`\nu(R^-)=1`$ bounds the $`\Gamma`$-integral in Claim 8. The same integrality is a hypothesis of [Fourier inversion over the scaled codifferent](grh_enorm_integral_codifferent.md), used in Claim 7.

## Formalization

```lean
-- section variables: {κ : Type} [Fintype κ] {s μ : ℕ}
lemma IntegralPlace.mass_near_quadric_off_places_le {E} [Field E] [CMType E] [WeilData E] {m β :
  𝔸f E} [n : Fact (volume (SetLike.coe (codifferent E s)) < ∞)] (u : s * m = 1) (hβ : star β =
  β) {T} [Finset.StarStable T] [P : IntegralPlace (LocProd T)] (hμ : idealZeta (Ô E) μ ≤ 2)
  (hd : 2 * (μ + 1) ≤ card κ) : ∃ v ≠ ∞, volume (SetLike.coe (codifferent E s)) *
  (P.skewMeasure {Γ | evalPlaces T m * (skewUnit⁻¹.1 * Γ) ∈ R} * v) ≤ idealZeta (Ô E) μ * volÔ E ^
  card κ ∧ ∀ a f, Measurable f → ∫⁻ x in {x | m * (star x ⬝ᵥ x - (β + adeleOfLocal T a)) ∈ Ô E},
  (intVectors (integralOff T) κ).carrier.indicator (f <| evalPlaces T ∘ ·) x =
  v * ∫⁻ y in {y | evalPlaces T m * (star y ⬝ᵥ y - (evalPlaces T β + a)) ∈ R}, f y
```
