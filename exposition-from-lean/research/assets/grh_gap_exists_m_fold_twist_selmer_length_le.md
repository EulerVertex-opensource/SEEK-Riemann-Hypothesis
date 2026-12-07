---
type: lemma
title: "One anticyclotomic twist makes all Selmer groups of finitely many rows short"
status: draft
source:
  kind: note
depends_on: [grh_exists_chosen_not_mem_places_dividing, grh_g_pow_sub_one_dvd_chosen_group_order, grh_nat_le_of_has_log_bound, grh_data_finite_pair, grh_exists_is_family, grh_is_row_eventually_is_balanced, grh_exists_anticyclotomic_twist, grh_exists_tame_char_inv_avatar_eq, grh_exists_local_artin_eq, grh_artin_at_eq_of_local_artin_eq, grh_artin_map_loc_idele, grh_artin_map_surjective_2, grh_range_abelian_lift_artin_at, grh_char_unramified_at, lib_cyclotomic_unramified_away_from_n, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_dvd_iff_ell_val_le, grh_ell_val_le_iff, grh_is_primitive_root_zeta]
uses_definitions: [grh_parameters_2, grh_data_2, grh_the_prime, grh_padic_iso, grh_is_row_2, grh_m_fold_twist, grh_lift_index, grh_m_fold_twist_pow_twist, grh_inv_avatar, grh_is_aux_twist, grh_bad_places, grh_crude_unit, grh_selmer_length_le, grh_data_pair, grh_is_chosen, grh_aut_char_l, grh_is_from_u1, grh_is_auxiliary, grh_is_new_places, grh_tame_generator, grh_data_twist, grh_data_tame_char, grh_selmer_module, grh_crys_rels, grh_crys_cocycles, grh_obeying, grh_coeff_ring, grh_norm_length, grh_ell_val, grh_artin_map_2, grh_artin_at, grh_local_artin, grh_has_weight, grh_chosen_group_order, grh_places_above_g, grh_data_f, grh_dvr, grh_formalization_conventions, grh_data_t, grh_parameters_c, grh_data_e, grh_to_cyclo_field, grh_unram_cm_field, grh_data_n1, grh_data_n_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_mFoldTwist_selmerLengthLe"
  module: "New.Selmer.TwistForRows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/TwistForRows.lean"
  lines: "14-59"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P`$, with CM field $`E`$ and $`m`$-parameter $`m`$. Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) with a [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$. Let $`I`$ be a finite set and, for each $`i\in I`$, let $`r_i`$ be a finite set and $`R_i`$ a representation into $`\mathrm{GL}_{r_i}`$ that satisfies the [row conditions](../definitions/grh_is_row_2.md) for some $`t_0`$ and $`J`$. Let $`M\in\mathbb N`$. Then there is an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\tau`$ such that for every $`n`$ in the [index set for the lifts](../definitions/grh_lift_index.md) ($`1\le n\le m`$), writing $`\vartheta=\tau^n`$ for the $`n`$th [power twist](../definitions/grh_m_fold_twist_pow_twist.md), $`Q_\vartheta`$ for its finite set of places and $`\psi_\vartheta=\psi_{\vartheta,\iota_\ell}`$ for its [inverse avatar](../definitions/grh_inv_avatar.md):

1. $`(Q_\vartheta,\psi_\vartheta)`$ is an [auxiliary twist](../definitions/grh_is_aux_twist.md) for the [bad places](../definitions/grh_bad_places.md) $`\mathrm{Bad}(D,\ell)`$ with bound the [crude unit](../definitions/grh_crude_unit.md) $`\mathrm{cr}_\ell`$;
2. for every $`i\in I`$ there are $`\gamma`$ and $`y`$ such that the [normalized Selmer length](../definitions/grh_selmer_length_le.md) of $`(\psi_\vartheta,R_i)`$ is bounded at $`(Q_\vartheta,M,\gamma,y)`$;
3. for every [pair](../definitions/grh_data_pair.md) $`p=(\nu,c,\psi,z)`$ of $`D`$ that is ramified, meaning that $`\psi_w\ne1`$ exactly when $`w`$ is [chosen](../definitions/grh_is_chosen.md), and every $`\varsigma\in\{\pm1\}`$,

```math
\bigl|\iota_\ell\bigl(\rho_p(\vartheta,\varsigma)^{-1}\bigr)\bigr|_\ell\le\exp\bigl(9\mathrm{cr}_\ell\log\ell\bigr),\qquad
\rho_p(\vartheta,\varsigma)=\frac{\bigl|L^{C\cup Q_\vartheta}\bigl((\nu\,\vartheta^{\varsigma})^{-1},z\bigr)\bigr|}{\bigl|L^{C}(\nu^{-1},z)\bigr|},
```

where $`C`$ is the set of chosen places, $`L^S`$ is the [partial Hecke L-function](../definitions/grh_aut_char_l.md), $`\vartheta^{\varsigma}`$ is the power of the automorphic character of $`\vartheta`$, the quotient and inverse use items 1 and 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md) in $`\mathbb C`$, and $`|\cdot|_\ell`$ is the norm of $`\overline{\mathbb Q}_\ell`$.

## Proof

**Notation.** We write the following.

- $`G=\mathrm{Gal}(\Omega/E)`$, and $`L_\ell`$ is the set of finite places of $`E`$ dividing $`\ell`$.
- $`\mathcal P`$ is the set of [places above](../definitions/grh_places_above_g.md) $`g_0`$ or $`g_1`$, and $`\mathrm{Bad}=\mathrm{Bad}(D,\ell)`$.
- $`\mathrm{cr}=\mathrm{cr}_\ell`$, and $`v_\ell^+`$ is the [truncated valuation](../definitions/grh_ell_val.md).
- $`\overline X`$ is the set of complex conjugates of the places in a set $`X`$.
- For a valuation subring $`A`$ of $`\Omega`$, $`\mathcal I_A\subseteq\mathcal D_A\subseteq G`$ are its inertia and decomposition groups.
- For a finite place $`v`$ and $`x\in E_v^\times`$, $`[x]_v`$ is the finite idele with component $`x`$ at $`v`$ and $`1`$ elsewhere.
- $`\mathrm{Art}`$ is the [global Artin map](../definitions/grh_artin_map_2.md) and $`\mathrm{Art}_v`$ is the [local Artin homomorphism](../definitions/grh_artin_at.md).

For $`X`$ a finite set of finite places, "$`\chi`$ comes from $`U(1)`$ relative to $`(L_\ell,X)`$" refers to the [definition](../definitions/grh_is_from_u1.md), with its idele character $`\eta`$ and $`D_\ell=L_\ell\cup\overline{L_\ell}`$. The complex conjugate of $`[x]_v`$ is $`[\bar x]_{\bar v}`$, where $`\bar x\in E_{\bar v}^\times`$ is the image of $`x`$ under complex conjugation $`E_v\to E_{\bar v}`$. In particular $`\bar x`$ is a unit if $`x`$ is.

**Step 1 (a chosen place off $`\ell`$).** By [the existence of a chosen place off](grh_exists_chosen_not_mem_places_dividing.md) $`\ell`$, there are a finite place $`w`$ and $`i_0\in\{0,1\}`$ with the following properties: $`w`$ is [chosen](../definitions/grh_is_chosen.md), some $`g_j`$ lies in $`\mathfrak p_w`$ (so $`w\in\mathcal P`$), $`\ell\notin\mathfrak p_w`$ (so $`w\notin L_\ell`$), and $`q_w=g_{i_0}`$. Let $`A_w`$ be the chosen place of $`\Omega`$ above $`w`$, and let $`\sigma_w\in\mathcal I_{A_w}`$ be its [chosen tame inertia generator](../definitions/grh_tame_generator.md).

*Claim 1.* $`v_\ell^+(q_w-1)\le\mathrm{cr}`$.

*Proof.* Write $`\log x`$ and $`\log b`$ for the stored logarithmic scales of $`D`$, $`r`$ for its rank, and $`t`$ for its [block size](../definitions/grh_data_t.md). The [parameter constant](../definitions/grh_parameters_c.md) $`c(P)`$ is positive because $`2d+6>0`$ and its other summands are nonnegative. The scale inequalities of $`D`$ give $`\log x\ge100\log\log b\ge100\cdot10^{12}c(P)>0`$. The number $`1`$ has upper exponent $`0`$ by the [constant rule, part 3](grh_has_log_bound_rules.md). The [bounds for the ranks and scales, parts 4, 5 and 8](grh_has_log_bound_scales.md) give lower exponents $`(\log x)/2`$ for $`m`$ and $`5\log x`$ for each of $`r`$ and $`t`$. By the [product and natural-number cast rules, parts 5 and 12](grh_has_log_bound_rules.md), the natural product $`rt`$ has lower exponent $`5\log x+5\log x=10\log x`$. Both lower exponents for the comparisons are strictly greater than $`0`$, so [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le rt`$ and $`1\le m`$.

Thus the exponent 1 belongs to $`[1,rt]\cap\mathbb N`$, and [the divisibility lemma](grh_g_pow_sub_one_dvd_chosen_group_order.md) gives $`g_{i_0}-1\mid\#\mathcal G_{rt}`$. This divisibility persists in the valuation ring of $`\overline{\mathbb Q}_\ell`$ because the integer quotient maps into that ring. By [the equivalence of divisibility and valuation order](grh_dvd_iff_ell_val_le.md), it gives $`v_\ell^+(g_{i_0}-1)\le v_\ell^+(\#\mathcal G_{rt})`$. Here $`g_{i_0}-1\ge1`$ because $`g_{i_0}`$ is prime, and $`\#\mathcal G_{rt}\ge1`$ is the order of a finite group. For a nonzero natural number $`N`$ we have $`\lVert N\rVert_\ell=\ell^{-v_\ell(N)}`$, so $`v_\ell^+(N)=v_\ell(N)`$. Since $`(q_w:\overline{\mathbb Q}_\ell)-1`$ is the image of the natural number $`g_{i_0}-1`$,
```math
v_\ell^+(q_w-1)=v_\ell(g_{i_0}-1)\le v_\ell(\#\mathcal G_{rt})\le v_\ell(\#\mathcal G_{rt})+2^{-\ell}=\mathrm{cr}.\qquad\square
```

**Step 2 (value families).** Let $`\kappa`$ be the set of pairs $`(p,s)`$ with $`p\in\mathrm{Pair}`$ ramified and $`s\in\{1,-1\}`$. It is finite because $`\mathrm{Pair}`$ is finite ([finiteness of pairs](grh_data_finite_pair.md)). For each $`k=(p,s)\in\kappa`$, [the family lemma](grh_exists_is_family.md) applies, since $`w`$ is chosen and $`w\nmid\ell`$. It gives a family $`(\mu_k,\mathrm{val}_k)`$ for $`\mathrm{Bad}`$, indexed by $`T=\{0,1\}\times\{1,-1\}`$, with the following two properties.

- (F1) $`v_\ell^+(\mu_{k,t}(\sigma_w)-1)\le v_\ell^+(q_w-1)\le\mathrm{cr}`$ for all $`t\in T`$, by Claim 1.
- (F2) Let $`\vartheta`$ be a twist whose set of places $`Q_\vartheta`$ is auxiliary for $`\mathrm{Bad}`$, and let $`c\ge0`$. If $`v_\ell^+(\mathrm{val}_k(Q_\vartheta,\psi_\vartheta))\le c+v_\ell^+(\mathrm{val}_k(\varnothing,1))`$, then $`v_\ell^+(\iota_\ell(\rho_p(\vartheta,s)))\le c`$.

**Step 3 (balanced forms on one coefficient ring).** Put $`S=L_\ell\cup\mathcal P`$, a finite set. Write $`f`$ for the [number of infinite places](../definitions/grh_data_f.md) of $`E`$. For each $`i\in I`$, the representation $`R_i`$ satisfies the row conditions for some $`t_i,J_i`$. We apply [balanced integral forms of rows](grh_is_row_eventually_is_balanced.md) with $`w`$, which is chosen, lies in $`\mathcal P`$ and does not divide $`\ell`$, and with $`M`$. For every sufficiently large coefficient ring it supplies the data listed below.

The coefficient rings are directed under inclusion. Given two of them, the compositum of the two finite Galois extensions of $`\mathbb Q_\ell`$ is finite Galois, and its integer ring contains both. Since $`I`$ is finite, the finitely many eventual statements hold simultaneously beyond some coefficient ring. Fix one such $`O`$. For each $`i\in I`$ we obtain $`u_i\colon G\to\mathrm{Mat}_{r_i}(O)`$, $`\gamma_i\in G`$ and $`\beta_i\in\mathbb N\cup\{\infty\}`$ with the following properties.

- (B1) $`u_i`$ is an integral form of $`R_i`$.
- (B2) $`\lambda_O\bigl(\beta_i+\sum_\delta\mathrm{ord}_O\det(u_i(\delta)-1)\bigr)\le B_i:=10f|r_i|\mathrm{cr}`$, where the two summands are indexed by $`\delta=\sigma_w`$ and $`\delta=(\sigma_w^{\mathsf c})^{-1}`$, counted separately even if the elements coincide.
- (B3) $`u_i`$ is balanced for $`S`$ up to $`\beta_i`$, with relations the crystalline relations $`\mathrm{Rel}_f(u_i)`$, element $`\gamma_i`$ and exponent $`M`$.

**Step 4 (the twist theorem).** We apply [the anticyclotomic twist theorem](grh_exists_anticyclotomic_twist.md) with the following data:

- $`S\subseteq S_0:=\mathrm{Bad}`$, $`z=\sigma_w`$, the index set $`I`$, and $`n_i=r_i`$;
- $`\kappa,T`$ as in Step 2, $`O`$, $`\rho_i=u_i`$, $`\mathcal L_i=\mathrm{Rel}_f(u_i)`$, and $`\gamma_i,\beta_i,B_i,M`$;
- $`c=\eta=\mathrm{cr}`$, and $`m`$ the $`m`$-parameter of $`D`$.

The hypotheses hold for the following reasons.

- The [field](../definitions/grh_data_e.md) $`E`$ attached to $`D`$ is a CM number field. Its embedding in $`\Omega`$ is the [chosen embedding](../definitions/grh_to_cyclo_field.md) into $`\mathbb Q(\zeta_{N_1d})`$ followed by inclusion. To check the [primitive-root hypothesis](../definitions/grh_unram_cm_field.md), let $`s>0`$ be the tower exponent of $`D`$ and write $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$ [↗](../definitions/grh_data_n1.md). Since $`18480\mid N_0`$ and the exponent of $`3`$ is at least $`5`$, we have $`5040\mid 3\cdot18480=11\cdot5040\mid 3N_0\mid N_1`$. Also $`N_0>0`$ since $`N_0\mid 2(d+1)`$, so $`q=N_1/5040`$ is a positive integer. For these admissible parameters and exponent, the [chosen cyclotomic element](grh_is_primitive_root_zeta.md) $`\zeta\in E`$ has order $`N_1`$. Hence $`(\zeta^q)^k=1`$ exactly when $`N_1\mid qk`$, equivalently when $`5040\mid k`$. Thus $`\zeta^q`$ has order $`5040`$.

- If $`v\in L_\ell`$ then $`\ell\in\mathfrak p_v`$. If $`v\in\mathcal P`$ then some $`g_j\in\mathfrak p_v`$. In both cases $`\ell g_0g_1N\in\mathfrak p_v`$, with $`N`$ the [chosen prime level](../definitions/grh_data_n_2.md) of $`D`$. Hence $`S\subseteq\mathrm{Bad}`$.
- $`\sigma_w\in\mathcal I_{A_w}`$, where $`A_w`$ lies over $`w`$ and $`w\in\mathcal P\setminus L_\ell\subseteq\mathrm{Bad}\setminus L_\ell`$.
- Balancedness is (B3), and the family property comes from Step 2.
- $`B_i<\infty`$, and the inequality on $`B_i`$ is (B2).
- $`v_\ell^+(\mu_{k,t}(\sigma_w)-1)\le\mathrm{cr}`$ is (F1).
- $`\eta=\mathrm{cr}\ge2^{-\ell}>0`$.

We obtain a finite set $`Q`$ of finite places and a monoid homomorphism $`\psi\colon G\to\overline{\mathbb Q}_\ell`$ such that the following hold for every $`d`$ with $`1\le d\le m`$:

- (T1) $`v_\ell^+(\mathrm{val}_k(Q,\psi^d))\le v_\ell^+(\mathrm{val}_k(\varnothing,1))+9\mathrm{cr}`$ for all $`k\in\kappa`$.
- (T2) $`\psi^d`$ is an [auxiliary twist](../definitions/grh_is_aux_twist.md) for $`(\mathrm{Bad},Q)`$ with bound $`\mathrm{cr}`$. In particular $`Q`$ is auxiliary for $`\mathrm{Bad}`$, and $`\psi^d`$ comes from $`U(1)`$ relative to $`(L_\ell,Q)`$.
- (T3) For every $`i`$ and every sufficiently large coefficient ring $`O'`$, there are an inclusion $`e\colon O\subseteq O'`$ and a monoid homomorphism $`\psi'\colon G\to O'`$ with image $`\psi^d`$ in $`\overline{\mathbb Q}_\ell`$ such that

  $`\displaystyle \lambda_{O'}\Bigl(\mathrm{length}_{O'}\mathrm{Sel}\bigl(\rho',\ S\cup Q\cup\overline Q,\ e(\mathrm{Rel}_f(u_i)\cup\{\delta_{\gamma_i}\}),\ O'/\ell^MO'\bigr)\Bigr)\le B_i+\mathrm{cr},`$

  where $`\rho'(g)=\psi'(g)e(u_i(g))`$.

**Step 5 (four local facts).** Let $`X`$ be a finite set of finite places and let $`\chi\colon G\to\overline{\mathbb Q}_\ell`$ be a monoid homomorphism coming from $`U(1)`$ relative to $`(L_\ell,X)`$, with idele character $`\eta`$.

*Claim 2 (unramified off $`X\cup\overline X`$).* Let $`v\notin X\cup\overline X`$, let $`A`$ lie over $`v`$, and let $`g\in\mathcal I_A`$. Then $`\chi(g)=1`$.

*Proof.* Since $`\mathcal I_A`$ is a group, $`g^{-1}`$ stabilizes $`A`$ and acts trivially on its residue field, that is, $`g^{-1}a\equiv a^{1}\pmod{\mathfrak m_A}`$. By [the existence of local Artin preimages](grh_exists_local_artin_eq.md) with $`q=1=q_v^0`$ and $`n=0`$, there is $`x\in E_v^\times`$ with $`v(x)=1`$ and $`\mathrm{Art}_{E_v,A}(x)=[g]`$. By [the comparison of local Artin maps](grh_artin_at_eq_of_local_artin_eq.md), $`\mathrm{Art}_v(x)`$ is the class of $`g`$ in $`G^{\mathrm{ab}}`$. By [the Artin map on local ideles](grh_artin_map_loc_idele.md), $`\mathrm{Art}([x]_v)`$ is the class of $`g`$. Condition 3 of the definition of coming from $`U(1)`$ then gives $`\chi(g)=\eta([x]_v/[\bar x]_{\bar v})`$.

Both $`a=[x]_v`$ and $`a'=[\bar x]_{\bar v}`$ have all components units. Let $`u\in X\setminus D_\ell`$. Then $`u\ne v`$ and $`u\ne\bar v`$, since $`v\notin X`$ and $`\bar v\notin X`$. So the components of $`a`$ and $`a'`$ at $`u`$ equal $`1`$, and $`v_u(1-1)=0<1`$. Condition 2 gives $`\eta(a)=\eta(a')=1`$. Since $`\eta(a/a')\eta(a')=\eta(a)`$, we get $`\chi(g)=1`$. $`\square`$

*Claim 3 (trivial on decomposition groups above $`\ell`$).* Let $`v\in L_\ell`$ and let $`A_v`$ be the chosen place of $`\Omega`$ above $`v`$. Then $`\chi(g)=1`$ for all $`g\in\mathcal D_{A_v}`$.

*Proof.* The map $`\chi`$ is locally constant and $`G`$ is compact, so $`\chi(G)`$ is finite. As $`G`$ is a group, $`\chi(G)`$ is a finite subgroup of $`\overline{\mathbb Q}_\ell^\times`$, hence cyclic, of some order $`N`$. Fix an injective homomorphism $`j\colon\chi(G)\to\mathbb Q/\mathbb Z`$ onto $`\frac1N\mathbb Z/\mathbb Z`$. Then $`\varphi=j\circ\chi\colon G\to\mathbb Q/\mathbb Z`$ is a continuous character, and by [the range of local Artin maps under characters](grh_range_abelian_lift_artin_at.md), $`\varphi(\mathcal D_{A_v})=\varphi^{\mathrm{ab}}(\mathrm{Art}_v(E_v^\times))`$.

Let $`x\in E_v^\times`$. By [the Artin map on local ideles](grh_artin_map_loc_idele.md), $`\mathrm{Art}_v(x)=\mathrm{Art}([x]_v)`$, and this is the class of some $`g\in G`$. So $`\varphi^{\mathrm{ab}}(\mathrm{Art}_v(x))=j(\chi(g))`$ with $`\chi(g)=\eta([x]_v/[\bar x]_{\bar v})`$. Both $`v`$ and $`\bar v`$ lie in $`D_\ell`$. So $`[x]_v`$ and $`[\bar x]_{\bar v}`$ have component $`1`$ at every place outside $`D_\ell`$, and in particular at every $`u\in X\setminus D_\ell`$. Condition 2 gives $`\eta([x]_v)=\eta([\bar x]_{\bar v})=1`$, so $`\chi(g)=1`$. Hence $`\varphi(\mathcal D_{A_v})=0`$, and since $`j`$ is injective, $`\chi=1`$ on $`\mathcal D_{A_v}`$. $`\square`$

*Claim 4 (cyclotomic character on inertia away from $`\ell`$).* Let $`v\notin L_\ell`$, let $`A`$ lie over $`v`$, and let $`g\in\mathcal I_A`$. Then $`\chi_\ell(g)=1`$.

*Proof.* Let $`p`$ be the rational prime below $`v`$. Then $`p\ne\ell`$, because $`\ell\notin\mathfrak p_v`$. Let $`k\ge1`$ and $`F=\mathbb Q(\mu_{\ell^k})\subseteq\Omega`$. By [unramifiedness of cyclotomic fields away from the level](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_unramified_away_from_n.md), $`p`$ is unramified in $`F`$. So the inertia group in $`\mathrm{Gal}(F/\mathbb Q)`$ of the valuation ring $`A\cap F`$, which lies over $`p`$, is trivial. The restriction of $`g`$ to $`F`$ stabilizes $`A\cap F`$ and acts trivially on its residue field, so it lies in that inertia group. Hence $`g`$ fixes $`\mu_{\ell^k}`$ for every $`k`$, and $`\chi_\ell(g)=1`$. $`\square`$

*Claim 5 (inverse avatars and powers).* Let $`\tau_0`$ be a [weight-zero tame character](../definitions/grh_data_tame_char.md) with automorphic character $`\mu_0`$, set of places $`Q_0`$ and tame part $`(\psi_{0,u})_u`$. For $`n\in\mathbb N`$, let $`\tau_0^n`$ be the tame character with data $`(\mu_0^n,Q_0,(\psi_{0,u}^n)_u)`$. It is a tame character because the weight condition is stable under powers and the other conditions are inherited, exactly as in the definition of the $`n`$th [power twist](../definitions/grh_m_fold_twist_pow_twist.md). Write $`\theta_{\tau_0}`$ for the finite part of the base change $`t\mapsto\mu_0^{-1}(t/\bar t)`$. Then the following hold.

- For $`g\in G`$ and a finite idele $`x`$ with $`\mathrm{Art}(x)`$ equal to the class of $`g`$, we have $`\psi_{\tau_0}(g)=\iota_\ell(\theta_{\tau_0}(x))`$.
- $`\psi_{\tau_0^n}=\psi_{\tau_0}^n`$.

*Proof.* The first statement is item 3 of the definition of the [inverse avatar](../definitions/grh_inv_avatar.md), with infinity type $`0`$. Base change and passage to the finite part are multiplicative in the character, and $`(\mu_0^n)^{-1}=(\mu_0^{-1})^n`$, so $`\theta_{\tau_0^n}=\theta_{\tau_0}^n`$ pointwise. Given $`g`$, choose $`x`$ with $`\mathrm{Art}(x)`$ the class of $`g`$; this is possible by [surjectivity of the Artin map](grh_artin_map_surjective_2.md). Then $`\psi_{\tau_0^n}(g)=\iota_\ell(\theta_{\tau_0}(x))^n=\psi_{\tau_0}(g)^n`$. $`\square`$

**Step 6 (the $`m`$-fold twist).** By (T2) at $`d=1`$ (recall $`1\le m`$), $`Q`$ is auxiliary for $`\mathrm{Bad}`$ and $`\psi`$ comes from $`U(1)`$ relative to $`(L_\ell,Q)`$. By [realization as an inverse avatar](grh_exists_tame_char_inv_avatar_eq.md), there is a weight-zero tame character $`\tau_0=(\mu_0,Q,(\psi_{0,u})_u)`$ with $`Q_{\tau_0}=Q`$ and $`\psi_{\tau_0}=\psi`$. By Claim 5, $`\psi_{\tau_0^n}=\psi^n`$ for all $`n`$.

*Claim 6.* For $`1\le n\le m`$ and $`w'\in Q`$, we have $`\psi_{0,w'}^n\ne1`$.

*Proof.* Suppose $`\psi_{0,w'}^n=1`$. By (T2) at $`d=n`$, there is $`\sigma\colon Q\to G`$ with two properties. First, for every $`P\in Q`$ some valuation subring $`B_P`$ lying over $`P`$ has chosen tame generator $`\sigma(P)\in\mathcal I_{B_P}`$ (the [new-places condition](../definitions/grh_is_new_places.md)). Second, $`\sum_{P\in Q}v_\ell^+(\psi^n(\sigma(P))-1)\le\mathrm{cr}`$.

Put $`g=\sigma(w')\in\mathcal I_{B_{w'}}`$. As in the first paragraph of the proof of Claim 2, there is $`x\in E_{w'}^\times`$ with $`w'(x)=1`$ and $`\mathrm{Art}([x]_{w'})`$ equal to the class of $`g`$. By Claim 5, $`\psi^n(g)=\psi_{\tau_0^n}(g)=\iota_\ell(\theta_{\tau_0^n}([x]_{w'}))`$. Here $`\theta_{\tau_0^n}=\chi_f^{-1}`$, where $`\chi_f`$ is the finite part of the base change $`t\mapsto\mu_0^n(t/\bar t)`$. The character $`\mu_0^n`$ [has weight](../definitions/grh_has_weight.md) $`0`$ with tame part $`(\psi_{0,u}^n)_u`$. Moreover $`\psi_{0,w'}^n=1`$ by assumption, and $`\psi_{0,\bar w'}^n=1`$ because $`\bar w'\notin Q`$ (a tame-character condition) and $`\psi_{0,u}=1`$ for $`u\notin Q`$. So [unramifiedness of the base change](grh_char_unramified_at.md) gives $`\chi_f([x]_{w'})=1`$. Hence $`\psi^n(g)=1`$, and the summand at $`w'`$ equals $`v_\ell^+(0)=\infty`$. All summands are nonnegative, so $`\infty\le\mathrm{cr}<\infty`$, a contradiction. $`\square`$

By Claim 6 with $`n=1`$, $`\psi_{0,u}\ne1`$ for $`u\in Q`$, while $`\psi_{0,u}=1`$ for $`u\notin Q`$. So $`\tau_0`$, together with its tame-character conditions, is a [twist](../definitions/grh_data_twist.md). With Claim 6 for all $`1\le n\le m`$, it is an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md); call it $`\tau`$. Fix $`n`$ in the [index set for the lifts](../definitions/grh_lift_index.md) and put $`\vartheta=\tau^n`$. Its tame-character data are $`(\mu_0^n,Q,(\psi_{0,u}^n)_u)`$, that is, those of $`\tau_0^n`$. Hence
```math
Q_\vartheta=Q,\qquad \psi_\vartheta=\psi_{\tau_0^n}=\psi^n .
```

**Step 7 (conclusions 1 and 2).** Conclusion 1 is (T2) at $`d=n`$.

For conclusion 2, fix $`i\in I`$. By condition 4 of (B3), $`\gamma_i\in\mathcal I_A`$ for some $`A`$ lying over a place $`v\in S\setminus L_\ell`$, and there is $`s\in O`$ with $`u_i(\gamma_i)=s\cdot1`$ and $`s-1\in O^\times`$. Let $`y`$ be the image of $`s`$ in the valuation ring of $`\overline{\mathbb Q}_\ell`$; it lies there since $`\lVert s\rVert\le1`$. We check that the [normalized Selmer length](../definitions/grh_selmer_length_le.md) of $`(\psi_\vartheta,R_i)`$ is bounded at $`(Q,M,\gamma_i,y)`$.

Take $`O'`$ large enough for (T3) at $`d=n`$, with $`e`$ and $`\psi'`$ as there. Put $`u'=e\circ u_i\colon G\to\mathrm{Mat}_{r_i}(O')`$ and $`y'=e(s)`$, so that $`\rho'(g)=\psi'(g)u'(g)`$. The required properties hold as follows.

- $`y'`$ has image $`y`$.
- $`u'`$ is an integral form of $`R_i`$ with the same conjugating matrix as $`u_i`$ in (B1), because $`e`$ is the inclusion.
- $`\psi'`$ has image $`\psi^n=\psi_\vartheta`$.
- $`v\notin Q\cup\overline Q`$. Indeed, $`v\in S\subseteq\mathrm{Bad}`$, every $`P\in Q`$ satisfies $`P\notin\mathrm{Bad}`$ and $`\bar P\notin\mathrm{Bad}`$, and $`v=\bar P`$ would put $`\bar P`$ in $`\mathrm{Bad}`$. So Claim 2 (with $`X=Q`$, $`\chi=\psi^n`$) gives $`\psi^n(\gamma_i)=1`$. Since $`O'\to\overline{\mathbb Q}_\ell`$ is injective, $`\psi'(\gamma_i)=1`$, and therefore $`\rho'(\gamma_i)=e(s)\cdot1=y'\cdot1`$.
- $`y'-1=e(s-1)`$ is a unit of $`O'`$.
- $`\chi_\ell(\gamma_i)=1`$ by Claim 4, since $`v\notin L_\ell`$.

It remains to bound the length. Let $`\mathrm{Sel}_1`$ be the [Selmer module](../definitions/grh_selmer_module.md) of $`\rho'`$ for the places $`L_\ell\cup\mathcal P\cup Q\cup\overline Q`$, the [crystalline relations](../definitions/grh_crys_rels.md) $`\mathrm{Rel}_f(\rho')`$ and $`O'/\ell^MO'`$, intersected with $`\{c:c(\gamma_i)=0\}`$. Let $`\mathrm{Sel}_2`$ be the module in (T3). The two place sets coincide: both equal $`S\cup Q\cup\overline Q`$. We show $`\mathrm{Sel}_1\subseteq\mathrm{Sel}_2`$.

Let $`c\in\mathrm{Sel}_1`$. Then $`c`$ is locally constant, is a cocycle for $`\rho'`$, and vanishes on the inertia groups above places outside $`S\cup Q\cup\overline Q`$. Two kinds of relation remain to be checked.

- For $`e(\delta_{\gamma_i})=\delta_{\gamma_i}`$, the evaluation is $`c(\gamma_i)=0`$.
- For $`f\in\mathrm{Rel}_f(u_i)`$, $`f`$ is the zero extension of some finitely supported $`a\colon\mathcal D_{A_v}\to\mathrm{Mat}_{r_i}(O)`$, with $`v\in L_\ell`$ and $`A_v`$ the chosen place, that annihilates every $`z\in Z^1_f(\mathcal D_{A_v},u_i)`$. By Claim 7 below, $`e(a)`$ annihilates every element of $`Z^1_f(\mathcal D_{A_v},\rho')`$. So $`e(f)`$, the zero extension of $`e(a)`$, lies in $`\mathrm{Rel}_f(\rho')`$, and $`c`$ [obeys](../definitions/grh_obeying.md) it.

Hence $`c\in\mathrm{Sel}_2`$.

*Claim 7.* In this situation, $`\sum_{d}e(a(d))\,z'(d)=0`$ in $`O'^{\,r_i}`$ for every $`z'\in Z^1_f(\mathcal D_{A_v},\rho')`$.

*Proof.* By Claim 3 (with $`X=Q`$, $`\chi=\psi^n`$), $`\psi^n=1`$ on $`\mathcal D_{A_v}`$. So $`\psi'=1`$ there, and $`\rho'(d)=e(u_i(d))`$ for $`d\in\mathcal D_{A_v}`$.

Let $`\lambda\colon O'\to O`$ be $`O`$-linear, and let $`\lambda^{r}\colon O'^{\,r_i}\to O^{r_i}`$ act componentwise. For a matrix $`b`$ over $`O`$ and $`x\in O'^{\,r_i}`$, $`O`$-linearity gives $`\lambda^r(e(b)x)=b\,\lambda^r(x)`$. In particular $`\lambda^r`$ is $`\mathbb Z_\ell`$-linear and intertwines $`\rho'|_{\mathcal D_{A_v}}`$ with $`u_i|_{\mathcal D_{A_v}}`$.

Let $`y_0\in B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}O'^{\,r_i}`$ be a witness for $`z'`$, so that $`1\otimes z'(d)=(j_v(d)\otimes\rho'(d))y_0-y_0`$ ([crystalline cocycles](../definitions/grh_crys_cocycles.md)). Applying $`\mathrm{id}\otimes\lambda^r`$ and using the intertwining shows that $`(\mathrm{id}\otimes\lambda^r)(y_0)`$ is a witness for $`\lambda^r\circ z'`$. Hence $`\lambda^r\circ z'\in Z^1_f(\mathcal D_{A_v},u_i)`$, and
```math
\lambda^r\Bigl(\sum_d e(a(d))z'(d)\Bigr)=\sum_d a(d)\,\lambda^r(z'(d))=0 .
```

Now $`O'`$ is finite over $`\mathbb Z_\ell`$, hence a finitely generated $`O`$-module, and it is torsion-free over the [discrete valuation ring](../definitions/grh_dvr.md) $`O`$. So $`O'`$ is free over $`O`$, since a finitely generated torsion-free module over a principal ideal domain is free (Lang, *Algebra*, Ch. III, §7, Theorem 7.3). The coordinate functionals of a basis therefore detect zero, and the sum vanishes. $`\square`$

Since $`\mathrm{Sel}_1\subseteq\mathrm{Sel}_2`$ are $`O'`$-submodules, $`\mathrm{length}_{O'}\mathrm{Sel}_1\le\mathrm{length}_{O'}\mathrm{Sel}_2`$. The map $`\lambda_{O'}`$ is monotone (multiplication by $`v_\ell(\varpi_{O'})\ge0`$, and $`\infty\mapsto\infty`$). By (T3),
```math
v_\ell(\varpi_{O'})\mathrm{length}_{O'}\mathrm{Sel}_1\le B_i+\mathrm{cr}=10f|r_i|\mathrm{cr}+\mathrm{cr}.
```
This holds for all sufficiently large $`O'`$, which proves conclusion 2 with $`\gamma=\gamma_i`$ and $`y`$.

**Step 8 (conclusion 3).** Let $`p`$ be a ramified pair and $`\varsigma\in\{\pm1\}`$, and put $`k=(p,\varsigma)\in\kappa`$. The twist $`\vartheta`$ has $`Q_\vartheta=Q`$, which is auxiliary for $`\mathrm{Bad}`$, and $`\psi_\vartheta=\psi^n`$. By (T1) at $`d=n`$,
```math
v_\ell^+\bigl(\mathrm{val}_k(Q_\vartheta,\psi_\vartheta)\bigr)\le9\mathrm{cr}+v_\ell^+\bigl(\mathrm{val}_k(\varnothing,1)\bigr).
```
So (F2) with $`c=9\mathrm{cr}\ge0`$ gives $`v_\ell^+(\iota_\ell(\rho_p(\vartheta,\varsigma)))\le9\mathrm{cr}<\infty`$. For $`a:=\iota_\ell(\rho_p(\vartheta,\varsigma))`$, the [valuation-to-norm comparison](grh_ell_val_le_iff.md) with the finite nonnegative bound $`9\mathrm{cr}`$ gives $`\lVert a\rVert_\ell\ge\ell^{-9\mathrm{cr}}>0`$. Thus $`a\ne0`$ and $`\rho_p(\vartheta,\varsigma)\ne0`$. Since $`\iota_\ell`$ is a field isomorphism, $`\iota_\ell(\rho_p(\vartheta,\varsigma)^{-1})=a^{-1}`$, and
```math
\bigl|a^{-1}\bigr|_\ell=\lVert a\rVert_\ell^{-1}\le\ell^{9\mathrm{cr}}=\exp\bigl(9\mathrm{cr}_\ell\log\ell\bigr).
```
This is conclusion 3, which completes the proof. $`\blacksquare`$

## Formalization

```lean
lemma exists_mFoldTwist_selmerLengthLe {P} (D : Data P) ℓ [ThePrime ℓ] (ι : PadicIso ℓ) {I : Type}
    [Finite I] {r : I → Type} [∀ i, Fintype (r i)] {R : ∀ i, _ →* GL (r i)
    _} (h : ∀ i, ∃ t J, IsRow D t J (R i)) M : ∃ τ : D.MFoldTwist, ∀ n, let ϑ := τ.powTwist n
  IsAuxTwist (badPlaces D ℓ) ϑ.Q ϑ.invAvatar (crudeUnit ℓ D) ∧
    (∀ i, ∃ γ y, SelmerLengthLe ϑ.invAvatar (R i) ϑ.Q M γ y) ∧
    ∀ (p : D.Pair) s, p.IsRamified → ‖ιℓ (p.ratio ϑ s)⁻¹‖ ≤ exp (9 * crudeUnit ℓ D * log ℓ) :=
```
