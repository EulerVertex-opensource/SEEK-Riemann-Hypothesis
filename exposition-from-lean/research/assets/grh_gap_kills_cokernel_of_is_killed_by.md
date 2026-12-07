---
type: lemma
title: "A power of p kills the cokernel when a monic polynomial kills the tame Frobenius"
status: draft
source:
  kind: note
depends_on: [grh_exists_z_pow_mem_lift_ideal, grh_p_pow_mul_z_pow_mem_lift_ideal_iff, grh_mem_lift_ideal_zero_of_mem_one, grh_exists_lift_of_mem_lift_ideal, grh_mem_lift_ideal_iff, grh_constant_at_mem_loc_letter_part, grh_mem_with_exponents_std_exponent_iff, grh_frob_kisin_ainf_zero, grh_aeval_linear_frob_ext_lattice_eq_zero, grh_exists_z_smul_eq_sum_tame_gen, grh_letter_proj_mem_with_exponents, grh_letter_proj_mem_letter_part, grh_mem_letter_part_iff_letter_proj, grh_smul_letter_proj, grh_lift_ideal_le_of_p_pow_mem, lib_ker_theta_generated_by_xi, lib_witt_vectors_finite_field]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_tame_chart, grh_pairing_side, grh_is_killed_by, grh_kills_cokernel, grh_kummer_chart_letter, grh_kummer_chart, grh_chart_s, grh_chart_z, grh_lift_ideal, grh_ext_lattice, grh_triv_lattice, grh_proj_triv, grh_ambient, grh_letter_proj, grh_constant_at, grh_letter_teich, grh_frob_group, grh_frob_group_inr, grh_kisin_module, grh_kisin_loc]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.TameChart.killsCokernel_of_isKilledBy"
  module: "New.Lift.SparseThickLetters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/SparseThickLetters.lean"
  lines: "81-116"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, and let $`d`$ be a [tame Kummer chart](../definitions/grh_tame_chart.md) on $`\Gamma`$, with chart exponent $`e`$ and distinguished element $`s\in\Gamma`$. Let $`O`$ be coefficient data for $`d`$ and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over $`O`$ with kernel lattice $`Y`$, representation $`\rho_Y`$ and jump sets $`U_i`$. Let $`q\in\mathbb Z_p[X]`$ be monic, and assume that the image of $`q`$ in $`O[X]`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,0}`$ on $`\rho_Y`$. Let $`n,m,\kappa\in\mathbb N`$ with

```math
u\le n\ \text{ for every letter } i \text{ and every } u\in U_i,\qquad e\le p^m,\qquad n+\kappa+2< p,\qquad m(\deg q+1)\le\kappa .
```

Then for every [letter](../definitions/grh_kummer_chart_letter.md) $`i`$, the element $`p^\kappa E^0=p^\kappa`$ [kills the cokernel](../definitions/grh_kills_cokernel.md) of $`S`$ at $`i`$.

## Proof

Throughout, fix the letter $`i`$. Write $`A=A_{\inf}=W(\mathcal O^\flat)`$, $`W=W(C^\flat)`$, $`\Lambda=W(\mathbb F_{p^f})`$ with structure map $`\iota\colon\Lambda\to S_d\subseteq A`$, where $`S_d`$ is the [chart ring](../definitions/grh_chart_s.md) and $`z\in S_d`$ the [chart coordinate](../definitions/grh_chart_z.md). Let $`L_1=L^{\mathrm{ext}}_S`$ be the [extension lattice](../definitions/grh_ext_lattice.md) on $`E_{\mathrm{ext}}=Y\times C`$, $`L_0=L^{\mathrm{triv}}_S`$ the [trivial-action lattice](../definitions/grh_triv_lattice.md) on $`C`$, $`V_j=W\otimes_{\mathbb Z_p}L_j`$ their [ambient modules](../definitions/grh_ambient.md), and $`\pi=\pi_W\colon V_1\to V_0`$ the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$. Write $`\mathrm{pr}_i`$ for the [letter projection](../definitions/grh_letter_proj.md) on $`V_0`$ or $`V_1`$, and $`I_{r,l}(i)`$ for the [lifting ideal](../definitions/grh_lift_ideal.md) of $`S`$; it is an ideal of $`A`$. Put

```math
r=p^{\kappa+1},\qquad D=\deg q,\qquad Q=q\cdot(X-1)=\sum_{k=0}^{D+1}b_kX^k\in\mathbb Z_p[X].
```

Since $`q`$ is monic, $`Q`$ is monic of degree $`D+1`$. By definition of [killing the cokernel](../definitions/grh_kills_cokernel.md) we must show $`p^\kappa=p^\kappa E^0\in I_{0,0}(i)`$.

**Step 0 (auxiliary facts).**

(a) *The chart exponent satisfies $`e\ge1`$.* The tame chart requires $`p\nmid e`$, and $`p\mid 0`$.

(b) *$`z`$ is a unit of $`W`$, hence acts bijectively on $`V_0`$.* By the [Kummer chart](../definitions/grh_kummer_chart.md) axioms $`z=[u]`$ for some $`u\in\mathcal O^\flat`$, and $`z^e\alpha(U)+p`$ is associated to $`\xi=\sum_{j< p}[\varepsilon^{1/p}]^j`$. If $`u=0`$ then $`z=0`$, and since $`e\ge1`$ the element $`p`$ itself is associated to $`\xi`$, say $`\xi=pv`$ with $`v\in A^\times`$. By [the description](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) of $`\ker\theta`$, $`\theta(\xi)=0`$, so $`p\,\theta(v)=0`$ in $`\mathcal O_C`$; but $`\theta(v)`$ is a unit and $`p\neq0`$ in the domain $`\mathcal O_C`$, a contradiction. Hence $`u\ne0`$, so $`u`$ is invertible in the field $`C^\flat`$, and the image of $`z`$ in $`W`$ satisfies $`[u]\,[u^{-1}]=[1]=1`$ by multiplicativity of the Teichmüller map. Multiplication by $`z`$ on $`V_0`$ is therefore bijective, with inverse multiplication by $`[u^{-1}]`$.

(c) *Every $`u'\in S_d`$ can be written $`u'=\iota(w)+zt`$ with $`w\in\Lambda`$, $`t\in S_d`$.* Write $`u'=\alpha(F)`$ for the chart map $`\alpha\colon\Lambda[[X]]\to A`$ and $`F=F(0)+XG`$; since $`\alpha`$ is a $`\Lambda`$-algebra map, $`u'=\iota(F(0))+z\,\alpha(G)`$.

(d) *Reduction of $`Q`$.* The zeroth Witt coordinate $`w\mapsto w_0`$ is a ring homomorphism $`\Lambda\to\mathbb F_{p^f}`$. Composed with $`\mathbb Z_p\to\Lambda`$ it is a ring map $`\mathbb Z_p\to\mathbb F_{p^f}`$; let $`\bar Q\in\mathbb F_{p^f}[X]`$ be the image of $`Q`$ under it. It is monic of degree $`D+1`$, in particular nonzero, and for every $`k\in\mathbb N`$, with $`\bar\zeta=(\zeta_E)_0`$,

```math
\bigl(Q(\zeta_E^{k})\bigr)_0=\bar Q(\bar\zeta^{\,k}).
```

(e) *Units of $`\Lambda`$.* By [the structure of Witt vectors of a perfect field](../library/serre_local_fields/assets/lib_witt_vectors_finite_field.md), $`\Lambda`$ is a discrete valuation ring with maximal ideal $`p\Lambda`$, and $`p\Lambda`$ consists of the Witt vectors with vanishing zeroth coordinate (on $`W`$ of a perfect ring of characteristic $`p`$, multiplication by $`p`$ is $`VF`$). So $`\lambda\in\Lambda`$ with $`\lambda_0\ne0`$ is a unit, and then $`\iota(\lambda)\in A^\times`$.

(f) *$`\iota`$ is $`\mathbb Z_p`$-linear.* For $`a\in\mathbb Z_p`$ and $`N\in\mathbb N`$ choose $`a_N\in\mathbb Z`$ with $`a-a_N\in p^N\mathbb Z_p`$; then $`\iota(a\cdot1)-a\cdot1\in p^NA`$ for all $`N`$, and $`A`$ is $`p`$-adically separated. Hence $`\iota(P(\lambda))=\sum_k c_k\iota(\lambda)^k`$ for $`P=\sum_kc_kX^k\in\mathbb Z_p[X]`$ and $`\lambda\in\Lambda`$.

(g) *Equivariance.* For $`g\in\Gamma`$ let $`(\varphi^0,g)`$ act diagonally on $`V_0,V_1`$ ([Frobenius group](../definitions/grh_frob_group.md), [inclusion](../definitions/grh_frob_group_inr.md) of $`\Gamma`$). This action is semilinear: $`(\varphi^0,g)\cdot(ax)=j(g)(a)\,\bigl((\varphi^0,g)\cdot x\bigr)`$ for $`a\in W`$. Since $`\pi_S`$ intertwines $`\rho_{E_{\mathrm{ext}}}`$ with the trivial action, $`\pi((\varphi^0,g)\cdot x)=(\varphi^0,g)\cdot\pi(x)`$ (check on pure tensors $`w\otimes e`$: both sides are $`j(g)(w)\otimes\pi_S(e)`$). Since $`\pi_S`$ is $`O`$-linear it commutes with multiplication by $`\zeta`$, and $`\pi`$ is $`W`$-linear, so $`\pi\circ\mathrm{pr}_i=\mathrm{pr}_i\circ\pi`$.

(h) *Letter projections of constants.* For $`v\in C`$ put $`y_v=\mathrm{pr}_i(1\otimes v)\in V_0`$ (the [constant](../definitions/grh_constant_at.md) at $`i`$). By [letter projections land in the letter part](grh_letter_proj_mem_letter_part.md) and [the letter part is the fixed part of the projector](grh_mem_letter_part_iff_letter_proj.md), $`\mathrm{pr}_i(y_v)=y_v`$, so $`\mathrm{pr}_i(ay_v)=ay_v`$ for $`a\in W`$. For $`k\in\mathbb N`$, the [Teichmüller lift](../definitions/grh_letter_teich.md) $`[i^{-1}]=\iota(\omega(i^{-1}))`$ lies in $`\iota(\Lambda)`$, which $`j(s^k)`$ fixes pointwise by the tame chart axioms. Hence [equivariance of the letter projectors](grh_smul_letter_proj.md), applied to $`(\varphi^0,s^k)`$ and $`i'=i`$, gives $`(\varphi^0,s^k)\cdot y_v=\mathrm{pr}_i\bigl(j(s^k)(1)\otimes v\bigr)=y_v`$, as $`\Gamma`$ acts trivially on $`L_0`$.

**Step 1 (a first power of $`z`$).** Apply [the bounded power](grh_exists_z_pow_mem_lift_ideal.md) of $`z`$ in the lifting ideals to the underlying Kummer chart of $`d`$, the jump bound $`n`$, and $`\kappa+1`$: there is $`a\in\mathbb N`$ with $`z^a\in I_{r,0}(i)`$ and $`ap\le e(n+\kappa+1)+a`$, i.e. $`a(p-1)\le e(n+\kappa+1)`$. Since $`n+\kappa+2< p`$ we have $`n+\kappa+1< p-1`$; if $`a\ge e`$ then $`a(p-1)\ge e(p-1)>e(n+\kappa+1)`$ because $`e\ge1`$, a contradiction. So $`a< e`$.

**Step 2 (the descending claim).** For $`\nu\in\mathbb N`$ put

```math
N(\nu)=\#\{k\in\mathbb N:\ \nu< k< e,\ \bar Q(\bar\zeta^{\,k})=0\},\qquad c_\nu=m\,N(\nu).
```

We claim $`p^{c_\nu}z^\nu\in I_{r,0}(i)`$ for every $`0\le\nu\le a`$, by descending induction on $`\nu`$. For $`\nu=a`$ this follows from $`z^a\in I_{r,0}(i)`$, as $`I_{r,0}(i)`$ is an ideal. Now let $`1\le\nu\le a`$ with $`p^{c_\nu}z^\nu\in I_{r,0}(i)`$; note $`\nu< e`$. Since $`N(\nu-1)=N(\nu)+[\bar Q(\bar\zeta^{\,\nu})=0]`$, we distinguish two cases.

*Case A: $`\bar Q(\bar\zeta^{\,\nu})=0`$,* so $`c_{\nu-1}=c_\nu+m`$. By [Frobenius transport](grh_p_pow_mul_z_pow_mem_lift_ideal_iff.md), $`p^{c_\nu}z^{p\nu}\in I_{r,1}(i^p)`$. Apply [descent from level one to level zero](grh_mem_lift_ideal_zero_of_mem_one.md) with $`a\mapsto\nu-1`$, $`n\mapsto p\nu`$, $`c\mapsto c_\nu`$, $`\kappa\mapsto c_\nu+m`$. Its hypotheses are $`p(\nu-1)\le p\nu`$, the membership just obtained, and

```math
c_\nu+v_p((p\nu)!)\le c_\nu+m+v_p((p(\nu-1))!).
```

For the last one, $`(p\nu)!/(p(\nu-1))!=\prod_{j=1}^{p}(p(\nu-1)+j)`$, and only the factor $`j=p`$ is divisible by $`p`$, so $`v_p((p\nu)!)-v_p((p(\nu-1))!)=v_p(p\nu)=1+v_p(\nu)`$. As $`p^{v_p(\nu)}\le\nu< e\le p^m`$, we get $`v_p(\nu)< m`$, i.e. $`1+v_p(\nu)\le m`$. The lemma yields $`p^{c_\nu+m}z^{\nu-1}=p^{c_{\nu-1}}z^{\nu-1}\in I_{r,0}(i)`$.

*Case B: $`\bar Q(\bar\zeta^{\,\nu})\ne0`$,* so $`c_{\nu-1}=c_\nu=:c`$. Put $`h=p^cz^\nu\in S_d`$ and $`\lambda=Q(\zeta_E^\nu)\in\Lambda`$. By Step 0(d),(e), $`\lambda_0=\bar Q(\bar\zeta^{\,\nu})\ne0`$, so $`\iota(\lambda)\in A^\times`$; as $`I_{r,0}(i)`$ is an ideal it suffices to show

```math
\sigma:=\iota(\lambda)\,p^cz^{\nu-1}\in I_{r,0}(i).
```

(B1) By [uniform lifting from the lift ideal](grh_exists_lift_of_mem_lift_ideal.md) at level $`0`$, applied to $`h`$, there is $`u'\in S_d`$ such that for every $`y\in M_{0,i}(L_0)`$ there is $`x\in M_{0,i}(L_1)`$ with $`\pi(x)=(h-ru')y`$; here $`M_{0,i}(L)=\mathfrak M^{\mathrm{loc}}(L)\cap X^{c^{\mathrm{std}}_0}_i(L)`$, where $`c^{\mathrm{std}}_0(a',u)=-u`$ is the standard exponent at level $`0`$. By Step 0(c) write $`u'=\iota(w)+zt`$ with $`w\in\Lambda`$, $`t\in S_d`$, and put

```math
t'=\sum_{k=0}^{D+1}b_k\,\iota(\zeta_E)^k\,j(s^k)(t)\in A .
```

By [the membership criterion for the lift ideal](grh_mem_lift_ideal_iff.md) it suffices to find, for every $`v\in C`$, an element $`x'\in X^{c^{\mathrm{std}}_0}_i(L_1)`$ with $`\pi(x')=(\sigma-rt')y_v`$.

(B2) Fix $`v\in C`$. By [constants lie in the localized letter part](grh_constant_at_mem_loc_letter_part.md), $`y_v\in M_{0,i}(L_0)`$, so (B1) gives $`x\in M_{0,i}(L_1)`$ with $`\pi(x)=(h-ru')y_v`$.

(B3) $`x`$ lies in the [Kisin module](../definitions/grh_kisin_module.md) $`\mathfrak M(L_1)`$. Indeed $`x\in X^{c^{\mathrm{std}}_0}_i(L_1)`$, so by [the standard-exponent characterization](grh_mem_with_exponents_std_exponent_iff.md) at $`l=0`$, $`x\in\varphi^0(\mathfrak M_{\inf}(L_1))`$, which equals $`\mathfrak M_{\inf}(L_1)`$ by [the zeroth Frobenius translate](grh_frob_kisin_ainf_zero.md). Moreover $`x\in\mathfrak M^{\mathrm{loc}}(L_1)`$ gives $`\mu(x)\in\mathcal K_0`$ for every form $`\mu`$ ([localized Kisin module](../definitions/grh_kisin_loc.md)). These are the three defining conditions of $`\mathfrak M(L_1)`$.

(B4) By [killing Frobenius on the extension](grh_aeval_linear_frob_ext_lattice_eq_zero.md), the hypothesis that $`q`$ kills $`\beta_{s,0}`$ on $`\rho_Y`$ gives $`\sum_kb_k(\beta^{E_{\mathrm{ext}}}_{s,0})^k=0`$ on $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}E_{\mathrm{ext}}`$. By [the tame-generator lemma](grh_exists_z_smul_eq_sum_tame_gen.md), applied to $`L_1`$, the polynomial $`Q`$ and $`x`$, there is $`X'\in\mathfrak M_{\inf}(L_1)`$ with

```math
zX'=\sum_{k=0}^{D+1}b_k\,(\varphi^0,s^k)\cdot x .
```

Put $`x'=\mathrm{pr}_i(X')`$. Since $`X'\in\mathfrak M_{\inf}(L_1)=\varphi^0(\mathfrak M_{\inf}(L_1))`$, [letter projections have the standard exponents](grh_letter_proj_mem_with_exponents.md) gives $`x'\in X^{c^{\mathrm{std}}_0}_i(L_1)`$.

(B5) We compute $`z\,\pi(x')`$. Using $`W`$-linearity of $`\pi`$ and $`\mathrm{pr}_i`$ and Step 0(g),

```math
z\,\pi(x')=\mathrm{pr}_i\pi(zX')=\sum_kb_k\mathrm{pr}_i\bigl((\varphi^0,s^k)\cdot\pi(x)\bigr)=\sum_kb_k\mathrm{pr}_i\Bigl(j(s^k)(h-ru')\,\bigl((\varphi^0,s^k)\cdot y_v\bigr)\Bigr).
```

By Step 0(h) this is $`\bigl(\sum_kb_k\,j(s^k)(h-ru')\bigr)y_v`$. The tame chart axioms give $`j(s^k)(z)=\iota(\zeta_E)^kz`$ and $`j(s^k)(\iota(w))=\iota(w)`$, and $`j(s^k)`$ fixes $`p`$, so

```math
j(s^k)(h-ru')=p^c\iota(\zeta_E)^{k\nu}z^\nu-r\,\iota(w)-r\,\iota(\zeta_E)^kz\,j(s^k)(t).
```

Summing with the coefficients $`b_k`$ and using Step 0(f): $`\sum_kb_k\iota(\zeta_E)^{k\nu}=\iota(Q(\zeta_E^\nu))=\iota(\lambda)`$ and $`\sum_kb_k=Q(1)=q(1)\cdot0=0`$. Hence

```math
\sum_kb_k\,j(s^k)(h-ru')=p^cz^\nu\iota(\lambda)-rz\,t'=z\,(\sigma-rt'),
```

and $`z\,\pi(x')=z\,(\sigma-rt')y_v`$. By Step 0(b), $`\pi(x')=(\sigma-rt')y_v`$. This holds for every $`v\in C`$, so $`\sigma\in I_{r,0}(i)`$, and therefore $`p^{c_{\nu-1}}z^{\nu-1}=p^cz^{\nu-1}\in I_{r,0}(i)`$. This completes the induction.

**Step 3 (counting roots).** The claim at $`\nu=0`$ gives $`p^{m\,N(0)}\in I_{r,0}(i)`$. Since $`\bar\zeta`$ is a primitive $`e`$-th root of unity, $`k\mapsto\bar\zeta^{\,k}`$ is injective on $`\{0,\dots,e-1\}`$: $`\bar\zeta^{\,k}=\bar\zeta^{\,k'}`$ with $`0\le k< k'< e`$ would give $`e\mid k'-k`$. So $`N(0)`$ is at most the number of distinct roots of the nonzero polynomial $`\bar Q`$ in the field $`\mathbb F_{p^f}`$, which is at most $`\deg\bar Q=D+1`$. Hence $`m\,N(0)\le m(D+1)\le\kappa`$, and $`p^\kappa=p^{\kappa-m\,N(0)}p^{m\,N(0)}\in I_{r,0}(i)=I_{p^{\kappa+1},0}(i)`$.

**Step 4 (Nakayama).** By [Nakayama's lemma for the lifting ideal](grh_lift_ideal_le_of_p_pow_mem.md) with $`c=\kappa`$, the membership $`p^\kappa\in I_{p^{\kappa+1},0}(i)`$ gives $`I_{p^{\kappa+1},0}(i)\subseteq I_{0,0}(i)`$. Hence $`p^\kappa\in I_{0,0}(i)`$, that is, $`p^\kappa E^0`$ kills the cokernel of $`S`$ at $`i`$. Since $`i`$ was arbitrary, this proves the statement. $`\square`$

## Formalization

```lean
lemma killsCokernel_of_isKilledBy (hn : ∀ i, ∀ u ∈ S.U i, u ≤ n) (hq : q.Monic) (hm : d.e ≤
  p ^ m) {κ i} (hp : n + κ + 2 < p) (hc : m * (q.natDegree + 1) ≤ κ) : S.KillsCokernel i κ 0 :=
```
