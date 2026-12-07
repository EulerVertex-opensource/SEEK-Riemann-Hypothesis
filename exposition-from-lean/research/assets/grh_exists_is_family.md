---
type: lemma
title: "A ramified pair yields a family of values controlling the twisted L-value ratio"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_integral_measure, grh_exists_tame_char_inv_avatar_eq, grh_hilbert90_finite_idele, grh_is_chosen_iff, grh_not_star, grh_char_unramified_at_to_algebraic, grh_base_change_fin_part_loc_idele, grh_avatar_frob, grh_avatar_local_artin, grh_exists_local_artin_eq, grh_local_artin_tame_symbol, lib_conjugacy_of_extended_valuations, grh_gap_inst_weil_data_e]
uses_definitions: [grh_parameters_2, grh_data_2, grh_the_prime, grh_padic_iso, grh_is_chosen, grh_data_pair, grh_tame_generator, grh_ell_val, grh_is_auxiliary, grh_bad_places, grh_is_from_u1, grh_data_twist, grh_inv_avatar, grh_aut_char_l, grh_data_tame_char, grh_aut_char, grh_has_weight, grh_has_weight_to_algebraic, grh_avatar, grh_artin_map_2, grh_local_artin, grh_place_over, grh_is_pro_galois, grh_integral_away, grh_at_unif, grh_uniformizer_2, grh_a, grh_g_prod, grh_data_n_2, lib_base_change_u1_gl1, grh_data_e, grh_weil_data]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_isFamily"
  module: "New.Selmer.ValueFamilies"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ValueFamilies.lean"
  lines: "111-153"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P_0`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P_0`$, with CM field $`E`$, and put $`G=\mathrm{Gal}(\Omega/E)`$. Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) with its [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$, let $`L`$ be the set of finite places of $`E`$ dividing $`\ell`$, and write $`v_\ell^+`$ for the [truncated](../definitions/grh_ell_val.md) $`\ell`$-adic valuation on $`\overline{\mathbb Q}_\ell`$ and $`\mathrm{Bad}=\mathrm{Bad}(D,\ell)`$ for the [bad places](../definitions/grh_bad_places.md).

**Families.** Let $`T`$ be a finite set, let $`\nu=(\nu_t)_{t\in T}`$ be a family of group homomorphisms $`\nu_t\colon G\to\overline{\mathbb Q}_\ell^\times`$, and let $`\mathrm{val}`$ assign to every finite set $`I`$ of finite places of $`E`$ and every monoid homomorphism $`\chi\colon G\to\overline{\mathbb Q}_\ell`$ an element $`\mathrm{val}(I,\chi)\in\overline{\mathbb Q}_\ell`$. We say that $`(\nu,\mathrm{val})`$ is a *family for* $`\mathrm{Bad}`$ if the following four conditions hold.

1. Each $`\nu_t`$ is continuous.
2. For every finite set $`I`$ [auxiliary](../definitions/grh_is_auxiliary.md) for $`\mathrm{Bad}`$ there are a finite set $`\alpha`$ and maps $`g\colon\alpha\to G`$, $`c\colon\alpha\to\overline{\mathbb Q}_\ell`$ with $`\lVert c(a)\rVert\le1`$ for all $`a`$, such that $`\mathrm{val}(I,\chi)=\sum_{a\in\alpha}c(a)\,\chi(g(a))`$ for every monoid homomorphism $`\chi\colon G\to\overline{\mathbb Q}_\ell`$.
3. Let $`I`$ be a finite set of finite places and $`P\notin I`$ a finite place such that $`I\cup\{P\}`$ is auxiliary for $`\mathrm{Bad}`$. Let $`\chi\colon G\to\overline{\mathbb Q}_\ell`$ be a monoid homomorphism that [comes](../definitions/grh_is_from_u1.md) from $`U(1)`$ relative to $`(L,I)`$. Let $`A`$ be a valuation subring of $`\Omega`$ lying over $`P`$, and let $`\varphi\in G`$ stabilize $`A`$ and satisfy $`v_A(\varphi(x)-x^{q_P})<1`$ for every $`x\in A`$, where $`q_P`$ is the absolute norm of $`P`$. Let $`c\ge0`$ be real. If $`v_\ell^+\bigl(1-\nu_t(\varphi)\chi(\varphi)^{e}\bigr)\le c`$ for every $`t\in T`$ and every $`e\in\{1,-1\}`$, then

   $`\displaystyle v_\ell^+\bigl(\mathrm{val}(I\cup\{P\},\chi)\bigr)\le v_\ell^+\bigl(\mathrm{val}(I,\chi)\bigr)+8c.`$

4. $`\mathrm{val}(\varnothing,1)\ne0`$, where $`1`$ is the constant homomorphism.

**Claim.** Let $`w`$ be a [chosen](../definitions/grh_is_chosen.md) finite place of $`E`$ not dividing $`\ell`$, and let $`\sigma_w`$ be the [chosen tame inertia generator](../definitions/grh_tame_generator.md) at the chosen place of $`\Omega`$ above $`w`$. Let $`p=(\nu_p,c_p,\psi_p,z_p)`$ be a [pair](../definitions/grh_data_pair.md) of $`D`$ that is ramified, meaning that for every finite place $`u`$ one has $`(\psi_p)_u\ne1`$ exactly when $`u`$ is chosen, and let $`s\in\{1,-1\}`$. Then there is a family $`(\nu,\mathrm{val})`$ for $`\mathrm{Bad}`$ indexed by $`T=\{0,1\}\times\{1,-1\}`$ such that:

- for every $`t\in T`$,

  $`\displaystyle v_\ell^+\bigl(\nu_t(\sigma_w)-1\bigr)\le v_\ell^+(q_w-1),`$

  with $`q_w`$ the absolute norm of $`w`$ viewed in $`\overline{\mathbb Q}_\ell`$;
- for every [twist](../definitions/grh_data_twist.md) $`\vartheta`$ for $`D`$ whose set of places $`Q_\vartheta`$ is auxiliary for $`\mathrm{Bad}`$, and every real $`c\ge0`$, if $`v_\ell^+\bigl(\mathrm{val}(Q_\vartheta,\psi_\vartheta)\bigr)\le c+v_\ell^+\bigl(\mathrm{val}(\varnothing,1)\bigr)`$, where $`\psi_\vartheta=\psi_{\vartheta,\iota_\ell}`$ is the [inverse avatar](../definitions/grh_inv_avatar.md) of $`\vartheta`$, then

  $`\displaystyle v_\ell^+\bigl(\iota_\ell(\rho_p(\vartheta,s))\bigr)\le c,\qquad \rho_p(\vartheta,s)=\frac{\bigl|L^{C\cup Q_\vartheta}\bigl((\nu_p\,\vartheta^{s})^{-1},z_p\bigr)\bigr|}{\bigl|L^{C}(\nu_p^{-1},z_p)\bigr|}.`$

  Here $`C`$ is the set of chosen places, $`L^S`$ is the [partial Hecke L-function](../definitions/grh_aut_char_l.md), $`\vartheta^{s}`$ is the power of the automorphic character of $`\vartheta`$, and the quotient is computed in $`\mathbb C`$ with division by zero giving zero.

## Proof

The idea: the values $`\mathrm{val}(I,\chi)`$ are the interpolating function $`F`$ of [the integral interpolating function of a ramified pair](grh_exists_is_integral_measure.md), read on the Galois side. The inverse avatar of a tame character $`\tau`$ takes the Artin class of a finite idele $`y`$ to $`\iota_\ell`$ of the inverse of $`\mu_\tau(y/\bar y)`$, and Hilbert's Theorem 90 writes every norm-one adele as $`y/\bar y`$ up to an element with trivial finite part. The characters $`\nu_t`$ are avatars of $`\nu_p^{\pm1}`$ twisted by powers of the norm. They are chosen so that their values at a Frobenius element reproduce the Euler factors in the insertion law for $`F`$.

**Notation.** By [the definition of the CM field attached](../definitions/grh_data_e.md) to $`D`$, $`E=E(P,s_D)`$, where $`s_D\in\mathbb N`$ is the exponent of $`D`$; hence $`E`$ carries a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ by [Weil data on the cyclotomic field of the parameters](grh_gap_inst_weil_data_e.md). Let $`\mathcal O_E`$ be the ring of integers of $`E`$, and let $`a\mapsto\bar a`$ be the complex conjugation of $`E`$. It is a field automorphism of order exactly $`2`$, because $`E`$ is a CM field. For a finite place $`w`$ write $`\mathfrak p_w`$ for its prime ideal, $`\bar w`$ for the conjugate place, $`E_w`$ for the completion, $`\mathcal O_w`$ for its valuation ring, $`k_w`$ for its residue field, $`q_w=|\mathcal O_E/\mathfrak p_w|=|k_w|`$ for the absolute norm, $`\varpi_w`$ for the [chosen uniformizer](../definitions/grh_uniformizer_2.md), $`v_w`$ for the multiplicative valuation of $`E_w`$ (so $`v_w(x)=1`$ means that $`x`$ is a unit of $`\mathcal O_w`$), and $`|\cdot|_w`$ for the normalized absolute value, with $`|x|_w=1`$ for units and $`|\varpi_w|_w=q_w^{-1}`$. For a finite idele $`x`$ the adelic absolute value $`|x|_{\mathbb A_f}`$ is $`\prod_w|x_w|_w`$. In particular, for $`x\in E_w^\times`$ the finite idele $`[x]_w`$ (component $`x`$ at $`w`$, $`1`$ elsewhere) has $`|[x]_w|_{\mathbb A_f}=|x|_w`$. Put $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w`$, and for $`y\in\widehat{\mathcal O}_E`$ let $`\mathrm{red}_w(y)\in k_w`$ be the residue class of $`y_w`$.

By [the definition](../definitions/grh_a.md) of $`\mathbb A_E`$, $`\mathbb A_E=\mathbb C^{V}\times\mathbb A_{E,f}`$, with $`V`$ the set of infinite places; the star acts by complex conjugation on $`\mathbb C^V`$ and by the conjugation $`y\mapsto\bar y`$ on $`\mathbb A_{E,f}`$. Put $`U=U(1)(\mathbb A_E)=\{u:u^*u=uu^*=1\}`$, write $`u=(u_\infty,u_f)`$, and for $`y\in\mathbb A_{E,f}^\times`$ put

```math
\delta(y)=(1,\,y\bar y^{-1})\in U .
```

For $`\mu\in\widehat{[U(1)]}`$ (an [automorphic character](../definitions/grh_aut_char.md)), the [base change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) $`\mathrm{BC}(\mu)(y)=\mu(y/\bar y)`$ has finite part $`\mathrm{BC}(\mu)_f(x)=\mu(\delta(x))`$, and its [value at the chosen uniformizer](../definitions/grh_at_unif.md) is $`\mathrm{BC}(\mu)(\varpi_w)=\mu(\delta([\varpi_w]_w))`$.

Write $`G^{\mathrm{ab}}`$ for the topological abelianization of $`G`$, $`[g]`$ for the class of $`g\in G`$, and $`\mathrm{Art}`$ for the [global Artin map](../definitions/grh_artin_map_2.md) on finite ideles. Write $`\iota=\iota_\ell`$ and $`\lVert\cdot\rVert`$ for the norm of $`\overline{\mathbb Q}_\ell`$. Let $`\mathrm{Bad}=\mathrm{Bad}(D,\ell)`$, let $`g_0g_1`$ be the [product of the two primes](../definitions/grh_g_prod.md) of $`D`$, and let $`N_D`$ be the [chosen prime level](../definitions/grh_data_n_2.md). For a finite set $`J`$ of finite places put $`N_J=\prod_{w\in J}q_w`$.

Write $`\mathrm{Tame}(D)`$ for the set of [weight-zero tame characters](../definitions/grh_data_tame_char.md) for $`D`$. For $`\vartheta\in\mathrm{Tame}(D)`$ write $`\mu_\vartheta`$ for its underlying character, $`Q_\vartheta`$ for its set of places, $`\alpha_\vartheta=(\alpha_{\vartheta,w})_w`$ for its residue-field characters, and $`N(\vartheta)=N_{Q_\vartheta}`$. In this proof the letter $`\psi_\vartheta`$ is reserved for the [inverse avatar](../definitions/grh_inv_avatar.md) $`\psi_{\vartheta,\iota_\ell}\colon G\to\overline{\mathbb Q}_\ell`$, as in the statement. Let $`\mathbf 1\in\mathrm{Tame}(D)`$ be the trivial tame character ($`\mu=1`$, $`Q=\varnothing`$, all residue characters trivial). Twists are regarded as elements of $`\mathrm{Tame}(D)`$. The pair is $`p=(\nu_p,c_p,\psi_p,z_p)`$; its residue characters $`\psi_{p,w}`$ keep their name.

**Standing facts.**

(F1) Conjugation on $`\mathbb A_{E,f}`$ is a ring automorphism and an involution. Its $`w`$-component is the image of the $`\bar w`$-component under the isometric isomorphism $`E_{\bar w}\to E_w`$ induced by $`a\mapsto\bar a`$. Hence it preserves $`\widehat{\mathcal O}_E`$, and $`\delta`$ is a group homomorphism $`\mathbb A_{E,f}^\times\to U`$.

(F2) $`U`$ is a commutative group with $`u^{-1}=u^*`$. For $`u\in U`$ we have $`u_f\bar u_f=1`$, so $`u_f\in\mathbb A_{E,f}^\times`$, and $`|u_v|=1`$ for every $`v\in V`$. If $`u_f\in\widehat{\mathcal O}_E`$, then also $`\bar u_f\in\widehat{\mathcal O}_E`$ by (F1), so $`u_f\in\widehat{\mathcal O}_E^\times`$ and $`\mathrm{red}_w(u_f)\in k_w^\times`$ for every $`w`$.

(F3) A multiplicative character $`\beta\colon k\to\mathbb C`$ of a finite field ($`\beta`$ preserves products and $`1`$ and vanishes at $`0`$) restricts to a homomorphism $`k^\times\to\mathbb C^\times`$, since $`\beta(a)\beta(a^{-1})=1`$. Two such characters are equal if and only if they agree on $`k^\times`$. If $`|k|=q`$, then $`a^{q-1}=1`$ for $`a\in k^\times`$ by Lagrange's theorem, so $`\beta(a)^{q-1}=1`$.

(N1) The norm of $`\overline{\mathbb Q}_\ell`$ is multiplicative and ultrametric (it is the unique extension of the $`\ell`$-adic absolute value), and it is the restriction of the norm of $`\mathbb C_\ell`$ along the canonical embedding $`j\colon\overline{\mathbb Q}_\ell\to\mathbb C_\ell`$ ($`\mathbb C_\ell`$ being the completion of $`\overline{\mathbb Q}_\ell`$). From $`\lVert1\rVert=1`$ and the ultrametric inequality, $`\lVert n\rVert\le1`$ for every $`n\in\mathbb Z`$. The normalization $`v_\ell^+(\ell)=1`$ in [the definition](../definitions/grh_ell_val.md) of $`v_\ell^+`$ means $`\lVert\ell\rVert=\ell^{-1}`$. Since $`\iota`$ is a ring homomorphism, $`\iota(n)=n`$ for every $`n\in\mathbb Z`$.

(N2) If $`n\in\mathbb N`$ is coprime to $`\ell`$, then $`\lVert n\rVert=1`$. *Proof.* Write $`an+b\ell=1`$ with $`a,b\in\mathbb Z`$. Then $`1\le\max(\lVert a\rVert\lVert n\rVert,\lVert b\rVert\lVert\ell\rVert)\le\max(\lVert n\rVert,\ell^{-1})`$, and $`\ell^{-1}<1`$, so $`\lVert n\rVert\ge1`$; with (N1), $`\lVert n\rVert=1`$.

(N3) If $`\zeta^M=1`$ with $`M\ge1`$, then $`\lVert\zeta\rVert^M=1`$, so $`\lVert\zeta\rVert=1`$.

(V) Properties of $`v_\ell^+`$, with logarithms to base $`\ell`$:

- (V1) $`v_\ell^+(xy)\le v_\ell^+(x)+v_\ell^+(y)`$ in $`[0,+\infty]`$. If $`x=0`$ or $`y=0`$ the right side is $`+\infty`$. Otherwise $`v_\ell^+(xy)=\max(0,-\log\lVert x\rVert-\log\lVert y\rVert)\le\max(0,-\log\lVert x\rVert)+\max(0,-\log\lVert y\rVert)`$. By induction, $`v_\ell^+`$ of a finite product is at most the sum of the $`v_\ell^+`$ of the factors.
- (V2) If $`\lVert y\rVert\le\lVert x\rVert`$, then $`v_\ell^+(x)\le v_\ell^+(y)`$. If $`y=0`$ this is clear. Otherwise $`0<\lVert y\rVert\le\lVert x\rVert`$, so $`-\log\lVert x\rVert\le-\log\lVert y\rVert`$, and $`t\mapsto\max(0,t)`$ is monotone.
- (V3) Let $`0<\lVert y\rVert\le1`$ and let $`c\ge0`$ be real. If $`v_\ell^+(x)\le c+v_\ell^+(y)`$, then $`\ell^{-c}\lVert y\rVert\le\lVert x\rVert`$. Indeed $`v_\ell^+(y)=-\log\lVert y\rVert`$ is finite, so $`v_\ell^+(x)<\infty`$ and $`x\ne0`$. If $`\lVert x\rVert\ge1`$, then $`\ell^{-c}\lVert y\rVert\le1\le\lVert x\rVert`$. Otherwise $`-\log\lVert x\rVert\le c-\log\lVert y\rVert`$, which is $`\lVert x\rVert\ge\ell^{-c}\lVert y\rVert`$.
- (V4) Let $`c\ge0`$. If $`\ell^{-c}\le\lVert x\rVert`$, then $`v_\ell^+(x)\le c`$. Indeed $`\lVert x\rVert>0`$. If $`\lVert x\rVert\ge1`$ then $`v_\ell^+(x)=0\le c`$; otherwise $`v_\ell^+(x)=-\log\lVert x\rVert\le c`$.

**Claim 1 (powers of weighted characters).** Let $`\mu\in\widehat{[U(1)]}`$ [have weight](../definitions/grh_has_weight.md) $`e`$ with tame residue characters $`\beta=(\beta_w)_w`$, and let $`n\in\{1,-1\}`$. Put $`\beta^{1}=\beta`$, and let $`\beta_w^{-1}(a)=\beta_w(a)^{-1}`$ for $`a\ne0`$, $`\beta_w^{-1}(0)=0`$. Then $`\mu^n`$ lies in $`\widehat{[U(1)]}`$ and has weight $`ne`$ with tame residue characters $`\beta^n`$. Moreover $`\beta^n_w=1`$ if and only if $`\beta_w=1`$, and $`\mathrm{BC}(\mu^n)_f(x)=\mathrm{BC}(\mu)_f(x)^n`$ for every finite idele $`x`$.

*Proof.* For $`n=1`$ there is nothing to prove. Let $`n=-1`$. The pointwise inverse $`\mu^{-1}=\bar\mu`$ is continuous, circle-valued and trivial on the diagonal points of $`E`$. Each $`\beta_w^{-1}`$ is a multiplicative character of $`k_w`$ by (F3), and $`\beta_w^{-1}=1`$ if and only if $`\beta_w=1`$, by (F3) again: both are determined by their restrictions to $`k_w^\times`$, and the inverse of a homomorphism is trivial exactly when the homomorphism is. So $`S=\{w:\beta^{-1}_w\ne1\}=\{w:\beta_w\ne1\}`$ is finite. Let $`u\in U`$ with $`u_f\in\widehat{\mathcal O}_E`$. By (F2) every $`\mathrm{red}_w(u_f)`$ lies in $`k_w^\times`$, so every factor $`\beta_w(\mathrm{red}_w(u_f))`$ is nonzero, and it equals $`1`$ for $`w\notin S`$. Hence the finite-support product is the product over $`S`$, and

```math
\mu^{-1}(u)=\prod_{v\in V}u_v^{-e(v)}\prod_{w\in S}\beta_w\bigl(\mathrm{red}_w(u_f)\bigr)^{-1}=\prod_{v\in V}u_v^{-e(v)}\prod_w^{\mathrm{fin}}\beta^{-1}_w\bigl(\mathrm{red}_w(u_f)\bigr),
```

using $`u_v\ne0`$ by (F2). Finally $`\mathrm{BC}(\mu^{-1})_f(x)=\mu^{-1}(\delta(x))=\mathrm{BC}(\mu)_f(x)^{-1}`$. $`\square`$

**Claim 2 (auxiliary sets).** (a) Every chosen place lies in $`\mathrm{Bad}`$. (b) If $`J`$ is [auxiliary](../definitions/grh_is_auxiliary.md) for $`\mathrm{Bad}`$, then $`\gcd(\ell,N_J)=1`$ and $`\gcd(g_0g_1N_D,N_J)=1`$. (c) If $`J`$ is a finite set of finite places, $`P\notin J`$ is a finite place, and $`J\cup\{P\}`$ is auxiliary for $`\mathrm{Bad}`$, then $`J`$ is auxiliary for $`\mathrm{Bad}`$, $`\ell\notin\mathfrak p_P`$, neither $`P`$ nor $`\bar P`$ is chosen, and $`\bar P\notin J`$.

*Proof.* (a) If $`w`$ is chosen, then by [the description of chosen places](grh_is_chosen_iff.md) some $`g_i`$ lies in $`\mathfrak p_w`$, hence so does its multiple $`\ell g_0g_1N_D`$, and $`w\in\mathrm{Bad}`$ by the definition of the [bad places](../definitions/grh_bad_places.md).

(b) Let $`w\in J`$. Then $`q_w`$ is prime and $`w\notin\mathrm{Bad}`$. The element $`q_w\cdot1`$ lies in $`\mathfrak p_w`$, because $`q_w`$ is the order of the additive group $`\mathcal O_E/\mathfrak p_w`$. If $`q_w`$ divided $`\ell g_0g_1N_D`$, then $`\ell g_0g_1N_D\cdot1\in q_w\mathcal O_E\subseteq\mathfrak p_w`$ and $`w\in\mathrm{Bad}`$, a contradiction. So the prime $`q_w`$ divides neither $`\ell`$ nor $`g_0g_1N_D`$, and is coprime to both. An integer coprime to every factor of a finite product is coprime to the product (the empty product is $`1`$).

(c) Let $`v\in J`$. Since $`v\in J\cup\{P\}`$, we get $`v\notin\mathrm{Bad}`$, $`q_v`$ prime, $`\bar v\notin J\cup\{P\}\supseteq J`$ and $`\bar v\notin\mathrm{Bad}`$; so $`J`$ is auxiliary. Applying the definition to $`P\in J\cup\{P\}`$ gives $`P\notin\mathrm{Bad}`$, $`\bar P\notin J\cup\{P\}`$ (so $`\bar P\notin J`$) and $`\bar P\notin\mathrm{Bad}`$. If $`\ell\in\mathfrak p_P`$, then $`\ell g_0g_1N_D\in\mathfrak p_P`$ and $`P\in\mathrm{Bad}`$; so $`\ell\notin\mathfrak p_P`$. By (a), neither $`P`$ nor $`\bar P`$ is chosen. $`\square`$

**Claim 3 (tame characters supported on an auxiliary set).** Let $`J`$ be auxiliary for $`\mathrm{Bad}`$, let $`\tau\in\mathrm{Tame}(D)`$ satisfy $`\alpha_{\tau,w}=1`$ for all $`w\notin J`$, and let $`n\in\{1,-1\}`$. Then

```math
\vartheta_J(\tau,n)=\bigl(\mu_\tau^{\,n},\,J,\,\alpha_\tau^{\,n}\bigr)
```

is an element of $`\mathrm{Tame}(D)`$ with set of places $`J`$ and level norm $`N_J`$. If moreover $`\tau`$ is a twist with $`Q_\tau=J`$, then $`\vartheta_J(\tau,n)`$ is a twist.

*Proof.* By Claim 1 with $`e=0`$, $`\mu_\tau^n`$ has weight $`n\cdot0=0`$ and tame residue characters $`\alpha_\tau^n`$, and $`\alpha_{\tau,w}^n=1`$ for $`w\notin J`$. For $`w\in J`$ we have $`\bar w\notin J`$ because $`J`$ is auxiliary, and $`\gcd(g_0g_1N_D,N_J)=1`$ by Claim 2(b). These are all the conditions of a weight-zero tame character. If $`\tau`$ is a twist with $`Q_\tau=J`$, then $`\alpha_{\tau,w}\ne1`$ for $`w\in J`$, hence $`\alpha^n_{\tau,w}\ne1`$ by Claim 1. $`\square`$

For $`J`$ auxiliary put $`\vartheta^0_J=\vartheta_J(\mathbf 1,1)=(1,J,1)`$. Note that $`\vartheta^0_\varnothing=\mathbf 1`$; the empty set is auxiliary for every set.

**Claim 4 (Hilbert 90 representatives).** For every $`u\in U`$ there is $`y\in\mathbb A_{E,f}^\times`$ with $`u_f=y\bar y^{-1}`$. For any such $`y`$ and every $`\tau\in\mathrm{Tame}(D)`$, $`\mu_\tau(u)=\mu_\tau(\delta(y))`$.

*Proof.* Complex conjugation $`\sigma`$ is an automorphism of $`E`$ over $`\mathbb Q`$ of order $`2`$, and $`\prod_{i=0}^{1}\sigma^i(u_f)=u_f\bar u_f=1`$ by (F2). [Hilbert's Theorem 90 for finite ideles](grh_hilbert90_finite_idele.md), applied with $`K=\mathbb Q`$ and $`L=E`$, gives $`y\in\mathbb A_{E,f}^\times`$ with $`u_f\bar y=y`$, that is, $`u_f=y\bar y^{-1}`$. Now let $`y`$ be any such element and put $`u'=u\,\delta(y)^{-1}\in U`$. Then $`u'_\infty=u_\infty`$ and $`u'_f=u_f(y\bar y^{-1})^{-1}=1\in\widehat{\mathcal O}_E`$. Since $`\mu_\tau`$ has weight $`0`$ with residue characters $`\alpha_\tau`$, and $`\alpha_{\tau,w}(1)=1`$ for every $`w`$,

```math
\mu_\tau(u')=\prod_{v\in V}u_v^{0}\prod_w^{\mathrm{fin}}\alpha_{\tau,w}(1)=1 .
```

Hence $`\mu_\tau(u)=\mu_\tau(u')\,\mu_\tau(\delta(y))=\mu_\tau(\delta(y))`$. $`\square`$

**Claim 5 (the inverse avatar at an Artin class).** Let $`\tau\in\mathrm{Tame}(D)`$. Then $`\psi_\tau`$ takes values in $`\overline{\mathbb Q}_\ell^\times`$ and is multiplicative on $`G`$, so $`\psi_\tau(h^n)=\psi_\tau(h)^n`$ for $`h\in G`$ and $`n\in\mathbb Z`$. If $`x\in\mathbb A_{E,f}^\times`$ and $`g\in G`$ satisfy $`\mathrm{Art}(x)=[g]`$, then

```math
\psi_\tau(g)=\iota\bigl(\mu_\tau(\delta(x))\bigr)^{-1}.
```

*Proof.* By the definition of the inverse avatar, $`\psi_\tau`$ is the $`\ell`$-adic [avatar](../definitions/grh_avatar.md) $`\mathrm{av}(\theta,m)`$, followed by the inclusion of $`\overline{\mathbb Q}_\ell^\times`$ in $`\overline{\mathbb Q}_\ell`$. Here $`(\theta,m)=\nu^{\mathrm{alg}}_{0,0}`$ is the [algebraic Hecke character attached to](../definitions/grh_has_weight_to_algebraic.md) $`\nu=\mu_\tau^{-1}`$ using the Weil datum $`\mathcal W_E`$, where $`\nu`$ has weight $`0`$ and residue characters $`\alpha_\tau^{-1}`$ by Claim 1. The avatar is a homomorphism into the group $`\overline{\mathbb Q}_\ell^\times`$, which gives the first assertion. With $`k=j=0`$ the finite character is $`\theta(x)=\nu(\delta(x))\upsilon(\cdot)^{0}(\sqrt{|x|_{\mathbb A_f}})^{0}=\mu_\tau(\delta(x))^{-1}`$, and the infinity type is $`m=0`$. The defining property of the avatar gives $`\psi_\tau(g)=\iota(\theta(x))\prod_\sigma(\cdot)^{0}=\iota(\mu_\tau(\delta(x)))^{-1}`$. $`\square`$

**Step 1 (construction of the values).** Apply [the integral interpolating function lemma](grh_exists_is_integral_measure.md) to the ramified pair $`p`$ (its residue characters of tame characters are our $`\alpha_\vartheta`$). It gives $`F\colon\mathrm{Tame}(D)\to\mathbb C`$, $`K\subseteq\{0,1\}`$ and $`m\in\mathbb N`$ with:

- (P1) $`F(\mathbf 1)\ne0`$;
- (P2) for every $`\vartheta`$ there are a finite set $`\alpha`$, points $`u(a)\in U`$ and coefficients $`c(a)\in\mathbb C^{\mathrm{int},N(\vartheta)}`$ with $`F(\vartheta')=\sum_ac(a)\mu_{\vartheta'}(u(a))`$ whenever $`Q_{\vartheta'}=Q_\vartheta`$;
- (P3) if $`v\notin Q_\vartheta`$, $`Q_{\vartheta'}=Q_\vartheta\cup\{v\}`$, $`\mu_{\vartheta'}=\mu_\vartheta`$ and $`\alpha_{\vartheta'}=\alpha_\vartheta`$, then

  $`\displaystyle F(\vartheta')=F(\vartheta)\prod_{k\in K}\prod_{\varepsilon\in\{1,-1\}}\Bigl(1-\mathrm{BC}(\nu_p\mu_\vartheta)(\varpi_v)^{\varepsilon}\,q_v^{-(z_p-k)}\Bigr);`$

- (P4) for every twist $`\vartheta`$, $`F(\vartheta)=F(\mathbf 1)\,N(\vartheta)^m\rho_p(\vartheta,1)^{m+1}`$.

For every finite set $`J`$ auxiliary for $`\mathrm{Bad}`$, apply (P2) to $`\vartheta^0_J`$ (Claim 3). This gives a finite set $`\alpha_J`$, points $`u_{J,a}\in U`$ and coefficients $`\beta_{J,a}\in\mathbb C^{\mathrm{int},N_J}`$ with

```math
F(\vartheta')=\sum_{a\in\alpha_J}\beta_{J,a}\,\mu_{\vartheta'}(u_{J,a})\qquad\text{for all }\vartheta'\in\mathrm{Tame}(D)\text{ with }Q_{\vartheta'}=J. \qquad(1)
```

For each $`a\in\alpha_J`$ choose, by Claim 4, $`y_{J,a}\in\mathbb A_{E,f}^\times`$ with $`(u_{J,a})_f=y_{J,a}\bar y_{J,a}^{-1}`$. Then choose $`g_{J,a}\in G`$ with $`[g_{J,a}]=\mathrm{Art}(y_{J,a})`$, which is possible because the quotient map $`G\to G^{\mathrm{ab}}`$ is surjective. For every finite set $`I`$ of finite places and every monoid homomorphism $`\chi\colon G\to\overline{\mathbb Q}_\ell`$ define

```math
\mathrm{val}(I,\chi)=\begin{cases}\displaystyle\sum_{a\in\alpha_I}\iota(\beta_{I,a})\,\chi\bigl(g_{I,a}^{-s}\bigr),&I\text{ auxiliary for }\mathrm{Bad},\\[1ex] 0,&\text{otherwise.}\end{cases}
```

**Claim 6 (integral coefficients).** For $`J`$ auxiliary and $`a\in\alpha_J`$, $`\lVert\iota(\beta_{J,a})\rVert\le1`$.

*Proof.* The map $`j\circ\iota\colon\mathbb C\to\mathbb C_\ell`$ is a ring homomorphism, and $`\gcd(\ell,N_J)=1`$ by Claim 2(b). By the definition of $`\mathbb C^{\mathrm{int},N_J}`$ [↗](../definitions/grh_integral_away.md), $`\lVert j(\iota(\beta_{J,a}))\rVert\le1`$, and $`j`$ is isometric by (N1). $`\square`$

**Claim 7 (values at inverse avatars).** Let $`J`$ be auxiliary and let $`\tau\in\mathrm{Tame}(D)`$ satisfy $`\alpha_{\tau,w}=1`$ for $`w\notin J`$. Then $`\mathrm{val}(J,\psi_\tau)=\iota\bigl(F(\vartheta_J(\tau,s))\bigr)`$.

*Proof.* Fix $`a\in\alpha_J`$. By Claim 5 with $`x=y_{J,a}`$ and $`g=g_{J,a}`$, and by Claim 4,

```math
\psi_\tau(g_{J,a})=\iota\bigl(\mu_\tau(\delta(y_{J,a}))\bigr)^{-1}=\iota\bigl(\mu_\tau(u_{J,a})\bigr)^{-1},
```

so $`\psi_\tau(g_{J,a}^{-s})=\iota(\mu_\tau(u_{J,a}))^{s}=\iota(\mu_\tau^{s}(u_{J,a}))`$. Summing and using that $`\iota`$ is additive and multiplicative,

```math
\mathrm{val}(J,\psi_\tau)=\iota\Bigl(\sum_{a\in\alpha_J}\beta_{J,a}\,\mu_\tau^{s}(u_{J,a})\Bigr)=\iota\bigl(F(\vartheta_J(\tau,s))\bigr),
```

by (1) applied to $`\vartheta'=\vartheta_J(\tau,s)`$, which has $`Q=J`$ and underlying character $`\mu_\tau^s`$ (Claim 3). $`\square`$

**Claim 8 (the empty set).** $`\mathrm{val}(\varnothing,1)=\iota(F(\mathbf 1))`$ and $`0<\lVert\mathrm{val}(\varnothing,1)\rVert\le1`$.

*Proof.* The empty set is auxiliary, so $`\mathrm{val}(\varnothing,1)=\sum_a\iota(\beta_{\varnothing,a})=\iota(\sum_a\beta_{\varnothing,a})`$. By (1) with $`\vartheta'=\mathbf 1`$ (which has $`Q=\varnothing`$ and $`\mu=1`$), $`F(\mathbf 1)=\sum_a\beta_{\varnothing,a}`$. It is nonzero by (P1), and $`\iota`$ is injective. The bound follows from Claim 6 and the ultrametric inequality (an empty sum is $`0`$). $`\square`$

**Step 2 (the characters $`\nu_t`$).** By the definition of a [pair](../definitions/grh_data_pair.md), $`\nu_p`$ has weight $`-c_p`$ with residue characters $`\psi_p`$, and $`\psi_{p,w}=1`$ for every finite place $`w`$ that is not chosen. For $`t=(i,e)\in T=\{0,1\}\times\{1,-1\}`$, Claim 1 shows that $`\nu_p^e`$ has weight $`-ec_p`$ with residue characters $`\psi_p^e`$. Let $`\theta_t`$ be the finite character of the [algebraic Hecke character](../definitions/grh_has_weight_to_algebraic.md) $`(\nu_p^e)^{\mathrm{alg}}_{0,\,i-z_p}`$ formed using the Weil datum $`\mathcal W_E`$, that is, with $`k=0`$ and $`j=i-z_p`$. Let $`\nu_t\colon G\to\overline{\mathbb Q}_\ell^\times`$ be its $`\ell`$-adic [avatar](../definitions/grh_avatar.md). Since $`\upsilon^{-0}=1`$ and $`(\sqrt{|x|_{\mathbb A_f}})^{2j}=|x|_{\mathbb A_f}^{j}`$,

```math
\theta_t(x)=\nu_p(\delta(x))^{e}\,|x|_{\mathbb A_f}^{\,i-z_p}\qquad(x\in\mathbb A_{E,f}^\times). \qquad(2)
```

**Claim 9 (local values of $`\theta_t`$).** Let $`t=(i,e)\in T`$.
(a) If $`v`$ is a finite place such that neither $`v`$ nor $`\bar v`$ is chosen, then $`\theta_t`$ is unramified at $`v`$ and $`\theta_t([\varpi_v]_v)=\lambda_v^{e}\,q_v^{\,z_p-i}`$, where $`\lambda_v=\mathrm{BC}(\nu_p)(\varpi_v)`$.
(b) If $`w`$ is chosen and $`u\in E_w^\times`$ has $`v_w(u)=1`$, then $`\theta_t([u]_w)=\psi_{p,w}(\mathrm{red}_w u)^{e}`$.

*Proof.* (a) Here $`\psi_{p,v}=\psi_{p,\bar v}=1`$, hence $`(\psi_p^e)_v=(\psi_p^e)_{\bar v}=1`$ by Claim 1. [The unramifiedness of the associated algebraic character](grh_char_unramified_at_to_algebraic.md), applied to $`\nu_p^e`$ with the Weil datum $`\mathcal W_E`$, shows that $`\theta_t`$ is unramified at $`v`$. By (2) and $`|[\varpi_v]_v|_{\mathbb A_f}=q_v^{-1}`$, $`\theta_t([\varpi_v]_v)=\lambda_v^e(q_v^{-1})^{i-z_p}=\lambda_v^eq_v^{z_p-i}`$.

(b) By (2) and $`|[u]_w|_{\mathbb A_f}=1`$, $`\theta_t([u]_w)=\nu_p^e(\delta([u]_w))=\mathrm{BC}(\nu_p^e)_f([u]_w)`$. By [the conjugate of a chosen place](grh_not_star.md), $`\bar w`$ is not chosen. Hence $`\bar w\ne w`$ and $`\psi_{p,\bar w}=1`$, so $`(\psi^e_p)_{\bar w}=1`$. [Base change on local units at a split place](grh_base_change_fin_part_loc_idele.md), applied to $`\nu_p^e`$, gives $`\mathrm{BC}(\nu_p^e)_f([u]_w)=\psi^e_{p,w}(\mathrm{red}_wu)=\psi_{p,w}(\mathrm{red}_wu)^e`$, since $`\mathrm{red}_wu\ne0`$. $`\square`$

**Claim 10 (values at Frobenius elements).** Let $`P`$ be a finite place with $`\ell\notin\mathfrak p_P`$, let $`A`$ be a valuation subring of $`\Omega`$ lying over $`P`$, and let $`\varphi\in G`$ stabilize $`A`$ with $`v_A(\varphi(x)-x^{q_P})<1`$ for all $`x\in A`$. If $`(\theta,n)`$ is an algebraic Hecke character of $`E`$ whose finite character $`\theta`$ is unramified at $`P`$, then $`\mathrm{av}(\theta,n)(\varphi)=\iota\bigl(\theta([\varpi_P]_P)\bigr)^{-1}`$.

*Proof.* Put $`s_0=\varphi^{-1}`$. Then $`s_0^{-1}=\varphi`$ stabilizes $`A`$, and $`\varphi(x)\equiv x^{q_P}`$ modulo the maximal ideal of $`A`$ for all $`x\in A`$. By [the avatar at geometric Frobenius](grh_avatar_frob.md), $`\mathrm{av}(\theta,n)(\varphi^{-1})=\iota(\theta([\varpi_P]_P))`$. The avatar is a homomorphism into $`\overline{\mathbb Q}_\ell^\times`$, so $`\mathrm{av}(\theta,n)(\varphi)`$ is the inverse of this value. $`\square`$

**Step 3 ($`(\nu,\mathrm{val})`$ is a family for $`\mathrm{Bad}`$).**

*Condition 1.* Each $`\nu_t`$ is an avatar, and avatars are continuous by definition.

*Condition 2.* Let $`I`$ be auxiliary. Take $`\alpha=\alpha_I`$, $`g(a)=g_{I,a}^{-s}`$ and $`c(a)=\iota(\beta_{I,a})`$. Then $`\lVert c(a)\rVert\le1`$ by Claim 6, and $`\mathrm{val}(I,\chi)=\sum_ac(a)\chi(g(a))`$ for every $`\chi`$ by definition.

*Condition 4.* $`\mathrm{val}(\varnothing,1)\ne0`$ by Claim 8.

*Condition 3.* Let $`I`$, $`P\notin I`$, $`\chi`$, $`A`$, $`\varphi`$ and $`c\ge0`$ be as in condition 3, with $`v_\ell^+(1-\nu_t(\varphi)\chi(\varphi)^{e'})\le c`$ for all $`t\in T`$ and $`e'\in\{1,-1\}`$. By Claim 2(c), $`I`$ is auxiliary, $`\ell\notin\mathfrak p_P`$, neither $`P`$ nor $`\bar P`$ is chosen, and $`\bar P\notin I`$. By [the realization](grh_exists_tame_char_inv_avatar_eq.md) of $`U(1)`$-characters as inverse avatars, there is $`\tau\in\mathrm{Tame}(D)`$ with $`Q_\tau=I`$ and $`\chi=\psi_\tau`$. Then $`\alpha_{\tau,w}=1`$ for every $`w\notin I`$, in particular for $`w=P`$ and $`w=\bar P`$. Put $`\vartheta=\vartheta_I(\tau,s)`$ and $`\vartheta'=\vartheta_{I\cup\{P\}}(\tau,s)`$, both in $`\mathrm{Tame}(D)`$ by Claim 3. By Claim 7,

```math
\mathrm{val}(I,\chi)=\iota(F(\vartheta)),\qquad\mathrm{val}(I\cup\{P\},\chi)=\iota(F(\vartheta')).
```

The pair $`\vartheta,\vartheta'`$ satisfies the hypotheses of (P3) with $`v=P`$: $`P\notin I=Q_\vartheta`$, $`Q_{\vartheta'}=I\cup\{P\}`$, and both have underlying character $`\mu_\tau^s`$ and residue characters $`\alpha_\tau^s`$. Put $`\lambda=\mathrm{BC}(\nu_p)(\varpi_P)`$ and $`\kappa=\mathrm{BC}(\mu_\tau)(\varpi_P)`$, nonzero complex numbers of modulus $`1`$. Since $`\mathrm{BC}`$ is multiplicative, $`\mathrm{BC}(\nu_p\mu_\tau^s)(\varpi_P)=\lambda\kappa^s`$, and (P3) reads

```math
F(\vartheta')=F(\vartheta)\prod_{k\in K}\prod_{\varepsilon\in\{1,-1\}}f_{k,\varepsilon},\qquad f_{k,\varepsilon}=1-\lambda^{\varepsilon}\kappa^{s\varepsilon}q_P^{\,k-z_p}.
```

We identify $`\iota(f_{k,\varepsilon})`$. First, by Claim 9(a) with $`t=(k,-\varepsilon)`$ and Claim 10,

```math
\nu_{(k,-\varepsilon)}(\varphi)=\iota\bigl(\lambda^{-\varepsilon}q_P^{\,z_p-k}\bigr)^{-1}=\iota\bigl(\lambda^{\varepsilon}q_P^{\,k-z_p}\bigr).
```

Second, $`\chi=\psi_\tau`$ is the avatar of $`(\mu_\tau^{-1})^{\mathrm{alg}}_{0,0}`$ (proof of Claim 5), whose finite character is $`x\mapsto\mu_\tau(\delta(x))^{-1}`$. Since $`\mu_\tau^{-1}`$ has residue characters $`\alpha_\tau^{-1}`$ and $`\alpha^{-1}_{\tau,P}=\alpha^{-1}_{\tau,\bar P}=1`$, this character is unramified at $`P`$, again by [the unramifiedness of the associated algebraic character](grh_char_unramified_at_to_algebraic.md). Its value at $`[\varpi_P]_P`$ is $`\kappa^{-1}`$, so Claim 10 gives $`\chi(\varphi)=\iota(\kappa^{-1})^{-1}=\iota(\kappa)`$. Therefore

```math
1-\nu_{(k,-\varepsilon)}(\varphi)\,\chi(\varphi)^{s\varepsilon}=1-\iota\bigl(\lambda^{\varepsilon}\kappa^{s\varepsilon}q_P^{\,k-z_p}\bigr)=\iota(f_{k,\varepsilon}).
```

Since $`(k,-\varepsilon)\in T`$ and $`s\varepsilon\in\{1,-1\}`$, the hypothesis gives $`v_\ell^+(\iota(f_{k,\varepsilon}))\le c`$. Applying $`\iota`$ to (P3) gives $`\mathrm{val}(I\cup\{P\},\chi)=\mathrm{val}(I,\chi)\prod_{k,\varepsilon}\iota(f_{k,\varepsilon})`$. By (V1),

```math
v_\ell^+\bigl(\mathrm{val}(I\cup\{P\},\chi)\bigr)\le v_\ell^+\bigl(\mathrm{val}(I,\chi)\bigr)+\sum_{k\in K}\sum_{\varepsilon}v_\ell^+(\iota(f_{k,\varepsilon}))\le v_\ell^+\bigl(\mathrm{val}(I,\chi)\bigr)+2|K|\,c,
```

and $`2|K|c\le4c\le8c`$ because $`|K|\le2`$ and $`c\ge0`$.

**Step 4 (the bound at the tame generator).** Let $`A_w`$ be the [chosen valuation subring](../definitions/grh_place_over.md) of $`\Omega`$ over $`w`$, let $`D_w\subseteq G`$ be its stabilizer and $`I_w\subseteq D_w`$ its inertia group, and let $`\sigma_w\in I_w`$ be the [chosen tame generator](../definitions/grh_tame_generator.md).

**Claim 11 ($`A_w`$ lies over $`w`$).** For $`x\in\mathcal O_E`$, $`v_{A_w}(x)<1`$ if and only if $`x\in\mathfrak p_w`$.

*Proof.* By the definition of $`A_w`$ it suffices to exhibit one valuation subring $`B`$ of $`\Omega`$ with this property. Let $`\mathcal O_{(w)}`$ be the localization of $`\mathcal O_E`$ at $`\mathfrak p_w`$, the valuation ring of the $`w`$-adic valuation of $`E`$. Its maximal ideal meets $`\mathcal O_E`$ in $`\mathfrak p_w`$. The extension $`\Omega/E`$ is normal and algebraic, $`\Omega`$ being an algebraic closure of $`\mathbb Q`$. By [the existence of extensions of places](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md) (item 1), there is a valuation ring $`B`$ of $`\Omega`$ with $`B\cap E=\mathcal O_{(w)}`$. If $`x\in\mathcal O_E\setminus\mathfrak p_w`$, then $`x^{-1}\in\mathcal O_{(w)}\subseteq B`$, so $`x`$ is a unit of $`B`$ and $`v_B(x)=1`$. If $`x\in\mathfrak p_w`$ and $`x`$ were a unit of $`B`$, then $`x^{-1}\in B\cap E=\mathcal O_{(w)}`$, so $`x`$ would be a unit of $`\mathcal O_{(w)}`$, which is false; hence $`x`$ lies in the maximal ideal of $`B`$ and $`v_B(x)<1`$. $`\square`$

**Claim 12 (roots of unity are residually distinct).** Let $`B`$ be a valuation subring of $`\Omega`$ and $`M\in\mathbb N`$ with $`v_B(M\cdot1)=1`$. If $`x,y\in\Omega`$ satisfy $`x^M=y^M=1`$ and $`v_B(x-y)<1`$, then $`x=y`$.

*Proof.* $`M\ne0`$, since $`v_B(0)=0`$. From $`v_B(y)^M=1`$ in the totally ordered value group, $`v_B(y)=1`$, and likewise $`v_B(x)=1`$. Put $`\xi=xy^{-1}`$. Then $`\xi^M=1`$, $`v_B(\xi)=1`$ and $`v_B(\xi-1)=v_B(x-y)<1`$. Suppose $`\xi\ne1`$. From $`(\xi-1)\sum_{h=0}^{M-1}\xi^h=\xi^M-1=0`$ we get $`\sum_{h=0}^{M-1}\xi^h=0`$, hence

```math
-M=\sum_{h=0}^{M-1}(\xi^h-1),\qquad \xi^h-1=(\xi-1)\sum_{r=0}^{h-1}\xi^r .
```

Each $`\xi^h-1`$ has $`v_B<1`$, because $`v_B(\xi-1)<1`$ and the second factor has $`v_B\le1`$. By the ultrametric inequality $`v_B(M)<1`$, a contradiction. So $`\xi=1`$. $`\square`$

**Claim 13 (a unit with tame Artin image).** There is $`u\in E_w^\times`$ with $`v_w(u)=1`$, $`\mathrm{Art}_{E_w,A_w}(u)=[\sigma_w]_{D_w}`$ (the [local Artin map](../definitions/grh_local_artin.md)), and such that $`\gamma=\mathrm{red}_w(u)`$ generates the cyclic group $`k_w^\times`$.

*Proof.* The group $`G`$ with its Krull topology is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/E`$, and $`A_w`$ lies over $`w`$ by Claim 11. Since $`\sigma_w^{-1}\in I_w`$, the element $`\sigma_w^{-1}`$ stabilizes $`A_w`$ and acts on its residue field as $`a\mapsto a=a^{q_w^0}`$. [The realization of Frobenius powers](grh_exists_local_artin_eq.md), with $`g=\sigma_w`$, $`q=1`$ and $`n=0`$, gives $`u\in E_w^\times`$ with $`v_w(u)=\exp(0)=1`$ and $`\mathrm{Art}_{E_w,A_w}(u)=[\sigma_w]`$.

Put $`M=q_w-1\ge1`$. Since $`q_w\cdot1\in\mathfrak p_w`$, Claim 11 gives $`v_{A_w}(q_w)<1`$, so $`v_{A_w}(M)=v_{A_w}(-1)=1`$ by the strict ultrametric inequality. By the defining property of the tame generator for $`n=M`$, there are $`\pi\in E^\times`$ and $`y\in\Omega`$ such that $`\pi`$ is a uniformizer for $`A_w`$ (in the sense recorded there), $`y^M=\pi`$, and $`\zeta=\sigma_w(y)/y`$ is a primitive $`M`$-th root of unity. Since $`\sigma_w`$ fixes $`E`$, $`y\ne0`$ and $`\zeta^M=\sigma_w(y^M)/y^M=1`$. Moreover $`v_{A_w}(\zeta)=1`$, so $`\zeta\in A_w`$. Because $`\sigma_w`$ acts trivially on the residue field, $`v_{A_w}(\sigma_w(\zeta)-\zeta)<1`$, and $`\sigma_w(\zeta)^M=1`$; by Claim 12, $`\sigma_w(\zeta)=\zeta`$. By induction $`\sigma_w^h(y)=\zeta^hy`$ for all $`h\ge0`$, since $`\sigma_w^{h+1}(y)=\sigma_w(\zeta^hy)=\zeta^h\zeta y`$.

Let $`r`$ be the order of $`\gamma=\mathrm{red}_w(u)`$ in $`k_w^\times`$; then $`r\mid M`$ by Lagrange's theorem. The unit $`u^r`$ has $`v_w(u^r)=1`$ and $`\mathrm{Art}_{E_w,A_w}(u^r)=[\sigma_w]^r=[\sigma_w^r]`$, and $`\sigma_w^r\in D_w`$. By [the tame symbol formula](grh_local_artin_tame_symbol.md) applied to $`s=\sigma_w^r`$, $`u^r`$, $`\pi`$, $`y`$ and $`x=1`$:

```math
v_w(u^r-1)<1\iff v_{A_w}\Bigl(\frac{\sigma_w^r(y)}{y}-1\Bigr)<1 .
```

The left side holds because $`\gamma^r=1`$. So $`v_{A_w}(\zeta^r-1)<1`$, and Claim 12 (both $`\zeta^r`$ and $`1`$ are $`M`$-th roots of unity) gives $`\zeta^r=1`$. Since $`\zeta`$ is primitive, $`M\mid r`$. Hence $`r=M=|k_w^\times|`$, and $`\gamma`$ generates $`k_w^\times`$. $`\square`$

**Claim 14.** If $`M\ge1`$, $`\zeta\in\overline{\mathbb Q}_\ell`$, $`\zeta^M=1`$ and $`\zeta\ne1`$, then $`\lVert M\rVert\le\lVert\zeta-1\rVert`$.

*Proof.* As in Claim 12, $`\sum_{h=0}^{M-1}\zeta^h=0`$, so

```math
M=\sum_{h=0}^{M-1}(1-\zeta^h)=(1-\zeta)\,S,\qquad S=\sum_{h=1}^{M-1}\sum_{r=0}^{h-1}\zeta^r .
```

By (N3), $`\lVert\zeta\rVert=1`$, so $`\lVert S\rVert\le1`$ by the ultrametric inequality, and $`\lVert M\rVert=\lVert1-\zeta\rVert\lVert S\rVert\le\lVert\zeta-1\rVert`$. $`\square`$

Now let $`t=(i,e)\in T`$. Take $`u`$ and $`\gamma`$ from Claim 13. Since $`A_w`$ lies over $`w`$ (Claim 11), $`\ell\notin\mathfrak p_w`$, $`\sigma_w\in D_w`$ and $`\mathrm{Art}_{E_w,A_w}(u)=[\sigma_w]`$, [the avatar on a local Artin class](grh_avatar_local_artin.md) and Claim 9(b) give

```math
\nu_t(\sigma_w)=\iota\bigl(\theta_t([u]_w)\bigr)=\iota\bigl(\psi_{p,w}(\gamma)\bigr)^{e}=:\zeta_t .
```

Put $`M=q_w-1`$. By (F3), $`\psi_{p,w}(\gamma)^M=1`$, so $`\zeta_t^M=1`$. The pair is ramified and $`w`$ is chosen, so $`\psi_{p,w}\ne1`$. If $`\psi_{p,w}(\gamma)=1`$, then $`\psi_{p,w}`$ would be trivial on $`k_w^\times=\langle\gamma\rangle`$, hence $`\psi_{p,w}=1`$ by (F3), a contradiction. As $`\iota`$ is injective with $`\iota(1)=1`$ and $`e=\pm1`$, $`\zeta_t\ne1`$. Claim 14 gives $`\lVert q_w-1\rVert\le\lVert\nu_t(\sigma_w)-1\rVert`$, and (V2) gives

```math
v_\ell^+\bigl(\nu_t(\sigma_w)-1\bigr)\le v_\ell^+(q_w-1).
```

**Step 5 (the ratio bound).** Let $`\tau`$ be a twist with $`Q_\tau`$ auxiliary for $`\mathrm{Bad}`$, let $`c\ge0`$, and assume $`v_\ell^+(\mathrm{val}(Q_\tau,\psi_\tau))\le c+v_\ell^+(\mathrm{val}(\varnothing,1))`$. Put $`\vartheta=\vartheta_{Q_\tau}(\tau,s)`$. By Claim 3 it is a twist, with $`Q_\vartheta=Q_\tau`$, $`\mu_\vartheta=\mu_\tau^s`$ and $`N(\vartheta)=N_{Q_\tau}`$. Hence $`\rho_p(\vartheta,1)=\rho_p(\tau,s)`$, directly from the definition of $`\rho_p`$. By Claim 7 and (P4),

```math
\mathrm{val}(Q_\tau,\psi_\tau)=\iota(F(\vartheta))=\iota(F(\mathbf 1))\;N_{Q_\tau}^{\,m}\;\iota\bigl(\rho_p(\tau,s)\bigr)^{m+1}.
```

By Claim 2(b) and (N2), $`\lVert N_{Q_\tau}\rVert=1`$. Put $`Y=\mathrm{val}(\varnothing,1)=\iota(F(\mathbf 1))`$, so that $`0<\lVert Y\rVert\le1`$ by Claim 8, and put $`r=\lVert\iota(\rho_p(\tau,s))\rVert`$. By (V3),

```math
\ell^{-c}\lVert Y\rVert\le\lVert\mathrm{val}(Q_\tau,\psi_\tau)\rVert=\lVert Y\rVert\,r^{m+1},
```

so $`\ell^{-c}\le r^{m+1}`$ after dividing by $`\lVert Y\rVert>0`$. If $`r\ge1`$, then $`v_\ell^+(\iota(\rho_p(\tau,s)))=0\le c`$. If $`r<1`$, then $`r^{m+1}\le r`$, so $`\ell^{-c}\le r`$, and (V4) gives $`v_\ell^+(\iota(\rho_p(\tau,s)))\le c`$.

**Conclusion.** Steps 1 and 3 give a family $`(\nu,\mathrm{val})`$ for $`\mathrm{Bad}`$ indexed by $`T=\{0,1\}\times\{1,-1\}`$. Step 4 gives the bound at $`\sigma_w`$ for every $`t\in T`$, and Step 5 gives the ratio bound for every twist with auxiliary set of places. $`\blacksquare`$

## Formalization

```lean
lemma exists_isFamily [PadicIso ℓ] {w} (hw : D.IsChosen w) (hℓ : w ∉ placesDividing _ ℓ) (p :
  D.Pair) s (hp : p.IsRamified) : ∃ ν val, IsFamily (T := Fin 2 × ℤˣ) (badPlaces D ℓ) ν val ∧
  (∀ i, ellVal ((ν i w.isPlaceOver_placeOver.tameGenerator).1 - 1) ≤ @ellVal ℓ _ (w.q - 1)) ∧ ∀ τ :
  D.Twist, IsAuxiliary (badPlaces D ℓ) τ.Q → ∀ c : NNReal, ellVal (val τ.Q τ.invAvatar) ≤
  c + ellVal (val ∅ 1) → ellVal (ιℓ (p.ratio τ s)) ≤ c := by
```
