---
type: lemma
title: "Strictness: vectors of the extension over zero come from the kernel lattice with the same exponents"
status: draft
source:
  kind: note
depends_on: [grh_exists_functional_extend, grh_mem_letter_part_iff_letter_proj, grh_phi_pow_smul_mem_letter_part_iff, grh_comp_letter_proj_mem_forms, grh_letter_proj_mk_mem_ainf_lattice, lib_bdr_galois_invariants, lib_bdr_plus_complete_dvr, lib_infinite_galois_theory]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_coeffs, grh_pairing_side, grh_ext_lattice, grh_proj_triv, grh_jump_lattice_hom, grh_ambient, grh_kisin_loc, grh_with_exponents, grh_kummer_chart_letter, grh_triv_lattice, grh_kisin_loc_ainf, grh_kisin_ainf, grh_ainf_lattice, grh_value_field_points, grh_value_field, grh_jump_lattice_forms, grh_forms_of_type, grh_functional, grh_letter_part, grh_letter_proj, grh_letter_op, grh_letter_teich, grh_step_back, grh_jump_lattice_value_at, grh_hodge_fil, grh_crys_cocycles, grh_bd_r_plus_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.exists_inclKer_eq_of_projTriv_eq_zero"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "129-148"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$, let $`O`$ be [coefficient data](../definitions/grh_kummer_chart_coeffs.md) for $`k`$, and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over $`O`$ with kernel lattice $`Y`$ (a jump lattice with jump sets $`U_j`$ at the [letters](../definitions/grh_kummer_chart_letter.md) $`j`$) and lattice $`C`$. Write $`L^{\mathrm{ext}}_S`$ for its [extension jump lattice](../definitions/grh_ext_lattice.md), with carrier $`Y\times C`$, and let $`\iota\colon Y\to L^{\mathrm{ext}}_S`$, $`\iota(y)=(y,0)`$, be the inclusion of the kernel; it is an element of $`\mathrm{Hom}(Y,L^{\mathrm{ext}}_S)`$ [↗](../definitions/grh_jump_lattice_hom.md). Write $`X_Y=W(C^\flat)\otimes_{\mathbb Z_p}Y`$ and $`X=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S`$ for the [ambient modules](../definitions/grh_ambient.md), $`\iota_W=\mathrm{id}\otimes\iota\colon X_Y\to X`$, and $`\pi_W\colon X\to W(C^\flat)\otimes_{\mathbb Z_p}C`$ for the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$. For a jump lattice $`L\in\{Y,L^{\mathrm{ext}}_S\}`$, a letter $`i`$ and a family $`o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, write $`X^{o}_i(L)`$ for the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`o`$ of $`L`$ at $`i`$ and $`\mathfrak M^{\mathrm{loc}}(L)`$ for the [localized Kisin module](../definitions/grh_kisin_loc.md) of $`L`$.

Let $`i`$ be a letter, let $`o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ be a family, and let $`w\in X^{o}_i(L^{\mathrm{ext}}_S)`$ with $`\pi_W(w)=0`$. Then there is $`y\in X^{o}_i(Y)`$ with $`\iota_W(y)=w`$, and such that $`y\in\mathfrak M^{\mathrm{loc}}(Y)`$ whenever $`w\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$.

## Proof

**Notation.** Write $`E=Y\times C`$ for the carrier of $`L^{\mathrm{ext}}_S`$, and $`X=W(C^\flat)\otimes_{\mathbb Z_p}E`$, $`X_Y=W(C^\flat)\otimes_{\mathbb Z_p}Y`$, $`X_C=W(C^\flat)\otimes_{\mathbb Z_p}C`$. The last is the [ambient module](../definitions/grh_ambient.md) of the [trivial-action lattice](../definitions/grh_triv_lattice.md) $`L^{\mathrm{triv}}_S`$, whose carrier is $`C`$. Let $`\mathrm{fst}\colon E\to Y`$, $`\mathrm{snd}\colon E\to C`$, $`\mathrm{inl}=\iota\colon Y\to E`$ and $`\mathrm{inr}\colon C\to E`$ be the coordinate maps; all are $`O`$-linear. Write $`\mathrm{fst}_W=\mathrm{id}\otimes\mathrm{fst}`$, $`\mathrm{inr}_W=\mathrm{id}\otimes\mathrm{inr}`$, $`\iota_W=\mathrm{id}\otimes\iota`$ and $`\pi_W=\mathrm{id}\otimes\mathrm{snd}`$ for the induced $`W(C^\flat)`$-linear maps. For a jump lattice $`L`$ with carrier $`T`$, write $`\mathcal F_L`$ for its [de Rham forms](../definitions/grh_jump_lattice_forms.md) (the $`A_{\inf}`$-linear $`\mu\colon W(C^\flat)\otimes T\to B_{\mathrm{dR}}`$ with $`\mu(1\otimes\rho_L(g)t)=j(g)\mu(1\otimes t)`$ for $`g\in\Gamma'`$), $`\mathcal F_L(h,u)`$ for the [forms of type](../definitions/grh_forms_of_type.md) $`(h,u)`$, $`D_h=[h]^{-1}\zeta`$ for the [letter operator](../definitions/grh_letter_op.md), $`X_h(L)=\ker(D_h-\mathrm{id})`$ for the [letter part](../definitions/grh_letter_part.md), and $`\mathrm{pr}_h`$ for the [letter projection](../definitions/grh_letter_proj.md). Let $`\varphi^n`$ ($`n\in\mathbb Z`$) act on the Witt-vector factor, let $`\tau=[\varepsilon^{1/p}]-1`$, and let $`\mathcal E_b\in A_{\inf}`$ ($`b\in\mathbb N`$) be the image of the $`b`$-th Frobenius iterate of the chart element (written $`E`$ in the definitions; here $`E`$ denotes the carrier). Fix $`i`$, $`o`$ and $`w`$ as in the statement, with $`w\in X^o_i(L^{\mathrm{ext}}_S)`$ and $`\pi_W(w)=0`$.

**Claim 1 (split exactness).** We have $`\mathrm{fst}_W\circ\iota_W=\mathrm{id}_{X_Y}`$, $`\pi_W\circ\iota_W=0`$ and $`\iota_W\circ\mathrm{fst}_W+\mathrm{inr}_W\circ\pi_W=\mathrm{id}_X`$. Consequently $`\iota_W`$ is injective, and every $`x\in X`$ with $`\pi_W(x)=0`$ equals $`\iota_W(\mathrm{fst}_W(x))`$. Moreover:

- (a) $`\iota_W`$ and $`\mathrm{fst}_W`$ are $`W(C^\flat)`$-linear, hence $`A_{\inf}`$-linear.
- (b) They commute with $`\varphi^n`$ for every $`n\in\mathbb Z`$, and with the letter operators: $`D_h\circ\iota_W=\iota_W\circ D_h`$.
- (c) $`\mathrm{fst}_W`$ maps the [lattice](../definitions/grh_ainf_lattice.md) $`A_{\inf}\otimes_{\mathbb Z_p}E`$ into $`A_{\inf}\otimes_{\mathbb Z_p}Y`$.

*Proof.* On $`E`$ we have $`\mathrm{fst}\circ\iota=\mathrm{id}_Y`$, $`\mathrm{snd}\circ\iota=0`$ and $`\iota\circ\mathrm{fst}+\mathrm{inr}\circ\mathrm{snd}=\mathrm{id}_E`$, since $`(y,c)=(y,0)+(0,c)`$. Applying the functor $`W(C^\flat)\otimes_{\mathbb Z_p}-`$ gives the three identities. If $`\iota_W(x)=0`$, then $`x=\mathrm{fst}_W\iota_W(x)=0`$. If $`\pi_W(x)=0`$, the third identity gives $`x=\iota_W\mathrm{fst}_W(x)`$.

(a) is clear. For (b), all the maps involved are additive, so it suffices to check pure tensors. There $`\varphi^n(a\otimes y)=\varphi^n(a)\otimes y`$ commutes with $`\mathrm{id}\otimes\iota`$. Also $`D_h(\iota_W(a\otimes y))=[h]^{-1}a\otimes\zeta(y,0)=[h]^{-1}a\otimes(\zeta y,0)=\iota_W(D_h(a\otimes y))`$, because $`\iota`$ is $`O`$-linear. For (c), $`\mathrm{fst}_W`$ is $`A_{\inf}`$-linear and sends the generator $`1\otimes(y,c)`$ to $`1\otimes y`$. $`\square`$

By Claim 1, $`w=\iota_W(y)`$ with $`y:=\mathrm{fst}_W(w)\in X_Y`$. It remains to show that $`y\in X^o_i(Y)`$, and that $`y\in\mathfrak M^{\mathrm{loc}}(Y)`$ when $`w\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$.

**Claim 2 (descent in $`B_{\mathrm{dR}}`$).** Let $`K=\overline{\mathbb Q}_p^{\,j(\Gamma')}`$. Then $`K/\mathbb Q_p`$ is finite and $`j(\Gamma')=G_K`$. Let $`W`$ be either $`B_{\mathrm{dR}}`$ or $`t^mB_{\mathrm{dR}}^+`$ for some $`m\in\mathbb Z`$ (the [filtration step](../definitions/grh_hodge_fil.md)), and let $`x\in B_{\mathrm{dR}}`$ satisfy $`j(g)x-x\in W`$ for every $`g\in\Gamma'`$. Then $`x-a\in W`$ for some $`a\in K`$.

*Proof.* By the definition of a [Kummer chart](../definitions/grh_kummer_chart.md), there is a neighbourhood $`V`$ of $`1`$ in $`G_p`$ with $`j^{-1}(V)\subseteq\Gamma'`$. Hence $`j(\Gamma')\supseteq j(j^{-1}(V))=V\cap j(\Gamma)`$. Since $`j(\Gamma)`$ is open, this is a neighbourhood of $`1`$ in $`G_p`$. A subgroup containing a neighbourhood of $`1`$ is open, as it is a union of translates of that neighbourhood. An open subgroup is also closed. By [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`K`$ is a finite extension of $`\mathbb Q_p`$ and $`j(\Gamma')=\mathrm{Gal}(\overline{\mathbb Q}_p/K)=G_K`$.

If $`W=B_{\mathrm{dR}}`$, take $`a=0`$. Now let $`W=t^mB_{\mathrm{dR}}^+`$. The period $`t`$ of this project differs from $`\log[\varepsilon]`$ by a unit of $`B_{\mathrm{dR}}^+`$ (see the relation to the standard definition in [the filtration](../definitions/grh_hodge_fil.md)). So, by $`B_{\mathrm{dR}}^+`$ [is a complete DVR](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md), $`t`$ generates the maximal ideal $`\ker\theta`$ of the discrete valuation ring $`B_{\mathrm{dR}}^+`$, and $`t^mB_{\mathrm{dR}}^+`$ is the standard step $`\mathrm{Fil}^mB_{\mathrm{dR}}`$. Each $`h\in G_K`$ acts on $`B_{\mathrm{dR}}^+`$ by a ring automorphism compatible with $`\theta`$. So $`h`$ preserves $`\ker\theta`$, and $`h(t)`$ is again a generator of $`\ker\theta`$. Hence $`h(t^mB_{\mathrm{dR}}^+)=h(t)^mB_{\mathrm{dR}}^+=t^mB_{\mathrm{dR}}^+`$, so $`W`$ is $`G_K`$-stable. By hypothesis, the image of $`x`$ in $`B_{\mathrm{dR}}/t^mB_{\mathrm{dR}}^+`$ is $`G_K`$-invariant. By [the Galois invariants](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_galois_invariants.md) of $`B_{\mathrm{dR}}`$ and of its graded pieces, this invariant space is the image of $`K`$ if $`m\ge1`$, and it is $`0`$ if $`m\le0`$. In the first case $`x-a\in W`$ for some $`a\in K`$; in the second case $`x\in W`$, and we take $`a=0`$. $`\square`$

**Claim 3 (extension of forms).** Let $`W`$ be as in Claim 2. Let $`\mu\in\mathcal F_Y`$ with $`\mu(1\otimes y')\in W`$ for every $`y'\in Y`$. Then there is $`\nu\in\mathcal F_{L^{\mathrm{ext}}_S}`$ with $`\nu\circ\iota_W=\mu`$ and $`\nu(A_{\inf}\otimes_{\mathbb Z_p}E)\subseteq W`$.

*Proof.* Let $`\iota_{\mathrm{dR}}\colon B_{\mathrm{cris}}\to B_{\mathrm{dR}}`$ be the canonical ring homomorphism. It commutes with the action of $`G_p`$, since the actions on $`B_{\mathrm{cris}}`$ (the localization of $`B^+`$ at the image of $`[\varepsilon]-1`$) and on $`B_{\mathrm{dR}}^+`$, the completion of $`B^+`$ ($`B_{\mathrm{dR}}^+`$ [↗](../definitions/grh_bd_r_plus_2.md)), are both induced from the action on $`B^+`$. Define the $`\mathbb Z_p`$-linear map
```math
\Lambda\colon B_{\mathrm{cris}}\otimes_{\mathbb Z_p}Y\to B_{\mathrm{dR}},\qquad \Lambda(b\otimes y')=\iota_{\mathrm{dR}}(b)\,\mu(1\otimes y').
```
It is well defined because the right side is biadditive and $`\mathbb Z_p`$-balanced. Also $`\Lambda(1\otimes y')=\mu(1\otimes y')`$. For $`g\in\Gamma'`$ and $`z\in B_{\mathrm{cris}}\otimes Y`$ we have
```math
\Lambda\bigl((j(g)\otimes\rho_Y(g))z\bigr)=j(g)\Lambda(z).
\qquad\text{(3.1)}
```
By additivity it suffices to check (3.1) on $`z=b\otimes y'`$. There $`\iota_{\mathrm{dR}}(j(g)b)\mu(1\otimes\rho_Y(g)y')=j(g)\iota_{\mathrm{dR}}(b)\cdot j(g)\mu(1\otimes y')=j(g)\bigl(\iota_{\mathrm{dR}}(b)\mu(1\otimes y')\bigr)`$, because $`\mu\in\mathcal F_Y`$ and $`j(g)`$ acts on $`B_{\mathrm{dR}}`$ by a ring automorphism.

The module $`C`$ is finite free over $`O`$, and $`O`$ is finite free over $`\mathbb Z_p`$, so $`C`$ is finite free over $`\mathbb Z_p`$. Choose a $`\mathbb Z_p`$-basis $`e_1,\dots,e_r`$. For each $`k`$, the cocycle $`\alpha(e_k)`$ is [crystalline](../definitions/grh_crys_cocycles.md), so there is $`v_k\in B_{\mathrm{cris}}\otimes Y`$ with $`1\otimes\alpha(e_k)(g)=(j(g)\otimes\rho_Y(g))v_k-v_k`$ for all $`g\in\Gamma`$. Applying $`\Lambda`$ and (3.1) gives, for $`g\in\Gamma'`$,
```math
\mu\bigl(1\otimes\alpha(e_k)(g)\bigr)=j(g)\Lambda(v_k)-\Lambda(v_k).
\qquad\text{(3.2)}
```
The left side lies in $`W`$ by hypothesis. By Claim 2 there is $`a_k\in K`$ with $`\Lambda(v_k)-a_k\in W`$, and $`j(g)a_k=a_k`$ for all $`g\in\Gamma'`$. Let $`f\colon C\to B_{\mathrm{dR}}`$ be the $`\mathbb Z_p`$-linear map with $`f(e_k)=\Lambda(v_k)-a_k`$. By [the extension of lattice functionals](../assets/grh_exists_functional_extend.md), applied to $`L^{\mathrm{triv}}_S`$, there is an $`A_{\inf}`$-linear $`\lambda\colon X_C\to B_{\mathrm{dR}}`$ with $`\lambda(1\otimes c)=f(c)`$ for all $`c\in C`$. Put
```math
\nu=\mu\circ\mathrm{fst}_W+\lambda\circ\pi_W\colon X\to B_{\mathrm{dR}}.
```

- $`\nu`$ is $`A_{\inf}`$-linear, as a sum of composites of $`A_{\inf}`$-linear maps.
- By Claim 1, $`\nu\circ\iota_W=\mu\circ\mathrm{id}+\lambda\circ0=\mu`$.
- *Lattice.* $`\nu(1\otimes(y',c))=\mu(1\otimes y')+f(c)`$. Here $`\mu(1\otimes y')\in W`$ by hypothesis. Writing $`c=\sum_kn_ke_k`$ with $`n_k\in\mathbb Z_p`$, we get $`f(c)=\sum_kn_k(\Lambda(v_k)-a_k)\in W`$. Indeed, $`W`$ is a $`B_{\mathrm{dR}}^+`$-submodule of $`B_{\mathrm{dR}}`$, hence stable under $`\mathbb Z_p`$ and under $`A_{\inf}`$, which acts through $`A_{\inf}\to B_{\mathrm{dR}}^+`$. Since $`\nu`$ is $`A_{\inf}`$-linear and $`A_{\inf}\otimes E`$ is the $`A_{\inf}`$-span of the elements $`1\otimes(y',c)`$, we get $`\nu(A_{\inf}\otimes E)\subseteq W`$.
- *Equivariance.* Let $`g\in\Gamma'`$ and $`(y',c)\in E`$. By the definition of the [extension lattice](../definitions/grh_ext_lattice.md), $`\rho_E(g)(y',c)=(\rho_Y(g)y'+\alpha(c)(g),c)`$. Hence

  $`\displaystyle \nu\bigl(1\otimes\rho_E(g)(y',c)\bigr)=j(g)\mu(1\otimes y')+\mu\bigl(1\otimes\alpha(c)(g)\bigr)+f(c),`$

  using $`\mu\in\mathcal F_Y`$. On the other hand, $`j(g)\nu(1\otimes(y',c))=j(g)\mu(1\otimes y')+j(g)f(c)`$. So it suffices to show $`\mu(1\otimes\alpha(c)(g))=j(g)f(c)-f(c)`$. Both sides are $`\mathbb Z_p`$-linear in $`c`$: $`\alpha`$ is $`O`$-linear into a module of functions with pointwise operations, and $`j(g)`$ is additive and fixes $`\mathbb Z_p`$. So it suffices to take $`c=e_k`$. There, by (3.2) and $`j(g)a_k=a_k`$,

  $`\displaystyle j(g)f(e_k)-f(e_k)=j(g)\Lambda(v_k)-\Lambda(v_k)=\mu\bigl(1\otimes\alpha(e_k)(g)\bigr).`$

  Thus $`\nu\in\mathcal F_{L^{\mathrm{ext}}_S}`$. $`\square`$

**Step 4 ($`y`$ lies in the letter part).** Since $`w\in X^o_i(L^{\mathrm{ext}}_S)\subseteq X_i(L^{\mathrm{ext}}_S)`$, Claim 1(b) gives $`\iota_W(D_iy-y)=D_iw-w=0`$. Injectivity of $`\iota_W`$ then gives $`D_iy=y`$, that is, $`y\in X_i(Y)`$.

**Step 5 ($`y\in\mathfrak M^{\mathrm{loc}}_{\inf}(Y)`$).** Since $`w\in\mathfrak M^{\mathrm{loc}}_{\inf}(L^{\mathrm{ext}}_S)`$ ([localized Kisin module](../definitions/grh_kisin_loc_ainf.md) over $`A_{\inf}`$), there is a finite product $`P=\prod_l\mathcal E_{b_l}\in A_{\inf}`$ with $`Pw\in\mathfrak M_{\inf}(L^{\mathrm{ext}}_S)`$ ([Kisin module](../definitions/grh_kisin_ainf.md)). So there is $`r\in\mathbb N`$ with $`\tau^rPw\in A_{\inf}\otimes E`$, and $`\nu(\varphi^{n+1}Pw)\in B_{\mathrm{dR}}^+`$ for all $`n\in\mathbb N`$ and all $`\nu\in\mathcal F_{L^{\mathrm{ext}}_S}`$. By Claim 1(a), $`Pw=\iota_W(Py)`$. First, $`\tau^rPy=\mathrm{fst}_W(\iota_W(\tau^rPy))=\mathrm{fst}_W(\tau^rPw)\in A_{\inf}\otimes Y`$ by Claim 1(c). Second, let $`\mu\in\mathcal F_Y`$ and $`n\in\mathbb N`$. Claim 3 with $`W=B_{\mathrm{dR}}`$, where the hypothesis is empty, gives $`\nu\in\mathcal F_{L^{\mathrm{ext}}_S}`$ with $`\nu\circ\iota_W=\mu`$. By Claim 1(b),
```math
\mu(\varphi^{n+1}Py)=\nu\bigl(\iota_W(\varphi^{n+1}Py)\bigr)=\nu(\varphi^{n+1}Pw)\in B_{\mathrm{dR}}^+.
```
Hence $`Py\in\mathfrak M_{\inf}(Y)`$, and so $`y\in\mathfrak M^{\mathrm{loc}}_{\inf}(Y)`$.

**Step 6 (exponents).** Let $`a\in\mathbb N`$, let $`h=i^{p^{-a}}`$ be the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`a`$ times, let $`u\in U_h`$, and let $`\mu\in\mathcal F_Y(h,u)`$. Put $`\mu'=\mu\circ\mathrm{pr}_h`$. Then $`\mu'\in\mathcal F_Y`$ by [composition with the letter projection](../assets/grh_comp_letter_proj_mem_forms.md), and $`\mu'(1\otimes y')=\mu(\mathrm{pr}_h(1\otimes y'))\in t^{-u}B_{\mathrm{dR}}^+`$ for all $`y'\in Y`$, because $`\mu`$ has type $`(h,u)`$. Claim 3 with $`W=t^{-u}B_{\mathrm{dR}}^+`$ gives $`\nu\in\mathcal F_{L^{\mathrm{ext}}_S}`$ with $`\nu\circ\iota_W=\mu'`$ and $`\nu(A_{\inf}\otimes E)\subseteq t^{-u}B_{\mathrm{dR}}^+`$. For every $`v\in E`$, [the letter projection of a pure tensor lies in the lattice](../assets/grh_letter_proj_mk_mem_ainf_lattice.md), so $`\nu(\mathrm{pr}_h(1\otimes v))\in t^{-u}B_{\mathrm{dR}}^+`$. Hence $`\nu\in\mathcal F_{L^{\mathrm{ext}}_S}(h,u)`$. The jump set of $`L^{\mathrm{ext}}_S`$ at $`h`$ is $`U_h`$, so the exponent condition on $`w\in X^o_i(L^{\mathrm{ext}}_S)`$ gives $`\nu(\varphi^{-a}w)\in t^{o(a,u)}B_{\mathrm{dR}}^+`$. By Claim 1(b), $`\varphi^{-a}w=\iota_W(\varphi^{-a}y)`$, so
```math
\nu(\varphi^{-a}w)=\mu'(\varphi^{-a}y)=\mu\bigl(\mathrm{pr}_h(\varphi^{-a}y)\bigr).
```
Now $`\varphi^a(\varphi^{-a}y)=y\in X_i(Y)`$ by Step 4. By [the Frobenius shift of letter parts](../assets/grh_phi_pow_smul_mem_letter_part_iff.md), $`\varphi^{-a}y\in X_{(\sigma^a)^{-1}(i)}(Y)=X_h(Y)`$. By [the letter-part criterion](../assets/grh_mem_letter_part_iff_letter_proj.md), $`\mathrm{pr}_h(\varphi^{-a}y)=\varphi^{-a}y`$. Therefore $`\mu(\varphi^{-a}y)\in t^{o(a,u)}B_{\mathrm{dR}}^+`$, which is the [evaluation](../definitions/grh_jump_lattice_value_at.md) condition of $`X^o_i(Y)`$ at $`(a,u,\mu)`$.

Steps 4 to 6 show $`y\in X^o_i(Y)`$, and $`\iota_W(y)=w`$ by construction.

**Step 7 (the localized Kisin module).** Assume $`w\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$. By the definitions of the [localized Kisin module](../definitions/grh_kisin_loc.md) and of [points with values](../definitions/grh_value_field_points.md) in $`\mathcal K_0`$, this means $`w\in\mathfrak M^{\mathrm{loc}}_{\inf}(L^{\mathrm{ext}}_S)`$ and $`\nu(w)\in\mathcal K_0`$ for every $`\nu\in\mathcal F_{L^{\mathrm{ext}}_S}`$. Here the [value field](../definitions/grh_value_field.md) $`\mathcal K_0`$ depends only on the chart $`k`$. By Step 5, $`y\in\mathfrak M^{\mathrm{loc}}_{\inf}(Y)`$. Let $`\mu\in\mathcal F_Y`$. Claim 3 with $`W=B_{\mathrm{dR}}`$ gives $`\nu\in\mathcal F_{L^{\mathrm{ext}}_S}`$ with $`\nu\circ\iota_W=\mu`$, so $`\mu(y)=\nu(\iota_W(y))=\nu(w)\in\mathcal K_0`$. Hence $`y\in\mathfrak M^{\mathrm{loc}}(Y)`$. $`\blacksquare`$

## Formalization

```lean
lemma exists_inclKer_eq_of_projTriv_eq_zero (hw : w ∈ S.kerWithExponents i o) : ∃ y ∈
  S.withExponents i o, S.inclKer.wittMap y = w ∧ (w ∈ S.extLattice.kisinLoc → y ∈ S.kisinLoc)
```

Here `S.kerWithExponents i o` is `S.extLattice.withExponents i o ⊓ ker (S.projTriv.wittMap)`, the elements of $`X^{o}_i(L^{\mathrm{ext}}_S)`$ killed by $`\pi_W`$, and `S.inclKer` is the inclusion $`\iota\colon Y\to L^{\mathrm{ext}}_S`$, `.inl`, as a morphism of lattice data.
