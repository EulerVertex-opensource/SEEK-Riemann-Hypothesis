---
type: lemma
title: "Spherical local–global compatibility in odd rank for stably unramified CM fields"
status: draft
source:
  kind: note
depends_on: [grh_spherical_compat_of_split, grh_exists_quadratic_step, grh_exists_is_weak_base_change_of_matching, grh_gap_exists_attached_descent, grh_tendsto_charpoly_coeff, grh_dense_of_most_frobenii, grh_chebotarev, grh_is_split_of_q_prime, grh_is_good_at_iff, grh_artin_at_trivial_iff_decomp_group_le, grh_artin_at_units_trivial_iff_unramified, grh_artin_map_loc_idele, grh_v_local_norm, lib_decomposition_inertia_algebraic_closure, lib_hilbert_ramification_galois, lib_infinite_galois_theory, lib_semisimple_modules_same_character, lib_jacobson_radical_semisimple_modules]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_embedded_number_field, grh_cm_type_2, grh_stably_unram, grh_spherical_compat, grh_std_space_2, grh_space_forms, grh_attached, grh_is_trace_nondeg, grh_is_good_at, grh_has_jumps_at, grh_jumps, grh_weight_base_change, grh_poly_kills_at, grh_has_hecke_poly_at, grh_is_finite_type_at, grh_is_weak_base_change, grh_is_step, grh_is_step_unramified_at, grh_is_matched_2, grh_is_local_matching, grh_is_norm_root, grh_is_root_quotient, grh_cocycles_split, grh_local_level, grh_step_field, grh_symmetrise, grh_idele_char, grh_most_frobenii, grh_most_frobenii_at, grh_frobenius_datum, grh_artin_at, grh_artin_map_2, grh_is_pro_galois, lib_unitary_group_hermitian_adelic, grh_fin_place]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "sphericalCompat_of_odd"
  module: "Lib.GaloisRep.Main.AvatarCompatibility"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AvatarCompatibility.lean"
  lines: "109-155"
---

## Statement

Fix a prime $`\ell`$ and a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$ and a [CM type](../definitions/grh_cm_type_2.md), a choice of complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Assume that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), that is, $`E`$ contains a primitive $`5040`$th root of unity. Let $`a\in\mathbb N`$ be odd and let $`w`$ be any finite place of $`E`$. Then [spherical local–global compatibility](../definitions/grh_spherical_compat.md) holds at $`w`$, with parameter $`N=a`$, for the [standard definite hermitian space](../definitions/grh_std_space_2.md) $`I_n`$ of rank $`a`$, indexed by $`n=\{0,1,\ldots,a-1\}`$.

## Proof

The proof uses descent along one quadratic step. For every $`T\in\mathbb N`$ a quadratic step $`L_T/E`$ is chosen in which all places dividing a large integer $`n_T`$ become split over an imaginary quadratic subfield. Over $`L_T`$, [spherical compatibility at split places](grh_spherical_compat_of_split.md) supplies a representation, which descends to an open subgroup $`N_T`$ of $`\mathrm{Gal}(\Omega/E)`$. The representation at step $`0`$ is conjugate to the one at each later step where both are defined. It is extended to all of $`\mathrm{Gal}(\Omega/E)`$ through the quotient by the elements that all later steps kill, and this quotient is small enough because it contains the relevant inertia groups.

**Notation.** Put $`\Gamma=\mathrm{Gal}(\Omega/E)`$ with the Krull topology, acting on $`\Omega`$ in the natural way. This makes $`\Gamma`$ a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/E`$, as required by the Artin-map lemmas used below. Put $`k=\overline{\mathbb Q}_\ell`$ and $`n=\{0,\ldots,a-1\}`$. For a finite place $`x`$ of a number field $`F\subseteq\Omega`$, write $`\mathfrak p_x`$ for its prime ideal of $`\mathcal O_F`$, $`q_x=|\mathcal O_F/\mathfrak p_x|`$, and $`\bar x`$ for its complex conjugate when $`F`$ is CM. A valuation subring $`A`$ of $`\Omega`$, with valuation $`|\cdot|_A`$ and maximal ideal $`\mathfrak m_A`$, *lies over* $`x`$ if, for $`c\in\mathcal O_F`$, $`|c|_A<1`$ exactly when $`c\in\mathfrak p_x`$. For a closed subgroup $`G\le\Gamma`$ we write $`D_A(G)=\{g\in G:g(A)=A\}`$ and $`I_A(G)`$ for the elements of $`D_A(G)`$ acting trivially on $`A/\mathfrak m_A`$. We abbreviate $`D_A=D_A(\Gamma)`$ and $`I_A=I_A(\Gamma)`$.

Fix a family $`P=(P_v)_v`$ of polynomials, a weight $`\kappa`$, and a form $`f\in\mathcal A_\kappa(I_n)`$ (a [form of weight](../definitions/grh_space_forms.md) $`\kappa`$) that is an eigenform for $`P`$. By the [definition](../definitions/grh_spherical_compat.md) we must prove two things. First, some representation $`r\colon\Gamma\to\mathrm{GL}_n(k)`$ is [attached](../definitions/grh_attached.md) to $`P`$. Second, the three local clauses hold at every $`A`$ over $`w`$, for every representation attached to $`P`$, when $`f`$ is right $`K_w`$-invariant.

### Step 1: a finite set of places controlling the level of $`f`$

Let $`G_f=G_f(E,n)`$ be the finite adelic unitary group and $`K_f=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ its [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), which is compact and open in $`G_f`$. For $`g\in G_f`$ and a finite place $`v`$, $`g_v\in\mathrm{GL}_n(E_v)`$ is the component at $`v`$. For a finite place $`x`$, $`K_x`$ denotes the elements of $`K_f`$ whose components outside $`\{x,\bar x\}`$ are the identity. The form $`f`$ is *spherical at $`x`$&#8203;* if $`f(gk)=f(g)`$ for all $`g\in G_f`$ and $`k\in K_x`$.

**Claim 1.** There is a finite set $`S`$ of finite places of $`E`$ such that $`f(gk)=f(g)`$ for all $`g\in G_f`$ and all $`k\in K_f`$ with $`k_v=1`$ for every $`v\in S`$. Consequently $`f`$ is spherical at every finite place $`x`$ with $`x\notin S`$ and $`\bar x\notin S`$.

*Proof.* Let $`H=\{k\in G_f: f(gk)=f(g)\ \forall g\}`$ be the right stabilizer of $`f`$. It is a subgroup, and it is open because $`f`$ is a form. The complement of an open subgroup is a union of cosets $`gH`$, each open, so $`H`$ is also closed. Hence $`K_f\setminus H=K_f\cap(G_f\setminus H)`$ is a closed subset of the compact set $`K_f`$, so it is compact. For each finite place $`v`$, the component map $`g\mapsto g_v`$ is continuous, because $`G_f`$ carries the subspace topology of $`\mathrm{GL}_n(\mathbb A_{E,f})`$ and the projection of the restricted product $`\mathbb A_{E,f}`$ to $`E_v`$ is continuous. Since $`\{1\}`$ is closed in the Hausdorff group $`\mathrm{GL}_n(E_v)`$, the set $`U_v=\{g\in G_f:g_v\ne1\}`$ is open. Every $`g\in K_f\setminus H`$ is different from $`1`$, because $`1\in H`$. An element of $`\mathrm{GL}_n(\mathbb A_{E,f})`$ is determined by its components, so some $`g_v\ne1`$. Thus the $`U_v`$ cover $`K_f\setminus H`$, and by compactness finitely many $`U_v`$, $`v\in S`$, already cover it. If $`k\in K_f`$ has $`k_v=1`$ for all $`v\in S`$, then $`k`$ lies in no $`U_v`$ with $`v\in S`$. Hence $`k\notin K_f\setminus H`$, so $`k\in H`$. For the consequence, let $`x,\bar x\notin S`$. Every $`k\in K_x`$ has identity components outside $`\{x,\bar x\}`$, in particular at all $`v\in S`$, so $`k\in H`$. $`\square`$

Fix such an $`S`$. Put $`M_S=\max_{v\in S}q_v`$, with $`M_S=0`$ if $`S=\varnothing`$, and for $`T\in\mathbb N`$ put

```math
n_T=\ell\cdot\bigl(T+q_w+M_S\bigr)!\ \in\mathbb N .
```

Then $`n_T\ne0`$.

**Claim 2.** Let $`x`$ be a finite place of $`E`$ with $`q_x\le T+q_w+M_S`$. Then $`n_T\in\mathfrak p_x`$. In particular $`n_T\in\mathfrak p_w`$ for every $`T`$, $`n_0\in\mathfrak p_v`$ for every $`v\in S`$, and $`n_{T'}\in\mathfrak p_x`$ whenever $`q_x\le T'`$.

*Proof.* The ideal $`\mathfrak p_x`$ is nonzero and proper, so $`\mathcal O_E/\mathfrak p_x`$ is a finite ring with $`0\ne1`$. Hence $`q_x\ge2`$. The additive group $`\mathcal O_E/\mathfrak p_x`$ has order $`q_x`$, so $`q_x\cdot1\in\mathfrak p_x`$ by Lagrange's theorem. Since $`1\le q_x\le T+q_w+M_S`$, $`q_x`$ divides $`(T+q_w+M_S)!`$, so $`n_T`$ is an integer multiple of $`q_x`$ and lies in $`\mathfrak p_x`$. The three special cases hold because $`q_w\le T+q_w+M_S`$, because $`q_v\le M_S`$ for $`v\in S`$, and because $`T'\le T'+q_w+M_S`$. $`\square`$

**Claim 3.** Let $`F\subseteq\Omega`$ be a number field, $`x`$ a finite place of $`F`$, $`A`$ a valuation subring of $`\Omega`$ over $`x`$, and $`m\in\mathbb N`$. Then $`|m|_A=1`$ if and only if $`m\notin\mathfrak p_x`$.

*Proof.* By the ultrametric inequality and $`|1|_A=1`$, induction gives $`|m|_A\le1`$ for every $`m\in\mathbb N`$. Since $`A`$ lies over $`x`$, $`|m|_A<1`$ exactly when $`m\in\mathfrak p_x`$. Hence $`|m|_A=1`$ exactly when $`m\notin\mathfrak p_x`$. $`\square`$

### Step 2: the quadratic steps

For each $`T\in\mathbb N`$ apply [the quadratic step lemma](grh_exists_quadratic_step.md) with the nonzero natural number $`n_T`$. It gives a continuous character $`\chi_T\colon\Gamma\to\mathbb Q/\mathbb Z`$, the subgroup $`U_T=\ker\chi_T^{\mathrm{sym}}`$ (kernel of the [symmetrisation](../definitions/grh_symmetrise.md)), the [step field](../definitions/grh_step_field.md) $`L_T=\Omega^{U_T}`$, the subgroup $`N_T=U_T\cap\ker\chi_T`$, an integer $`D_T\equiv3\pmod 4`$, and a $`\mathbb Q(\sqrt{-D_T})`$-algebra structure on $`L_T`$, satisfying the following four assertions. Write $`\mu_T=(\chi_T)_{\mathbb A}`$ for the [finite idele character](../definitions/grh_idele_char.md) of $`\chi_T`$.

- (S1) $`(L_T,\mu_T)`$ is a [step](../definitions/grh_is_step.md) over $`E`$.
- (S2) There is $`m_T\in\mathbb N`$ with the following property. Let $`H\le\Gamma`$ contain $`I_A`$ for every valuation subring $`A`$ over every finite place $`x`$ with $`n_T\notin\mathfrak p_x`$ and $`q_x\le m_T`$. Then every $`g\in\Gamma`$ admits $`h\in H`$ with $`gh\in N_T`$.
- (S3) Every finite place of $`L_T`$ whose prime contains $`n_T`$ lies over a place of $`\mathbb Q(\sqrt{-D_T})`$ that is split prime to the discriminant, in the sense of [the split-place lemma](grh_spherical_compat_of_split.md).
- (S4) For every finite place $`x`$ of $`E`$ with $`n_T\in\mathfrak p_x`$ and every $`A`$ over $`x`$: $`D_A\le U_T`$, $`I_A\le N_T`$, and if $`\bar x\ne x`$ then $`D_A\le N_T`$.

The characters $`\chi_T`$ and $`\chi_T^{\mathrm{sym}}`$ are continuous with values in a discrete group, so $`U_T`$, $`\ker\chi_T`$ and $`N_T`$ are open subgroups of $`\Gamma`$. They are normal, being intersections of kernels of homomorphisms. Open subgroups of a topological group are closed. By (S1), $`L_T`$ is a CM number field, Galois of prime degree over $`E`$. By the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`\mathrm{Gal}(\Omega/L_T)=U_T`$. Every element of $`N_T\subseteq U_T`$ fixes $`L_T`$. We write $`i_T(s)`$ for $`s\in N_T`$ regarded as an element of $`\mathrm{Gal}(\Omega/L_T)`$; it acts on $`\Omega`$ exactly as $`s`$. Consequently, for every valuation subring $`A`$, $`D_A(U_T)=D_A\cap U_T`$ and $`I_A(U_T)=I_A\cap U_T`$, since both are defined by the same conditions on the action on $`\Omega`$. The field $`L_T`$ contains $`E`$, hence a primitive $`5040`$th root of unity, so it is stably unramified. We equip $`L_T`$ with the CM type compatible with that of $`E`$: at an infinite place $`v'`$ of $`L_T`$ over the place $`v`$ of $`E`$, the chosen embedding is the one of the two conjugate embeddings inducing $`v'`$ whose restriction to $`E`$ is $`\Phi_v`$. Exactly one of them qualifies, since their restrictions to $`E`$ are $`\Phi_v`$ and $`\overline{\Phi_v}\ne\Phi_v`$. This is the compatibility required in the [definition of weak base change](../definitions/grh_is_weak_base_change.md), and it is the CM type used for $`L_T`$ throughout.

**Claim 4.** Let $`T\in\mathbb N`$, let $`x`$ be a finite place of $`E`$ with $`n_T\in\mathfrak p_x`$, and let $`A`$ lie over $`x`$.

- (a) The set $`\mathfrak p_u=\{c\in\mathcal O_{L_T}:|c|_A<1\}`$ is the prime ideal of a finite place $`u`$ of $`L_T`$, $`A`$ lies over $`u`$, and $`u`$ lies over $`x`$, that is, $`\mathfrak p_u\cap\mathcal O_E=\mathfrak p_x`$.
- (b) Every finite place $`u'`$ of $`L_T`$ over $`x`$ satisfies $`q_{u'}=q_x`$, and $`\sigma^{-1}(\mathfrak p_{u'})\ne\mathfrak p_{u'}`$ for every $`\sigma\in\mathrm{Gal}(L_T/E)`$ with $`\sigma\ne1`$.
- (c) $`x`$ is [step-unramified](../definitions/grh_is_step_unramified_at.md) for $`(L_T,\mu_T)`$.
- (d) If $`\bar x\ne x`$, then $`x`$ is [matched](../definitions/grh_is_matched_2.md) for $`(L_T,\mu_T)`$.

*Proof.* (a) Every $`c\in\mathcal O_{L_T}`$ lies in $`A`$, because valuation rings are integrally closed. Indeed, let $`c`$ satisfy $`c^d+b_{d-1}c^{d-1}+\cdots+b_0=0`$ with $`b_j\in A`$. If $`c\notin A`$, then $`c^{-1}\in A`$ and $`c=-(b_{d-1}+b_{d-2}c^{-1}+\cdots+b_0c^{-(d-1)})\in A`$, which is a contradiction. Hence $`\mathfrak p_u=\mathcal O_{L_T}\cap\mathfrak m_A`$ is the inverse image of a prime ideal, so it is a prime ideal of $`\mathcal O_{L_T}`$. Its intersection with $`\mathcal O_E`$ is $`\{c\in\mathcal O_E:|c|_A<1\}=\mathfrak p_x\ne0`$, so it is nonzero and defines a finite place $`u`$ over $`x`$. By construction $`A`$ lies over $`u`$.

(b) By (S4), $`D_A\le U_T=\mathrm{Gal}(\Omega/L_T)`$. Part 4 of [decomposition and inertia in the algebraic closure](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md), applied to $`E\subseteq L_T`$ and $`\mathfrak p_u=\mathfrak m_A\cap\mathcal O_{L_T}`$, gives $`e(u|x)=f(u|x)=1`$. Since $`L_T/E`$ is finite Galois, [Hilbert's ramification theory](../library/neukirch_algebraic_number_theory/assets/lib_hilbert_ramification_galois.md) shows that all primes of $`L_T`$ over $`x`$ have the same $`e`$ and $`f`$, namely $`1`$. So $`q_{u'}=q_x^{f}=q_x`$. The decomposition group $`\{\sigma:\sigma\mathfrak p_{u'}=\mathfrak p_{u'}\}`$ of $`u'`$ in $`\mathrm{Gal}(L_T/E)`$ has order $`ef=1`$. If $`\sigma\ne1`$ then $`\sigma^{-1}\ne1`$, so $`\sigma^{-1}(\mathfrak p_{u'})\ne\mathfrak p_{u'}`$.

(c) Let $`u'`$ be a finite place of $`L_T`$ over $`x`$. *First condition.* $`[L_T:E]`$ is prime, hence at least $`2`$, and $`|\mathrm{Gal}(L_T/E)|=[L_T:E]`$ because $`L_T/E`$ is Galois. So there is $`\sigma\ne1`$. Suppose $`\sigma`$ were in the inertia group of $`\mathfrak p_{u'}`$, that is, $`\sigma(c)-c\in\mathfrak p_{u'}`$ for all $`c\in\mathcal O_{L_T}`$. Then $`\sigma(c)\in\mathfrak p_{u'}`$ if and only if $`c\in\mathfrak p_{u'}`$, so $`\sigma^{-1}(\mathfrak p_{u'})=\mathfrak p_{u'}`$, contradicting (b). *Second condition.* Let $`y\in(L_{T,u'})^\times`$ with $`v_{u'}(y)=1`$, and let $`z=\mathrm N_{L_{T,u'}/E_x}(y)`$ be its local norm. By (b), $`q_x^1=q_{u'}`$, so [the valuation of a local norm](grh_v_local_norm.md) with $`f=1`$ gives $`v_x(z)=v_{u'}(y)=1`$. By (S4), $`I_A\le N_T\le\ker\chi_T`$. The direction "$`\Leftarrow`$" of [the unramified criterion for local Artin images](grh_artin_at_units_trivial_iff_unramified.md) then gives $`\chi_T^{\mathrm{ab}}(\mathrm{Art}_x(z))=0`$, where $`\mathrm{Art}_x`$ is the [local Artin homomorphism](../definitions/grh_artin_at.md). By [the global Artin map on a local idele](grh_artin_map_loc_idele.md), $`\mathrm{Art}([z]_x)=\mathrm{Art}_x(z)`$, where $`\mathrm{Art}`$ is the [global Artin homomorphism](../definitions/grh_artin_map_2.md). By the definition of $`\mu_T`$, $`\mu_T([z]_x)=\exp(2\pi i\cdot0)=1`$.

(d) By (S4), $`D_A\le N_T\le\ker\chi_T`$. By [triviality on the local Artin image](grh_artin_at_trivial_iff_decomp_group_le.md), $`\chi_T^{\mathrm{ab}}(\mathrm{Art}_x(z))=0`$ for every $`z\in E_x^\times`$. As in (c), this gives $`\mu_T([z]_x)=1`$. Together with (b), this is the definition of being matched. $`\square`$

### Step 3: weak base change and the representations over the steps

**Claim 5.** For every $`T`$ there are a form $`f'_T\in\mathcal A_{\kappa_T}(I_n)`$ over $`L_T`$ and a polynomial family $`P'_T`$ on the finite places of $`L_T`$ such that $`f'_T`$ is an eigenform for $`P'_T`$ and $`f'_T`$ is a [weak base change](../definitions/grh_is_weak_base_change.md) of $`f`$ for $`\mu_T`$ outside $`\varnothing`$. Here $`\kappa_T`$ is the [base change](../definitions/grh_weight_base_change.md) of $`\kappa`$ to $`L_T`$.

*Proof.* Apply [weak base change from matching local data](grh_exists_is_weak_base_change_of_matching.md) to $`E\subseteq L_T`$ with the compatible CM types, $`\mu=\mu_T`$ and $`Z=\varnothing`$. The field-theoretic hypotheses hold by (S1): $`L_T/E`$ is Galois of prime degree, both fields contain a primitive $`5040`$th root of unity, some $`c\in\mathcal O_{L_T}`$ has trace $`1`$, and $`\mu_T`$ has open kernel, is trivial on principal ideles, and satisfies the norm criterion. Take $`G=G'`$ the one-element group, $`a,a'`$ the trivial homomorphisms, $`L=G`$, $`L'=G'`$, label set $`J=\{\ast\}`$ with matching subset $`P_{\mathrm{match}}=J`$, and $`F_\ast=F'_\ast\equiv1`$. We check that these data form a [local matching](../definitions/grh_is_local_matching.md) for $`(\mu_T,\varnothing)`$. Choose $`\sigma\in\mathrm{Gal}(L_T/E)`$ with $`\sigma\ne1`$, as in Claim 4(c), and let $`r,r'`$ be the trivial homomorphisms to the one-element groups. The set of places of $`L_T`$ above $`\varnothing`$ is empty.

- *Condition 1.* Constant functions are bi-invariant, and each coset space has a single coset.
- *Condition 2.* The images of $`a,a'`$ are the identity, whose components are all the identity, and $`r\circ a`$, $`r'\circ a'`$ are the identities of the one-element groups. The kernels of $`r,r'`$ are the whole groups, which are exactly the elements with identity components at every place of the empty set.
- *Condition 3.* $`Z=\varnothing`$ is finite, and $`r'(\tau(k))`$ and $`r'(k)`$ both lie in $`L'=G'`$.
- *Condition 4.* $`M=(r')^{-1}(L')`$ is all of $`G_f(L_T,n)`$. It is open, and its inverse image under base change is $`G_f(E,n)=r^{-1}(L)`$.
- *Condition 5.* Take $`K=M`$. The [local level](../definitions/grh_local_level.md) at the empty set imposes no condition, so $`M\le K\le K_\varnothing`$. The idempotent $`e_\varnothing`$ has all components $`0`$, so $`u=0`$. For [cocycle splitting](../definitions/grh_cocycles_split.md), given $`s`$, take $`t=1`$. Then $`(1-0)t=I`$ and $`0\cdot(t^{-1}s\tau(t))=0=0\cdot I`$. For matching, both pulled-back functions are identically $`1`$, so $`\varphi(k^{-1}\delta\tau(k))=1=\varphi(\delta)`$. For any polynomial $`Q`$ in the specified set, take $`z=1\in R[X]`$. It is a [norm root](../definitions/grh_is_norm_root.md) of $`Q`$: first, $`(1-u)z=(1-u)\cdot1`$; next, $`z(A)=I_m`$ has determinant $`1\in D_R`$ for every square matrix $`A`$, including the empty one; finally, the twisted norm of the constant polynomial $`1`$ is $`1`$, because each coefficient map sends $`1`$ to $`1`$ and an empty or nonempty product of $`1`$'s is $`1`$, so the required identity reads $`(I+0)I^*=I`$. For any $`\gamma,x`$ for which $`x`$ is a [root quotient](../definitions/grh_is_root_quotient.md) of $`u\cdot z=0`$ at $`\gamma`$ (here $`x\cdot0^*=0`$ always holds), we have $`(F_\ast\circ r)(g)=1=\varphi(x)`$. Also $`x^{-1}\delta\in K`$ because $`K`$ is the whole group.

Take $`\iota=\varnothing`$ (so $`o`$ and $`\theta`$ are empty) and $`j_0=\ast`$. The Hecke operator $`A_\ast=\sum_{q\in G/L}F_\ast(\tilde q)\pi(a(\tilde q))`$ has one term and equals $`\pi(1)=\mathrm{id}`$. The same holds for $`A'_\ast`$. So the commutation hypotheses hold, and the hypotheses indexed by $`i\in\iota`$ are vacuous. The fixed space $`V=\mathcal A^{\pi(a(L))}`$ is the whole space. For a subrepresentation $`W`$ containing $`f`$, the intersection over $`\iota=\varnothing`$ is the whole space, so $`U_W=W`$. Since $`f\ne0`$ (as an eigenform), $`U_W\ne0`$. If $`U_W`$ is finite-dimensional, the restriction of $`A_\ast=\mathrm{id}`$ to it has trace $`\dim U_W`$, a positive integer, which is nonzero in $`\mathbb C`$. The lemma now gives $`f'_T`$ and $`P'_T`$ with the stated properties. $`\square`$

**Claim 6.** Let $`T\in\mathbb N`$, let $`x`$ be a finite place of $`E`$ with $`n_T\in\mathfrak p_x`$, let $`A`$ lie over $`x`$, and let $`u`$ be the place of $`L_T`$ from Claim 4(a). Then:

- (i) some representation $`\mathrm{Gal}(\Omega/L_T)\to\mathrm{GL}_n(k)`$ is attached to $`P'_T`$;
- (ii) if $`f`$ is spherical at $`x`$, then every $`r'`$ attached to $`P'_T`$ is [good](../definitions/grh_is_good_at.md) at $`A`$ and [has the jumps](../definitions/grh_has_jumps_at.md) $`J_{\kappa_T,a}`$ at $`A`$ ([jump multisets](../definitions/grh_jumps.md)). Moreover, if $`\bar u\ne u`$, then for every $`Q`$ such that $`f'_T`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`Q`$ at $`u`$, and every $`t\in\mathrm{Gal}(\Omega/L_T)`$ such that $`t^{-1}`$ stabilizes $`A`$ and acts on $`A/\mathfrak m_A`$ by $`c\mapsto c^{q_u}`$, the polynomial $`\iota_\ell(Q)`$ [annihilates](../definitions/grh_poly_kills_at.md) $`r'`$ at $`(A,t)`$.

*Proof.* Apply [spherical compatibility at split places](grh_spherical_compat_of_split.md) to the CM field $`L_T`$ with its embedding in $`\Omega`$ and compatible CM type, the odd integer $`a`$, $`D=D_T`$ with the $`\mathbb Q(\sqrt{-D_T})`$-algebra structure from the step, and the place $`u`$. The field $`L_T`$ is stably unramified. Let $`v'`$ be a finite place of $`L_T`$ with $`\ell\in\mathfrak p_{v'}`$ or $`v'=u`$. In the first case $`n_T=\ell\cdot(T+q_w+M_S)!\in\mathfrak p_{v'}`$. In the second case $`n_T\in\mathfrak p_x\subseteq\mathfrak p_u`$. In both cases (S3) shows that the place of $`\mathbb Q(\sqrt{-D_T})`$ below $`v'`$ is split prime to the discriminant. So spherical compatibility holds over $`L_T`$ at $`u`$. Applied to $`P'_T`$, $`\kappa_T`$ and the eigenform $`f'_T`$ (Claim 5), clause 1 gives (i). For (ii), suppose $`f`$ is spherical at $`x`$. By Claim 4(c) and clause 1 of the weak base change in Claim 5 (note $`x\notin\varnothing`$), $`f'_T`$ is spherical at $`u`$. Clause 2 of spherical compatibility, at the valuation ring $`A`$ over $`u`$, gives the assertions. $`\square`$

Fix once and for all a valuation subring $`A_w`$ of $`\Omega`$ over $`w`$, which exists by [decomposition and inertia in the algebraic closure](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md). For each $`T`$, $`n_T\in\mathfrak p_w`$ by Claim 2. So Claim 6(i) with $`x=w`$ and $`A=A_w`$ lets us choose a representation $`r'_T`$ attached to $`P'_T`$.

**Descent.** For each $`T`$ apply [descent along a weak base change](grh_gap_exists_attached_descent.md) to $`\chi_T`$, $`f`$, $`f'_T`$, $`Z=\varnothing`$, $`P`$, $`P'_T`$ and $`r'_T`$. The hypotheses are Claim 5, the attachment of $`r'_T`$, and the eigenform properties of $`f'_T`$ and $`f`$. It gives:

- (D1) for every $`r_*`$ attached to $`P`$ and every valuation subring $`A`$: if $`r'_T`$ is of finite type at $`A`$, so is $`r_*`$; if $`r'_T`$ has the jumps $`J_{\kappa_T,a}`$ at $`A`$, then $`r_*`$ has the jumps $`J_{\kappa,a}`$ at $`A`$; and for every $`s\in N_T`$, every polynomial that annihilates $`r'_T`$ at $`(A,i_T(s))`$ annihilates $`r_*`$ at $`(A,s)`$;
- (D2) a homomorphism $`\rho_T\colon N_T\to\mathrm{GL}_n(k)`$, attached to $`P`$ via the inclusion $`N_T\subseteq\Gamma`$, with $`\rho_T(s)=r'_T(i_T(s))`$ for all $`s\in N_T`$.

### Step 4: the representations $`\rho_T`$ are conjugate where both are defined

**Claim 7.** Let $`\sigma\colon H\to\mathrm{GL}_n(k)`$ be a homomorphism from a group $`H`$.

- (a) If the [trace form is nondegenerate](../definitions/grh_is_trace_nondeg.md) on the span of $`\sigma(H)`$, then $`k^n`$ is a semisimple $`H`$-module.
- (b) (Clifford) If $`k^n`$ is a semisimple $`H`$-module and $`H_0\trianglelefteq H`$ is a normal subgroup, then $`k^n`$ is a semisimple $`H_0`$-module.

*Proof.* (a) Let $`\Sigma=\mathrm{span}_k\sigma(H)\subseteq k^{n\times n}`$. It contains $`1=\sigma(1)`$ and is closed under products, since $`\sigma(h)\sigma(h')=\sigma(hh')`$. So it is a finite-dimensional $`k`$-algebra, and the $`H`$-stable subspaces of $`k^n`$ are exactly its $`\Sigma`$-submodules. By part 2 of [the Jacobson radical of a finite-dimensional algebra](../library/lang_algebra/assets/lib_jacobson_radical_semisimple_modules.md), the radical $`J(\Sigma)`$ is a two-sided ideal with $`J(\Sigma)^m=0`$ for some $`m`$. Let $`y\in J(\Sigma)`$ and $`h\in H`$. Then $`y\sigma(h)\in J(\Sigma)`$, so $`(y\sigma(h))^m=0`$. A nilpotent matrix over the algebraically closed field $`k`$ has only the eigenvalue $`0`$, so its trace, the sum of its eigenvalues, is $`0`$. Thus $`\mathrm{tr}(y\sigma(h))=0`$ for all $`h`$, and nondegeneracy gives $`y=0`$. So $`J(\Sigma)=0`$, and part 3 of the same result shows that $`k^n`$ is a semisimple $`\Sigma`$-module, that is, a semisimple $`H`$-module.

(b) Write $`k^n=\bigoplus_iV_i`$ with simple $`H`$-submodules $`V_i`$. By part 1 of the same result, it suffices to show that each $`V=V_i`$ is a sum of simple $`H_0`$-submodules. Choose a nonzero $`H_0`$-submodule $`W\subseteq V`$ of minimal dimension; it is a simple $`H_0`$-module. For $`g\in H`$, $`gW`$ is $`H_0`$-stable, since $`h\,gW=g(g^{-1}hg)W=gW`$ for $`h\in H_0`$. It is also simple, since $`W'\mapsto gW'`$ is a bijection from the $`H_0`$-submodules of $`W`$ onto those of $`gW`$. The sum $`\sum_{g\in H}gW`$ is a nonzero $`H`$-submodule of the simple module $`V`$, hence equal to $`V`$. $`\square`$

**Claim 8.** For all $`T,T'\in\mathbb N`$ and every $`s\in N_T\cap N_{T'}`$, $`\mathrm{tr}\rho_T(s)=\mathrm{tr}\rho_{T'}(s)`$.

*Proof.* Consider the [filter](../definitions/grh_most_frobenii_at.md) $`\mathcal F_{E,s}`$ of [most Frobenius data](../definitions/grh_most_frobenii.md) tending to $`s`$, on the set of [Frobenius data](../definitions/grh_frobenius_datum.md) of $`E`$. It is nontrivial. Indeed, let $`X\in\mathcal F_E`$ and let $`V\ni s`$ be open. Take the predicate $`p(t)`$: "$`t`$ is the Frobenius element of some datum in $`X`$". Every nonempty open $`V'\subseteq\Gamma`$ contains a nonempty open $`O`$ and a finite set of places, outside which every datum $`(v,A,t)`$ with $`t\in O`$ lies in $`X`$. This is the definition of $`X\in\mathcal F_E`$, and it is exactly the hypothesis of [density along most Frobenii](grh_dense_of_most_frobenii.md) for $`p`$. Hence $`\{t:p(t)\}`$ is dense and meets $`V`$, so some datum of $`X`$ has Frobenius element in $`V`$. By [coefficientwise convergence along the Frobenius filter](grh_tendsto_charpoly_coeff.md), applied to $`\rho_T`$ (attached via the inclusion, at $`x=s`$) and to $`\rho_{T'}`$ (at $`x=s`$), the same function $`y\mapsto\iota_\ell([X^i]P_{w_y})`$ tends along $`\mathcal F_{E,s}`$ to $`[X^i]\det(XI-\rho_T(s))`$ and to $`[X^i]\det(XI-\rho_{T'}(s))`$, for every $`i`$. Limits along a nontrivial filter in the Hausdorff field $`k`$ are unique. So the characteristic polynomials agree, and so do the traces, which are the negatives of their coefficients of $`X^{a-1}`$. $`\square`$

Let $`m=m_0`$ be the bound of (S2) at $`T=0`$. For $`T\in\mathbb N`$ put $`H_T=N_0\cap N_{T+m}`$.

**Claim 9.** For every $`T`$ there is $`B_T\in\mathrm{GL}_n(k)`$ with $`\rho_0(g)=B_T\,\rho_{T+m}(g)\,B_T^{-1}`$ for all $`g\in H_T`$.

*Proof.* By (D2), $`\rho_0`$ and $`\rho_{T+m}`$ are attached, so their trace forms are nondegenerate. By Claim 7(a), $`k^n`$ is a semisimple $`N_0`$-module via $`\rho_0`$ and a semisimple $`N_{T+m}`$-module via $`\rho_{T+m}`$. The subgroup $`H_T`$ is normal in $`N_0`$ and in $`N_{T+m}`$, since both $`N`$'s are normal in $`\Gamma`$. By Claim 7(b), $`k^n`$ is a semisimple $`H_T`$-module via both restrictions. By Claim 8 their traces agree on $`H_T`$. Since $`k`$ has characteristic $`0`$, [Brauer–Nesbitt](../library/curtis_representation_theory/assets/lib_semisimple_modules_same_character.md), applied to the group $`H_T`$, gives an invertible $`B_T`$ with $`\rho_0(g)B_T=B_T\rho_{T+m}(g)`$ for all $`g\in H_T`$. $`\square`$

Now put

```math
M=\bigcap_{T\in\mathbb N}\ker\rho_{T+m}\ \subseteq\Gamma,\qquad K=\{h\in\Gamma: chc^{-1}\in M\text{ for all }c\in\Gamma\}.
```

Each kernel is a subgroup of $`N_{T+m}\subseteq\Gamma`$, so $`M`$ is a subgroup of $`\Gamma`$, and $`K`$ (the normal core of $`M`$) is a normal subgroup of $`\Gamma`$ contained in $`M`$.

**Claim 10.** Let $`T\in\mathbb N`$, $`g\in N_{T+m}`$ and $`h\in K`$ with $`gh\in N_0`$. Then

```math
\rho_0(gh)=B_T\,\rho_{T+m}(g)\,B_T^{-1}.
```

In particular (with $`T=0`$ and $`g=1`$) $`\rho_0(h)=1`$ for every $`h\in K\cap N_0`$.

*Proof.* Since $`h\in K\subseteq M\subseteq\ker\rho_{T+m}`$, we have $`h\in N_{T+m}`$ and $`\rho_{T+m}(h)=1`$. So $`gh\in N_{T+m}\cap N_0=H_T`$, and by Claim 9, $`\rho_0(gh)=B_T\rho_{T+m}(g)\rho_{T+m}(h)B_T^{-1}=B_T\rho_{T+m}(g)B_T^{-1}`$. $`\square`$

**Claim 11.** Let $`x`$ be a finite place of $`E`$ with $`n_0\notin\mathfrak p_x`$ and $`q_x\le m`$, let $`A`$ lie over $`x`$, and let $`s\in I_A`$. Then $`s\in K`$.

*Proof.* We first show that $`f`$ is spherical at $`x`$. Every $`v\in S`$ has $`n_0\in\mathfrak p_v`$ (Claim 2), so $`x\notin S`$. Complex conjugation maps $`\mathcal O_E`$ onto itself, fixes the integer $`n_0`$, and maps $`\mathfrak p_x`$ onto $`\mathfrak p_{\bar x}`$. So $`n_0\notin\mathfrak p_{\bar x}`$ and $`\bar x\notin S`$. Claim 1 now shows that $`f`$ is spherical at $`x`$. Also $`\ell\notin\mathfrak p_x`$, since otherwise its multiple $`n_0`$ would lie in $`\mathfrak p_x`$.

Let $`c\in\Gamma`$ and $`T\in\mathbb N`$. We must show $`csc^{-1}\in\ker\rho_{T+m}`$. The image $`cA`$ is a valuation subring of $`\Omega`$ with maximal ideal $`c(\mathfrak m_A)`$. It lies over $`x`$: for $`e\in\mathcal O_E`$ we have $`c^{-1}(e)=e`$, so $`e\in c(\mathfrak m_A)`$ exactly when $`e\in\mathfrak m_A`$, that is, exactly when $`e\in\mathfrak p_x`$. Also $`csc^{-1}`$ stabilizes $`cA`$ and acts trivially on its residue field, so $`csc^{-1}\in I_{cA}`$. Since $`q_x\le m\le T+m`$, Claim 2 gives $`n_{T+m}\in\mathfrak p_x`$, and (S4) gives $`csc^{-1}\in I_{cA}\le N_{T+m}`$. Let $`u`$ be the place of $`L_{T+m}`$ under $`cA`$ (Claim 4(a)). By Claim 6(ii), applied with $`T+m`$, $`x`$ and $`cA`$ to the attached representation $`r'_{T+m}`$, the representation $`r'_{T+m}`$ is good at $`cA`$. Since $`\ell\notin\mathfrak p_x`$, Claim 3 gives $`|\ell|_{cA}=1`$. So the first clause of goodness says that $`r'_{T+m}`$ is trivial on $`I_{cA}(U_{T+m})=I_{cA}\cap U_{T+m}`$. This group contains $`i_{T+m}(csc^{-1})`$. By (D2), $`\rho_{T+m}(csc^{-1})=r'_{T+m}(i_{T+m}(csc^{-1}))=1`$. As $`c`$ and $`T`$ were arbitrary, $`s\in K`$. $`\square`$

### Step 5: the representation $`r`$

By Claim 11, $`K`$ contains $`I_A`$ for every $`A`$ over every $`x`$ with $`n_0\notin\mathfrak p_x`$ and $`q_x\le m`$. So (S2) at $`T=0`$ gives, for every $`g\in\Gamma`$, an element $`h_g\in K`$ with $`gh_g\in N_0`$. Define

```math
r(g)=\rho_0(gh_g)\qquad(g\in\Gamma).
```

*Independence of the choice.* If $`h,h'\in K`$ both satisfy $`gh,gh'\in N_0`$, then $`h^{-1}h'=(gh)^{-1}(gh')\in K\cap N_0`$. By Claim 10, $`\rho_0(gh')=\rho_0(gh)\rho_0(h^{-1}h')=\rho_0(gh)`$.

*Homomorphism.* Let $`g_1,g_2\in\Gamma`$. Then $`(g_1h_{g_1})(g_2h_{g_2})=g_1g_2\cdot h`$ with $`h=(g_2^{-1}h_{g_1}g_2)h_{g_2}\in K`$, by normality of $`K`$. This product lies in $`N_0`$, so by independence of the choice, $`r(g_1g_2)=\rho_0(g_1h_{g_1}g_2h_{g_2})=r(g_1)r(g_2)`$.

*Restrictions.* For $`s\in N_0`$, the choice $`h=1`$ is allowed, so $`r(s)=\rho_0(s)`$. For $`T\in\mathbb N`$ and $`s\in N_{T+m}`$, Claim 10 with $`g=s`$ and $`h=h_s`$ gives

```math
r(s)=B_T\,\rho_{T+m}(s)\,B_T^{-1}\qquad(s\in N_{T+m}).
```

**$`r`$ is attached to $`P`$.** We check the four conditions of the [definition](../definitions/grh_attached.md), with the identity of $`\Gamma`$ as comparison map.

1. *Continuity.* On the open subgroup $`N_0`$, $`r=\rho_0`$, which is continuous. For $`g\in\Gamma`$ and $`s\in N_0`$, $`r(gs)=r(g)\rho_0(s)`$, and left multiplication by the fixed matrix $`r(g)`$ is continuous. So $`r`$ is continuous on each open coset $`gN_0`$, and these cover $`\Gamma`$.
2. *Trace nondegeneracy.* Every $`r(g)=\rho_0(gh_g)`$ lies in $`\rho_0(N_0)`$, so $`\mathrm{span}r(\Gamma)\subseteq\mathrm{span}\rho_0(N_0)`$. Let $`X\in\mathrm{span}r(\Gamma)`$ with $`\mathrm{tr}(Xr(g))=0`$ for all $`g\in\Gamma`$. For $`s\in N_0`$, $`\mathrm{tr}(X\rho_0(s))=\mathrm{tr}(Xr(s))=0`$. Nondegeneracy for $`\rho_0`$ gives $`X=0`$.
3. *Openness.* The identity map of $`\Gamma`$ is open.
4. *Approximation.* Let $`\eta>0`$ and let $`V\subseteq\Gamma`$ be nonempty and open. By [Chebotarev](grh_chebotarev.md), applied to $`V`$ and the empty set of places, there are a finite place $`v`$ with $`q_v`$ prime, a valuation subring $`A`$ over $`v`$, and $`\sigma\in V`$ that is an arithmetic $`q_v`$-Frobenius at $`A`$; in particular $`\sigma\in D_A`$. Since $`q_v`$ is prime and $`E`$ is CM with a primitive $`5040`$th root of unity, $`\bar v\ne v`$ by [the splitting of prime-norm places](grh_is_split_of_q_prime.md). Put $`T=q_v`$. Claim 2 gives $`n_{T+m}\in\mathfrak p_v`$, and (S4) gives $`D_A\le N_{T+m}`$, so $`\sigma\in V\cap N_{T+m}`$. Thus $`V\cap N_{T+m}`$ is a nonempty open subset of $`\Gamma`$. Condition 4 of the attachment of $`\rho_{T+m}`$, via the inclusion, applied to $`\eta`$ and $`V\cap N_{T+m}`$, gives a nonempty open $`O\subseteq V\cap N_{T+m}`$ and a finite set $`F`$ of places with the following property. For every Frobenius datum $`(v',A',s)`$ with $`v'\notin F`$ and $`s\in O`$, and for the element $`s\in N_{T+m}`$ mapping to $`s`$, every coefficient of $`\det(XI-\rho_{T+m}(s))-\iota_\ell(P_{v'})`$ has $`\ell`$-adic norm at most $`\eta`$. For $`r`$ take the same $`O\subseteq V`$ and $`F`$. For such a datum the only element mapping to $`s`$ under the identity is $`s`$ itself, and $`s\in N_{T+m}`$. By the displayed conjugacy, $`\det(XI-r(s))=\det\bigl(B_T(XI-\rho_{T+m}(s))B_T^{-1}\bigr)=\det(XI-\rho_{T+m}(s))`$. So the same bounds hold for $`r`$.

This proves the first clause of spherical compatibility.

### Step 6: the local clauses at $`w`$

Let $`r_*`$ be any representation attached to $`P`$, assume that $`f`$ is right $`K_w`$-invariant, that is, spherical at $`w`$, and let $`A`$ lie over $`w`$. We use the step $`T=0`$, for which $`n_0\in\mathfrak p_w`$ (Claim 2). Let $`u_0`$ be the place of $`L_0`$ under $`A`$ (Claim 4(a)). By Claim 6(ii) applied to $`r'_0`$, with $`x=w`$ and this $`A`$, $`r'_0`$ is good at $`A`$ and has the jumps $`J_{\kappa_0,a}`$ at $`A`$, together with the polynomial clause at $`u_0`$.

*Goodness.* By [the goodness criterion](grh_is_good_at_iff.md), applied over the number field $`L_0`$, $`r'_0`$ is [of finite type](../definitions/grh_is_finite_type_at.md) at $`A`$, and $`X-1`$ annihilates $`r'_0`$ at $`(A,t)`$ for every $`t\in I_A(U_0)`$. By (D1), $`r_*`$ is of finite type at $`A`$. Let $`s\in I_A`$. By (S4), $`s\in N_0`$, and $`i_0(s)\in I_A\cap U_0=I_A(U_0)`$, because it acts on $`\Omega`$ as $`s`$. So $`X-1`$ annihilates $`r'_0`$ at $`(A,i_0(s))`$, and by (D1) it annihilates $`r_*`$ at $`(A,s)`$. The goodness criterion, in the other direction, shows that $`r_*`$ is good at $`A`$.

*Jumps.* By (D1), since $`r'_0`$ has the jumps $`J_{\kappa_0,a}`$ at $`A`$, with $`\kappa_0`$ the base change of $`\kappa`$, $`r_*`$ has the jumps $`J_{\kappa,a}`$ at $`A`$.

*Polynomials.* Assume $`\bar w\ne w`$, let $`f`$ have Hecke polynomial $`Q`$ at $`w`$, and let $`s\in\Gamma`$ be such that $`s^{-1}`$ stabilizes $`A`$ and acts on its residue field by $`c\mapsto c^{q_w}`$. By Claim 4(d), $`w`$ is matched for $`(L_0,\mu_0)`$. Clause 2 of the weak base change in Claim 5 (with $`w\notin\varnothing`$ and $`u_0`$ over $`w`$) gives $`\bar u_0\ne u_0`$, and shows that $`f'_0`$ has Hecke polynomial $`Q`$ at $`u_0`$. Since $`s^{-1}\in D_A`$ and $`D_A\le N_0`$ by (S4), we get $`s\in N_0`$. The element $`i_0(s)`$ acts on $`\Omega`$ as $`s`$, and $`q_{u_0}=q_w`$ by Claim 4(b). So $`i_0(s)^{-1}`$ stabilizes $`A`$ and acts on its residue field by $`c\mapsto c^{q_{u_0}}`$. The polynomial clause of Claim 6(ii) shows that $`\iota_\ell(Q)`$ annihilates $`r'_0`$ at $`(A,i_0(s))`$. By (D1), it annihilates $`r_*`$ at $`(A,s)`$.

This proves the second clause, and the proof is complete. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AvatarCompatibility.lean#L109-L155)

```lean
lemma sphericalCompat_of_odd {ℓ} [ThePrime ℓ] [PadicIso ℓ] {E} [Field E] [EmbeddedNumberField E]
  [CMType E]
  [StablyUnram E] {a} (ha : Odd a) w : SphericalCompat E (Fin a) a w := fun P κ f hf he ↦ by
```
