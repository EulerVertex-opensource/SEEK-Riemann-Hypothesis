---
type: lemma
title: "Scaled cup bounds from cut letters and jump windows"
status: draft
source:
  kind: note
depends_on: [grh_points_over_nonempty_of_kills_cokernel, grh_points_over_nonempty_of_long_gap, grh_kills_cokernel_of_is_unramified, grh_phi_pow_smul_mem_points_over, grh_points_over_nonempty_of_costs, grh_mem_with_exponents_of_le, grh_scaled_cup_bounds_of_points_at_cuts, grh_exists_depth_step, grh_z_tau_mul_e_dvd_smul_sub, grh_mem_lift_ideal_of_derivation, grh_exists_z_pow_mem_lift_ideal, grh_mul_e_pow_mem_lift_ideal_one, grh_p_pow_mul_z_pow_mem_lift_ideal_iff, grh_mem_lift_ideal_zero_of_mem_one, grh_lift_ideal_le_of_p_pow_mem]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_different_exp, grh_pairing_side, grh_lift_pairing, grh_cup_bounds, grh_is_in_jump_window, grh_kummer_chart_is_unramified, grh_letter_frob, grh_step_back, grh_kills_cokernel, grh_std_exponent, grh_frob_exponent, grh_ext_lattice, grh_with_exponents, grh_lift_ideal, grh_chart_s, grh_chart_z, grh_chart_e, grh_z_tau, grh_gal_monoid]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.SidePairing.scaledCupBounds_of_cut_windows"
  module: "New.Lift.SparseThickLetters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/SparseThickLetters.lean"
  lines: "198-243"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$ with homomorphism $`j\colon\Gamma\to G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$, with [letters](../definitions/grh_kummer_chart_letter.md) $`i\in\mathbb F_{p^f}^\times`$, ramification number $`e_k`$ (the natural number $`e`$ of its chart) and [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$. Write $`F`$ for the [Frobenius permutation](../definitions/grh_letter_frob.md) $`i\mapsto i^p`$ of the letters and, for $`a\in\mathbb N`$, $`i^{p^{-a}}=(F^a)^{-1}(i)`$ for the letter $`a`$ [steps back](../definitions/grh_step_back.md) from $`i`$. Let $`S`$ and $`S'`$ be [pairing sides](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with jump sets $`U_i,U'_i\subseteq\mathbb Z`$ at the letters $`i`$, class sets $`C_S,C_{S'}`$ and class maps $`\alpha_S,\alpha_{S'}`$, and let $`P`$ be a [pairing](../definitions/grh_lift_pairing.md) of the Galois lattices of $`S`$ and $`S'`$. For $`H\in\mathbb N`$, $`c\in C_S`$ and $`c'\in C_{S'}`$, say that the scaled cup bound $`(H,c,c')`$ holds for $`P`$ if for every topology on $`\Gamma`$ making $`j`$ an open embedding, the cup product under $`P`$ of $`\alpha_S(c)`$ and $`p^H\alpha_{S'}(c')`$ is a [continuous coboundary](../definitions/grh_cup_bounds.md).

Let $`\eta,V,W,X,\kappa,b,n,J,s_0,G,H\in\mathbb N`$, let $`\mathrm{cut}`$ be a property of letters, let $`\varepsilon`$ assign a sign $`\varepsilon_i\in\{\pm1\}`$ to each letter, and let $`s,\beta`$ assign natural numbers $`s_i,\beta_i`$ to each letter. Subtraction of natural numbers below is truncated at $`0`$. Assume:

1. $`V+4\eta\le W`$ and $`1\le\eta`$;
2. for every letter $`i`$, the set $`U_i`$ [lies in the jump window](../definitions/grh_is_in_jump_window.md) $`(\eta,-\varepsilon_i,\beta_i,V)`$ and $`U'_i`$ lies in the jump window $`(\eta,\varepsilon_i,\beta_i,V)`$;
3. $`\bigl(J+1+\delta_k+\lfloor\log_p(2b)\rfloor\bigr)n+\delta_kG\le X`$ and $`12(J+1)X<\kappa`$;
4. $`e_k\cdot 2b\le p^{J+1}X`$ and $`8e_k\le p^{J+1}`$;
5. $`W\le n`$, $`W\le G`$, and $`\beta_i+s_i+W\le 2b`$ for every letter $`i`$;
6. $`G\le(p-1)n`$;
7. for every letter $`i`$ with $`\mathrm{cut}(i)`$, either $`s_i=0`$ and $`\beta_{F^t(i)}+W\le G`$ for all $`t\in[1,J]`$, or $`s_i<\beta_i`$, $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md), $`p\ge5`$ and $`s_0\le\kappa+s_i`$;
8. if $`p\ge5`$, then $`\beta_i+W\le(p-3)s_0`$ for every letter $`i`$;
9. $`s_i+W\le pn`$ for every letter $`i`$;
10. $`51\kappa\le H`$;
11. for every letter $`i`$ there is $`l\in\mathbb N`$ with $`0< l\le 2J+1`$ and $`\mathrm{cut}(i^{p^{-l}})`$;
12. for every letter $`i`$ and every $`l\in\mathbb N`$ such that $`\mathrm{cut}(i^{p^{-l}})`$ holds and $`\mathrm{cut}(i^{p^{-a}})`$ fails for every $`a`$ with $`0< a< l`$, there is $`t\in\mathbb N`$ such that either
    - (a) for every $`a< l`$, $`\varepsilon_{i^{p^{-a}}}=\varepsilon_{i^{p^{-t}}}`$ or $`\beta_{i^{p^{-a}}}+V\le\eta`$; or
    - (b) $`k`$ is unramified, $`p\ge5`$, $`s_{i^{p^{-l}}}=0`$, $`t+J+1=l`$, ($`s_i=0`$ or $`t=0`$), $`s_0+G\sum_{a=0}^{J}p^a<\beta_{i^{p^{-t}}}`$, and for every $`a< l`$ with $`a\ne t`$: ($`\varepsilon_{i^{p^{-a}}}\ne\varepsilon_{i^{p^{-t}}}`$ or $`\beta_{i^{p^{-a}}}+V\le\eta`$), and if $`t< a`$ then $`\beta_{i^{p^{-a}}}+W\le G`$.

Then the scaled cup bound $`(H,c,c')`$ holds for $`P`$, for every $`c\in C_S`$ and $`c'\in C_{S'}`$.

## Proof

Throughout, "point of $`T`$ over $`p^ec`$ at $`i`$ with exponents $`o_1`$ and depth $`o`$", "deep point" and "third side" are meant as in [the walk lemma](grh_scaled_cup_bounds_of_points_at_cuts.md). $`I(\ell,h)`$ is the improved family and $`\mathrm{cost}(a,y)=v_p(y)+\delta_k+3a`$ is the cost, both as in [the cost lemma](grh_points_over_nonempty_of_costs.md). $`s_\lambda(a,u)`$ is the [standard exponent](../definitions/grh_std_exponent.md), and $`\phi^{(r,n)}`$ is a [shifted family](../definitions/grh_frob_exponent.md).

**Step 0. Notation and elementary facts.**

- *Stepping back.* Stepping back composes: $`(i^{p^{-t}})^{p^{-a}}=(F^a)^{-1}(F^t)^{-1}(i)=(F^{t+a})^{-1}(i)=i^{p^{-(t+a)}}`$, and $`i^{p^{-0}}=i`$.
- *The families $`r_\tau`$.* For $`\tau\in\mathbb Z`$ let $`r_\tau(0,u)=\tau-u`$ and $`r_\tau(a,u)=-u`$ for $`a\ge1`$. For each letter $`j`$ put $`z_j=r_{-s_j}`$, so that $`-z_j(a,w)=s_j[a=0]+w`$, where $`[a=0]`$ is $`1`$ if $`a=0`$ and $`0`$ otherwise. For each $`a`$, the map $`w\mapsto z_j(a,w)`$ is a constant minus $`w`$, hence antitone.
- *The function $`A`$.* Put $`A(a)=\eta`$ if $`a\le2J`$ and $`A(a)=0`$ if $`a>2J`$. Write $`\lfloor a/2\rfloor`$ for integer halving. Then:
  - (A1) $`A(a)\le A(\lfloor a/2\rfloor)`$ for all $`a`$, because $`a\le2J`$ implies $`\lfloor a/2\rfloor\le2J`$.
  - (A2) $`A(\lfloor a/2\rfloor)=\eta`$ if $`a\le4J+1`$, and $`A(\lfloor a/2\rfloor)=0`$ if $`a\ge4J+2`$.
  - (A3) If $`1\le\lambda\le2J+1`$ and $`a\ge\lambda`$, then $`A(a-\lambda)\le A(\lfloor a/2\rfloor)`$. Indeed, if $`a-\lambda\le2J`$ then $`a\le4J+1`$, so $`A(\lfloor a/2\rfloor)=\eta`$ by (A2).
- *Sizes.* By hypothesis 1, $`\eta\ge1`$ and $`W\ge V+4\eta\ge4`$. Hence $`n\ge W\ge4`$ and $`2b\ge W\ge4`$ (hypothesis 5).
- *Hypothesis 7 at a cut letter.* If $`\mathrm{cut}(i)`$, then (K1) $`s_i=0`$ or $`\delta_k=0`$, because an [unramified](../definitions/grh_kummer_chart_is_unramified.md) chart has $`\delta_k=0`$; and (K2) $`s_i=0`$ or $`s_i<\beta_i`$.

**Step 1. Cut lengths.** Fix a letter $`i`$. By hypothesis 11 the set $`\{a\in\mathbb N:0< a\le2J+1,\ \mathrm{cut}(i^{p^{-a}})\}`$ is nonempty. Let $`l_i`$ be its least element. Then $`1\le l_i\le2J+1`$ and $`\mathrm{cut}(i^{p^{-l_i}})`$. If $`0< a< l_i`$, then $`a\le2J+1`$, so $`\mathrm{cut}(i^{p^{-a}})`$ fails. Hence $`l_i`$ is the least element of $`\{a\in\mathbb N:a>0,\ \mathrm{cut}(i^{p^{-a}})\}`$. The same fact makes hypothesis 12 applicable with $`l=l_i`$. Choose $`t_i\in\mathbb N`$ as given there, so that alternative (a) or alternative (b) holds for $`(i,l_i,t_i)`$.

**Step 2. The exponent families.** For $`\rho\in\{\pm1\}`$, a letter $`i`$, $`a\in\mathbb N`$ and $`u\in\mathbb Z`$, put

```math
R^\rho_i(a,u)=\begin{cases}\max\bigl(s_{l_i}(a,u),\,-u-A(a)\bigr)&\text{if }\varepsilon_{i^{p^{-t_i}}}=\rho,\\ -u-A(a)&\text{otherwise.}\end{cases}
```

In all cases

```math
R^\rho_i(a,u)\ge-u-A(a).\qquad(\mathrm{R0})
```

**Step 3. Window facts.** Fix $`\rho\in\{\pm1\}`$. Put $`(T,T')=(S,S')`$ if $`\rho=1`$ and $`(T,T')=(S',S)`$ if $`\rho=-1`$, and let $`U^T_j,U^{T'}_j`$ be their jump sets. By hypothesis 2, $`U^T_j`$ lies in the [jump window](../definitions/grh_is_in_jump_window.md) $`(\eta,-\rho\varepsilon_j,\beta_j,V)`$ and $`U^{T'}_j`$ lies in the window $`(\eta,\rho\varepsilon_j,\beta_j,V)`$. Since $`-\rho\varepsilon_j=1`$ exactly when $`\varepsilon_j\ne\rho`$, we get:

- (W2) every $`u\in U^T_j`$ has $`|u|\le\eta`$; or $`\varepsilon_j\ne\rho`$ and $`\beta_j\le u\le\beta_j+V`$; or $`\varepsilon_j=\rho`$ and $`\beta_j\le-u\le\beta_j+V`$;
- (W3) every $`v\in U^{T'}_j`$ has $`|v|\le\eta`$; or $`\varepsilon_j=\rho`$ and $`\beta_j\le v\le\beta_j+V`$; or $`\varepsilon_j\ne\rho`$ and $`\beta_j\le-v\le\beta_j+V`$.

Consequences:

- (W1) Every $`x\in U^T_j\cup U^{T'}_j`$ satisfies $`|x|\le\max(\eta,\beta_j+V)\le\beta_j+V+\eta`$. In particular $`x\le\beta_j+W`$.
- (W4) If $`\varepsilon_j=\rho`$ or $`\beta_j+V\le\eta`$, then $`u\le\eta`$ for all $`u\in U^T_j`$ and $`v\ge-\eta`$ for all $`v\in U^{T'}_j`$. Indeed, if $`\varepsilon_j=\rho`$, the far case of (W2) gives $`u\le-\beta_j\le0`$ and that of (W3) gives $`v\ge\beta_j\ge0`$. If $`\beta_j+V\le\eta`$, the far cases give $`|x|\le\eta`$.
- (W5) If $`\varepsilon_j\ne\rho`$ or $`\beta_j+V\le\eta`$, then $`u\ge-\eta`$ for all $`u\in U^T_j`$ and $`v\le\eta`$ for all $`v\in U^{T'}_j`$. The proof is the same.
- (W6) If $`N'\in\mathbb N`$ and $`\beta_j+W\le N'`$, then every $`u\in U^T_j`$ satisfies $`u\le N'`$, by (W1).

The extension jump lattice of a side has the same letter jump sets as the side ([extension jump lattice](../definitions/grh_ext_lattice.md)). So conditions "for $`u\in U_{i^{p^{-a}}}`$" in the cost lemma and in [the lemma on lowering exponents](grh_mem_with_exponents_of_le.md) refer to $`U^T_{i^{p^{-a}}}`$.

**Step 4. Cokernel annihilators at the cut letters.** Write $`A_{\inf}=W(\mathcal O^\flat)`$, $`\mathcal S_k\subseteq A_{\inf}`$ for the [image subalgebra](../definitions/grh_chart_s.md) of the chart, $`z\in\mathcal S_k`$ for the [chart coordinate](../definitions/grh_chart_z.md), $`E\in\mathcal S_k`$ for the [chart element](../definitions/grh_chart_e.md) and $`\tau z`$ for the [Kummer chart element](../definitions/grh_z_tau.md). For a pairing side $`T`$ over $`O`$, $`r,\ell\in\mathbb N`$ and a letter $`j`$, write $`I^T_{r,\ell}(j)\subseteq A_{\inf}`$ for the [lifting ideal](../definitions/grh_lift_ideal.md); for any $`d\in\mathbb N`$, $`p^\kappa E^d`$ [kills the cokernel](../definitions/grh_kills_cokernel.md) at $`j`$ for $`T`$ exactly when $`p^\kappa E^d\in I^T_{0,0}(j)`$. An element $`g=(\varphi^0,\gamma)`$ of the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$ acts on $`A_{\inf}`$ by the ring automorphism induced by the image of $`\gamma`$ under the structure homomorphism $`\Gamma\to G_p`$; it fixes $`p`$. For $`m\in\mathbb N`$ let $`v_p(m!)`$ be the exponent of $`p`$ in $`m!`$.

*Legendre bounds.* Counting, for each $`r\ge1`$, the $`k\le m`$ divisible by $`p^r`$ gives $`v_p(m!)=\sum_{k=1}^m v_p(k)=\sum_{r\ge1}\lfloor m/p^r\rfloor`$. Hence (L1) $`v_p((pm)!)=m+v_p(m!)`$, since $`\lfloor pm/p^r\rfloor=\lfloor m/p^{r-1}\rfloor`$; and (L2) $`(p-1)v_p(m!)\le m-1`$ for $`m\ge1`$, because the finitely many nonzero terms satisfy $`\sum_{r\ge1}\lfloor m/p^r\rfloor<\sum_{r\ge1}m/p^r=m/(p-1)`$. In particular $`(p-1)v_p(m!)\le m`$ for all $`m`$. Also (L3) $`v_p((m+1)!)=v_p(m!)+v_p(m+1)`$.

*Claim 4.1 (removing powers of $`E`$).* Let $`T`$ be a pairing side over $`O`$, $`r\in\mathbb N`$, $`j`$ a letter, and $`h,h',a,a',m\in\mathbb N`$. If $`p^hz^aE^m\in I^T_{r,1}(j)`$, $`h+\delta_km+v_p(m!)\le h'`$ and $`a+m\le a'`$, then $`p^{h'}z^{a'}\in I^T_{r,1}(j)`$.

*Proof.* Induction on $`m`$, for all $`h,a`$ at once. For $`m=0`$, $`p^hz^a`$ divides $`p^{h'}z^{a'}`$ in $`A_{\inf}`$ (as $`h\le h'`$, $`a\le a'`$), and an ideal is closed under multiples. Let $`m\ge0`$ and suppose $`f:=p^hz^aE^{m+1}\in I^T_{r,1}(j)`$; note $`f\in\mathcal S_k`$. By [the depth step](grh_exists_depth_step.md) with $`a:=0`$ and $`n:=m+1\ne0`$ (and $`\varphi^0(E)=E`$), there are $`g\in\Gamma'`$, a unit $`\omega`$ and $`\upsilon,\chi\in A_{\inf}`$ with $`g\cdot E=\omega E`$, $`\upsilon\chi-p^{c_1}=E\beta_1`$ for some $`\beta_1\in A_{\inf}`$, where $`c_1=\mathrm{cost}(0,m+1)=v_p(m+1)+\delta_k`$, and $`\tau z\cdot\chi=\omega^{m+1}-1`$. By [the divisibility of Galois differences](grh_z_tau_mul_e_dvd_smul_sub.md) with $`s=z`$, $`g\cdot z-z=\tau zE\nu`$ for some $`\nu\in A_{\inf}`$, so $`g\cdot z=z(1+\tau E\nu)`$. Put $`\mu=\sum_{q< a}(1+\tau E\nu)^q`$, so that $`(1+\tau E\nu)^a-1=\tau E\nu\mu`$. Then

```math
g\cdot f-f=p^hz^aE^{m+1}\bigl((1+\tau E\nu)^a\omega^{m+1}-1\bigr)=p^hz^aE^{m+1}\bigl((\omega^{m+1}-1)+\tau E\nu\mu\,\omega^{m+1}\bigr).
```

Put $`s'=p^{h+c_1}z^{a+1}E^m`$, $`\alpha=z\upsilon`$ and $`\beta=z\beta_1+\upsilon\nu\mu\,\omega^{m+1}`$. Using $`\omega^{m+1}-1=\tau z\chi`$ and $`\upsilon\chi=p^{c_1}+E\beta_1`$,

```math
\alpha(g\cdot f-f)=p^hz^aE^{m+1}\,\tau z\bigl(zp^{c_1}+zE\beta_1+E\upsilon\nu\mu\,\omega^{m+1}\bigr)=\tau zE\,(s'+\beta f).
```

By [level-one membership from a Galois difference](grh_mem_lift_ideal_of_derivation.md), $`s'\in I^T_{r,1}(j)`$. The induction hypothesis applies to $`s'=p^{h+c_1}z^{a+1}E^m`$: by (L3), $`(h+c_1)+\delta_km+v_p(m!)=h+\delta_k(m+1)+v_p((m+1)!)\le h'`$, and $`(a+1)+m\le a'`$. So $`p^{h'}z^{a'}\in I^T_{r,1}(j)`$. $`\square`$

*Claim 4.2 (annihilators at cut letters).* Let $`T`$ be a pairing side over $`O`$ with jump sets $`U^T_j`$ such that

- (J) for every letter $`j`$ and every $`N'\in\mathbb N`$ with $`\beta_j+W\le N'`$, every $`u\in U^T_j`$ satisfies $`u\le N'`$.

Then $`p^\kappa E^{s_i}\in I^T_{0,0}(i)`$ for every letter $`i`$ with $`\mathrm{cut}(i)`$.

*Proof.* (i) By hypothesis 5, $`\beta_j+W\le\beta_j+s_j+W\le2b`$, so by (J) every $`u\in U^T_j`$ satisfies $`u\le2b`$, for every letter $`j`$. By [the bounded power of the chart coordinate](grh_exists_z_pow_mem_lift_ideal.md) with $`n:=2b`$ and $`\kappa+1`$, there is $`a_0\in\mathbb N`$ with $`z^{a_0}\in I^T_{p^{\kappa+1},0}(j)`$ for every letter $`j`$ and $`a_0p\le e_k(2b+\kappa+1)+a_0`$.

(ii) We show by induction on $`J'\le J`$: for every letter $`j`$ with $`\beta_{F^t(j)}+W\le G`$ for all $`t\in[1,J']`$, and every $`x\in\mathbb N`$ with $`pa_0\le p^{J'+1}x`$, one has $`p^{J'X}z^{x+n}\in I^T_{p^{\kappa+1},0}(j)`$. For $`J'=0`$, $`pa_0\le px`$ gives $`a_0\le x`$, so $`z^{a_0}`$ divides $`z^{x+n}`$. For the step from $`J'`$ to $`J'+1\le J`$, let $`j`$ and $`x`$ be as stated for $`J'+1`$. The letter $`F(j)`$ satisfies the hypothesis for $`J'`$, since $`F^t(F(j))=F^{t+1}(j)`$ with $`t+1\in[1,J'+1]`$, and $`pa_0\le p^{J'+1}(px)`$. By induction, $`p^{J'X}z^{px+n}\in I^T_{p^{\kappa+1},0}(F(j))`$. Since $`\beta_{F(j)}+W\le G`$ (the case $`t=1`$), (J) gives $`u\le G`$ for all $`u\in U^T_{F(j)}`$. So [the passage to level one](grh_mul_e_pow_mem_lift_ideal_one.md) gives $`p^{J'X}z^{px+n}E^G\in I^T_{p^{\kappa+1},1}(F(j))`$. Apply Claim 4.1 with $`h=J'X`$, $`a=px+n`$, $`m=G`$, $`h'=(J'+1)X`$, $`a'=p(x+n)`$. Its conditions hold: by (L2) and hypothesis 6, $`(p-1)v_p(G!)\le G\le(p-1)n`$, so $`v_p(G!)\le n`$, and $`n+\delta_kG\le X`$ by hypothesis 3; hence $`J'X+\delta_kG+v_p(G!)\le(J'+1)X`$. Also $`px+n+G\le px+n+(p-1)n=p(x+n)`$. So $`p^{(J'+1)X}z^{p(x+n)}\in I^T_{p^{\kappa+1},1}(F(j))`$, and [Frobenius transport](grh_p_pow_mul_z_pow_mem_lift_ideal_iff.md) gives $`p^{(J'+1)X}z^{x+n}\in I^T_{p^{\kappa+1},0}(j)`$.

(iii) Let $`\mathrm{cut}(i)`$ and use hypothesis 7.

If $`s_i<\beta_i`$, $`k`$ is unramified, $`p\ge5`$ and $`s_0\le\kappa+s_i`$: for every letter $`j`$, hypothesis 8 gives $`\beta_j+W\le(p-3)s_0\le(p-3)(\kappa+s_i)`$, so by (J) every $`u\in U^T_j`$ satisfies $`u\le(p-3)(\kappa+s_i)`$. [The unramified annihilator](grh_kills_cokernel_of_is_unramified.md) with $`s:=\kappa`$, $`t:=s_i`$ gives $`p^\kappa E^{s_i}\in I^T_{0,0}(i)`$.

If $`s_i=0`$ and $`\beta_{F^t(i)}+W\le G`$ for all $`t\in[1,J]`$: put $`x=2X+\lfloor\kappa/4\rfloor+1`$ and $`m_1=x+n\ge1`$. First, $`pa_0\le p^{J+1}x`$. Indeed, (i) gives $`(p-1)a_0\le e_k(2b+\kappa+1)`$, and $`a_0\le(p-1)a_0`$ as $`p\ge2`$, so $`pa_0\le2(p-1)a_0\le2e_k\cdot2b+2e_k(\kappa+1)`$. By hypothesis 4, $`2e_k\cdot2b\le2p^{J+1}X`$ and $`2e_k(\kappa+1)\le p^{J+1}(\kappa+1)/4\le p^{J+1}(\lfloor\kappa/4\rfloor+1)`$. By (ii) with $`J'=J`$ and $`j=i`$, $`p^{JX}z^{m_1}\in I^T_{p^{\kappa+1},0}(i)`$, so by Frobenius transport $`p^{JX}z^{pm_1}\in I^T_{p^{\kappa+1},1}(F(i))`$. Next, by (L1) and (L2), $`v_p((pm_1)!)\le2m_1-1`$. Since $`n\le X`$ by hypothesis 3, $`JX+v_p((pm_1)!)\le(J+6)X+2\lfloor\kappa/4\rfloor+1`$. Write $`\kappa=4q+r'`$ with $`0\le r'\le3`$. Hypothesis 3 gives $`4q+r'\ge12(J+1)X+1`$, so $`2(2q+r')\ge12(J+1)X+1`$ and $`2q+r'\ge6(J+1)X+1\ge(J+6)X+1`$. Hence $`JX+v_p((pm_1)!)\le\kappa-(2q+r')+(J+6)X+1\le\kappa`$. [The descent to level zero](grh_mem_lift_ideal_zero_of_mem_one.md) with $`a:=0`$, $`n:=pm_1`$, $`c:=JX`$ gives $`p^\kappa=p^\kappa z^0\in I^T_{p^{\kappa+1},0}(i)`$. By [Nakayama's lemma for the lifting ideal](grh_lift_ideal_le_of_p_pow_mem.md) with $`c:=\kappa`$, $`I^T_{p^{\kappa+1},0}(i)\subseteq I^T_{0,0}(i)`$. So $`p^\kappa E^{s_i}=p^\kappa\in I^T_{0,0}(i)`$. $`\square`$

Hypothesis (J) of Claim 4.2 holds for three pairing sides.

- For $`S`$ and $`S'`$, it is (W6), applied with $`\rho=1`$ and $`\rho=-1`$.
- For the third side $`P^3`$ of $`P`$, the jump set at $`j`$ is $`\{0\}\cup\{-(u+u')-1:u\in U_j,\ u'\in U'_j\}`$. Let $`\beta_j+W\le N'`$. Clearly $`0\le N'`$. Take $`u\in U_j`$ (window $`(\eta,-\varepsilon_j,\beta_j,V)`$) and $`u'\in U'_j`$ (window $`(\eta,\varepsilon_j,\beta_j,V)`$). If $`\varepsilon_j=1`$, then $`u'\ge-\eta`$ (either $`|u'|\le\eta`$ or $`u'\ge\beta_j\ge0`$) and $`-u\le\beta_j+V+\eta`$ by (W1). If $`\varepsilon_j=-1`$, the same holds with $`u`$ and $`u'`$ exchanged. In both cases $`-(u+u')-1\le\beta_j+V+2\eta-1<\beta_j+W\le N'`$.

Hence, by Claim 4.2, for every letter $`i`$ with $`\mathrm{cut}(i)`$, $`p^\kappa E^{s_i}`$ [kills the cokernel](../definitions/grh_kills_cokernel.md) at $`i`$ for $`S`$, for $`S'`$ and for $`P^3`$.

**Step 5. The cost set.** Fix $`\rho`$ and $`(T,T')`$ as in Step 3 and a cut letter $`i`$. Put $`s=s_i`$, $`j_a=i^{p^{-a}}`$, $`\varepsilon_a=\varepsilon_{j_a}`$ and $`\beta_a=\beta_{j_a}`$. Let $`N_0=W+s`$ and $`N_a=W`$ for $`a\ge1`$. Let $`c_a=\beta_a`$ if $`\varepsilon_a=\rho`$ and $`c_a=-\beta_a`$ otherwise. For $`N\in\mathbb N`$ and $`c\in\mathbb Z`$ let $`T_N(c)=\{y\in\mathbb Z:-N\le y\le N\}\cup\{y\in\mathbb Z:c-N\le y\le c+N\}`$, and put

```math
\mathcal I=\{(a,y):0\le a\le4J+1,\ y\in T_{N_a}(c_a)\}\subset\mathbb N\times\mathbb Z.
```

For $`y\in\mathbb Z`$, $`v_p(y)`$ is the $`p`$-adic valuation with $`v_p(0)=0`$, and $`\lfloor\log_pM\rfloor`$ is the largest $`r\in\mathbb N`$ with $`p^r\le M`$ (and $`0`$ if $`M=0`$).

*Claim 5.1 (window sums).* Let $`N,m,d,M\in\mathbb N`$ and $`c\in\mathbb Z`$ with $`N\le pm`$ and $`|c|+N\le M`$. Then

```math
\sum_{y\in T_N(c)}\bigl(v_p(y)+d\bigr)\le(4m+2)\lfloor\log_pM\rfloor+(4N+2)d.
```

*Proof.* The sum is $`\sum_{y\in T_N(c)}v_p(y)+|T_N(c)|\,d`$, and $`|T_N(c)|\le2(2N+1)=4N+2`$. Let $`Z=\{y\in T_N(c):v_p(y)\ne0\}`$, so $`\sum_{y\in T_N(c)}v_p(y)=\sum_{y\in Z}v_p(y)`$. Each $`y\in Z`$ is nonzero with $`|y|\le|c|+N\le M`$, and $`p^{v_p(y)}`$ divides $`|y|`$, so $`p^{v_p(y)}\le M`$ and $`v_p(y)\le\lfloor\log_pM\rfloor`$. It remains to show $`|Z|\le4m+2`$. Write $`c=pq+r_0`$ with $`q=\lfloor c/p\rfloor`$ and $`0\le r_0< p`$. Every $`y\in Z`$ has the form $`y=pk`$ with $`k\in\mathbb Z`$. If $`|pk|\le N\le pm`$, then $`|k|\le m`$. If $`c-N\le pk\le c+N`$, then $`p(k-q)\ge r_0-N\ge-pm`$ and $`p(k-q)\le r_0+N< p(m+1)`$, so $`|k-q|\le m`$. Hence $`k\mapsto pk`$ maps $`T_m(q)`$ onto a set containing $`Z`$, and $`|Z|\le|T_m(q)|\le4m+2`$. $`\square`$

*Claim:* $`\sum_{(a,y)\in\mathcal I}\mathrm{cost}(a,y)\le(288J+144)X`$.

Fix $`a\le4J+1`$. Apply Claim 5.1 with $`N:=N_a`$, $`d:=\delta_k+3a`$, $`c:=c_a`$, $`m:=n`$ and $`M:=2b`$. Its hypotheses hold:

- $`N_0=s+W\le pn`$ by hypothesis 9, and $`N_a=W\le n\le pn`$ for $`a\ge1`$;
- $`|c_a|+N_a\le\beta_{j_a}+s_{j_a}+W\le2b`$ by hypothesis 5 (for $`a=0`$, $`j_0=i`$ and $`N_0=W+s_i`$).

With $`L=\lfloor\log_p(2b)\rfloor`$ this gives

```math
\sum_{y\in T_{N_a}(c_a)}\mathrm{cost}(a,y)\le(4n+2)L+(4N_a+2)(\delta_k+3a).
```

By (K1), $`(4N_0+2)\delta_k=(4W+2)\delta_k`$. So in all cases $`(4N_a+2)(\delta_k+3a)=(4W+2)(\delta_k+3a)\le(4n+2)(\delta_k+12J+3)`$. Since $`n\ge4`$, $`4n+2\le6n`$. Hence the inner sum is at most

```math
6n(L+\delta_k+12J+3)\le72n(J+1+\delta_k+L)\le72X,
```

the last step by hypothesis 3. Summing over the $`4J+2`$ values of $`a`$ proves the claim. By hypothesis 3, $`24\kappa>288(J+1)X`$, so

```math
\kappa+4X+(288J+144)X\le\kappa+288(J+1)X\le25\kappa.\qquad(\mathrm{C})
```

**Step 6. Deep points.** In Steps 6 and 7, write $`z=(z_j)_j`$ for the map sending each letter to its exponent family from Step 0. Fix $`\rho`$, $`(T,T')`$ and $`\sigma=-\rho`$. *Claim:* for every cut letter $`i`$ and every class $`c`$ of $`T`$, $`T`$ has a deep point for $`(T',c,i,25\kappa,\mathrm{cut},l_i,R^\rho,R^\sigma,z,Q_\rho(i))`$, where $`Q_\rho(i)`$ is the proposition $`\varepsilon_{i^{p^{-t_i}}}=\rho`$.

Fix $`i`$ with $`\mathrm{cut}(i)`$ and keep the notation of Step 5. Put $`l=l_i`$ and $`t=t_i`$, and write $`w=R^\sigma`$. The only property of $`w`$ used is (R0): $`w_j(a,v)\ge-v-A(a)`$ for every letter $`j`$. For $`a`$ and $`u\in U^T_{j_a}`$, $`v\in U^{T'}_{j_a}`$ we have

```math
-z_i(a,-u-v-1)=s[a=0]-u-v-1.
```

By Step 4 and [the point from a cokernel annihilator](grh_points_over_nonempty_of_kills_cokernel.md), there is a point $`x_0`$ of $`T`$ over $`p^\kappa c`$ at $`i`$ with exponents $`r_{-s}`$ and depth $`r_{-s}`$.

We split into two cases. *Case A:* $`\varepsilon_t=\rho`$ and alternative (a) of hypothesis 12 fails for $`(i,l,t)`$; then alternative (b) holds. *Case B:* otherwise. In Case B, if $`\varepsilon_t=\rho`$ then alternative (a) holds: for every $`a< l`$, $`\varepsilon_a=\rho`$ or $`\beta_a+V\le\eta`$. By (W4) this gives

```math
\varepsilon_t=\rho,\ a< l\ \Longrightarrow\ u\le\eta\ \ (u\in U^T_{j_a}),\quad v\ge-\eta\ \ (v\in U^{T'}_{j_a}).\qquad(\mathrm{B})
```

*Case B.* Take the depth $`d(a,u)=s[a=0]-u+A(\lfloor a/2\rfloor)`$ and $`r=0`$.

- (B-i) *Cost hypothesis.* Let $`u\in U^T_{j_a}`$ and $`r_{-s}(a,u)\le y< d(a,u)`$, that is, $`-s[a=0]-u\le y< s[a=0]-u+A(\lfloor a/2\rfloor)`$. If $`a\ge4J+2`$, then $`a\ne0`$ and $`A(\lfloor a/2\rfloor)=0`$ by (A2), so there is no such $`y`$. Thus $`a\le4J+1`$ and $`y\in[-s[a=0]-u,\ s[a=0]-u+\eta)`$. Use (W2). If $`|u|\le\eta`$, then $`y\in[-N_a,N_a]`$, since $`2\eta\le W`$. If $`\varepsilon_a\ne\rho`$ and $`\beta_a\le u\le\beta_a+V`$, then $`c_a=-\beta_a`$ and $`y\in[-\beta_a-s[a=0]-V,\ -\beta_a+s[a=0]+\eta)\subseteq[c_a-N_a,c_a+N_a]`$. If $`\varepsilon_a=\rho`$ and $`\beta_a\le-u\le\beta_a+V`$, then $`c_a=\beta_a`$ and $`y\in[\beta_a-s[a=0],\ \beta_a+s[a=0]+V+\eta)\subseteq[c_a-N_a,c_a+N_a]`$, since $`V+\eta\le W`$. In all cases $`(a,y)\in\mathcal I`$. By Step 5 and (C), $`\kappa+\sum_{\mathcal I}\mathrm{cost}\le25\kappa`$. So [the cost lemma](grh_points_over_nonempty_of_costs.md), applied to $`x_0`$, gives a point $`x`$ of $`T`$ over $`p^{25\kappa}c`$ at $`i`$ with exponents $`I(r_{-s},d)`$ and depth $`d`$.
- (B-ii) *Exponents.* We show $`R^\rho_i(a,u)\le I(r_{-s},d)(a,u)`$ for $`u\in U^T_{j_a}`$. That is, $`R^\rho_i(a,u)\le d(a,u)`$, and $`R^\rho_i(a,u)\le0`$ whenever $`r_{-s}(a,u)\le0`$.
  - First, $`-u-A(a)\le-u\le d(a,u)`$.
  - If $`\varepsilon_t=\rho`$, we also need $`s_l(a,u)\le d(a,u)`$. For $`a\ge l`$ this is $`-u\le d(a,u)`$. For $`a< l`$ we have $`a\le2J`$, so $`d(a,u)\ge-u+\eta\ge0=s_l(a,u)`$, by (B).
  - Now suppose $`r_{-s}(a,u)=-s[a=0]-u\le0`$. If $`a\ge1`$, then $`u\ge0`$, so $`-u-A(a)\le0`$ and $`s_l(a,u)\in\{0,-u\}`$ is $`\le0`$. If $`a=0`$, then $`s_l(0,u)=0`$ as $`l\ge1`$, and we need $`u\ge-\eta`$. If $`s=0`$ then $`u\ge0`$. Otherwise $`s<\beta_i`$ by (K2), so $`-u\le s<\beta_i`$. This rules out the third case of (W2) at $`j_0=i`$, and in the other two cases $`u\ge-\eta`$.

  By [the lemma on lowering exponents](grh_mem_with_exponents_of_le.md), $`x`$ lies in the letter submodule with exponents $`R^\rho_i`$. The other three conditions do not involve the exponents, so $`x`$ is a point of $`T`$ over $`p^{25\kappa}c`$ at $`i`$ with exponents $`R^\rho_i`$ and depth $`d`$.
- (B-iii) *Cut.* $`\mathrm{cut}(i^{p^{-0}})=\mathrm{cut}(i)`$ holds.
- (B-iv) *Main inequality.* The left side is $`s[a=0]-u-v-1-d(a,u)=-v-1-A(\lfloor a/2\rfloor)`$. By (A1) this is $`\le-v-1-A(a)<-v-A(a)`$, and $`-v-A(a)\le\min(-v,w_i(a,v))`$ by (R0).
- (B-v) *Under $`Q_\rho(i)`$, i.e. $`\varepsilon_t=\rho`$.*
  - $`s_l(a,u)\le\max(s_l(a,u),-u-A(a))=R^\rho_i(a,u)`$.
  - With $`r=0`$ we have $`z_{j_0}^{(0,0)}=z_i`$, so the left side of the shifted inequality is again $`-v-1-A(\lfloor a/2\rfloor)`$, which is $`< w_i(a,v)`$ as in (B-iv). For the second term on the right: if $`a< l`$, then $`w_{j_l}^{(l,0)}(a,v)=0`$; as $`a\le2J`$, $`A(\lfloor a/2\rfloor)=\eta`$, and $`v\ge-\eta`$ by (B), so $`-v-1-\eta<0`$. If $`a\ge l`$, then $`w_{j_l}^{(l,0)}(a,v)=w_{j_l}(a-l,v)\ge-v-A(a-l)\ge-v-A(\lfloor a/2\rfloor)`$ by (R0) and (A3), which exceeds the left side.

  *Case A.* Now $`\varepsilon_t=\rho`$, $`k`$ is unramified, $`p\ge5`$, $`s_{j_l}=0`$, $`t+J+1=l`$, and $`s=0`$ or $`t=0`$. Also $`N:=s_0+G\sum_{a=0}^{J}p^a<\beta_t`$, and for every $`a< l`$ with $`a\ne t`$: ($`\varepsilon_a\ne\rho`$ or $`\beta_a+V\le\eta`$), and $`\beta_a+W\le G`$ if $`t< a`$. Since $`l\le2J+1`$, $`t\le J`$, so $`A(t)=\eta`$. By (W5) and (W4):

  $`\displaystyle a< l,\ a\ne t\ \Longrightarrow\ u\ge-\eta\ \ (u\in U^T_{j_a}),\quad v\le\eta\ \ (v\in U^{T'}_{j_a});\qquad u\le\eta\ \ (u\in U^T_{j_t}).\qquad(\mathrm{G})`$

- (A-i) *A long-gap point at $`j_t`$.* Apply [the long-gap lemma](grh_points_over_nonempty_of_long_gap.md) to $`T`$ at the letter $`j_t`$ with $`l:=J+1`$, $`\kappa`$, $`s:=s_0`$, $`g:=G`$, $`\delta:=X`$, the above $`N`$, and $`A:=2b`$. Its hypotheses hold:
  - $`J+1>0`$ and $`k`$ is unramified.
  - $`j_t^{p^{-(J+1)}}=j_l`$ is a cut letter (Step 1), so by Step 4, $`p^\kappa E^{s_{j_l}}=p^\kappa`$ kills the cokernel there.
  - $`p^0E^{s_0}`$ kills the cokernel at $`j_t`$ by [the unramified annihilator](grh_kills_cokernel_of_is_unramified.md) with $`s=0`$, $`t=s_0`$. Its hypothesis holds: by hypothesis 8 ($`p\ge5`$) and (W6), every $`u\in U^T_j`$ satisfies $`u\le\beta_j+W\le(p-3)s_0`$.
  - The identity $`s_0+G\sum_{t'< J+1}p^{t'}=N`$ holds by definition.
  - For $`t'\le J`$ and $`u\in U^T_{j_{t+t'}}`$ we have $`u\le G`$. If $`t'=0`$, $`u\le\eta\le W\le G`$ by (G). If $`t'\ge1`$, then $`a=t+t'`$ satisfies $`t< a< l`$, so $`u\le\beta_a+W\le G`$ by (W1).
  - $`N<\beta_t\le2b`$ by hypothesis 5.
  - $`3e_k\le8e_k\le p^{J+1}`$, and $`e_k\cdot2b\le p^{J+1}X`$ by hypothesis 4.

  This gives a point $`y_0`$ of $`T`$ over $`p^{\kappa+4X}c`$ at $`j_t=i^{p^{-t}}`$ with exponents $`\sigma_{J+1}[u\mapsto\min(2b,-u-N)]`$ and depth $`\sigma_{J+1}[u\mapsto2b]`$. By [the Frobenius shift of points](grh_phi_pow_smul_mem_points_over.md) with shift $`t`$, $`\varphi^t\cdot y_0`$ is a point of $`T`$ over $`p^{\kappa+4X}c`$ at $`i`$ with exponents $`F_1=\sigma_{J+1}[\min(2b,-u-N)]^{(t,0)}`$ and depth $`D_1=\sigma_{J+1}[2b]^{(t,1)}`$. For $`a\ge t`$ the value is $`\sigma_{J+1}[\cdot](a-t,u)`$, where $`a-t< J+1`$ exactly when $`a< l`$. Explicitly:

  $`\displaystyle F_1(a,u)=\begin{cases}0&a< t\\ \min(2b,-u-N)&a=t\\ 0&t< a< l\\ -u&a\ge l\end{cases}\qquad D_1(a,u)=\begin{cases}1&a< t\\ 2b&a=t\\ 0&t< a< l\\ -u&a\ge l.\end{cases}`$

- (A-ii) *Depth and cost.* Take $`d(t,u)=2b`$, $`d(a,u)=s_l(a,u)+3A(\lfloor a/2\rfloor)`$ for $`a\ne t`$, and $`r=l`$. For $`a< l`$ with $`a\ne t`$ we have $`a\le2J`$, so $`d(a,u)=3\eta`$. For $`a\ge l`$, $`d(a,u)=-u+3A(\lfloor a/2\rfloor)`$. Let $`u\in U^T_{j_a}`$ and $`D_1(a,u)\le y< d(a,u)`$.
  - If $`a< l`$ and $`a\ne t`$, then $`y\in[0,3\eta)\subseteq[-N_a,N_a]`$ and $`a\le4J+1`$.
  - If $`a=t`$ there is no $`y`$.
  - If $`a\ge l`$, there is a $`y`$ only if $`A(\lfloor a/2\rfloor)>0`$, i.e. $`a\le4J+1`$ (A2), and then $`y\in[-u,-u+3\eta)`$. Use (W2). If $`|u|\le\eta`$, then $`y\in[-\eta,4\eta)\subseteq[-N_a,N_a]`$. If $`\varepsilon_a\ne\rho`$ and $`\beta_a\le u\le\beta_a+V`$, then $`y\in[-\beta_a-V,-\beta_a+3\eta)\subseteq[c_a-N_a,c_a+N_a]`$. If $`\varepsilon_a=\rho`$ and $`\beta_a\le-u\le\beta_a+V`$, then $`y\in[\beta_a,\beta_a+V+3\eta)\subseteq[c_a-N_a,c_a+N_a]`$. Here $`V+4\eta\le W\le N_a`$.

  So $`(a,y)\in\mathcal I`$. By Step 5 and (C), $`(\kappa+4X)+\sum_{\mathcal I}\mathrm{cost}\le25\kappa`$. The cost lemma, applied to $`\varphi^t\cdot y_0`$, gives a point $`x`$ of $`T`$ over $`p^{25\kappa}c`$ at $`i`$ with exponents $`I(F_1,d)`$ and depth $`d`$.
- (A-iii) *Exponents.* Here $`R^\rho_i(a,u)=\max(s_l(a,u),-u-A(a))`$. We show $`R^\rho_i(a,u)\le d(a,u)`$, and $`R^\rho_i(a,u)\le0`$ when $`F_1(a,u)\le0`$, for $`u\in U^T_{j_a}`$.
  - If $`a< l`$ and $`a\ne t`$: $`F_1=0`$, and $`R^\rho_i(a,u)=\max(0,-u-\eta)=0\le3\eta`$ by (G).
  - If $`a=t`$: $`R^\rho_i(t,u)=\max(0,-u-\eta)\le\beta_t+V\le2b`$ by (W1). If $`F_1(t,u)\le0`$, then $`-u-N\le0`$ because $`2b>0`$. So $`-u\le N<\beta_t`$, which rules out the third case of (W2) at $`j_t`$. The second case is ruled out by $`\varepsilon_t=\rho`$. Hence $`|u|\le\eta`$ and $`R^\rho_i(t,u)=0`$.
  - If $`a\ge l`$: $`R^\rho_i(a,u)=-u\le d(a,u)`$, and $`F_1(a,u)=-u\le0`$ gives $`R^\rho_i(a,u)\le0`$.

  As in (B-ii), $`x`$ is a point of $`T`$ over $`p^{25\kappa}c`$ at $`i`$ with exponents $`R^\rho_i`$ and depth $`d`$.
- (A-iv) *Cut.* $`\mathrm{cut}(j_l)`$ holds by Step 1.
- (A-v) *Main inequality.* The left side is $`\Lambda=s[a=0]-u-v-1-d(a,u)`$, and it suffices to show $`\Lambda<-v-A(a)`$, by (R0).
  - $`a=t`$: $`s[t=0]\le s_{j_t}`$ (as $`j_0=i`$), and $`-u\le\beta_t+V+\eta`$ by (W1). So $`s[t=0]-u+\eta\le\beta_t+s_{j_t}+V+2\eta\le2b`$ by hypothesis 5, and $`\Lambda\le-v-\eta-1<-v-A(t)`$.
  - $`a< l`$, $`a\ne t`$: if $`a=0`$ then $`t\ne0`$, so $`s=0`$. Thus $`s[a=0]=0`$, and by (G) $`\Lambda=-u-v-1-3\eta\le-v-1-2\eta<-v-\eta=-v-A(a)`$.
  - $`a\ge l`$: $`a\ge1`$, so $`\Lambda=-v-1-3A(\lfloor a/2\rfloor)\le-v-1-A(a)`$ by (A1).
- (A-vi) *Under $`Q_\rho(i)`$, which holds.*
  - $`s_l(a,u)\le R^\rho_i(a,u)`$, as in (B-v).
  - With $`r=l`$ and $`z_{j_l}=r_0`$ (as $`s_{j_l}=0`$), $`z_{j_l}^{(l,0)}(a,y')=0`$ for $`a< l`$ and $`=-y'`$ for $`a\ge l`$. So the left side of the shifted inequality is $`\Lambda'=-d(a,u)`$ for $`a< l`$, and $`\Lambda'=-u-v-1-d(a,u)`$ for $`a\ge l`$. The right side is $`\min(w_i(a,v),w^{(l,0)}_{j_l}(a,v))`$, where the second term is $`0`$ for $`a< l`$ and $`w_{j_l}(a-l,v)\ge-v-A(a-l)`$ for $`a\ge l`$.
  - $`a=t`$: $`\Lambda'=-2b<0`$. Also $`v+\eta\le\beta_t+V+2\eta<\beta_t+W\le2b`$ by (W1) and hypothesis 5, since $`V+2\eta< V+4\eta\le W`$. So $`-2b<-v-A(t)\le w_i(t,v)`$.
  - $`a< l`$, $`a\ne t`$: $`\Lambda'=-3\eta<0`$, and $`-3\eta<-v-\eta=-v-A(a)`$ because $`v\le\eta<2\eta`$ by (G).
  - $`a\ge l`$: $`\Lambda'=-v-1-3A(\lfloor a/2\rfloor)`$. This is $`<-v-A(a)`$ by (A1) and $`<-v-A(a-l)`$ by (A3).

In both cases the four requirements of a deep point hold, which proves the claim.

**Step 7. The walk.** Apply [the walk lemma](grh_scaled_cup_bounds_of_points_at_cuts.md) with:

- the predicate $`\mathrm{cut}`$ and $`Q(i)=Q_1(i)`$, i.e. $`\varepsilon_{i^{p^{-t_i}}}=1`$;
- the map $`l`$ of Step 1, $`o=R^1`$, $`o'=R^{-1}`$, and $`z=z'`$ with $`z_j=r_{-s_j}`$;
- $`e=e'=25\kappa`$, and $`\kappa`$ for the third side.

Its hypotheses hold:

- $`l_i`$ is the least positive $`a`$ with $`\mathrm{cut}(i^{p^{-a}})`$ (Step 1).
- Let $`\mathrm{cut}(i)`$. Step 6 with $`\rho=1`$ ($`T=S`$, $`T'=S'`$, $`\sigma=-1`$) gives a deep point of $`S`$ for $`(S',c,i,25\kappa,\mathrm{cut},l_i,R^1,R^{-1},z,Q(i))`$.
- Step 6 with $`\rho=-1`$ ($`T=S'`$, $`T'=S`$, $`\sigma=1`$) gives a deep point of $`S'`$ for $`(S,c',i,25\kappa,\mathrm{cut},l_i,R^{-1},R^1,z,Q_{-1}(i))`$. Since $`\varepsilon`$ takes values in $`\{\pm1\}`$, $`Q_{-1}(i)`$ is $`\neg Q(i)`$.
- By Step 4 and [the point from a cokernel annihilator](grh_points_over_nonempty_of_kills_cokernel.md), applied to the class $`1`$ of the third side, $`P^3`$ has a point over $`p^\kappa\cdot1`$ at $`i`$ with exponents $`z_i=r_{-s_i}`$ and depth $`z'_i=r_{-s_i}`$.
- $`w\mapsto z_i(a,w)`$ is antitone for every $`a`$ (Step 0).
- $`25\kappa+25\kappa+\kappa=51\kappa\le H`$ by hypothesis 10.

The walk lemma gives the scaled cup bound $`(H,c,c')`$ for $`P`$, for every $`c\in C_S`$ and $`c'\in C_{S'}`$. $`\blacksquare`$

## Formalization

```lean
variable {p} [j : ThePrime p] [Γ : GroupOverGp p] {k : KummerChart Γ} {O} {S S' :
  PairingSide O} (h : S.SidePairing S') {cut T : Letter → Prop} [DecidablePred T] {ε :
  Letter → ℤˣ} {s β : Letter → ℕ} {η V W X κ b n J s₀ G e K : ℕ} (hW : V + 4 * η ≤ W) (hU : ∀ i,
  IsInJumpWindow η (-ε i) (β i) V (S.U i) ∧ IsInJumpWindow η (ε i) (β i) V (S'.U i)) (hX :
  (J + 1 + k.differentExp + p.log (2 * b)) * n + k.differentExp * G ≤ X) (hκ : 12 * (J + 1)
  * X < κ) (hδ : k.e * (2 * b) ≤ p ^ (J + 1) * X) (h₈ : 8 * k.e ≤ p ^ (J + 1)) (hη : 1 ≤ η) (hs : W
  ≤ n ∧ W ≤ G ∧ ∀ i, β i + s i + W ≤ 2 * b) (hy : G ≤ (p - 1) * n) (hK : ∀ i, cut i → s i = 0 ∧ (∀ t
  ∈ Icc 1 J, β ((k.letterFrob ^ t) i) + W ≤ G) ∨ s i < β i ∧ IsUnramified ∧ 5 ≤ p ∧ s₀ ≤
  κ + s i) (hz : 5 ≤ p → ∀ i, β i + W ≤ (p - 3) * s₀)
include hs hz hy hδ h₈ hX hκ hK
include hW hη hU

variable (cut s b n J s₀ G) in
lemma SidePairing.scaledCupBounds_of_cut_windows (hd : ∀ i, s i + W ≤ p * n) (he : 51 * κ ≤ e) (hL :
  ∀ i : k.Letter, ∃ l ∈ Set.Ioc 0 (2 * J + 1), cut (i.stepBack l)) (H : ∀ i l, cut (i.stepBack l) →
  (∀ a ∈ Set.Ioo 0 l, ¬cut (i.stepBack a)) → ∃ t, (∀ a < l, ε (i.stepBack a) = ε (i.stepBack t) ∨
  β (i.stepBack a) + V ≤ η) ∨ k.IsUnramified ∧ 5 ≤ p ∧ s (i.stepBack l) = 0 ∧
  t + (J + 1) = l ∧ (s i = 0 ∨ t = 0) ∧ s₀ + G * ∑ a ∈ range (J + 1), p ^ a < β (i.stepBack t) ∧
  ∀ a < l, a ≠ t → (ε (i.stepBack a) ≠ ε (i.stepBack t) ∨ β (i.stepBack a) + V ≤ η) ∧
  (t < a → β (i.stepBack a) + W ≤ G)) c c' : h.ScaledCupBounds e c c' :=
```
