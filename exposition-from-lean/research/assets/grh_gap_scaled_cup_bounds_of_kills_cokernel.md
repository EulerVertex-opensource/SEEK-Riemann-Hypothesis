---
type: lemma
title: "Scaled cup bounds when the cokernels are killed and the jumps lie in windows"
status: draft
source:
  kind: note
depends_on: [grh_points_over_nonempty_of_kills_cokernel, grh_points_over_nonempty_of_no_multiple_near, grh_phi_pow_smul_mem_points_over, grh_kills_cokernel_of_is_unramified, grh_scaled_cup_bounds_of_points_at_cuts]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_different_exp, grh_pairing_side, grh_lift_pairing, grh_cup_bounds, grh_kills_cokernel, grh_no_multiple_near, grh_is_in_jump_window, grh_kummer_chart_is_unramified, grh_step_back, grh_frob_exponent, grh_std_exponent]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.SidePairing.scaledCupBounds_of_killsCokernel"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "331-350"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$ with homomorphism $`j\colon\Gamma\to G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$, with [letters](../definitions/grh_kummer_chart_letter.md) $`i\in\mathbb F_{p^f}^\times`$, ramification number $`e_k`$ (the natural number $`e`$ of its chart) and [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$. Let $`S`$ and $`S'`$ be [pairing sides](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with jump sets $`U_i,U'_i\subseteq\mathbb Z`$ at the letters $`i`$, class sets $`C_S,C_{S'}`$ and class maps $`\alpha_S,\alpha_{S'}`$, and let $`P`$ be a [pairing](../definitions/grh_lift_pairing.md) of the Galois lattices of $`S`$ and $`S'`$. For $`H\in\mathbb N`$, $`c\in C_S`$ and $`c'\in C_{S'}`$, say that the scaled cup bound $`(H,c,c')`$ holds for $`P`$ if for every topology on $`\Gamma`$ making $`j`$ an open embedding, the cup product under $`P`$ of $`\alpha_S(c)`$ and $`p^H\alpha_{S'}(c')`$ is a [continuous coboundary](../definitions/grh_cup_bounds.md).

The third side of $`P`$ is the pairing side whose lattice is the Tate dual $`(Y\otimes_OY')^\vee(1)`$ of the tensor product of the kernel lattices of $`S`$ and $`S'`$, with class set $`O`$ (trivial action), class map $`o\mapsto o\,c_P`$ for the cocycle $`c_P`$ of $`P`$, and jump sets $`\{0\}\cup\{-(u+u')-1:u\in U_i,\ u'\in U'_i\}`$. Let $`a,\kappa,\eta,W,H\in\mathbb N`$, let $`b`$ assign a natural number $`b_i`$ to each letter, and let $`\varepsilon`$ assign a sign $`\varepsilon_i\in\{\pm1\}`$ to each letter. Assume:

- for every letter $`i`$, the element $`p^\kappa E^a`$ [kills the cokernel](../definitions/grh_kills_cokernel.md) at $`i`$ for the third side of $`P`$, for $`S`$ and for $`S'`$;
- for every letter $`i`$, [no nonzero multiple](../definitions/grh_no_multiple_near.md) of $`p`$ lies within $`6(a+\eta+W)`$ of $`0`$, $`b_i`$ or $`-b_i`$;
- for every letter $`i`$, $`U_i`$ [lies in the jump window](../definitions/grh_is_in_jump_window.md) $`(\eta,-\varepsilon_i,b_i,W)`$ and $`U'_i`$ lies in the jump window $`(\eta,\varepsilon_i,b_i,W)`$;
- either no element of any $`U_i`$ or $`U'_i`$ lies in the integer interval $`[-a,0)`$, or $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md), $`p\ge5`$, $`\eta\ge1`$ and $`U'_i\subseteq[-\eta,0]`$ for every letter $`i`$;
- $`3\bigl(\kappa+(8\cdot6(a+\eta+W)+4)\,\delta_k\bigr)\le H`$.

Then the scaled cup bound $`(H,c,c')`$ holds for $`P`$, for every $`c\in C_S`$ and $`c'\in C_{S'}`$.

## Proof

Throughout, $`n=6(a+\eta+W)`$, $`\delta=\delta_k`$, and $`i^{p^{-m}}`$ is the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`m`$ times. All families below are maps $`\mathbb N\times\mathbb Z\to\mathbb Z`$ that do not depend on the letter. "Point of $`T`$ over $`p^ec`$ at $`i`$ with exponents $`o_1`$ and depth $`o`$" is meant as in [the walk lemma](grh_scaled_cup_bounds_of_points_at_cuts.md).

**Step 0. Notation and elementary facts.** For $`t\in\mathbb Z`$ let $`r_t(0,u)=t-u`$ and $`r_t(m,u)=-u`$ for $`m\ge1`$. Put $`D=r_{2a+\eta}`$, and let $`D^-(m,u)=D(\max(m-1,0),u)`$, so that $`D^-(0,u)=D^-(1,u)=2a+\eta-u`$ and $`D^-(m,u)=-u`$ for $`m\ge2`$. For families $`\ell,h`$ write $`I(\ell,h)(m,u)=\min(h(m,u),\iota)`$, with $`\iota=h(m,u)`$ if $`\ell(m,u)>0`$ and $`\iota=0`$ otherwise, as in [the deepening lemma](grh_points_over_nonempty_of_no_multiple_near.md). Let $`A=I(r_{-a},D)`$. For $`m\ge1`$ we have $`r_{-a}(m,u)=D(m,u)=-u`$, and $`\min(-u,0)=-u`$ when $`-u\le0`$, so $`A(m,u)=-u`$. For $`m=0`$, $`A(0,u)=2a+\eta-u`$ if $`u<-a`$, and $`A(0,u)=\min(2a+\eta-u,0)`$ if $`u\ge-a`$. This gives, for every $`v\in\mathbb Z`$:

- (a1) $`A(m,v)=-v`$ for $`m\ge1`$;
- (a2) $`A(0,v)>-a-\eta-v-1`$: if $`v<-a`$ this is $`2a+\eta-v>-a-\eta-v-1`$; if $`v\ge-a`$, also $`0>-a-\eta-v-1`$;
- (a3) $`A(0,v)\ge0`$ whenever $`v\le2a+\eta`$;
- (a4) $`A(0,v)>-v-1`$ whenever $`v\notin[-a,0)`$: if $`v<-a`$ then $`2a+\eta-v>-v-1`$; if $`v\ge0`$ then both $`2a+\eta-v`$ and $`0`$ exceed $`-v-1`$;
- (a5) $`\min(A(0,v),0)=\min(2a+\eta-v,0)`$, since for $`v<-a`$ both sides are $`0`$.

*Window fact.* If $`u`$ lies in a [jump window](../definitions/grh_is_in_jump_window.md) $`(\eta,\pm1,b_i,W)`$ and $`-a-u\le y<2a+\eta-u`$, then $`y\in W_n(b_i)\cup W_n(-b_i)`$, where $`W_n(b)=[-n,n]\cup[b-n,b+n]`$. Indeed, if $`|u|\le\eta`$ then $`-n\le-a-\eta\le y<2a+2\eta\le n`$. If $`b_i\le u\le b_i+W`$ then $`-b_i-n\le-b_i-W-a\le y<2a+\eta-b_i\le-b_i+n`$. If $`b_i\le-u\le b_i+W`$ then $`b_i-n\le b_i-a\le y<2a+\eta+b_i+W\le b_i+n`$. Also, every element of a set in the window $`(\eta,1,b_i,W)`$ is $`\ge-\eta`$, and every element of a set in the window $`(\eta,-1,b_i,W)`$ is $`\le\eta`$.

**Step 1. The point of $`S`$.** Fix a letter $`i`$. By hypothesis $`p^\kappa E^a`$ kills the cokernel at $`i`$ for $`S`$, so [the point from a cokernel annihilator](grh_points_over_nonempty_of_kills_cokernel.md) gives a point of $`S`$ over $`p^\kappa c`$ at $`i`$ with exponents $`r_{-a}`$ and depth $`r_{-a}`$. Apply [the deepening lemma](grh_points_over_nonempty_of_no_multiple_near.md) with $`n`$, $`b=b_i`$ (no nonzero multiple of $`p`$ lies within $`n`$ of $`0,\pm b_i`$ by hypothesis) and $`h=D`$. Its range condition holds. For $`m\ge1`$, $`r_{-a}(m,u)=-u=D(m,u)`$, so there is no $`y`$. For $`m=0`$ and $`u\in U_i`$, $`y`$ ranges over $`[-a-u,2a+\eta-u)`$, which lies in $`W_n(b_i)\cup W_n(-b_i)`$ by the window fact, as $`U_i`$ lies in the window $`(\eta,-\varepsilon_i,b_i,W)`$. We get a point of $`S`$ over $`p^{e}c`$ at $`i`$ with exponents $`A`$ and depth $`D`$, where $`e=\kappa+(8n+4)\delta`$.

**Step 2. The point of $`S'`$.** Fix a letter $`i`$.

*Case 1: no element of any $`U_j`$ or $`U'_j`$ lies in $`[-a,0)`$.* Repeat Step 1 for $`S'`$ and $`c'`$, using that $`p^\kappa E^a`$ kills the cokernel at $`i`$ for $`S'`$ and that $`U'_i`$ lies in the window $`(\eta,\varepsilon_i,b_i,W)`$. This gives a point of $`S'`$ over $`p^{e'}c'`$ at $`i`$ with exponents $`A`$ and depth $`D`$, where $`e'=\kappa+(8n+4)\delta`$.

*Case 2: $`k`$ is unramified, $`p\ge5`$, $`\eta\ge1`$ and $`U'_j\subseteq[-\eta,0]`$ for all letters $`j`$.* Every $`u\in U'_j`$ satisfies $`u\le0=(p-3)(0+0)`$. So [the unramified cokernel annihilator](grh_kills_cokernel_of_is_unramified.md) with $`s=t=0`$ shows that $`p^0E^0`$ kills the cokernel at $`i^{p^{-1}}`$ for $`S'`$. By [the point from a cokernel annihilator](grh_points_over_nonempty_of_kills_cokernel.md) there is a point of $`S'`$ over $`c'`$ at $`i^{p^{-1}}`$ with exponents $`r_0`$ and depth $`r_0`$. Apply the deepening lemma at the letter $`i^{p^{-1}}`$ with $`n`$, $`b=b_i`$, $`h=D`$. For $`m\ge1`$, $`r_0(m,u)=-u=D(m,u)`$. For $`m=0`$ and $`u\in U'_{i^{p^{-1}}}\subseteq[-\eta,0]`$, $`y\in[-u,2a+\eta-u)\subseteq[0,2a+2\eta)\subseteq[-n,n]`$. This gives a point $`w`$ of $`S'`$ over $`p^{(8n+4)\delta}c'`$ at $`i^{p^{-1}}`$ with exponents $`\ell_1=I(r_0,D)`$ and depth $`D`$. By [the Frobenius shift of points](grh_phi_pow_smul_mem_points_over.md) with $`l=1`$, $`\varphi\cdot w`$ is a point over $`p^{(8n+4)\delta}c'`$ at $`i`$ with exponents $`F=\ell_1^{(1,0)}`$ and depth $`D^{(1,1)}`$ ([shifted families](../definitions/grh_frob_exponent.md)). Here $`D^{(1,1)}(0,u)=1`$ and $`D^{(1,1)}(m,u)=D(m-1,u)=D^-(m,u)`$ for $`m\ge1`$. Apply the deepening lemma once more, at $`i`$ with $`n`$, $`b=b_i`$, $`h=D^-`$. For $`m\ge1`$ there is no $`y`$. For $`m=0`$ and $`u\in U'_i\subseteq[-\eta,0]`$, $`y\in[1,2a+\eta-u)\subseteq[-n,n]`$. We obtain a point of $`S'`$ over $`p^{e'}c'`$ at $`i`$ with exponents $`B=I(F,D^-)`$ and depth $`D^-`$, where $`e'=2(8n+4)\delta`$.

We compute $`B(m,u)`$ for $`u\in[-\eta,0]`$. First, $`\ell_1(m',u)=-u`$ for $`m'\ge1`$ (as for $`A`$), $`\ell_1(0,u)=2a+\eta-u>0`$ if $`u<0`$, and $`\ell_1(0,0)=\min(2a+\eta,0)=0`$. Hence:

- $`m=0`$: $`F(0,u)=0`$, so $`B(0,u)=\min(2a+\eta-u,0)=0`$.
- $`m=1`$: $`F(1,u)=\ell_1(0,u)`$. If $`u<0`$ this is positive and $`B(1,u)=D^-(1,u)=2a+\eta-u`$. If $`u=0`$ then $`B(1,0)=\min(2a+\eta,0)=0`$. In both cases $`B(1,u)\ge-u`$.
- $`m\ge2`$: $`F(m,u)=\ell_1(m-1,u)=-u`$ and $`D^-(m,u)=-u`$, so $`B(m,u)=-u`$.

**Step 3. The point of the third side.** For each letter $`i`$, $`p^\kappa E^a`$ kills the cokernel at $`i`$ for the third side of $`P`$. So [the point from a cokernel annihilator](grh_points_over_nonempty_of_kills_cokernel.md), applied to the class $`1\in O`$, gives a point of the third side over $`p^\kappa\cdot1`$ at $`i`$ with exponents $`z_i=r_{-a}`$ and depth $`z'_i=r_{-a}`$. For each $`m`$, $`w\mapsto r_{-a}(m,w)`$ is a constant minus $`w`$, hence antitone.

**Step 4. Applying the walk.** Apply [the walk lemma](grh_scaled_cup_bounds_of_points_at_cuts.md) with $`\mathrm{cut}`$ true at every letter, $`l(i)=1`$ for all $`i`$, $`z=z'=r_{-a}`$ at every letter, $`o_i=A`$, and the following choices. In case 1, $`Q(i)`$ is "$`\varepsilon_i=1`$", $`o'_i=A`$, and the deep point of $`S'`$ has $`d=D`$ and $`r=0`$. In case 2, $`Q(i)`$ is false, $`o'_i=B`$, and the deep point of $`S'`$ has $`d=D^-`$ and $`r=r_i`$, with $`r_i=1`$ if $`\varepsilon_i=1`$ and $`r_i=0`$ otherwise. In both cases the deep point of $`S`$ has $`d=D`$ and $`r=0`$. The points are those of Steps 1 to 3. Since $`\mathrm{cut}`$ is always true, the least positive $`a'`$ with $`\mathrm{cut}(i^{p^{-a'}})`$ is $`1=l(i)`$, and every condition $`\mathrm{cut}(i^{p^{-r}})`$ holds. The exponent condition holds: in case 1, $`e+e'+\kappa=3\kappa+2(8n+4)\delta`$; in case 2, $`e+e'+\kappa=2\kappa+3(8n+4)\delta`$. Both are at most $`3(\kappa+(8n+4)\delta)\le H`$. It remains to check the inequalities of the deep points (Step 5). The walk lemma then gives the scaled cup bound $`(H,c,c')`$ for $`P`$.

**Step 5. The inequalities.** Fix a letter $`i`$ and $`m\in\mathbb N`$, and put $`j=i^{p^{-m}}`$. Since $`z_{j'}=r_{-a}`$ for every letter $`j'`$, we have $`-z(0,-u-v-1)=a-u-v-1`$ and $`-z(m,-u-v-1)=-u-v-1`$ for $`m\ge1`$. Hence the left-hand sides are:

- with depth $`D`$: $`\Lambda(0)=-a-\eta-v-1`$ and $`\Lambda(m)=-v-1`$ for $`m\ge1`$;
- with depth $`D^-`$ and no shift: $`\Lambda^-(0)=-a-\eta-v-1`$, $`\Lambda^-(1)=-2a-\eta-v-1`$, and $`\Lambda^-(m)=-v-1`$ for $`m\ge2`$;
- with depth $`D^-`$ and shift $`r=1`$, that is $`-z^{(1,0)}(m,-u-v-1)-D^-(m,u)`$: $`\Lambda^1(0)=u-2a-\eta`$, $`\Lambda^1(1)=-a-\eta-v-1`$, and $`\Lambda^1(m)=-v-1`$ for $`m\ge2`$.

$`\Lambda`$ and $`\Lambda^-`$ are always at most $`-v-1<-v`$, which settles the term $`-v`$ in every main inequality. The term $`(o'_{i^{p^{-1}}})^{(1,0)}(m,v)`$ is $`0`$ for $`m=0`$ and $`o'(m-1,v)`$ for $`m\ge1`$, since $`o'`$ does not depend on the letter.

*Case 1, side $`S`$&#8203;* ($`u\in U_j`$, $`v\in U'_j`$, the other family is $`A`$). Main inequality: for $`m\ge1`$, $`-v-1<-v=A(m,v)`$ by (a1); for $`m=0`$, $`\Lambda(0)< A(0,v)`$ by (a2). Now assume $`\varepsilon_i=1`$. The [standard exponent](../definitions/grh_std_exponent.md) $`s_1(m,u)`$ equals $`-u=A(m,u)`$ for $`m\ge1`$. For $`m=0`$, $`u\in U_i`$ lies in the window $`(\eta,-1,b_i,W)`$, so $`u\le\eta`$, and $`s_1(0,u)=0\le A(0,u)`$ by (a3). Shifted inequality ($`r=0`$, left side $`\Lambda`$): for $`m=0`$ the right side is $`\min(A(0,v),0)`$. Here $`\Lambda(0)< A(0,v)`$ by (a2), and $`\Lambda(0)<0`$ because $`v\in U'_i`$ lies in the window $`(\eta,1,b_i,W)`$, so $`v\ge-\eta`$. For $`m=1`$ the right side is $`\min(-v,A(0,v))`$ with $`v\in U'_{i^{p^{-1}}}`$. As $`v\notin[-a,0)`$ by the case hypothesis, (a4) gives $`-v-1< A(0,v)`$. For $`m\ge2`$ the right side is $`\min(-v,A(m-1,v))=-v>-v-1`$.

*Case 1, side $`S'`$&#8203;* ($`u\in U'_j`$, $`v\in U_j`$, the other family is $`A`$, condition $`\neg Q(i)`$, i.e. $`\varepsilon_i=-1`$). The same computation applies with the roles of $`U`$ and $`U'`$ exchanged. The main inequality uses (a1) and (a2). For the standard exponent, $`u\in U'_i`$ lies in the window $`(\eta,\varepsilon_i,b_i,W)=(\eta,-1,b_i,W)`$, so $`u\le\eta`$ and (a3) applies. For the shifted inequality at $`m=0`$, $`v\in U_i`$ lies in the window $`(\eta,-\varepsilon_i,b_i,W)=(\eta,1,b_i,W)`$, so $`v\ge-\eta`$. At $`m=1`$, $`v\in U_{i^{p^{-1}}}`$ is not in $`[-a,0)`$, so (a4) applies.

*Case 2, side $`S`$&#8203;* ($`u\in U_j`$, $`v\in U'_j\subseteq[-\eta,0]`$, the other family is $`B`$, $`Q(i)`$ false). Only the main inequality is needed. For $`m=0`$: $`\Lambda(0)=-a-\eta-v-1\le-a-1<0=B(0,v)`$. For $`m=1`$: $`-v-1<-v\le B(1,v)`$. For $`m\ge2`$: $`-v-1<-v=B(m,v)`$.

*Case 2, side $`S'`$&#8203;* ($`u\in U'_j\subseteq[-\eta,0]`$, $`v\in U_j`$, the other family is $`A`$, $`\neg Q(i)`$ true). Main inequality, left side $`\Lambda^-`$: for $`m=0`$, (a2); for $`m=1`$, $`-2a-\eta-v-1<-v=A(1,v)`$; for $`m\ge2`$, $`-v-1<-v=A(m,v)`$. Standard exponent: $`s_1(0,u)=0\le B(0,u)=0`$, $`s_1(1,u)=-u\le B(1,u)`$, and $`s_1(m,u)=-u=B(m,u)`$ for $`m\ge2`$. Shifted inequality, right side $`\min(A(m,v),A^{(1,0)}(m,v))`$:

- $`m=0`$: by (a5) the right side is $`\min(2a+\eta-v,0)`$. If $`\varepsilon_i=-1`$ ($`r=0`$, left side $`\Lambda^-(0)=-a-\eta-v-1`$): $`v\in U_i`$ lies in the window $`(\eta,1,b_i,W)`$, so $`v\ge-\eta`$ and the left side is $`<0`$; it is also $`<2a+\eta-v`$. If $`\varepsilon_i=1`$ ($`r=1`$, left side $`\Lambda^1(0)=u-2a-\eta`$): $`u\le0`$ and $`\eta\ge1`$ give $`u-2a-\eta<0`$. Also $`v\in U_i`$ lies in the window $`(\eta,-1,b_i,W)`$, so $`v\le\eta`$ and $`2a+\eta-v\ge0>u-2a-\eta`$.
- $`m=1`$: the right side is $`\min(-v,A(0,v))`$. The left side is $`\Lambda^-(1)=-2a-\eta-v-1`$ or $`\Lambda^1(1)=-a-\eta-v-1`$. Both are $`\le-a-\eta-v-1< A(0,v)`$ by (a2), and both are $`<-v`$.
- $`m\ge2`$: the right side is $`\min(-v,A(m-1,v))=-v`$ by (a1), and the left side is $`-v-1`$ for $`r=0`$ and for $`r=1`$.

All hypotheses of the walk lemma hold, so the scaled cup bound $`(H,c,c')`$ holds for $`P`$ for every $`c\in C_S`$ and $`c'\in C_{S'}`$. $`\blacksquare`$

## Formalization

```lean
lemma SidePairing.scaledCupBounds_of_killsCokernel (hK : ∀ i, h.thirdSide.KillsCokernel i κ a ∧
  S.KillsCokernel i κ a ∧ S'.KillsCokernel i κ a) (hs : ∀ i, NoMultipleNear p (6 * (a + η + W)) (b
  i)) (hU : ∀ i, IsInJumpWindow η (-ε i) (b i) W (S.U i) ∧ IsInJumpWindow η (ε i) (b i) W (S'.U i))
  (h₀ : (∀ i u, u ∈ S.U i ∨ u ∈ S'.U i → u ∉ Ico (-↑a) 0) ∨ IsUnramified ∧ 5 ≤ p ∧ 1 ≤ η ∧ ∀ i,
  S'.U i ⊆ .Icc (-η) 0) (hH : 3 * (κ + (8 * (6 * (a + η + W)) + 4) * differentExp) ≤ H) c c' :
  h.ScaledCupBounds H c c' :=
```
