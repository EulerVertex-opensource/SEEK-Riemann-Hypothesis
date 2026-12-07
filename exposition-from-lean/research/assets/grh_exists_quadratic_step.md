---
type: lemma
title: "A quadratic step split above a given integer"
status: draft
source:
  kind: note
depends_on: [grh_exists_i_c0, grh_dvd_different_ideal_of_mem_sq, grh_is_step_step_field, lib_dirichlet_primes_in_progressions, lib_fermat_two_squares, lib_decomposition_inertia_algebraic_closure, grh_exists_nat_cast_mem]
uses_definitions: [grh_embedded_number_field, grh_stably_unram, grh_symmetrise, grh_step_field, grh_idele_char, grh_is_step, grh_cm_conj, grh_conj_gal_2, grh_closure_place, grh_fin_place, grh_inertia_above, grh_inertia_group, grh_is_place_over_2, grh_quad_field_2, grh_to_hom]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_quadratic_step"
  module: "Lib.GaloisRep.Main.AttachedDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AttachedDeterminant.lean"
  lines: "124-194"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, and assume that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Write $`G_E=\mathrm{Gal}(\Omega/E)`$, and for a finite place $`x`$ of $`E`$ write $`q_x`$ for its residue-field cardinality and $`\bar x`$ for its complex conjugate. For a valuation subring $`A`$ of $`\Omega`$ write $`D_A`$ and $`I_A`$ for its decomposition and inertia groups in $`G_E`$; $`A`$ lies over $`x`$ if its maximal ideal contracts to the prime ideal of $`x`$ in $`\mathcal O_E`$. Let $`n\in\mathbb N`$ with $`n\ne0`$.

Then there is a continuous homomorphism $`\chi\colon G_E\to\mathbb Q/\mathbb Z`$ (discrete target) with the following property. Put $`U=\ker\chi^{\mathrm{sym}}`$, the kernel of the [symmetrisation](../definitions/grh_symmetrise.md) of $`\chi`$, let $`E'=\Omega^{U}`$ be the [step field](../definitions/grh_step_field.md) of $`\chi`$, and put $`N=U\cap\ker\chi`$. There exist $`D\in\mathbb N`$ with $`D\equiv3\pmod4`$ and a $`\mathbb Q(\sqrt{-D})`$-algebra structure on $`E'`$, where $`\mathbb Q(\sqrt{-D})=\mathbb Q(i\sqrt D)\subset\mathbb C`$, such that all four assertions hold.

1. $`(E',\chi_{\mathbb A})`$ is a [step](../definitions/grh_is_step.md) over $`E`$, where $`\chi_{\mathbb A}`$ is the [finite idele character attached](../definitions/grh_idele_char.md) to $`\chi`$.
2. There is $`m\in\mathbb N`$ such that, for every subgroup $`H\le G_E`$ containing the inertia group $`I_A`$ of every valuation subring $`A`$ of $`\Omega`$ lying over a finite place $`x`$ of $`E`$ with $`n\notin x`$ and $`q_x\le m`$, every $`g\in G_E`$ admits some $`h\in H`$ with $`gh\in N`$.
3. For every finite place $`u`$ of $`E'`$ with $`n\in u`$, the place $`u_0`$ of $`\mathbb Q(\sqrt{-D})`$ below $`u`$ (through the chosen algebra structure) has the following property: there is $`b\in\mathbb Z`$ such that $`x_b=\tfrac{1+\sqrt{-D}}2-b`$ lies in $`u_0`$ and $`x_b`$ and its complex conjugate $`\bar x_b`$ are coprime in the ring of integers of $`\mathbb Q(\sqrt{-D})`$.
4. For every valuation subring $`A`$ of $`\Omega`$ and every finite place $`w`$ of $`E`$ such that $`A`$ lies over $`w`$ and $`n\in w`$: $`D_A\le U`$, $`I_A\le N`$, and, if $`\bar w\ne w`$, also $`D_A\le N`$.

## Proof

Throughout, $`\bar z`$ denotes CM conjugation on $`E`$ (it preserves $`\mathcal O_E`$ and maps a prime ideal $`w`$ to the prime ideal $`\bar w`$), $`\mathsf c\in\mathrm{Gal}(\Omega/\mathbb Q)`$ is the [fixed complex conjugation](../definitions/grh_cm_conj.md), and $`g^{\mathsf c}=\mathsf cg\mathsf c`$. For a finite place $`w`$ of $`E`$ we write $`v_w`$ for its normalized valuation on $`E`$ and $`\mathrm N(w)=q_w`$. Ideal membership of an integer means membership of its image.

**Claim 0 ($`\mathsf c`$ on $`E`$).** For $`z\in E`$, $`\mathsf c(z)=\bar z`$. In particular $`\mathsf c(E)=E`$, $`\mathsf c`$ normalizes $`G_E`$, and $`g^{\mathsf c}\in G_E`$ for $`g\in G_E`$.

*Proof.* Let $`j\colon\Omega\to\mathbb C`$ be an embedding with $`j\circ\mathsf c=\overline{(\cdot)}\circ j`$. Write $`E=E^+(\sqrt\delta)`$ with $`E^+`$ the totally real subfield and $`\delta\in E^+`$ totally negative; CM conjugation is the $`E^+`$-automorphism $`\sqrt\delta\mapsto-\sqrt\delta`$. Under $`j`$, $`j(E^+)\subseteq\mathbb R`$ is fixed by complex conjugation, and $`j(\sqrt\delta)^2=j(\delta)<0`$, so $`j(\sqrt\delta)`$ is purely imaginary and $`\overline{j(\sqrt\delta)}=-j(\sqrt\delta)=j(-\sqrt\delta)`$. Hence $`\overline{j(z)}=j(\bar z)`$ for all $`z\in E`$, that is, $`j(\mathsf cz)=j(\bar z)`$, and $`j`$ is injective. $`\square`$

**Claim 1 (lying over).** Let $`A`$ be a valuation subring of $`\Omega`$ lying over the finite place $`w`$ of $`E`$, with maximal ideal $`\mathfrak m_A`$. Then $`\mathcal O_E\subseteq A`$; every $`s\in\mathcal O_E\setminus w`$ is a unit of $`A`$; and for $`z\in E^\times`$ one has $`z\in A`$ if and only if $`v_w(z)\ge0`$.

*Proof.* Elements of $`\mathcal O_E`$ are integral over $`\mathbb Z\subseteq A`$, and valuation rings are integrally closed, so $`\mathcal O_E\subseteq A`$. If $`s\in\mathcal O_E\setminus w`$ then $`s\notin\mathfrak m_A`$ since $`\mathfrak m_A\cap\mathcal O_E=w`$; so $`s\in A^\times`$. Hence the localization $`(\mathcal O_E)_w`$, which consists of the $`z`$ with $`v_w(z)\ge0`$, lies in $`A`$. Conversely let $`v_w(z)=-m<0`$. Choose $`\pi\in w\setminus w^2`$; then $`z=\pi^{-m}\epsilon`$ with $`\epsilon\in(\mathcal O_E)_w^\times\subseteq A^\times`$. Since $`\pi\in\mathfrak m_A`$, $`\pi^{-1}\notin A`$, so $`\pi^{-m}\notin A`$ (otherwise $`\pi^{-1}=\pi^{-m}\pi^{m-1}\in A`$), and therefore $`z\notin A`$. $`\square`$

**Step 1 (arithmetic choices).** Put $`k=\mathrm N\bigl((4)\bigr)`$, the absolute norm of the ideal $`4\mathcal O_E`$, a positive integer, and $`R=4n(2n)^k\ge1`$. Write $`R=2^j\beta`$ with $`\beta`$ odd, and set $`C=1+2\beta+8\beta^2`$. Then $`C`$ is odd and $`C\equiv1\pmod\beta`$, so $`\gcd(C,R)=1`$. Let $`\Delta\ge1`$ be the absolute norm of the different $`\mathfrak D_E`$ of $`\mathcal O_E/\mathbb Z`$. Let $`C'`$ be an inverse of $`C`$ modulo $`R`$. By [Dirichlet's theorem](../library/davenport_multiplicative_number_theory/assets/lib_dirichlet_primes_in_progressions.md) applied to the class $`-C'`$ (coprime to $`R`$) there is a prime $`q>Cn\Delta`$ with $`q\equiv-C'\pmod R`$. Put $`D=Cq`$. Then $`D+1\equiv C(-C')+1\equiv0\pmod R`$, so $`R\mid D+1`$. Since $`q>Cn\Delta`$ and $`C,n,\Delta\ge1`$, we have $`q>C`$, $`q>n`$ and $`q>\Delta`$.

As $`\beta`$ is odd, $`C\equiv1+2\beta\equiv3\pmod4`$. Since $`4\mid R\mid D+1`$, $`D\equiv3\pmod4`$; then $`3q\equiv Cq=D\equiv3\pmod 4`$ gives $`q\equiv1\pmod4`$. By [Fermat's two-squares theorem](../library/ireland_classical_introduction/assets/lib_fermat_two_squares.md) there are $`r_1,r_2\in\mathbb Z`$ with $`q=r_1^2+r_2^2`$.

Finally, if $`w`$ is a finite place of $`E`$ with $`2n\in w`$, then $`(2n)^k\in w^k`$, hence $`R\in w^k`$ and

```math
D+1\in w^k. \qquad\text{(1)}
```

This applies in particular whenever $`n\in w`$, and whenever $`2\in w`$.

**Step 2 (an element of norm $`D`$).** By [elements of square](grh_exists_i_c0.md) $`-1`$ and of trace 1 and norm 2 (the hypothesis is that $`E`$ is CM and stably unramified) there are $`\iota,\omega\in\mathcal O_E`$ with $`\iota^2=-1`$, $`\bar\iota=-\iota`$, $`\omega+\bar\omega=1`$, $`\omega\bar\omega=2`$. Put $`\alpha=(1+2\beta\omega)(r_1+r_2\iota)\in\mathcal O_E`$. Then

```math
(1+2\beta\omega)(1+2\beta\bar\omega)=1+2\beta(\omega+\bar\omega)+4\beta^2\omega\bar\omega=C,\qquad(r_1+r_2\iota)(r_1-r_2\iota)=r_1^2+r_2^2=q,
```

so $`\alpha\bar\alpha=D`$. In particular $`\alpha\ne0`$.

**Step 3 (a Chinese remainder element).** Let $`S`$ be the set of finite places $`w`$ of $`E`$ with $`n\in w`$. It is finite, because $`n\ne0`$ and only finitely many prime ideals of the Dedekind domain $`\mathcal O_E`$ contain the nonzero ideal $`n\mathcal O_E`$. It is stable under conjugation, since $`n=\bar n`$. Fix a strict total order $`<`$ on the finite set $`S`$. Distinct maximal ideals have pairwise comaximal powers, so by the Chinese remainder theorem there is $`s\in\mathcal O_E`$ with

```math
s\equiv\alpha\pmod{w^k}\ \text{ if }\bar w< w,\qquad s\equiv1\pmod{w^k}\ \text{ otherwise}\qquad(w\in S).
```

Put $`t=s\bar s`$ if $`s\ne0`$ and $`t=1`$ if $`s=0`$. Then $`t\in\mathcal O_E`$, $`t\ne0`$ and $`\bar t=t`$. If $`S\ne\emptyset`$, its least element $`w_0`$ satisfies $`w_0\le\bar w_0`$, so $`s\equiv1\pmod{w_0^k}`$; as $`k\ge1`$ and $`1\notin w_0`$, $`s\ne0`$. Thus $`t=s\bar s`$ whenever $`S\neq\emptyset`$.

**Claim 3 (local behaviour of $`\alpha t`$).** Let $`w\in S`$.
(a) If $`w<\bar w`$, then $`1-\alpha t\,\iota^2\in w^k`$.
(b) If $`\bar w< w`$, then $`1-\alpha t\,\bar\alpha^2\in w^k`$.
(c) If $`\bar w=w`$, then $`\alpha t\notin w`$ and $`2\notin w`$.

*Proof.* Conjugation maps $`w^k`$ onto $`\bar w^k`$, so a congruence $`s\equiv a\pmod{\bar w^k}`$ gives $`\bar s\equiv\bar a\pmod{w^k}`$. (a) Here $`s\equiv1\pmod{w^k}`$, and for $`\bar w\in S`$ we have $`\bar{\bar w}=w<\bar w`$, so $`s\equiv\alpha\pmod{\bar w^k}`$ and $`\bar s\equiv\bar\alpha\pmod{w^k}`$. Hence $`t\equiv\bar\alpha`$ and $`1-\alpha t\iota^2=1+\alpha t\equiv1+\alpha\bar\alpha=1+D\equiv0\pmod{w^k}`$ by (1). (b) Here $`s\equiv\alpha\pmod{w^k}`$, and for $`\bar w`$ the condition $`w<\bar w`$ fails, so $`s\equiv1\pmod{\bar w^k}`$ and $`\bar s\equiv1\pmod{w^k}`$. Hence $`t\equiv\alpha`$ and $`1-\alpha t\bar\alpha^2\equiv1-D^2=(1-D)(1+D)\equiv0\pmod{w^k}`$ by (1). (c) Here $`s\equiv1\pmod{w^k}`$ and $`\bar s\equiv1\pmod{\bar w^k=w^k}`$, so $`t\equiv1\pmod w`$ and $`\alpha t\equiv\alpha\pmod w`$. If $`\alpha\in w`$ then $`D=\alpha\bar\alpha\in w`$, and with $`D+1\in w`$ from (1) we get $`1\in w`$, impossible; so $`\alpha t\notin w`$. If $`2=\omega\bar\omega\in w`$, then $`\omega\in w`$ or $`\bar\omega\in w`$; applying conjugation and $`\bar w=w`$, both lie in $`w`$, so $`1=\omega+\bar\omega\in w`$, impossible. $`\square`$

**Claim 4 (fixing square roots).** Let $`A`$ be a valuation subring of $`\Omega`$ lying over a finite place $`w`$ of $`E`$, let $`g\in D_A`$, let $`x,u\in\mathcal O_E`$ and $`\xi\in\Omega`$ with $`\xi^2=x`$ and $`1-xu^2\in w^k`$. Then $`g\xi=\xi`$.

*Proof.* Since $`(g\xi)^2=g(x)=x=\xi^2`$, $`g\xi=\pm\xi`$. Suppose $`g\xi=-\xi`$. Put $`a=1+\xi u`$ and $`b=1-\xi u`$; since $`g`$ fixes $`u\in E`$, $`g(a)=b`$ and $`g(b)=a`$. If $`b=0`$ then $`a=g^{-1}(b)=0`$, contradicting $`a+b=2\ne0`$; so $`a,b\ne0`$. Let $`z=a/b`$, so $`g(z)=z^{-1}`$. One of $`z,z^{-1}`$ lies in $`A`$; since $`gA=A`$, applying $`g`$ shows the other lies in $`A`$ too. So $`z\in A^\times`$ and $`aA=bA`$. Then $`2=a+b\in aA=bA`$, so $`4\in abA=(1-xu^2)A`$; note $`1-xu^2=ab\ne0`$. Thus $`4/(1-xu^2)\in A\cap E`$, and Claim 1 gives $`v_w(4)\ge v_w(1-xu^2)\ge k`$, so $`4\in w^k`$. Hence $`4\mathcal O_E\subseteq w^k`$ and, by multiplicativity of the absolute norm, $`\mathrm N(w)^k=\mathrm N(w^k)`$ divides $`\mathrm N((4))=k`$. But $`\mathrm N(w)^k\ge2^k>k\ge1`$, a contradiction. $`\square`$

**Step 5 (the character $`\chi`$).** As $`\Omega`$ is algebraically closed, choose $`\theta\in\Omega`$ with $`\theta^2=\alpha t`$. Since $`\alpha t\ne0`$, $`\theta\ne0`$, and $`\theta\ne-\theta`$ (characteristic $`0`$). For $`g\in G_E`$, $`(g\theta)^2=\alpha t`$, so $`g\theta=\varepsilon_g\theta`$ with a unique $`\varepsilon_g\in\{\pm1\}`$, and $`\varepsilon_{gh}=\varepsilon_g\varepsilon_h`$ because $`gh\theta=g(\varepsilon_h\theta)=\varepsilon_h\varepsilon_g\theta`$. Define $`\chi(g)=0`$ if $`\varepsilon_g=1`$ and $`\chi(g)=\tfrac12+\mathbb Z`$ if $`\varepsilon_g=-1`$. This is a homomorphism $`G_E\to\mathbb Q/\mathbb Z`$ with $`2\chi=0`$. It is constant on cosets of $`\mathrm{Gal}(\Omega/E(\theta))`$, which is open in the Krull topology since $`E(\theta)/E`$ is finite; so $`\chi`$ is locally constant, hence continuous for the discrete topology.

**Step 6 (the element $`y`$ and the quadratic subfield).** Put $`y=(\iota/t)\,\theta\,\mathsf c(\theta)\in\Omega`$. By Claim 0, $`\mathsf c(\theta)^2=\mathsf c(\alpha t)=\bar\alpha\bar t=\bar\alpha t`$, so

```math
y^2=\frac{\iota^2}{t^2}\,\alpha t\,\bar\alpha t=-\alpha\bar\alpha=-D,
```

and $`y\ne0`$. For $`g\in G_E`$, $`g^{\mathsf c}\in G_E`$ by Claim 0 and $`g(\mathsf c\theta)=\mathsf c(g^{\mathsf c}\theta)=\varepsilon_{g^{\mathsf c}}\mathsf c(\theta)`$, using $`\mathsf c^2=1`$. As $`g`$ fixes $`\iota/t\in E`$, $`gy=\varepsilon_g\varepsilon_{g^{\mathsf c}}\,y`$. Since $`\chi^{\mathrm{sym}}(g)=\chi(g)+\chi(g^{\mathsf c})`$ vanishes exactly when $`\varepsilon_g=\varepsilon_{g^{\mathsf c}}`$, and $`y\ne-y`$,

```math
\chi^{\mathrm{sym}}(g)=0\iff gy=y\qquad(g\in G_E). \qquad\text{(2)}
```

In particular $`y\in\Omega^U=E'`$. The field $`\mathbb Q(\sqrt{-D})=\mathbb Q(i\sqrt D)`$ is $`\mathbb Q`$-isomorphic to $`\mathbb Q[X]/(X^2+D)`$, because $`X^2+D`$ is the minimal polynomial of $`i\sqrt D`$ ($`-D<0`$ is not a rational square). Since $`y^2=-D`$, there is a $`\mathbb Q`$-algebra homomorphism $`\phi\colon\mathbb Q(\sqrt{-D})\to E'`$ with $`\phi(i\sqrt D)=y`$; this is the algebra structure we take. Together with $`D\equiv3\pmod4`$ from Step 1 it gives the required data.

**Claim 7 (decomposition groups at $`2n`$).** If $`A`$ lies over a finite place $`w`$ of $`E`$ with $`2n\in w`$, then $`D_A\le U`$.

*Proof.* By (1), $`1-(-D)\cdot1^2=1+D\in w^k`$. Claim 4 with $`\xi=y`$, $`x=-D`$, $`u=1`$ shows that every $`g\in D_A`$ fixes $`y`$, and (2) gives $`g\in U`$. $`\square`$

**Claim 8 (a ramified element above $`q`$).** There are a finite place $`P`$ of $`E`$ with $`q\in P`$, a valuation subring $`B`$ of $`\Omega`$ lying over $`P`$, and $`\sigma\in I_B`$ with $`\sigma y=-y`$; in particular $`\chi^{\mathrm{sym}}(\sigma)\ne0`$.

*Proof.* $`q\mathcal O_E\ne\mathcal O_E`$ since $`1/q`$ is not an algebraic integer, so some prime $`P`$ of $`\mathcal O_E`$ contains $`q`$. By [decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$ there is a valuation ring $`B`$ of $`\Omega`$ lying over $`P`$.

First, $`v_P(q)=1`$. Indeed, if $`q\in P^2`$, then $`P`$ divides $`\mathfrak D_E`$ by [an ideal whose square contains a rational prime divides the different](grh_dvd_different_ideal_of_mem_sq.md); writing $`\mathfrak D_E=PJ`$, multiplicativity of the norm gives $`\mathrm N(P)\mid\Delta`$. As $`q\in P`$, the residue field $`\mathcal O_E/P`$ has characteristic $`q`$, so $`q\mid\mathrm N(P)`$ and $`q\le\Delta`$, contradicting $`q>\Delta`$. Second, $`v_P(C)=0`$: if $`C\in P`$ then $`C\in P\cap\mathbb Z=q\mathbb Z`$, impossible as $`0< C< q`$. Hence $`v_P(-D)=v_P(C)+v_P(q)=1`$.

Let $`L=E(y)\subseteq\Omega`$, a finite extension, and $`\mathfrak P=\mathfrak m_B\cap\mathcal O_L`$, a prime of $`L`$ over $`P`$. Suppose $`I_B\subseteq\mathrm{Gal}(\Omega/L)`$. By part 4 of the cited library result, $`e(\mathfrak P|P)=1`$, so $`v_{\mathfrak P}`$ restricts to $`e(\mathfrak P|P)\,v_P=v_P`$ on $`E^\times`$. Then $`2v_{\mathfrak P}(y)=v_{\mathfrak P}(y^2)=v_{\mathfrak P}(-D)=v_P(-D)=1`$, which is impossible. So some $`\sigma\in I_B`$ does not fix $`y`$. Since $`(\sigma y)^2=-D=y^2`$, $`\sigma y=-y`$, and (2) gives $`\chi^{\mathrm{sym}}(\sigma)\ne0`$. $`\square`$

**Assertion 1.** We apply [a prime-degree step cut out by a symmetrised Galois character](grh_is_step_step_field.md) with $`p=2`$ and $`g_0=\sigma`$. Its hypotheses hold: $`E`$ is CM and stably unramified; $`2\chi=0`$ (Step 5); $`\chi^{\mathrm{sym}}(\sigma)\ne0`$ (Claim 8). Moreover, if $`A`$ lies over a finite place $`u`$ of $`E`$ with $`2\in u`$, then $`2n\in u`$, so $`I_A\le D_A\le U=\ker\chi^{\mathrm{sym}}`$ by Claim 7. The lemma gives that $`(E',\chi_{\mathbb A})`$ is a step over $`E`$ (and $`[E':E]=2`$).

**Assertion 2.** Take $`m=q_P=\mathrm N(P)`$. Let $`H\le G_E`$ contain $`I_A`$ for every $`A`$ lying over a finite place $`x`$ with $`n\notin x`$ and $`q_x\le m`$.
- $`n\notin P`$: otherwise $`n\in P\cap\mathbb Z=q\mathbb Z`$, impossible as $`0< n< q`$. Also $`q_P\le m`$. So $`\sigma\in I_B\subseteq H`$.
- $`n\notin\bar P`$ (apply conjugation, $`\bar n=n`$) and $`q_{\bar P}=q_P`$, since conjugation induces a ring isomorphism $`\mathcal O_E/P\cong\mathcal O_E/\bar P`$. The ring $`\mathsf cB`$ is a valuation subring of $`\Omega`$ with maximal ideal $`\mathsf c\mathfrak m_B`$, and by Claim 0, $`\mathsf c\mathfrak m_B\cap\mathcal O_E=\mathsf c(\mathfrak m_B\cap\mathcal O_E)=\bar P`$, so $`\mathsf cB`$ lies over $`\bar P`$. The element $`\sigma^{\mathsf c}\in G_E`$ satisfies $`\sigma^{\mathsf c}(\mathsf cB)=\mathsf c\sigma B=\mathsf cB`$, and for $`z=\mathsf cz'\in\mathsf cB`$, $`\sigma^{\mathsf c}z-z=\mathsf c(\sigma z'-z')\in\mathsf c\mathfrak m_B`$. So $`\sigma^{\mathsf c}\in I_{\mathsf cB}\subseteq H`$.

Let $`V=\{0,\tfrac12+\mathbb Z\}^2\cong(\mathbb Z/2)^2`$ and $`\Phi\colon G_E\to V`$, $`\Phi(g)=(\chi(g),\chi(g^{\mathsf c}))`$, a homomorphism because $`g\mapsto g^{\mathsf c}`$ is one. Its kernel is $`\{\chi(g)=0=\chi(g^{\mathsf c})\}=\{\chi(g)=0,\ \chi^{\mathrm{sym}}(g)=0\}=N`$. Since the coordinates of $`\Phi(\sigma)`$ have nonzero sum, $`\Phi(\sigma)`$ is $`(\tfrac12,0)`$ or $`(0,\tfrac12)`$, and $`\Phi(\sigma^{\mathsf c})=(\chi(\sigma^{\mathsf c}),\chi(\sigma))`$ is the other one. These two elements generate $`V`$, so $`\Phi(H)=V`$. Given $`g\in G_E`$, choose $`h\in H`$ with $`\Phi(h)=-\Phi(g)`$; then $`\Phi(gh)=0`$, that is, $`gh\in N`$.

**Assertion 3.** Write $`K=\mathbb Q(\sqrt{-D})`$ and $`c_0=\tfrac{1+\sqrt{-D}}2`$, which lies in $`\mathcal O_K`$ because it is a root of $`X^2-X+\tfrac{D+1}4\in\mathbb Z[X]`$ ($`4\mid D+1`$). Let $`u`$ be a finite place of $`E'`$ with $`n\in u`$, and $`u_0=\{a\in\mathcal O_K:\phi(a)\in u\}`$, a prime ideal of $`\mathcal O_K`$ containing $`n`$. Complex conjugation gives $`\bar c_0=1-c_0`$ and

```math
c_0(1-c_0)=\frac{1-(-D)}4=\frac{D+1}4=n\cdot\frac{D+1}{4n}\in u_0,
```

since $`4n\mid R\mid D+1`$. As $`u_0`$ is prime, $`c_0\in u_0`$ or $`1-c_0\in u_0`$. In the first case take $`b=0`$: $`x_0=c_0\in u_0`$ and $`x_0+\bar x_0=1`$. In the second case take $`b=1`$: $`x_1=c_0-1=-(1-c_0)\in u_0`$, $`\bar x_1=-c_0`$, and $`(-1)x_1+(-1)\bar x_1=1`$. In both cases $`x_b`$ and $`\bar x_b`$ generate the unit ideal of $`\mathcal O_K`$.

**Assertion 4.** Let $`A`$ lie over $`w`$ with $`n\in w`$; then $`w\in S`$ and $`2n\in w`$, so $`D_A\le U`$ by Claim 7.
- If $`\bar w\ne w`$, then $`w<\bar w`$ or $`\bar w< w`$. By Claim 3(a) or 3(b), Claim 4 applies with $`\xi=\theta`$, $`x=\alpha t`$ and $`u=\iota`$, respectively $`u=\bar\alpha`$. So every $`g\in D_A`$ fixes $`\theta`$, that is, $`\chi(g)=0`$. Hence $`D_A\le U\cap\ker\chi=N`$, and $`I_A\le D_A\le N`$.
- If $`\bar w=w`$, Claim 3(c) gives $`\alpha t\notin w`$ and $`2\notin w`$, so $`\alpha t,2\in A^\times`$ by Claim 1. If $`\theta\notin A`$ then $`\theta^{-1}\in\mathfrak m_A`$ and $`(\alpha t)^{-1}=\theta^{-2}\in\mathfrak m_A`$, contradicting $`\alpha t\in A^\times`$. So $`\theta\in A`$, and $`\theta\cdot\theta(\alpha t)^{-1}=1`$ shows $`\theta\in A^\times`$. Let $`g\in I_A`$; then $`g\theta-\theta\in\mathfrak m_A`$. If $`g\theta=-\theta`$, this is $`-2\theta\in A^\times`$, a contradiction. So $`g\theta=\theta`$, $`\chi(g)=0`$, and with $`I_A\le D_A\le U`$ we get $`I_A\le N`$.

In both cases $`D_A\le U`$ and $`I_A\le N`$, and $`D_A\le N`$ when $`\bar w\ne w`$. This proves all four assertions. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AttachedDeterminant.lean#L124-L194)

```lean
lemma exists_quadratic_step E [Field E] [EmbeddedNumberField E] [IsCMField E] [StablyUnram E]
  (n : ℕ) (hn : n ≠ 0) : ∃ χ : QZChar Gal(Ω/E), let E' := stepField χ; let U := ker (symmetrise χ)
    let N := U ⊓ ker χ; ∃ᵉ (D) (_ : HasQuadSubfield D E'), IsStep E' (ideleChar χ) ∧ (∃ m, ∀ H :
      Subgroup Gal(Ω/E), inertiaAbove {x : FinPlace E | ↑n ∉ x.1 ∧ x.q ≤ m} ⊆ H → ∀ g, ∃ h ∈ H,
      g * h ∈ N) ∧ (∀ u : FinPlace E', ↑n ∈ u.1 → IsSplitPrimeToDisc (u.below (QuadField D))) ∧
      ∀ {A : ClosurePlace} {w : FinPlace E}, IsPlaceOver A w → ↑n ∈ w.1 →
    decompGroup _ A ≤ U ∧ inertiaGroup _ A ≤ N ∧ (w.IsSplit → decompGroup _ A ≤ N)
```
