---
type: lemma
title: "A chart extension preserves divisibility by invariant combinations in B_dR^+"
status: draft
source:
  kind: note
depends_on: [lib_bdr_plus_complete_dvr, lib_ker_theta_generated_by_xi]
uses_definitions: [lib_ainf, lib_amax_bmax, grh_the_prime, grh_over_gp, grh_lift_chart, grh_is_chart_of, grh_bd_r_plus_2, grh_extend_to_b_plus, grh_chart_s, grh_chart_z, grh_fixes_theta_z, grh_fixes_lambda, grh_bicommutant, lib_fontaine_theta, lib_bdr_plus]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.IsChartOf.dvd_extendToBPlus"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "26-49"
---

## Statement

Let $`p`$ be [the fixed prime](../definitions/grh_the_prime.md), $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$ via $`j\colon\Gamma\to G_p`$. Let $`c`$ be a [chart](../definitions/grh_lift_chart.md), with image ring $`S\subseteq A_{\inf}`$ of its power series map, and assume that $`c`$ is a [chart](../definitions/grh_is_chart_of.md) for $`j`$. Let $`K_\Gamma=\overline{\mathbb Q}_p^{\,j(\Gamma)}`$ be the fixed field of $`j(\Gamma)`$. Let $`\iota`$ be a finite index set, $`a\colon\iota\to\overline{\mathbb Q}_p`$ with $`a_l\in K_\Gamma`$ for every $`l`$, $`f`$ an $`S`$-linear endomorphism of the [period ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) $`A_{\inf}`$, and $`y\colon\iota\to B^+`$ a family in the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B^+`$. Then, in the [positive de Rham period ring](../definitions/grh_bd_r_plus_2.md) $`B_{\mathrm{dR}}^+`$,

```math
\sum_{l\in\iota}a_l\,y_l\ \Bigm|\ \sum_{l\in\iota}a_l\,\widehat f(y_l),
```

where $`\widehat f\colon B^+\to B^+`$ is the [chosen extension](../definitions/grh_extend_to_b_plus.md) of $`f`$ attached to $`c`$, and $`a_l`$ and the elements of $`B^+`$ are viewed in $`B_{\mathrm{dR}}^+`$ through the canonical maps.

## Proof

**Notation.** Let $`r\ge1`$ be the positive integer of the chart, and write $`\mathcal O=W(\mathbb F_{p^r})`$ for its coefficient ring, $`\iota_r\colon\mathcal O\to A_{\inf}`$ for its structure map, and $`\alpha\colon\mathcal O[[X]]\to A_{\inf}`$ for the chart's $`\mathcal O`$-algebra map. Put $`z=\alpha(X)`$ (the [image of the variable](../definitions/grh_chart_z.md)) and $`S=\alpha(\mathcal O[[X]])`$ (the [image ring](../definitions/grh_chart_s.md)). Let $`A(X)\in\mathcal O[[X]]^\times`$ and $`e\in\mathbb N`$ be the chart's unit and exponent, and put $`E=\alpha(X^eA(X)+p)\in S`$. By the chart axioms, $`E=v\xi`$ for some $`v\in A_{\inf}^\times`$.

Let $`\beta\colon A_{\inf}\to B^+`$ be the structure map and $`I\subseteq B^+`$ the image of $`A_{\max}`$. Let $`\kappa\colon B^+\to B_{\mathrm{dR}}^+`$ be the completion map, and let $`\lambda\colon\overline{\mathbb Q}_p\to B_{\mathrm{dR}}^+`$ be the canonical embedding. It is a $`\mathbb Q_p`$-algebra homomorphism and satisfies $`\theta\circ\lambda=(\overline{\mathbb Q}_p\subseteq C_p)`$ ([the ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$). We also write $`\theta`$ for [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`A_{\inf}\to\mathcal O_C`$, for its extension $`B^+\to C_p`$, and for its extension $`B_{\mathrm{dR}}^+\to C_p`$; these satisfy $`\theta\circ\beta=\theta`$ and $`\theta\circ\kappa=\theta`$. The images of $`\xi`$ in $`B^+`$ and $`B_{\mathrm{dR}}^+`$ are again written $`\xi`$. The two sums in the statement are

```math
x=\sum_{l\in\iota}\lambda(a_l)\,\kappa(y_l),\qquad x'=\sum_{l\in\iota}\lambda(a_l)\,\kappa(\widehat f(y_l)).
```

Call an $`S`$-linear endomorphism $`G`$ of $`B^+`$ *admissible* if $`G(I)\subseteq I`$. The [bicommutant](../definitions/grh_bicommutant.md) $`S_B`$ consists of the $`y\in B^+`$ with $`G(yu)=yG(u)`$ for every admissible $`G`$ and every $`u\in B^+`$.

Standing facts:

- (F1) $`B_{\mathrm{dR}}^+`$ is a discrete valuation ring. Its maximal ideal is $`\ker(\theta\colon B_{\mathrm{dR}}^+\to C_p)=\xi B_{\mathrm{dR}}^+`$. This is $`B_{\mathrm{dR}}^+`$ [is a complete DVR](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md), transported along the identification recorded in the definition of $`B_{\mathrm{dR}}^+`$ [↗](../definitions/grh_bd_r_plus_2.md).
- (F2) $`\theta(\xi)=0`$ in $`\mathcal O_C`$, by $`\ker\theta=\xi A_{\inf}`$ [↗](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md).
- (F3) Let $`R`$ be a ring that is $`p`$-adically separated ($`\bigcap_{k\ge1}p^kR=0`$). Then there is at most one unital ring homomorphism $`\mathbb Z_p\to R`$. Indeed, let $`\phi,\psi\colon\mathbb Z_p\to R`$ be unital ring homomorphisms, let $`b\in\mathbb Z_p`$ and $`k\ge1`$, and pick $`m\in\mathbb Z`$ with $`b-m\in p^k\mathbb Z_p`$. Then $`\phi(b)-m\in p^kR`$ and $`\psi(b)-m\in p^kR`$, so $`\phi(b)-\psi(b)\in p^kR`$ for every $`k\ge1`$, hence $`\phi(b)=\psi(b)`$. In particular, for $`R=\mathcal O_C`$, every unital ring homomorphism $`\mathbb Z_p\to\mathcal O_C`$ coincides with the inclusion $`\mathbb Z_p\hookrightarrow\mathcal O_C`$.

**Claim 1 (the bicommutant).** $`S_B`$ is a $`\mathbb Q_p`$-subalgebra of $`B^+`$ and contains $`\beta(s)`$ for every $`s\in S`$. Moreover, for every $`y\in S_B`$ and $`u\in B^+`$,

```math
\widehat f(yu)=y\,\widehat f(u).
```

*Proof.* Let $`G`$ be admissible. For $`s\in S`$ we have $`G(\beta(s)u)=G(s\cdot u)=s\cdot G(u)=\beta(s)G(u)`$ by $`S`$-linearity, so $`\beta(s)\in S_B`$. The maps $`\mathcal O\to A_{\inf}\to B^+`$ are $`\mathbb Z_p`$-algebra maps and $`\mathbb Z_p\to\mathcal O\to S`$, so $`G`$ is $`\mathbb Z_p`$-linear. Since $`p`$ is invertible in $`B^+`$, $`p^kG(p^{-k}u)=G(u)`$ gives $`G(p^{-k}u)=p^{-k}G(u)`$. Hence $`G`$ is $`\mathbb Q_p`$-linear. So for $`y\in S_B`$ and $`q\in\mathbb Q_p`$ we get $`G(qyu)=qG(yu)=qyG(u)`$, that is, $`qy\in S_B`$. Clearly $`1\in S_B`$, and $`S_B`$ is closed under sums and products. Finally, $`\widehat f`$ is $`S`$-linear and maps $`I`$ into $`I`$ by the definition of the [chosen extension](../definitions/grh_extend_to_b_plus.md). So $`\widehat f`$ is admissible, which gives the displayed identity. $`\square`$

**Claim 2.** Let $`w\in B^+`$ and $`n\ge0`$. Then $`\xi^n\mid\kappa(w)`$ in $`B_{\mathrm{dR}}^+`$ if and only if $`\xi^n\mid w`$ in $`B^+`$.

*Proof.* If $`n=0`$, then $`\xi^0=1`$, so both divisibilities hold automatically. Assume now that $`n\ge1`$. The converse direction follows by applying the ring homomorphism $`\kappa`$. For the forward direction, $`B_{\mathrm{dR}}^+=\varprojlim_{m\ge1}B^+/(\xi)^m`$ by the definition of $`B_{\mathrm{dR}}^+`$ [↗](../definitions/grh_bd_r_plus_2.md). Let $`\pi_n\colon B_{\mathrm{dR}}^+\to B^+/\xi^nB^+`$ be the $`n`$th projection, a ring homomorphism with $`\pi_n\circ\kappa`$ equal to reduction modulo $`\xi^nB^+`$. If $`\kappa(w)=\xi^nb`$ with $`b\in B_{\mathrm{dR}}^+`$, then $`w\bmod\xi^nB^+=\pi_n(\kappa(w))=\pi_n(\xi)^n\pi_n(b)=0`$, because $`\pi_n(\xi)=\pi_n(\kappa(\xi))`$ is the class of $`\xi`$ modulo $`\xi^nB^+`$, so $`\pi_n(\xi)^n=0`$. Hence $`w\in\xi^nB^+`$. $`\square`$

**Claim 3 (Galois step).** Put $`K=\theta(S_B)\subseteq C_p`$. Then $`a_l\in K`$ for every $`l\in\iota`$.

*Proof.* (a) By (F3), applied to $`\mathbb Z_p\to A_{\inf}\to\mathcal O_C`$, the map $`\theta\colon B^+\to C_p`$ restricts to the inclusion on $`\mathbb Z_p`$. Since $`p`$ is invertible, $`\theta`$ is a $`\mathbb Q_p`$-algebra homomorphism, so $`K`$ is a $`\mathbb Q_p`$-subalgebra of $`C_p`$ by Claim 1. An element of $`C_p`$ that is algebraic over $`\mathbb Q_p`$ lies in $`\overline{\mathbb Q}_p`$, because its minimal polynomial splits over the algebraically closed field $`\overline{\mathbb Q}_p\subseteq C_p`$. Put $`L=K\cap\overline{\mathbb Q}_p`$, a $`\mathbb Q_p`$-subalgebra of $`\overline{\mathbb Q}_p`$. For $`0\ne c\in L`$, $`c`$ is algebraic over $`\mathbb Q_p`$, so $`c^{-1}\in\mathbb Q_p[c]\subseteq L`$. Thus $`L`$ is a field.

(b) *Coefficients.* $`\mathbb F_{p^r}=\{u\in\mathcal O^\flat:u^{p^r}=u\}`$ is a finite field. It is closed under sums and products because Frobenius is additive, a nonzero $`u`$ has inverse $`u^{p^r-2}`$, and it has at most $`p^r`$ elements because $`\mathcal O^\flat`$ is a domain. Let $`d=[\mathbb F_{p^r}:\mathbb F_p]`$. Then $`\mathcal O`$ is a complete discrete valuation ring with uniformizer $`p`$ and residue field $`\mathbb F_{p^r}`$ (Serre, *Local Fields*, Ch. II, §§5–6). Choose $`w_1,\dots,w_d\in\mathcal O`$ lifting an $`\mathbb F_p`$-basis of $`\mathcal O/p\mathcal O`$. Every $`w\in\mathcal O`$ is $`\sum_im_i^{(0)}w_i+pw^{(1)}`$ with $`m_i^{(0)}\in\mathbb Z`$. Iterating on $`w^{(1)},w^{(2)},\dots`$ and using completeness gives $`w=\sum_ic_iw_i`$ with $`c_i=\sum_kp^km_i^{(k)}\in\mathbb Z_p`$. So $`\mathcal O`$ is a finitely generated $`\mathbb Z_p`$-module, and every $`w\in\mathcal O`$ is integral over $`\mathbb Z_p`$ (Atiyah and Macdonald, *Introduction to Commutative Algebra*, Prop. 5.1). The ring homomorphism $`\theta\circ\iota_r`$ restricts to the inclusion on $`\mathbb Z_p`$ by (F3). Hence $`\theta(\iota_r(w))`$ satisfies a monic polynomial over $`\mathbb Z_p`$ and lies in $`\overline{\mathbb Q}_p`$. Also $`\iota_r(w)=\alpha(w)\in S`$, so $`\beta(\iota_r(w))\in S_B`$ by Claim 1 and $`\theta(\iota_r(w))\in K`$. Thus $`\theta(\iota_r(\mathcal O))\subseteq L`$.

The map $`\theta\circ\iota_r\colon\mathcal O\to\mathcal O_C`$ is injective. Its kernel is a prime ideal of the discrete valuation ring $`\mathcal O`$, because $`\mathcal O_C`$ is a domain. So the kernel is $`0`$ or $`p\mathcal O`$, and it is not $`p\mathcal O`$ because $`\theta(\iota_r(p))=p\ne0`$.

(c) *The element $`\pi=\theta(z)`$ lies in $`L`$.* Put $`P=X^eA(X)+p\in\mathcal O[[X]]`$. For $`i< e`$ its coefficient of $`X^i`$ lies in $`p\mathcal O`$. Its coefficient of $`X^e`$ is $`A(0)`$ (or $`A(0)+p`$ if $`e=0`$), a unit because $`A`$ is a unit. By the Weierstrass division theorem over the complete local ring $`\mathcal O`$ (Lang, *Algebra*, Ch. IV, Thm. 9.1), there are $`q\in\mathcal O[[X]]`$ and $`h=\sum_{i< e}h_iX^i\in\mathcal O[X]`$ with $`X^e=qP+h`$. Applying the $`\mathcal O`$-algebra map $`\alpha`$ gives

```math
z^e=\alpha(q)\,E+\sum_{i< e}\iota_r(h_i)\,z^i .
```

By (F2), $`\theta(E)=\theta(v)\theta(\xi)=0`$, so $`\pi^e=\sum_{i< e}\theta(\iota_r(h_i))\pi^i`$ in $`\mathcal O_C`$. If $`e=0`$ this reads $`1=0`$, which is impossible, so $`e\ge1`$. Then $`\pi`$ is a root of a monic polynomial of degree $`e`$ whose coefficients lie in $`\overline{\mathbb Q}_p`$ by (b). So $`\pi`$ is algebraic over $`\mathbb Q_p`$, and $`\pi\in\overline{\mathbb Q}_p`$. Since $`z\in S`$, Claim 1 gives $`\pi=\theta(\beta(z))\in K`$. Thus $`\pi\in L`$.

(d) *Elements fixing $`L`$ fix $`a_l`$.* Let $`g\in G_p`$ fix $`L`$ pointwise, acting on $`C_p`$ by continuity. The group $`G_p`$ acts on $`\mathcal O^\flat`$ by ring automorphisms. These preserve $`\mathbb F_{p^r}`$, which is defined by an equation, and $`G_p`$ acts on $`A_{\inf}=W(\mathcal O^\flat)`$ through $`W`$. By functoriality of $`W`$, for $`w\in\mathcal O`$ we have $`g\cdot\iota_r(w)=\iota_r(w^g)`$ with $`w^g=W(g|_{\mathbb F_{p^r}})(w)\in\mathcal O`$. Since $`\theta`$ is $`G_p`$-equivariant and $`\theta(\iota_r(w))\in L`$ by (b), we get $`\theta(\iota_r(w^g))=g\cdot\theta(\iota_r(w))=\theta(\iota_r(w))`$. The injectivity in (b) then gives $`w^g=w`$, that is, $`g\cdot\iota_r(w)=\iota_r(w)`$. So $`g`$ [fixes](../definitions/grh_fixes_lambda.md) $`W(\mathbb F_{p^r})`$. By (c) it also fixes $`\theta(z)`$. Hence $`g`$ [fixes](../definitions/grh_fixes_theta_z.md) $`W(\mathbb F_{p^r})`$ and $`\theta(z)`$. Because $`c`$ is a [chart](../definitions/grh_is_chart_of.md) for $`j`$, $`g=j(\gamma)`$ for some $`\gamma\in\Gamma`$. Since $`a_l\in K_\Gamma`$, $`g(a_l)=a_l`$.

(e) *Conclusion.* Suppose $`a_l\notin L`$. As $`a_l`$ is algebraic over $`L`$, its minimal polynomial over $`L`$ has degree at least $`2`$. The polynomial is separable (characteristic $`0`$), so it has a root $`b\ne a_l`$ in $`\overline{\mathbb Q}_p`$. The $`L`$-embedding $`L(a_l)\to\overline{\mathbb Q}_p`$ with $`a_l\mapsto b`$ extends to an $`L`$-embedding $`\sigma\colon\overline{\mathbb Q}_p\to\overline{\mathbb Q}_p`$ (Lang, *Algebra*, Ch. V, Thm. 2.8). Since $`\overline{\mathbb Q}_p`$ is algebraic over $`L`$, $`\sigma`$ is an automorphism (Lang, *Algebra*, Ch. V, Lemma 2.1). Then $`\sigma\in G_p`$ fixes $`L`$ pointwise and moves $`a_l`$, contradicting (d). Hence $`a_l\in L\subseteq K`$. $`\square`$

**Claim 4 (approximation of $`a_l`$ from $`S_B`$).** For every $`n\ge0`$ and $`l\in\iota`$ there is $`t\in S_B`$ with $`\xi^n\mid\kappa(t)-\lambda(a_l)`$ in $`B_{\mathrm{dR}}^+`$.

*Proof.* Fix $`l`$ and write $`a=a_l`$, $`\hat a=\lambda(a)`$. By Claim 3 there is $`t_0\in S_B`$ with $`\theta(t_0)=a`$. Then $`\theta(\kappa(t_0)-\hat a)=a-a=0`$, so $`\xi\mid\kappa(t_0)-\hat a`$ by (F1). Let $`\mu\in\mathbb Q_p[X]`$ be the minimal polynomial of $`a`$. In characteristic $`0`$ it is separable, so $`\gcd(\mu,\mu')=1`$, and there are $`u,h\in\mathbb Q_p[X]`$ with $`u\mu+h\mu'=1`$. Since $`\lambda`$ is a $`\mathbb Q_p`$-algebra map, $`\mu(\hat a)=0`$ and $`h(\hat a)\mu'(\hat a)=1`$. Put $`F=X-h\mu\in\mathbb Q_p[X]`$ and $`t_{k+1}=F(t_k)`$. Then $`t_k\in S_B`$ for all $`k`$, because $`S_B`$ is a $`\mathbb Q_p`$-subalgebra (Claim 1).

We show $`\xi^{2^k}\mid\kappa(t_k)-\hat a`$ by induction on $`k`$; the case $`k=0`$ is done. Let $`\delta=\kappa(t_k)-\hat a`$. In any commutative ring, the binomial expansion of a polynomial gives $`F(\hat a+\delta)=F(\hat a)+F'(\hat a)\delta+\delta^2H`$ for some $`H`$. Here $`F(\hat a)=\hat a-h(\hat a)\mu(\hat a)=\hat a`$ and $`F'(\hat a)=1-h'(\hat a)\mu(\hat a)-h(\hat a)\mu'(\hat a)=0`$. As $`\kappa`$ is a $`\mathbb Q_p`$-algebra map, $`\kappa(t_{k+1})=F(\kappa(t_k))`$. Hence $`\kappa(t_{k+1})-\hat a=\delta^2H`$, which is divisible by $`\xi^{2^{k+1}}`$. Finally $`n<2^n`$, so $`t=t_n`$ works. $`\square`$

**Claim 5.** Fix $`n\ge0`$ and, for each $`l`$, an element $`t_l\in S_B`$ as in Claim 4 for this $`n`$. Then for every family $`w\colon\iota\to B^+`$,

```math
\beta(E)^n\ \Bigm|\ \sum_lt_lw_l\ \text{ in }B^+\quad\Longleftrightarrow\quad\xi^n\ \Bigm|\ \sum_l\lambda(a_l)\,\kappa(w_l)\ \text{ in }B_{\mathrm{dR}}^+ .
```

*Proof.* Put $`s=\sum_lt_lw_l`$. Since $`\beta(E)^n=\beta(v)^n\xi^n`$ with $`\beta(v)`$ a unit, $`\beta(E)^n\mid s`$ if and only if $`\xi^n\mid s`$ in $`B^+`$. By Claim 2 this holds if and only if $`\xi^n\mid\kappa(s)`$ in $`B_{\mathrm{dR}}^+`$. Moreover $`\kappa(s)-\sum_l\lambda(a_l)\kappa(w_l)=\sum_l(\kappa(t_l)-\lambda(a_l))\kappa(w_l)\in\xi^nB_{\mathrm{dR}}^+`$ by the choice of the $`t_l`$. So $`\xi^n\mid\kappa(s)`$ if and only if $`\xi^n\mid\sum_l\lambda(a_l)\kappa(w_l)`$. $`\square`$

**Conclusion.** First we show: for every $`n\ge0`$, if $`\xi^n\mid x`$ then $`\xi^n\mid x'`$. Fix $`n`$, choose $`t_l`$ as in Claim 5, and assume $`\xi^n\mid x`$. Claim 5 with $`w=y`$ gives $`h\in B^+`$ with $`\sum_lt_ly_l=\beta(E)^nh`$. Now $`\widehat f`$ is additive, each $`t_l\in S_B`$, and $`\beta(E)^n\in S_B`$ (Claim 1, as $`E\in S`$). So by Claim 1,

```math
\sum_lt_l\,\widehat f(y_l)=\widehat f\Bigl(\sum_lt_ly_l\Bigr)=\widehat f\bigl(\beta(E)^nh\bigr)=\beta(E)^n\,\widehat f(h).
```

Thus $`\beta(E)^n\mid\sum_lt_l\widehat f(y_l)`$, and Claim 5 with $`w=\widehat f\circ y`$ gives $`\xi^n\mid x'`$.

Now use (F1). If $`x=0`$, then $`\xi^n\mid x'`$ for every $`n`$. In a discrete valuation ring, $`\bigcap_n\xi^nB_{\mathrm{dR}}^+=0`$, so $`x'=0`$ and $`x\mid x'`$. If $`x\ne0`$, write $`x=\xi^nu`$ with $`u`$ a unit. Then $`\xi^n\mid x'`$, say $`x'=\xi^nb`$, and $`x'=x\,(u^{-1}b)`$. In both cases $`x\mid x'`$ in $`B_{\mathrm{dR}}^+`$. $`\blacksquare`$

## Formalization

```lean
lemma Lift.Chart.IsChartOf.dvd_extendToBPlus (hc : c.IsChartOf 𝒥.toGp) {ι} [Fintype ι] (a : ι →
  _) (ha : ∀ l, a l ∈ localFieldOf Γ) f (y : ι → _) : ∑ l, a l * algebraMap _ BdRPlus (y l) ∣ ∑ l,
  (a l : BdRPlus) * c.extendToBPlus f (y l) :=
```
