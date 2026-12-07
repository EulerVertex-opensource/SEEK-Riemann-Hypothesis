---
type: lemma
title: "Raising the depth at one level shrinks the deep constants by a bounded length"
status: draft
source:
  kind: note
depends_on: [grh_exists_reaches_deep, grh_exists_comb_of_jump_multiplicity_le, grh_rel_length_le_of_relations, grh_exists_incl_ker_eq_of_proj_triv_eq_zero, grh_mem_with_exponents_of_le, grh_mem_with_exponents_of_deep, grh_mem_with_exponents_of_smul, grh_frob_e_unit_zpow_mem_with_exponents, grh_frob_e_unit_zpow_smul_mem_kisin_loc, grh_frob_e_unit_pow_smul, grh_smul_sub_mem_with_exponents, grh_not_frob_e_dvd_p, grh_frob_e_eq, grh_phi_pow_smul_z]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_is_unramified, grh_different_exp, grh_pairing_side, grh_kummer_chart_letter, grh_step_back, grh_jump_multiplicity, grh_ext_lattice, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_jump_lattice_hom, grh_ambient, grh_forms_of_type, grh_kisin_ainf, grh_kisin_loc_ainf, grh_letter_part, grh_letter_proj, grh_chart_s, grh_chart_e, grh_frob_e, grh_frob_e_unit, grh_jump_lattice_value_at]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.relLength_deepConstants_le"
  module: "New.Lift.FewLowJumps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/FewLowJumps.lean"
  lines: "32-97"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with positive integer $`f`$ and [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$. Let $`O`$ be coefficient data for $`k`$, and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over $`O`$ with kernel lattice $`Y`$, jump sets $`U_j`$ at the [letters](../definitions/grh_kummer_chart_letter.md) $`j\in\mathbb F_{p^f}^\times`$, and lattice $`C`$. Write $`i^{p^{-m}}`$ for the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`m`$ times.

Write $`L^{\mathrm{ext}}_S`$ for the [extension jump lattice](../definitions/grh_ext_lattice.md) of $`S`$, $`X=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S`$ for its ambient module, on which the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$ acts by the [semilinear action](../definitions/grh_semilinear_act.md), $`\mathfrak M^{\mathrm{loc}}=\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$ for its [localized Kisin module](../definitions/grh_kisin_loc.md), $`X^{c}_i`$ for the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`c`$ of $`L^{\mathrm{ext}}_S`$ at the letter $`i`$, and $`\pi_W\colon X\to W(C^\flat)\otimes_{\mathbb Z_p}C`$ for the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$. Let $`\mathrm{pr}_i(1\otimes C)\subseteq W(C^\flat)\otimes_{\mathbb Z_p}C`$ be the image of the $`\mathbb Z_p`$-linear map $`c\mapsto\mathrm{pr}_i(1\otimes c)`$, the [constant](../definitions/grh_constant_at.md) at $`i`$.

For $`t\in\mathbb Z`$ let $`h_t\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ be the family $`h_t(0,u)=t-u`$ and $`h_t(m,u)=-u`$ for $`m\ge1`$. For a letter $`i`$, $`t\in\mathbb Z`$ and a family $`c\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, let $`\mathcal D_i(t,c)\subseteq W(C^\flat)\otimes_{\mathbb Z_p}C`$ be the $`\mathbb Z_p`$-submodule of the deep constants

```math
\mathcal D_i(t,c)=\bigl\{\pi_W(x)\ :\ x\in\mathfrak M^{\mathrm{loc}}\cap X^{h_t}_i,\ \pi_W(x)\in\mathrm{pr}_i(1\otimes C),\ g\cdot x-x\in X^{c}_i\ \text{for all }g\in\Gamma'\bigr\}.
```

For $`m\in\mathbb N`$ and $`y\in\mathbb Z`$ put $`\mathrm{cost}(m,y)=v_p(y)+\delta_k+3m`$, where $`v_p`$ is the $`p`$-adic valuation with the convention $`v_p(0)=0`$.

Assume that $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md). Let $`\eta\in\mathbb N`$, and for every letter $`j`$ let $`n_j,r_j\in\mathbb N`$ be given with, writing $`m_Y(j,u)`$ for the [jump multiplicity](../definitions/grh_jump_multiplicity.md) of $`Y`$,

```math
\sum_{u=-\eta}^{\eta}f\,m_Y(j,u)\le n_j,\qquad \sum_{u\in U_j}f\,m_Y(j,u)\le r_j .
```

Let $`i`$ be a letter, let $`c,c'\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ be families, let $`a,A,B\in\mathbb N`$, and put $`i'=i^{p^{-a}}`$. Assume:

1. for every $`v\in\mathbb Z`$, no integer $`y`$ with $`c(0,v)< y< c(0,v)+p^a`$ is divisible by $`p`$;
2. for every $`m\in\mathbb N`$ and every $`u\in U_{i^{p^{-m}}}`$ one has $`-u\le c(m,u)`$, and if moreover $`m\ne a`$, then $`c'(m,u)\le c(m,u)`$;
3. the function $`u\mapsto c'(a,u)`$ is nonincreasing on $`U_{i'}`$;
4. for every $`u\in U_{i'}`$,

```math
\sum_{\substack{y\in\mathbb Z\\ c(a,u)\le y< c'(a,u)}}\mathrm{cost}(a,y)\ \le\ A+\begin{cases}B&\text{if }-\eta\le u\le\eta,\\0&\text{otherwise.}\end{cases}
```

Then

```math
\mathrm{length}_{\mathbb Z_p}\Bigl(\mathcal D_i(0,c)\big/\bigl(\mathcal D_i(0,c)\cap\mathcal D_i(0,c')\bigr)\Bigr)\le A\,r_{i'}+B\,n_{i'} .
```

## Proof

Throughout, the letter $`i`$, the family $`c'`$ and the numbers $`a,A,B,\eta`$, $`n_j,r_j`$ are fixed, and $`i'=i^{p^{-a}}`$. All lengths are $`\mathbb Z_p`$-lengths, with values in $`\mathbb N\cup\{\infty\}`$.

**Step 0 (notation and standing facts).**

*Modules.* Let $`S_k\subseteq A_{\inf}`$ be the [chart ring](../definitions/grh_chart_s.md), with chart coordinate $`z`$ and [chart element](../definitions/grh_chart_e.md) $`E`$; it contains the image of $`\mathbb Z_p`$. Put $`\mathfrak M=\mathfrak M^{\mathrm{loc}}`$. It is an $`S_k`$-submodule of $`X`$, hence a $`\mathbb Z_p`$-submodule. Each $`X^o_i`$ is an $`A_{\inf}`$-submodule of $`X`$ contained in the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md) $`\mathfrak M^{\mathrm{loc}}_{\inf}`$. Every $`g\in\Gamma'`$ acts on $`X`$ additively and $`\mathbb Z_p`$-linearly, since on the Witt factor it acts by a ring automorphism of $`W(C^\flat)`$, which fixes $`\mathbb Z_p`$. The map $`\pi_W`$ is $`W(C^\flat)`$-linear, and $`\mathrm{pr}_i(1\otimes C)`$ is a $`\mathbb Z_p`$-submodule of $`W(C^\flat)\otimes_{\mathbb Z_p}C`$. For a family $`o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ put

```math
D(o)=\bigl\{x\in\mathfrak M:\ \pi_W(x)\in\mathrm{pr}_i(1\otimes C),\ g\cdot x-x\in X^o_i\ \forall g\in\Gamma'\bigr\},\qquad K(o)=\bigl\{w\in\mathfrak M:\ w\in X^o_i,\ \pi_W(w)=0\bigr\},
```

and $`P(o)=\mathfrak M\cap X^{r_0}_i\cap D(o)`$. These are the sets $`D_i(o)`$ and $`K_i(o)`$ of [the reaching operator lemma](grh_exists_reaches_deep.md). All three are $`\mathbb Z_p`$-submodules of $`\mathfrak M`$. Since $`r_0(m,v)=-v`$ for every $`m`$, we have $`\mathcal D_i(0,o)=\pi_W(P(o))`$, and we write $`\mathcal D(o)=\mathcal D_i(0,o)`$. The claim is a bound on $`\mathrm{length}\bigl(\mathcal D(c)/(\mathcal D(c)\cap\mathcal D(c'))\bigr)`$.

*Raised families.* For a family $`o`$ and $`u\in\mathbb Z`$ put $`o^{+E}(m,v)=o(m,v)+[m=0]`$ and $`o^{+(a,u)}(m,v)=o(m,v)+[m=a\text{ and }v=u]`$, where $`[\cdot]`$ is $`1`$ if the condition holds and $`0`$ otherwise.

*Length facts.* For $`\mathbb Z_p`$-submodules $`L_1,L_2,L_3`$ of a $`\mathbb Z_p`$-module, write $`\ell(L_1,L_2)=\mathrm{length}(L_1/(L_1\cap L_2))`$. We use additivity of length on short exact sequences (Atiyah–Macdonald, *Introduction to Commutative Algebra*, Prop. 6.9). It gives:

- (L1) If $`L_2\subseteq L_2'`$, then $`\ell(L_1,L_2')\le\ell(L_1,L_2)`$, because $`L_1/(L_1\cap L_2')`$ is a quotient of $`L_1/(L_1\cap L_2)`$. If $`L_1\subseteq L_2`$, then $`\ell(L_1,L_2)=0`$.
- (L2) $`\ell(L_1,L_3)\le\ell(L_1,L_2)+\ell(L_2,L_3)`$. Indeed $`L_1/(L_1\cap L_3)`$ is a quotient of $`L_1/(L_1\cap L_2\cap L_3)`$. The exact sequence $`0\to(L_1\cap L_2)/(L_1\cap L_2\cap L_3)\to L_1/(L_1\cap L_2\cap L_3)\to L_1/(L_1\cap L_2)\to0`$ bounds the length of the latter by $`\ell(L_1,L_2)`$ plus the length of $`(L_1\cap L_2)/(L_1\cap L_2\cap L_3)`$. This module embeds in $`L_2/(L_2\cap L_3)`$.
- (L3) For a $`\mathbb Z_p`$-linear map $`\pi`$ and submodules $`Q_1,Q_2`$ of its source, $`\ell(\pi(Q_1),\pi(Q_2))=\ell(Q_1,Q_2+\ker\pi)`$. Indeed $`Q_1\to\pi(Q_1)/(\pi(Q_1)\cap\pi(Q_2))`$ is surjective, with kernel $`\{x\in Q_1:\pi(x)\in\pi(Q_2)\}=Q_1\cap(Q_2+\ker\pi)`$.

*Claim A (the kernel inclusion).* Let $`\iota\colon Y\to L^{\mathrm{ext}}_S`$, $`\iota(y)=(y,0)`$, and $`\iota_W=\mathrm{id}\otimes\iota\colon X_Y=W(C^\flat)\otimes_{\mathbb Z_p}Y\to X`$. Then $`\iota_W`$ is $`W(C^\flat)`$-linear and $`\pi_W\circ\iota_W=0`$. Moreover $`\iota_W(\mathfrak M^{\mathrm{loc}}(Y))\subseteq\mathfrak M`$, and $`\iota_W(X^o_i(Y))\subseteq X^o_i`$ for every family $`o`$.

*Proof of Claim A.* The map $`\iota`$ is $`O`$-linear with $`\pi_S\circ\iota=0`$. It is $`\Gamma`$-equivariant, since $`\rho_E(g)(y,0)=(\rho_Y(g)y+\alpha(0)(g),0)=(\rho_Y(g)y,0)`$, so $`\iota\in\mathrm{Hom}(Y,L^{\mathrm{ext}}_S)`$ ([morphisms of jump lattices](../definitions/grh_jump_lattice_hom.md)). Hence $`\iota_W`$ is $`W(C^\flat)`$-linear, $`\pi_W\circ\iota_W=(\pi_S\circ\iota)_W=0`$, and $`\iota_W`$ commutes with $`\varphi^{\pm1}`$, which act on the Witt factor. Since $`\iota`$ is $`O`$-linear it commutes with $`\zeta`$. So $`\iota_W`$ commutes with the endomorphisms defining the [letter parts](../definitions/grh_letter_part.md) and the [letter projections](../definitions/grh_letter_proj.md). It therefore maps $`X_Y^{\zeta=[h]}`$ into $`X^{\zeta=[h]}`$, and $`\iota_W\circ\mathrm{pr}_h=\mathrm{pr}_h\circ\iota_W`$. Let $`\mu`$ be a form of $`L^{\mathrm{ext}}_S`$, that is, an $`A_{\inf}`$-linear map $`X\to B_{\mathrm{dR}}`$ with $`\mu(1\otimes\rho_E(g)e)=j(g)\mu(1\otimes e)`$ for $`g\in\Gamma'`$. Then $`\mu\circ\iota_W`$ is $`A_{\inf}`$-linear and $`\mu(\iota_W(1\otimes\rho_Y(g)y))=\mu(1\otimes\rho_E(g)\iota(y))=j(g)\mu(\iota_W(1\otimes y))`$, so $`\mu\circ\iota_W`$ is a form of $`Y`$. If $`\mu`$ is [of type](../definitions/grh_forms_of_type.md) $`(h,u)`$, then $`(\mu\circ\iota_W)(\mathrm{pr}_h(1\otimes y))=\mu(\mathrm{pr}_h(1\otimes\iota(y)))\in t^{-u}B_{\mathrm{dR}}^+`$, so $`\mu\circ\iota_W`$ is of type $`(h,u)`$ for $`Y`$.

Now let $`y\in\mathfrak M_{\inf}(Y)`$, the [Kisin module](../definitions/grh_kisin_ainf.md) of $`Y`$. By definition, $`\tau^r y\in A_{\inf}\otimes_{\mathbb Z_p}Y`$ for some $`r\in\mathbb N`$; since $`\iota_W`$ is $`A_{\inf}`$-linear and maps $`1\otimes Y`$ into $`1\otimes(Y\times C)`$, it maps $`A_{\inf}\otimes_{\mathbb Z_p}Y`$ into $`A_{\inf}\otimes_{\mathbb Z_p}(Y\times C)`$, so $`\tau^r\iota_W(y)=\iota_W(\tau^r y)\in A_{\inf}\otimes_{\mathbb Z_p}(Y\times C)`$. For every form $`\mu`$ of $`L^{\mathrm{ext}}_S`$ and every integer $`n\ge1`$, since $`\iota_W`$ commutes with $`\varphi`$ and $`\mu\circ\iota_W`$ is a form of $`Y`$, we have $`\mu(\varphi^n\iota_W(y))=(\mu\circ\iota_W)(\varphi^n y)\in B_{\mathrm{dR}}^+`$ by the defining condition for $`y\in\mathfrak M_{\inf}(Y)`$. Thus $`\iota_W(\mathfrak M_{\inf}(Y))\subseteq\mathfrak M_{\inf}(L^{\mathrm{ext}}_S)`$. Next, let $`x\in\mathfrak M^{\mathrm{loc}}_{\inf}(Y)`$. Choose a finite product $`D`$ of the $`\varphi^b(E)`$ (viewed in $`A_{\inf}`$) with $`Dx\in\mathfrak M_{\inf}(Y)`$. By $`A_{\inf}`$-linearity of $`\iota_W`$, $`D\,\iota_W(x)=\iota_W(Dx)\in\mathfrak M_{\inf}(L^{\mathrm{ext}}_S)`$, so $`\iota_W(\mathfrak M^{\mathrm{loc}}_{\inf}(Y))\subseteq\mathfrak M^{\mathrm{loc}}_{\inf}`$. If moreover $`x\in\mathfrak M^{\mathrm{loc}}(Y)`$, then for every form $`\mu`$ of $`L^{\mathrm{ext}}_S`$ we have $`\mu(\iota_W(x))=(\mu\circ\iota_W)(x)\in\mathcal K_0`$, because $`\mu\circ\iota_W`$ is a form of $`Y`$; hence $`\iota_W(x)\in\mathfrak M`$. Finally, let $`x\in X^o_i(Y)`$. Then $`x\in\mathfrak M^{\mathrm{loc}}_{\inf}(Y)\cap X_Y^{\zeta=[i]}`$, so $`\iota_W(x)\in\mathfrak M^{\mathrm{loc}}_{\inf}\cap X^{\zeta=[i]}`$. The jump sets of $`L^{\mathrm{ext}}_S`$ equal those of $`Y`$ ([extension lattice](../definitions/grh_ext_lattice.md): $`U^E_h=U_h`$). So for every $`m\in\mathbb N`$, every $`u\in U_{i^{p^{-m}}}`$, and every form $`\mu`$ of type $`(i^{p^{-m}},u)`$ of $`L^{\mathrm{ext}}_S`$, the pullback $`\mu\circ\iota_W`$ is a form of type $`(i^{p^{-m}},u)`$ of $`Y`$, giving $`\mu(\varphi^{-m}\iota_W(x))=(\mu\circ\iota_W)(\varphi^{-m}x)\in t^{o(m,u)}B_{\mathrm{dR}}^+`$. Thus $`\iota_W(x)\in X^o_i`$. $`\square`$

*Claim B (elementary properties of $`D`$, $`K`$, $`P`$).* For every family $`o`$:

- (B1) $`K(o)\subseteq D(o)`$. Indeed $`\pi_W(w)=0=\mathrm{pr}_i(1\otimes0)`$, and $`g\cdot w-w\in X^o_i`$ by [the Galois difference lemma](grh_smul_sub_mem_with_exponents.md).
- (B2) Fix a nonnegative integer $`e`$. Let $`F\colon\mathfrak M\to\mathfrak M`$ be additive with $`F(x)-p^ex\in K(o)`$ for all $`x\in D(o)`$. Let $`Q`$ be a $`\mathbb Z_p`$-submodule of $`\mathfrak M`$ with $`K(o)\subseteq Q`$. Then $`F(x)\in Q`$ for every $`x\in Q\cap D(o)`$, because $`F(x)=p^ex+(F(x)-p^ex)`$.
- (B3) If $`o`$ satisfies $`-v\le o(m,v)`$ for all $`m`$ and all $`v\in U_{i^{p^{-m}}}`$, then $`X^o_i\subseteq X^{r_0}_i`$ by [monotonicity in the exponents](grh_mem_with_exponents_of_le.md), and hence $`K(o)\subseteq\mathfrak M\cap X^{r_0}_i`$.
- (B4) If $`o_1(m,v)\le o_2(m,v)`$ for all $`m`$ and $`v\in U_{i^{p^{-m}}}`$, then $`X^{o_2}_i\subseteq X^{o_1}_i`$ by [monotonicity](grh_mem_with_exponents_of_le.md). Hence $`D(o_2)\subseteq D(o_1)`$ and $`P(o_2)\subseteq P(o_1)`$.

**Step 1 (reduction to a weighted count).** For a family $`o`$ put

```math
\Lambda(o)=\bigl\{(v,y)\in U_{i'}\times\mathbb Z:\ o(a,v)\le y< c'(a,v)\bigr\},\qquad \Sigma(o)=\sum_{(v,y)\in \Lambda(o)}f\,m_Y(i',v)\mathrm{cost}(a,y).
```

The set $`\Lambda(o)`$ is finite since $`U_{i'}`$ is finite. Multiply hypothesis 4 at $`v\in U_{i'}`$ by $`f\,m_Y(i',v)\ge0`$ and sum over $`v\in U_{i'}`$:

```math
\Sigma(c)\le A\sum_{v\in U_{i'}}f\,m_Y(i',v)+B\sum_{v\in U_{i'}\cap[-\eta,\eta]}f\,m_Y(i',v)\le A\sum_{v\in U_{i'}}f\,m_Y(i',v)+B\sum_{v=-\eta}^{\eta}f\,m_Y(i',v)\le A\,r_{i'}+B\,n_{i'} .
```

So it suffices to prove the following statement.

(★) For every family $`o`$ satisfying hypotheses 1 and 2 (with $`o`$ in place of $`c`$; the family $`c'`$ is fixed and satisfies hypothesis 3), $`\ell(\mathcal D(o),\mathcal D(c'))\le\Sigma(o)`$.

We prove (★) by strong induction on $`|\Lambda(o)|`$. Fix $`o=c`$ satisfying hypotheses 1 and 2, and assume (★) for all such families $`\tilde c`$ with $`|\Lambda(\tilde c)|<|\Lambda(c)|`$.

**Step 2 (no line to raise).** Suppose no $`v\in U_{i'}`$ has $`c(a,v)< c'(a,v)`$. Then $`c'(m,v)\le c(m,v)`$ for all $`m`$ and $`v\in U_{i^{p^{-m}}}`$: for $`m\ne a`$ by hypothesis 2, and for $`m=a`$ because $`U_{i^{p^{-a}}}=U_{i'}`$. By (B4), $`P(c)\subseteq P(c')`$, so $`\mathcal D(c)\subseteq\mathcal D(c')`$. By (L1) the length is $`0\le\Sigma(c)`$.

**Step 3 (splitting off one step).** Otherwise, let $`u`$ be the least element of the finite nonempty set $`\{v\in U_{i'}:c(a,v)< c'(a,v)\}`$, and put $`c^+=c^{+(a,u)}`$. Then:

- (i) $`(u,c(a,u))\in \Lambda(c)`$ and $`\Lambda(c^+)=\Lambda(c)\setminus\{(u,c(a,u))\}`$. For $`v\ne u`$ nothing changes, and $`[c(a,u)+1,c'(a,u))=[c(a,u),c'(a,u))\setminus\{c(a,u)\}`$.
- (ii) $`c^+`$ satisfies hypothesis 1. If $`a\ge1`$, then $`c^+(0,\cdot)=c(0,\cdot)`$. If $`a=0`$, then $`p^a=1`$ and an open interval $`(x,x+1)`$ contains no integer.
- (iii) $`c^+`$ satisfies hypothesis 2, since $`c^+\ge c`$ and $`c^+(m,\cdot)=c(m,\cdot)`$ for $`m\ne a`$.
- (iv) $`c(a,u)< c(a,v)`$ for every $`v\in U_{i'}`$ with $`v< u`$. By minimality of $`u`$, $`c'(a,v)\le c(a,v)`$. Since $`c'(a,\cdot)`$ is nonincreasing on $`U_{i'}`$ (hypothesis 3), $`c'(a,u)\le c'(a,v)`$. Hence $`c(a,u)< c'(a,u)\le c'(a,v)\le c(a,v)`$.

By (i)–(iii) and the induction hypothesis, $`\ell(\mathcal D(c^+),\mathcal D(c'))\le\Sigma(c^+)=\Sigma(c)-f\,m_Y(i',u)\mathrm{cost}(a,c(a,u))`$. By (L2) it therefore suffices to prove

```math
\ell(\mathcal D(c),\mathcal D(c^+))\le f\,m_Y(i',u)\cdot\mathrm{cost}(a,c(a,u)).\qquad\text{(3.1)}
```

**Step 4 (reduction to relations).** Let $`\pi=\pi_W|_{\mathfrak M}`$. By (L3), $`\ell(\mathcal D(c),\mathcal D(c^+))=\ell(P(c),P(c^+)+\ker\pi)`$. Since $`K(c)\subseteq\ker\pi`$, (L1) gives

```math
\ell(\mathcal D(c),\mathcal D(c^+))\le\ell\bigl(P(c),\,P(c^+)+K(c)\bigr).
```

We apply [the colength bound from unit relations](grh_rel_length_le_of_relations.md) in $`V=\mathfrak M`$ with $`L=P(c)`$, $`L'=P(c^+)+K(c)`$, $`t=\mathrm{cost}(a,c(a,u))`$ and $`m=f\,m_Y(i',u)`$. It gives (3.1) once its two hypotheses are checked in Steps 5 and 6.

**Step 5 (hypothesis 1: $`p^tP(c)\subseteq P(c^+)+K(c)`$).** Apply [the reaching operator lemma](grh_exists_reaches_deep.md) to $`\mathcal I_1=\{(a,c(a,u))\}`$, whose total cost is $`t`$. This gives an additive $`A_1\colon\mathfrak M\to\mathfrak M`$ with $`A_1x-p^tx\in K(c)`$ for $`x\in D(c)`$. Let $`x\in P(c)`$. By hypothesis 2 and (B3), $`K(c)\subseteq\mathfrak M\cap X^{r_0}_i`$. Since $`x\in\mathfrak M\cap X^{r_0}_i`$, (B2) gives $`A_1x\in\mathfrak M\cap X^{r_0}_i`$. Next, if $`v\in U_{i^{p^{-m}}}`$ and $`c(m,v)\le y< c^+(m,v)`$, then $`c^+(m,v)\ne c(m,v)`$, so $`(m,v)=(a,u)`$ and $`y=c(a,u)`$. Hence $`(m,y)\in\mathcal I_1`$, and part 2 of the lemma gives $`A_1x\in D(c^+)`$. So $`A_1x\in P(c^+)`$, and $`p^tx=A_1x-(A_1x-p^tx)\in P(c^+)+K(c)`$.

**Step 6 (hypothesis 2: a unit relation).** Let $`N=f\,m_Y(i',u)`$, and let $`x_0,\dots,x_N\in P(c)`$ with $`px_j\in P(c^+)+K(c)`$. Write $`px_j=x'_j+k_j`$ with $`x'_j\in P(c^+)`$ and $`k_j\in K(c)`$.

*(6a) Lifting the kernel parts.* Each $`k_j`$ lies in $`X^c_i`$ and satisfies $`\pi_W(k_j)=0`$ and $`k_j\in\mathfrak M`$. By [strictness](grh_exists_incl_ker_eq_of_proj_triv_eq_zero.md) there is $`y_j\in X^c_i(Y)\cap\mathfrak M^{\mathrm{loc}}(Y)`$ with $`\iota_W(y_j)=k_j`$.

*(6b) The combination.* Apply [the unit-combination lemma](grh_exists_comb_of_jump_multiplicity_le.md) to the jump lattice $`Y`$ ($`k`$ is unramified), the family $`c`$, its letter $`i'`$ and integer $`u`$ with $`n=m_Y(i',u)`$, $`b=a`$, the letter $`l=i`$ (so $`l^{p^{-a}}=i'`$), and the elements $`y_0,\dots,y_{N}\in\mathfrak M^{\mathrm{loc}}(Y)\cap X^c_i(Y)`$; there are $`fn+1=N+1`$ of them. Its hypotheses are $`m_Y(i',u)\le n`$, which holds with equality, and (iv). It gives $`\beta_0,\dots,\beta_N\in\mathbb Z_p`$ and $`j_0`$ with $`\beta_{j_0}=1`$, and elements

```math
w\in\mathfrak M^{\mathrm{loc}}(Y)\cap X^{c^{+E}}_i(Y),\qquad w'\in\mathfrak M^{\mathrm{loc}}(Y)\cap X^{c^+}_i(Y),\qquad w+w'=\sum_j\beta_jy_j .
```

Put $`s=\sum_j\beta_jx_j\in P(c)`$. It remains to show $`s\in P(c^+)+K(c)`$.

*(6c) Two auxiliary elements.* By Claim A, $`\iota_W(w)\in K(c^{+E})`$ and $`\iota_W(w')\in\mathfrak M\cap X^{c^+}_i`$. Put $`e=ps-\iota_W(w)\in\mathfrak M`$. *Claim: $`e\in D(c^+)`$.* First, $`\pi_W(e)=p\,\pi_W(s)\in\mathrm{pr}_i(1\otimes C)`$, because $`s\in D(c)`$. Second, by linearity of $`\iota_W`$,

```math
e=\sum_j\beta_j(x'_j+k_j)-\iota_W(w)=\sum_j\beta_jx'_j+\iota_W\Bigl(\sum_j\beta_jy_j-w\Bigr)=\sum_j\beta_jx'_j+\iota_W(w').
```

For $`g\in\Gamma'`$ we get $`g\cdot e-e=\sum_j\beta_j(g\cdot x'_j-x'_j)+(g\cdot\iota_W(w')-\iota_W(w'))`$. Here $`g\cdot x'_j-x'_j\in X^{c^+}_i`$ since $`x'_j\in D(c^+)`$, and $`g\cdot\iota_W(w')-\iota_W(w')\in X^{c^+}_i`$ by [the Galois difference lemma](grh_smul_sub_mem_with_exponents.md). This proves the claim.

*(6d) A cost-zero operator.* Let $`\mathcal I_0=\{(0,y):y\in\mathbb Z,\ \exists v\in U_i,\ c(0,v)< y< c(0,v)+p^a\}`$, a finite set. For $`(0,y)\in\mathcal I_0`$, hypothesis 1 gives $`p\nmid y`$, so $`y\ne0`$ and $`v_p(y)=0`$. Also $`\delta_k=0`$ because $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md). So $`\mathrm{cost}(0,y)=0`$ and the total cost of $`\mathcal I_0`$ is $`0`$. [The reaching operator lemma](grh_exists_reaches_deep.md) gives an additive $`A_0\colon\mathfrak M\to\mathfrak M`$ with $`A_0x-x\in K(o)`$ for every family $`o`$ and every $`x\in D(o)`$, and with part 2 for $`\mathcal I_0`$.

Since $`\iota_W(w)\in K(c^{+E})\subseteq D(c^{+E})`$ by (B1), we get $`A_0\iota_W(w)-\iota_W(w)\in K(c^{+E})`$, hence $`A_0\iota_W(w)\in K(c^{+E})`$. Let $`c''(m,v)=c(m,v)+[m=0]\,p^a`$. If $`v\in U_{i^{p^{-m}}}`$ and $`c^{+E}(m,v)\le y< c''(m,v)`$, then $`m=0`$ (for $`m\ge1`$ both families equal $`c`$), $`v\in U_i`$ and $`c(0,v)< y< c(0,v)+p^a`$, so $`(0,y)\in\mathcal I_0`$. By part 2, $`A_0\iota_W(w)\in D(c'')`$. By [the deep-element lemma](grh_mem_with_exponents_of_deep.md) with $`\ell=c^{+E}`$ and $`h=c''`$, $`A_0\iota_W(w)\in X^{I(c^{+E},c'')}_i`$, where $`I(\ell,h)`$ is the improved family of that lemma.

*Claim: $`c(m,v)\le I(c^{+E},c'')(m,v)-[m=0]\,p^a`$ for all $`m`$ and $`v\in U_{i^{p^{-m}}}`$.* For $`m\ge1`$, $`I(c^{+E},c'')(m,v)=\min(c(m,v),\kappa)`$ with $`\kappa=c(m,v)`$ if $`c(m,v)>0`$ and $`\kappa=0`$ otherwise; in both cases the minimum is $`c(m,v)`$. For $`m=0`$, if $`c(0,v)\ge0`$ then $`c^{+E}(0,v)>0`$ and $`I=c(0,v)+p^a`$. If $`c(0,v)\le-1`$, then $`I=\min(c(0,v)+p^a,0)`$. Hypothesis 1 applies to $`y=0`$, which is divisible by $`p`$, so $`0\notin(c(0,v),c(0,v)+p^a)`$. Since $`c(0,v)<0`$ this forces $`c(0,v)+p^a\le0`$, so again $`I=c(0,v)+p^a`$. This proves the claim.

Write $`\varepsilon_b`$ for the [unit](../definitions/grh_frob_e_unit.md) $`\varphi^b(E)\in W(C^\flat)^\times`$. By [the Frobenius-unit lemma](grh_frob_e_unit_zpow_mem_with_exponents.md) with $`b=0`$, $`m=-p^a`$, and the claim,

```math
q:=\varepsilon_0^{-p^a}\,A_0\iota_W(w)\in X^c_i .
```

Moreover $`q\in\mathfrak M`$ by [invariance](grh_frob_e_unit_zpow_smul_mem_kisin_loc.md) of $`\mathfrak M`$ under powers of $`\varepsilon_b`$, and $`\pi_W(q)=\varepsilon_0^{-p^a}\pi_W(A_0\iota_W(w))=0`$. So $`q\in K(c)`$.

*(6e) A divisibility.* Since $`k`$ is unramified, $`E=z+p`$. By [the Frobenius compatibility](grh_frob_e_eq.md) and [Frobenius](grh_phi_pow_smul_z.md) on $`z`$, the [Frobenius iterate](../definitions/grh_frob_e.md) is $`\varphi^a(E)=\varphi^a(z)+p=z^{p^a}+p`$ in $`A_{\inf}`$. By the binomial theorem,

```math
E^{p^a}-\varphi^a(E)=\sum_{\nu=1}^{p^a}\binom{p^a}{\nu}p^{\nu}z^{p^a-\nu}-p=p\,r,\qquad r=\sum_{\nu=1}^{p^a}\binom{p^a}{\nu}p^{\nu-1}z^{p^a-\nu}-1\in S_k .
```

By [the action of powers of the units](grh_frob_e_unit_pow_smul.md), $`E^{p^a}`$ and $`\varphi^a(E)`$ act on $`X`$ as $`\varepsilon_0^{p^a}`$ and $`\varepsilon_a`$. Hence $`p\,r\,q=A_0\iota_W(w)-\varepsilon_a q`$.

*(6f) The decomposition of $`s`$.* Put $`N_0=rq-(A_0s-s)`$. Here $`rq\in K(c)`$, because $`\mathfrak M`$ is an $`S_k`$-module, $`X^c_i`$ is an $`A_{\inf}`$-module and $`\pi_W(rq)=r\pi_W(q)=0`$. Also $`A_0s-s\in K(c)`$, because $`s\in D(c)`$. So $`N_0\in K(c)`$. Put $`v=s-N_0=A_0s-rq`$. We show $`v\in P(c^+)`$; then $`s=v+N_0\in P(c^+)+K(c)`$.

- $`v\in\mathfrak M\cap X^{r_0}_i`$: $`s\in P(c)`$, and $`N_0\in K(c)\subseteq\mathfrak M\cap X^{r_0}_i`$ by (B3).
- $`v\in D(c)`$: $`s\in D(c)`$, and $`N_0\in D(c)`$ by (B1). In particular $`\pi_W(v)\in\mathrm{pr}_i(1\otimes C)`$ and $`g\cdot v-v\in X^c_i\subseteq\mathfrak M^{\mathrm{loc}}_{\inf}`$ for $`g\in\Gamma'`$.
- $`g\cdot v-v\in X^{c^+}_i`$ for $`g\in\Gamma'`$. By (6e) and additivity of $`A_0`$,

```math
pv=A_0(ps)-p\,r\,q=A_0(ps)-A_0\iota_W(w)+\varepsilon_aq=A_0e+\varepsilon_aq .
```

Since $`e\in D(c^+)`$ by (6c) and $`K(c^+)\subseteq D(c^+)`$ by (B1), (B2) with $`Q=D(c^+)`$ gives $`A_0e\in D(c^+)`$, so $`g\cdot A_0e-A_0e\in X^{c^+}_i`$. By [the Frobenius-unit lemma](grh_frob_e_unit_zpow_mem_with_exponents.md) with $`b=a`$, $`m=1`$, using $`c^+(m',v')\le c(m',v')+[m'=a]`$, we get $`\varepsilon_aq\in X^{c^+}_i`$. Then $`g\cdot\varepsilon_aq-\varepsilon_aq\in X^{c^+}_i`$ by [the Galois difference lemma](grh_smul_sub_mem_with_exponents.md). Since $`g`$ is $`\mathbb Z_p`$-linear, $`p\,(g\cdot v-v)=g\cdot(pv)-pv\in X^{c^+}_i`$. Now $`\varphi^b(E)\nmid p`$ in $`A_{\inf}`$ for every $`b`$ ([non-divisibility](grh_not_frob_e_dvd_p.md)) and $`g\cdot v-v\in\mathfrak M^{\mathrm{loc}}_{\inf}`$. So [saturation](grh_mem_with_exponents_of_smul.md) gives $`g\cdot v-v\in X^{c^+}_i`$.

Hence $`v\in D(c^+)`$, so $`v\in P(c^+)`$ and $`\sum_j\beta_jx_j=s\in P(c^+)+K(c)`$ with $`\beta_{j_0}=1`$. This is hypothesis 2 of the relations lemma.

**Step 7 (conclusion).** Steps 5 and 6 verify both hypotheses of [the relations lemma](grh_rel_length_le_of_relations.md). With Step 4 it gives (3.1). By Step 3 this completes the inductive step of (★), and Step 1 turns (★) for $`o=c`$ into the asserted bound $`A\,r_{i'}+B\,n_{i'}`$. $`\blacksquare`$

## Formalization

```lean
lemma relLength_deepConstants_le {i'} a A B (f : i.stepBack a = i') (ha : ∀ v, ∀ n ∈ Ioo (c 0 v) (c
  0 v + p ^ a), ¬↑p ∣ n) (hc : ∀ b, ∀ u ∈ S.U (i.stepBack b), -u ≤ c b u ∧ (b ≠ a → c' b u ≤ c b u))
  (ho : AntitoneOn (c' a) (S.U i')) (hA : ∀ u ∈ S.U i', ∑ n ∈ Ico (c a u) (c' a u), cost a n ≤ A +
  ite (u ∈ Icc (-↑η) ↑η) B 0) : relLength (S.deepConstants i 0 c) (S.deepConstants i 0 c') ≤
  ↑(A * r i' + B * n i')
```

Here `include hk hn hr` supplies the hypotheses `hk : IsUnramified`, `hn : ∀ i, ∑ u ∈ Icc (-↑η) ↑η, k.f * S.jumpMultiplicity i u ≤ n i` and `hr : ∀ i, ∑ u ∈ S.U i, k.f * S.jumpMultiplicity i u ≤ r i`, and `Lift.KummerChart.cost a n := padicValInt p n + (differentExp + 3 * a)`.
