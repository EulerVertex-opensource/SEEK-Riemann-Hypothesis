---
type: lemma
title: "A point over a class from a long gap of small jumps"
status: draft
source:
  kind: note
depends_on: [grh_points_over_nonempty_of_kills_cokernel, grh_frob_e_unit_zpow_mem_with_exponents, grh_frob_e_unit_pow_smul, grh_frob_e_eq, grh_phi_pow_smul_z, grh_mem_with_exponents_of_le, grh_mem_with_exponents_std_exponent_iff, grh_frame_theorem, grh_mem_letter_part_iff_letter_proj, grh_letter_proj_mem_with_exponents, grh_comp_letter_proj_mem_forms, grh_mem_with_exponents_of_deep, grh_mem_with_exponents_of_mem_hodge_fil, grh_value_at_smul_sub, grh_smul_sub_mem_with_exponents, grh_gal_smul_letter_proj, grh_constant_at_mem_loc_letter_part, grh_exists_lift_of_mem_lift_ideal, grh_phi_pow_mem_lift_ideal_iff, grh_frob_e_unit_zpow_smul_mem_kisin_loc]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_pairing_side, grh_ext_lattice, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_step_back, grh_kills_cokernel, grh_kummer_chart_is_unramified, grh_std_exponent, grh_chart_s, grh_chart_e, grh_frob_e, grh_frob_e_unit, grh_jump_lattice, grh_triv_lattice, grh_kisin_loc_ainf, grh_letter_part, grh_letter_proj, grh_jump_lattice_forms, grh_kisin_ainf, grh_frob_kisin_ainf, grh_value_field_points, grh_value_field, grh_lift_ideal]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.pointsOver_nonempty_of_long_gap"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "460-496"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with distinguished subgroup $`\Gamma'`$, chart element $`E`$ and ramification number $`e_k`$ (the natural number $`e`$ of its chart), and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with class set $`C_S`$ and jump sets $`U_j`$ at the letters $`j`$. Write $`L^{\mathrm{ext}}_S`$ for its [extension jump lattice](../definitions/grh_ext_lattice.md), $`X=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S`$ for its ambient module with the [semilinear action](../definitions/grh_semilinear_act.md) of the Frobenius group, and $`\pi_W`$ for the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$.

For a [letter](../definitions/grh_kummer_chart_letter.md) $`i`$, $`e\in\mathbb N`$, $`c\in C_S`$ and families $`o_1,o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, a *point of $`S`$ over $`p^ec`$ at $`i`$ with exponents $`o_1`$ and depth $`o`$&#8203;* is an $`x\in X`$ with $`x\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$ ([localized Kisin module](../definitions/grh_kisin_loc.md)), $`\pi_W(x)=p^e\mathrm{pr}_i(1\otimes c)`$ ([constant](../definitions/grh_constant_at.md) at $`i`$), $`x\in X^{o_1}_i(L^{\mathrm{ext}}_S)`$ ([letter submodule with exponents](../definitions/grh_with_exponents.md)), and $`g\cdot x-x\in X^{o}_i(L^{\mathrm{ext}}_S)`$ for every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$.

For $`l\in\mathbb N`$ and a function $`\phi\colon\mathbb Z\to\mathbb Z`$, let $`\sigma_l[\phi]\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ be the standard family of level $`l`$ raised by $`\phi`$ at $`E`$:

```math
\sigma_l[\phi](a,u)=s_l(a,u)+\begin{cases}\phi(u)&\text{if }a=0,\\0&\text{if }a>0,\end{cases}
```

where $`s_l(a,u)`$ is the [standard exponent](../definitions/grh_std_exponent.md) ($`0`$ for $`a< l`$ and $`-u`$ for $`a\ge l`$).

Let $`i`$ be a letter, $`c\in C_S`$, and $`l,\kappa,s,g,\delta,N,A\in\mathbb N`$; write $`i^{p^{-t}}`$ for the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`t`$ times. Assume:

- $`l>0`$ and $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md);
- $`p^\kappa=p^\kappa E^0`$ [kills the cokernel](../definitions/grh_kills_cokernel.md) at $`i^{p^{-l}}`$ for $`S`$, and $`E^s=p^0E^s`$ kills the cokernel at $`i`$ for $`S`$;
- $`s+g\sum_{t=0}^{l-1}p^t=N`$;
- for every $`t< l`$, every $`u\in U_{i^{p^{-t}}}`$ satisfies $`u\le g`$;
- $`N< A`$, $`3e_k\le p^l`$ and $`e_kA\le p^l\delta`$.

Then there is a point of $`S`$ over $`p^{\kappa+4\delta}c`$ at $`i`$ with exponents $`\sigma_l[u\mapsto\min(A,-u-N)]`$ and depth $`\sigma_l[u\mapsto A]`$.

## Proof

**Step 0 (notation and standing facts).** Write $`R\subseteq A_{\inf}`$ for the [chart ring](../definitions/grh_chart_s.md). It is the image of the chart map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, a $`W(\mathbb F_{p^f})`$-algebra homomorphism. Put $`z=\alpha(X)`$, and let $`E\in R`$ be the [chart element](../definitions/grh_chart_e.md). Since $`k`$ is unramified, $`E=z+p`$ in $`R`$. For $`a\in\mathbb N`$ let $`\varphi^a(E)\in R`$ be the [Frobenius iterate](../definitions/grh_frob_e.md), and let $`u_a\in W(C^\flat)^\times`$ be the same element viewed as a [unit](../definitions/grh_frob_e_unit.md). By [the scalar action of unit powers](grh_frob_e_unit_pow_smul.md), $`u_a^n x=\varphi^a(E)^n x`$ for $`n\in\mathbb N`$; in particular $`u_0^nx=E^nx`$. For a polynomial $`h\in\mathbb Z[X]`$ we write $`h(E)\in R`$ and $`h_n\in\mathbb Z`$ for its coefficient of $`X^n`$.

We use two [jump lattices](../definitions/grh_jump_lattice.md), $`L^{\mathrm{ext}}=L^{\mathrm{ext}}_S`$ and the [trivial lattice](../definitions/grh_triv_lattice.md) $`L^{\mathrm{triv}}=L^{\mathrm{triv}}_S`$ on $`C_S`$. Write $`\pi=\pi_W`$ for the scalar extension $`\mathrm{id}\otimes\pi_S`$ of the projection. For a jump lattice $`L`$ with ambient module $`X_L`$ and a family $`c`$, the [letter submodule](../definitions/grh_with_exponents.md) $`X^c_i(L)`$ is an $`A_{\inf}`$-submodule of $`X_L`$ contained in the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md) $`\mathfrak M^{\mathrm{loc}}_{\inf}(L)`$ and in the [letter part](../definitions/grh_letter_part.md) $`X_{L,i}`$. The [localized Kisin module](../definitions/grh_kisin_loc.md) $`\mathfrak M^{\mathrm{loc}}(L)`$ is an $`R`$-submodule. We use the following families $`\mathbb N\times\mathbb Z\to\mathbb Z`$:

```math
s_l(a,u)=\begin{cases}0&a< l\\-u&a\ge l\end{cases},\qquad
\sigma_l[\phi](a,u)=s_l(a,u)+\begin{cases}\phi(u)&a=0\\0&a>0\end{cases},\qquad
c_g(a,u)=\begin{cases}g-u&a< l\\-u&a\ge l\end{cases}.
```

Write $`\sigma_l[A]`$ for $`\sigma_l[u\mapsto A]`$. Since $`l>0`$, we have $`s_l(0,u)=0`$ and hence $`\sigma_l[\phi](0,u)=\phi(u)`$. Put

```math
N_l(L)=\mathfrak M^{\mathrm{loc}}(L)\cap X^{s_l}_i(L),\qquad
C^A_l(L)=\{x\in N_l(L)\mid \gamma x-x\in X^{\sigma_l[A]}_i(L)\ \text{for all }\gamma\in\Gamma'\}.
```

Here $`\gamma`$ runs through the [Galois monoid](../definitions/grh_gal_monoid.md). $`N_l(L)`$ is an $`R`$-submodule.

(F1) *The action of $`\Gamma'`$.* Each $`\gamma=(\varphi^0,h)\in\Gamma'`$ acts additively on $`X_L`$ and satisfies $`\gamma(ax)=j(h)(a)\,\gamma x`$ for $`a\in A_{\inf}`$ ([semilinear action](../definitions/grh_semilinear_act.md)). By the definition of a [Kummer chart](../definitions/grh_kummer_chart.md), $`j(h)`$ fixes the image of $`W(\mathbb F_{p^f})`$ pointwise. Hence $`\gamma(wx)-wx=w(\gamma x-x)`$ for $`w\in W(\mathbb F_{p^f})`$, viewed in $`R\subseteq A_{\inf}`$, and also for $`w\in\mathbb Z`$.

(F2) *Equivariant morphisms.* Let $`F\colon L\to L'`$ be an $`O`$-linear, $`\Gamma`$-equivariant map of jump lattices over the same coefficient datum, and $`F_W=\mathrm{id}\otimes F\colon X_L\to X_{L'}`$. Then:

- (a) $`F_W`$ is $`W(C^\flat)`$-linear. It commutes with $`\varphi^{\pm1}`$, which act on the Witt factor only.
- (b) $`F_W`$ commutes with every [letter projection](../definitions/grh_letter_proj.md) $`\mathrm{pr}_h=q^{-1}\sum_n([h]^{-1}\zeta)^n`$, since multiplication by $`\zeta`$ commutes with the $`O`$-linear map $`F`$ and the scalars $`[h]^{-1}`$ and $`q^{-1}`$ commute with $`F_W`$.
- (c) If $`\mu`$ is a [form](../definitions/grh_jump_lattice_forms.md) of $`L'`$, then $`\mu\circ F_W`$ is a form of $`L`$, because $`\mu(1\otimes F(\rho(h)t))=\mu(1\otimes\rho'(h)Ft)=j(h)\mu(1\otimes Ft)`$.
- (d) $`F_W`$ maps the [Kisin module](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}(L)`$ into $`\mathfrak M_{\inf}(L')`$. Indeed, if $`\tau^rx=\sum a_k(1\otimes t_k)`$ then $`\tau^rF_Wx=\sum a_k(1\otimes Ft_k)`$, and by (a) and (c), $`\mu(\varphi^{n+1}F_Wx)=(\mu\circ F_W)(\varphi^{n+1}x)\in\mathrm{Fil}^0B_{\mathrm{dR}}`$. By (a), $`F_W`$ therefore maps the [Frobenius translate](../definitions/grh_frob_kisin_ainf.md) $`\varphi^l\mathfrak M_{\inf}(L)`$ into $`\varphi^l\mathfrak M_{\inf}(L')`$. By (c), it maps [value-field points](../definitions/grh_value_field_points.md) to value-field points, since $`\mu(F_Wx)=(\mu\circ F_W)(x)`$.

The [projection](../definitions/grh_proj_triv.md) $`\pi_S\colon L^{\mathrm{ext}}\to L^{\mathrm{triv}}`$ is such a map.

**Claim A (division by $`E`$).** For every $`r\in R`$ there are $`w(r)\in W(\mathbb F_{p^f})`$ and $`t(r)\in R`$ with $`r=w(r)+E\,t(r)`$. We fix such functions $`w`$ and $`t`$, and write $`t^n`$ for the $`n`$-fold iterate of $`t`$.

*Proof.* Write $`r=\alpha(F)`$ with $`F=\sum_na_nX^n\in W(\mathbb F_{p^f})[[X]]`$. Since $`W(\mathbb F_{p^f})`$ is $`p`$-adically complete, the series $`F(-p)=\sum_na_n(-p)^n`$ and $`T_j=\sum_{n>j}a_n(-p)^{n-1-j}`$ converge. Put $`T=\sum_jT_jX^j`$. For $`j\ge1`$ the coefficient of $`X^j`$ in $`(X+p)T`$ is

```math
T_{j-1}+pT_j=\sum_{n\ge j}a_n(-p)^{n-j}-\sum_{n>j}a_n(-p)^{n-j}=a_j.
```

The constant coefficient is $`pT_0=-\sum_{n\ge1}a_n(-p)^n=a_0-F(-p)`$. Hence $`F=F(-p)+(X+p)T`$. Applying the $`W(\mathbb F_{p^f})`$-algebra map $`\alpha`$ and using $`\alpha(X+p)=z+p=E`$ gives $`r=F(-p)+E\,\alpha(T)`$. Take $`w(r)=F(-p)`$ and $`t(r)=\alpha(T)\in R`$. $`\square`$

**Claim B (projections of frame vectors).** Let $`L`$ be a jump lattice, $`l>0`$, and $`x\in(\varphi^l\mathfrak M_{\inf}(L))_{\mathcal K_0}`$. Suppose that $`j(h)\mu(x)-\mu(x)\in\mathrm{Fil}^AB_{\mathrm{dR}}`$ for every form $`\mu`$ of $`L`$ and every $`h\in\Gamma'`$. Then $`\mathrm{pr}_ix\in C^A_l(L)`$.

*Proof.* Put $`y=\mathrm{pr}_ix`$. By [the letter projection lemma](grh_letter_proj_mem_with_exponents.md), $`y\in X^{s_l}_i(L)`$; in particular $`y\in\mathfrak M^{\mathrm{loc}}_{\inf}(L)`$. For a form $`\mu`$, the composite $`\mu\circ\mathrm{pr}_i`$ is a form by [the composition lemma](grh_comp_letter_proj_mem_forms.md). Hence $`\mu(y)=(\mu\circ\mathrm{pr}_i)(x)`$ lies in the [value field](../definitions/grh_value_field.md) $`\mathcal K_0`$. So $`y\in\mathfrak M^{\mathrm{loc}}(L)`$, and therefore $`y\in N_l(L)`$.

Let $`\gamma=(\varphi^0,h)\in\Gamma'`$. By [stability](grh_smul_sub_mem_with_exponents.md) under $`\gamma-1`$, $`\gamma y-y\in X^{s_l}_i(L)`$. We raise the exponents to $`\sigma_l[A]`$ with [the filtration criterion](grh_mem_with_exponents_of_mem_hodge_fil.md). We have $`s_l(a,u)<\sigma_l[A](a,u)`$ only when $`a=0`$ (and $`A>0`$). In that case $`\sigma_l[A](0,u)=A`$. For a form $`\mu`$ of type $`(i,u)`$, [the value formula](grh_value_at_smul_sub.md) at $`a=0`$ (valid since $`y\in\mathfrak M^{\mathrm{loc}}_{\inf}(L)`$) gives

```math
\mu(\gamma y-y)=j(h)\mu(y)-\mu(y)=j(h)(\mu\circ\mathrm{pr}_i)(x)-(\mu\circ\mathrm{pr}_i)(x)\in\mathrm{Fil}^AB_{\mathrm{dR}},
```

by the hypothesis applied to the form $`\mu\circ\mathrm{pr}_i`$. So $`\gamma y-y\in X^{\sigma_l[A]}_i(L)`$, and $`y\in C^A_l(L)`$. $`\square`$

**Claim C (coefficient extraction).** Let $`L`$ be a jump lattice, $`l>0`$, $`v_1,\dots,v_m\in C^A_l(L)`$ and $`b\in C^A_l(L)`$. For $`o\colon\mathbb Z\to\mathbb Z`$ and $`n\in\mathbb N`$, put $`o^{(n)}(u)=0`$ if $`o(u)\le n`$ and $`o^{(n)}(u)=A`$ if $`o(u)>n`$. For $`r=(r_j)\in R^m`$ and $`f\in\mathbb Z[X]`$, put

```math
d_n(r,f)=\sum_jw(t^n(r_j))\,v_j-f_n\,b.
```

Then $`d_n(r,f)\in C^A_l(L)`$ always. Moreover, let $`P(n)`$ be the assertion: for all $`r\in R^m`$, $`f\in\mathbb Z[X]`$ and $`o\le A`$ pointwise with $`D:=\sum_jr_jv_j-f(E)b\in X^{\sigma_l[o]}_i(L)`$, one has $`d_n(r,f)\in X^{\sigma_l[o^{(n)}]}_i(L)`$. Then $`P(n)`$ holds for every $`n`$.

*Proof.* *Membership in $`C^A_l`$.* Let $`w_j\in W(\mathbb F_{p^f})`$ and $`k\in\mathbb Z`$. Then $`\sum_jw_jv_j-kb\in N_l(L)`$, since $`N_l(L)`$ is an $`R`$-module. By (F1), $`\gamma(\sum w_jv_j-kb)-(\sum w_jv_j-kb)=\sum_jw_j(\gamma v_j-v_j)-k(\gamma b-b)`$, which lies in the $`A_{\inf}`$-module $`X^{\sigma_l[A]}_i(L)`$.

*Decomposition.* Write $`f=f_0+Xf^\flat`$ with $`f^\flat\in\mathbb Z[X]`$, so that $`f(E)=f_0+Ef^\flat(E)`$. By Claim A, $`r_j=w(r_j)+Et(r_j)`$. Hence

```math
D=d_0(r,f)+E\,D',\qquad D'=\sum_jt(r_j)v_j-f^\flat(E)\,b .\qquad(*)
```

$`D'\in X^{s_l}_i(L)`$, since $`v_j,b\in X^{s_l}_i(L)`$ and $`t(r_j),f^\flat(E)\in R\subseteq A_{\inf}`$.

*$`P(0)`$.* Assume the hypothesis of $`P(0)`$. Since $`ED'=u_0^1D'`$, [the unit-power lemma](grh_frob_e_unit_zpow_mem_with_exponents.md) with $`b=0`$, $`m=1`$ gives $`ED'\in X^{\sigma_l[\min(1,o)]}_i(L)`$; the required inequality is $`\sigma_l[\min(1,o)](a,u)\le s_l(a,u)+[a=0]`$. By [monotonicity](grh_mem_with_exponents_of_le.md), $`D\in X^{\sigma_l[o]}_i\subseteq X^{\sigma_l[\min(1,o)]}_i`$. By $`(*)`$, $`d_0(r,f)=D-ED'\in X^{\sigma_l[\min(1,o)]}_i(L)`$. Also $`d_0(r,f)\in C^A_l(L)`$, so $`\gamma d_0-d_0\in X^{\sigma_l[A]}_i`$ for all $`\gamma`$. By [the deep-element lemma](grh_mem_with_exponents_of_deep.md) with $`\ell=\sigma_l[\min(1,o)]`$ and $`h=\sigma_l[A]`$, $`d_0(r,f)\in X^{I(\ell,h)}_i(L)`$. We check $`\sigma_l[o^{(0)}]\le I(\ell,h)`$ pointwise and conclude by monotonicity.

- At $`a=0`$: $`\ell(0,u)=\min(1,o(u))`$ and $`h(0,u)=A`$. If $`o(u)\ge1`$, then $`I=\min(A,A)=A=o^{(0)}(u)`$. If $`o(u)\le0`$, then $`I=\min(A,0)=0=o^{(0)}(u)`$.
- At $`a>0`$: $`\ell=h=s_l(a,u)`$. Then $`I=s_l(a,u)`$ if $`s_l(a,u)>0`$, and $`I=\min(s_l(a,u),0)=s_l(a,u)`$ otherwise. This equals $`\sigma_l[o^{(0)}](a,u)`$.

*$`P(n)\Rightarrow P(n+1)`$.* Assume the hypothesis of $`P(n+1)`$ for $`(r,f,o)`$. By $`P(0)`$, $`d_0(r,f)\in X^{\sigma_l[o^{(0)}]}_i`$. Since $`o\le o^{(0)}`$ pointwise (if $`o(u)\le0`$ then $`o^{(0)}(u)=0`$; otherwise $`o^{(0)}(u)=A\ge o(u)`$), monotonicity gives $`d_0(r,f)\in X^{\sigma_l[o]}_i`$. By $`(*)`$, $`u_0D'=ED'=D-d_0(r,f)\in X^{\sigma_l[o]}_i`$. The unit-power lemma with $`b=0`$, $`m=-1`$ then gives $`D'=u_0^{-1}(u_0D')\in X^{\sigma_l[o-1]}_i(L)`$; the required inequality $`\sigma_l[o-1](a,u)\le\sigma_l[o](a,u)-[a=0]`$ is an equality. So $`(t\circ r,f^\flat,o-1)`$ satisfies the hypothesis of $`P(n)`$, with $`o-1\le A`$. Moreover

```math
d_n(t\circ r,f^\flat)=\sum_jw(t^{n+1}(r_j))v_j-f_{n+1}b=d_{n+1}(r,f),
```

because $`f^\flat_n=f_{n+1}`$, and $`(o-1)^{(n)}=o^{(n+1)}`$. Hence $`P(n)`$ gives $`d_{n+1}(r,f)\in X^{\sigma_l[o^{(n+1)}]}_i(L)`$. $`\square`$

**Claim D (raising along the gap).** Let $`y\in X^{r_{-s}}_i(L^{\mathrm{ext}})`$, where $`r_{-s}(0,u)=-s-u`$ and $`r_{-s}(a,u)=-u`$ for $`a\ge1`$. For every $`l'\in\mathbb N`$ there is a monic $`f\in\mathbb Z[X]`$ of degree $`s+g\sum_{t< l'}p^t`$ with $`f(E)y\in X^{c^{(l')}}_i(L^{\mathrm{ext}})`$. Here $`c^{(l')}(a,u)=g-u`$ for $`a< l'`$ and $`c^{(l')}(a,u)=-u`$ for $`a\ge l'`$.

*Proof.* Induction on $`l'`$. For $`l'=0`$ take $`f=X^s`$. Then $`f(E)y=u_0^sy`$, and the unit-power lemma ($`b=0`$, $`m=s`$) applies, since $`-u\le r_{-s}(a,u)+s[a=0]`$ is an equality. For the step $`l'\to l'+1`$, let $`f`$ be given for $`l'`$. Put $`h=(X-p)^{p^{l'}}+p\in\mathbb Z[X]`$, which is monic of degree $`p^{l'}\ge1`$, and $`f'=h^gf`$. This is monic of degree $`gp^{l'}+s+g\sum_{t< l'}p^t=s+g\sum_{t< l'+1}p^t`$. Since $`E-p=z`$, the [Frobenius action](grh_phi_pow_smul_z.md) on $`z`$ and [the iterate formula](grh_frob_e_eq.md) give

```math
h(E)=z^{p^{l'}}+p=\varphi^{l'}(z)+p=\varphi^{l'}(z+p)=\varphi^{l'}(E).
```

So $`f'(E)y=\varphi^{l'}(E)^g f(E)y=u_{l'}^g\,(f(E)y)`$. The unit-power lemma with $`b=l'`$, $`m=g`$ applies, because $`c^{(l'+1)}(a,u)\le c^{(l')}(a,u)+g[a=l']`$ holds with equality. $`\square`$

**Step 1 (the starting point).** Since $`E^s=p^0E^s`$ kills the cokernel at $`i`$, [the cokernel-killer lemma](grh_points_over_nonempty_of_kills_cokernel.md) gives $`y\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}})`$ with $`\pi(y)=\mathrm{pr}_i(1\otimes c)`$ and $`y\in X^{r_{-s}}_i(L^{\mathrm{ext}})`$.

**Step 2 (the polynomial).** By Claim D with $`l'=l`$ and the degree hypothesis, there is a monic $`f\in\mathbb Z[X]`$ of degree $`N`$ with $`x_0:=f(E)y\in X^{c_g}_i(L^{\mathrm{ext}})`$. In particular $`f_N=1`$.

**Step 3 (the frame theorem).** For $`a< l`$ and $`u\in U_{i^{p^{-a}}}`$ we have $`u\le g`$ by the jump bound, so $`s_l\le c_g`$ on the jump sets. Monotonicity gives $`x_0\in X^{s_l}_i(L^{\mathrm{ext}})`$. By [the standard-exponent criterion](grh_mem_with_exponents_std_exponent_iff.md), $`x_0\in\varphi^l\mathfrak M_{\inf}(L^{\mathrm{ext}})`$ and $`x_0\in X_i`$. Since $`\mathfrak M^{\mathrm{loc}}`$ is an $`R`$-module and $`f(E)\in R`$, $`x_0\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}})`$, so every form takes a value in $`\mathcal K_0`$ at $`x_0`$. Thus $`x_0\in(\varphi^l\mathfrak M_{\inf}(L^{\mathrm{ext}}))_{\mathcal K_0}`$. Assertion 2 of [the frame theorem](grh_frame_theorem.md) applies with $`\ell=l`$, using $`3e_k\le p^l`$ and $`e_kA\le p^l\delta`$. It gives $`m\in\mathbb N`$, $`r_1,\dots,r_m\in R`$ and $`v_1,\dots,v_m\in(\varphi^l\mathfrak M_{\inf}(L^{\mathrm{ext}}))_{\mathcal K_0}`$ with $`j(h)\mu(v_j)-\mu(v_j)\in\mathrm{Fil}^AB_{\mathrm{dR}}`$ for all forms $`\mu`$ and $`h\in\Gamma'`$, such that

```math
p^{4\delta}x_0=\sum_{j=1}^mr_jv_j .
```

**Step 4 (projection to the letter $`i`$).** $`\mathrm{pr}_i`$ is $`W(C^\flat)`$-linear, and $`\mathrm{pr}_ix_0=x_0`$ by [the projector criterion](grh_mem_letter_part_iff_letter_proj.md). Put $`v'_j=\mathrm{pr}_iv_j`$. Then

```math
p^{4\delta}f(E)\,y=\sum_jr_jv'_j,\qquad v'_j\in C^A_l(L^{\mathrm{ext}})\ \text{by Claim B.}
```

**Step 5 (the $`N`$-th coefficient in the extension).** Apply Claim C in $`L^{\mathrm{ext}}`$ with the $`v'_j`$, $`b=0`$, $`f=0`$, $`n=N`$ and $`o(u)=\min(A,g-u)\le A`$. The hypothesis is $`\sum_jr_jv'_j=p^{4\delta}x_0\in X^{\sigma_l[o]}_i`$, which follows from $`x_0\in X^{c_g}_i`$ by monotonicity. Indeed, for $`u`$ in the relevant jump set: at $`a=0`$, $`\sigma_l[o](0,u)=\min(A,g-u)\le g-u`$; for $`0< a< l`$, $`\sigma_l[o]=0\le g-u`$ by the jump bound; and for $`a\ge l`$ both families equal $`-u`$. Claim C gives

```math
d:=\sum_jw(t^N(r_j))\,v'_j\in C^A_l(L^{\mathrm{ext}})\cap X^{\sigma_l[o^{(N)}]}_i(L^{\mathrm{ext}}).
```

**Step 6 (the $`N`$-th coefficient in $`C`$).** Put $`v''_j=\mathrm{pr}_i(\pi v_j)`$ and $`b=\mathrm{pr}_i(1\otimes c)`$ in $`X_{L^{\mathrm{triv}}}`$. By (F2) applied to $`\pi`$, the element $`\pi v_j`$ lies in $`(\varphi^l\mathfrak M_{\inf}(L^{\mathrm{triv}}))_{\mathcal K_0}`$. For every form $`\mu`$ of $`L^{\mathrm{triv}}`$, $`\mu\circ\pi`$ is a form of $`L^{\mathrm{ext}}`$, so $`j(h)\mu(\pi v_j)-\mu(\pi v_j)\in\mathrm{Fil}^A`$. By Claim B, $`v''_j\in C^A_l(L^{\mathrm{triv}})`$. Next, $`b\in N_l(L^{\mathrm{triv}})`$ by [the constants lemma](grh_constant_at_mem_loc_letter_part.md). For $`\gamma=(\varphi^0,h)\in\Gamma'`$, [the commutation lemma](grh_gal_smul_letter_proj.md) gives $`\gamma b=\mathrm{pr}_i(\gamma(1\otimes c))=\mathrm{pr}_i(1\otimes c)=b`$, because $`\Gamma`$ acts trivially on $`C_S`$ and fixes $`1`$. So $`\gamma b-b=0`$, and $`b\in C^A_l(L^{\mathrm{triv}})`$.

Apply Claim C in $`L^{\mathrm{triv}}`$ with the $`v''_j`$, this $`b`$, $`f'=p^{4\delta}f`$, $`n=N`$ and $`o\equiv A`$. By (F2)(a,b) and Step 1, applying $`\pi`$ to Step 4 gives

```math
\sum_jr_jv''_j-f'(E)\,b=\pi\Bigl(\sum_jr_jv'_j\Bigr)-p^{4\delta}f(E)\,\pi(y)=\pi\Bigl(\sum_jr_jv'_j-p^{4\delta}f(E)y\Bigr)=0,
```

which lies in $`X^{\sigma_l[A]}_i`$. Since $`f'_N=p^{4\delta}`$ and $`o^{(N)}\equiv A`$ (because $`A>N`$), Claim C gives

```math
d':=\sum_jw(t^N(r_j))\,v''_j-p^{4\delta}b\in C^A_l(L^{\mathrm{triv}})\cap X^{\sigma_l[A]}_i(L^{\mathrm{triv}}).
```

By (F2)(a,b), $`\pi(d)=\sum_jw(t^N(r_j))v''_j`$, so $`d'=\pi(d)-p^{4\delta}\mathrm{pr}_i(1\otimes c)`$.

**Step 7 (lifting the error).** By the cokernel-killing hypothesis at the stepped-back letter, the image of $`p^\kappa E^0=p^\kappa`$ lies in the [lift ideal](../definitions/grh_lift_ideal.md) $`I_{0,0}(i^{p^{-l}})`$. By [the Frobenius criterion](grh_phi_pow_mem_lift_ideal_iff.md) with $`s=p^\kappa`$ and the letter $`i^{p^{-l}}`$, whose $`p^l`$-th power is $`i`$, we get $`\varphi^l(p^\kappa)=p^\kappa\in I_{0,l}(i)`$. Put $`y'=u_0^{-A}d'`$. Then $`y'\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{triv}})`$ by [invariance](grh_frob_e_unit_zpow_smul_mem_kisin_loc.md) of $`\mathfrak M^{\mathrm{loc}}`$ under unit powers. The unit-power lemma with $`b=0`$, $`m=-A`$ gives $`y'\in X^{s_l}_i(L^{\mathrm{triv}})`$, since $`s_l(0,u)=0=A-A`$. So $`y'\in N_l(L^{\mathrm{triv}})`$. By [the lifting lemma](grh_exists_lift_of_mem_lift_ideal.md) with $`h=p^\kappa`$ and $`r=0`$, there is $`x_1\in N_l(L^{\mathrm{ext}})`$ with $`\pi(x_1)=p^\kappa y'`$.

**Step 8 (the point).** Put $`x=p^\kappa d-u_0^Ax_1=p^\kappa d-E^Ax_1`$. We check the four conditions.

- *Localized Kisin module.* $`d\in N_l(L^{\mathrm{ext}})\subseteq\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}})`$ and $`x_1\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}})`$. Hence $`u_0^Ax_1\in\mathfrak M^{\mathrm{loc}}`$ by unit-power invariance, and $`x\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}})`$.
- *Image.* Since $`\pi`$ is $`W(C^\flat)`$-linear,

  $`\displaystyle \pi(x)=p^\kappa\pi(d)-u_0^A\,p^\kappa u_0^{-A}d'=p^\kappa(\pi(d)-d')=p^{\kappa+4\delta}\mathrm{pr}_i(1\otimes c).`$

- *Exponents $`\sigma_l[\min(A,-u-N)]`$.* First, $`d\in X^{\sigma_l[o^{(N)}]}_i`$ with $`o(u)=\min(A,g-u)`$. At $`a=0`$ we need $`\min(A,-u-N)\le o^{(N)}(u)`$. If $`\min(A,g-u)\le N`$, then $`g-u\le N`$ because $`N< A`$, so $`-u-N\le-g\le0=o^{(N)}(u)`$. Otherwise $`o^{(N)}(u)=A\ge\min(A,-u-N)`$. For $`a>0`$ both families equal $`s_l`$. Monotonicity gives $`p^\kappa d\in X^{\sigma_l[\min(A,-u-N)]}_i`$. Second, $`x_1\in X^{s_l}_i`$, and the unit-power lemma with $`b=0`$, $`m=A`$ gives $`u_0^Ax_1\in X^{\sigma_l[\min(A,-u-N)]}_i`$, since $`\min(A,-u-N)\le0+A`$ at $`a=0`$. Subtracting the two, $`x\in X^{\sigma_l[\min(A,-u-N)]}_i(L^{\mathrm{ext}})`$.
- *Depth $`\sigma_l[A]`$.* Let $`\gamma\in\Gamma'`$. Then $`\gamma x-x=p^\kappa(\gamma d-d)-(\gamma(u_0^Ax_1)-u_0^Ax_1)`$. Here $`\gamma d-d\in X^{\sigma_l[A]}_i`$ because $`d\in C^A_l(L^{\mathrm{ext}})`$. The unit-power lemma ($`b=0`$, $`m=A`$) gives $`u_0^Ax_1\in X^{\sigma_l[A]}_i`$. Then [stability](grh_smul_sub_mem_with_exponents.md) under $`\gamma-1`$ gives $`\gamma(u_0^Ax_1)-u_0^Ax_1\in X^{\sigma_l[A]}_i`$. Hence $`\gamma x-x\in X^{\sigma_l[A]}_i(L^{\mathrm{ext}})`$.

So $`x`$ is a point of $`S`$ over $`p^{\kappa+4\delta}c`$ at $`i`$ with exponents $`\sigma_l[u\mapsto\min(A,-u-N)]`$ and depth $`\sigma_l[u\mapsto A]`$. $`\blacksquare`$

## Formalization

Here `JumpLattice.shiftedStd l o a u := stdExponent l a u + ite (0 = a) (o u) 0`, and `A : ℕ`, `i : Letter`, `S : PairingSide O` are section variables.

```lean
lemma PairingSide.pointsOver_nonempty_of_long_gap {l : ℕ} (hl : 0 < l) (hk :
  IsUnramified) {κ s g δ N : ℕ} (hK : S.KillsCokernel (i.stepBack l) κ 0) (hz : S.KillsCokernel i
  0 s) (hN : s + g * ∑ t ∈ Finset.range l, p ^ t = N) (hg : ∀ t < l, ∀ u ∈ S.U (i.stepBack t), u ≤
  g) (hA : N < A) (hq : 3 * k.e ≤ p ^ l) (hδ : k.e * A ≤ p ^ l * δ) c : (S.pointsOver c i
  (κ + 4 * δ) (shiftedStd l fun u ↦ min A (-u - N)) (shiftedStd l fun _ ↦ A)).Nonempty
```
