---
type: lemma
title: "Scaled cup bounds from deep points at the cuts of the Frobenius orbits"
status: draft
source:
  kind: note
depends_on: [grh_scaled_cup_bounds_of_is_safe, grh_is_safe_of_exponents, grh_phi_pow_smul_mem_points_over, grh_gal_smul_mem_letter_part, grh_smul_sub_mem_with_exponents, grh_mem_with_exponents_of_le, grh_smul_sub_mem_z_tau_unit_smul_of_deep, grh_gal_smul_letter_proj, grh_mem_letter_part_iff_mul_zeta]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_pairing_side, grh_lift_pairing, grh_cup_bounds, grh_ext_lattice, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_step_back, grh_frob_exponent, grh_std_exponent, grh_letter_frob, grh_letter_part, grh_letter_proj, grh_triv_lattice, grh_mod_pairing, grh_z_tau_unit, grh_frob_group_phi, grh_ambient, grh_letter_teich]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.SidePairing.scaledCupBounds_of_points_at_cuts"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "273-309"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$ with homomorphism $`j\colon\Gamma\to G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with distinguished subgroup $`\Gamma'`$ and [letters](../definitions/grh_kummer_chart_letter.md) $`i\in\mathbb F_{p^f}^\times`$; write $`i^{p^{-m}}`$ for the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`m`$ times. Let $`S`$ and $`S'`$ be [pairing sides](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with jump sets $`U_i,U'_i\subseteq\mathbb Z`$, class sets $`C_S,C_{S'}`$ and class maps $`\alpha_S,\alpha_{S'}`$, and let $`P`$ be a [pairing](../definitions/grh_lift_pairing.md) of the Galois lattices of $`S`$ and $`S'`$. For $`H\in\mathbb N`$, $`c\in C_S`$ and $`c'\in C_{S'}`$, say that the scaled cup bound $`(H,c,c')`$ holds for $`P`$ if for every topology on $`\Gamma`$ making $`j`$ an open embedding, the cup product under $`P`$ of $`\alpha_S(c)`$ and $`p^H\alpha_{S'}(c')`$ is a [continuous coboundary](../definitions/grh_cup_bounds.md).

The third side of $`P`$ is the pairing side whose lattice is the Tate dual $`(Y\otimes_OY')^\vee(1)`$ of the tensor product of the kernel lattices of $`S`$ and $`S'`$, with class set $`O`$ (trivial action), class map $`o\mapsto o\,c_P`$ for the cocycle $`c_P`$ of $`P`$, and jump sets $`\{0\}\cup\{-(u+u')-1:u\in U_i,\ u'\in U'_i\}`$.

*Points.* For a pairing side $`T`$ with class set $`C_T`$, write $`L^{\mathrm{ext}}_T`$ for its [extension jump lattice](../definitions/grh_ext_lattice.md), $`X_T=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_T`$ for its ambient module with the [semilinear action](../definitions/grh_semilinear_act.md) of the Frobenius group, and $`\pi_W`$ for the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_T`$. For a letter $`i`$, $`e\in\mathbb N`$, $`c\in C_T`$ and families $`o_1,o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, a *point of $`T`$ over $`p^ec`$ at $`i`$ with exponents $`o_1`$ and depth $`o`$&#8203;* is an $`x\in X_T`$ with $`x\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_T)`$ ([localized Kisin module](../definitions/grh_kisin_loc.md)), $`\pi_W(x)=p^e\mathrm{pr}_i(1\otimes c)`$ ([constant](../definitions/grh_constant_at.md) at $`i`$), $`x\in X^{o_1}_i(L^{\mathrm{ext}}_T)`$ ([letter submodule with exponents](../definitions/grh_with_exponents.md)), and $`g\cdot x-x\in X^{o}_i(L^{\mathrm{ext}}_T)`$ for every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$.

*Deep points.* Let $`(T,T')`$ be $`(S,S')`$ or $`(S',S)`$, with jump sets $`U^T_i`$ and $`U^{T'}_i`$. Let $`c\in C_T`$, let $`i`$ be a letter, $`e,\lambda\in\mathbb N`$, let $`\mathrm{cut}`$ be a predicate on letters, let $`o,o',z`$ assign to each letter $`j`$ a family $`o_j,o'_j,z_j\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, and let $`Q`$ be a proposition. Say that $`T`$ has a deep point for $`(T',c,i,e,\mathrm{cut},\lambda,o,o',z,Q)`$ if there are a family $`d\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ and $`r\in\mathbb N`$ such that

- there is a point of $`T`$ over $`p^ec`$ at $`i`$ with exponents $`o_i`$ and depth $`d`$;
- $`\mathrm{cut}(i^{p^{-r}})`$ holds;
- for every $`m\in\mathbb N`$, $`u\in U^T_{i^{p^{-m}}}`$ and $`v\in U^{T'}_{i^{p^{-m}}}`$:

  $`\displaystyle -z_i(m,-u-v-1)-d(m,u)<\min\bigl(-v,\ o'_i(m,v)\bigr),`$

  and, if $`Q`$ holds, also $`s_\lambda(m,u)\le o_i(m,u)`$, where $`s_\lambda`$ is the [standard exponent](../definitions/grh_std_exponent.md) ($`s_\lambda(m,u)=0`$ for $`m<\lambda`$ and $`-u`$ for $`m\ge\lambda`$), and

  $`\displaystyle -\bigl(z_{i^{p^{-r}}}\bigr)^{(r,0)}(m,-u-v-1)-d(m,u)<\min\Bigl(o'_i(m,v),\ \bigl(o'_{i^{p^{-\lambda}}}\bigr)^{(\lambda,0)}(m,v)\Bigr),`$

  with $`(\cdot)^{(r,0)}`$ the [shifted family](../definitions/grh_frob_exponent.md): $`\phi^{(r,0)}(m,w)=0`$ for $`m< r`$ and $`\phi(m-r,w)`$ for $`m\ge r`$.

Let $`\mathrm{cut},Q`$ be predicates on letters, $`l`$ a map from letters to $`\mathbb N`$, and $`o,o',z,z'`$ maps from letters to families $`\mathbb N\times\mathbb Z\to\mathbb Z`$. Let $`c\in C_S`$, $`c'\in C_{S'}`$ and $`e,e',\kappa,E\in\mathbb N`$. Assume:

- for every letter $`i`$, $`l(i)`$ is the least element of $`\{a\in\mathbb N: a>0,\ \mathrm{cut}(i^{p^{-a}})\}`$;
- for every letter $`i`$ with $`\mathrm{cut}(i)`$: $`S`$ has a deep point for $`(S',c,i,e,\mathrm{cut},l(i),o,o',z,Q(i))`$; $`S'`$ has a deep point for $`(S,c',i,e',\mathrm{cut},l(i),o',o,z,\neg Q(i))`$; the third side of $`P`$ has a point over $`p^\kappa\cdot1`$ at $`i`$ with exponents $`z_i`$ and depth $`z'_i`$; and for every $`m\in\mathbb N`$ the map $`w\mapsto z_i(m,w)`$ is antitone on $`\mathbb Z`$;
- $`e+e'+\kappa\le E`$.

Then the scaled cup bound $`(E,c,c')`$ holds for $`P`$.

## Proof

Write $`F`$ for the [letter Frobenius](../definitions/grh_letter_frob.md) $`i\mapsto i^p`$, a permutation of the finite set of letters, so that $`i^{p^{-a}}=(F^a)^{-1}(i)`$. Hence $`(i^{p^{-d}})^{p^{-b}}=i^{p^{-(d+b)}}`$, $`i^{p^{-0}}=i`$ and $`(F^{-1}i)^{p^{-a}}=i^{p^{-(a+1)}}`$. We use the safe pairs, the kernels $`K^o_i(T)=X^o_i(L^{\mathrm{ext}}_T)\cap\ker\pi_W`$ and the projection $`\mathrm{pr}^{(1)}`$ onto the kernel lattice as defined in [the safety criterion](grh_scaled_cup_bounds_of_is_safe.md). Two remarks on safety are used throughout. Since $`\mathrm{pr}^{(1)}`$ is linear and $`\langle\cdot,\cdot\rangle_W`$ is bilinear, a pair with one entry equal to $`0`$ is $`\kappa`$-safe ($`0\in N_m`$). Also $`X^o_i(L)`$ is contained in the [letter part](../definitions/grh_letter_part.md) at $`i`$, by its [definition](../definitions/grh_with_exponents.md).

**Step 1: choices.** For each letter $`j`$ with $`\mathrm{cut}(j)`$, the hypotheses give the following.

- From the deep point of $`S`$: a family $`\delta_j`$, an $`r_j\in\mathbb N`$ with $`\mathrm{cut}(j^{p^{-r_j}})`$, and a point $`x_j`$ of $`S`$ over $`p^ec`$ at $`j`$ with exponents $`o_j`$ and depth $`\delta_j`$. For all $`m\in\mathbb N`$, $`u\in U_{j^{p^{-m}}}`$ and $`v\in U'_{j^{p^{-m}}}`$:
  (S1) $`-z_j(m,-u-v-1)-\delta_j(m,u)<\min(-v,o'_j(m,v))`$;
  (S2) if $`Q(j)`$, then $`s_{l(j)}(m,u)\le o_j(m,u)`$ and $`-(z_{j^{p^{-r_j}}})^{(r_j,0)}(m,-u-v-1)-\delta_j(m,u)<\min\bigl(o'_j(m,v),(o'_{j^{p^{-l(j)}}})^{(l(j),0)}(m,v)\bigr)`$.
- From the deep point of $`S'`$ (roles of $`S,S'`$ and of $`o,o'`$ exchanged, proposition $`\neg Q(j)`$): a family $`\delta'_j`$, an $`r'_j`$ with $`\mathrm{cut}(j^{p^{-r'_j}})`$, and a point $`x'_j`$ of $`S'`$ over $`p^{e'}c'`$ at $`j`$ with exponents $`o'_j`$ and depth $`\delta'_j`$. For all $`m`$, $`u'\in U'_{j^{p^{-m}}}`$ and $`v\in U_{j^{p^{-m}}}`$:
  (S'1) $`-z_j(m,-u'-v-1)-\delta'_j(m,u')<\min(-v,o_j(m,v))`$;
  (S'2) if $`\neg Q(j)`$, then $`s_{l(j)}(m,u')\le o'_j(m,u')`$ and $`-(z_{j^{p^{-r'_j}}})^{(r'_j,0)}(m,-u'-v-1)-\delta'_j(m,u')<\min\bigl(o_j(m,v),(o_{j^{p^{-l(j)}}})^{(l(j),0)}(m,v)\bigr)`$.
- A point $`n_j`$ of the third side over $`p^\kappa\cdot1`$ at $`j`$ with exponents $`z_j`$ and depth $`z'_j`$, with $`w\mapsto z_j(a,w)`$ antitone for every $`a`$.

Note $`-u-v-1=-v-u-1`$, so in (S'1), (S'2) the argument of $`z`$ is the same expression $`-u-u'-1`$ once $`v`$ is renamed.

**Step 2: offsets.** For a predicate $`R`$ on letters put $`d_R(i)=0`$ if $`R(i)`$ and $`\mathrm{cut}(i)`$ hold, and $`d_R(i)=l(i)`$ otherwise. We use $`R=\top`$ (always true), $`R=\bot`$ (always false) and $`R=Q`$. By the hypothesis on $`l`$, $`l(i)>0`$ and $`\mathrm{cut}(i^{p^{-l(i)}})`$ for every $`i`$.

(a) $`\mathrm{cut}(i^{p^{-d_R(i)}})`$ for all $`R`$ and $`i`$. If $`d_R(i)=0`$ then $`\mathrm{cut}(i)`$ holds and $`i^{p^{-0}}=i`$; otherwise $`d_R(i)=l(i)`$.

(b) $`d_\bot(i)=d_\top(F^{-1}i)+1`$, that is, $`l(i)=d_\top(i')+1`$ with $`i'=F^{-1}i`$; recall $`i'^{p^{-a}}=i^{p^{-(a+1)}}`$. If $`\mathrm{cut}(i')`$, then $`d_\top(i')=0`$; as $`1>0`$ and $`\mathrm{cut}(i^{p^{-1}})=\mathrm{cut}(i')`$, leastness gives $`l(i)\le1`$, and $`l(i)>0`$, so $`l(i)=1`$. If $`\neg\mathrm{cut}(i')`$, then $`d_\top(i')=l(i')`$. Since $`l(i')+1>0`$ and $`\mathrm{cut}(i^{p^{-(l(i')+1)}})=\mathrm{cut}(i'^{p^{-l(i')}})`$ holds, $`l(i)\le l(i')+1`$. Conversely $`l(i)\ne1`$ because $`\mathrm{cut}(i^{p^{-1}})`$ fails, so $`l(i)-1>0`$ and $`\mathrm{cut}(i'^{p^{-(l(i)-1)}})=\mathrm{cut}(i^{p^{-l(i)}})`$ holds, whence $`l(i')\le l(i)-1`$. So $`l(i)=l(i')+1`$.

The values are: if $`\neg\mathrm{cut}(i)`$ then $`d_\top(i)=d_\bot(i)=d_Q(i)=l(i)`$; if $`\mathrm{cut}(i)`$ then $`d_\top(i)=0`$, $`d_\bot(i)=l(i)`$, and $`d_Q(i)=0`$ if $`Q(i)`$, $`d_Q(i)=l(i)`$ if $`\neg Q(i)`$.

**Step 3: moved points.** Put $`j_R(i)=i^{p^{-d_R(i)}}`$, a cut letter by Step 2(a), and

```math
A_R(i)=\varphi^{d_R(i)}\cdot x_{j_R(i)}\in X_S,\qquad B_R(i)=\varphi^{d_R(i)}\cdot x'_{j_R(i)}\in X_{S'}.
```

By [Frobenius powers move points forward](grh_phi_pow_smul_mem_points_over.md) (with $`l=d_R(i)`$, since $`x_{j_R(i)}`$ is a point at $`i^{p^{-d_R(i)}}`$), $`A_R(i)`$ is a point of $`S`$ over $`p^ec`$ at $`i`$ with exponents $`o_{j_R(i)}^{(d_R(i),0)}`$ and depth $`\delta_{j_R(i)}^{(d_R(i),1)}`$, and $`B_R(i)`$ is a point of $`S'`$ over $`p^{e'}c'`$ at $`i`$ with exponents $`o'^{(d_R(i),0)}_{j_R(i)}`$ and depth $`\delta'^{(d_R(i),1)}_{j_R(i)}`$. When $`d_R(i)=0`$ these are $`x_i`$ and $`x'_i`$ with $`o_i,\delta_i,o'_i,\delta'_i`$, because $`\varphi^0`$ acts trivially and $`\phi^{(0,n)}=\phi`$. In particular $`A_R(i)`$ and $`B_R(i)`$ lie in the letter parts at $`i`$.

**Step 4: global lifts.** Put $`u(R)=\sum_iA_R(i)`$ and $`u'(R)=\sum_iB_R(i)`$, sums over all letters.

(a) $`\varphi\cdot u(\top)=u(\bot)`$ and $`\varphi\cdot u'(\top)=u'(\bot)`$. The action of $`\varphi`$ is additive and $`\varphi\cdot(\varphi^d\cdot y)=\varphi^{d+1}\cdot y`$, so $`\varphi\cdot u(\top)=\sum_i\varphi^{d_\top(i)+1}\cdot x_{i^{p^{-d_\top(i)}}}`$. Reindex by the bijection $`i=F^{-1}i''`$ of the letters. Then $`d_\top(F^{-1}i'')+1=d_\bot(i'')`$ by Step 2(b), and $`(F^{-1}i'')^{p^{-d_\top(F^{-1}i'')}}=i''^{p^{-(d_\top(F^{-1}i'')+1)}}=i''^{p^{-d_\bot(i'')}}`$. So the sum is $`\sum_{i''}A_\bot(i'')=u(\bot)`$. The same computation applies to $`u'`$.

(b) $`\pi_W(u(R))=p^e(1\otimes c)`$ and $`\pi_W(u'(R))=p^{e'}(1\otimes c')`$. By Step 3, $`\pi_W(A_R(i))=p^e\mathrm{pr}_i(1\otimes c)`$, where $`\mathrm{pr}_i`$ is the [letter projection](../definitions/grh_letter_proj.md) of the [trivial lattice](../definitions/grh_triv_lattice.md) $`C_S`$ ([constant](../definitions/grh_constant_at.md) at $`i`$). By additivity of $`\pi_W`$ and Claim A below (applied to the trivial lattice $`C_S`$), $`\pi_W(u(R))=p^e\sum_i\mathrm{pr}_i(1\otimes c)=p^e(1\otimes c)`$. Likewise for $`u'`$.

*Claim A (the letter projections sum to the identity).* Let $`L`$ be a jump lattice over $`O`$ with ambient module $`M=W(C^\flat)\otimes_{\mathbb Z_p}L`$. Then $`\sum_i\mathrm{pr}_i(x)=x`$ for every $`x\in M`$, the sum over all letters.

*Proof.* Put $`q=p^f-1`$, the number of letters. Write $`\zeta`$ for the $`W(C^\flat)`$-linear map $`1\otimes\zeta`$ on $`M`$; it commutes with multiplication by scalars, so $`([i]^{-1}\zeta)^n=[i^{-1}]^n\zeta^n`$, and by the [definition](../definitions/grh_letter_proj.md)
```math
\sum_i\mathrm{pr}_i(x)=q^{-1}\sum_{n=0}^{q-1}\Bigl(\sum_i\chi_n(i)\Bigr)\zeta^nx,\qquad \chi_n(i)=[i^{-1}]^n=[i^{-n}],
```
using that $`i\mapsto[i]`$ is multiplicative. For $`n=0`$ the inner sum is $`q`$, giving the term $`x`$. Let $`0< n< q`$. The group of letters $`\mathbb F_{p^f}^\times`$ is cyclic of order $`q`$; let $`b`$ be a generator, so $`b^{-n}\ne1`$. Since $`\chi_n`$ is multiplicative and $`i\mapsto bi`$ permutes the letters, $`\Sigma_n=\sum_i\chi_n(i)`$ satisfies $`\Sigma_n=\chi_n(b)\Sigma_n`$, so $`(\chi_n(b)-1)\Sigma_n=0`$. Now $`\chi_n(b)-1`$ is the image of $`\omega(b^{-n})-1`$ under the ring maps $`W(\mathbb F_{p^f})\to S_k\to A_{\inf}\to W(C^\flat)`$, where $`S_k`$ is the chart ring of $`k`$ and $`\omega`$ is the Teichmüller lift in $`W(\mathbb F_{p^f})`$ ([Teichmüller lift of letters](../definitions/grh_letter_teich.md)). The zeroth Witt component of $`\omega(b^{-n})-1`$ is $`b^{-n}-1\ne0`$, and $`W(\mathbb F_{p^f})`$ is a complete discrete valuation ring with maximal ideal $`pW(\mathbb F_{p^f})`$ and residue map the zeroth component (Serre, *Local Fields*, Ch. II, §§5–6), so $`\omega(b^{-n})-1`$ is a unit, hence so is its image $`\chi_n(b)-1`$. Therefore $`\Sigma_n=0`$, and only the term $`n=0`$ survives. $`\square`$

**Step 5: reduction.** Apply [the safety criterion](grh_scaled_cup_bounds_of_is_safe.md) with $`x=u(\top)`$, $`w=u(Q)`$, $`x'=u'(\top)`$, $`e_1=e`$, $`e_2=e'`$, $`e_3=\kappa`$; then $`e_1+e_2+e_3\le E`$, and the three projection conditions hold by Step 4(b). Its conclusion is the scaled cup bound $`(E,c,c')`$. It remains to check its four safety conditions for fixed $`g`$ (and $`h`$) in the Galois monoid. The Galois action is additive, and by Step 4(a) $`\varphi\cdot x'=u'(\bot)`$ and $`\varphi\cdot x=u(\bot)`$. So the four pairs are $`\bigl(\sum_ia_i,\sum_ib_i\bigr)`$ with

1. $`a_i=g\cdot A_\top(i)-A_\top(i)`$ and $`b_i=g\cdot(h\cdot B_\top(i)-B_\top(i))`$;
2. $`a_i=A_Q(i)-A_\top(i)`$ and $`b_i=g\cdot B_\top(i)-B_\top(i)`$;
3. $`a_i=g\cdot A_Q(i)-A_Q(i)`$ and $`b_i=g\cdot(B_\bot(i)-B_\top(i))`$;
4. $`a_i=A_\bot(i)-A_Q(i)`$ and $`b_i=g\cdot B_\bot(i)-B_\bot(i)`$.

By Step 3, [Galois stability of letter parts](grh_gal_smul_mem_letter_part.md) and the submodule property, $`a_i`$ and $`b_i`$ lie in the letter parts at $`i`$ of $`X_S`$ and $`X_{S'}`$. By Claim B it suffices to show that each $`(a_i,b_i)`$ is $`\kappa`$-safe.

*Claim B (letter components).* Let $`(a_i)_i`$, $`(b_i)_i`$ be families indexed by the letters with $`a_i\in X_S^{\zeta=[i]}`$ and $`b_i\in X_{S'}^{\zeta=[i]}`$ (letter parts), and $`(a_i,b_i)`$ $`\kappa`$-safe for every $`i`$. Then $`\bigl(\sum_ia_i,\sum_ib_i\bigr)`$ is $`\kappa`$-safe.

*Proof.* By linearity of $`\mathrm{pr}^{(1)}`$ and bilinearity of $`\langle\cdot,\cdot\rangle_W`$, $`p^\kappa\langle\mathrm{pr}^{(1)}\sum_la_l,\mathrm{pr}^{(1)}\sum_ib_i\rangle_W=\sum_{l,i}p^\kappa\langle\mathrm{pr}^{(1)}a_l,\mathrm{pr}^{(1)}b_i\rangle_W`$. We show that the terms with $`l\ne i`$ vanish. Write $`\zeta`$ for $`1\otimes\zeta`$ on the ambient modules; by [the eigenvector description of letter parts](grh_mem_letter_part_iff_mul_zeta.md), $`\zeta a_l=[l]a_l`$ and $`\zeta b_i=[i]b_i`$. The first projection $`Y\oplus C_S\to Y`$ is $`O`$-linear, so $`\mathrm{pr}^{(1)}`$ commutes with $`\zeta`$. The pairing is balanced for $`\zeta`$: on pure tensors $`\langle\alpha\otimes\zeta y,\beta\otimes y'\rangle_W=\alpha\beta\otimes\langle\zeta y,y'\rangle_P=\alpha\beta\otimes\langle y,\zeta y'\rangle_P=\langle\alpha\otimes y,\beta\otimes\zeta y'\rangle_W`$, because $`\langle y,y'\rangle_P`$ is computed from $`\psi(y\otimes_Oy')`$ ([reduced pairing](../definitions/grh_mod_pairing.md)) and $`\zeta y\otimes_Oy'=y\otimes_O\zeta y'`$; by biadditivity it holds for all arguments. Hence, with $`t=\langle\mathrm{pr}^{(1)}a_l,\mathrm{pr}^{(1)}b_i\rangle_W`$ and $`W(C^\flat)`$-bilinearity,
```math
[l]\,t=\langle\mathrm{pr}^{(1)}\zeta a_l,\mathrm{pr}^{(1)}b_i\rangle_W=\langle\mathrm{pr}^{(1)}a_l,\mathrm{pr}^{(1)}\zeta b_i\rangle_W=[i]\,t,
```
so $`([l]-[i])t=0`$. For $`l\ne i`$, $`[l]-[i]`$ is the image in $`W(C^\flat)`$ of $`\omega(l)-\omega(i)\in W(\mathbb F_{p^f})`$, whose zeroth Witt component $`l-i`$ is nonzero; as in the proof of Claim A it is a unit, so its image is a unit and $`t=0`$. Thus the sum equals $`\sum_ip^\kappa\langle\mathrm{pr}^{(1)}a_i,\mathrm{pr}^{(1)}b_i\rangle_W`$, a sum of elements of $`N_m`$. As $`N_m`$ is the image of an ideal under an additive map, it is closed under addition, so the sum lies in $`N_m`$. $`\square`$

Two auxiliary facts:

(K1) If $`y_1,y_2`$ are points of a side $`T`$ over the same $`p^ec`$ at $`i`$ with exponents $`\omega_1,\omega_2`$, then $`y_2-y_1\in K^{\omega_1\wedge\omega_2}_i(T)`$, with $`\wedge`$ the pointwise minimum. Indeed, by [monotonicity in the exponents](grh_mem_with_exponents_of_le.md) both lie in $`X^{\omega_1\wedge\omega_2}_i`$, a submodule, and $`\pi_W(y_2-y_1)=p^e\mathrm{pr}_i(1\otimes c)-p^e\mathrm{pr}_i(1\otimes c)=0`$.

(K2) If $`y`$ is a point of a side $`T`$ over $`p^ec`$ at $`i`$ with exponents $`\omega`$ and depth $`\delta`$, and $`h`$ is in the Galois monoid, then $`h\cdot y-y\in K^{\omega}_i(T)`$ and $`\upsilon^{-1}(h\cdot y-y)\in K^{\delta}_i(T)`$, with $`\upsilon\in W(C^\flat)^\times`$ the [fixed Kummer chart unit](../definitions/grh_z_tau_unit.md). First, $`\pi_W(h\cdot y-y)=0`$. Indeed $`\pi_W`$ commutes with $`h`$: on pure tensors $`\pi_W(h\cdot(\beta\otimes t))=j(h)\beta\otimes\pi_T(h\cdot t)=j(h)\beta\otimes\pi_T(t)=h\cdot\pi_W(\beta\otimes t)`$, since the [projection](../definitions/grh_proj_triv.md) $`\pi_T`$ is equivariant onto the trivial lattice, and both sides are additive. The action of $`h`$ is additive, so $`h\cdot\pi_W(y)=p^e\,h\cdot\mathrm{pr}_i(1\otimes c)=p^e\mathrm{pr}_i(h\cdot(1\otimes c))`$ by [Galois equivariance of letter projections](grh_gal_smul_letter_proj.md), and $`h\cdot(1\otimes c)=j(h)(1)\otimes c=1\otimes c`$ as the action on $`C_T`$ is trivial. So $`\pi_W(h\cdot y-y)=p^e\mathrm{pr}_i(1\otimes c)-p^e\mathrm{pr}_i(1\otimes c)=0`$. Next, $`h\cdot y-y\in X^\omega_i`$ by [Galois differences keeping exponents](grh_smul_sub_mem_with_exponents.md), since $`y\in X^\omega_i`$; this gives the first statement. Finally $`y\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_T)`$ and $`h\cdot y-y\in X^\delta_i`$ (depth $`\delta`$), so $`\upsilon^{-1}(h\cdot y-y)\in X^\delta_i`$ by [division of deep Galois differences by the Kummer chart unit](grh_smul_sub_mem_z_tau_unit_smul_of_deep.md), and $`\pi_W\bigl(\upsilon^{-1}(h\cdot y-y)\bigr)=\upsilon^{-1}\pi_W(h\cdot y-y)=0`$ by $`W(C^\flat)`$-linearity of $`\pi_W`$.

*Claim C (Galois-difference criterion).* Let $`i`$ be a letter and $`l\in\mathbb N`$. Suppose the third side of $`P`$ has a point $`n`$ over $`p^\kappa\cdot1`$ at $`i^{p^{-l}}`$ with exponents $`\omega_2`$ (and some depth), where $`w\mapsto\omega_2(a,w)`$ is antitone for every $`a`$; that $`x`$ is a point of $`S`$ over $`p^ec`$ at $`i`$ with exponents $`\omega_1`$ and depth $`\delta`$; that $`y\in K^{\omega'}_i(S')`$; and that $`0<\omega_2^{(l,0)}(a,-u-u'-1)+\delta(a,u)+\omega'(a,u')`$ for all $`a\in\mathbb N`$, $`u\in U_{i^{p^{-a}}}`$, $`u'\in U'_{i^{p^{-a}}}`$. Then $`(g\cdot x-x,\ g\cdot y)`$ is $`\kappa`$-safe for every $`g`$ in the Galois monoid.

*Proof.* By (K2) for the side $`S`$, $`w:=\upsilon^{-1}(g\cdot x-x)\in K^\delta_i(S)`$. Next, $`g\cdot y-y\in X^{\omega'}_i`$ by [Galois differences keeping exponents](grh_smul_sub_mem_with_exponents.md), and $`\pi_W(g\cdot y-y)=g\cdot\pi_W(y)-\pi_W(y)=0`$ because $`\pi_W`$ commutes with $`g`$ (as in (K2)) and $`\pi_W(y)=0`$. So $`g\cdot y=(g\cdot y-y)+y\in K^{\omega'}_i(S')`$. Apply [the exponent criterion](grh_is_safe_of_exponents.md) with $`o=\delta`$, $`o'=\omega'`$, $`o_2=\omega_2`$, the point $`n`$, and the elements $`w`$ and $`g\cdot y`$; the inequality hypothesis is the assumed one. Its first conclusion says $`(\upsilon w,\ g\cdot y)=(g\cdot x-x,\ g\cdot y)`$ is $`\kappa`$-safe. $`\square`$

In each case below the criterion requires, for all $`a\in\mathbb N`$, $`u\in U_{i^{p^{-a}}}`$ and $`u'\in U'_{i^{p^{-a}}}`$, a strict inequality $`0< E(a)`$. When the criterion is used with a third-side point at $`j=i^{p^{-d}}`$ and $`a\ge d`$, we write $`a'=a-d`$; then $`j^{p^{-a'}}=i^{p^{-a}}`$, so $`u\in U_{j^{p^{-a'}}}`$ and $`u'\in U'_{j^{p^{-a'}}}`$, and the Step 1 inequalities at $`j`$ apply at level $`a'`$. Write $`\lambda=l(i)`$ and $`i_\lambda=i^{p^{-\lambda}}`$, a cut letter.

**Step 6: the letter components.**

*Condition 1.* Let $`d=d_\top(i)`$ and $`j=j_\top(i)`$. Apply Claim C with $`l=d`$ and the third-side point $`n_j`$ at $`i^{p^{-d}}`$. The point is $`x=A_\top(i)`$, with depth $`\delta_j^{(d,1)}`$, and $`y=h\cdot B_\top(i)-B_\top(i)`$, which lies in $`K^{o'^{(d,0)}_j}_i(S')`$ by (K2). Its conclusion is that $`(g\cdot x-x,g\cdot y)=(a_i,b_i)`$ is $`\kappa`$-safe. The inequality is $`0< E(a)=z_j^{(d,0)}(a,-u-u'-1)+\delta_j^{(d,1)}(a,u)+o'^{(d,0)}_j(a,u')`$. For $`a< d`$, $`E(a)=0+1+0=1`$. For $`a\ge d`$, $`E(a)=z_j(a',-u-u'-1)+\delta_j(a',u)+o'_j(a',u')>0`$ by (S1) at $`j`$ with $`v=u'`$, since $`\min(-u',o'_j(a',u'))\le o'_j(a',u')`$.

*Condition 2.* If $`d_Q(i)=d_\top(i)`$, then $`a_i=0`$. By Step 2 the only other case is $`\mathrm{cut}(i)`$ and $`\neg Q(i)`$, where $`A_\top(i)=x_i`$ and $`A_Q(i)=\varphi^\lambda x_{i_\lambda}`$. By (K1), $`w:=a_i\in K^{o_i\wedge o^{(\lambda,0)}_{i_\lambda}}_i(S)`$, and by (K2), $`y:=\upsilon^{-1}(g\cdot x'_i-x'_i)\in K^{\delta'_i}_i(S')`$. Apply [the exponent criterion](grh_is_safe_of_exponents.md) with $`l=r'_i`$ and the third-side point $`n_{i^{p^{-r'_i}}}`$, which exists because $`\mathrm{cut}(i^{p^{-r'_i}})`$ holds. Its second conclusion says $`(w,\upsilon y)=(a_i,b_i)`$ is $`\kappa`$-safe. The inequality reads

```math
0<(z_{i^{p^{-r'_i}}})^{(r'_i,0)}(a,-u-u'-1)+\min\bigl(o_i(a,u),o^{(\lambda,0)}_{i_\lambda}(a,u)\bigr)+\delta'_i(a,u'),
```

which is (S'2) at $`i`$ (valid as $`\neg Q(i)`$, with $`l(i)=\lambda`$) for $`u'`$ and $`v=u`$.

*Condition 3.* If $`\neg\mathrm{cut}(i)`$, then $`d_\bot(i)=d_\top(i)`$ and $`b_i=g\cdot0=0`$. Let $`\mathrm{cut}(i)`$. Then $`B_\top(i)=x'_i`$ and $`B_\bot(i)=\varphi^\lambda x'_{i_\lambda}`$, so by (K1) $`y:=B_\bot(i)-B_\top(i)\in K^{o'_i\wedge o'^{(\lambda,0)}_{i_\lambda}}_i(S')`$, and $`b_i=g\cdot y`$.

- If $`Q(i)`$, then $`A_Q(i)=x_i`$ has depth $`\delta_i`$. Apply Claim C with $`l=r_i`$ and the point $`n_{i^{p^{-r_i}}}`$ (a cut letter). The inequality $`0<(z_{i^{p^{-r_i}}})^{(r_i,0)}(a,-u-u'-1)+\delta_i(a,u)+\min\bigl(o'_i(a,u'),o'^{(\lambda,0)}_{i_\lambda}(a,u')\bigr)`$ is (S2) at $`i`$ with $`v=u'`$.
- If $`\neg Q(i)`$, then $`A_Q(i)=\varphi^\lambda x_{i_\lambda}`$ has depth $`\delta^{(\lambda,1)}_{i_\lambda}`$. Apply Claim C with $`l=\lambda`$ and the point $`n_{i_\lambda}`$. We need $`0< E(a)=z^{(\lambda,0)}_{i_\lambda}(a,-u-u'-1)+\delta^{(\lambda,1)}_{i_\lambda}(a,u)+\min\bigl(o'_i(a,u'),o'^{(\lambda,0)}_{i_\lambda}(a,u')\bigr)`$. By (S'2) at $`i`$ with $`u'`$ and $`v=u`$, $`s_\lambda(a,u')\le o'_i(a,u')`$. For $`a<\lambda`$ this gives $`o'_i(a,u')\ge0`$, so $`E(a)=0+1+\min(o'_i(a,u'),0)=1`$. For $`a\ge\lambda`$, (S1) at $`i_\lambda`$ at level $`a'`$ with $`v=u'`$ gives $`T:=z_{i_\lambda}(a',-u-u'-1)+\delta_{i_\lambda}(a',u)>\max\bigl(u',-o'_{i_\lambda}(a',u')\bigr)`$. Also $`o'_i(a,u')\ge s_\lambda(a,u')=-u'`$. Hence $`T+o'_i(a,u')>0`$ and $`T+o'_{i_\lambda}(a',u')>0`$, so $`E(a)=T+\min(o'_i(a,u'),o'_{i_\lambda}(a',u'))>0`$.

In both cases the conclusion is that $`(g\cdot A_Q(i)-A_Q(i),g\cdot y)=(a_i,b_i)`$ is $`\kappa`$-safe.

*Condition 4.* If not both $`\mathrm{cut}(i)`$ and $`Q(i)`$ hold, then $`d_Q(i)=l(i)=d_\bot(i)`$ and $`a_i=0`$. Let $`\mathrm{cut}(i)`$ and $`Q(i)`$. Then $`A_Q(i)=x_i`$ and $`A_\bot(i)=\varphi^\lambda x_{i_\lambda}`$, so $`w:=a_i\in K^{o_i\wedge o^{(\lambda,0)}_{i_\lambda}}_i(S)`$ by (K1). Also $`B_\bot(i)`$ has depth $`\delta'^{(\lambda,1)}_{i_\lambda}`$, so $`y:=\upsilon^{-1}b_i\in K^{\delta'^{(\lambda,1)}_{i_\lambda}}_i(S')`$ by (K2). Apply [the exponent criterion](grh_is_safe_of_exponents.md) with $`l=\lambda`$ and the point $`n_{i_\lambda}`$. Its second conclusion gives that $`(w,\upsilon y)=(a_i,b_i)`$ is $`\kappa`$-safe, provided $`0< E(a)=z^{(\lambda,0)}_{i_\lambda}(a,-u-u'-1)+\min\bigl(o_i(a,u),o^{(\lambda,0)}_{i_\lambda}(a,u)\bigr)+\delta'^{(\lambda,1)}_{i_\lambda}(a,u')`$. By (S2) at $`i`$ with $`u`$ and $`v=u'`$, $`s_\lambda(a,u)\le o_i(a,u)`$. For $`a<\lambda`$ this gives $`o_i(a,u)\ge0`$, so $`E(a)=0+\min(o_i(a,u),0)+1=1`$. For $`a\ge\lambda`$, (S'1) at $`i_\lambda`$ at level $`a'`$ with $`u'`$ and $`v=u`$ gives $`T:=z_{i_\lambda}(a',-u-u'-1)+\delta'_{i_\lambda}(a',u')>\max\bigl(u,-o_{i_\lambda}(a',u)\bigr)`$. With $`o_i(a,u)\ge s_\lambda(a,u)=-u`$, this gives $`E(a)=T+\min(o_i(a,u),o_{i_\lambda}(a',u))>0`$.

In every case the third-side point used sits at a cut letter, so its exponents are antitone in the second variable, as both criteria require. All letter components are $`\kappa`$-safe. So all four conditions of the safety criterion hold, and the scaled cup bound $`(E,c,c')`$ holds for $`P`$. $`\blacksquare`$

## Formalization

```lean
lemma SidePairing.scaledCupBounds_of_points_at_cuts (cut Q : _ → Prop) (l :
  k.Letter → ℕ) {o o' z z' : _ → _} (hl : ∀ i, IsLeast {a | 0 < a ∧ cut (i.stepBack a)} (l i)) (H :
  ∀ i, cut i → S.HasDeepPoint S' c i e cut (l i) o o' z (Q i) ∧ S'.HasDeepPoint S c' i e' cut (l i)
  o' o z (¬Q i) ∧ (P.thirdSide.pointsOver 1 i κ (z i) (z' i)).Nonempty
  ∧ ∀ a, Antitone (z i a)) {E} (he : e + e' + κ ≤ E := by omega) : P.ScaledCupBounds E c c'
```
