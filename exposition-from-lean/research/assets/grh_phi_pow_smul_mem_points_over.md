---
type: lemma
title: "Frobenius powers move points over a class forward along the letters"
status: draft
source:
  kind: note
depends_on: [grh_phi_pow_mem_kisin_loc, grh_phi_pow_smul_constant_at, grh_phi_pow_mem_with_exponents, grh_smul_sub_mem_z_tau_unit_smul_of_deep, grh_frob_group_smul_smul, grh_z_tau_unit_smul, grh_smul_phi_pow_comm, grh_mem_with_exponents_of_mem_hodge_fil, grh_frob_e_dvd_phi_pow_tau, grh_phi_inv_to_bd_r_mem_hodge_fil_one_iff]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_pairing_side, grh_ext_lattice, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_step_back, grh_frob_exponent, grh_frob_group_phi, grh_z_tau, grh_z_tau_unit, grh_hodge_fil, grh_jump_lattice_value_at, grh_forms_of_type, grh_frob_e, grh_letter_frob, grh_jump_lattice_hom, grh_ambient]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.phi_pow_smul_mem_pointsOver"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "218-227"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with distinguished subgroup $`\Gamma'`$, and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with class set $`C_S`$. Write $`L^{\mathrm{ext}}_S`$ for its [extension jump lattice](../definitions/grh_ext_lattice.md), $`X=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S`$ for its ambient module with the [semilinear action](../definitions/grh_semilinear_act.md) of the Frobenius group, and $`\pi_W`$ for the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$.

For a [letter](../definitions/grh_kummer_chart_letter.md) $`i`$, $`e\in\mathbb N`$, $`c\in C_S`$ and families $`o_1,o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, a *point of $`S`$ over $`p^ec`$ at $`i`$ with exponents $`o_1`$ and depth $`o`$&#8203;* is an $`x\in X`$ with $`x\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$ ([localized Kisin module](../definitions/grh_kisin_loc.md)), $`\pi_W(x)=p^e\mathrm{pr}_i(1\otimes c)`$ ([constant](../definitions/grh_constant_at.md) at $`i`$), $`x\in X^{o_1}_i(L^{\mathrm{ext}}_S)`$ ([letter submodule with exponents](../definitions/grh_with_exponents.md)), and $`g\cdot x-x\in X^{o}_i(L^{\mathrm{ext}}_S)`$ for every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$.

Let $`i`$ be a letter, $`l,e\in\mathbb N`$, $`c\in C_S`$, and $`o,o'\colon\mathbb N\times\mathbb Z\to\mathbb Z`$. If $`w`$ is a point of $`S`$ over $`p^ec`$ at the letter $`i^{p^{-l}}`$ ($`i`$ [stepped back](../definitions/grh_step_back.md) $`l`$ times) with exponents $`o`$ and depth $`o'`$, then $`\varphi^l\cdot w`$, with $`\varphi`$ the [distinguished Frobenius element](../definitions/grh_frob_group_phi.md), is a point of $`S`$ over $`p^ec`$ at $`i`$ with exponents $`o^{(l,0)}`$ and depth $`o'^{(l,1)}`$, the [shifted families](../definitions/grh_frob_exponent.md): $`o^{(l,0)}(m,u)=0`$ and $`o'^{(l,1)}(m,u)=1`$ for $`m< l`$, and $`o^{(l,0)}(m,u)=o(m-l,u)`$, $`o'^{(l,1)}(m,u)=o'(m-l,u)`$ for $`m\ge l`$.

## Proof

**Step 0 (setup).** Write $`L=L^{\mathrm{ext}}_S`$, $`\mathcal N=\mathfrak M^{\mathrm{loc}}(L)`$, and let $`F\colon h\mapsto h^p`$ be the [Frobenius permutation](../definitions/grh_letter_frob.md) of the letters. Put $`i_0=i^{p^{-l}}=(F^l)^{-1}(i)`$. The hypothesis on $`w`$ says:

- (P1) $`w\in\mathcal N`$;
- (P2) $`\pi_W(w)=p^e\mathrm{pr}_{i_0}(1\otimes c)`$;
- (P3) $`w\in X^{o}_{i_0}(L)`$;
- (P4) $`g\cdot w-w\in X^{o'}_{i_0}(L)`$ for every $`g\in\Gamma'`$.

Put $`x=\varphi^l\cdot w`$. We must show:

- (Q1) $`x\in\mathcal N`$;
- (Q2) $`\pi_W(x)=p^e\mathrm{pr}_i(1\otimes c)`$;
- (Q3) $`x\in X^{o^{(l,0)}}_i(L)`$;
- (Q4) $`g\cdot x-x\in X^{o'^{(l,1)}}_i(L)`$ for every $`g\in\Gamma'`$.

The Frobenius group acts on $`X`$ by a left group action, and each element acts additively ([semilinear action](../definitions/grh_semilinear_act.md)). In particular $`\varphi^l`$ commutes with differences and with multiplication by the natural number $`p^e`$. The element $`\varphi^l=(\varphi^l,1_\Gamma)`$ acts on $`A_{\inf}`$ by the $`l`$-th power of Witt-vector Frobenius, a ring automorphism of $`A_{\inf}`$. For a family $`d`$, the family $`d_l`$ of [the Frobenius shift of exponent bounds](grh_phi_pow_mem_with_exponents.md) ($`0`$ for $`a< l`$, $`d(a-l,u)`$ for $`a\ge l`$) is exactly the [shifted family](../definitions/grh_frob_exponent.md) $`d^{(l,0)}`$. Also, the letter $`\sigma^{-l}i`$ used there is $`(F^l)^{-1}(i)=i_0`$.

**Step 1 (Q1).** By (P1) and [Frobenius stability of the localized Kisin module](grh_phi_pow_mem_kisin_loc.md), applied to the jump lattice $`L`$ with $`\ell=l`$, we get $`x=\varphi^l\cdot w\in\mathcal N`$.

**Step 2 (Q2).** The [projection](../definitions/grh_proj_triv.md) $`\pi_S\colon L^{\mathrm{ext}}_S\to L^{\mathrm{triv}}_S`$ is an [equivariant map of jump lattices](../definitions/grh_jump_lattice_hom.md), and $`\pi_W=1\otimes\pi_S`$ is its $`W(C^\flat)`$-linear extension, $`w\otimes t\mapsto w\otimes\pi_S(t)`$, from $`X`$ to the [ambient module](../definitions/grh_ambient.md) $`X^{\mathrm{triv}}=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{triv}}_S`$, which carries its own semilinear action.

*Claim 2.1.* For every $`y\in X`$, $`\pi_W(\varphi^l\cdot y)=\varphi^l\cdot\pi_W(y)`$.

*Proof of Claim 2.1.* Both sides are additive in $`y`$: $`\pi_W`$ is additive, and the action of $`\varphi^l`$ on $`X`$ and on $`X^{\mathrm{triv}}`$ is additive ([semilinear action](../definitions/grh_semilinear_act.md)). Every element of $`X=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S`$ is a finite sum of pure tensors, and both sides vanish at $`y=0`$, so it suffices to treat $`y=w\otimes t`$ with $`w\in W(C^\flat)`$ and $`t\in L^{\mathrm{ext}}_S`$. Here $`\varphi^l=(\varphi^l,1_\Gamma)`$, so by the pure-tensor formula of the semilinear action, $`\varphi^l\cdot(w\otimes t)=\varphi^l(j(1_\Gamma)\cdot w)\otimes\rho(1_\Gamma)t`$, and the same formula holds in $`X^{\mathrm{triv}}`$. Using that $`\pi_S`$ intertwines the representations, $`\pi_S(\rho(g)t)=\rho^{\mathrm{triv}}(g)\pi_S(t)`$ (here with $`g=1_\Gamma`$),

```math
\pi_W\bigl(\varphi^l\cdot(w\otimes t)\bigr)=\varphi^l(j(1_\Gamma)\cdot w)\otimes\pi_S(\rho(1_\Gamma)t)=\varphi^l(j(1_\Gamma)\cdot w)\otimes\rho^{\mathrm{triv}}(1_\Gamma)\pi_S(t)=\varphi^l\cdot\bigl(w\otimes\pi_S(t)\bigr)=\varphi^l\cdot\pi_W(w\otimes t).
```

This proves the claim. $`\square`$

By Claim 2.1 with $`y=w`$, together with (P2) and additivity of the action of $`\varphi^l`$,

```math
\pi_W(\varphi^l\cdot w)=\varphi^l\cdot\pi_W(w)=\varphi^l\cdot\bigl(p^e\mathrm{pr}_{i_0}(1\otimes c)\bigr)=p^e\,\varphi^l\cdot\mathrm{pr}_{i_0}(1\otimes c).
```

By [the Frobenius action on letter projections of constant tensors](grh_phi_pow_smul_constant_at.md), applied at the letter $`i_0`$, we have $`\varphi^l\cdot\mathrm{pr}_{i_0}(1\otimes c)=\mathrm{pr}_{F^l(i_0)}(1\otimes c)`$. Since $`F^l(i_0)=F^l\bigl((F^l)^{-1}(i)\bigr)=i`$, this proves (Q2).

**Step 3 (Q3).** By (P3), $`w\in X^{o}_{\sigma^{-l}i}(L)`$. [The Frobenius shift of exponent bounds](grh_phi_pow_mem_with_exponents.md), with letter $`i`$, shift $`l`$ and family $`o`$, gives $`\varphi^l\cdot w\in X^{o_l}_i(L)=X^{o^{(l,0)}}_i(L)`$.

**Step 4 (Q4).** Fix $`g\in\Gamma'`$. Let $`\delta=\tau z\in A_{\inf}`$ be the [chart element](../definitions/grh_z_tau.md) and $`u\in W(C^\flat)^\times`$ the [unit representing it](../definitions/grh_z_tau_unit.md). Put $`v=g\cdot w-w`$.

(4a) By (P1) and (P4), [division by the chart scalar](grh_smul_sub_mem_z_tau_unit_smul_of_deep.md) (applied to $`L`$, the letter $`i_0`$, the family $`o'`$ and the element $`w`$) gives

```math
y:=u^{-1}\cdot v\in X^{o'}_{i_0}(L).
```

(4b) By [the Frobenius shift of exponent bounds](grh_phi_pow_mem_with_exponents.md) with family $`o'`$, we get $`Y:=\varphi^l\cdot y\in X^{d}_i(L)`$, where $`d=o'^{(l,0)}`$.

(4c) Put $`r=\varphi^l\cdot\delta\in A_{\inf}`$. Since $`X^{d}_i(L)`$ is an $`A_{\inf}`$-submodule of $`X`$ ([letter submodule with exponents](../definitions/grh_with_exponents.md)), we have $`r\cdot Y\in X^{d}_i(L)`$.

(4d) *Identity $`r\cdot Y=g\cdot x-x`$.* By [semilinearity of the Frobenius–Galois action](grh_frob_group_smul_smul.md) with $`m=\varphi^l`$ and the scalar $`\delta\in A_{\inf}`$,

```math
r\cdot Y=(\varphi^l\cdot\delta)\cdot(\varphi^l\cdot y)=\varphi^l\cdot(\delta\cdot y).
```

By [the equality of the actions of the chart element and its unit](grh_z_tau_unit_smul.md), $`\delta\cdot y=u\cdot(u^{-1}\cdot v)=(uu^{-1})\cdot v=v`$ in the $`W(C^\flat)`$-module $`X`$. Hence, by additivity and by [the commutation](grh_smul_phi_pow_comm.md) of $`\Gamma'`$ with Frobenius powers (with $`a=l`$),

```math
r\cdot Y=\varphi^l\cdot(g\cdot w)-\varphi^l\cdot w=g\cdot(\varphi^l\cdot w)-\varphi^l\cdot w=g\cdot x-x.
```

So $`g\cdot x-x\in X^{d}_i(L)`$ by (4c).

(4e) *Raising the exponents.* Put $`d'=o'^{(l,1)}`$. We apply [the exponent-change criterion](grh_mem_with_exponents_of_mem_hodge_fil.md) to $`r\cdot Y\in X^d_i(L)`$ with $`c=d`$ and $`c'=d'`$. Let $`a\in\mathbb N`$ and $`u'\in U_{i^{p^{-a}}}`$ with $`d(a,u')< d'(a,u')`$, and let $`\mu\in\mathcal F_L(i^{p^{-a}},u')`$ be a [form of that type](../definitions/grh_forms_of_type.md). If $`a\ge l`$, then $`d(a,u')=o'(a-l,u')=d'(a,u')`$, which contradicts the strict inequality. Hence $`a< l`$, and then $`d(a,u')=0`$ and $`d'(a,u')=1`$. We must show $`\mu(\varphi^{-a}(r\cdot Y))\in\mathrm{Fil}^1B_{\mathrm{dR}}`$.

By the scalar law of the [value maps](../definitions/grh_jump_lattice_value_at.md),

```math
\mu\bigl(\varphi^{-a}(r\cdot Y)\bigr)=\iota\bigl(\varphi^{-a}(r)\bigr)\cdot\mu(\varphi^{-a}Y),
```

where $`\iota\colon A_{\inf}\to B_{\mathrm{dR}}`$ is the structure map. Since $`Y\in X^d_i(L)`$, the second factor lies in $`\mathrm{Fil}^{d(a,u')}B_{\mathrm{dR}}=\mathrm{Fil}^0B_{\mathrm{dR}}`$. For the first factor, $`\varphi^l`$ is a ring endomorphism of $`A_{\inf}`$, so $`r=\varphi^l(\tau)\,\varphi^l(z)`$. Since $`a< l`$, [the divisibility of Frobenius iterates](grh_frob_e_dvd_phi_pow_tau.md) of $`\tau`$ gives $`\varphi^a(E)\mid\varphi^l(\tau)`$, hence $`\varphi^a(E)\mid r`$ in $`A_{\inf}`$. By [the divisibility criterion for the first filtration step](grh_phi_inv_to_bd_r_mem_hodge_fil_one_iff.md), $`\iota(\varphi^{-a}(r))\in\mathrm{Fil}^1B_{\mathrm{dR}}`$. Finally, by the definition of the [de Rham filtration](../definitions/grh_hodge_fil.md), $`\mathrm{Fil}^mB_{\mathrm{dR}}\cdot\mathrm{Fil}^nB_{\mathrm{dR}}\subseteq\mathrm{Fil}^{m+n}B_{\mathrm{dR}}`$, since $`(\alpha t^m)(\beta t^n)=(\alpha\beta)t^{m+n}`$ with $`\alpha,\beta\in B_{\mathrm{dR}}^+`$. With $`m=1`$ and $`n=0`$ this gives $`\mu(\varphi^{-a}(r\cdot Y))\in\mathrm{Fil}^1B_{\mathrm{dR}}=\mathrm{Fil}^{d'(a,u')}B_{\mathrm{dR}}`$.

The criterion therefore yields $`r\cdot Y\in X^{d'}_i(L)`$, that is, $`g\cdot x-x\in X^{o'^{(l,1)}}_i(L)`$ by (4d). Since $`g\in\Gamma'`$ was arbitrary, this proves (Q4).

Together, (Q1) to (Q4) say that $`\varphi^l\cdot w`$ is a point of $`S`$ over $`p^ec`$ at $`i`$ with exponents $`o^{(l,0)}`$ and depth $`o'^{(l,1)}`$. $`\blacksquare`$

## Formalization

```lean
lemma phi_pow_smul_mem_pointsOver (hw : w ∈ S.pointsOver c (i.stepBack l) e o o') :
  FrobGroup.φ ^ l • w ∈ S.pointsOver c i e (frobExponent l 0 o) (frobExponent l 1 o')
```
