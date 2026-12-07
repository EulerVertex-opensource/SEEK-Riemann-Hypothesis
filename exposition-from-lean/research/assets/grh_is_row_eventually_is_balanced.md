---
type: lemma
title: "A row has balanced integral forms over all large coefficient rings"
status: draft
source:
  kind: note
depends_on: [grh_eventually_exists_is_lattice_in, grh_in_class_of_is_lattice_in, grh_crys_cocycles_finrank_eq, grh_exists_is_hodge_tate_frame, grh_complex_emb_of_eq_iff, grh_index_eq_card_range, grh_sum_complex_emb_of_le, grh_tame_inertia, grh_card_chosen_place, grh_is_chosen_star_iff, grh_g_pow_sub_one_dvd_chosen_group_order, grh_comp_mem_obeying, lib_decomposition_inertia_algebraic_closure, lib_valuation_ring_elementary_divisor, lib_tate_cp_galois_invariants, grh_is_primitive_root_zeta]
uses_definitions: [grh_parameters_2, grh_data_2, grh_the_prime, grh_padic_iso, grh_is_row_2, grh_is_chosen, grh_places_above_g, grh_tame_generator, grh_id_or_conj_inv, grh_conj_gal_2, grh_coeff_ring, grh_norm_length, grh_crude_unit, grh_data_f, grh_crys_rels, grh_obeying, grh_selmer_module, grh_is_row_type, grh_is_column, grh_is_conj_self_dual, grh_is_good_at, grh_is_finite_type_at, grh_has_jumps_at, grh_place_over, grh_coeff_emb, grh_ell_val, grh_chosen_group_order, grh_zf_at, grh_crys_cocycles, grh_relations_on, grh_hodge_tate_maps, grh_jump, grh_has_jumps, grh_in_class, grh_induces_place, grh_is_pot_crys, grh_data_e, grh_parameters_n1, grh_stably_unram, grh_to_cyclo_field, grh_unram_cm_field, grh_is_lattice_in]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsRow.eventually_isBalanced"
  module: "New.Selmer.RowBalanced"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RowBalanced.lean"
  lines: "124-175"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P`$, with CM field $`E`$ having $`f`$ [infinite places](../definitions/grh_data_f.md), and put $`G=\mathrm{Gal}(\Omega/E)`$. Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) with its [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$, and let $`\mathrm{cr}_\ell`$ be the [crude unit](../definitions/grh_crude_unit.md).

**Balanced representations.** Let $`O`$ be a [coefficient ring](../definitions/grh_coeff_ring.md) for $`\ell`$, $`n`$ a finite index set, $`S`$ a finite set of finite places of $`E`$, $`\rho\colon G\to\mathrm{Mat}_n(O)`$ a monoid homomorphism, $`\mathcal L`$ a set of finitely supported functions $`G\to\mathrm{Mat}_n(O)`$, $`\gamma\in G`$, $`\beta\in\mathbb N\cup\{\infty\}`$ and $`M\in\mathbb N`$. Write $`g^{\mathsf c}`$ for the [conjugate](../definitions/grh_conj_gal_2.md) of $`g\in G`$ by the chosen complex conjugation, $`I_A`$ and $`D_A`$ for the inertia and decomposition groups in $`G`$ of a valuation subring $`A`$ of $`\Omega`$, $`\chi_O\colon G\to O^\times`$ for the $`\ell`$-adic cyclotomic character followed by $`\mathbb Z_\ell^\times\to O^\times`$, $`\mathrm{ord}_O\colon O\to\mathbb N\cup\{\infty\}`$ for the normalized additive valuation of $`O`$ ($`\mathrm{ord}_O(0)=\infty`$), and $`\mathrm{length}_O`$ for the length of $`O`$-modules in $`\mathbb N\cup\{\infty\}`$. For $`a\in O`$ and a valuation subring $`A`$ of $`\Omega`$ over a finite place, let $`Z_A(a)`$ be the $`O`$-module of restrictions to $`D_A`$ of the elements of the [Selmer module](../definitions/grh_selmer_module.md) of $`\rho`$ with respect to the set of all finite places, the relations $`\mathcal L`$ and the coefficient module $`O/aO`$; that is, of the locally constant functions $`c\colon G\to(O/aO)^n`$ with $`c(gh)=c(g)+\rho(g)c(h)`$ that [obey](../definitions/grh_obeying.md) every relation in $`\mathcal L`$. We say that $`\rho`$ is *balanced for $`S`$ up to $`\beta`$&#8203;*, with relations $`\mathcal L`$, element $`\gamma`$ and exponent $`M`$, if:

1. the reduction of $`\rho`$ modulo $`\ell^M`$, $`g\mapsto\rho(g)\bmod\ell^MO`$, is locally constant on $`G`$;
2. $`\rho(g)=1`$ for every $`g\in I_A`$, for every valuation subring $`A`$ of $`\Omega`$ lying over a finite place outside $`S`$;
3. the $`O`$-linear span of $`\rho(G)`$ is $`\mathrm{Mat}_n(O)`$;
4. $`\gamma\in I_A`$ for some $`A`$ lying over a place of $`S`$ not dividing $`\ell`$, and there is $`s\in O`$ with $`\rho\bigl((\gamma^{\mathsf c})^{-1}\bigr)=s\cdot1`$, $`\rho(\gamma)=s\cdot1`$, and $`s+1`$, $`s-1`$ units of $`O`$;
5. $`4|n|+2`$ is smaller than the cardinality of the residue field of $`O`$;
6. for every $`a\in O`$ and every $`b\in(O/aO)^n`$, the coboundary $`g\mapsto\rho(g)b-b`$ obeys every relation in $`\mathcal L`$;
7. there are $`g\in G`$ and $`\alpha,\alpha'\in O`$ with $`\rho(g)=\alpha\cdot1`$ and $`\rho\bigl((g^{\mathsf c})^{-1}\bigr)=\alpha'\cdot1`$ such that for every $`a\in O`$ dividing $`\ell^M`$,

   $`\displaystyle \sum_{v\in S}\ \inf_{A\text{ over }v}\mathrm{length}_O Z_A(a)\;+\;|n|\cdot\mathrm{ord}_O\bigl(\alpha-\chi_O(g^{\mathsf c})\,\alpha'\bigr)\;\le\;(|S|+f)\cdot\mathrm{length}_O\bigl((O/aO)^n\bigr)+\beta`$

   in $`\mathbb N\cup\{\infty\}`$, the infimum running over the valuation subrings $`A`$ of $`\Omega`$ lying over $`v`$.

**Claim.** Let $`n`$ be a finite index set, $`t_0\in\mathbb N`$, $`J`$ a family of multisets of integers indexed by the complex embeddings of $`E`$, and $`R\colon G\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ a homomorphism satisfying the [row conditions](../definitions/grh_is_row_2.md) for $`t_0`$ and $`J`$. Let $`w`$ be a [chosen](../definitions/grh_is_chosen.md) finite place of $`E`$ that lies in the set $`\mathcal P_{g_0g_1}`$ of [places above](../definitions/grh_places_above_g.md) $`g_0`$ or $`g_1`$ and does not divide $`\ell`$, and let $`\sigma_w`$ be the [chosen tame inertia generator](../definitions/grh_tame_generator.md) at the chosen place of $`\Omega`$ above $`w`$. Let $`M\in\mathbb N`$ and let $`S`$ be the finite set of finite places of $`E`$ that divide $`\ell`$ or lie in $`\mathcal P_{g_0g_1}`$. Then for every sufficiently large coefficient ring $`O`$ there are a monoid homomorphism $`u\colon G\to\mathrm{Mat}_n(O)`$, an element $`\gamma\in G`$ and $`\beta\in\mathbb N\cup\{\infty\}`$ such that:

- $`u`$ is an integral form of $`R`$: there is $`A\in\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ with $`A^{-1}R(g)A`$ equal to the image of $`u(g)`$ in $`\mathrm{Mat}_n(\overline{\mathbb Q}_\ell)`$ for every $`g\in G`$;
- with $`\lambda_O`$ the [normalized length](../definitions/grh_norm_length.md) and $`\delta`$ running over the two elements $`\sigma_w`$ and $`(\sigma_w^{\mathsf c})^{-1}`$ (the [identity-or-conjugate-inverse](../definitions/grh_id_or_conj_inv.md) of $`\sigma_w`$),

  $`\displaystyle \lambda_O\Bigl(\beta+\sum_{\delta}\mathrm{ord}_O\det\bigl(u(\delta)-1\bigr)\Bigr)\le 10\,f\,|n|\,\mathrm{cr}_\ell;`$

- $`u`$ is balanced for $`S`$ up to $`\beta`$, with relations the [crystalline relations](../definitions/grh_crys_rels.md) $`\mathrm{Rel}_f(u)`$, element $`\gamma`$ and exponent $`M`$.

## Proof

Notation used throughout:

- $`G=\mathrm{Gal}(\Omega/E)`$, $`\varrho=|n|`$, and $`t_0^-=\max(t_0-1,0)`$.
- $`S_\ell`$ is the set of finite places dividing $`\ell`$, and $`S'=\mathcal P_{g_0g_1}\setminus S_\ell`$. So $`S=S_\ell\sqcup S'`$ is a disjoint union.
- For a finite place $`v`$, $`A_v`$ is the [chosen valuation subring](../definitions/grh_place_over.md) of $`\Omega`$ above $`v`$, and $`D_v,I_v`$ are its decomposition and inertia groups. For any valuation subring $`A`$, $`|\cdot|_A`$ is its multiplicative valuation.
- $`\chi`$ is the $`\ell`$-adic cyclotomic character, with values in $`\mathbb Z_\ell^\times`$, viewed in $`O^\times`$ or $`\overline{\mathbb Q}_\ell^\times`$ as needed. It is characterized by $`g(\zeta)=\zeta^{\chi(g)\bmod\ell^k}`$ for every $`\zeta\in\Omega`$ with $`\zeta^{\ell^k}=1`$. So $`\chi_O`$ in the statement is $`\chi`$ read in $`O^\times`$, and the [inverse character](../definitions/grh_is_conj_self_dual.md) is $`\chi^{-1}`$.
- To avoid a clash with the integral form $`u`$, Hodge–Tate weights are written $`k`$.

**Step 0 (standing facts).**

(a) *Places.* Let $`A`$ be a valuation subring of $`\Omega`$ lying over a finite place $`v`$, and let $`N\in\mathbb N`$. Since $`A\supseteq\mathbb Z`$, $`|N|_A\le1`$. By the definition of lying over, $`|N|_A<1`$ if and only if $`N\in\mathfrak p_v`$. Hence $`|N|_A=1`$ if and only if $`N\notin\mathfrak p_v`$. In particular $`|\ell|_A=1`$ if and only if $`v\notin S_\ell`$, and then $`|N\ell^M|_A=1`$ whenever $`|N|_A=1`$.

(b) *Units and valuations in $`O`$.* $`O=\{x\in K_O:\|x\|\le1\}`$ for a finite Galois extension $`K_O/\mathbb Q_\ell`$, so $`O`$ is a complete discrete valuation ring. An element $`x\in O`$ is a unit if and only if $`\|x\|=1`$: if $`\|x\|=1`$, then $`x^{-1}\in K_O`$ has norm $`1`$. Let $`\varpi`$ be the irreducible element used in the [normalized length](../definitions/grh_norm_length.md), and put $`c_O=-\log_\ell\|\varpi\|>0`$. Every nonzero $`x\in O`$ is $`x=\varepsilon\varpi^{\mathrm{ord}_O x}`$ with $`\varepsilon`$ a unit, so $`-\log_\ell\|x\|=\mathrm{ord}_O(x)c_O`$. Hence for all $`x\in O`$, with both sides $`\infty`$ at $`x=0`$,
```math
\lambda_O(\mathrm{ord}_Ox)=v_\ell^+(x),
```
where $`v_\ell^+`$ is the [truncated valuation](../definitions/grh_ell_val.md). The map $`\lambda_O`$ is additive and monotone on $`\mathbb N\cup\{\infty\}`$. For $`x,y\in O`$ we have $`v_\ell^+(xy)=v_\ell^+(x)+v_\ell^+(y)`$, and $`v_\ell^+(\varepsilon x)=v_\ell^+(x)`$ when $`\|\varepsilon\|=1`$. For a positive integer $`N`$, $`v_\ell^+(N)=v_\ell(N)`$ is the exponent of $`\ell`$ in $`N`$. Finally, $`\mathrm{length}_O(O/xO)=\mathrm{ord}_Ox`$.

(c) *Integral forms.* Let $`u\colon G\to\mathrm{Mat}_n(O)`$ be a monoid homomorphism and $`P\in\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ with $`P^{-1}R(g)P=\iota(u(g))`$ for all $`g`$, where $`\iota`$ is the inclusion $`O\subset\overline{\mathbb Q}_\ell`$ applied entrywise. Put $`F(X)=P\iota(X)P^{-1}`$. Then $`F`$ is an injective $`O`$-algebra map $`\mathrm{Mat}_n(O)\to\mathrm{Mat}_n(\overline{\mathbb Q}_\ell)`$, and $`F(u(g))=R(g)`$, $`\det F(X)=\det X`$, $`\mathrm{tr}F(X)=\mathrm{tr}X`$. Consequences:
- (c1) $`R(g)=1`$ implies $`u(g)=1`$.
- (c2) If $`u(g)=y\cdot1`$ with $`y\in O`$, then $`R(g)=y\cdot1`$. If $`R(g)=y\cdot1`$ with $`y\in\overline{\mathbb Q}_\ell`$, then $`\iota(u(g))=y\cdot1`$, so $`y=u(g)_{ii}\in O`$ for any $`i\in n`$, and $`u(g)=y\cdot1`$.
- (c3) $`\mathrm{tr}u(g)=\mathrm{tr}R(g)`$, and $`\det(u(\delta)-1)=\det(R(\delta)-1)`$ in $`\overline{\mathbb Q}_\ell`$.
- (c4) Each $`u(g)`$ is invertible in $`\mathrm{Mat}_n(O)`$, since $`u(g)u(g^{-1})=u(1)=1`$.
- (c5) If $`R`$ is continuous, then $`u`$ is continuous for the $`\ell`$-adic topology of $`O`$, since its entries are entries of $`P^{-1}R(g)P`$.

(d) *Cyclotomic character.*
- (d1) $`\chi(g^{\mathsf c})=\chi(g)`$. For each $`k\ge 1`$, choose a primitive $`\ell^k`$-th root of unity $`\zeta\in\Omega`$ (of exact order $`\ell^k`$), and write $`\mathsf c(\zeta)=\zeta^{a}`$ with $`a\in\mathbb Z`$. Since $`\mathsf c^2=1`$, we have $`\zeta^{a^2}=\mathsf c^2(\zeta)=\zeta`$, whence $`a^2\equiv1\pmod{\ell^k}`$. Then $`g^{\mathsf c}(\zeta)=\mathsf c g\mathsf c(\zeta)=\zeta^{a^2\chi(g)}=\zeta^{\chi(g)}`$, so $`\chi(g^{\mathsf c})\equiv\chi(g)\pmod{\ell^k}`$ for every $`k\ge 1`$, and therefore $`\chi(g^{\mathsf c})=\chi(g)`$ in $`\mathbb Z_\ell^\times`$.
- (d2) If $`g\in I_A`$ with $`A`$ over a place $`v\notin S_\ell`$, then $`\chi(g)=1`$. Let $`\zeta_0`$ be a primitive $`\ell^k`$-th root of unity. Then $`\prod_{b=1}^{\ell^k-1}(1-\zeta_0^b)=\ell^k`$, which is the value at $`1`$ of $`(X^{\ell^k}-1)/(X-1)`$. Every factor lies in $`A`$, and $`\ell`$ is a unit of $`A`$ by (a), so each $`1-\zeta_0^b`$ with $`\ell^k\nmid b`$ is a unit of $`A`$. If $`g(\zeta)=\zeta^{m}\neq\zeta`$ for some $`\zeta=\zeta_0^{e}`$, then $`\zeta^m-\zeta=-\zeta(1-\zeta^{m-1})`$ is a unit of $`A`$. But $`g`$ acts trivially on the residue field, so $`\zeta^m-\zeta=g(\zeta)-\zeta`$ lies in the maximal ideal, a contradiction. Hence $`g`$ fixes all $`\ell`$-power roots of unity, and $`\chi(g)=1`$.

(e) *The field $`E`$.* For the exponent $`s`$ of $`D`$, the [attached CM field](../definitions/grh_data_e.md) is $`E=K(\zeta)`$, where $`K`$ is the parameter's imaginary quadratic field. The [chosen root](grh_is_primitive_root_zeta.md) has exact order $`N_1`$ for these parameters and this $`s`$. In the [factorization](../definitions/grh_parameters_n1.md) of $`N_1`$, $`N_1=N_0\,3^c2^s`$ with $`c\ge5`$. Since $`18480\mid N_0`$ and $`3\mid 3^c`$, we have $`11\cdot5040=55440=18480\cdot3\mid N_1`$. Thus $`\zeta^{N_1/5040}\in E`$ has exact order $`5040`$, so $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). The [chosen embedding](../definitions/grh_to_cyclo_field.md) into $`\mathbb Q(\zeta_{N_1d})\subseteq\Omega`$ gives $`E`$ the [embedded CM field structure](../definitions/grh_unram_cm_field.md) used for the crystalline relations and the sum over embeddings. Being totally imaginary, $`E`$ has $`\#\mathrm{Hom}(E,\mathbb C)=[E:\mathbb Q]=2f`$ embeddings, and $`f\ge1`$.

(f) *Chosen local charts.* For $`v\in S_\ell`$, the chosen local chart at $`v`$ is a pair $`(e_v,j_v)`$, with $`e_v\colon\Omega\to\overline{\mathbb Q}_\ell`$ and $`j_v\colon D_v\to G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$, that [induces](../definitions/grh_induces_place.md) $`A_v`$. In particular $`j_v`$ is an open embedding, and $`h\in j_v(D_v)`$ if and only if $`h`$ fixes $`e_v(E)`$ pointwise. The module $`Z^1_f(D_v,u)`$ [↗](../definitions/grh_zf_at.md), the jumps in [the local class lemma](grh_in_class_of_is_lattice_in.md) and the sets $`S_v`$ in [the sum over places above](grh_sum_complex_emb_of_le.md) $`\ell`$ are all formed with this chart. For $`g\in G_\ell`$ put $`c_v(g)=\iota_\ell^{-1}\circ g^{-1}\circ e_v|_E`$ and $`S_v=c_v(G_\ell)`$. For an embedding $`\sigma`$, let $`N(\sigma)=\#\{k\in J(\sigma):k<0\}`$, counted with multiplicity.

**Step 1 (choice of $`O`$ and $`u`$).** By row condition 4 there is a coefficient ring $`O_1`$ such that for every $`O\supseteq O_1`$ and every integral form $`u`$ of $`R`$ over $`O`$:
- the $`O`$-span of $`u(G)`$ is $`\mathrm{Mat}_n(O)`$;
- there are $`g`$, $`i\in\{0,1\}`$ and $`\alpha\in O`$ with $`\chi(g)=g_i^{\varrho}`$ and $`u(g)=\alpha\cdot1`$.

By row condition 1, $`R`$ is continuous. $`G`$ is compact, so [the existence of integral forms](grh_eventually_exists_is_lattice_in.md) gives $`O_0`$ such that every $`O\supseteq O_0`$ carries an integral form of $`R`$. The compositum of the fraction fields of $`O_0`$ and $`O_1`$ is finite Galois over $`\mathbb Q_\ell`$; let $`O_*`$ be its ring of integers.

Fix $`O\supseteq O_*`$. Fix an integral form $`u`$ over $`O`$, with matrix $`P`$ as in (c). Then:

(1.1) the $`O`$-span of $`u(G)`$ is $`\mathrm{Mat}_n(O)`$;

(1.2) there are $`g_\star\in G`$, $`i_\star\in\{0,1\}`$ and $`\alpha\in O`$ with $`\chi(g_\star)=g_{i_\star}^{\varrho}`$ in $`\mathbb Z_\ell`$ and $`u(g_\star)=\alpha\cdot1`$.

By the row type (row condition 2), $`1\le\varrho\le r`$ and $`t_0\le t`$, where $`t=5r`$ is the parameter of $`D`$. So $`n\ne\varnothing`$ and $`t\ge1`$.

**Step 2 (conjugates of scalar elements).** *Claim.* If $`h\in G`$ and $`y\in O`$ satisfy $`u(h)=y\cdot1`$, then $`y\in O^\times`$ and $`u((h^{\mathsf c})^{-1})=\chi(h)^{t_0^-}y\cdot1`$.

*Proof.* By (c4), $`\det u(h)=y^{\varrho}`$ is a unit, and $`\varrho\ge1`$, so $`y`$ is a unit. Let $`k\in G`$ and put $`q=k^{\mathsf c}h^{-1}`$. Conjugation by $`\mathsf c`$ is a group automorphism with $`(k^{\mathsf c})^{\mathsf c}=k`$, so $`q^{\mathsf c}=k(h^{\mathsf c})^{-1}`$ and $`q^{-1}=h(k^{\mathsf c})^{-1}`$. The trace identity of row condition 1 states $`\mathrm{tr}R(x^{\mathsf c})=\chi(x)^{-t_0^-}\mathrm{tr}R(x^{-1})`$.
- Applied to $`x=q`$, and using $`R(h)=y\cdot1`$ from (c2): $`\mathrm{tr}R(k(h^{\mathsf c})^{-1})=\chi(q)^{-t_0^-}\,y\,\mathrm{tr}R((k^{\mathsf c})^{-1})`$.
- Applied to $`x=k^{\mathsf c}`$: $`\mathrm{tr}R(k)=\chi(k^{\mathsf c})^{-t_0^-}\mathrm{tr}R((k^{\mathsf c})^{-1})`$.

Since $`\chi`$ is multiplicative with unit values, $`\chi(q)^{-1}\chi(k^{\mathsf c})=\chi(h)`$. Hence, using (c3) and the cyclicity of the trace,
```math
\mathrm{tr}\bigl(u((h^{\mathsf c})^{-1})\,u(k)\bigr)=\mathrm{tr}R(k(h^{\mathsf c})^{-1})=\chi(h)^{t_0^-}y\mathrm{tr}R(k)=\mathrm{tr}\bigl(\chi(h)^{t_0^-}y\cdot u(k)\bigr).
```
Let $`X=u((h^{\mathsf c})^{-1})-\chi(h)^{t_0^-}y\cdot1`$. Then $`\mathrm{tr}(Xu(k))=0`$ for all $`k`$. By linearity and (1.1), $`\mathrm{tr}(XY)=0`$ for every $`Y\in\mathrm{Mat}_n(O)`$. Taking $`Y`$ to be the elementary matrix $`E_{ji}`$ gives $`X_{ij}=0`$. So $`X=0`$. $`\square`$

Apply the claim to $`(g_\star,\alpha)`$. So $`\alpha\in O^\times`$ and $`u((g_\star^{\mathsf c})^{-1})=\alpha'\cdot1`$ with $`\alpha'=\chi(g_\star)^{t_0^-}\alpha`$.

**Step 3 (the element $`\gamma`$).** By row condition 5 there are $`\gamma\in I_A`$, for some $`A`$ lying over a place $`v_\gamma\in\mathcal P_{g_0g_1}\setminus S_\ell=S\setminus S_\ell`$, and $`s\in\overline{\mathbb Q}_\ell`$ with $`R(\gamma)=s\cdot1`$ and $`\|s^j-1\|=1`$ for $`1\le j\le4\varrho+2`$ (take $`a=0`$). By (c2), $`s\in O`$ and $`u(\gamma)=s\cdot1`$. By Step 2, $`s\in O^\times`$ and $`u((\gamma^{\mathsf c})^{-1})=\chi(\gamma)^{t_0^-}s\cdot1=s\cdot1`$, because $`\chi(\gamma)=1`$ by (d2). By (b), $`s^j-1\in O^\times`$ for $`1\le j\le4\varrho+2`$. Taking $`j=1`$, $`s-1`$ is a unit. Taking $`j=2\le4\varrho+2`$, $`(s-1)(s+1)`$ is a unit, so $`s+1`$ is a unit.

**Step 4 (balance conditions 1 to 6).** We take $`\rho=u`$, relations $`\mathrm{Rel}_f(u)`$ and the element $`\gamma`$ of Step 3.

1. *Local constancy modulo $`\ell^M`$.* $`u`$ is continuous by (c5). The ideal $`\ell^MO=\{x:\|x\|\le\ell^{-M}\}`$ is open, so $`O\to O/\ell^MO`$ is continuous into a discrete set. Hence $`g\mapsto u(g)\bmod\ell^M`$ is continuous into a discrete space, that is, locally constant.
2. *Unramified outside $`S`$.* Let $`A`$ lie over $`v\notin S`$. Then $`v\notin\mathcal P_{g_0g_1}`$ and $`v\notin S_\ell`$. By row condition 1 ([column](../definitions/grh_is_column.md) of level $`\varnothing`$), $`R`$ is [good](../definitions/grh_is_good_at.md) at $`A`$. By (a), $`|\ell|_A=1`$. So $`R(g)=1`$ for $`g\in I_A`$, and then $`u(g)=1`$ by (c1).
3. *Span.* This is (1.1).
4. *Scalar inertia.* This is Step 3, with the scalar $`s`$.
5. *Residue field.* By Step 3, $`s\in O^\times`$ and $`s^j-1\in O^\times`$ for $`1\le j\le4\varrho+2`$. So the residue $`\bar s`$ lies in $`\kappa^\times`$, where $`\kappa`$ is the finite residue field, and $`\bar s^j\ne1`$ for these $`j`$. The order $`m`$ of $`\bar s`$ therefore satisfies $`4\varrho+3\le m\le|\kappa^\times|=|\kappa|-1`$. Hence $`4\varrho+2<|\kappa|`$.
6. *Coboundaries.* Let $`a\in O`$ and $`b\in(O/aO)^n`$, and lift $`b`$ to $`\tilde b\in O^n`$. The function $`g\mapsto u(g)b-b`$ is the reduction of $`z(g)=u(g)\tilde b-\tilde b`$. A relation in $`\mathrm{Rel}_f(u)`$ is the zero extension $`\tilde f`$ of some $`f\in Z^1_f(D_v,u)^\perp`$ ([relations on](../definitions/grh_relations_on.md)), with $`v\in S_\ell`$. For any $`c\colon G\to(O/aO)^n`$,

   $`\displaystyle \sum_{h\in G}\tilde f(h)c(h)=\sum_{h\in D_v}f(h)c(h).`$

   So $`c`$ [obeys](../definitions/grh_obeying.md) $`\tilde f`$ if and only if $`c|_{D_v}`$ obeys $`f`$. Here $`z|_{D_v}\in Z^1_f(D_v,u)`$, with witness $`1\otimes\tilde b`$: indeed $`g\cdot(1\otimes\tilde b)-1\otimes\tilde b=j_v(g)(1)\otimes u(g)\tilde b-1\otimes\tilde b=1\otimes z(g)`$. By [reductions obey relations](grh_comp_mem_obeying.md), the reduction of $`z|_{D_v}`$ obeys $`f`$. Hence $`g\mapsto u(g)b-b`$ obeys every relation in $`\mathrm{Rel}_f(u)`$.

**Step 5 (data at $`S'`$, and $`\beta`$).** Let $`v\in S'`$. Row condition 3 at $`A_v`$ gives $`\gamma_v\in I_v`$ and $`N_v\in\mathbb N`$ with the following properties.
- $`\gamma_v=\tau_{A_v}`$ if $`v`$ is chosen;
- $`|N_v|_{A_v}=1`$;
- $`R(s^{N_v})=1`$ for $`s\in I_v`$, hence $`u(s^{N_v})=1`$ by (c1);
- $`v_\ell^+(\det(u(\delta)-1))\le\varrho\mathrm{cr}_\ell`$ for $`\delta\in\{\gamma_v,(\gamma_v^{\mathsf c})^{-1}\}`$, by (c3).

Also, $`R`$ is [of finite type](../definitions/grh_is_finite_type_at.md) at $`A_v`$ by row condition 1, and $`|\ell|_{A_v}=1`$. So there is a neighbourhood $`U_v`$ of $`1`$ with $`u(s)=1`$ for $`s\in U_v\cap I_v`$, by (c1). Put
```math
\beta=\sum_{v\in S'}\mathrm{ord}_O\det(u(\gamma_v)-1)+\varrho\cdot\mathrm{ord}_O\bigl(\alpha-\chi(g_\star^{\mathsf c})\alpha'\bigr)\in\mathbb N\cup\{\infty\}.
```

**Step 6 (local cocycles above $`\ell`$).**

*Claim 6.1.* Let $`\Gamma`$ be a set, $`Z\subseteq\mathrm{Map}(\Gamma,O^n)`$ a finitely generated $`O`$-submodule, and $`B`$ an $`O`$-module. Then
```math
\mathrm{length}_O\bigl((Z^\perp)^\perp_B\bigr)\le\mathrm{rank}_O(Z)\cdot\mathrm{length}_O(B).
```

*Proof.* $`Z`$ is torsion-free and finitely generated over the principal ideal domain $`O`$, hence free of rank $`r`$. Fix $`i_0\in n`$, which exists by Step 1. Let $`V`$ be the module of finitely supported functions from $`\Gamma`$ to row vectors $`O^{1\times n}`$, and define $`\varphi\colon V\to\mathrm{Hom}_O(Z,O)`$ by $`\varphi(f)(z)=\sum_hf(h)z(h)`$. Then $`W=V/\ker\varphi`$ is isomorphic to a submodule of $`\mathrm{Hom}_O(Z,O)\cong O^r`$, so $`W`$ is free of some rank $`r'\le r`$.

For $`c\in(Z^\perp)^\perp_B`$ put $`\lambda_c(f)=\sum_hf(h)c(h)\in B`$. Suppose $`f\in\ker\varphi`$, and let $`F`$ be the matrix-valued function whose row $`i_0`$ is $`f`$ and whose other rows are $`0`$. Then $`\sum_hF(h)z(h)`$ has entry $`\varphi(f)(z)=0`$ in row $`i_0`$ and $`0`$ elsewhere, so $`F\in Z^\perp`$. Hence $`\sum_hF(h)c(h)=0`$, and its row $`i_0`$ says $`\lambda_c(f)=0`$. So $`\lambda_c`$ factors through $`W`$. The map $`c\mapsto\bar\lambda_c\in\mathrm{Hom}_O(W,B)\cong B^{r'}`$ is $`O`$-linear, and it is injective because $`\lambda_c(\delta_he_j)=c(h)_j`$ for $`h\in\Gamma`$ and $`j\in n`$, where $`\delta_he_j`$ is the function equal to the $`j`$-th standard basis row at $`h`$ and zero elsewhere. Therefore $`\mathrm{length}((Z^\perp)^\perp_B)\le r'\mathrm{length}B\le r\mathrm{length}B`$. $`\square`$

Fix $`v\in S_\ell`$. Let $`T=O^n`$ with $`\rho_v(g)=u(g)`$ for $`g\in D_v`$, and $`j=j_v`$. By [the local class lemma](grh_in_class_of_is_lattice_in.md), applied to the column $`R`$ of level $`\varnothing`$ (row condition 1) with the predicate "$`=R`$", the following hold:
- (L1) $`\rho_v`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md). The lemma gives crystalline or potentially crystalline, and a vector fixed by all of $`D_v`$ is fixed near $`1`$.
- (L2) For every $`g\in G_\ell`$ and $`k\in\mathbb Z`$, the [jump multiplicity](../definitions/grh_jump.md) $`\mathrm{jump}(\rho_v,\gamma_g,k)`$ equals the multiplicity of $`k`$ in $`J(c_v(g))`$, where $`\gamma_g`$ is the [coefficient embedding](../definitions/grh_coeff_emb.md).

Let $`\mathcal E_O`$ be the set of $`\mathbb Z_\ell`$-algebra maps $`O\to\mathbb C_\ell`$, and $`d=[K_O:\mathbb Q_\ell]`$.

*Claim 6.2.* $`|\mathcal E_O|=d`$, and every $`\gamma\in\mathcal E_O`$ equals $`\gamma_g`$ for some $`g\in G_\ell`$. Moreover $`\gamma_g=\gamma_{g'}`$ if and only if $`g^{-1}g'\in G_{K_O}=\mathrm{Gal}(\overline{\mathbb Q}_\ell/K_O)`$. Finally, for every $`k\in\mathbb Z`$, with all spaces involved finite-dimensional,
```math
\mathrm{jump}(\rho_v^{\mathbb Z_\ell},\mathrm{can},k)=\sum_{\gamma\in\mathcal E_O}\mathrm{jump}(\rho_v,\gamma,k).
```
Here $`\rho_v^{\mathbb Z_\ell}`$ is $`T`$ regarded as a $`\mathbb Z_\ell`$-module, with coefficient map the canonical $`\mathbb Z_\ell\to\mathbb C_\ell`$.

*Proof.* (i) *Embeddings.* Elements of $`O`$ are integral over $`\mathbb Z_\ell`$, so each $`\gamma`$ takes values in $`\overline{\mathbb Q}_\ell`$ and extends uniquely to a $`\mathbb Q_\ell`$-embedding $`K_O\to\overline{\mathbb Q}_\ell`$. Conversely, each such embedding restricts to an element of $`\mathcal E_O`$. Since $`K_O/\mathbb Q_\ell`$ is separable of degree $`d`$, there are exactly $`d`$ such embeddings. Each extends to an automorphism $`g`$ of $`\overline{\mathbb Q}_\ell`$, so $`\gamma=\gamma_g`$. Since $`K_O/\mathbb Q_\ell`$ is Galois, $`\gamma_g=\gamma_{g'}`$ if and only if $`g^{-1}g'`$ fixes $`K_O`$, and $`G_{K_O}`$ is normal of index $`d`$.

(ii) *Decomposition.* Let $`\mathrm{Hom}_{\mathbb Z}`$ be the $`\mathbb C_\ell`$-space of $`\mathbb Z_\ell`$-linear maps $`T\to\mathbb C_\ell`$. For $`\gamma\in\mathcal E_O`$, let $`\mathrm{Hom}_\gamma\subseteq\mathrm{Hom}_{\mathbb Z}`$ be the subspace of $`\gamma`$-semilinear maps; they are $`\mathbb Z_\ell`$-linear because $`\gamma`$ is. Let $`a_1,\dots,a_d`$ be a $`\mathbb Z_\ell`$-basis of $`O`$, which is also a $`\mathbb Q_\ell`$-basis of $`K_O`$. By Dedekind's independence of the $`d`$ distinct embeddings, $`\Delta=(\gamma(a_m))_{\gamma,m}`$ is invertible. Its inverse $`\mu=\Delta^{-1}`$ has entries in $`\overline{\mathbb Q}_\ell`$, and the $`d`$ maps $`\gamma`$ form a $`\mathbb C_\ell`$-basis of the $`d`$-dimensional space $`\mathrm{Hom}_{\mathbb Z_\ell}(O,\mathbb C_\ell)`$.

For $`f\in\mathrm{Hom}_{\mathbb Z}`$ and $`x\in T`$, the map $`a\mapsto f(ax)`$ is $`\mathbb Z_\ell`$-linear, so $`f(ax)=\sum_\gamma c_\gamma(x)\gamma(a)`$ for unique $`c_\gamma(x)\in\mathbb C_\ell`$. Evaluating at $`a=a_m`$ gives
```math
c_\gamma(x)=\sum_m\mu_{m\gamma}f(a_mx).
```
For $`b\in O`$ we have $`f(abx)=\sum_\gamma c_\gamma(x)\gamma(b)\gamma(a)`$, so uniqueness gives $`c_\gamma(bx)=\gamma(b)c_\gamma(x)`$. So $`\pi_\gamma f:=c_\gamma`$ lies in $`\mathrm{Hom}_\gamma`$, and taking $`a=1`$ gives $`f=\sum_\gamma\pi_\gamma f`$. If $`f\in\mathrm{Hom}_{\gamma'}`$, then $`f(ax)=\gamma'(a)f(x)`$, so uniqueness gives $`\pi_\gamma f=\delta_{\gamma\gamma'}f`$. Hence $`\mathrm{Hom}_{\mathbb Z}=\bigoplus_\gamma\mathrm{Hom}_\gamma`$.

Write $`\mathrm{HT}_k`$ for the [spaces of Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md). Clearly $`\mathrm{HT}_k(\rho_v,\gamma)\subseteq\mathrm{HT}_k(\rho_v^{\mathbb Z_\ell},\mathrm{can})`$. Conversely, let $`f\in\mathrm{HT}_k(\rho_v^{\mathbb Z_\ell},\mathrm{can})`$ and $`x\in T`$. For $`g\in D_v`$ with $`j(g)`$ close enough to $`1`$, three things hold: $`f(\rho_v(g)a_mx)=\chi(g)^{-k}j(g)(f(a_mx))`$ for $`m=1,\dots,d`$ (finitely many conditions); $`j(g)`$ fixes the finitely many algebraic numbers $`\mu_{m\gamma}`$; and $`\rho_v(g)`$ is $`O`$-linear. Hence
```math
\pi_\gamma f(\rho_v(g)x)=\sum_m\mu_{m\gamma}f(\rho_v(g)a_mx)=\chi(g)^{-k}j(g)(\pi_\gamma f(x)).
```
So $`\pi_\gamma f\in\mathrm{HT}_k(\rho_v,\gamma)`$, and
```math
\mathrm{HT}_k(\rho_v^{\mathbb Z_\ell},\mathrm{can})=\bigoplus_\gamma\mathrm{HT}_k(\rho_v,\gamma)
```
as $`\overline{\mathbb Q}_\ell`$-spaces.

(iii) *Finite dimension.* Fix $`\gamma`$ and the standard $`O`$-basis $`(e_l)`$ of $`T`$. By (L1) and [Hodge–Tate frames](grh_exists_is_hodge_tate_frame.md) there are $`P_\gamma\in\mathrm{GL}_n(\mathbb C_\ell)`$, weights $`k_i`$, and a $`\mathbb C_\ell`$-basis $`(b_i)`$ of $`\mathrm{Hom}_\gamma`$ with $`b_i\in\mathrm{HT}_{k_i}(\rho_v,\gamma)`$ and $`b_i(e_l)=(P_\gamma^{-1})_{il}`$.

Let $`f\in\mathrm{HT}_k(\rho_v,\gamma)`$ and write $`f=\sum_ic_ib_i`$ with $`c_i\in\mathbb C_\ell`$. For $`g`$ with $`j(g)`$ in a suitable neighbourhood $`V`$ of $`1`$ (finitely many conditions, at the $`e_l`$), evaluating $`f(\rho_v(g)e_l)`$ in two ways gives
```math
\sum_ic_i\chi(g)^{-k_i}j(g)(b_i(e_l))=\chi(g)^{-k}\sum_ij(g)(c_i)\,j(g)(b_i(e_l)).
```
The matrix $`(j(g)(b_i(e_l)))_{i,l}=j(g)(P_\gamma^{-1})`$ is invertible, so $`j(g)(c_i)=\chi(g)^{k-k_i}c_i`$. Now $`V\cap j(D_v)`$ contains an open subgroup $`\mathrm{Gal}(\overline{\mathbb Q}_\ell/L)`$ with $`L/\mathbb Q_\ell`$ finite, on which $`\chi`$ is the cyclotomic character of $`L`$. So $`c_i`$ lies in $`\mathbb C_\ell(k_i-k)^{G_L}`$. By [Tate's theorem](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md), $`c_i=0`$ if $`k_i\ne k`$, and $`c_i\in L\subset\overline{\mathbb Q}_\ell`$ if $`k_i=k`$. Hence $`\mathrm{HT}_k(\rho_v,\gamma)`$ lies in the $`\overline{\mathbb Q}_\ell`$-span of $`\{b_i:k_i=k\}`$ and is finite-dimensional.

By (ii) and (iii), all the spaces are finite-dimensional, so the jump multiplicities are their true dimensions, and the dimension of the direct sum is the sum of the dimensions. $`\square`$

*Claim 6.3.* $`Z^1_f(D_v,u)`$ is a free $`O`$-module of rank $`\varrho+\sum_{\sigma\in S_v}N(\sigma)`$.

*Proof.* For each $`\gamma\in\mathcal E_O`$ choose $`g_\gamma`$ with $`\gamma=\gamma_{g_\gamma}`$ (Claim 6.2), and put $`J_{\mathbb Z}=\sum_\gamma J(c_v(g_\gamma))`$, a sum of multisets. By (L2) and Claim 6.2, the multiplicity of $`k`$ in $`J_{\mathbb Z}`$ equals $`\mathrm{jump}(\rho_v^{\mathbb Z_\ell},\mathrm{can},k)`$ for every $`k`$. $`T`$ is free of rank $`d\varrho`$ over $`\mathbb Z_\ell`$, and $`\rho_v`$ is potentially crystalline by (L1). Let $`H=j(D_v)`$. The [Bloch–Kato rank formula](grh_crys_cocycles_finrank_eq.md) shows that $`Z^1_f=Z^1_f(D_v,u)`$ is finitely generated over $`\mathbb Z_\ell`$ and
```math
\mathrm{rank}_{\mathbb Z_\ell}Z^1_f=d\varrho+[G_\ell:H]\sum_\gamma N(c_v(g_\gamma)).
```

$`Z^1_f`$ is finitely generated over $`O\supseteq\mathbb Z_\ell`$ and torsion-free, being a module of functions into $`O^n`$. So it is free over $`O`$ of some rank $`r_v`$, and $`\mathrm{rank}_{\mathbb Z_\ell}Z^1_f=dr_v`$.

It remains to show $`[G_\ell:H]\sum_\gamma N(c_v(g_\gamma))=d\sum_{\sigma\in S_v}N(\sigma)`$. Put $`h(g)=N(c_v(g))`$ for $`g\in G_\ell`$. Two invariance properties hold.
- If $`g^{-1}g'\in G_{K_O}`$, then $`\gamma_g=\gamma_{g'}`$. By (L2), $`J(c_v(g))`$ and $`J(c_v(g'))`$ then have the same multiplicities, so $`h(g)=h(g')`$.
- By [equality of complex embeddings](grh_complex_emb_of_eq_iff.md), applied to $`e=e_v|_E`$ and $`j`$ via (f), $`c_v(g)=c_v(g')`$ if and only if $`gg'^{-1}\in H`$. So $`c_v`$ induces a bijection $`H\backslash G_\ell\to S_v`$, and $`h`$ is constant on right cosets $`Hg`$.

$`H`$ is open in the compact group $`G_\ell`$, so $`m=[G_\ell:H]`$ is finite, and $`m=|S_v|`$ by [the index lemma](grh_index_eq_card_range.md). Let $`Q=G_{K_O}\cap\bigcap_{x\in G_\ell}xHx^{-1}`$. There are finitely many conjugates, since $`xHx^{-1}`$ depends only on $`xH`$. So $`Q`$ is an open normal subgroup of finite index, $`\bar G=G_\ell/Q`$ is finite, and $`h`$ factors through $`\bar G`$. Let $`\bar H`$ and $`\bar G_K`$ be the images of $`H`$ and $`G_{K_O}`$; they contain the image of $`Q`$ trivially, and $`|\bar G|=m|\bar H|=d|\bar G_K|`$.

The cosets of $`G_{K_O}`$ correspond to $`\mathcal E_O`$, with $`g_\gamma`$ representing $`\gamma`$ (Claim 6.2), and the right cosets of $`H`$ correspond to $`S_v`$. Hence
```math
|\bar G_K|\sum_\gamma h(g_\gamma)=\sum_{x\in\bar G}h(x)=|\bar H|\sum_{\sigma\in S_v}N(\sigma).
```
Multiplying by $`m|\bar H|=d|\bar G_K|`$ and dividing by $`|\bar G_K||\bar H|`$ gives $`m\sum_\gamma h(g_\gamma)=d\sum_{\sigma\in S_v}N(\sigma)`$. Therefore $`dr_v=d\varrho+d\sum_{\sigma\in S_v}N(\sigma)`$. $`\square`$

**Step 7 (local cocycles at $`S'`$).**

*Claim 7.1.* Let $`v\in S'`$, $`A=A_v`$, $`x\in O`$ with $`x\mid\ell^M`$, and $`B=O/xO`$. Then
```math
\mathrm{length}_OZ_A(x)\le\mathrm{length}_O(B^n)+\mathrm{length}_O\ker\bigl(u(\gamma_v)-1\ \text{on}\ B^n\bigr).
```

*Proof.* Let $`c\colon G\to B^n`$ be a locally constant cocycle, $`c(gh)=c(g)+u(g)c(h)`$; elements of the [Selmer module](../definitions/grh_selmer_module.md) are such cocycles. Then $`c(1)=0`$. Define $`f(g)\colon B^n\to B^n`$ by $`f(g)(y)=c(g)+u(g)y`$. The cocycle identity makes $`f`$ a monoid homomorphism into the maps $`B^n\to B^n`$ under composition, and $`f(g^k)(y)=c(g^k)+u(g^k)y`$.

The hypotheses of [tame inertia](grh_tame_inertia.md) hold at $`A`$ with exponent $`N_v\ell^M`$:
- $`c`$ vanishes on a neighbourhood of $`1`$, and $`u=1`$ on $`U_v\cap I_v`$ (Step 5). So $`f(g)=\mathrm{id}`$ for $`g`$ in a neighbourhood of $`1`$ intersected with $`I_v`$.
- For $`g\in I_v`$, $`u(g^{N_v})=1`$. Hence $`u(g^{N_v\ell^M})=1`$ and $`c(g^{N_v\ell^M})=\sum_{i<\ell^M}u(g^{N_v})^ic(g^{N_v})=\ell^Mc(g^{N_v})=0`$, since $`\ell^MB=0`$. So $`f(g)^{N_v\ell^M}=\mathrm{id}`$.
- $`|N_v\ell^M|_A=1`$ by (a).

So for every $`s\in I_v`$ there is $`i`$ with $`f(s)=f(\tau_A)^i`$. If $`c(\tau_A)=0`$, then $`f(\tau_A)`$ fixes $`0`$, so $`c(s)=f(s)(0)=0`$. Thus:

(T) If $`c(\tau_A)=0`$, then $`c`$ vanishes on $`I_v`$.

By the [decomposition and inertia theorem](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) (part 3), there is a Frobenius $`\varphi\in D_v`$, and $`\{\varphi^n\iota:n\ge0,\iota\in I_v\}`$ is dense in $`D_v`$.

Let $`X=Z_A(x)`$, the module of restrictions to $`D_v`$, and let $`X_0=\{\bar c\in X:\bar c(\tau_A)=0\}`$. Evaluation at $`\tau_A\in D_v`$ embeds $`X/X_0`$ into $`B^n`$, so $`\mathrm{length}X=\mathrm{length}(X/X_0)+\mathrm{length}X_0\le\mathrm{length}B^n+\mathrm{length}X_0`$.

Let $`\bar c=c|_{D_v}\in X_0`$. By (T), $`c`$ vanishes on $`I_v`$. Since $`I_v`$ is normal in $`D_v`$, $`\varphi^{-1}\gamma_v\varphi\in I_v`$. So
```math
u(\gamma_v)c(\varphi)=c(\gamma_v\varphi)=c\bigl(\varphi\cdot\varphi^{-1}\gamma_v\varphi\bigr)=c(\varphi).
```
Hence evaluation at $`\varphi`$ maps $`X_0`$ into $`\ker(u(\gamma_v)-1)`$. This map is injective. Suppose $`\bar c\in X_0`$ and $`c(\varphi)=0`$. The set $`U=\{g\in G:c(g)=0\}`$ is a subgroup, because $`c(gh)=c(g)+u(g)c(h)`$ and $`c(g^{-1})=-u(g^{-1})c(g)`$. It is open because $`c`$ is locally constant, hence also closed. It contains $`I_v`$ and $`\varphi`$, hence the dense subset above of $`D_v`$, hence $`D_v`$. So $`\bar c=0`$, and $`\mathrm{length}X_0\le\mathrm{length}\ker(u(\gamma_v)-1)`$. $`\square`$

*Claim 7.2.* For $`Y\in\mathrm{Mat}_n(O)`$ and $`x\in O`$,
```math
\mathrm{length}_O\ker\bigl(Y\text{ on }(O/xO)^n\bigr)\le\mathrm{ord}_O\det Y.
```

*Proof.* $`O`$ is a valuation ring, so by the [elementary divisor theorem](../library/kaplansky_elementary_divisors_modules/assets/lib_valuation_ring_elementary_divisor.md) $`Y=P_1\mathrm{diag}(d_i)P_2`$ with $`P_1,P_2\in\mathrm{GL}_n(O)`$. Since $`P_1`$ is invertible, $`\ker Y=P_2^{-1}\ker\mathrm{diag}(d_i)\cong\bigoplus_i\{b\in O/xO:d_ib=0\}`$. Each summand is a submodule of the cyclic module $`O/xO`$ over the principal ideal domain $`O`$, hence cyclic, and is killed by $`d_i`$; choosing a generator gives a surjective $`O`$-module homomorphism $`O/d_iO\twoheadrightarrow\{b\in O/xO:d_ib=0\}`$. Since $`\mathrm{length}_O(O/d_iO)=\mathrm{ord}_O d_i`$ by Step 0(b) (including when $`d_i=0`$, where $`\mathrm{ord}_O 0=\infty`$), monotonicity of module length under surjections shows that its length is at most $`\mathrm{ord}_O d_i`$. Summing, the length is at most $`\sum_i\mathrm{ord}d_i=\mathrm{ord}\det\mathrm{diag}(d_i)=\mathrm{ord}\det Y`$, since $`\det P_1`$ and $`\det P_2`$ are units. $`\square`$

**Step 8 (balance condition 7).** Take $`g=g_\star`$, $`\alpha`$, and $`\alpha'`$ from Step 2, so that $`u(g_\star)=\alpha\cdot1`$ and $`u((g_\star^{\mathsf c})^{-1})=\alpha'\cdot1`$. Let $`x\in O`$ with $`x\mid\ell^M`$, and put $`B=O/xO`$. Then $`x\ne0`$, $`\ell^MB=0`$, and $`\mathrm{length}B^n=\varrho\mathrm{ord}x<\infty`$. Bound each infimum by its value at $`A_v`$.

- *$`v\in S_\ell`$.* An element of the Selmer module with relations $`\mathrm{Rel}_f(u)`$ obeys every zero extension $`\tilde f`$, with $`f\in Z^1_f(D_v,u)^\perp`$. As in Step 4(6), its restriction to $`D_v`$ obeys $`f`$. So $`Z_{A_v}(x)\subseteq(Z^1_f(D_v,u)^\perp)^\perp_B`$. By Claims 6.1 and 6.3,

  $`\displaystyle \mathrm{length}Z_{A_v}(x)\le\Bigl(\varrho+\sum_{\sigma\in S_v}N(\sigma)\Bigr)\mathrm{ord}x.`$

- *$`v\in S'`$.* By Claims 7.1 and 7.2,

  $`\displaystyle \mathrm{length}Z_{A_v}(x)\le\varrho\mathrm{ord}x+\mathrm{ord}\det(u(\gamma_v)-1).`$

By [the sum over places above](grh_sum_complex_emb_of_le.md) $`\ell`$, $`\sum_{v\in S_\ell}\sum_{\sigma\in S_v}N(\sigma)\le\sum_\sigma N(\sigma)`$. By row condition 2, $`N(\sigma)+N(\bar\sigma)\le\varrho`$ for every $`\sigma`$. Summing over all $`2f`$ embeddings (Step 0(e)), and using that $`\sigma\mapsto\bar\sigma`$ is a bijection, gives $`2\sum_\sigma N(\sigma)\le2f\varrho`$. Since $`S=S_\ell\sqcup S'`$, adding up yields
```math
\sum_{v\in S}\inf_A\mathrm{length}Z_A(x)+\varrho\mathrm{ord}(\alpha-\chi(g_\star^{\mathsf c})\alpha')\le(|S_\ell|+|S'|+f)\varrho\mathrm{ord}x+\beta=(|S|+f)\mathrm{length}_O(B^n)+\beta.
```

**Step 9 (the normalized length).** By Step 0(b),
```math
\lambda_O\Bigl(\beta+\sum_\delta\mathrm{ord}_O\det(u(\delta)-1)\Bigr)=\sum_{v\in S'}v_\ell^+\det(u(\gamma_v)-1)+\varrho\,v_\ell^+(\alpha-\chi(g_\star^{\mathsf c})\alpha')+\sum_\delta v_\ell^+\det(u(\delta)-1).
```
We bound the three terms.

- *Third term.* $`w`$ is chosen and lies in $`S'`$, so $`\gamma_w=\tau_{A_w}=\sigma_w`$. By Step 5, the third term is at most $`2\varrho\mathrm{cr}_\ell`$.
- *First term.* It is at most $`|S'|\varrho\mathrm{cr}_\ell`$ by Step 5. We show $`|S'|\le|\mathcal P_{g_0g_1}|\le4f`$. Let $`C_i`$ be the set of chosen places containing $`g_i`$; then $`|C_i|=f`$ by [the number of chosen places](grh_card_chosen_place.md). Let $`v\in\mathcal P_{g_0g_1}`$ with $`g_i\in\mathfrak p_v`$. If $`v`$ is chosen, then $`v\in C_i`$. Otherwise $`\bar v`$ is chosen by [conjugates of chosen places](grh_is_chosen_star_iff.md), and $`g_i=\bar g_i\in\mathfrak p_{\bar v}`$, so $`v`$ is the conjugate of an element of $`C_i`$. Hence $`\mathcal P_{g_0g_1}\subseteq C_0\cup C_1\cup\overline{C_0}\cup\overline{C_1}`$.
- *Middle term.* By (d1), $`\chi(g_\star^{\mathsf c})=\chi(g_\star)`$, so

  $`\displaystyle \alpha-\chi(g_\star^{\mathsf c})\alpha'=\alpha\bigl(1-\chi(g_\star)^{t_0^-+1}\bigr)=\alpha\bigl(1-g_{i_\star}^{e}\bigr),\qquad e=\varrho(t_0^-+1)=\varrho\max(t_0,1).`$

   Here $`1\le e\le rt`$, because $`\varrho\le r`$ and $`\max(t_0,1)\le t`$ (Step 1). Since $`\alpha`$ is a unit, $`v_\ell^+(\alpha(1-g_{i_\star}^e))=v_\ell(g_{i_\star}^e-1)`$, and $`g_{i_\star}^e-1`$ is a positive integer because $`g_{i_\star}\ge2`$. By [divisibility of the chosen group order](grh_g_pow_sub_one_dvd_chosen_group_order.md), it divides the positive integer $`\#\mathcal G_{rt}`$ ([chosen group order](../definitions/grh_chosen_group_order.md)). Hence $`v_\ell(g_{i_\star}^e-1)\le v_\ell(\#\mathcal G_{rt})\le\mathrm{cr}_\ell`$ ([crude unit](../definitions/grh_crude_unit.md)). So the middle term is at most $`\varrho\mathrm{cr}_\ell`$.

In total the left side is at most $`(4f+3)\varrho\mathrm{cr}_\ell\le10f\varrho\mathrm{cr}_\ell`$, since $`f\ge1`$ and $`\varrho\mathrm{cr}_\ell\ge0`$.

**Conclusion.** Every coefficient ring $`O\supseteq O_*`$ carries $`u`$, $`\gamma`$ and $`\beta`$ with the following properties: $`u`$ is an integral form of $`R`$ (Step 1); the normalized length bound holds (Step 9); and $`u`$ is balanced for $`S`$ up to $`\beta`$, with relations $`\mathrm{Rel}_f(u)`$, element $`\gamma`$ and exponent $`M`$ (Steps 4 and 8). $`\blacksquare`$

## Formalization

```lean
lemma IsRow.eventually_isBalanced {t J R w} (r : IsRow D t J R) (hG : D.IsChosen w) (hℓ :
  w ∈ placesAboveG D \ placesDividing _ ℓ) M (h := (Finset.finite_toSet _).subset
  (placesDividing_union_subset_badPlaces D ℓ)) : ∀ᶠ O : CoeffRing ℓ in .atTop, ∃ u :
  _ →* Matrix n n O, ∃ γ β, IsLatticeIn R u ∧ O.normLength (β + ∑ b, IsDiscreteValuationRing.addVal
  _ (u (idOrConjInv b w.isPlaceOver_placeOver.tameGenerator) - 1).det)
  ≤ 10 * D.f * Fintype.card n * crudeUnit ℓ D ∧ IsBalanced ℓ h.toFinset u (crysRels u) γ β M := by
```
