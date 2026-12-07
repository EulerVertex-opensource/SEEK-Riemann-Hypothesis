---
type: lemma
title: "An additive operator of prescribed cost raising the depth of points over constants"
status: draft
source:
  kind: note
depends_on: [grh_exists_depth_step, grh_smul_sub_mem_hodge_fil_of_value_field, grh_frob_e_zpow_mem_hodge_fil, grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd, grh_phi_inv_to_bd_r_mem_hodge_fil_one_iff, grh_not_frob_e_dvd_z_tau, grh_z_tau_unit_smul, grh_value_at_mem_value_field, grh_gal_monoid_smul_mem_hodge_fil, grh_value_at_smul_sub, grh_smul_sub_mem_z_tau_kisin_loc_ainf, grh_smul_sub_mem_z_tau_unit_smul_of_deep, grh_coord_retract_mem_with_exponents, grh_value_at_coord_retract_sub_mem_hodge_fil, grh_mem_with_exponents_of_mem_hodge_fil, grh_mem_with_exponents_of_le, grh_gal_smul_letter_proj, grh_coord_retract_sum, grh_span_kisin_loc, grh_smul_sub_mem_with_exponents, grh_frob_e_dvd_iff, grh_phi_pow_smul_z, lib_bdr_galois_invariants, lib_infinite_galois_theory, lib_bdr_plus_complete_dvr, lib_ker_theta_generated_by_xi]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_pairing_side, grh_ext_lattice, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_step_back, grh_different_exp, grh_triv_lattice, grh_letter_proj, grh_kisin_loc_ainf, grh_kisin_ainf, grh_jump_lattice_value_at, grh_jump_lattice_forms, grh_forms_of_type, grh_value_field, grh_hodge_fil, grh_z_tau, grh_z_tau_unit, grh_coord_retract, grh_frob_e, grh_chart_phi, grh_chart_s, grh_chart_e, grh_eps_root, grh_eps_tilt, grh_fixes_theta_z, grh_bicommutant, lib_ainf, lib_fontaine_theta, lib_bdr_plus, lib_bdr, grh_fixes_lambda]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.exists_reaches_deep"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "161-191"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with distinguished subgroup $`\Gamma'`$ and [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$, and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with class set $`C_S`$ and jump sets $`U_j`$ at the letters $`j`$. Write $`L^{\mathrm{ext}}_S`$ for its [extension jump lattice](../definitions/grh_ext_lattice.md), $`X=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S`$ for its ambient module with the [semilinear action](../definitions/grh_semilinear_act.md) of the Frobenius group, $`\mathfrak M^{\mathrm{loc}}=\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)\subseteq X`$ for its [localized Kisin module](../definitions/grh_kisin_loc.md), and $`\pi_W`$ for the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$. For a [letter](../definitions/grh_kummer_chart_letter.md) $`i`$ and a family $`o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ write $`X^{o}_i=X^{o}_i(L^{\mathrm{ext}}_S)`$ for the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`o`$, and put

```math
D_i(o)=\bigl\{x\in\mathfrak M^{\mathrm{loc}}:\ \pi_W(x)=\mathrm{pr}_i(1\otimes c')\text{ for some }c'\in C_S,\ \text{and } g\cdot x-x\in X^{o}_i\text{ for all }g\in\Gamma'\bigr\},
```

```math
K_i(o)=\bigl\{w\in\mathfrak M^{\mathrm{loc}}:\ w\in X^{o}_i,\ \pi_W(w)=0\bigr\},
```

where $`\mathrm{pr}_i(1\otimes c')`$ is the [constant](../definitions/grh_constant_at.md) at $`i`$ and $`g`$ runs over the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$. For $`m\in\mathbb N`$ and $`y\in\mathbb Z`$ put $`\mathrm{cost}(m,y)=v_p(y)+\delta_k+3m`$, where $`v_p`$ is the $`p`$-adic valuation with the convention $`v_p(0)=0`$.

Let $`\mathcal I\subset\mathbb N\times\mathbb Z`$ be a finite set and put $`C(\mathcal I)=\sum_{(m,y)\in\mathcal I}\mathrm{cost}(m,y)`$. Then there is an additive map $`A\colon\mathfrak M^{\mathrm{loc}}\to\mathfrak M^{\mathrm{loc}}`$ such that:

1. for every letter $`i`$, every family $`o`$ and every $`x\in D_i(o)`$, one has $`A(x)-p^{C(\mathcal I)}x\in K_i(o)`$;
2. for every letter $`i`$, all families $`o,o'\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ and every $`x\in D_i(o)`$, if $`(m,y)\in\mathcal I`$ for every $`m\in\mathbb N`$, every $`u\in U_{i^{p^{-m}}}`$ (with $`i^{p^{-m}}`$ the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`m`$ times) and every $`y\in\mathbb Z`$ with $`o(m,u)\le y< o'(m,u)`$, then $`A(x)\in D_i(o')`$.

## Proof

**Notation.** Write $`L=L^{\mathrm{ext}}_S`$, with underlying lattice $`T_L=Y\times C_S`$ and representation $`\rho`$. Its ambient module is $`X=W(C^\flat)\otimes_{\mathbb Z_p}T_L`$. Write $`\mathfrak M=\mathfrak M^{\mathrm{loc}}_{\inf}(L)\subseteq X`$ for the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md), an $`A_{\inf}`$-submodule, and $`\mathfrak N=\mathfrak M^{\mathrm{loc}}\subseteq\mathfrak M`$ for the localized Kisin module of the statement. Let $`\mathcal F_L`$ be the [de Rham forms](../definitions/grh_jump_lattice_forms.md) of $`L`$, and let $`\mathcal F_L(h,u)\subseteq\mathcal F_L`$ be the [forms of type](../definitions/grh_forms_of_type.md) $`(h,u)`$. Let $`r\colon\mathfrak M\to\mathfrak N`$ be the [coordinate retraction](../definitions/grh_coord_retract.md). It is additive, and $`r(v)=v`$ for $`v\in\mathfrak N`$.

The same objects for the [trivial-action lattice](../definitions/grh_triv_lattice.md) $`L^{\mathrm{triv}}_S`$ (carrier $`C_S`$, trivial action) carry a superscript $`\mathrm{triv}`$. The map $`\pi_W=\mathrm{id}_{W(C^\flat)}\otimes\pi_S\colon X\to X^{\mathrm{triv}}`$ is $`W(C^\flat)`$-linear and commutes with $`\varphi^{\pm1}`$. It also commutes with every $`g\in\Gamma'`$, because $`g`$ acts by $`j(g)\otimes\rho(g)`$ and $`\pi_S\circ\rho(g)=\pi_S`$.

Further notation:
- $`\iota\colon A_{\inf}\to B_{\mathrm{dR}}`$ is the structure map, and $`\sigma_a=\iota\circ\varphi^{-a}`$.
- For $`\mu\in\mathcal F_L`$, write $`\mu_a(x)=(\mu\circ\varphi^{-a})(x)`$ for the [inverse Frobenius twist](../definitions/grh_jump_lattice_value_at.md).
- $`\mathrm{Fil}^m=t^mB_{\mathrm{dR}}^+`$ is the [de Rham filtration](../definitions/grh_hodge_fil.md).
- $`K'=\overline{\mathbb Q}_p^{\,j(\Gamma')}`$, and $`\mathcal K_a`$ is the [value field](../definitions/grh_value_field.md).
- $`\beta=\tau z\in A_{\inf}`$ is the [chart element](../definitions/grh_z_tau.md), and $`u_\beta\in W(C^\flat)^\times`$ is the [unit](../definitions/grh_z_tau_unit.md) representing it.
- $`E_a=\sigma_a(\varphi^a(E))`$, where $`\varphi^a(E)`$ is the [Frobenius iterate](../definitions/grh_frob_e.md).
- $`\kappa(a,n)=\mathrm{cost}(a,n)`$.

Elements of the Galois monoid $`\Gamma'`$ act on $`A_{\inf}`$, $`\mathcal O_C`$ and $`B_{\mathrm{dR}}`$ through $`j`$.

**Step 0 (standing facts).**

(a) *Filtration.* Each $`\mathrm{Fil}^m`$ is a $`B_{\mathrm{dR}}^+`$-submodule, $`\mathrm{Fil}^{m'}\subseteq\mathrm{Fil}^m`$ for $`m\le m'`$, $`\mathrm{Fil}^m\mathrm{Fil}^{m'}\subseteq\mathrm{Fil}^{m+m'}`$, and $`\mathrm{Fil}^0=B_{\mathrm{dR}}^+`$. These hold because $`\mathrm{Fil}^m=t^mB_{\mathrm{dR}}^+`$. Also $`\iota(A_{\inf})\subseteq B_{\mathrm{dR}}^+`$ and $`K'\subseteq\overline{\mathbb Q}_p\subseteq B_{\mathrm{dR}}^+`$. Elements of $`\Gamma'`$ fix $`K'`$ pointwise, act on $`B_{\mathrm{dR}}`$ by field automorphisms, and preserve every $`\mathrm{Fil}^m`$ by [the Galois stability of the filtration](grh_gal_monoid_smul_mem_hodge_fil.md). Since $`G_p`$ acts on $`A_{\inf}`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) commuting with $`\varphi`$, and $`\iota`$ is $`G_p`$-equivariant, we get $`g\cdot\sigma_a(y)=\sigma_a(g\cdot y)`$ for $`y\in A_{\inf}`$.

(b) *Value field.* By definition, $`\mathcal K_a`$ is a field containing $`K'`$ and the products $`\iota_B(b)\sigma_a(s)`$ for $`b\in S_B`$ and $`s\in\mathcal S_k`$, where $`\mathcal S_k`$ is the [chart ring](../definitions/grh_chart_s.md). Multiplication by $`1`$ commutes with every endomorphism, so $`1`$ lies in the [bicommutant](../definitions/grh_bicommutant.md) $`S_B`$. Hence $`\sigma_a(s)\in\mathcal K_a`$ for every $`s\in\mathcal S_k`$. In particular $`E_a\in\mathcal K_a`$.

(c) *$`E_a\neq0`$.* The iterate $`\varphi^a(E)`$ is computed with the [Frobenius](../definitions/grh_chart_phi.md) on $`\mathcal S_k`$, which is the restriction of $`\varphi`$ on $`A_{\inf}`$. So $`\varphi^{-a}(\varphi^a(E))=E`$ and $`E_a=\iota(E)`$. By the chart axioms, $`E=\xi w`$ for a unit $`w\in A_{\inf}^\times`$. By [the structure](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md) of $`B_{\mathrm{dR}}^+`$, $`\iota(\xi)`$ generates the maximal ideal of the discrete valuation ring $`B_{\mathrm{dR}}^+`$, so $`\iota(\xi)\ne0`$. Hence $`E_a=\iota(\xi)\iota(w)\ne0`$ in the field $`B_{\mathrm{dR}}`$, and $`E_a^{m}E_a^{-m}=1`$ for all $`m\in\mathbb Z`$.

(d) *Descent.* Let $`m\in\mathbb Z`$ and $`y\in B_{\mathrm{dR}}`$, and suppose $`g\cdot y-y\in\mathrm{Fil}^m`$ for every $`g\in\Gamma'`$. We show that $`y-c\in\mathrm{Fil}^m`$ for some $`c\in K'`$.

By the [Kummer chart](../definitions/grh_kummer_chart.md) axioms there is a neighbourhood $`V`$ of $`1`$ in $`G_p`$ with $`j^{-1}(V)\subseteq\Gamma'`$. Hence $`j(\Gamma')\supseteq j(\Gamma)\cap V`$. Since $`j(\Gamma)`$ is open, $`j(\Gamma')`$ contains a neighbourhood of $`1`$, so this subgroup is open in $`G_p`$. By [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`j(\Gamma')=\mathrm{Gal}(\overline{\mathbb Q}_p/K')=G_{K'}`$ and $`[K':\mathbb Q_p]<\infty`$. Thus the class of $`y`$ in $`B_{\mathrm{dR}}/\mathrm{Fil}^m`$ is $`G_{K'}`$-invariant. By [the Galois invariants](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_galois_invariants.md) of $`B_{\mathrm{dR}}`$, this class is the image of some $`c\in K'`$ when $`m\ge1`$, and it is $`0`$ when $`m\le0`$; in the second case take $`c=0`$.

(e) *The sets $`D_i(o)`$ and $`K_i(o)`$.* The map $`c'\mapsto\mathrm{pr}_i(1\otimes c')`$ is additive, so its image is an additive subgroup. The maps $`\pi_W`$ and $`x\mapsto g\cdot x-x`$ are additive, and $`X^o_i`$ is an $`A_{\inf}`$-submodule. Hence $`D_i(o)`$ and $`K_i(o)`$ are additive subgroups of $`\mathfrak N`$, closed under multiplication by integers.

We also have $`K_i(o)\subseteq D_i(o)`$. Indeed, if $`w\in K_i(o)`$, then $`\pi_W(w)=0=\mathrm{pr}_i(1\otimes0)`$. And $`g\cdot w-w\in X^o_i`$ for every $`g\in\Gamma'`$, by [the stability of exponent submodules under Galois differences](grh_smul_sub_mem_with_exponents.md).

(f) *Twists.* For $`y\in A_{\inf}`$ and $`x\in X`$, $`\mu_a(yx)=\sigma_a(y)\mu_a(x)`$ (definition of the twist), and $`\mu_a`$ is additive. By [the action of the unit](grh_z_tau_unit_smul.md) $`\tau z`$, $`\beta\cdot(u_\beta^{-1}x)=u_\beta u_\beta^{-1}x=x`$. Hence

```math
\sigma_a(\beta)\,\mu_a(u_\beta^{-1}x)=\mu_a(x)\qquad(x\in X).
```

For $`x\in\mathfrak N`$, $`\mu\in\mathcal F_L`$ and $`g\in\Gamma'`$, [the twist of a Galois difference](grh_value_at_smul_sub.md) gives $`\mu_a(g x-x)=g\cdot\mu_a(x)-\mu_a(x)`$, since $`\mathfrak N\subseteq\mathfrak M`$. By [values in the value field](grh_value_at_mem_value_field.md), $`\mu_a(x)\in\mathcal K_a`$.

**Claim 1 (Galois averaging at level $`a`$).** Let $`a\in\mathbb N`$ and $`N_a=p^{\kappa(a,0)}=p^{\delta_k+3a}`$, recalling that $`v_p(0)=0`$. For each $`0\le l< N_a`$, choose $`t_l\in\Gamma'`$ with $`j(t_l)z=[\varepsilon]^lz`$; this is possible by the last Kummer chart axiom. Then for every $`g\in\Gamma'`$ and every $`s\in\mathcal S_k`$,

```math
\varphi^a(E)\ \Big|\ g\cdot\sum_{l< N_a}t_l\cdot s-\sum_{l< N_a}t_l\cdot s\qquad\text{in }A_{\inf}.
```

*Proof.* Let $`v`$ be the valuation of $`\mathcal O_C`$ with $`v(p)=1`$. Put $`\psi=\theta\circ\varphi^{-a}\colon A_{\inf}\to\mathcal O_C`$, a ring homomorphism. Since [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta`$ is $`G_p`$-equivariant and $`G_p`$ commutes with $`\varphi`$, we have $`\psi(h\cdot y)=h(\psi(y))`$ for $`h\in G_p`$. Also $`\theta([x])=x^\sharp`$ and $`\varphi([x])=[x^p]`$.

(i) *Put $`\pi=\theta(z)`$. Then $`v(\pi)>0`$.* We have $`E=\xi w`$ with $`w`$ a unit, and $`\theta(\xi)=0`$ by $`\ker\theta=\xi A_{\inf}`$ [↗](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md). So $`\theta(E)=0`$. By [the definition](../definitions/grh_chart_e.md) of $`E`$, $`E=z^e\alpha(U)+p`$ with $`U`$ a unit series, so $`\theta(\alpha(U))\in\mathcal O_C^\times`$ and $`\pi^e\theta(\alpha(U))=-p`$. If $`e=0`$, then $`p`$ would be a unit of $`\mathcal O_C`$, which is false. Hence $`e\ge1`$ and $`e\,v(\pi)=1`$.

(ii) *$`\psi(z^{p^aq})=\pi^q`$ for $`q\in\mathbb N`$.* By [the Frobenius](grh_phi_pow_smul_z.md) on $`z`$, $`\varphi^a(z^q)=z^{p^aq}`$, so $`\varphi^{-a}(z^{p^aq})=z^q`$.

(iii) *Put $`\zeta=\psi([\varepsilon])`$. Then for $`m\in\mathbb N`$: $`\zeta^m=1`$ iff $`p^a\mid m`$.* First, $`\zeta^{p^a}=\psi([\varepsilon]^{p^a})=\psi(\varphi^a[\varepsilon])=\theta([\varepsilon])=\varepsilon^\sharp=1`$, by [the definition](../definitions/grh_eps_root.md) of $`\varepsilon^{1/p}`$ and $`\varepsilon=(\varepsilon^{1/p})^p`$ ([definition](../definitions/grh_eps_tilt.md)). Now let $`a\ge1`$. Then $`\zeta^{p^{a-1}}=\psi(\varphi^{a-1}[\varepsilon])=\theta(\varphi^{-1}[\varepsilon])`$. Since $`\varphi([\varepsilon^{1/p}])=[\varepsilon]`$, this equals $`\theta([\varepsilon^{1/p}])=(\varepsilon^{1/p})^\sharp\neq1`$. So the order of $`\zeta`$ divides $`p^a`$ but not $`p^{a-1}`$, hence equals $`p^a`$. For $`a=0`$ the order is $`1`$.

(iv) *Let $`b\colon W(\mathbb F_{p^f})\to A_{\inf}`$ send $`\lambda`$ to $`\alpha(\lambda)`$, viewing $`\lambda`$ as a constant series. Every $`g\in\Gamma'`$ fixes $`\pi`$ and $`\psi(b(\lambda))`$.* Since $`g\in\Gamma'`$, the [chart axiom](../definitions/grh_fixes_theta_z.md) gives $`g(\pi)=\pi`$ and [pointwise fixation of the Witt coefficients](../definitions/grh_fixes_lambda.md), so $`g\cdot b(\lambda)=b(\lambda)`$. By equivariance, $`g(\psi(b(\lambda)))=\psi(g\cdot b(\lambda))=\psi(b(\lambda))`$. Moreover $`g`$ maps $`\mathcal O_C=\theta(A_{\inf})`$ into itself, by equivariance.

Now let $`s=\alpha(F)`$ with $`F=\sum_mf_mX^m`$, and put $`Y=\sum_{l< N_a}t_l\cdot s`$. Fix $`q\in\mathbb N`$ and put $`M=p^aq`$. Write $`F=\sum_{m< M}f_mX^m+X^MH`$. Since $`\alpha`$ is a $`W(\mathbb F_{p^f})`$-algebra map with $`\alpha(X)=z`$, we get $`s=\sum_{m< M}b(f_m)z^m+z^Mh`$ with $`h=\alpha(H)`$.

For a monomial, $`t_l\cdot(b(f)z^m)=b(f)[\varepsilon]^{lm}z^m`$, because $`t_l\in\Gamma'`$ fixes $`b(f)`$. Hence

```math
\psi\Bigl(\sum_{l< N_a}t_l\cdot\bigl(b(f)z^m\bigr)\Bigr)=\psi(b(f))\,\psi(z^m)\sum_{l< N_a}(\zeta^m)^l .
```

We have $`a\le\delta_k+3a`$, so $`p^a\mid N_a`$. If $`p^a\nmid m`$, then $`\zeta^m\ne1`$ and $`(\zeta^m)^{N_a}=1`$ by (iii), so the geometric sum is $`((\zeta^m)^{N_a}-1)/(\zeta^m-1)=0`$. If $`m=p^am'`$, the sum is $`N_a`$ and $`\psi(z^m)=\pi^{m'}`$ by (ii). For the tail, $`\psi(t_l\cdot z^Mh)=j(t_l)(\pi^q\psi(h))=\pi^q\,j(t_l)(\psi(h))`$ by (ii) and (iv). Therefore

```math
\psi(Y)=c_q+\pi^qR_q,\qquad c_q=N_a\sum_{m'< q}\psi(b(f_{p^am'}))\,\pi^{m'},\qquad R_q=\sum_{l< N_a}j(t_l)(\psi(h))\in\mathcal O_C .
```

By (iv), $`g(c_q)=c_q`$ and $`g(\pi^q)=\pi^q`$. So

```math
\psi(g\cdot Y-Y)=g(\psi(Y))-\psi(Y)=\pi^q\bigl(g(R_q)-R_q\bigr),
```

which has valuation $`\ge q\,v(\pi)`$. This holds for every $`q`$, and $`v(\pi)>0`$ by (i), so $`\psi(g\cdot Y-Y)=0`$, that is, $`\theta(\varphi^{-a}(gY-Y))=0`$. By [the divisibility criterion](grh_frob_e_dvd_iff.md), $`\varphi^a(E)\mid g\cdot Y-Y`$. $`\square`$

**Claim 2 (one depth step).** Let $`a\in\mathbb N`$ and $`n\in\mathbb Z`$, and put $`\kappa=\kappa(a,n)`$. Then there are $`m\in\mathbb N`$, $`t_1,\dots,t_m\in\Gamma'`$ and $`\upsilon\in A_{\inf}`$ with the following property. For every $`x\in\mathfrak N`$ and every $`\mu\in\mathcal F_L`$, put

```math
x^\sharp=p^\kappa x+\sum_{l=1}^m\upsilon\,u_\beta^{-1}(t_lx-x).
```

If $`\mu_a(x)-c\in\mathrm{Fil}^n`$ for some $`c\in K'`$, then $`\mu_a(x^\sharp)-c'\in\mathrm{Fil}^{n+1}`$ for some $`c'\in K'`$.

*Proof.* Write $`V=\mu_a(x)`$. By Step 0(f), $`V\in\mathcal K_a`$.

*Case $`n\neq0`$.* By [the Galois step of prescribed cost](grh_exists_depth_step.md), there are $`g\in\Gamma'`$, $`\omega\in A_{\inf}^\times`$ and $`\upsilon_0,X_0\in A_{\inf}`$ such that:
- $`g\cdot\varphi^a(E)=\omega\varphi^a(E)`$;
- $`\varphi^a(E)\mid g\cdot s-s`$ for all $`s\in\mathcal S_k`$;
- $`\varphi^a(E)\mid\upsilon_0X_0-p^\kappa`$;
- $`\beta X_0=\omega^n-1`$.

Take $`m=1`$, $`t_1=g`$ and $`\upsilon=-\upsilon_0`$, and put $`c'=p^\kappa c\in K'`$. Write $`\omega_a=\sigma_a(\omega)`$, a unit of $`B_{\mathrm{dR}}`$. Applying $`\sigma_a`$ and Step 0(a) gives

```math
g\cdot E_a=\omega_aE_a,\qquad \sigma_a(\beta)\sigma_a(X_0)=\omega_a^n-1 .
```

(i) By Step 0(f), $`\sigma_a(\beta)\mu_a(u_\beta^{-1}(gx-x))=gV-V`$. Since $`g\cdot c=c`$, $`gV-V=g(V-c)-(V-c)`$.

(ii) By [the divisibility criterion](grh_phi_inv_to_bd_r_mem_hodge_fil_one_iff.md) for $`\mathrm{Fil}^1`$, $`\sigma_a(\upsilon_0X_0-p^\kappa)=\sigma_a(\upsilon_0)\sigma_a(X_0)-p^\kappa\in\mathrm{Fil}^1`$. Hence $`P:=(V-c)\bigl(\sigma_a(\upsilon_0)\sigma_a(X_0)-p^\kappa\bigr)\in\mathrm{Fil}^{n+1}`$.

(iii) Put $`y=E_a^{-n}(V-c)`$. By [integer powers](grh_frob_e_zpow_mem_hodge_fil.md) of $`E_a`$, $`E_a^{-n}\in\mathrm{Fil}^{-n}`$, so $`y\in\mathrm{Fil}^0=B_{\mathrm{dR}}^+`$. Also $`y\in\mathcal K_a`$, because $`V`$, $`c\in K'`$ and $`E_a\neq0`$ lie in the field $`\mathcal K_a`$ (Step 0(b), (c)). Apply [the value-field Galois bound](grh_smul_sub_mem_hodge_fil_of_value_field.md) with $`m=1`$, $`u_0`$ the identity of $`\Gamma'`$, and $`g`$; its hypothesis is $`\varphi^a(E)\mid g\cdot s-s`$. It gives $`g\cdot y-y\in\mathrm{Fil}^1`$. Since $`g\cdot E_a^n\in\mathrm{Fil}^n`$, we get $`g(E_a^n)(g y-y)\in\mathrm{Fil}^{n+1}`$. Using $`g(E_a^n)=\omega_a^nE_a^n`$ and $`E_a^nE_a^{-n}=1`$, this element equals

```math
g(E_a^n)(gy-y)=g(V-c)-\omega_a^n(V-c).
```

So $`\omega_a^n(V-c)-g(V-c)\in\mathrm{Fil}^{n+1}`$.

(iv) Now $`\mu_a(x^\sharp)=p^\kappa V-\sigma_a(\upsilon_0)\mu_a(u_\beta^{-1}(gx-x))`$. Put $`D=\mu_a(x^\sharp)-c'+P`$. Using (i) and $`\sigma_a(\beta)\sigma_a(X_0)=\omega_a^n-1`$,

```math
\sigma_a(\beta)D=p^\kappa\sigma_a(\beta)(V-c)-\sigma_a(\upsilon_0)(gV-V)+\sigma_a(\upsilon_0)(V-c)(\omega_a^n-1)-p^\kappa\sigma_a(\beta)(V-c)
```

```math
=\sigma_a(\upsilon_0)\bigl[\omega_a^n(V-c)-g(V-c)\bigr].
```

By (iii) and $`\sigma_a(\upsilon_0)\in\mathrm{Fil}^0`$, this lies in $`\mathrm{Fil}^{n+1}`$. Since $`\varphi^a(E)\nmid\beta`$ ([non-divisibility](grh_not_frob_e_dvd_z_tau.md)), [the cancellation criterion](grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd.md), applied with $`r=\beta`$ and exponent $`1`$, gives $`D\in\mathrm{Fil}^{n+1}`$. With (ii), $`\mu_a(x^\sharp)-c'=D-P\in\mathrm{Fil}^{n+1}`$.

*Case $`n=0`$.* Then $`\kappa=\delta_k+3a`$. Take $`m=N_a=p^\kappa`$, the $`t_l`$ of Claim 1, and $`\upsilon=\beta`$. By Step 0(f), $`\beta u_\beta^{-1}(t_lx-x)=t_lx-x`$. So

```math
\mu_a(x^\sharp)=p^\kappa V+\sum_{l}(t_lV-V)=\sum_{l< N_a}t_l\cdot V .
```

Also $`V=(V-c)+c\in\mathrm{Fil}^0`$ and $`V\in\mathcal K_a`$. For every $`g\in\Gamma'`$, the value-field Galois bound (with the family $`(t_l)`$, whose hypothesis is Claim 1) gives $`g\cdot\mu_a(x^\sharp)-\mu_a(x^\sharp)\in\mathrm{Fil}^1`$. Step 0(d) with $`m=1`$ then gives $`c'\in K'`$ with $`\mu_a(x^\sharp)-c'\in\mathrm{Fil}^1`$. $`\square`$

**Claim 3 ($`\pi_W`$ and the retraction).** If $`y\in\mathfrak M`$ and $`\pi_W(y)=0`$, then $`\pi_W(r(y))=0`$.

*Proof.* First, $`\pi_W(\mathfrak N)\subseteq\mathfrak N^{\mathrm{triv}}`$. Let $`\mu'\in\mathcal F_{L^{\mathrm{triv}}}`$. Since the action on $`C_S`$ is trivial, this means $`\mu'(1\otimes c)=j(g)\mu'(1\otimes c)`$ for all $`c`$ and $`g\in\Gamma'`$. Then $`\mu'\circ\pi_W`$ is $`A_{\inf}`$-linear, and for $`w\in T_L`$, $`g\in\Gamma'`$,

```math
\mu'(\pi_W(1\otimes\rho(g)w))=\mu'(1\otimes\pi_S(w))=j(g)\,\mu'(\pi_W(1\otimes w)),
```

so $`\mu'\circ\pi_W\in\mathcal F_L`$. For every nonnegative integer $`d`$, if $`\tau^dy\in A_{\inf}\otimes T_L`$, then $`\tau^d\pi_W(y)\in A_{\inf}\otimes C_S`$. Moreover, for every nonnegative integer $`n`$, $`\mu'(\varphi^{n+1}\pi_Wy)=(\mu'\circ\pi_W)(\varphi^{n+1}y)`$. So $`\pi_W`$ maps the [Kisin module](../definitions/grh_kisin_ainf.md) of $`L`$ into that of $`L^{\mathrm{triv}}`$. By $`A_{\inf}`$-linearity it maps $`\mathfrak M`$ into $`\mathfrak M^{\mathrm{triv}}`$. Finally, $`\mu'(\pi_Wv)=(\mu'\circ\pi_W)(v)\in\mathcal K_0`$ for $`v\in\mathfrak N`$.

Now let $`y\in\mathfrak M`$ with $`\pi_W(y)=0`$. By [the spanning lemma](grh_span_kisin_loc.md), $`y=\sum_ia_iv_i`$ (a finite sum) with $`a_i\in A_{\inf}`$ and $`v_i\in\mathfrak N`$. By [the retraction on sums](grh_coord_retract_sum.md), $`r(y)=\sum_i\lambda_0(a_i)v_i`$, so $`\pi_W(r(y))=\sum_i\lambda_0(a_i)\pi_W(v_i)`$. On the other hand $`\sum_ia_i\pi_W(v_i)=\pi_W(y)=0`$, where $`0\in\mathfrak M^{\mathrm{triv}}`$ and $`\pi_W(v_i)\in\mathfrak N^{\mathrm{triv}}`$. So the same lemma for $`L^{\mathrm{triv}}`$ gives $`r^{\mathrm{triv}}(0)=\sum_i\lambda_0(a_i)\pi_W(v_i)`$. Since $`r^{\mathrm{triv}}`$ is additive, $`r^{\mathrm{triv}}(0)=0`$. Hence $`\pi_W(r(y))=0`$. $`\square`$

**Claim 4 (the operator of one step).** Let $`(a,n)\in\mathbb N\times\mathbb Z`$, put $`\kappa=\kappa(a,n)`$, and take $`m,t_l,\upsilon`$ from Claim 2. For $`x\in\mathfrak N`$, the element $`y_l(x)=\upsilon\,u_\beta^{-1}(t_lx-x)`$ lies in $`\mathfrak M`$: by [divisibility of Galois differences](grh_smul_sub_mem_z_tau_kisin_loc_ainf.md) by $`\tau z`$, $`u_\beta^{-1}(t_lx-x)\in\mathfrak M`$, and $`\mathfrak M`$ is an $`A_{\inf}`$-module. Define

```math
B_{a,n}(x)=p^\kappa x+\sum_{l=1}^mr\bigl(y_l(x)\bigr)\in\mathfrak N .
```

It is additive, because $`x\mapsto t_lx-x`$, multiplication by $`\upsilon u_\beta^{-1}`$, and $`r`$ are additive. Moreover:

(i) *For every letter $`i`$, family $`o`$ and $`x\in D_i(o)`$: $`B_{a,n}(x)-p^\kappa x\in K_i(o)`$.* Let $`x\in D_i(o)`$, with $`\pi_W(x)=\mathrm{pr}_i(1\otimes c_0)`$, and fix $`l`$.
- By definition of $`D_i(o)`$, $`t_lx-x\in X^o_i`$. So $`u_\beta^{-1}(t_lx-x)\in X^o_i`$ by [the exponent bound after division](grh_smul_sub_mem_z_tau_unit_smul_of_deep.md) by $`\tau z`$, and then $`y_l(x)\in X^o_i`$, since $`X^o_i`$ is an $`A_{\inf}`$-module.
- Hence $`r(y_l(x))\in X^o_i`$, by [the retraction preserving exponents](grh_coord_retract_mem_with_exponents.md).
- Since $`\pi_W`$ is $`W(C^\flat)`$-linear and commutes with $`t_l`$, we have $`\pi_W(y_l(x))=\upsilon u_\beta^{-1}\bigl(t_l\mathrm{pr}_i(1\otimes c_0)-\mathrm{pr}_i(1\otimes c_0)\bigr)`$.
- By [Galois commuting with letter projections](grh_gal_smul_letter_proj.md), applied to $`L^{\mathrm{triv}}`$, $`t_l\mathrm{pr}_i(1\otimes c_0)=\mathrm{pr}_i(j(t_l)(1)\otimes c_0)=\mathrm{pr}_i(1\otimes c_0)`$. So $`\pi_W(y_l(x))=0`$.
- By Claim 3, $`\pi_W(r(y_l(x)))=0`$.

Thus $`r(y_l(x))\in K_i(o)`$, and summing over $`l`$ (Step 0(e)) gives $`B_{a,n}(x)-p^\kappa x\in K_i(o)`$.

(ii) *For $`x\in\mathfrak N`$ and $`\mu\in\mathcal F_L`$: if $`\mu_a(x)-c\in\mathrm{Fil}^n`$ for some $`c\in K'`$, then $`\mu_a(B_{a,n}(x))-c'\in\mathrm{Fil}^{n+1}`$ for some $`c'\in K'`$.* Put $`y=p^\kappa x+\sum_ly_l(x)=x^\sharp\in\mathfrak M`$. Since $`r`$ is additive and $`r(x)=x`$, we have $`r(y)=B_{a,n}(x)`$. Claim 2 gives $`c'\in K'`$ with $`\mu_a(y)-c'\in\mathrm{Fil}^{n+1}`$. Since $`c'\in K'\subseteq\mathcal K_a`$, [the retraction preserving congruences](grh_value_at_coord_retract_sub_mem_hodge_fil.md) gives $`\mu_a(r(y))-c'\in\mathrm{Fil}^{n+1}`$. $`\square`$

**Claim 5 (stability).** Let $`A\colon\mathfrak N\to\mathfrak N`$ be additive, let $`e\in\mathbb N`$, and suppose $`A(x)-p^ex\in K_i(o)`$ for all $`i`$, $`o`$ and $`x\in D_i(o)`$. Then $`A(D_i(o))\subseteq D_i(o)`$.

*Proof.* Write $`A(x)=(A(x)-p^ex)+p^ex`$. The first term lies in $`K_i(o)\subseteq D_i(o)`$ and the second in $`D_i(o)`$, by Step 0(e). $`\square`$

**Step 6 (induction on $`|\mathcal I|`$).** We prove the statement for every finite $`\mathcal I`$, by induction on its cardinality.

*Base case $`\mathcal I=\varnothing`$.* Then $`C(\mathcal I)=0`$; take $`A=\mathrm{id}`$. For property 1, $`A(x)-x=0\in K_i(o)`$. For property 2, the hypothesis says that no $`y`$ satisfies $`o(m,u)\le y< o'(m,u)`$. Hence $`o'(m,u)\le o(m,u)`$ for all $`m`$ and all $`u\in U_{i^{p^{-m}}}`$, since otherwise $`y=o(m,u)`$ would be such. If $`x\in D_i(o)`$, then $`gx-x\in X^o_i\subseteq X^{o'}_i`$ by [monotonicity in the exponents](grh_mem_with_exponents_of_le.md). The condition on $`\pi_W(x)`$ is unchanged, so $`x\in D_i(o')`$.

*Inductive step.* Let $`\mathcal I\neq\varnothing`$. Choose $`(a,n)\in\mathcal I`$ whose second coordinate $`n`$ is maximal among the elements of $`\mathcal I`$, and put $`\mathcal I_0=\mathcal I\setminus\{(a,n)\}`$. By induction there is an additive $`A_0\colon\mathfrak N\to\mathfrak N`$ satisfying properties 1 and 2 for $`\mathcal I_0`$. Let $`B=B_{a,n}`$ and $`\kappa=\kappa(a,n)`$ (Claim 4), so $`C(\mathcal I)=C(\mathcal I_0)+\kappa`$. Put $`A=B\circ A_0`$, an additive map $`\mathfrak N\to\mathfrak N`$.

*Property 1.* Let $`x\in D_i(o)`$. By Claim 5, $`A_0x\in D_i(o)`$. By Claim 4(i), $`B(A_0x)-p^\kappa A_0x\in K_i(o)`$. So

```math
A x-p^{C(\mathcal I)}x=\bigl(B(A_0x)-p^\kappa A_0x\bigr)+p^\kappa\bigl(A_0x-p^{C(\mathcal I_0)}x\bigr)\in K_i(o).
```

*Property 2.* Let $`x\in D_i(o)`$, and let $`o'`$ satisfy the hypothesis $`(H)`$: $`(m,y)\in\mathcal I`$ whenever $`u\in U_{i^{p^{-m}}}`$ and $`o(m,u)\le y< o'(m,u)`$. Define

```math
o''(b,u)=\begin{cases}n&\text{if }b=a\text{ and }o'(a,u)=n+1,\\ o'(b,u)&\text{otherwise.}\end{cases}
```

(α) *The pair $`(o,o'')`$ satisfies $`(H)`$ for $`\mathcal I_0`$.* Let $`u\in U_{i^{p^{-b}}}`$ and $`o(b,u)\le y< o''(b,u)`$.
- If $`b=a`$ and $`o'(a,u)=n+1`$, then $`y< n< o'(a,u)`$. So $`(a,y)\in\mathcal I`$ by $`(H)`$, and $`(a,y)\ne(a,n)`$, hence $`(a,y)\in\mathcal I_0`$.
- Otherwise $`y< o'(b,u)`$, so $`(b,y)\in\mathcal I`$. Suppose $`(b,y)=(a,n)`$. Then $`o(a,u)\le n< o'(a,u)`$ and $`o'(a,u)\ne n+1`$, so $`o(a,u)\le n+1< o'(a,u)`$. By $`(H)`$, $`(a,n+1)\in\mathcal I`$, which contradicts the maximality of $`n`$. Hence $`(b,y)\in\mathcal I_0`$.

(β) By (α) and property 2 for $`A_0`$, $`x_0:=A_0x\in D_i(o'')`$. By Claim 4(i) and Claim 5, $`Ax=B(x_0)\in D_i(o'')`$. So $`\pi_W(Ax)=\mathrm{pr}_i(1\otimes c'')`$ for some $`c''\in C_S`$, and $`g\cdot Ax-Ax\in X^{o''}_i`$ for every $`g\in\Gamma'`$.

(γ) Fix $`g\in\Gamma'`$. We apply [the change of exponents](grh_mem_with_exponents_of_mem_hodge_fil.md) to $`g\cdot Ax-Ax\in X^{o''}_i`$, with $`c=o''`$ and $`c'=o'`$. We have $`o''(b,u)< o'(b,u)`$ only when $`b=a`$ and $`o'(a,u)=n+1`$, where $`o''(a,u)=n`$. So it suffices to fix such a $`u\in U_{i^{p^{-a}}}`$ and $`\mu\in\mathcal F_L(i^{p^{-a}},u)\subseteq\mathcal F_L`$, and to show $`\mu_a(g\cdot Ax-Ax)\in\mathrm{Fil}^{n+1}`$.

Put $`V=\mu_a(x_0)`$. For every $`h\in\Gamma'`$, $`hx_0-x_0\in X^{o''}_i`$, so $`\mu_a(hx_0-x_0)\in\mathrm{Fil}^{o''(a,u)}=\mathrm{Fil}^n`$. By Step 0(f) this equals $`h\cdot V-V`$. Step 0(d) gives $`c\in K'`$ with $`V-c\in\mathrm{Fil}^n`$. Claim 4(ii) gives $`c'\in K'`$ with $`W:=\mu_a(Ax)=\mu_a(Bx_0)`$ satisfying $`W-c'\in\mathrm{Fil}^{n+1}`$. By Step 0(f) and Step 0(a), using $`g\cdot c'=c'`$,

```math
\mu_a(g\cdot Ax-Ax)=g\cdot W-W=g\cdot(W-c')-(W-c')\in\mathrm{Fil}^{n+1}.
```

Hence $`g\cdot Ax-Ax\in X^{o'}_i`$ for every $`g\in\Gamma'`$. Together with (β), this gives $`Ax\in D_i(o')`$.

This completes the induction, and with it the proof. $`\blacksquare`$

## Formalization

Here `S.Reaches e A` says that $`A x-p^e x`$ lies in `locKisinPart (S.kerWithExponents i o)` (the set $`K_i(o)`$) for every `x ∈ S.deepElements i o` (the set $`D_i(o)`$), and `Lift.KummerChart.cost a n := padicValInt p n + (differentExp + 3 * a)`.

```lean
lemma exists_reaches_deep : ∃ A, S.Reaches (∑ q ∈ I, cost q.1 q.2) A ∧ ∀ ⦃i c x⦄, x ∈ S.deepElements
  i c → ∀ c', (∀ a, ∀ u ∈ S.U (i.stepBack a), ∀ n, c a u ≤ n → n < c' a u → ⟨a, n⟩ ∈ I) → A x ∈
  S.deepElements i c'
```
