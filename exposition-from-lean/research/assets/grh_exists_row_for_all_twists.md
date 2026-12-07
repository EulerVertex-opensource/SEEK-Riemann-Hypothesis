---
type: lemma
title: "A single Galois row for all tame twists"
status: draft
source:
  kind: note
depends_on: [grh_eventually_most_frobenii, grh_is_spherical_with_of_hecke_split, grh_chi_one_inv_spec, grh_twist_avatar, grh_tendsto_most_frobenii_at, grh_space_char_rank_twist, grh_gap_is_row, grh_omega_eq_one_of_not_is_chosen, grh_eventually_avatar_frob, grh_tendsto_charpoly_coeff, grh_dense_of_most_frobenii, grh_eventually_not_mem_star_not_mem, grh_hecke_gl_eq_sum, grh_coeff_hecke_poly, grh_alg_hecke_char_continuous_avatar, grh_avatar_local_artin, grh_card_res_field, grh_char_name_pow_eq_one, grh_coeff_ring_eventually_mem, grh_cyc_inv_eq_of_is_frob, grh_ell_val_mul_le, grh_ell_val_nat_cast, grh_exists_inertia_eigenvalues, grh_exists_local_artin_eq, grh_fin_place_is_place_over_place_over, grh_fin_place_q_eq_sqrt_sq, grh_frobenius_conj_pow_inj_on, grh_g_pow_sub_one_dvd_chosen_group_order, grh_gap_inst_weil_data_e, grh_is_apt_rank_one, grh_is_chosen_chosen_place, grh_is_place_over_valuation_nat_cast_lt_one_iff, grh_q_eq_g]
uses_definitions: [lib_base_change_u1_gl1, lib_algebraic_hecke_character, grh_is_apt, grh_is_labelled_column, grh_most_frobenii_at, grh_is_row_type, grh_rank_diff, grh_cm_sign, grh_has_row, grh_hecke_poly_eval, grh_frob_value, grh_has_weight_to_algebraic, grh_inv_avatar, grh_trivial_hecke, grh_at_unif, grh_aux_pair_2, grh_data_twist, grh_most_frobenii, grh_is_row_2, grh_data_tame_char, grh_form_v, grh_aux_pair_lifts, grh_normalised_rep, grh_chi_one_inv, grh_data_omega, grh_twisted_label, grh_place_at, grh_aux_pair_a, grh_aux_pair_b, grh_has_hecke_poly_at, grh_af, grh_attached, grh_avatar, grh_char_name, grh_chosen_group_order, grh_closure_place, grh_cm_conj, grh_coeff_ring, grh_conj_gal_2, grh_crude_unit, grh_cyc_char, grh_data_2, grh_data_e, grh_data_h, grh_data_level_places, grh_ell_val, grh_faithful_char, grh_gal_of_place, grh_has_weight, grh_hecke_char, grh_hecke_poly_2, grh_hecke_split, grh_id_or_conj_inv, grh_inertia_group, grh_inst_one_twist, grh_is_chosen, grh_is_column, grh_is_finite_type_at, grh_is_labelled_at_2, grh_is_place_over_2, grh_is_primitive_label, grh_is_tame_exponent, grh_loc_int_2, grh_local_artin, grh_max_compact_at, grh_parameters_2, grh_parameters_e, grh_parameters_k, grh_parameters_m_omega, grh_place_over, grh_poly_kills_at, grh_reduce_at_2, grh_res_field, grh_space_char, grh_splitting_char, grh_tame_generator, grh_uniformizer_2, grh_weil_data, grh_is_eigenform, grh_spherical_at, grh_hecke_coeff, grh_is_hecke_of_type_to_algebraic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_row_for_all_twists"
  module: "New.Selmer.RowsExist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RowsExist.lean"
  lines: "29-55"
  statement_hash: "e1264772ee86"
  proof_hash: "abd24f18333a"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data for $`P`$, and put $`E=E_D`$ and $`G=\mathrm{Gal}(\Omega/E)`$, where $`\Omega`$ is the fixed algebraic closure of $`\mathbb Q`$ and $`E`$ has its designated embedding into $`\Omega`$. Let $`r,n`$ be finite index sets and let $`O\in\mathcal{AP}(E,r,n)`$ be an auxiliary pair. Put $`M=|r|`$, $`N=|n|`$, and $`t=\Delta_O=N-M`$. Fix a prime $`\ell`$ and a ring isomorphism $`\iota_\ell:\mathbb C\simeq\overline{\mathbb Q}_\ell`$. Write $`k_w`$ for the residue field at a finite place $`w`$ of $`E`$.

For each $`i\in I_{\mathrm{ch}}(O)`$ let $`c_i\in k_{w^{\mathrm{ch}}_i}[X]`$, where $`w^{\mathrm{ch}}_i`$ is the chosen finite place of $`O`$ with index $`i`$. Assume $`\mathrm{is\,apt}(O,c,1)`$, with $`1`$ the trivial element of $`\mathrm{Twist}`$. Let $`b:\Sigma_f(E)\times\mathbb N\to\mathbb C`$, let $`J`$ assign a finite multiset of integers to every embedding $`\sigma:E\hookrightarrow\mathbb C`$, and let $`R:G\to\mathrm{GL}_r(\overline{\mathbb Q}_\ell)`$ be a group homomorphism. Assume $`\mathrm{is\,labelled\,column}(O,M,J,c,\varnothing,R)`$ and that, for every $`g\in G`$,

```math
\iota_\ell\bigl(b(w_x,1)\bigr)\longrightarrow\mathrm{tr}R(g)
\quad\text{along }\mathcal{F}^{\mathrm{loc}}(E,g).
```

A datum $`x`$ in this filter consists of a finite place $`w_x`$ of prime norm, a valuation subring of $`\Omega`$ above it, and a geometric Frobenius $`s_x`$ at that subring. The filter is the infimum of $`\mathcal{F}^{\mathrm{Frob}}(E)`$ and the pullback of the neighbourhood filter of $`g`$ along $`x\mapsto s_x`$. A set belongs to $`\mathcal{F}^{\mathrm{Frob}}(E)`$ if every nonempty open subset of $`G`$ contains a nonempty open subset $`U`$ such that, at all but finitely many finite places $`w`$, every datum above $`w`$ with Frobenius in $`U`$ belongs to that set.

For an embedding $`\sigma`$, write $`v_\sigma`$ for its infinite place and let $`\epsilon_\sigma`$ be $`1`$ if $`\sigma`$ is the chosen CM-type embedding at $`v_\sigma`$ and $`-1`$ otherwise. Define $`J^\ast(\sigma)`$ by applying the following map to each entry of $`J(\sigma)`$, with multiplicity:

```math
u\longmapsto u-\left(\left\lfloor\frac{M-t}{2}\right\rfloor-\epsilon_\sigma \mathrm{wt}_O(v_\sigma)\right).
```

Assume $`\mathrm{is\,row\,type}(D,M,t,J^\ast)`$. Then there exists a group homomorphism $`T:G\to\mathrm{GL}_r(\overline{\mathbb Q}_\ell)`$ with $`\mathrm{has\,row}(O,b,T)`$. This means that there exists a multiset family $`J_T`$ on the complex embeddings with $`\mathrm{is\,row}(D,t,J_T,T)`$ and that the same $`T`$ satisfies the following condition. For every $`\vartheta\in\mathrm{Tame}(D)`$, every $`V\in\mathcal{AP}(E,r,n)`$, every $`y\in\mathcal F_V`$, every $`H:\Sigma_f(E)\to\mathbb C[X]`$, and every group homomorphism $`S:G\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$, assume $`\mu_V=\mu_O\,\vartheta_{\mathrm{aut}}`$, where $`\mu_O`$ and $`\mu_V`$ are the characters of $`O`$ and $`V`$ and $`\vartheta_{\mathrm{aut}}`$ is the underlying automorphic character of $`\vartheta`$, $`\mathrm{Lifts}_V(y,b)`$, $`\mathrm{is\,eigenform}(y,H)`$, and $`\mathrm{Attached}(H,S)`$ with the identity map on $`G`$. Then for every $`g\in G`$,

```math
\mathrm{tr}\bigl(S^{\mathrm{norm}}_V(g)\bigr)
=\psi_{\vartheta,\iota_\ell}(g)\mathrm{tr}T(g)
+\sum_{e=0}^{\Delta_V-1}\chi_\ell(g)^{-e}.
```

Here $`S^{\mathrm{norm}}_V(g)=\chi_{V,\ell}^{-1}(g)S(g)`$ is the normalised representation ([Definition A.515](../definitions/grh_normalised_rep.md)), with $`\chi_{V,\ell}^{-1}`$ the normalizing character of $`V`$ ([Definition A.513](../definitions/grh_chi_one_inv.md)), $`\psi_{\vartheta,\iota_\ell}`$ is the $`\ell`$-adic avatar of the base change of the inverse character of $`\vartheta`$, $`\Delta_V`$ is the rank difference of $`V`$, and $`\chi_\ell`$ is the $`\ell`$-adic cyclotomic character.

## Proof

Write $`s_D\in\mathbb N`$ for the tower exponent of $`D`$. By
[Definition A.373](../definitions/grh_data_2.md) and [Definition A.351](../definitions/grh_data_e.md),
$`E=E_D=E(P,s_D)`$ is the cyclotomic splitting field over $`K_P=\mathbb Q(i\sqrt{d_P})`$ as in
[Definition A.367](../definitions/grh_parameters_e.md) and [The
imaginary quadratic field attached to the parameters](../definitions/grh_parameters_k.md).

For each infinite place $`v`$, the prescribed embedding is the unique embedding inducing $`v`$ that
extends the given inclusion $`K_P\hookrightarrow\mathbb C`$
([Definition A.523](../definitions/grh_is_row_type.md) and
[Definition A.513](../definitions/grh_chi_one_inv.md)). If $`\lambda:E\hookrightarrow\mathbb C`$ is the
fixed $`K_P`$-algebra embedding, the place correspondence in
[Isomorphism from infinite places to the Galois group](../definitions/grh_gal_of_place.md)
identifies this embedding with $`\Phi_v=\lambda\circ\sigma_v`$. The Weil existence result
[Weil data](grh_gap_inst_weil_data_e.md), applied to $`(P,s_D)`$, supplies $`\mathcal
W_E`$ for this CM type. Fix this datum, including its splitting character $`\upsilon`$, in the
sense of [Definition A.85](../definitions/grh_weil_data.md) and
[Splitting character of a CM number field](../definitions/grh_splitting_char.md). Use it for the
weighted-character construction, the inverse avatar of a tame character, the source and target
Hecke characters, and the normalizers.

By the parity condition of aptness ([Definition A.545](../definitions/grh_is_apt.md)), both $`M=|r|`$ and
$`t=\Delta_O=N-M`$ are positive odd integers. Thus $`N=M+t`$ is even and
$`a=(M-t)/2=\lfloor(M-t)/2\rfloor`$ is an integer.

Write $`\psi^O`$ for the tame part of $`\mu_O`$. The auxiliary pair supplies the weight
$`\mathrm{wt}_O`$, finite support of $`\psi^O`$, and the product formula for every norm-one
adele with integral finite part ([Definition A.409](../definitions/grh_aux_pair_2.md),
[Definition A.200](../definitions/grh_has_weight.md)). For such an adele $`u`$, each $`u_w`$ is a local unit
because $`u_w^{-1}=\overline{u_{\bar w}}`$ is integral as well. Thus every residue value in the
formula is nonzero. Inverting gives

```math
\mu_O^{-1}(u)=
\left(\prod_{v\mid\infty} u_v^{-\mathrm{wt}_O(v)}\right)
\prod_{w\nmid\infty}^{\mathrm{fin}}\bigl(\psi^O_w\bigr)^{-1}(u_w\bmod w).
```

Here the inverse residue characters are taken on $`k_w^\times`$ and extended by zero. They have
the same finite support, and $`\mu_O^{-1}`$ is continuous and trivial on diagonal norm-one points.
This establishes weight $`-\mathrm{wt}_O`$ and tame part $`(\psi^O)^{-1}`$. By the tame-part
condition of aptness and the definition of the trivial twist
([Definition A.545](../definitions/grh_is_apt.md), [Trivial
twist](../definitions/grh_inst_one_twist.md)), there is an integer $`1\le j_1\le m_D`$ with $`\psi^O_w=\omega_w^{j_1}`$ for every finite
place $`w`$. At every unchosen place $`\omega_w=1`$, so $`(\psi^O_w)^{-1}=1`$ there. Use the reduction
of [Definition A.108](../definitions/grh_reduce_at_2.md) and the finite-support product of
[Definition A.200](../definitions/grh_has_weight.md).

With $`\mathcal W_E`$ and this weight and tame part established, apply
[Algebraic Hecke character attached to a weighted
norm-one character](../definitions/grh_has_weight_to_algebraic.md) with $`(k,j)=(0,a)`$ to define $`\Theta=(\mu_O^{-1})^{\mathrm{alg}}_{0,a}`$. Its
infinity type at $`\sigma`$ is $`a-\epsilon_\sigma\mathrm{wt}_O(v_\sigma)`$. Let
$`\alpha:G\to\overline{\mathbb Q}_\ell^\times`$ be its $`\ell`$-adic avatar
([The $`p`$-adic avatar homomorphism for algebraic Hecke
characters](../definitions/grh_avatar.md)) and set $`T(g)=\alpha(g)R(g)`$. The factors are homomorphisms, and $`\alpha(g)`$ acts
by a scalar, so $`T`$ is a group homomorphism.

For any finite field $`\kappa`$ of cardinality $`q`$ with algebraic closure $`K=\overline{\kappa}`$,
the chosen multiplicative character $`\omega_\kappa\colon K\to\mathbb C`$
([Choice of a multiplicative character, injective when
possible](../definitions/grh_faithful_char.md)) is injective. Indeed, as in [Lemma A.548](grh_is_apt_rank_one.md), for each
$`m\ge 1`$ the roots of $`X^{q^{m!}}-X`$ in $`K`$ form a subfield $`F_m`$ of order $`q^{m!}`$ with
$`F_m\subseteq F_{m+1}`$ and $`K=\bigcup_{m\ge 1}F_m`$. Each $`F_m^\times`$ is cyclic of order
$`d_m=q^{m!}-1`$ with $`d_m\mid d_{m+1}`$. Choose the generators $`g_m`$ inductively. Given $`g_m`$ and
any generator $`h`$ of $`F_{m+1}^\times`$, write $`h^{d_{m+1}/d_m}=g_m^u`$ with $`\gcd(u,d_m)=1`$. The
Chinese remainder theorem gives $`u'\in\mathbb Z`$ with $`u'u\equiv 1\pmod{d_m}`$ and $`u'\equiv
1\pmod{p'}`$ for every prime $`p'\mid d_{m+1}`$ that does not divide $`d_m`$. Set $`g_{m+1}=h^{u'}`$,
so $`g_{m+1}^{d_{m+1}/d_m}=g_m`$. Defining $`\chi(g_m^j)=\exp(2\pi\mathrm{i} j/d_m)`$ and
$`\chi(0)=0`$ gives an injective multiplicative character on $`K`$, so
[Choice of a multiplicative character, injective when
possible](../definitions/grh_faithful_char.md) selects an injective $`\omega_\kappa`$. By [Naming
multiplicative characters by units of a finite field](../definitions/grh_char_name.md),
$`\mathrm{name}_{\omega_{\kappa_i}}\colon\widehat{\kappa_i^\times}\xrightarrow{\sim}\kappa_i^\times`$
is a group isomorphism for every $`i\in I_{\mathrm{ch}}(O)`$, so
$`\mathrm{name}_{\omega_{\kappa_i}}((\psi^O_{w_i})^{-1})=\mathrm{name}_{\omega_{\kappa_i}}(\psi^O_{w_i})^{-1}`$.

Since $`M,t\ge 1`$, the natural-number subtractions in [Twisting a
labelled column by the $`\ell`$-adic avatar of an algebraic Hecke character](grh_twist_avatar.md) satisfy
$`\max(t-1,0)+(2a-0)=(t-1)+(M-t)=M-1=\max(M-1,0)`$. Applying
[Twisting a labelled column by the $`\ell`$-adic avatar of an
algebraic Hecke character](grh_twist_avatar.md) to $`R`$ with input character $`\mu_O^{-1}`$, weight
$`-\mathrm{wt}_O`$, tame part $`(\psi^O)^{-1}`$, $`k=M`$, output parameter $`b=t`$,
$`S=\varnothing`$, $`d=c`$, $`\vartheta=1`$, $`k'=0`$, and $`j=a`$ shows that $`T`$ is a labelled column
([Definition A.517](../definitions/grh_is_labelled_column.md)) for $`O`$, $`t`$, $`\varnothing`$, the twisted
labels $`i\mapsto\mathrm{twisted\,label}(O,c,i)=c_i^{(\lambda_i)}`$ with
$`\lambda_i=\mathrm{name}_{\omega_{\kappa_i}}(\psi^O_{w_i})^{-1}`$
([Definition A.516](../definitions/grh_twisted_label.md)), and the jump family sending $`u\in J(\sigma)`$
to $`u-\bigl(a-\epsilon_\sigma\mathrm{wt}_O(v_\sigma)\bigr)`$, which gives exactly the
multiset $`J^\ast(\sigma)`$ in the statement.

We prove $`\mathrm{is\,row}(D,t,J^\ast,T)`$ by checking its five conditions
([Definition A.524](../definitions/grh_is_row_2.md)). Let $`\mathcal T_D=\{v\in\Sigma_f(E):\mathbf
g_D(0)\in\mathfrak p_v\ \lor\ \mathbf g_D(1)\in\mathfrak p_v\}`$ and $`\mathcal
T_D'=\{v\in\mathcal T_D:\ell\notin\mathfrak p_v\}`$. Write $`\|\cdot\|_\ell`$ for the $`\ell`$-adic
norm on $`\overline{\mathbb Q}_\ell`$ with $`\|\ell\|_\ell=\ell^{-1}`$ (the truncated valuation
convention in [Definition A.524](../definitions/grh_is_row_2.md),
[Definition A.211](../definitions/grh_ell_val.md)) and $`\mathcal O_\ell=\{x\in\overline{\mathbb
Q}_\ell:\|x\|_\ell\le 1\}`$. For any finite place $`v`$ of $`E`$, any valuation subring
$`A\in\mathrm{Spv}(\Omega)`$ lying over $`v`$ ([Definition A.204](../definitions/grh_is_place_over_2.md)),
and any $`m\in\mathbb N`$ viewed in $`\Omega`$, we have $`m\in A`$ (since $`1\in A`$ by
[Definition A.202](../definitions/grh_closure_place.md)), hence $`v_A(m)\le 1`$. By
[Definition A.204](../definitions/grh_is_place_over_2.md) (and
[Valuation below one for natural
numbers in the algebraic closure and membership in the prime ideal of the underlying finite
place](grh_is_place_over_valuation_nat_cast_lt_one_iff.md)), $`v_A(m)<1\iff m_{\mathcal O_E}\in\mathfrak p_v`$, so

```math
v_A(m)=1\iff m_{\mathcal O_E}\notin\mathfrak p_v.
```

We establish four auxiliary claims.

**Claim 1.** If $`x,y\in\overline{\mathbb Q}_\ell`$ and $`k\in\mathbb N`$ satisfy $`x^k=y^k=1`$
and $`x\ne y`$, then $`\|k\|_\ell\le\|x-y\|_\ell`$.
*Proof.* If $`k=0`$ then $`\|0\|_\ell=0\le\|x-y\|_\ell`$. For $`k\ge 1`$, $`x\ne 0`$ and
$`\|x\|_\ell=1`$. Put $`\zeta=y/x`$, so $`\zeta^k=1`$, $`\zeta\ne 1`$, and
$`\sum_{j=0}^{k-1}\zeta^j=(\zeta^k-1)/(\zeta-1)=0`$. Setting $`\pi=1-\zeta\in\mathcal O_\ell`$,
induction on $`j`$ gives $`(1-\pi)^j=1-\pi w_j`$ with $`w_j\in\mathbb Z[\pi]\subseteq\mathcal O_\ell`$
($`w_0=0`$, $`w_{j+1}=1+w_j-\pi w_j`$). Hence $`0=\sum_{j=0}^{k-1}\zeta^j=k-\pi\sum_{j=0}^{k-1}w_j`$,
so
$`\|k\|_\ell=\|\pi\|_\ell\bigl\|\sum_{j=0}^{k-1}w_j\bigr\|_\ell\le\|\pi\|_\ell=\|x\|_\ell\|1-\zeta\|_\ell=\|x-y\|_\ell`$.

**Claim 2.** Let $`x\in\overline{\mathbb Q}_\ell`$ have finite order, and let
$`a',b'\in\mathbb N`$ satisfy $`(x^{a'})^{\ell^u}\ne(x^{b'})^{\ell^u}`$ for every $`u\in\mathbb N`$.
Then $`\|x^{a'}-x^{b'}\|_\ell=1`$.
*Proof.* Factor the multiplicative order of $`x`$ as $`\ell^u c`$ with $`u\in\mathbb N`$ and
$`\ell\nmid c`$ ($`c\ge 1`$). Put $`X=x^{a'}`$ and $`Y=x^{b'}`$. Since $`\|x\|_\ell=1`$, we have
$`\|X\|_\ell=\|Y\|_\ell=1`$ and $`\|X-Y\|_\ell\le 1`$. Moreover $`X^{\ell^u}`$ and $`Y^{\ell^u}`$ are
distinct $`c`$-th roots of unity, so Claim 1 gives $`\|c\|_\ell\le\|X^{\ell^u}-Y^{\ell^u}\|_\ell`$.
Because $`\ell\nmid c`$, writing $`mc+n\ell=1`$ ($`m,n\in\mathbb Z`$) gives
$`\|n\ell\|_\ell\le\ell^{-1}<1`$, hence $`\|mc\|_\ell=1`$ and $`\|c\|_\ell=1`$ (also
[The normalized $`\ell`$-adic valuation of a nonzero natural
number](grh_ell_val_nat_cast.md)). Since $`X^{\ell^u}-Y^{\ell^u}=(X-Y)\sum_{i=0}^{\ell^u-1}X^i Y^{\ell^u-1-i}`$ and the sum
has norm $`\le 1`$, we obtain $`1=\|c\|_\ell\le\|X^{\ell^u}-Y^{\ell^u}\|_\ell\le\|X-Y\|_\ell\le 1`$,
giving $`\|X-Y\|_\ell=1`$.

**Claim 3.** Let $`A\in\mathrm{Spv}(\Omega)`$ satisfy $`v_A(\ell)=1`$, let $`s\in I_A`$, and let
$`P\in\overline{\mathbb Q}_\ell[X]`$ annihilate $`T`$ at $`(A,s)`$
([Definition A.226](../definitions/grh_poly_kills_at.md)). Then (a) every eigenvalue of $`T(s)`$ is a root
of $`P`$. (b) If $`T`$ is of finite type at $`A`$
([Definition A.224](../definitions/grh_is_finite_type_at.md)), then $`p(T(s))=0`$ for every
$`p\in\overline{\mathbb Q}_\ell[X]`$ vanishing at every root of $`P`$.
*Proof.* By clause 1 of [Definition A.226](../definitions/grh_poly_kills_at.md), $`v_A(\ell)=1`$
yields $`P(T(s))=0`$. For (a), if $`T(s)z=\lambda z`$ with $`z\ne 0`$ in $`\overline{\mathbb
Q}_\ell^r`$, then $`0=P(T(s))z=P(\lambda)z`$, so $`P(\lambda)=0`$. For (b),
[Definition A.224](../definitions/grh_is_finite_type_at.md) gives an open neighborhood $`U`$ of $`1`$ in $`G`$
with $`T(g)=I`$ for all $`g\in U\cap I_A`$. In the Krull topology, $`U`$ contains
$`\mathrm{Gal}(\Omega/L)`$ for some finite Galois extension $`L/E`$ inside $`\Omega`$. Put
$`h=[L:E]\ge 1`$. Since $`s^h\in\mathrm{Gal}(\Omega/L)`$ and $`I_A`$ is a subgroup (inertia as
the kernel of the residue action in [Definition A.206](../definitions/grh_inertia_group.md)), $`s^h\in
U\cap I_A`$, whence $`T(s)^h=T(s^h)=I`$. Thus the minimal polynomial $`\mu`$ of $`T(s)`$ divides
$`X^h-1`$, which is separable in characteristic $`0`$, so $`\mu`$ splits over $`\overline{\mathbb
Q}_\ell`$ as a product of distinct linear factors $`X-\lambda`$ over eigenvalues $`\lambda`$ of
$`T(s)`$. By (a), every root of $`\mu`$ is a root of $`P`$, hence of $`p`$, so $`\mu\mid p`$ and
$`p(T(s))=0`$.

**Claim 4.** Let $`\kappa`$ be a finite field of cardinality $`q`$, let $`f\in\kappa[X]`$ be
monic of degree $`d\ge 1`$ with $`f(0)\ne 0`$, let $`a_0\in\kappa^\times`$, and set
$`f^{(a_0)}(X)=a_0^d f(X/a_0)`$. Then (a) $`f^{(a_0)}(0)=a_0^d f(0)\ne 0`$, and the roots of
$`f^{(a_0)}`$ in $`\overline{\kappa}`$ with multiplicity are $`a_0`$ times those of $`f`$. (b) If $`f`$ is
irreducible over $`\kappa`$, so is $`f^{(a_0)}`$. (c) If $`\xi\in\overline{\kappa}`$ is a root of $`f`$
of multiplicative order $`n_0=q^d-1`$ and $`a_0^{M_\omega}=1`$ for some $`M_\omega\ge 1`$ with
$`M_\omega^2\mid q-1`$, then $`a_0\xi`$ is a root of $`f^{(a_0)}`$ of multiplicative order $`n_0`$.
*Proof.* (a) Factoring $`f(X)=\prod_m(X-\xi_m)`$ over $`\overline{\kappa}`$ gives
$`f^{(a_0)}(X)=\prod_m(X-a_0\xi_m)`$. (b) $`f^{(a_0)}=a_0^d\sigma(f)`$ for the ring automorphism
$`\sigma(X)=a_0^{-1}X`$ of $`\kappa[X]`$, which preserves irreducibility. (c) Since
$`a_0\in\kappa^\times`$, $`a_0^{q-1}=1`$ and $`q-1\mid n_0`$, so $`(a_0\xi)^{n_0}=1`$. Suppose
$`(a_0\xi)^L=1`$ for some $`L\ge 1`$ and $`n_0\nmid L`$. Choose a prime $`p'`$ with
$`v_{p'}(L)<v_{p'}(n_0)`$. Let $`o`$ be the multiplicative order of $`a_0`$ in $`\kappa^\times`$. Then
$`o\mid M_\omega`$. From $`\xi^L=a_0^{-L}`$, the order $`n_0/\gcd(n_0,L)`$ of $`\xi^L`$ equals the order
$`o/\gcd(o,L)`$ of $`a_0^{-L}`$. Comparing $`p'`$-adic valuations gives
$`v_{p'}(n_0)-v_{p'}(L)=\max(0,v_{p'}(o)-v_{p'}(L))>0`$, so $`v_{p'}(o)=v_{p'}(n_0)\ge 1`$. Then
$`p'\mid o\mid M_\omega`$, whence $`p'o\mid M_\omega^2\mid q-1\mid n_0`$, giving $`v_{p'}(o)+1\le
v_{p'}(n_0)`$, a contradiction. Thus $`n_0\mid L`$ and $`a_0\xi`$ has order $`n_0`$.

**Field 1.** By [Definition A.517](../definitions/grh_is_labelled_column.md), the column clause for
$`T`$ with level $`\varnothing`$, parameter $`t`$ and jumps $`J^\ast`$ gives the conjugate self-dual
column condition of level $`\varnothing`$ for $`t`$ and $`J^\ast`$
(A conjugate self-dual column of level $`S`$ [↗](../definitions/grh_is_column.md), noting
$`\chi_\ell(g)^{-\max(t-1,0)}=\chi_\ell^{-1}(g)^{\max(t-1,0)}`$).

**Field 2.** With $`H=r_D^8`$ and $`h_D=2H`$ ([Gap of the
admissible data](../definitions/grh_data_h.md)), the bounds and stage weight $`b_i+2jH+H`$ in
$`\mathrm{is\,row\,type}(D,M,t,J^\ast)`$ are those in
[Definition A.524](../definitions/grh_is_row_2.md). The chosen embeddings agree by the preceding CM-type
identification, and the two multiplicity bounds are the same
([Definition A.523](../definitions/grh_is_row_type.md)). In particular, $`1\le M\le r_D`$.

**Field 3.** Let $`v\in\mathcal T_D'`$ and let $`A\in\mathrm{Spv}(\Omega)`$ lie over $`v`$.
Choose $`i_v\in\{0,1\}`$ with $`g:=g_{i_v}=\mathbf g_D(i_v)\in\mathfrak p_v`$. Apply
[Uniform annihilating polynomials for inertia at
conjugate places](grh_exists_inertia_eigenvalues.md) with index $`l=i_v`$, $`p=g`$, $`v`$, $`A`$, parameter $`0`$ (in place of $`t`$),
$`\vartheta=1`$, $`k=t`$, $`J=J^\ast`$, $`S=\varnothing`$, and $`R=T`$ (since $`O,c`$ are apt for $`1`$ and
$`T`$ is a labelled column for $`O`$, $`t`$, $`J^\ast`$, $`\varnothing`$, and
$`i\mapsto\mathrm{twisted\,label}(O,c,i)(X-1)^0`$). This yields $`\gamma\in I_A`$ satisfying
$`\gamma=\tau_A`$ ([Chosen tame inertia generator](../definitions/grh_tame_generator.md)) whenever
$`v`$ is chosen ([Chosen finite places of the cyclotomic
extension](../definitions/grh_is_chosen.md)), and for each $`s\in I_A`$ a multiset $`\mu_s`$ of $`\overline{\mathbb Q}_\ell`$ of
cardinality $`M`$ such that every $`z\in\mu_s`$ satisfies $`z^{g^{M!}-1}=1`$, $`z^{g^{d_z}-1}=1`$ for
some $`1\le d_z\le r_D`$, and $`z\ne 1`$ when $`s=\gamma`$, and such that
$`Q_{\mu_s}(X)=\prod_{z\in\mu_s}(X-z)`$ annihilates $`T`$ at $`(A,s)`$ and at $`(\bar
A,(s^{-1})^{\mathsf c})`$. Put $`N_{\mathrm{in}}=g^{M!}-1\in\mathbb N`$. Since $`g\in\mathfrak p_v`$
and $`M!\ge 1`$, $`g^{M!}\in\mathfrak p_v`$. If $`N_{\mathrm{in}}\in\mathfrak p_v`$, then
$`1=g^{M!}-N_{\mathrm{in}}\in\mathfrak p_v`$, impossible. Hence $`v_A(N_{\mathrm{in}})=1`$ by the
observation above. Because $`T`$ is a column of level $`\varnothing`$, $`T`$ is of finite type at $`A`$
(A conjugate self-dual column of level $`S`$ [↗](../definitions/grh_is_column.md)), and since
$`v\in\mathcal T_D'`$ we have $`v_A(\ell)=1`$. For every $`s\in I_A`$, $`X^{N_{\mathrm{in}}}-1`$
vanishes on $`\mu_s`$, so Claim 3(b) gives $`T(s^{N_{\mathrm{in}}})=T(s)^{N_{\mathrm{in}}}=I`$.

Now take $`\delta\in\{\gamma,(\gamma^{\mathsf c})^{-1}\}`$
([$`\mathrm{id\,or\,conj\,inv}`$, the Boolean
selection of a Galois element itself when true or its conjugate inverse when false](../definitions/grh_id_or_conj_inv.md)). Since
conjugation is a group homomorphism, $`(\gamma^{\mathsf c})^{-1}=(\gamma^{-1})^{\mathsf c}`$ by
[Conjugation by a chosen complex conjugation on the Galois
group](../definitions/grh_conj_gal_2.md). Use the two pairs $`(B,\delta)=(A,\gamma)`$ and $`(B,\delta)=(\bar A,(\gamma^{\mathsf
c})^{-1})`$, where $`\bar A=\mathsf c^{-1}(A)`$ for the chosen complex conjugation
([A fixed complex conjugation in the absolute Galois group of the
rationals](../definitions/grh_cm_conj.md)). In the first pair $`\delta\in I_B`$ by the choice of $`\gamma`$. For the second,
complex conjugation is an isomorphism $`\mathsf c\colon\bar A\to A`$ and sends $`\mathfrak m_{\bar
A}`$ onto $`\mathfrak m_A`$ because these are the unique maximal ideals. Since $`\gamma^{-1}\in
I_A`$, it stabilizes $`A`$ and acts trivially on $`A/\mathfrak m_A`$ (inertia as the kernel of the
residue action in [Definition A.206](../definitions/grh_inertia_group.md)). Thus $`(\gamma^{\mathsf
c})^{-1}=\mathsf c^{-1}\gamma^{-1}\mathsf c`$ stabilizes $`\bar A`$. For every $`x\in\bar A`$,

```math
(\gamma^{\mathsf c})^{-1}(x)-x
=\mathsf c^{-1}\bigl(\gamma^{-1}(\mathsf c(x))-\mathsf c(x)\bigr)
\in\mathfrak m_{\bar A}.
```

This gives $`\delta\in I_B`$ in the second pair by the same kernel description.

In both cases $`Q_{\mu_\gamma}`$ annihilates $`T`$ at $`(B,\delta)`$
([Uniform annihilating polynomials for inertia at
conjugate places](grh_exists_inertia_eigenvalues.md)), and $`v_B(\ell)=1`$ (since $`\mathsf c(\ell)=\ell`$ gives $`\ell\in B\iff\ell\in
A`$ and $`\ell^{-1}\in B\iff\ell^{-1}\in A`$). By Claim 3(a), every eigenvalue $`x`$ of $`T(\delta)`$
lies in $`\mu_\gamma`$, so $`x\ne 1`$ and $`x^{N_x}=1`$ for $`N_x=g^{d_x}-1\ge 1`$ with $`1\le d_x\le
r_D`$. Claim 1 with $`y=1`$ gives $`\|N_x\|_\ell\le\|x-1\|_\ell`$, so $`v_\ell^+(x-1)\le
v_\ell^+(N_x)=v_\ell(N_x)`$ ([The normalized $`\ell`$-adic
valuation of a nonzero natural number](grh_ell_val_nat_cast.md)). By [Definition A.373](../definitions/grh_data_2.md),
$`r_D=3^{f_0+1}\ge 3`$, so $`t_{\mathrm{aux},D}=5r_D\ge 15`$ and $`1\le d_x\le r_D\le r_D
t_{\mathrm{aux},D}`$. By [Divisibility of
the chosen group order by a prime power minus one](grh_g_pow_sub_one_dvd_chosen_group_order.md), $`N_x\mid {\#\mathcal G_{r_D
t_{\mathrm{aux},D}}}`$, and by [Definition A.384](../definitions/grh_chosen_group_order.md) and
[Level places attached to admissible data and a tame
character](../definitions/grh_data_level_places.md), $`{\#\mathcal G_{r_D t_{\mathrm{aux},D}}}>0`$ (a finite product of nonempty finite
groups). Thus $`v_\ell(N_x)\le v_\ell({\#\mathcal G_{r_D
t_{\mathrm{aux},D}}})\le\mathrm{cr}(\ell,D)`$
([Definition A.512](../definitions/grh_crude_unit.md), the formula for the crude congruence constant in
[Definition A.524](../definitions/grh_is_row_2.md)). Over $`\overline{\mathbb Q}_\ell`$,
$`\det(T(\delta)-I)`$ is the product of $`x-1`$ over the $`M`$ eigenvalues $`x`$ counted with
multiplicity, so subadditivity of $`v_\ell^+`$ ([Subadditivity of
the truncated $`\ell`$-adic valuation under multiplication](grh_ell_val_mul_le.md)) gives

```math
v_\ell^+\bigl(\det(T(\delta)-I)\bigr)\le M\,\mathrm{cr}(\ell,D).
```

This establishes Field 3 of [Definition A.524](../definitions/grh_is_row_2.md).

**Preparation for Fields 4 and 5: chosen place, root data, tame element, and Frobenius.**
Since $`\mathbf g_D(0)\ne\mathbf g_D(1)`$ ([Definition A.373](../definitions/grh_data_2.md)), there is
$`l\in\{0,1\}`$ with $`g_l:=\mathbf g_D(l)\ne\ell`$. By Field 6 of
[Definition A.545](../definitions/grh_is_apt.md) for $`\mathrm{is\,apt}(O,c,1)`$, there exists $`i\in
I_{\mathrm{ch}}(O)`$ with $`g_l\in\mathfrak p_w`$ ($`w=w^{\mathrm{ch}}_i`$) such that either $`M=r_D`$
and $`c_i`$ is a primitive label of degree $`M`$
([Definition A.423](../definitions/grh_is_primitive_label.md)), or $`M=1`$ and $`c_i=X-1`$. Put
$`\kappa=\kappa_i=k_w`$, $`q=|\kappa|`$, $`K=\overline{\kappa}`$, $`\psi=\psi^O_w`$,
$`a_0=\mathrm{name}_{\omega_\kappa}(\psi)^{-1}\in\kappa^\times`$, and $`\tilde
c_i=\mathrm{twisted\,label}(O,c,i)=c_i^{(a_0)}`$. Put $`M_\omega=(N_0 d_P)^{s_D+6}`$
([The residue-character order parameter](../definitions/grh_parameters_m_omega.md)). We record
the following facts.
- (a) By Field 1 of [Definition A.545](../definitions/grh_is_apt.md) and
[Chosen level places lie above one of the two primes
and have trivial tame character](grh_is_chosen_chosen_place.md) for $`\mathsf P_D(1)`$, $`\overline{\pi_G}\in\mathfrak p_w`$ (so
$`w`$ is chosen, [Chosen finite places of the cyclotomic
extension](../definitions/grh_is_chosen.md)) and $`\psi^1_w=1`$.
- (b) By [Absolute norm of a finite place above a designated
prime](grh_q_eq_g.md) and [Cardinality of the residue field at a finite
place](grh_card_res_field.md), $`q=q_w=g_l`$.
- (c) By [Definition A.373](../definitions/grh_data_2.md), $`g_l`$ is prime and
$`M_\omega^2\mid\max\{g_l-1,0\}=q-1`$. By [Definition A.363](../definitions/grh_parameters_2.md),
$`18480\mid N_0`$ and $`d_P`$ is prime, so $`3\mid N_0\mid M_\omega`$ and $`9\mid M_\omega^2\mid q-1`$.
- (d) Since $`g_l`$ is prime and $`g_l\in\mathfrak p_w`$, $`\mathfrak p_w\cap\mathbb
Z=g_l\mathbb Z`$. Since $`\ell\ne g_l`$ are primes, $`\ell\notin\mathfrak p_w`$. Thus $`w\in\mathcal
T_D'`$, and $`v_A(\ell)=1`$ for every $`A\in\mathrm{Spv}(\Omega)`$ over $`w`$.
- (e) By Field 2 of [Definition A.545](../definitions/grh_is_apt.md), $`\psi=\omega_w^{j_1}`$ with
$`1\le j_1\le m_D`$, where $`\omega_w`$ is the $`M_\omega`$-th power of a fixed character $`T_w`$ on
$`k_w^\times`$ of exact order $`M_\omega^2`$ and $`M_\omega>0`$
([The residue-character order parameter](../definitions/grh_parameters_m_omega.md)). Hence for
$`x\in\mathbb N`$, $`\omega_w^x=T_w^{M_\omega x}=1\iff M_\omega^2\mid M_\omega x\iff M_\omega\mid
x`$, so $`\psi^x=1\iff M_\omega\mid j_1 x`$.
- (f) Since $`\mathrm{name}_{\omega_\kappa}`$ is a group isomorphism
([Naming multiplicative characters by units of a finite
field](../definitions/grh_char_name.md)), $`a_0^x=1\iff \psi^{-x}=1\iff M_\omega\mid j_1 x`$. In particular, $`a_0^{M_\omega}=1`$
(also [Character names preserve power-one relations](grh_char_name_pow_eq_one.md)).
- (g) Since $`2\cdot 5\mid 18480\mid N_0`$ ([Definition A.363](../definitions/grh_parameters_2.md))
and $`\ell`$ is prime, some prime $`p\in\{2,5\}`$ satisfies $`p\ne\ell`$ and $`p\mid N_0 d_P`$, whence
$`p^{s_D+6}\mid M_\omega`$.

By Field 5 of [Definition A.545](../definitions/grh_is_apt.md) and Claim 4(a), $`\tilde c_i`$ has degree
$`M`$ and $`\tilde c_i(0)\ne 0`$, so every root of $`\tilde c_i`$ in $`K`$ is nonzero. We find
$`e\in\mathbb N`$ and $`\eta_0\in K`$ such that every root $`\xi\in K`$ of $`\tilde c_i`$ satisfies (i)
$`\xi^e=\eta_0`$, (ii) $`\xi^{q^M}=\xi`$, (iii) for every $`u'\in\mathbb N`$,
$`\alpha'\mapsto(\xi^{q^{\alpha'}})^{\ell^{u'}}`$ is injective on $`\{0,\dots,M-1\}`$, and (iv)
$`\eta_0^x=1\implies M_\omega\mid j_1 x`$ for all $`x\in\mathbb N`$.
- *Case 1: $`M=r_D`$ and $`c_i`$ is primitive.* By
[Definition A.373](../definitions/grh_data_2.md), $`M=r_D=3^{f_0+1}`$ for some $`f_0\in\mathbb N`$. By
[Definition A.423](../definitions/grh_is_primitive_label.md), $`c_i`$ is irreducible of degree $`M`$ with a
root $`\xi_1\in K`$ of multiplicative order $`q^M-1`$. By Claim 4(b)-(c), using (c) and (f), $`\tilde
c_i`$ is irreducible of degree $`M`$ and $`\xi_0=a_0\xi_1`$ is a root of order $`q^M-1`$. Since $`\tilde
c_i\in\kappa[X]`$, $`\xi_0^{q^k}`$ is a root of $`\tilde c_i`$ for each $`0\le k<M`$. If
$`\xi_0^{q^\alpha}=\xi_0^{q^\beta}`$ for $`0\le\alpha<\beta<M`$, then $`q^M-1\mid
q^\alpha(q^{\beta-\alpha}-1)`$, forcing $`q^M-1\mid q^{\beta-\alpha}-1`$, impossible since
$`0<q^{\beta-\alpha}-1<q^M-1`$. Thus the roots of $`\tilde c_i`$ in $`K`$ are precisely $`\xi_0^{q^k}`$
($`0\le k<M`$). Put $`e=\sum_{k=0}^{M-1}q^k`$ and $`\eta_0=\xi_0^e`$. Since $`(q-1)e=q^M-1`$,
$`\eta_0^{q-1}=\xi_0^{q^M-1}=1`$, so $`\eta_0^q=\eta_0`$ and $`(\xi_0^{q^k})^e=\eta_0^{q^k}=\eta_0`$,
giving (i). Also $`(\xi_0^{q^k})^{q^M}=\xi_0^{q^k}`$ gives (ii). Since $`\xi_0`$ has order
$`q^M-1=(q-1)e`$, $`\eta_0`$ has order $`q-1`$, so $`\eta_0^x=1\implies q-1\mid x\implies M_\omega\mid
x\implies M_\omega\mid j_1 x`$ by (c), giving (iv). For (iii), put $`X_0=\xi_0^{\ell^{u'}}`$. By
[Distinct iterates of the $`q`$-power map on a power
of a primitive root](grh_frobenius_conj_pow_inj_on.md) (using $`9\mid q-1`$ from (c)), $`\alpha'\mapsto X_0^{q^{\alpha'}}`$ is
injective on $`\{0,\dots,M-1\}`$ (directly: if $`X_0^{q^\alpha}=X_0^{q^\beta}`$ with
$`\alpha<\beta<M`$, Frobenius injectivity gives $`\beta-\alpha\in\mathcal S=\{m\in\mathbb
N:X_0^{q^m}=X_0\}`$, which contains $`M=3^{f_0+1}`$ and is closed under addition and $`m'-m`$, hence
contains $`\gcd(\beta-\alpha,M)`$ and its multiple $`3^{f_0}`$. With $`Q_0=q^{3^{f_0}}\ge q\ge 10`$
(from $`9\mid q-1`$), $`X_0^{Q_0-1}=1`$ forces $`Q_0^2+Q_0+1\mid \ell^{u'}`$, whereas $`Q_0\equiv
1\pmod 9`$ gives $`Q_0^2+Q_0+1\equiv 3\pmod 9`$, whence $`\ell=3`$ and $`Q_0^2+Q_0+1=3`$, contradicting
$`Q_0\ge 10`$). Since $`(\xi_0^{q^k})^{q^{\alpha'}\ell^{u'}}=(X_0^{q^{\alpha'}})^{q^k}`$ and
$`z\mapsto z^{q^k}`$ is injective on $`K`$, (iii) holds for every root $`\xi=\xi_0^{q^k}`$.
- *Case 2: $`M=1`$ and $`c_i=X-1`$.* Then $`\tilde c_i=X-a_0`$ has sole root
$`a_0\in\kappa^\times`$. Take $`e=1`$ and $`\eta_0=a_0`$. Then (i) holds trivially, (ii) holds since
$`a_0\in\kappa`$ gives $`a_0^q=a_0`$, (iii) is vacuous on $`\{0\}`$, and (iv) is (f).

Fix a valuation subring $`A=\mathrm{placeOver}(w)\in\mathrm{Spv}(\Omega)`$ lying over $`w`$
([The chosen valuation subring of the
algebraic closure lies over the given finite place](grh_fin_place_is_place_over_place_over.md) and
[Classical choice of a valuation subring over a height-one
prime](../definitions/grh_place_over.md)).

Since $`A`$ is integrally closed and contains $`\mathbb Z`$, it contains $`\mathcal O_E`$. Because $`A`$
lies over $`w`$, we have $`\mathfrak m_A\cap\mathcal O_E=\mathfrak p_w`$. Every $`b\in\mathcal
O_E\setminus\mathfrak p_w`$ is therefore a unit in $`A\cap E`$. It follows that $`B_w:=(\mathcal
O_E)_{\mathfrak p_w}\subseteq A\cap E`$ and that $`\mathfrak m_A\cap B_w=\mathfrak p_w B_w`$, by
writing each element of $`B_w`$ as a fraction with such a denominator.

The localization $`B_w`$ is a DVR because $`E`$ is a number field [Neukirch, *Algebraic Number Theory*, Ch. I, §11, Prop. (11.5),
p. 68]. If $`x\in E^\times`$ lies outside $`B_w`$, the DVR
property gives $`x^{-1}\in\mathfrak p_w B_w\subseteq\mathfrak m_A`$. If $`x`$ belonged to $`A\cap E`$,
this would give $`1=xx^{-1}\in\mathfrak m_A`$. Thus $`A\cap E=B_w`$. Its residue field is
$`B_w/\mathfrak p_w B_w\cong\mathcal O_E/\mathfrak p_w`$, since the allowed denominators already
have inverses modulo $`\mathfrak p_w`$. This identifies the residue field with $`k_w=\kappa`$:
reduction from $`B_w`$ to the residue field of the completion $`E_w`$ has kernel $`\mathfrak p_w
B_w`$, and every residue class in the completion has a representative in $`B_w`$ by approximation
within its maximal ideal.

Put $`n_0=q^{M!}-1\ge 1`$. Since $`q=g_l\in\mathfrak p_w`$ and $`M!\ge 1`$, $`n_0\notin\mathfrak p_w`$,
so $`v_A(n_0)=1`$ by the valuation equivalence above. By
[Chosen tame inertia generator](../definitions/grh_tame_generator.md), there exist $`\varpi\in
E^\times`$ (a [uniformizer](../definitions/grh_uniformizer_2.md) for $`v_A|_E`$) and $`z_0\in\Omega`$
with $`z_0^{n_0}=\varpi`$ and $`\zeta_0:=\tau_A(z_0)/z_0\in\mu_{n_0}(\Omega)`$ a primitive $`n_0`$-th
root of unity. Also $`\zeta_0\in\mathcal O_\Omega\subseteq A`$ since $`A`$ is integrally closed in
$`\Omega`$.

Set $`\mathfrak P=\mathfrak m_A\cap\mathcal O_\Omega`$. Because $`A`$ lies over $`w`$, $`\mathfrak
P\cap\mathcal O_E=\mathfrak p_w`$, so $`L=\mathcal O_\Omega/\mathfrak P`$ is a domain containing
$`\mathcal O_E/\mathfrak p_w\cong k_w=\kappa`$ ([Residue field at
a finite place of a number field](../definitions/grh_res_field.md)). Every element of $`\mathcal O_\Omega`$ satisfies a monic
polynomial over $`\mathcal O_E`$, which reduces to a monic polynomial over $`\kappa`$. Thus $`L`$ is
algebraic over $`\kappa`$. For every nonzero element of $`L`$, its minimal polynomial over $`\kappa`$
in the fraction field of $`L`$ has nonzero constant term, and the polynomial equation expresses
its inverse in $`L`$. Hence $`L`$ is a field.

To extend $`\kappa\hookrightarrow K`$, order the pairs $`(L',j)`$ with $`\kappa\subseteq L'\subseteq
L`$ and $`j:L'\hookrightarrow K`$ extending the inclusion by extension of the domain and map. The
union along a chain gives an upper bound, so Zorn's lemma supplies a maximal pair. If $`z\in
L\setminus L'`$, its minimal polynomial over $`L'`$ maps under $`j`$ to a polynomial with a root in
$`K`$. Sending $`z`$ to that root extends $`j`$ to $`L'(z)`$ because evaluation induces a unital map
from the field $`L'[X]/(\mathrm{minpoly}_{L'}z)`$ and is therefore injective. This
contradicts maximality. Thus $`L`$ embeds into $`K`$ over $`\kappa`$. Composing with reduction
$`\mathcal O_\Omega\twoheadrightarrow\mathcal O_\Omega/\mathfrak P`$ gives a unital ring
homomorphism $`\phi_0\colon\mathcal O_\Omega\to K`$ with $`\mathfrak P\subseteq\ker\phi_0`$ agreeing
on $`\mathcal O_E`$ with $`\mathcal O_E\to\kappa\hookrightarrow K`$.

Since $`\prod_{1\ne\eta\in\mu_{n_0}(\Omega)}(1-\eta)=n_0`$ and $`v_A(n_0)=1`$, every $`1-\eta`$
($`\eta\ne 1`$) is a unit of $`A`$ and hence outside $`\mathfrak P`$, so any two distinct roots
$`\eta_1,\eta_2\in\mu_{n_0}(\Omega)`$ have difference $`\eta_2(\eta_1/\eta_2-1)\in A^\times`$. Thus
reduction modulo $`\mathfrak m_A`$, and therefore $`\phi_0`$, is injective on $`\mu_{n_0}(\Omega)`$.
Thus $`\omega_\kappa(\phi_0(\zeta_0))`$ is a primitive $`n_0`$-th root of unity in $`\mathbb C`$, so
$`\omega_\kappa(\phi_0(\zeta_0))^{j_2}=\exp(2\pi\mathrm{i}/n_0)`$ for some $`j_2\in\mathbb N`$.
Because $`\tau_A\in I_A`$ acts trivially modulo $`\mathfrak m_A`$ and reduction modulo $`\mathfrak
m_A`$ is injective on $`\mu_{n_0}(\Omega)`$, $`\tau_A`$ fixes $`\zeta_0`$, so $`s:=\tau_A^{j_2}\in I_A`$
satisfies $`s(z_0)/z_0=\zeta_0^{j_2}\in\mathcal O_\Omega`$ and
$`\omega_\kappa(\phi_0(s(z_0)/z_0))=\exp(2\pi\mathrm{i}/n_0)^1`$. Thus $`1`$ is a tame exponent of
$`s`$ at $`A`$ for $`\omega_\kappa`$ and $`M!`$ ([Tame exponent
of a Galois automorphism](../definitions/grh_is_tame_exponent.md), the tame-exponent premise in
[Definition A.517](../definitions/grh_is_labelled_column.md)).

Applying the labelling clause of [Definition A.517](../definitions/grh_is_labelled_column.md)
([Labelling a polynomial at a finite place by tame
exponents](../definitions/grh_is_labelled_at_2.md), the root polynomial in [Definition A.517](../definitions/grh_is_labelled_column.md)) to $`T`$
at $`(i,A,s,1)`$ shows that

```math
F(X)=\prod_{\xi\in\mathcal R_K(\tilde c_i)}\bigl(X-\iota_\ell(\omega_\kappa(\xi))\bigr)
```

annihilates $`T`$ at $`(A,s)`$, since every $`\xi\in\mathcal R_K(\tilde c_i)`$ is nonzero so
$`(\omega_\kappa^1)(\xi)=\omega_\kappa(\xi)`$. Put
$`Z=\{\iota_\ell(\omega_\kappa(\xi)):\xi\in\mathcal R_K(\tilde c_i)\}`$ and
$`y_0=\iota_\ell(\omega_\kappa(\eta_0))\in\overline{\mathbb Q}_\ell`$. Because
$`\xi\mapsto\iota_\ell(\omega_\kappa(\xi))`$ is injective and multiplicative on $`K^\times`$,
properties (i)–(iv) yield, for every $`z\in Z`$ that (i') $`z^e=y_0`$, (ii') $`z^{q^M}=z`$, (iii')
$`\alpha'\mapsto(z^{q^{\alpha'}})^{\ell^{u'}}`$ is injective on $`\{0,\dots,M-1\}`$ for every
$`u'\in\mathbb N`$, and (iv') $`y_0^x=1\implies M_\omega\mid j_1 x`$ for all $`x\in\mathbb N`$. Every
$`z\in Z`$ is nonzero and satisfies $`z^{q^M-1}=1`$, so $`\|z\|_\ell=1`$. Since $`M\ge 1`$ and
$`\overline{\mathbb Q}_\ell`$ is algebraically closed, the characteristic polynomial of $`T(s)`$ has
a root $`\zeta\in\overline{\mathbb Q}_\ell`$. By (d), $`v_A(\ell)=1`$ and $`T`$ is of finite type at
$`A`$, so Claim 3(a) gives $`\zeta\in Z`$ (hence $`\zeta`$ has finite order and $`\|\zeta\|_\ell=1`$).
By (ii') and (i'), both $`X^{q^M}-X`$ and $`X^e-y_0`$ vanish on $`Z`$, so Claim 3(b) gives

```math
T(s)^{q^M}=T(s),\qquad T(s)^e=y_0 I.
```

For each finite Galois subextension $`L/E`$ of $`\Omega/E`$, let $`\mathfrak P_L=\mathfrak
m_A\cap\mathcal O_L`$. The localization argument for $`B_w`$ also gives $`A\cap L=(\mathcal
O_L)_{\mathfrak P_L}`$. Localizing the integral closure $`\mathcal O_L`$ of $`\mathcal O_E`$ at
$`\mathcal O_E\setminus\mathfrak p_w`$ gives the integral closure of $`B_w`$ in $`L`$, with maximal
ideal induced by $`\mathfrak P_L`$. Thus the decomposition and inertia groups $`D_L,I_L`$ of that
prime for the DVR $`B_w`$ are the stabilizer of $`A\cap L`$ and the kernel of its residue action,
respectively. (Note: The Stacks Project,
[Lemma 10.36.11](https://stacks.math.columbia.edu/tag/00GH) and
[Definition 15.114.3](https://stacks.math.columbia.edu/tag/09E3).)

Since $`\Omega`$ is the union of these $`L`$, $`A`$ is the union of their valuation rings $`A\cap L`$,
and $`A/\mathfrak m_A`$ is the union of their residue fields $`k_L`$. Accordingly $`D_A=\varprojlim_L
D_L`$ and $`I_A=\varprojlim_L I_L`$, with $`I_A`$ defined by its residue action (inertia as the
kernel of the residue action in [Definition A.206](../definitions/grh_inertia_group.md)). The maps
$`I_{L'}\to I_L`$ for $`L'\supseteq L`$ are surjective. Compactness of inverse limits of finite
groups yields surjectivity of every $`I_A\to I_L`$. Each $`D_L\to\mathrm{Gal}(k_L/\kappa)`$ is
surjective since $`\kappa`$ is finite and $`k_L/\kappa`$ is finite separable. The sets of lifts in
$`D_L`$ of the $`q`$-power map of $`k_L`$ are therefore nonempty finite sets, compatible under
restriction in the sense that restriction sends a lift to a lift. They have a compatible family
by the finite intersection property (use a common finite Galois compositum for any finite set of
levels). The resulting $`\varphi\in D_A`$ acts on all of $`A/\mathfrak m_A`$ by $`x\mapsto x^q`$, so
it is an arithmetic Frobenius at $`A`$. (Note: The Stacks Project,
[Lemmas 15.114.4 and 15.114.11](https://stacks.math.columbia.edu/tag/09E3).)

For every $`k\ge 1`$, $`v_A(\ell^k)=1`$ by (d). Reduction modulo $`\mathfrak m_A`$ is injective on
$`\mu_{\ell^k}(\Omega)\subseteq A`$ by the same product argument as for $`\mu_{n_0}(\Omega)`$. As
$`\varphi(\eta)`$ and $`\eta^q`$ are roots in $`\mu_{\ell^k}(\Omega)`$ with the same reduction,
$`\varphi(\eta)=\eta^q`$ for every such $`\eta`$ and $`k`$. By
[Definition A.208](../definitions/grh_cyc_char.md), $`\chi_\ell(\varphi)=q=g_l`$ in $`\mathbb Z_\ell`$.

**Field 4.** By Field 1 and $`v_A(\ell)=1`$, $`T`$ is trivial on $`U\cap I_A`$ for some identity
neighborhood $`U`$ in $`G`$. Choose $`L/E`$ finite Galois with $`\mathrm{Gal}(\Omega/L)\subseteq
U`$. Then $`T|_{I_A}`$ factors through $`I_L`$ by the surjectivity proved above. Denote the resulting
homomorphism by $`T_L`$. Field 3 at $`(w,A)`$ gives $`T(s')^{N_{\mathrm{in}}}=I`$ for every $`s'\in
I_A`$, where $`N_{\mathrm{in}}=q^{M!}-1`$ is prime to the residue characteristic $`p=g_l=q`$. Thus
every element in the image of $`T_L`$ has order dividing $`N_{\mathrm{in}}`$.

Apply the finite tame-inertia theorem (Note: The Stacks Project,
[Lemmas 15.114.5 and 15.114.8](https://stacks.math.columbia.edu/tag/09E3).) to $`B_w`$, the
finite Galois extension $`L/E`$, and the maximal ideal determined by $`\mathfrak P_L`$. There is an
inertia character $`\theta_L:I_L\to k_L^\times`$ with kernel the wild inertia $`P_L`$, a finite
$`p`$-group. It is equivariant for conjugation by $`D_L`$ and its residue action on $`k_L^\times`$.
The image $`T_L(P_L)`$ is a finite $`p`$-group whose elements have orders dividing
$`N_{\mathrm{in}}`$, so it is trivial. Write $`\varphi_L`$ and $`s_L`$ for the restrictions of
$`\varphi`$ and $`s`$ to $`L`$. Since $`\varphi_L`$ acts on $`k_L`$ by $`x\mapsto x^q`$, equivariance yields

```math
\theta_L(\varphi_L s_L\varphi_L^{-1})
=\theta_L(s_L)^q
=\theta_L(s_L^q).
```

These two inertia elements agree in $`I_L/P_L`$. Applying $`T_L`$ and using $`I_A\triangleleft D_A`$
gives

```math
T(\varphi s\varphi^{-1})=T(s)^q.
```

Because $`\|\zeta\|_\ell=1`$, [Every integral element
lies in all sufficiently large coefficient rings](grh_coeff_ring_eventually_mem.md) supplies a coefficient ring
$`O_0\in\mathrm{Coef}_\ell`$ ([Coefficient rings of finite
Galois extensions of $`\mathbb Q_\ell`$](../definitions/grh_coeff_ring.md), the inclusion order of coefficient rings in
[Definition A.524](../definitions/grh_is_row_2.md)) such that $`\zeta\in O`$ for every coefficient ring
$`O\supseteq O_0`$. Fix any $`O\supseteq O_0`$ and any integral form $`u\colon G\to\mathrm{Mat}_r(O)`$
of $`T`$ (the integral-form condition in [Definition A.524](../definitions/grh_is_row_2.md)), so
$`u(g)=Q_u^{-1}T(g)Q_u`$ over $`\overline{\mathbb Q}_\ell`$ for a single
$`Q_u\in\mathrm{GL}_r(\overline{\mathbb Q}_\ell)`$. Each $`u(g)`$ is invertible in
$`\mathrm{Mat}_r(O)`$ with inverse $`u(g^{-1})`$. Moreover, $`O=\{x\in K_O:\|x\|_\ell\le 1\}`$ for a
finite Galois extension $`K_O/\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$, so $`O`$ is a
local ring with maximal ideal $`\mathfrak m_O=\{x\in K_O:\|x\|_\ell<1\}`$ and residue field
$`k_O=O/\mathfrak m_O`$. Let $`\bar u\colon G\to\mathrm{Mat}_r(k_O)`$ be the entrywise reduction of
$`u`$ modulo $`\mathfrak m_O`$. Put $`\psi_0=\varphi^{-1}`$.

1. *Conjugation.* Induction on $`m\in\mathbb N`$ using
$`T(\psi_0^{-1}s\psi_0)=T(\varphi s\varphi^{-1})=T(s)^q`$ gives
$`T(\psi_0^{-m}s\psi_0^m)=T(s)^{q^m}`$. Conjugating by $`Q_u`$ (and using injectivity of
$`O\hookrightarrow\overline{\mathbb Q}_\ell`$) gives $`u(s)u(\psi_0^m)=u(\psi_0^m)u(s)^{q^m}`$, and
reducing modulo $`\mathfrak m_O`$ gives $`\bar u(s)\bar u(\psi_0^m)=\bar u(\psi_0^m)\bar
u(s)^{q^m}`$.
2. *Eigenvectors.* The characteristic polynomial of $`u(s)`$ equals that of $`T(s)`$ and
has coefficients in $`O`$, so $`\bar\zeta\in k_O`$ is a root of the characteristic polynomial of
$`\bar u(s)`$. Choose a nonzero eigenvector $`z\in k_O^r`$ with $`\bar u(s)z=\bar\zeta z`$ and set
$`z_a=\bar u(\psi_0)^a z`$ for $`0\le a<M`$. Since $`\bar u(\psi_0)`$ is invertible, $`z_a\ne 0`$, and
$`\bar u(s)z_a=\bar u(\psi_0^a)\bar u(s)^{q^a}z=\bar\zeta^{q^a}z_a`$. For $`0\le a'<b'<M`$, property
(iii') for $`\zeta`$ and Claim 2 give $`\|\zeta^{q^{a'}}-\zeta^{q^{b'}}\|_\ell=1`$, so
$`\zeta^{q^{a'}}-\zeta^{q^{b'}}\in O\setminus\mathfrak m_O=O^\times`$ and
$`\bar\zeta^{q^{a'}}\ne\bar\zeta^{q^{b'}}`$ in $`k_O`$. Hence $`z_0,\dots,z_{M-1}`$ are linearly
independent over $`k_O`$.
3. *Spanning.* Suppose $`\sum_{a'=0}^{M-1}\sum_{b'=0}^{M-1}c_{a'b'}\bar
u(\psi_0^{a'}s^{b'})=0`$ with $`c_{a'b'}\in k_O`$. Applying this matrix to $`z_m`$ ($`0\le m<M`$),
using $`\bar u(s^{b'})z_m=\bar\zeta^{b'q^m}z_m`$ and $`\bar u(\psi_0^{a'})z_m=\bar u(\psi_0)^m
z_{a'}`$, yields

   $`\displaystyle 0=\bar u(\psi_0)^m\sum_{a'=0}^{M-1}\left(\sum_{b'=0}^{M-1}c_{a'b'}\bigl(\bar\zeta^{q^m}\bigr)^{b'}\right)z_{a'}.`$

   Since $`\bar u(\psi_0)^m`$ is invertible and $`z_0,\dots,z_{M-1}`$ are linearly independent, for
   every $`a'`$ the polynomial $`p_{a'}(X)=\sum_{b'=0}^{M-1}c_{a'b'}X^{b'}`$ vanishes at the $`M`$
   distinct points $`\bar\zeta^{q^m}`$ ($`0\le m<M`$), forcing $`c_{a'b'}=0`$ for all $`a',b'`$. Thus the
   $`M^2`$ matrices $`\bar u(\psi_0^{a'}s^{b'})`$ form a $`k_O`$-basis of the $`M^2`$-dimensional space
   $`\mathrm{Mat}_r(k_O)`$. Expressing $`u(\psi_0^{a'}s^{b'})`$ in the standard $`O`$-basis of matrix
   units gives an $`M^2\times M^2`$ matrix over $`O`$ whose determinant reduces modulo $`\mathfrak m_O`$
   to a nonzero element of $`k_O`$, hence is a unit in the local ring $`O`$. Therefore
   $`\{u(\psi_0^{a'}s^{b'}):0\le a',b'<M\}`$ is an $`O`$-basis of $`\mathrm{Mat}_r(O)`$, so the
   $`O`$-linear span of $`u(G)`$ is all of $`\mathrm{Mat}_r(O)`$.

4. *Scalar Frobenius.* By Step 1 with $`m=M`$ and $`T(s^{q^M})=T(s)`$, we have
$`u(s)u(\psi_0^M)=u(\psi_0^M)u(s)`$. Thus $`Z_0:=u(\psi_0^{-M})=u(\varphi^M)`$ commutes with $`u(s)`$
and $`u(\psi_0)`$, hence with every $`O`$-basis element $`u(\psi_0^{a'}s^{b'})`$ and all of
$`\mathrm{Mat}_r(O)`$ (in particular with every matrix unit). Since $`M=|r|\ge 1`$, taking any
diagonal entry $`\alpha_0\in O`$ of $`Z_0`$ gives $`u(\varphi^M)=\alpha_0 I`$, while
$`\chi_\ell(\varphi^M)=\chi_\ell(\varphi)^M=g_l^M`$ in $`\mathbb Z_\ell`$. This gives the three
witnesses $`\varphi^M`$, $`l`$, and $`\alpha_0`$ for Field 4 of
[Definition A.524](../definitions/grh_is_row_2.md).

**Field 5.** Take $`\gamma'=s^e\in I_A\subseteq G`$ and
$`y_0=\iota_\ell(\omega_\kappa(\eta_0))\in\overline{\mathbb Q}_\ell`$. By (d), $`w\in\mathcal T_D'`$
and $`A`$ lies over $`w`$, so $`\gamma'`$ lies in the union of inertia groups over $`\mathcal T_D'`$,
and $`T(\gamma')=T(s)^e=y_0 I`$. Let $`a'\in\mathbb N`$ and $`j\in\mathbb N`$ with $`1\le j\le 4M+2`$.
By (i'), $`(y_0^{\ell^{a'}})^j=\zeta^{e j\ell^{a'}}`$. If $`(\zeta^{e j\ell^{a'}})^{\ell^c}=1`$ for
some $`c\in\mathbb N`$, then $`y_0^{j\ell^{a'+c}}=1`$, so $`M_\omega\mid j_1 j\ell^{a'+c}`$ by (iv').
Using (g), $`p^{s_D+6}\mid j_1 j\ell^{a'+c}`$ for a prime $`p\in\{2,5\}`$ with $`p\ne\ell`$, forcing
$`p^{s_D+6}\mid j_1 j`$. Since $`j_1\ge 1`$ and $`j\ge 1`$, we get $`2^{s_D}\le p^{s_D+6}\le j_1 j\le
m_D(4r_D+2)`$ (using $`j_1\le m_D`$ and $`M\le r_D`$). By [Definition A.373](../definitions/grh_data_2.md),
$`m_D=2^{e''+1}\ge 2`$ and $`s_D=22(e''+1)`$, so $`2^{s_D}=m_D^{22}`$, while $`m_D\ge\exp(L_X/2)`$ and
$`r_D\le 3\exp(5L_X)\le 3m_D^{10}`$. Hence

```math
2^{s_D}\le m_D(4r_D+2)\le m_D(12m_D^{10}+2)\le 14m_D^{11}<m_D^{22}=2^{s_D},
```

a contradiction (since $`m_D^{11}\ge 2^{11}=2048>14`$). Thus $`(\zeta^{e
j\ell^{a'}})^{\ell^c}\ne(\zeta^0)^{\ell^c}`$ for every $`c\in\mathbb N`$, and Claim 2 yields

```math
\bigl\|(y_0^{\ell^{a'}})^j-1\bigr\|_\ell=\|\zeta^{e j\ell^{a'}}-\zeta^0\|_\ell=1.
```

This proves Field 5 of [Definition A.524](../definitions/grh_is_row_2.md), completing the proof of
$`\mathrm{is\,row}(D,t,J^\ast,T)`$.

Fix any $`\vartheta,V,y,H,S`$ satisfying the hypotheses of the trace assertion
([Definition A.525](../definitions/grh_has_row.md)). Because $`V`$ has the same index sets $`r,n`$, its rank
difference is also $`t`$. By [Weight-zero automorphic
characters with prescribed tame support](../definitions/grh_data_tame_char.md), $`\vartheta_{\mathrm{aut}}`$ has weight zero. As for
$`\mu_O^{-1}`$, its inverse has weight zero and inverse tame part. The same $`\mathcal W_E`$ and the
construction in [Algebraic Hecke character
attached to a weighted norm-one character](../definitions/grh_has_weight_to_algebraic.md) give
$`\Theta_\vartheta=(\vartheta_{\mathrm{aut}}^{-1})^{\mathrm{alg}}_{0,0}`$. Its avatar, viewed as
field-valued, is $`\beta=\psi_{\vartheta,\iota_\ell}`$ ([The
$`\ell`$-adic avatar of the base change of the inverse of the character underlying $`\vartheta`$](../definitions/grh_inv_avatar.md)).
Put $`\nu=\chi_{V,\ell}^{-1}`$ ([Definition A.513](../definitions/grh_chi_one_inv.md)) and
$`\kappa_{\mathrm{cyc}}=\chi_\ell^{-1}`$.

For each $`g\in G`$ write $`F_g=\mathcal F^{\mathrm{loc}}(E,g)`$ and for a datum $`x`$ write $`w=w_x`$,
with $`s_x`$ its Frobenius as above. The following identity holds eventually along $`F_g`$.

```math
-\nu(s_x)\,\iota_\ell([X^{N-1}]H(w))=\beta(s_x)\alpha(s_x)\,\iota_\ell(b(w,1))+\sum_{e=0}^{t-1}\kappa_{\mathrm{cyc}}(s_x)^e.
```

Use $`y`$ also for the underlying function of the form. By the eigenform hypothesis
([Definition A.289](../definitions/grh_is_eigenform.md)), $`y\ne0`$ and at all but finitely many places of
prime norm it is spherical with the indicated Hecke polynomial and the place is split. The level
places of $`V`$ form the finite image of its combined chosen and twist place map
([Definition A.409](../definitions/grh_aux_pair_2.md)). By
[Lemma A.195](grh_eventually_not_mem_star_not_mem.md) and
[Lemma A.218](grh_eventually_most_frobenii.md), we may impose the spherical Hecke
condition, require both $`w`$ and $`\bar w`$ to lie outside the level places, and require
$`\ell\notin\mathfrak p_w`$, all eventually in $`\mathcal F^{\mathrm{Frob}}(E)`$ and hence in $`F_g`$.

For either $`\Lambda=\Theta`$ or $`\Lambda=\Theta_\vartheta`$, the kernel of $`\Lambda_f`$ is open by
[Algebraic Hecke character attached to a weighted
norm-one character](../definitions/grh_has_weight_to_algebraic.md). In the restricted product of the $`E_w^\times`$ with respect to their local
unit groups ([Definition A.98](../definitions/grh_af.md)), an open identity neighbourhood contains the
local unit groups in every individual factor outside a finite set. Thus both finite characters
are trivial on local units at $`w`$ after excluding finitely many more places. At a remaining
datum $`x=(w,A_x,s_x)`$, applying [Realizing inverse
Frobenius powers at a prescribed valuation](grh_exists_local_artin_eq.md) with $`n=1`$ gives an element of $`E_w^\times`$ with
additive order $`1`$ whose image under the local Artin map is the class of $`s_x`$. The map is the
one in [The Local Artin Map at a Finite Place](../definitions/grh_local_artin.md). This element
differs from the chosen [uniformizer](../definitions/grh_uniformizer_2.md) by a local unit, so
both finite characters have the same values on their respective
[uniformizer](../definitions/grh_uniformizer_2.md) idèles as on its idèle. By
Evaluation of a $`p`$-adic avatar on a local Artin class [↗](grh_avatar_local_artin.md),
the avatars at $`s_x`$ therefore have values $`\iota_\ell(\Theta_f(u_w))`$ and
$`\iota_\ell((\Theta_\vartheta)_f(u_w))`$, where $`u_w`$ is the finite idèle of the chosen
[uniformizer](../definitions/grh_uniformizer_2.md) at $`w`$.

At such a datum let $`q=|k_w|`$, $`A=\mathrm{frob\,value}(a^{\mathrm{src}}_V,r,w)`$, and
$`B=\mathrm{frob\,value}(b^{\mathrm{tgt}}(V),n,w)`$
([Definition A.295](../definitions/grh_frob_value.md)), where
$`a^{\mathrm{src}}_V=\upsilon_{U(1)}^{\#\{i\in r:\varepsilon_V(i)=-1\}}`$ and
$`b^{\mathrm{tgt}}(V)=\mu_V\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$ by
[Definition A.419](../definitions/grh_aux_pair_lifts.md). The latter two scalars are nonzero because
each is the value of a unitary Hecke character ([Unitary Hecke
characters of a CM field](../definitions/grh_hecke_char.md)) at the chosen [uniformizer](../definitions/grh_uniformizer_2.md)
idèle ([Value of a unitary Hecke character at the chosen local
uniformizer](../definitions/grh_at_unif.md)) times a power of $`\sqrt q`$. If $`z_j`$ are the spherical Hecke eigenvalues supplied
by the Hecke polynomial condition, then

```math
H(w)(X)=\sum_{j=0}^{N}(-1)^j q^{\binom j2}z_j X^{N-j}.
```

The corresponding operator polynomial acts on $`y`$ with scalar polynomial
$`Q(Z)=\sum_{j=0}^{N}(-Z)^j q^{\binom j2}z_j`$, by
[Lemma A.292](grh_is_spherical_with_of_hecke_split.md). On the same nonzero vector the
lifting condition ([Definition A.419](../definitions/grh_aux_pair_lifts.md),
$`\left((q,m,X)\mapsto\prod_{l=0}^{m-1}(1-q^{l}X)\right)`$ [↗](../definitions/grh_trivial_hecke.md))
gives another scalar for each value of $`Z`$. Cancelling $`y`$ yields

```math
Q(Z)=\prod_{e=0}^{t-1}(1-q^e AZ)\sum_{j=0}^{M}(-q^t AZ/B)^j q^{\binom j2}b(w,j).
```

At the split place $`w`$, $`K=\mathrm{GL}_n(\mathcal O_w)`$ acts through the split embedding and
fixes $`y`$ by sphericality ([Definition A.286](../definitions/grh_spherical_at.md),
[Integral adelic unitary subgroup supported at a finite
place and its conjugate](../definitions/grh_max_compact_at.md), [Definition A.105](../definitions/grh_loc_int_2.md)). At index zero the
diagonal matrix $`\varpi^{(0)}`$ is the identity, so the basic double coset is $`K`$. The defining
coset sum has one contributing coset and its representative acts trivially on $`y`$
([Definition A.285](../definitions/grh_hecke_split.md)). Thus $`T_{w,0}y=y`$. Since $`T_{w,0}y=z_0y`$ and
$`y\ne0`$, $`z_0=1`$. The displayed expansion of $`H(w)`$ has leading coefficient $`z_0`$ and zero
coefficients above degree $`N`$ ([Definition A.287](../definitions/grh_hecke_poly_2.md)), so $`H(w)`$ is
monic of degree $`N`$. Thus $`Q(0)=z_0=1`$, while at $`Z=0`$ the product in the lifting identity
equals $`1`$ and the sum equals $`b(w,0)`$, giving $`b(w,0)=1`$. Since $`M,N\ge 1`$, differentiating at
zero gives $`Q'(0)=[X^{N-1}]H(w)`$ on the left. On the right the derivative of the product of
linear factors is $`-A\sum_{e=0}^{t-1}q^e`$, since all factors have constant term $`1`$. The other
factor has derivative $`-q^t A b(w,1)/B`$. Thus

```math
-A^{-1}[X^{N-1}]H(w)=\sum_{e=0}^{t-1}q^e+\frac{q^t}{B}b(w,1).
```

Let $`u_w`$ be the finite idèle with the chosen [uniformizer](../definitions/grh_uniformizer_2.md)
$`\varpi_w`$ at $`w`$ and $`1`$ elsewhere ([Value of a unitary Hecke
character at the chosen local uniformizer](../definitions/grh_at_unif.md)). Write $`\mathrm{bc}(\mu)(u)=\mu(u/\bar u)`$ for
base change ([Twisted base change of an automorphic
character](../definitions/grh_space_char.md)). By [Definition A.295](../definitions/grh_frob_value.md) and
[The space character of an even-rank twist is base
change](grh_space_char_rank_twist.md),

```math
B=\mathrm{bc}(\mu_V)(u_w)(\sqrt q)^N.
```

The chosen [uniformizer](../definitions/grh_uniformizer_2.md) has multiplicative valuation
$`\exp(-1)`$ ([Value of a unitary Hecke character at the chosen
local uniformizer](../definitions/grh_at_unif.md)), so its additive order at $`w`$ is $`1`$. The normalized local absolute value is
$`|x|_w=q^{-\mathrm{ord}_w(x)}`$, and every other component of $`u_w`$ is $`1`$. Hence
$`|u_w|_{\mathbb A_f}=q^{-1}`$. The factor from the finite idèle norm in
[Algebraic Hecke character attached to a weighted
norm-one character](../definitions/grh_has_weight_to_algebraic.md) is $`(\sqrt q)^{-2a}`$ for $`(k',j)=(0,a)`$ and $`1`$ for $`(k',j)=(0,0)`$.
Therefore the finite parts of the two algebraic characters satisfy

```math
\begin{aligned}
\Theta_f(u_w)\,(\Theta_\vartheta)_f(u_w)
&=\mathrm{bc}(\mu_O)^{-1}(u_w)\,
 \mathrm{bc}(\vartheta_{\mathrm{aut}})^{-1}(u_w)(\sqrt q)^{-2a}\\
&=\frac{q^t}{B}.
\end{aligned}
```

The last equality uses multiplicativity of base change, the assumed equality
$`\mu_V=\mu_O\,\vartheta_{\mathrm{aut}}`$, and $`2t-N=-2a`$ together with $`q=(\sqrt q)^2`$
([The absolute norm of a finite place equals the square
of its real square root, as a complex number](grh_fin_place_q_eq_sqrt_sq.md)). The eventual avatar formulas now give
$`\iota_\ell(q^t/B)=\alpha(s_x)\beta(s_x)`$. Since $`w\nmid\ell`$ and $`s_x`$ is geometric Frobenius,
[Lemma A.514](grh_chi_one_inv_spec.md) for $`V`$ with $`k=1`$ gives
$`\nu(s_x)=\iota_\ell(A^{-1})`$ since its $`\nu_w`$ is the Frobenius value of $`a^{\mathrm{src}}_V`$,
and [The inverse cyclotomic character at geometric
Frobenius](grh_cyc_inv_eq_of_is_frob.md) gives $`\kappa_{\mathrm{cyc}}(s_x)=\iota_\ell(q)`$. Applying $`\iota_\ell`$ to the
coefficient identity proves the eventual equality, since $`\iota_\ell`$ fixes rational integers.

Finally fix $`g\in G`$ and let $`C_h(X)=\det(XI-S(h))`$ for $`h\in G`$. By attachment with the
identity map ([Definition A.220](../definitions/grh_attached.md)), for each $`\eta>0`$ the inequality

```math
\bigl\|[X^{N-1}]C_{s_x}-\iota_\ell([X^{N-1}]H(w_x))\bigr\|_\ell\le\eta
```

holds eventually along $`\mathcal F^{\mathrm{Frob}}(E)`$ and hence along $`F_g`$. Since
$`h\mapsto[X^{N-1}]C_h`$ is continuous by continuity of $`S`$, the definition of $`F_g`$ implies
$`[X^{N-1}]C_{s_x}\to[X^{N-1}]C_g`$. The ultrametric inequality therefore gives
$`\iota_\ell([X^{N-1}]H(w_x))\to[X^{N-1}]C_g=-\mathrm{tr}S(g)`$.

The avatars $`\nu,\alpha,\beta`$ are continuous by
[Continuity of the p-adic avatar of an
algebraic Hecke character](grh_alg_hecke_char_continuous_avatar.md) and $`\kappa_{\mathrm{cyc}}`$ is continuous by continuity of the
cyclotomic character and inversion [Jean-Marc Fontaine and Yi Ouyang, *Theory of p-adic Galois representations*]. Then
[Convergence of continuous functions along the
Frobenius filter at a Galois element](grh_tendsto_most_frobenii_at.md) gives convergence of their values at $`s_x`$ to their values
at $`g`$. Together with the assumed limit for $`b(w,1)`$, continuity of field operations gives the
limits of both sides of the eventual equality. Write $`\pi(x)=s_x`$. If $`F_g`$ contained the empty
set, its description as an infimum would give a set $`C\in\mathcal F^{\mathrm{Frob}}(E)`$ and an
open neighbourhood $`U`$ of $`g`$ with $`C\cap\pi^{-1}(U)=\varnothing`$. Hence
$`C\subseteq\pi^{-1}(G\setminus U)`$, so $`\pi(x)\in G\setminus U`$ eventually along $`\mathcal
F^{\mathrm{Frob}}(E)`$. By the defining property of $`C`$ applied to $`U`$, there would be a nonempty
open $`W\subseteq U`$ and a finite exceptional set of places such that every datum with $`s_x\in W`$
outside those places belongs to $`C`$.

To obtain such a datum, take a coset $`\gamma\mathrm{Gal}(\Omega/L)`$ contained in $`W`$ for a
finite Galois extension $`L/E`$. Chebotarev gives positive Dirichlet density for the places
unramified in $`L`$ whose arithmetic Frobenius class in $`\mathrm{Gal}(L/E)`$ is the class of
$`\gamma^{-1}|_L`$. Places of residue degree at least two over $`\mathbb Q`$ have Dirichlet density
zero since their norm sum for real $`z>1`$ is bounded by $`[E:\mathbb Q]\sum_{p\text{
prime}}p^{-2z}`$ as $`z\downarrow1`$. A finite set has density zero as well. We can therefore take
one of these places of prime norm outside the exceptional set. Choose a prime of $`L`$ above it
whose arithmetic Frobenius equals $`\gamma^{-1}|_L`$, and extend that prime to a valuation subring
of $`\Omega`$ ([Neukirch, *Algebraic Number Theory*, Ch. II, Extension Theorem (8.1),
pp. 160–162], applied over $`L`$). The arithmetic Frobenius
lift exists by the preceding finite-level residue-action argument at this valuation subring,
using the norm of the new place. Its restriction to $`L`$ is the specified arithmetic Frobenius by
unramifiedness. Its inverse $`s_x`$ belongs to $`\gamma\mathrm{Gal}(\Omega/L)\subseteq W`$.
This gives $`x\in C\cap\pi^{-1}(U)`$, a contradiction. (Note: Sharifi,
*Algebraic Number Theory*,
[Theorem 7.2.2](https://www.math.ucla.edu/~sharifi/notes/algnum-ch07.html).)

Thus $`F_g`$ is proper, and uniqueness of limits in the Hausdorff field $`\overline{\mathbb
Q}_\ell`$ gives

```math
\nu(g)\mathrm{tr}S(g)=\beta(g)\alpha(g)\mathrm{tr}R(g)+\sum_{e=0}^{t-1}\kappa_{\mathrm{cyc}}(g)^e.
```

The scalar multiplications defining $`S^{\mathrm{norm}}_V`$
([Definition A.515](../definitions/grh_normalised_rep.md)) and $`T`$ turn this into the required trace
identity. The construction of $`T`$ preceded the choice of $`\vartheta,V,y,H,S`$, so the same $`T`$
supplies the witness in $`\mathrm{has\,row}(O,b,T)`$ with $`J_T=J^\ast`$
([Definition A.525](../definitions/grh_has_row.md)).

*Results from the literature on which this result depends:* Base change of automorphic characters from $`U(1)`$ to $`\mathrm{GL}(1)`$ [Rogawski, *Automorphic Representations of Unitary Groups in Three Variables*, cf.]; Algebraic Hecke characters (type $`A_0`$) and their unitary normalization [Schappacher, *Periods of Hecke Characters*, Ch. 0, §1, Definition, p. 1].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RowsExist.lean#L29-L55)

```lean
/-- Given an auxiliary pair O, with character μ, labels c apt for the trivial twist, and a
`IsLabelledColumn` R with system b whose shifted jumps obey `IsRowType`, there is one row T serving
every twist ϑ: forms lifting b with character μϑ satisfy `HasRow`.

Galois representations of theta lifts: irreducible block plus string. -/
lemma exists_row_for_all_twists {c} (hO : IsApt O c 1) b J R (h :
  IsLabelledColumn (m := r) O (card r) J c ∅ R) (s : ∀ g, (mostFrobeniiAt _ g).Tendsto (ιℓ <|
  b ·.w 1) (nhds (R g).1.trace)) (hJ : IsRowType D (card r) O.rankDiff fun σ ↦
  (J σ).map (· - ((card r - O.rankDiff) / 2 - cmSign σ * O.weight (.mk σ)))) : ∃ T, HasRow O b T :=
  have ⟨N', a, ha⟩ : 2 ∣ card n ∧ 2 ∣ (card r - O.rankDiff : ℤ) := by grind [IsApt]
  ⟨_, ⟨_, (h.twist_avatar O.hasWeight.inv 0 a (by grind [IsApt]) hO (hO.tame_part_eq.rec
    (by aesop))).isRow hO (by simpa [HasWeight.toAlgebraic, IsHeckeOfType.toAlgebraic, cmSign,
    apply_ite, ha, sub_eq_add_neg] using hJ)⟩, @fun ϑ V _ _ S h₃ hy f U σ ↦ by
  simp [trace_eq_neg_charpoly_nextCoeff (S _).1, nextCoeff, O.rank_lt.ne_zero, TameChar.invAvatar]
  apply tendsto_nhds_unique (.congr' (mem_inf_of_left _)
    (.neg (.mul _ (U.tendsto_charpoly_coeff ..)))) (.add (.mul _ (.mul _ (s σ))) _)
  any_goals apply tendsto_mostFrobeniiAt (g := σ) _
  filter_upwards [eventually_mostFrobenii (f.2.and (eventually_notMem_star_notMem ℓ
    (.image V.placeAt ⊤))), (ϑ.hasWeight.inv.toAlgebraic 0 0).eventually_avatar_frob,
    (O.hasWeight.inv.toAlgebraic 0 a).eventually_avatar_frob] with x ⟨u, o, _, hl⟩ d d'
  choose _ z s E v using u x.prime_q
  have k T :=
    (smul_left_inj f.1).1 ((isSphericalWith_of_heckeSplit z v).2 T ▸ (hy _ ‹_› (by aesop)).2 T)
  obtain ⟨m, i, l⟩ := (u x.prime_q).2.isMonicOfDegree f.1, k 0, congr(-deriv ($(k ·)) 0)
  simp (disch := fun_prop) only [heckePolyEval, trivialHecke, smul_eq_mul, deriv_fun_mul,
    deriv_fun_finsetProd, deriv_fun_sum, deriv_fun_pow] at i l; simp [E, ← sum_mul, zero_pow_eq,
    O.rank_lt.pos, isMonicOfDegree_iff, sum_range_succ', hO.odd.1.pos] at i l m
  simp [↓d, ↓d', E, chiOneInv_spec x.isPlaceOver hl 1, x.isFrob, HasWeight.toAlgebraic,
    cycInv_eq_of_isFrob x hl, field, HeckeChar.atUnif,
    heckeCoeff, h₃, ← ha, ← i, m, AutChar.frobValue, Nat.sub_sub_self O.rank_lt.pos, l, zpow_sub₀,
    _root_.spaceChar_rankTwist N', ← map_natCast ιℓ, FinPlace.q_eq_sqrt_sq, pow_sub₀, O.rank_lt.le]
  ring⟩
```
