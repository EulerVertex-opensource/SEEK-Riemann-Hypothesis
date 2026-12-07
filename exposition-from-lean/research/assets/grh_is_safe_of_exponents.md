---
type: lemma
title: "Safe pairs from exponent inequalities against a point of the third side"
status: draft
source:
  kind: note
depends_on: [grh_exists_incl_ker_eq_of_proj_triv_eq_zero, grh_phi_pow_smul_mem_points_over, grh_tau_pow_smul_mem_ainf_lattice_of_chi, grh_mem_letter_part_iff_letter_proj, grh_letter_proj_mem_letter_part, grh_mem_hodge_fil_of_hodge_basis, grh_value_at_mem_of_hodge_fil_le, grh_kisin_ainf_le_frac_span, grh_kisin_loc_ainf_le_frac_span, grh_smul_mem_frac_span, grh_in_class_tensor, lib_tate_cp_galois_invariants]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_pairing_side, grh_lift_pairing, grh_mod_pairing, grh_ext_lattice, grh_ambient, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_step_back, grh_frob_exponent, grh_z_tau_unit, grh_jump_lattice, grh_kummer_chart_coeffs, grh_lift_chart, grh_frob_group, grh_triv_lattice, grh_letter_teich, grh_letter_op, grh_letter_proj, grh_letter_part, grh_hodge_fil, grh_functional, grh_jump_lattice_forms, grh_forms_of_type, grh_jump_lattice_value_at, grh_ainf_lattice, grh_frac_span, grh_kisin_ainf, grh_kisin_loc_ainf, grh_std_exponent, grh_crys_cocycles, lib_ainf_cyclotomic_elements, grh_in_class, grh_is_admissible_2, grh_jump, grh_hodge_tate_maps, grh_t_period, lib_amax_bmax, lib_fontaine_theta]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.SidePairing.isSafe_of_exponents"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "239-259"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with distinguished subgroup $`\Gamma'`$ and [letters](../definitions/grh_kummer_chart_letter.md) $`i\in\mathbb F_{p^f}^\times`$; write $`i^{p^{-m}}`$ for the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`m`$ times. Let $`S`$ and $`S'`$ be [pairing sides](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with kernel lattices $`Y,Y'`$, jump sets $`U_i,U'_i\subseteq\mathbb Z`$ and class sets $`C_S,C_{S'}`$, and let $`P`$ be a [pairing](../definitions/grh_lift_pairing.md) of $`Y`$ and $`Y'`$ with modulus exponent $`m`$ and cocycle $`c_P`$.

*Notation.* For a pairing side $`T`$ with kernel lattice $`Y_T`$ and class set $`C_T`$: $`L^{\mathrm{ext}}_T`$ is its [extension jump lattice](../definitions/grh_ext_lattice.md) (carrier $`Y_T\oplus C_T`$), $`X_T=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_T`$ its [ambient module](../definitions/grh_ambient.md) with the [semilinear action](../definitions/grh_semilinear_act.md) of [the Frobenius group](../definitions/grh_frob_group.md), $`\pi_W`$ the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_T`$, and $`\mathrm{pr}^{(1)}\colon X_T\to W(C^\flat)\otimes_{\mathbb Z_p}Y_T`$ the $`W(C^\flat)`$-linear map induced by the first projection $`Y_T\oplus C_T\to Y_T`$. For a letter $`i`$ and a family $`o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, $`X^o_i(L^{\mathrm{ext}}_T)`$ is the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`o`$ at $`i`$, and $`K^o_i(T)=X^o_i(L^{\mathrm{ext}}_T)\cap\ker\pi_W`$. A *point of $`T`$ over $`p^ec`$ at $`i`$ with exponents $`o_1`$ and depth $`o`$&#8203;* ($`e\in\mathbb N`$, $`c\in C_T`$) is an $`x\in X_T`$ with $`x\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_T)`$ ([localized Kisin module](../definitions/grh_kisin_loc.md)), $`\pi_W(x)=p^e\mathrm{pr}_i(1\otimes c)`$ ([constant](../definitions/grh_constant_at.md) at $`i`$), $`x\in X^{o_1}_i(L^{\mathrm{ext}}_T)`$, and $`g\cdot x-x\in X^{o}_i(L^{\mathrm{ext}}_T)`$ for every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$.

The *third side* of $`P`$ is the pairing side whose lattice is the Tate dual $`(Y\otimes_OY')^\vee(1)`$ of the tensor product of the kernel lattices of $`S`$ and $`S'`$, with class set $`O`$ (trivial action), class map $`o\mapsto o\,c_P`$, and jump sets $`\{0\}\cup\{-(u+u')-1:u\in U_i,\ u'\in U'_i\}`$.

*Safe pairs.* Let $`\langle\cdot,\cdot\rangle_W`$ be the $`W(C^\flat)`$-bilinear extension $`(W(C^\flat)\otimes Y)\times(W(C^\flat)\otimes Y')\to W(C^\flat)\otimes_{\mathbb Z_p}(\mathbb Z_p/p^m)(1)`$ of the [reduction](../definitions/grh_mod_pairing.md) of $`P`$ modulo $`p^m`$, and let $`N_m`$ be the image of the ideal $`W(\mathfrak m^\flat)=\ker(A_{\inf}\to W(k^\flat))`$ under $`a\mapsto a\cdot(1\otimes1)`$, where $`k^\flat=\mathcal O^\flat/\mathfrak m^\flat`$ is the residue field of $`\mathcal O^\flat`$. For $`\kappa\in\mathbb N`$, $`x\in X_S`$, $`y\in X_{S'}`$, the pair $`(x,y)`$ is *$`\kappa`$-safe for $`P`$&#8203;* if $`p^\kappa\langle\mathrm{pr}^{(1)}x,\mathrm{pr}^{(1)}y\rangle_W\in N_m`$.

Let $`i`$ be a letter, let $`l,\kappa\in\mathbb N`$, and let $`o,o',o_2,o_3\colon\mathbb N\times\mathbb Z\to\mathbb Z`$. Assume:

- the third side of $`P`$ has a point $`n`$ over $`p^\kappa\cdot1`$ at $`i^{p^{-l}}`$ with exponents $`o_2`$ and depth $`o_3`$, and for every $`a\in\mathbb N`$ the map $`w\mapsto o_2(a,w)`$ is antitone on $`\mathbb Z`$;
- $`w\in K^{o}_i(S)`$ and $`y\in K^{o'}_i(S')`$;
- for every $`a\in\mathbb N`$, $`u\in U_{i^{p^{-a}}}`$ and $`u'\in U'_{i^{p^{-a}}}`$,

  $`\displaystyle 0< o_2^{(l,0)}(a,-u-u'-1)+o(a,u)+o'(a,u'),`$

  where $`o_2^{(l,0)}`$ is the [shifted family](../definitions/grh_frob_exponent.md) ($`0`$ for $`a< l`$, $`o_2(a-l,\cdot)`$ for $`a\ge l`$).

Then, with $`\tau z\in W(C^\flat)^\times`$ the [unit attached](../definitions/grh_z_tau_unit.md) to $`z\tau`$, both pairs $`\bigl((\tau z)\,w,\ y\bigr)`$ and $`\bigl(w,\ (\tau z)\,y\bigr)`$ are $`\kappa`$-safe for $`P`$.

## Proof

Throughout, $`W=W(C^\flat)`$, $`A_{\inf}=W(\mathcal O^\flat)`$ acts on every ambient module through $`A_{\inf}\to W`$, $`\mathrm{Fil}^r=t^rB_{\mathrm{dR}}^+`$ is the [de Rham filtration](../definitions/grh_hodge_fil.md), and for a letter $`h`$ and $`a\in\mathbb N`$ we write $`h_a=h^{p^{-a}}`$. For a [jump lattice](../definitions/grh_jump_lattice.md) $`L`$ with carrier $`T_L`$, $`\mathcal F_L`$ is the set of [de Rham forms](../definitions/grh_jump_lattice_forms.md), $`\mathcal F_L(h,u)`$ the [forms of type](../definitions/grh_forms_of_type.md) $`(h,u)`$, $`\mathrm{pr}_h`$ the [letter projection](../definitions/grh_letter_proj.md) built from $`D_h=[h]^{-1}\zeta`$ ([letter operator](../definitions/grh_letter_op.md)), $`X_h`$ the [letter part](../definitions/grh_letter_part.md), $`A_{\inf}\otimes T_L`$ the $`A_{\inf}`$-span of $`1\otimes T_L`$ [↗](../definitions/grh_ainf_lattice.md), $`(A_{\inf}\otimes T_L)^{\mathrm{sat}}`$ its [saturation](../definitions/grh_frac_span.md), $`\mathfrak M_{\inf}(L)`$ the [Kisin module](../definitions/grh_kisin_ainf.md) and $`\mathfrak M^{\mathrm{loc}}_{\inf}(L)`$ its [saturation](../definitions/grh_kisin_loc_ainf.md) by the $`\varphi^b(E)`$. The [Frobenius group](../definitions/grh_frob_group.md) $`\varphi^{\mathbb Z}\times\Gamma`$ acts on $`W\otimes T_L`$ by the [semilinear action](../definitions/grh_semilinear_act.md) $`m\cdot(w\otimes t)=\sigma_m(w)\otimes\rho_L(g)t`$ for $`m=(\varphi^n,g)`$, where $`\sigma_m(w)=\varphi^n(j(g)w)`$ is a ring automorphism of $`W`$; in particular $`\mu(\varphi^{-a}x)=(\mu\circ\varphi^{-a})(x)`$ is the [inverse Frobenius twist](../definitions/grh_jump_lattice_value_at.md) with $`\varphi^{-a}=(\varphi^{-a},1)`$.

**Bilinear extensions.** Let $`A,L,C`$ be jump lattices over $`O`$ and $`b\colon T_A\times T_L\to T_C`$ an $`O`$-bilinear map. Since $`b`$ is in particular $`\mathbb Z_p`$-bilinear, it has a unique $`W`$-bilinear extension

```math
b_W\colon (W\otimes T_A)\times(W\otimes T_L)\to W\otimes T_C,\qquad b_W(w\otimes t,\,w'\otimes v)=ww'\otimes b(t,v).
```

Call $`b`$ *equivariant* if $`b(\rho_A(g)t,\rho_L(g)v)=\rho_C(g)b(t,v)`$ for all $`g\in\Gamma`$, $`t\in T_A`$, $`v\in T_L`$.

**Claim 1 (formal properties of $`b_W`$).**
(a) $`b_W(1\otimes t,1\otimes v)=1\otimes b(t,v)`$, and $`b_W(A_{\inf}\otimes T_A,\,A_{\inf}\otimes T_L)\subseteq A_{\inf}\otimes T_C`$.
(b) For every letter $`h`$ and all $`y',x'`$: $`b_W(\mathrm{pr}_hy',x')=\mathrm{pr}_h\,b_W(y',x')`$.
(c) If $`b`$ is equivariant, then $`m\cdot b_W(y',x')=b_W(m\cdot y',m\cdot x')`$ for every $`m`$ in [the Frobenius group](../definitions/grh_frob_group.md).

*Proof.* (a) The formula is the definition. Since $`b_W`$ is $`A_{\inf}`$-bilinear, the image of a pair of $`A_{\inf}`$-combinations of the generators $`1\otimes t`$, $`1\otimes v`$ is an $`A_{\inf}`$-combination of the $`1\otimes b(t,v)`$. (b) Both sides are biadditive, so it suffices to take pure tensors. Then $`b_W(D_h(w\otimes t),w'\otimes v)=[h]^{-1}ww'\otimes b(\zeta t,v)=[h]^{-1}ww'\otimes\zeta\,b(t,v)=D_h\,b_W(w\otimes t,w'\otimes v)`$ by $`O`$-bilinearity of $`b`$. Hence $`b_W(D_h^ny',x')=D_h^nb_W(y',x')`$ for all $`n`$, and averaging with the factor $`q^{-1}\in\mathbb Z_p`$ (which $`b_W`$ commutes with, being $`\mathbb Z_p`$-bilinear) gives (b). (c) Again it suffices to take pure tensors: for $`m=(\varphi^n,g)`$,

```math
b_W\bigl(m(w\otimes t),m(w'\otimes v)\bigr)=\sigma_m(w)\sigma_m(w')\otimes b(\rho_A(g)t,\rho_L(g)v)=\sigma_m(ww')\otimes\rho_C(g)b(t,v)=m\cdot b_W(w\otimes t,w'\otimes v),
```

using that $`\sigma_m`$ is multiplicative and $`b`$ is equivariant; both sides are biadditive in $`(y',x')`$. $`\square`$

**Claim 2 (testing a form on $`b_W`$).** Let $`b`$ be equivariant, $`y\in W\otimes T_A`$, $`x\in(A_{\inf}\otimes T_L)^{\mathrm{sat}}`$, $`m`$ in [the Frobenius group](../definitions/grh_frob_group.md), $`h`$ a letter, $`u,n\in\mathbb Z`$, and $`\mu\in\mathcal F_C`$. Assume that for every $`\kappa\in\mathbb Z`$, every $`\nu\in\mathcal F_L(h,\kappa)`$ and every $`\sigma\in\mathcal F_A`$ such that ($`\mu\in\mathcal F_C(h,u)\Rightarrow\sigma\in\mathcal F_A(h,u-\kappa)`$), one has $`\sigma(m y)\,\nu(m x)\in\mathrm{Fil}^n`$. Then $`\mu(m\cdot b_W(y,x))\in\mathrm{Fil}^n`$.

*Proof.* By Claim 1(c), $`\mu(m\cdot b_W(y,x))=\mu(b_W(my,mx))`$. For $`y'\in W\otimes T_A`$ let $`\lambda_{y'}\colon W\otimes T_L\to B_{\mathrm{dR}}`$, $`\lambda_{y'}(x')=\mu(b_W(y',x'))`$; it is $`A_{\inf}`$-linear, i.e. a [functional](../definitions/grh_functional.md), and $`y'\mapsto\lambda_{y'}`$ is $`A_{\inf}`$-linear for the action of $`B_{\mathrm{dR}}`$ on functionals by multiplication on values (because $`\mu`$ is $`A_{\inf}`$-linear). By [stability of the saturation under the Frobenius group action](grh_smul_mem_frac_span.md), $`mx\in(A_{\inf}\otimes T_L)^{\mathrm{sat}}`$. We apply [the Hodge-basis criterion](grh_mem_hodge_fil_of_hodge_basis.md) to the functional $`\lambda_{my}`$, the point $`mx`$, the letter $`h`$ and the integer $`n`$. So let $`\kappa\in\mathbb Z`$, let $`\nu\in\mathcal F_L(h,\kappa)`$ (these are exactly the $`\nu`$ of that criterion), and let $`D`$ be a $`B_{\mathrm{dR}}`$-linear map on functionals satisfying its conditions 1 and 2; we must show $`D(\lambda_{my})\,\nu(mx)\in\mathrm{Fil}^n`$. Put $`\sigma(y')=D(\lambda_{y'})`$; as a composite of $`A_{\inf}`$-linear maps, $`\sigma`$ is a functional on $`W\otimes T_A`$, and $`\sigma(my)=D(\lambda_{my})`$.

- $`\sigma\in\mathcal F_A`$: let $`g\in\Gamma'`$, $`t\in T_A`$, and put $`\lambda=\lambda_{1\otimes t}`$, $`\lambda'=\lambda_{1\otimes\rho_A(g)t}`$. For $`v\in T_L`$, by Claim 1(a), equivariance of $`b`$ and $`\mu\in\mathcal F_C`$,
  $`\lambda'(1\otimes\rho_L(g)v)=\mu(1\otimes\rho_C(g)b(t,v))=j(g)\,\mu(1\otimes b(t,v))=j(g)\,\lambda(1\otimes v)`$.
  Condition 2 on $`D`$ gives $`\sigma(1\otimes\rho_A(g)t)=D(\lambda')=j(g)D(\lambda)=j(g)\sigma(1\otimes t)`$.
- If $`\mu\in\mathcal F_C(h,u)`$, then $`\sigma\in\mathcal F_A(h,u-\kappa)`$: for $`t\in T_A`$ and $`v\in T_L`$, Claim 1(b) and (a) give $`\lambda_{\mathrm{pr}_h(1\otimes t)}(1\otimes v)=\mu(\mathrm{pr}_h(1\otimes b(t,v)))\in\mathrm{Fil}^{-u}`$. Condition 1 on $`D`$ (with $`r=-u`$) gives $`\sigma(\mathrm{pr}_h(1\otimes t))\in\mathrm{Fil}^{-u+\kappa}=\mathrm{Fil}^{-(u-\kappa)}`$.

So the hypothesis applies to $`\kappa,\nu,\sigma`$ and yields $`D(\lambda_{my})\nu(mx)=\sigma(my)\nu(mx)\in\mathrm{Fil}^n`$. The criterion gives $`\lambda_{my}(mx)=\mu(b_W(my,mx))\in\mathrm{Fil}^n`$. $`\square`$

**Claim 3 (exponents add).** Let $`b`$ be equivariant, $`i`$ a letter, and $`c',c,c''\colon\mathbb N\times\mathbb Z\to\mathbb Z`$. Let $`y\in X^{c'}_i(A)`$ and $`x\in X^{c}_i(L)`$ ([letter submodules with exponents](../definitions/grh_with_exponents.md)). Assume that for all $`a\in\mathbb N`$, $`u\in U^A_{i_a}`$, $`u'\in U^L_{i_a}`$ and $`v\in U^C_{i_a}`$ with $`u+u'\le v`$ one has $`c''(a,v)\le c(a,u')+c'(a,u)`$. Then $`b_W(y,x)\in X^{c''}_i(C)`$.

*Proof.* (i) *Kisin condition.* First let $`y\in\mathfrak M_{\inf}(A)`$ and $`x\in\mathfrak M_{\inf}(L)`$. There are $`s,s'`$ with $`\tau^sy\in A_{\inf}\otimes T_A`$, $`\tau^{s'}x\in A_{\inf}\otimes T_L`$, so $`\tau^{s+s'}b_W(y,x)=b_W(\tau^sy,\tau^{s'}x)\in A_{\inf}\otimes T_C`$ by Claim 1(a). Let $`N\in\mathbb N`$ and $`\mu\in\mathcal F_C`$. We apply Claim 2 with $`m=\varphi^{N+1}`$, the letter $`i`$, $`u=0`$, $`n=0`$; here $`x\in(A_{\inf}\otimes T_L)^{\mathrm{sat}}`$ by [the inclusion of the Kisin module in the saturation](grh_kisin_ainf_le_frac_span.md). For any $`\kappa`$, $`\nu\in\mathcal F_L(i,\kappa)\subseteq\mathcal F_L`$ and $`\sigma\in\mathcal F_A`$, the definition of the Kisin modules gives $`\sigma(\varphi^{N+1}y)\in B_{\mathrm{dR}}^+`$ and $`\nu(\varphi^{N+1}x)\in B_{\mathrm{dR}}^+`$, so their product lies in $`\mathrm{Fil}^0`$. Hence $`\mu(\varphi^{N+1}b_W(y,x))\in B_{\mathrm{dR}}^+`$, and $`b_W(y,x)\in\mathfrak M_{\inf}(C)`$. In general, $`y,x\in\mathfrak M^{\mathrm{loc}}_{\inf}`$, so there are finite products $`r,r'`$ of elements $`\varphi^b(E)`$ with $`ry\in\mathfrak M_{\inf}(A)`$ and $`r'x\in\mathfrak M_{\inf}(L)`$; then $`rr'\,b_W(y,x)=b_W(ry,r'x)\in\mathfrak M_{\inf}(C)`$, and $`rr'`$ is again such a product. So $`b_W(y,x)\in\mathfrak M^{\mathrm{loc}}_{\inf}(C)`$.

(ii) *Letter part.* Since $`y\in X_i`$, [the characterization of the letter part](grh_mem_letter_part_iff_letter_proj.md) gives $`y=\mathrm{pr}_iy`$, so $`b_W(y,x)=\mathrm{pr}_i b_W(y,x)`$ by Claim 1(b), and this lies in $`X_i`$ by [the letter projection lands in the letter part](grh_letter_proj_mem_letter_part.md).

(iii) *Exponents.* Let $`a\in\mathbb N`$, $`v\in U^C_{i_a}`$ and $`\mu\in\mathcal F_C(i_a,v)`$; we show $`\mu(\varphi^{-a}b_W(y,x))\in\mathrm{Fil}^{c''(a,v)}`$. Apply Claim 2 with $`m=\varphi^{-a}`$, the letter $`h=i_a`$, $`u=v`$, $`n=c''(a,v)`$; here $`x\in(A_{\inf}\otimes T_L)^{\mathrm{sat}}`$ by [the inclusion of the localized Kisin module in the saturation](grh_kisin_loc_ainf_le_frac_span.md). Let $`\kappa\in\mathbb Z`$, $`\nu\in\mathcal F_L(i_a,\kappa)`$, and $`\sigma\in\mathcal F_A`$; since $`\mu\in\mathcal F_C(i_a,v)`$, the hypothesis of Claim 2 lets us assume $`\sigma\in\mathcal F_A(i_a,v-\kappa)`$. Put $`\beta=\nu(\varphi^{-a}x)`$ and $`W_1=\{\gamma\in B_{\mathrm{dR}}:\gamma\beta\in\mathrm{Fil}^{c''(a,v)}\}`$, a $`B_{\mathrm{dR}}^+`$-submodule. We apply [the filtration bound for values](grh_value_at_mem_of_hodge_fil_le.md) to $`y\in X^{c'}_i(A)`$, the form $`\sigma`$ of type $`v-\kappa`$ at $`i_a`$, and $`W_1`$. Its hypothesis asks, for each $`w\in U^A_{i_a}`$ with $`w\le v-\kappa`$, that $`\mathrm{Fil}^{c'(a,w)}\subseteq W_1`$. So let $`\gamma\in\mathrm{Fil}^{c'(a,w)}`$ and put $`W_2=\{\delta:\gamma\delta\in\mathrm{Fil}^{c''(a,v)}\}`$, again a $`B_{\mathrm{dR}}^+`$-submodule. Apply the same filtration bound to $`x\in X^c_i(L)`$, the form $`\nu`$ of type $`\kappa`$ at $`i_a`$, and $`W_2`$: for each $`v'\in U^L_{i_a}`$ with $`v'\le\kappa`$ and $`\delta\in\mathrm{Fil}^{c(a,v')}`$ we have $`\gamma\delta\in\mathrm{Fil}^{c'(a,w)+c(a,v')}\subseteq\mathrm{Fil}^{c''(a,v)}`$, because $`w+v'\le(v-\kappa)+\kappa=v`$ and so $`c''(a,v)\le c(a,v')+c'(a,w)`$ by hypothesis (the filtration is decreasing). Hence $`\beta\in W_2`$, i.e. $`\gamma\beta\in\mathrm{Fil}^{c''(a,v)}`$, i.e. $`\gamma\in W_1`$. Therefore $`\sigma(\varphi^{-a}y)\in W_1`$, which says $`\sigma(\varphi^{-a}y)\nu(\varphi^{-a}x)\in\mathrm{Fil}^{c''(a,v)}`$. Claim 2 gives $`\mu(\varphi^{-a}b_W(y,x))\in\mathrm{Fil}^{c''(a,v)}`$.

Together, (i)–(iii) are the defining conditions of $`X^{c''}_i(C)`$. $`\square`$

**The three lattices used.** Let $`Y\otimes Y'`$ denote $`Y\otimes_OY'`$ with the diagonal action $`\rho_Y\otimes\rho_{Y'}`$, letter jump sets $`U_h+U'_h=\{u+u':u\in U_h,\ u'\in U'_h\}`$ and embedding jump sets $`E_\gamma+E'_\gamma`$, where $`E_\gamma,E'_\gamma`$ are the embedding jump sets of the [jump lattices](../definitions/grh_jump_lattice.md) $`Y,Y'`$. Let $`O(1)`$ denote the module $`O`$ with $`g\in\Gamma`$ acting by multiplication by $`\chi(g)=\chi_{\mathrm{cyc}}(j(g))\in\mathbb Z_p^\times`$, letter jump set $`\{-1\}`$ at every letter and embedding jump set $`\{-1\}`$ at every $`\gamma\colon O\to\mathbb C_p`$. Write $`F`$ for the principal filter of $`\Gamma'`$ in $`\Gamma`$ and $`\mathcal N=j^*\mathcal N_{G_p}(1)`$.

**Claim 0 ($`Y\otimes Y'`$ and $`O(1)`$ are jump lattices over $`O`$).** Both data satisfy the two conditions of the definition of a [jump lattice](../definitions/grh_jump_lattice.md): the lattice [lies in the class](../definitions/grh_in_class.md) $`(F,\bot,J)`$ for its embedding jump sets $`J`$, and $`J(\gamma)\subseteq U(i)`$ whenever $`\gamma(\zeta)=\theta([i])`$.

*Proof.* Both underlying modules are Galois lattices over $`O`$. $`Y\otimes_OY'`$ is finite free over $`O`$ (on the products of bases), and $`\rho_Y(g)\otimes\rho_{Y'}(g)`$ is $`O`$-linear. $`O`$ is free of rank one over itself, and multiplication by $`\chi(g)\in\mathbb Z_p^\times\subseteq O^\times`$ is $`O`$-linear and multiplicative in $`g`$. The jump sets are finite, since sums of two finite sets are finite.

(a) *$`Y\otimes Y'`$.* Since $`Y`$ and $`Y'`$ are jump lattices, $`Y`$ lies in the class $`(F,\bot,E)`$ and $`Y'`$ in the class $`(F,\bot,E')`$. $`O`$ is a discrete valuation ring, hence an integral domain, finite over $`\mathbb Z_p`$, and $`j`$ has open image. So [admissibility and Hodge–Tate jumps of a tensor product](grh_in_class_tensor.md), with $`K=K'=\bot`$, $`U=E`$, $`U'=E'`$ and $`L=Y'`$, shows that $`Y\otimes_OY'`$ with the diagonal action lies in the class $`(F,\bot,\gamma\mapsto E_\gamma+E'_\gamma)`$. For the second condition, let $`\gamma(\zeta)=\theta([i])`$. The second condition for $`Y`$ and for $`Y'`$ gives $`E_\gamma\subseteq U_i`$ and $`E'_\gamma\subseteq U'_i`$, hence $`E_\gamma+E'_\gamma\subseteq U_i+U'_i`$.

(b) *$`O(1)`$, admissibility.* Let $`B=B^+[1/\mu]`$ be the period ring of the class condition ([Colmez's](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$), and let $`t\in B`$ be the image of [Fontaine's period](../definitions/grh_t_period.md) $`t_A\in A_{\max}`$. By the defining properties of $`t_A`$, $`t_A=\mu_A\,p\,u`$ with $`u\in A_{\max}^\times`$ and $`g\cdot t_A=\chi_{\mathrm{cyc}}(g)t_A`$ for all $`g\in G_p`$. In $`B`$ the element $`p`$ is a unit (because $`B^+=A_{\max}[1/p]`$), $`\mu`$ is a unit (because $`\mu`$ is inverted), and $`u`$ is a unit, so $`t`$ is a unit of $`B`$. The canonical maps $`A_{\max}\to B^+\to B`$ are $`G_p`$-equivariant ring maps, and each $`g\in G_p`$ acts on $`B`$ by a ring automorphism fixing $`\mathbb Z_p`$. Hence $`g(t)=\chi_{\mathrm{cyc}}(g)t`$ and $`g(t^{-1})=\chi_{\mathrm{cyc}}(g)^{-1}t^{-1}`$ in $`B`$. Let $`e_1,\dots,e_d`$ be a $`\mathbb Z_p`$-basis of $`O`$. Then $`B\otimes_{\mathbb Z_p}O`$ is free over $`B`$ on $`1\otimes e_1,\dots,1\otimes e_d`$. For every $`g\in\Gamma`$,
```math
(j(g)\otimes\rho(g))(t^{-1}\otimes e_k)=\chi(g)^{-1}t^{-1}\otimes\chi(g)e_k=t^{-1}\otimes e_k,
```
because $`\chi(g)\in\mathbb Z_p`$ moves across $`\otimes_{\mathbb Z_p}`$. So each $`t^{-1}\otimes e_k`$ is fixed by every $`g\in\Gamma`$, hence for $`(\mathcal N\vee F)`$-almost every $`g`$, since the whole of $`\Gamma`$ belongs to every filter. As $`t`$ is a unit, $`1\otimes e_k=t\cdot(t^{-1}\otimes e_k)`$ lies in the $`B`$-span of these fixed vectors, and so this span is all of $`B\otimes_{\mathbb Z_p}O`$. Thus $`O(1)`$ is [admissible](../definitions/grh_is_admissible_2.md) along $`\mathcal N\vee F`$.

(c) *$`O(1)`$, Hodge–Tate jumps.* Let $`\gamma\colon O\to\mathbb C_p`$ be a $`\mathbb Z_p`$-algebra homomorphism and $`u\ne-1`$. We show that the space $`\mathrm{HT}_u(\rho,\gamma)`$ of [Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md) is zero, so its [jump multiplicity](../definitions/grh_jump.md) is $`0`$. Let $`f\in\mathrm{HT}_u(\rho,\gamma)`$ and $`x\in O`$. There is a neighbourhood $`V`$ of $`1`$ in $`G_p`$ with $`f(\chi(g)x)=\chi(g)^{-u}j(g)(f(x))`$ for all $`g\in\Gamma`$ with $`j(g)\in V`$. Since $`f`$ is $`\gamma`$-semilinear and $`\gamma(\chi(g)\cdot1_O)=\chi(g)`$ ($`\gamma`$ is a $`\mathbb Z_p`$-algebra map), the left side equals $`\chi(g)f(x)`$. Put $`k=-(u+1)\ne0`$; multiplying by $`\chi(g)^{u}`$ gives
```math
\chi(g)^{k}\,j(g)\bigl(f(x)\bigr)=f(x)\qquad\text{whenever }j(g)\in V.
```
$`G_p`$ is profinite, so $`V`$ contains an open subgroup $`H_0`$. The image $`j(\Gamma)`$ is an open subgroup, so $`H=H_0\cap j(\Gamma)`$ is an open subgroup of $`G_p`$. By Galois theory $`H=G_K=\mathrm{Gal}(\overline{\mathbb Q}_p/K)`$, where $`K`$ is the fixed field of $`H`$, a finite extension of $`\mathbb Q_p`$. Every $`\sigma\in G_K`$ is $`j(g)`$ for some $`g\in\Gamma`$, and $`j(g)=\sigma\in V`$ and $`\chi(g)=\chi_{\mathrm{cyc}}(\sigma)`$. So $`f(x)`$ is fixed by $`G_K`$ acting on $`\mathbb C_p(k)`$ by $`\sigma\cdot z=\chi_{\mathrm{cyc}}(\sigma)^k\sigma(z)`$. By [Tate's theorem](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md), $`\mathbb C_p(k)^{G_K}=0`$ since $`k\ne0`$, so $`f(x)=0`$. As $`x`$ was arbitrary, $`f=0`$. Hence a jump multiplicity of $`O(1)`$ at $`\gamma`$ is nonzero only for $`u=-1\in\{-1\}=J(\gamma)`$. The third clause of the class condition is vacuous because $`\bot`$ is everywhere false. So $`O(1)`$ lies in the class $`(F,\bot,\gamma\mapsto\{-1\})`$.

(d) *$`O(1)`$, embedding jumps.* For every $`\gamma`$ and every letter $`i`$, $`J(\gamma)=\{-1\}=U(i)`$, so the inclusion $`J(\gamma)\subseteq U(i)`$ holds without any hypothesis on $`\gamma(\zeta)`$. $`\square`$

So $`Y\otimes Y'`$ and $`O(1)`$ are jump lattices over $`O`$. Claims 1 to 3 above, stated for arbitrary jump lattices, therefore apply to them, as do the results they invoke ([the Hodge-basis criterion](grh_mem_hodge_fil_of_hodge_basis.md) and [the filtration bound for values](grh_value_at_mem_of_hodge_fil_le.md) with $`L=Y\otimes Y'`$, and [the integral lattice bound](grh_tau_pow_smul_mem_ainf_lattice_of_chi.md) with $`L=O(1)`$). Let $`E_3=T_3\times O`$, $`T_3=(Y\otimes Y')^\vee(1)=\mathrm{Hom}_O(Y\otimes Y',O(1))`$, be the carrier of the [extension lattice](../definitions/grh_ext_lattice.md) $`L^{\mathrm{ext}}_3`$ of the third side, with $`\rho_{E_3}(g)(\lambda,o)=(g\cdot\lambda+o\,c_P(g),\,o)`$, where $`(g\cdot\lambda)(s)=\chi(g)\lambda(g^{-1}s)`$. Consider the $`O`$-bilinear maps

```math
b_\otimes\colon Y\times Y'\to Y\otimes Y',\ (y,y')\mapsto y\otimes y';\qquad b_3\colon E_3\times(Y\otimes Y')\to O(1),\ ((\lambda,o),s)\mapsto p^m\lambda(s)+o\,\psi(s),
```

where $`\psi`$ is the integral form of the [pairing](../definitions/grh_lift_pairing.md) $`P`$. Then $`b_\otimes`$ is equivariant (diagonal action). And $`b_3`$ is equivariant: using $`p^mc_P(g)=g\cdot\psi-\psi`$ and $`(g\cdot\lambda)(gs)=\chi(g)\lambda(s)`$,

```math
b_3(\rho_{E_3}(g)(\lambda,o),gs)=p^m(g\cdot\lambda)(gs)+o\,(g\cdot\psi-\psi)(gs)+o\,\psi(gs)=\chi(g)\bigl(p^m\lambda(s)+o\,\psi(s)\bigr).
```

**Claim 4 (reduction of the third pairing).** Let $`r\colon O\to\mathbb Z_p/p^m`$, $`r(s)=f(s)\bmod p^m`$ (with $`f`$ the functional of $`P`$), let $`R=\mathrm{id}_W\otimes r\colon W\otimes O(1)\to W\otimes(\mathbb Z_p/p^m)(1)`$, a $`W`$-linear map, and let $`B\colon(W\otimes O)\times(W\otimes Y)\to W\otimes Y`$ be the $`W`$-bilinear extension of $`(o,y)\mapsto oy`$. Then for $`n\in W\otimes E_3`$, $`w_0\in W\otimes Y`$, $`y_0\in W\otimes Y'`$, with $`\pi_W`$ the scalar extension of the [projection](../definitions/grh_proj_triv.md) of the third side,

```math
R\bigl((b_3)_W(n,(b_\otimes)_W(w_0,y_0))\bigr)=\bigl\langle B(\pi_W n,w_0),\,y_0\bigr\rangle_W,
```

and $`B(\mathrm{pr}_i(1\otimes1),w_0)=\mathrm{pr}_iw_0`$.

*Proof.* Both sides of the display are additive in each of $`n,w_0,y_0`$, so take $`n=w\otimes(\lambda,o)`$, $`w_0=w'\otimes y`$, $`y_0=w''\otimes y'`$. The left side is $`ww'w''\otimes r\bigl(p^m\lambda(y\otimes y')+o\psi(y\otimes y')\bigr)=ww'w''\otimes\bigl(f(o\psi(y\otimes y'))\bmod p^m\bigr)`$, since $`f(p^m\lambda(\cdot))=p^mf(\lambda(\cdot))\equiv0`$. The right side is $`\langle ww'\otimes oy,w''\otimes y'\rangle_W=ww'w''\otimes\bigl(f(\psi(oy\otimes y'))\bmod p^m\bigr)`$ (definition of the [reduced pairing](../definitions/grh_mod_pairing.md)), and $`\psi(oy\otimes y')=o\psi(y\otimes y')`$. For the last assertion: on pure tensors $`B(T_i(w\otimes o),w'\otimes y)=[i]^{-1}ww'\otimes\zeta oy=D_iB(w\otimes o,w'\otimes y)`$, with $`T_i`$ as in the [constant](../definitions/grh_constant_at.md) at $`i`$; hence $`B(T_i^n\cdot,w_0)=D_i^nB(\cdot,w_0)`$, and averaging gives $`B(\mathrm{pr}_i\eta,w_0)=\mathrm{pr}_iB(\eta,w_0)`$ for every $`\eta\in W\otimes O`$; finally $`B(1\otimes1,w_0)=w_0`$. $`\square`$

**Claim 5.** The chart coordinate $`z`$ lies in $`W(\mathfrak m^\flat)`$. *Proof.* By the [chart](../definitions/grh_lift_chart.md) axioms, $`z=[\varpi^\flat]`$ and $`z`$ is not a unit of $`A_{\inf}`$. If $`\varpi^\flat`$ were a unit of $`\mathcal O^\flat`$, then $`[\varpi^\flat][(\varpi^\flat)^{-1}]=[1]=1`$ would make $`z`$ a unit. So $`\varpi^\flat\in\mathfrak m^\flat`$, and by naturality of Teichmüller lifts the image of $`z`$ in $`W(k^\flat)`$ is $`[\overline{\varpi^\flat}]=[0]=0`$. $`\square`$

**Step 1 (strictness).** By [strictness](grh_exists_incl_ker_eq_of_proj_triv_eq_zero.md) applied to $`w\in K^o_i(S)`$ and to $`y\in K^{o'}_i(S')`$, there are $`w_0\in X^o_i(Y)`$ and $`y_0\in X^{o'}_i(Y')`$ with $`w=\iota_W(w_0)`$ and $`y=\iota_W(y_0)`$, $`\iota`$ the inclusion of the kernel. Since $`\mathrm{pr}^{(1)}\circ\iota_W=\mathrm{id}`$ and $`\mathrm{pr}^{(1)}`$ is $`W`$-linear,

```math
\mathrm{pr}^{(1)}((\tau z)w)=(\tau z)w_0,\quad \mathrm{pr}^{(1)}w=w_0,\quad \mathrm{pr}^{(1)}((\tau z)y)=(\tau z)y_0,\quad\mathrm{pr}^{(1)}y=y_0.
```

By bilinearity of $`\langle\cdot,\cdot\rangle_W`$, both pairs are $`\kappa`$-safe as soon as

```math
(\tau z)\,p^\kappa\langle w_0,y_0\rangle_W\in N_m. \qquad(*)
```

**Step 2 (moving the point of the third side).** By [Frobenius powers move points along letters](grh_phi_pow_smul_mem_points_over.md), $`n'=\varphi^l\cdot n`$ is a point of the third side over $`p^\kappa\cdot1`$ at $`i`$ with exponents $`o_2^{(l,0)}`$. In particular $`\pi_W(n')=p^\kappa\mathrm{pr}_i(1\otimes1)`$ and $`n'\in X^{o_2^{(l,0)}}_i(L^{\mathrm{ext}}_3)`$. For each $`a`$, the function $`w\mapsto o_2^{(l,0)}(a,w)`$ is antitone: it is constantly $`0`$ if $`a< l`$ and equals $`o_2(a-l,\cdot)`$ if $`a\ge l`$.

**Step 3 (the tensor).** Put $`c''(a,v)=1-o_2^{(l,0)}(a,-v-1)`$ and $`\theta=(b_\otimes)_W(w_0,y_0)`$. Claim 3 with $`A=Y`$, $`L=Y'`$, $`C=Y\otimes Y'`$, $`b=b_\otimes`$, $`c'=o`$, $`c=o'`$ gives $`\theta\in X^{c''}_i(Y\otimes Y')`$, once we check: if $`u\in U_{i_a}`$, $`u'\in U'_{i_a}`$ and $`u+u'\le v`$, then $`-v-1\le-u-u'-1`$, so by antitonicity $`o_2^{(l,0)}(a,-u-u'-1)\le o_2^{(l,0)}(a,-v-1)`$, and the hypothesis $`0< o_2^{(l,0)}(a,-u-u'-1)+o(a,u)+o'(a,u')`$ gives

```math
c''(a,v)\le1-o_2^{(l,0)}(a,-u-u'-1)\le o(a,u)+o'(a,u').
```

**Step 4 (the third pairing).** Let $`\Theta=(b_3)_W(n',\theta)`$. Claim 3 with $`A=L^{\mathrm{ext}}_3`$, $`L=Y\otimes Y'`$, $`C=O(1)`$, $`b=b_3`$, $`c'=o_2^{(l,0)}`$, $`c=c''`$ and the [standard exponent](../definitions/grh_std_exponent.md) of level $`0`$ as the target family ($`-v`$ at $`(a,v)`$) gives $`\Theta\in X^{(0)}_i(O(1))`$, once we check its hypothesis. The only jump of $`O(1)`$ is $`v=-1`$, with target value $`1`$. If $`u+u'\le-1`$, then $`u\le-u'-1`$ and antitonicity gives $`o_2^{(l,0)}(a,-u'-1)\le o_2^{(l,0)}(a,u)`$, so

```math
1\le1-o_2^{(l,0)}(a,-u'-1)+o_2^{(l,0)}(a,u)=c''(a,u')+o_2^{(l,0)}(a,u).
```

**Step 5 (integrality).** On $`O(1)`$, $`g`$ acts by $`\chi(g)^1`$. So [the integral lattice bound for a cyclotomic power](grh_tau_pow_smul_mem_ainf_lattice_of_chi.md) with $`c=1`$ gives $`\tau\Theta\in A_{\inf}\otimes O`$, i.e. $`\tau\Theta=\sum_ja_j(1\otimes s_j)`$ with $`a_j\in A_{\inf}`$, $`s_j\in O`$.

**Step 6 (conclusion).** Since $`w_0\in X^o_i(Y)\subseteq X_i`$, [the characterization of the letter part](grh_mem_letter_part_iff_letter_proj.md) gives $`\mathrm{pr}_iw_0=w_0`$. By Claim 4 and Step 2,

```math
p^\kappa\langle w_0,y_0\rangle_W=\langle B(p^\kappa\mathrm{pr}_i(1\otimes1),w_0),y_0\rangle_W=\langle B(\pi_Wn',w_0),y_0\rangle_W=R(\Theta).
```

As $`R`$ is $`W`$-linear and $`R(1\otimes s)=1\otimes(f(s)\bmod p^m)=f(s)\cdot(1\otimes1)`$ with $`f(s)\in\mathbb Z_p`$,

```math
(\tau z)\,p^\kappa\langle w_0,y_0\rangle_W=z\,R(\tau\Theta)=\Bigl(z\sum_ja_jf(s_j)\Bigr)\cdot(1\otimes1).
```

By Claim 5, $`z\sum_ja_jf(s_j)`$ lies in the ideal $`W(\mathfrak m^\flat)`$, so the right side lies in $`N_m`$. This is $`(*)`$, and by Step 1 both $`((\tau z)w,y)`$ and $`(w,(\tau z)y)`$ are $`\kappa`$-safe for $`P`$. $`\blacksquare`$

## Formalization

```lean
variable {S S' : PairingSide O} {c : S.C} {i : Letter} {c' :
  S'.C} {l κ s e e' : ℕ} {o} {o' o₁ : ℕ → ℤ → ℤ} {o₂ o₃ x w y} {P : S.SidePairing S'} {n} (hK :
  n ∈ P.thirdSide.pointsOver 1 (i.stepBack l) κ o₂ o₃ ∧ ∀ a, Antitone (o₂ a)) (hx :
  x ∈ S.pointsOver c i e o₁ o) (hw : w ∈ S.kerWithExponents i o) (hy :
  y ∈ S'.kerWithExponents i o') (H : ∀ a, ∀ u ∈ S.U (i.stepBack a), ∀ u' ∈ S'.U (i.stepBack a), 0 <
  frobExponent l 0 o₂ a (-u - u' - 1) + o a u + o' a u') (g : galMonoid) (I : Finset ((_ : ℕ) × ℤ))

include hK hw hy H in
lemma SidePairing.isSafe_of_exponents : IsSafe P κ (zTauUnit • w) y ∧
  IsSafe P κ w (zTauUnit • y) := by
```
