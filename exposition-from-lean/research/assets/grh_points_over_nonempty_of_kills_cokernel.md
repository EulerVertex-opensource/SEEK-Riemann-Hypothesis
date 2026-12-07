---
type: lemma
title: "A point over a class from a cokernel annihilator"
status: draft
source:
  kind: note
depends_on: [grh_exists_lift_of_mem_lift_ideal, grh_constant_at_mem_loc_letter_part, grh_frob_e_unit_zpow_smul_mem_kisin_loc, grh_frob_e_unit_pow_smul, grh_frob_e_unit_zpow_mem_with_exponents, grh_smul_sub_mem_with_exponents]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_pairing_side, grh_kills_cokernel, grh_ext_lattice, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_step_back, grh_lift_ideal, grh_std_exponent, grh_triv_lattice, grh_frob_e, grh_frob_e_unit]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.pointsOver_nonempty_of_killsCokernel"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "153-159"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with distinguished subgroup $`\Gamma'`$, and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with class set $`C_S`$. Write $`L^{\mathrm{ext}}_S`$ for its [extension jump lattice](../definitions/grh_ext_lattice.md), $`X`$ for the ambient module $`W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S`$, on which the Frobenius group acts by the [semilinear action](../definitions/grh_semilinear_act.md), and $`\pi_W\colon X\to W(C^\flat)\otimes_{\mathbb Z_p}C_S`$ for the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$.

For a [letter](../definitions/grh_kummer_chart_letter.md) $`i`$, $`e\in\mathbb N`$, $`c\in C_S`$ and two families $`o_1,o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, call $`x\in X`$ a *point of $`S`$ over $`p^ec`$ at $`i`$ with exponents $`o_1`$ and depth $`o`$&#8203;* if

- $`x\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$ (the [localized Kisin module](../definitions/grh_kisin_loc.md));
- $`\pi_W(x)=p^e\mathrm{pr}_i(1\otimes c)`$, with $`\mathrm{pr}_i(1\otimes c)`$ the [constant](../definitions/grh_constant_at.md) at $`i`$;
- $`x\in X^{o_1}_i(L^{\mathrm{ext}}_S)`$, the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`o_1`$;
- $`g\cdot x-x\in X^{o}_i(L^{\mathrm{ext}}_S)`$ for every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$.

For $`t\in\mathbb Z`$ let $`r_t\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ be the family $`r_t(0,u)=t-u`$ and $`r_t(m,u)=-u`$ for $`m\ge1`$.

Let $`i`$ be a letter and $`\kappa,s\in\mathbb N`$, and assume that $`p^\kappa E^s`$ [kills the cokernel](../definitions/grh_kills_cokernel.md) at $`i`$ for $`S`$. Then for every $`c\in C_S`$ there is a point of $`S`$ over $`p^\kappa c`$ at $`i`$ with exponents $`r_{-s}`$ and depth $`r_{-s}`$.

## Proof

Fix $`c\in C_S`$. Write $`L_0=L^{\mathrm{triv}}_S`$ for the [trivial-action jump lattice](../definitions/grh_triv_lattice.md) on $`C_S`$ and $`L_1=L^{\mathrm{ext}}_S`$. The [standard exponent](../definitions/grh_std_exponent.md) at level $`0`$ is $`c_0(a,u)=-u\,\mathbf 1_{a\ge0}=-u`$ for all $`a\in\mathbb N`$ and $`u\in\mathbb Z`$. For a jump lattice $`L`$ put $`M_{0,i}(L)=\mathfrak M^{\mathrm{loc}}(L)\cap X^{c_0}_i(L)`$. Let $`u_0\in W(C^\flat)^\times`$ be $`\varphi^0(E)=E`$ viewed as a [unit](../definitions/grh_frob_e_unit.md) of $`W(C^\flat)`$. Here $`\varphi^0(E)=E`$ because $`\varphi^{\circ0}=\mathrm{id}`$ in the definition of the [Frobenius iterate](../definitions/grh_frob_e.md). The ring $`A_{\inf}`$ acts on $`X`$ and on $`W(C^\flat)\otimes_{\mathbb Z_p}C_S`$ through the canonical map $`\iota\colon A_{\inf}\to W(C^\flat)`$.

**Step 1 (a lift of $`p^\kappa E^s\mathrm{pr}_i(1\otimes c)`$).** By the definition of [killing the cokernel](../definitions/grh_kills_cokernel.md), the element $`h=p^\kappa E^s`$ of the chart ring $`S_k`$ has image in the [lifting ideal](../definitions/grh_lift_ideal.md) $`I_{0,0}(i)`$ of $`S`$. Apply [the lifting lemma for the lifting ideal](grh_exists_lift_of_mem_lift_ideal.md) with $`r=l=0`$. It gives $`t\in S_k`$ such that every $`y\in M_{0,i}(L_0)`$ has some $`x\in M_{0,i}(L_1)`$ with $`\pi_W(x)=(h-0\cdot t)\cdot y=p^\kappa E^s\cdot y`$. Put $`y=\mathrm{pr}_i(1\otimes c)`$. By [the membership of constants in the letter part](grh_constant_at_mem_loc_letter_part.md) with $`l=0`$, $`y\in M_{0,i}(L_0)`$. So there is $`x\in X`$ with

```math
x\in\mathfrak M^{\mathrm{loc}}(L_1),\qquad x\in X^{c_0}_i(L_1),\qquad \pi_W(x)=p^\kappa E^s\cdot\mathrm{pr}_i(1\otimes c).
```

**Step 2 (the candidate).** Put $`x'=u_0^{-s}\cdot x\in X`$, where $`u_0^{-s}`$ is the power in the unit group $`W(C^\flat)^\times`$ acting on the first tensor factor. We show that $`x'`$ is a point of $`S`$ over $`p^\kappa c`$ at $`i`$ with exponents $`r_{-s}`$ and depth $`r_{-s}`$.

**Step 3 (Kisin condition).** By [the invariance of the localized Kisin module under powers](grh_frob_e_unit_zpow_smul_mem_kisin_loc.md) of $`\varphi^a(E)`$, applied with $`a=0`$ and $`n=-s`$, we get $`u_0^{-s}x\in\mathfrak M^{\mathrm{loc}}(L_1)`$ if and only if $`x\in\mathfrak M^{\mathrm{loc}}(L_1)`$. The latter holds by Step 1, so $`x'\in\mathfrak M^{\mathrm{loc}}(L_1)`$.

**Step 4 (image).** The map $`\pi_W=\mathrm{id}_{W(C^\flat)}\otimes\pi_S`$ is the scalar extension of the $`\mathbb Z_p`$-linear map $`\pi_S`$, so it is $`W(C^\flat)`$-linear. The $`A_{\inf}`$-actions on source and target both factor through $`\iota`$, so $`\pi_W`$ is also $`A_{\inf}`$-linear. By [the comparison of the unit and the element](grh_frob_e_unit_pow_smul.md) with $`a=0`$ and $`n=s`$, $`E^s\cdot z=u_0^s\cdot z`$ for every $`z`$ in the ambient module $`W(C^\flat)\otimes_{\mathbb Z_p}C_S`$ of $`L_0`$. The scalar $`p^\kappa\in A_{\inf}`$ acts as the integer multiple $`p^\kappa`$. Using that $`W(C^\flat)`$ is commutative,

```math
\pi_W(x')=u_0^{-s}\cdot\pi_W(x)=u_0^{-s}\cdot\bigl(p^\kappa\,u_0^{s}\cdot\mathrm{pr}_i(1\otimes c)\bigr)=p^\kappa\mathrm{pr}_i(1\otimes c).
```

**Step 5 (exponents $`r_{-s}`$).** We have $`x\in X^{c_0}_i(L_1)`$ by Step 1. Apply [the shift of exponents by powers](grh_frob_e_unit_zpow_mem_with_exponents.md) of $`\varphi^b(E)`$ with $`b=0`$, $`m=-s`$, $`c=c_0`$ and $`c'=r_{-s}`$. Its hypothesis requires, for all $`a\in\mathbb N`$ and all jumps $`u`$ at the letter $`a`$ steps back from $`i`$,

```math
r_{-s}(a,u)\le c_0(a,u)+\begin{cases}-s & a=0,\\0 & a\ne0.\end{cases}
```

For $`a=0`$ both sides equal $`-s-u`$, and for $`a\ge1`$ both sides equal $`-u`$. Hence $`x'=u_0^{-s}\cdot x\in X^{r_{-s}}_i(L_1)`$.

**Step 6 (depth $`r_{-s}`$).** By Step 5 and [the stability of exponent submodules](grh_smul_sub_mem_with_exponents.md) under $`g\cdot x-x`$, $`g\cdot x'-x'\in X^{r_{-s}}_i(L_1)`$ for every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$.

Steps 3 to 6 are the four defining conditions of a point of $`S`$ over $`p^\kappa c`$ at $`i`$ with exponents $`r_{-s}`$ and depth $`r_{-s}`$. Since $`c\in C_S`$ was arbitrary, the claim holds for every $`c`$. $`\blacksquare`$

## Formalization

```lean
lemma pointsOver_nonempty_of_killsCokernel (hK : S.KillsCokernel i κ s) c : (S.pointsOver c i κ
  (raisedAtE (-s)) (raisedAtE (-s))).Nonempty
```
