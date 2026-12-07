---
type: lemma
title: "Cup products are coboundaries on a submodule of small colength when there are few low jumps"
status: draft
source:
  kind: note
depends_on: [grh_exists_rel_length_deep_constants_le, grh_scaled_cup_bounds_of_points_at_cuts, grh_kills_cokernel_of_is_unramified, grh_points_over_nonempty_of_kills_cokernel, grh_points_over_nonempty_of_no_multiple_near, grh_mem_with_exponents_of_deep]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_is_unramified, grh_pairing_side, grh_kummer_chart_letter, grh_no_multiple_near, grh_is_in_jump_window, grh_jump_multiplicity, grh_lift_pairing, grh_cup_bounds, grh_step_back, grh_letter_frob, grh_ext_lattice, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_kills_cokernel, grh_different_exp, grh_std_exponent, grh_frob_exponent]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.exists_scaledCupBounds_few_low_jumps"
  module: "New.Lift.FewLowJumps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/FewLowJumps.lean"
  lines: "148-163"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) with $`p\ge5`$, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$ with structure map $`j\colon\Gamma\to G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with positive integer $`f`$ that is [unramified](../definitions/grh_kummer_chart_is_unramified.md). Let $`O`$ be coefficient data for $`k`$, and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over $`O`$ with kernel lattice $`Y`$, jump sets $`U_i`$, lattice $`C`$ and map $`\alpha_S\colon C\to Z^1_f(Y)`$. Let $`a,\eta,W\in\mathbb N`$ with $`\eta\ge1`$, and for every [letter](../definitions/grh_kummer_chart_letter.md) $`i\in\mathbb F_{p^f}^\times`$ let $`b_i,n_i,r_i\in\mathbb N`$ and a sign $`\varepsilon_i\in\{\pm1\}`$ be given. Assume that for every letter $`i`$:

1. $`b_i+W+\eta\le(p-3)a`$ and $`6(a+\eta+W)< b_i`$;
2. [no nonzero multiple](../definitions/grh_no_multiple_near.md) of $`p`$ lies within $`6(a+\eta+W)`$ of $`0`$, $`b_i`$ or $`-b_i`$;
3. $`U_i`$ [lies in the jump window](../definitions/grh_is_in_jump_window.md) $`(\eta,\varepsilon_i,b_i,W)`$;
4. with $`m_Y(i,u)`$ the [jump multiplicity](../definitions/grh_jump_multiplicity.md) of $`Y`$,

```math
\sum_{u=-\eta}^{\eta}f\,m_Y(i,u)\le n_i,\qquad \sum_{u\in U_i}f\,m_Y(i,u)\le r_i .
```

Then there is a $`\mathbb Z_p`$-submodule $`V\subseteq C`$ whose relative length satisfies

```math
\mathrm{length}_{\mathbb Z_p}(C/C\cap V)\le 11\sum_{i}\bigl(n_i(a+1)+r_i(W+1)\bigr),
```

the sum running over all letters, with the following property. Let $`T`$ be any pairing side over $`O`$, with lattice $`C_T`$ and map $`\alpha_T`$, whose jump sets $`U^T_i`$ lie in the jump window $`(\eta,-\varepsilon_i,b_i,W)`$ for every letter $`i`$, and let $`P`$ be any [pairing](../definitions/grh_lift_pairing.md) between the kernel lattices of $`T`$ and of $`S`$. Then for every $`c\in C_T`$, every $`d\in V`$ and every topology on $`\Gamma`$ for which $`j`$ is an open embedding, the cup product under $`P`$ of $`\alpha_T(c)`$ and $`\alpha_S(d)`$ satisfies the [continuous coboundary condition](../definitions/grh_cup_bounds.md).

## Proof

**Notation.** Put $`N=6(a+\eta+W)`$. For a letter $`j`$, $`U_j`$ are the jump sets of $`S`$, and $`U^T_j`$ are those of a pairing side $`T`$ as in the statement. Write $`i'=i^{p^{-1}}`$ for the letter [stepped back once](../definitions/grh_step_back.md). For $`t\in\mathbb Z`$ let $`r_t(0,u)=t-u`$ and $`r_t(m,u)=-u`$ for $`m\ge1`$. For families $`\ell,h\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ let $`I(\ell,h)(m,u)=h(m,u)`$ if $`\ell(m,u)>0`$ and $`I(\ell,h)(m,u)=\min(h(m,u),0)`$ otherwise. This is the improved family of [grh_mem_with_exponents_of_deep](grh_mem_with_exponents_of_deep.md) and [grh_points_over_nonempty_of_no_multiple_near](grh_points_over_nonempty_of_no_multiple_near.md). Let $`D_i`$ and $`\mathcal D_i(t,c)\subseteq W(C^\flat)\otimes_{\mathbb Z_p}C`$ be the family and the module of deep constants defined in [grh_exists_rel_length_deep_constants_le](grh_exists_rel_length_deep_constants_le.md), and let $`\phi_i\colon C\to W(C^\flat)\otimes_{\mathbb Z_p}C`$ be the $`\mathbb Z_p`$-linear map $`c\mapsto\mathrm{pr}_i(1\otimes c)`$, the [constant](../definitions/grh_constant_at.md) at $`i`$.

*Window facts.* By condition 3 and the hypothesis on $`T`$, for every letter $`j`$ we have

```math
U_j\subseteq[-\eta,\eta]\cup\varepsilon_j[b_j,b_j+W],\qquad U^T_j\subseteq[-\eta,\eta]\cup(-\varepsilon_j)[b_j,b_j+W].
```

Call a jump *low* if it lies in $`[-\eta,\eta]`$ and *far* otherwise. From condition 1, $`b_j>N\ge6\eta\ge\eta`$. Hence every $`u\in U_j\cup U^T_j`$ satisfies $`|u|\le b_j+W`$. Let $`u\in U_j`$ and $`v\in U^T_j`$, or $`u\in U^T_j`$ and $`v\in U_j`$. If both are far they have opposite signs, so $`|u+v|\le W`$. If both are low, $`|u+v|\le2\eta`$. If exactly one is far, then $`b_j-\eta\le|u+v|\le b_j+W+\eta`$, and in particular $`|u+v|>a`$, because $`b_j-\eta>N-\eta\ge a`$.

*Explicit families.* Directly from the definitions:

- $`z:=I(r_{-a},r_a)`$ has $`z(m,w)=-w`$ for $`m\ge1`$. For $`m=0`$ it is $`a-w`$ if $`w<-a`$, $`0`$ if $`-a\le w\le a`$, and $`a-w`$ if $`w>a`$.
- $`o:=I(r_{-a},r_{2a+\eta})`$ has $`o(m,v)=-v`$ for $`m\ge1`$. For $`m=0`$ it is $`2a+\eta-v`$ if $`v<-a`$, and $`\min(0,2a+\eta-v)`$ if $`v\ge-a`$.
- $`o'_i:=I(r_0,D_i)`$. If $`\varepsilon_i=1`$: $`o'_i(m,u)=-u`$ for $`m\ge1`$, and $`o'_i(0,u)`$ is $`2a+\eta-u`$ if $`u<0`$ and $`\min(0,2a+\eta-u)`$ if $`u\ge0`$. If $`\varepsilon_i=-1`$: $`o'_i(0,u)`$ is $`b_i+W+2a`$ if $`u<0`$ and $`0`$ if $`u\ge0`$. Next, $`o'_i(1,u)`$ is $`D_i(1,u)`$ if $`u<0`$ and $`\min(D_i(1,u),0)`$ if $`u\ge0`$. Finally $`o'_i(m,u)=-u`$ for $`m\ge2`$.

The checks for $`m\ge1`$ use that $`I(r_s,h)(m,u)=-u`$ whenever $`h(m,u)=-u`$: if $`-u>0`$ the value is $`-u`$, and otherwise it is $`\min(-u,0)=-u`$. If $`\varepsilon_i=1`$, then $`D_i(1,u)=r_{2a+\eta}(1,u)=-u`$. If $`\varepsilon_i=-1`$, then $`D_i(1,u)=W+1-u+2a\,\mathbf{1}_{\{|u|\le\eta\}}\ge W+1-u`$. Thus $`D_i(1,u)>-u-1`$ for either sign.

For an integer $`s`$ put $`\varphi(s)=-z(0,-s-1)`$. Then $`\varphi(s)=-a-s-1`$ if $`s\ge a`$ or $`s\le-a-1`$, and $`\varphi(s)=0`$ if $`-a\le s\le a-1`$. $`\quad(\ast)`$

**Step 1 (the submodule).** Put $`V_i=\phi_i^{-1}\bigl(\mathcal D_i(0,D_i)\bigr)\subseteq C`$ and $`V=\bigcap_iV_i`$, the intersection over the finitely many letters $`i\in\mathbb F_{p^f}^\times`$. This is a $`\mathbb Z_p`$-submodule of $`C`$, so $`C\cap V=V`$.

**Step 2 (colength).** The map $`C/V\to\prod_iC/V_i`$ is injective, so $`\mathrm{length}(C/V)\le\sum_i\mathrm{length}(C/V_i)`$. For each $`i`$, the composite $`C\xrightarrow{\phi_i}\phi_i(C)\to\phi_i(C)/(\phi_i(C)\cap\mathcal D_i(0,D_i))`$ is surjective with kernel $`V_i`$. Hence $`\mathrm{length}(C/V_i)=\mathrm{length}\bigl(\mathrm{pr}_i(1\otimes C)/(\mathrm{pr}_i(1\otimes C)\cap\mathcal D_i(0,D_i))\bigr)`$. The hypotheses of [grh_exists_rel_length_deep_constants_le](grh_exists_rel_length_deep_constants_le.md) are exactly ours ($`p\ge5`$, $`k`$ unramified, conditions 1–4). That lemma bounds the last length by $`(2a+1)n_i+3(W+1)r_{i'}+6a\,n_{i'}`$. The map $`i\mapsto i'`$ is a bijection of the letters, being the inverse of the [Frobenius permutation](../definitions/grh_letter_frob.md). So $`\sum_in_{i'}=\sum_in_i`$ and $`\sum_ir_{i'}=\sum_ir_i`$, and

```math
\mathrm{length}(C/V)\le\sum_i\bigl((8a+1)n_i+3(W+1)r_i\bigr)\le11\sum_i\bigl(n_i(a+1)+r_i(W+1)\bigr),
```

since $`8a+1\le11(a+1)`$ and $`3\le11`$.

**Step 3 (setting up the walk).** Fix $`T`$, $`P`$, $`c\in C_T`$ and $`d\in V`$ as in the statement. Apply [grh_scaled_cup_bounds_of_points_at_cuts](grh_scaled_cup_bounds_of_points_at_cuts.md) with first side $`T`$, second side $`S`$, $`c`$, $`c'=d`$ and the following choices:

- $`\mathrm{cut}\equiv`$ true and $`l\equiv1`$, so $`l(i)=1`$ is the least positive $`a`$ with $`\mathrm{cut}(i^{p^{-a}})`$;
- $`Q(i)\iff\varepsilon_i=1`$;
- the families $`o_i=o`$, $`o'_i=I(r_0,D_i)`$, $`z_i=z`$ and $`z'_i=r_a`$ (so $`o`$ and $`z`$ do not depend on $`i`$);
- $`e=e'=\kappa=E=0`$.

Since $`k`$ is unramified, $`\delta_k=0`$. The resulting scaled cup bound $`(0,c,d)`$ says that for every topology making $`j`$ an open embedding, the cup product under $`P`$ of $`\alpha_T(c)`$ and $`p^0\alpha_S(d)=\alpha_S(d)`$ is a continuous coboundary, which is the claim. For each letter $`i`$ we must supply three points and check the inequalities. This is done in Steps 4–7. The antitonicity of $`w\mapsto z(m,w)`$ is read off from the explicit formula: for $`m\ge1`$ it is $`-w`$, and for $`m=0`$ the values decrease on $`w<-a`$ (down to $`2a+1`$ at $`w=-a-1`$), equal $`0`$ on $`[-a,a]`$, and are negative and decreasing for $`w>a`$.

**Step 4 (the point of $`T`$).** Every $`u\in U^T_j`$ satisfies $`u\le b_j+W\le b_j+W+\eta\le(p-3)a`$ by condition 1, with $`p-3\ge2`$. So [grh_kills_cokernel_of_is_unramified](grh_kills_cokernel_of_is_unramified.md) with $`s=0`$, $`t=a`$ shows that the power $`E_k^a`$ of the [chart element](../definitions/grh_chart_e.md) $`E_k`$ kills the cokernel of $`T`$ at $`i`$. By [grh_points_over_nonempty_of_kills_cokernel](grh_points_over_nonempty_of_kills_cokernel.md) there is a point of $`T`$ over $`c`$ at $`i`$ with exponents $`r_{-a}`$ and depth $`r_{-a}`$. Next apply [grh_points_over_nonempty_of_no_multiple_near](grh_points_over_nonempty_of_no_multiple_near.md) with $`n=N`$, $`b=b_i`$ and $`h=r_{2a+\eta}`$. Condition 2 at $`i`$ gives the no-multiple hypothesis. For the range hypothesis, the interval $`r_{-a}(m,u)\le y< r_{2a+\eta}(m,u)`$ is empty for $`m\ge1`$. For $`m=0`$ and $`u\in U^T_i`$ it is $`-a-u\le y\le2a+\eta-u-1`$, and there are three cases.

- $`u`$ low: $`y\in[-a-\eta,2a+2\eta]\subseteq[-N,N]`$.
- $`u`$ far and $`\varepsilon_i=1`$, so $`-u\in[b_i,b_i+W]`$: $`y\in[b_i-a,b_i+W+2a+\eta]\subseteq[b_i-N,b_i+N]`$.
- $`u`$ far and $`\varepsilon_i=-1`$, so $`u\in[b_i,b_i+W]`$: $`y\in[-b_i-W-a,-b_i+2a+\eta]\subseteq[-b_i-N,-b_i+N]`$.

So we get a point of $`T`$ over $`p^{(8N+4)\delta_k}c=c`$ at $`i`$ with exponents $`o=I(r_{-a},r_{2a+\eta})`$ and depth $`r_{2a+\eta}`$. This is the point in $`T`$'s deep point, with $`d`$-family $`r_{2a+\eta}`$ and $`r=0`$; $`\mathrm{cut}(i)`$ holds.

**Step 5 (the point of the third side).** The jumps of the third side at $`j`$ are $`0`$ and $`w=-(u+v)-1`$ with $`u\in U^T_j`$, $`v\in U_j`$. By the window facts, $`-(u+v)-1\le\max(2\eta,W,b_j+W+\eta)\le b_j+W+\eta\le(p-3)a`$, and $`0\le(p-3)a`$. So as in Step 4, $`E_k^a`$ kills the cokernel of the third side at $`i`$, and there is a point over $`1`$ at $`i`$ with exponents and depth $`r_{-a}`$. Apply the no-multiple-near lemma with $`n=N`$, $`b=b_i`$, $`h=r_a`$. For $`m\ge1`$ the range is empty. For $`m=0`$ and the jump $`0`$ it is $`[-a,a-1]\subseteq[-N,N]`$. For $`w=-(u+v)-1`$ it is $`y\in[u+v+1-a,\,u+v+a]`$. If $`|u+v|\le\max(2\eta,W)`$, this lies in $`[-N,N]`$. Otherwise $`\pm(u+v)\in[b_i-\eta,b_i+W+\eta]`$, so $`y`$ lies in $`[b_i-N,b_i+N]`$ or in $`[-b_i-N,-b_i+N]`$. This gives a point of the third side over $`p^{(8N+4)\delta_k}\cdot1=1`$ at $`i`$ with exponents $`z=I(r_{-a},r_a)`$ and depth $`z'_i=r_a`$.

**Step 6 (the point of $`S`$).** Since $`d\in V\subseteq V_i`$, we have $`\phi_i(d)\in\mathcal D_i(0,D_i)`$. By the definition of $`\mathcal D_i(0,D_i)`$ there is an $`x\in\mathfrak M^{\mathrm{loc}}\cap X^{r_0}_i`$ with $`\pi_W(x)=\mathrm{pr}_i(1\otimes d)`$ and $`g\cdot x-x\in X^{D_i}_i`$ for all $`g\in\Gamma'`$. By [grh_mem_with_exponents_of_deep](grh_mem_with_exponents_of_deep.md) with $`\ell=r_0`$ and $`h=D_i`$, also $`x\in X^{I(r_0,D_i)}_i`$. So $`x`$ is a point of $`S`$ over $`p^0d`$ at $`i`$ with exponents $`o'_i`$ and depth $`D_i`$. This is the point in $`S`$'s deep point, with $`d`$-family $`D_i`$ and $`r=1`$; $`\mathrm{cut}(i')`$ holds.

**Step 7 (the inequalities).** Put $`w=-u-v-1`$. In the cup lemma, $`T`$'s conditions at level $`m`$ range over $`u\in U^T_{i^{p^{-m}}}`$ and $`v\in U_{i^{p^{-m}}}`$:

- (A1) $`-z(m,w)-r_{2a+\eta}(m,u)<\min(-v,o'_i(m,v))`$;
- if $`\varepsilon_i=1`$, also (A2) $`s_1(m,u)\le o(m,u)`$, where $`s_1`$ is the [standard exponent](../definitions/grh_std_exponent.md);
- if $`\varepsilon_i=1`$, also (A3) $`-z(m,w)-r_{2a+\eta}(m,u)<\min\bigl(o'_i(m,v),(o'_{i'})^{(1,0)}(m,v)\bigr)`$, since $`z^{(0,0)}=z`$.

$`S`$'s conditions range over $`u\in U_{i^{p^{-m}}}`$ and $`v\in U^T_{i^{p^{-m}}}`$:

- (B1) $`-z(m,w)-D_i(m,u)<\min(-v,o(m,v))`$;
- if $`\varepsilon_i=-1`$, also (B2) $`s_1(m,u)\le o'_i(m,u)`$;
- if $`\varepsilon_i=-1`$, also (B3) $`-z^{(1,0)}(m,w)-D_i(m,u)<\min(o(m,v),o^{(1,0)}(m,v))`$.

Here $`(\cdot)^{(1,0)}`$ is the [shifted family](../definitions/grh_frob_exponent.md).

*Level $`m\ge2`$.* All of $`z(m,\cdot)`$, $`z^{(1,0)}(m,\cdot)`$, $`r_{2a+\eta}(m,\cdot)`$, $`D_i(m,\cdot)`$, $`o(m,\cdot)`$, $`o^{(1,0)}(m,\cdot)`$ and $`o'_i(m,\cdot)`$ are $`u\mapsto-u`$. So each left side of (A1), (A3), (B1), (B3) equals $`w+u=-v-1<-v`$, and (A2), (B2) read $`-u\le-u`$. The one remaining term is $`(o'_{i'})^{(1,0)}(2,v)=o'_{i'}(1,v)`$. If $`\varepsilon_{i'}=1`$ it is $`-v`$. If $`\varepsilon_{i'}=-1`$ it is $`D_{i'}(1,v)>-v-1`$ when $`v<0`$, and $`\min(D_{i'}(1,v),0)>-v-1`$ when $`v\ge0`$. For $`m\ge3`$ this term is $`-v`$.

*Level $`m=1`$&#8203;* (jumps at $`i'`$). Here $`z(1,w)=-w`$, $`r_{2a+\eta}(1,u)=-u`$, $`o(1,v)=-v`$, $`z^{(1,0)}(1,\cdot)=z(0,\cdot)`$, $`o^{(1,0)}(1,\cdot)=o(0,\cdot)`$ and $`(o'_{i'})^{(1,0)}(1,\cdot)=o'_{i'}(0,\cdot)`$.

- (A1): the left side is $`-v-1`$. We have $`o'_i(1,v)=-v`$ if $`\varepsilon_i=1`$, and $`o'_i(1,v)>-v-1`$ if $`\varepsilon_i=-1`$ (as at level $`2`$).
- (A2): $`-u\le-u`$.
- (A3): we need $`-v-1< o'_{i'}(0,v)`$ for $`v\in U_{i'}`$. If $`v\ge0`$ both cases give $`o'_{i'}(0,v)\ge\min(0,2a+\eta-v)>-v-1`$. If $`v<0`$ and $`\varepsilon_{i'}=1`$, it is $`2a+\eta-v`$. If $`v<0`$ and $`\varepsilon_{i'}=-1`$, it is $`b_{i'}+W+2a>b_{i'}+W-1\ge-v-1`$.
- (B1): the left side is $`-u-v-1-D_i(1,u)<-v`$, because $`D_i(1,u)=-u`$ if $`\varepsilon_i=1`$ and $`D_i(1,u)\ge W+1-u`$ if $`\varepsilon_i=-1`$.
- (B2): if $`u<0`$, $`o'_i(1,u)=D_i(1,u)>-u`$. If $`u\ge0`$, $`o'_i(1,u)=\min(D_i(1,u),0)\ge-u`$.

(B3) is the case where the exact shape of $`D_i`$ matters ($`\varepsilon_i=-1`$, $`u\in U_{i'}`$, $`v\in U^T_{i'}`$). Its left side is $`L=\varphi(u+v)-W-1+u-2a\,[\,|u|\le\eta\,]`$, and we need $`L<-v`$ and $`L< o(0,v)`$. If $`v<-a`$, then $`o(0,v)=2a+\eta-v>-v`$, so it suffices to prove $`L<-v`$, and also $`L<0`$ when $`v\ge-a`$. By $`(\ast)`$ there are two cases.

- $`u+v\ge a`$ or $`u+v\le-a-1`$: then $`L=-a-v-W-2-2a[\cdot]\le-a-v-W-2<-v`$. If $`v\ge-a`$, also $`L\le-W-2<0`$.
- $`-a\le u+v\le a-1`$: then $`L=u-W-1-2a[\,|u|\le\eta\,]`$. By the window facts at $`i'`$, $`u`$ and $`v`$ are not one low and one far, since then $`|u+v|>a`$.
  - If $`u`$ is low: $`L<-v`$ because $`u+v\le a-1<2a+W+1`$. If $`v\ge-a`$, then $`u\le a-1-v\le2a-1`$, so $`L<0`$.
  - If both are far: $`|u+v|\le W`$ gives $`L<-v`$. If $`v\ge-a`$, then $`v`$ is not in $`-\varepsilon_{i'}\cdot[b_{i'},b_{i'}+W]\subseteq(-\infty,-b_{i'}]`$ when $`\varepsilon_{i'}=1`$. So $`\varepsilon_{i'}=-1`$, $`u<0`$ and $`L<0`$.

*Level $`m=0`$&#8203;* (jumps at $`i`$). Here $`-z(0,w)=\varphi(u+v)`$ and $`r_{2a+\eta}(0,u)=2a+\eta-u`$.

For (A1) and (A3), let $`L=\varphi(u+v)-2a-\eta+u`$ with $`u\in U^T_i`$, $`v\in U_i`$. By $`(\ast)`$, either $`L=-3a-\eta-v-1`$, or $`-a\le u+v\le a-1`$ and $`L=u-2a-\eta`$. In both cases $`L<-v`$, since $`u+v\le a-1<2a+\eta`$ in the second.

- (A1), $`\varepsilon_i=1`$: $`o'_i(0,v)\ge\min(0,2a+\eta-v)`$ and $`-v\le2a+\eta-v`$, so we need $`L<0`$ when $`v\ge0`$. This holds: $`-3a-\eta-v-1<0`$, and $`u\le\eta<2a+\eta`$ because $`u\in U^T_i`$ with $`\varepsilon_i=1`$ is low or negative.
- (A1), $`\varepsilon_i=-1`$, $`v<0`$: here $`o'_i(0,v)=b_i+W+2a`$. In the first case $`L\le-3a-\eta-1+(b_i+W)< b_i+W+2a`$, using $`-v\le b_i+W`$. In the second case $`L\le b_i+W-2a-\eta`$, using $`u\le b_i+W`$.
- (A1), $`\varepsilon_i=-1`$, $`v\ge0`$: here $`o'_i(0,v)=0`$, and $`L<0`$ because $`u\le a-1-v\le a-1`$ in the second case.
- (A2), $`\varepsilon_i=1`$: $`s_1(0,u)=0\le o(0,u)`$, since $`o(0,u)>0`$ for $`u<-a`$, and $`u\le\eta\le2a+\eta`$ otherwise.
- (A3), $`\varepsilon_i=1`$: $`L< o'_i(0,v)`$ by (A1), and $`(o'_{i'})^{(1,0)}(0,v)=0`$, and $`L<0`$ because $`v\ge-\eta`$ for $`v\in U_i`$ gives $`-3a-\eta-v-1\le-3a-1`$, and $`u\le\eta`$.

For (B1) take $`u\in U_i`$ and $`v\in U^T_i`$. If $`v<-a`$ it suffices to show $`L<-v`$, because $`o(0,v)=2a+\eta-v>-v`$; if $`v\ge-a`$, then $`o(0,v)=\min(0,2a+\eta-v)`$ and we also need $`L<0`$ (the bound $`L<2a+\eta-v`$ follows from $`L<-v`$).

- (B1), $`\varepsilon_i=1`$: $`L=\varphi(u+v)-2a-\eta+u`$ has the same two forms as above, so $`L<-v`$. If $`v\ge-a`$, then $`-3a-\eta-v-1\le-2a-\eta-1<0`$, and in the second case $`u\le a-1-v\le2a-1<2a+\eta`$.
- (B1), $`\varepsilon_i=-1`$: $`L=\varphi(u+v)-b_i-W-2a`$. In the first case $`L=-3a-u-v-1-b_i-W<-v`$ since $`-u\le b_i+W`$. If $`v\ge-a`$, also $`L<0`$, since $`-u-v\le b_i+W+a`$. In the second case $`L=-b_i-W-2a<-v`$, since $`v\le b_i+W`$, and $`L<0`$.
- (B2), $`\varepsilon_i=-1`$: $`s_1(0,u)=0\le o'_i(0,u)\in\{b_i+W+2a,0\}`$.
- (B3), $`\varepsilon_i=-1`$: $`z^{(1,0)}(0,\cdot)=0=o^{(1,0)}(0,\cdot)`$, so $`L=-b_i-W-2a<0`$. For $`o(0,v)`$: if $`v<-a`$ it is positive. Otherwise $`L<2a+\eta-v`$ because $`v\le b_i+W`$.

So every hypothesis of the walk lemma holds for every letter $`i`$, with $`e+e'+\kappa=0\le E`$. The lemma gives the scaled cup bound $`(0,c,d)`$ for $`P`$, and Step 2 gives the colength bound. $`\blacksquare`$

## Formalization

```lean
lemma exists_scaledCupBounds_few_low_jumps (hη : 1 ≤ η) : ∃ V : Submodule ℤ_[p] _, relLength ⊤ V ≤
  ↑(11 * ∑ i, (n i * (a + 1) + r i * (W + 1))) ∧ ∀ T (P : SidePairing T S) c, (∀ i,
  IsInJumpWindow η (-ε i) (b i) W (T.U i)) → ∀ d ∈ V, P.ScaledCupBounds 0 c d :=
```
