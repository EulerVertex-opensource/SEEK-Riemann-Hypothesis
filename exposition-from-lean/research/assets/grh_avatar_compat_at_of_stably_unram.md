---
type: lemma
title: "Local compatibility of ℓ-adic avatars over stably unramified CM fields"
status: draft
source:
  kind: note
depends_on: [grh_exists_quadratic_step, grh_spherical_compat_of_odd, grh_is_finite_type_at_char, grh_local_clauses_of_retract, grh_local_clauses_twist, grh_exists_det_eq_avatar, grh_v_local_norm, grh_local_artin_adele_norm, grh_avatar_local_artin, grh_exists_local_artin_eq, grh_dense_of_most_frobenii, grh_class_aut_eq_bot, grh_inf_trivial_on_le_level_of, grh_le_span_is_spherical_off, grh_level_of_le_kf, grh_is_split_of_q_prime, grh_is_good_at_iff, grh_linear_frob_apply, lib_decomposition_inertia_algebraic_closure, lib_finite_class_number_definite_groups, grh_eventually_not_mem_star_not_mem, grh_eventually_most_frobenii]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_embedded_number_field, grh_stably_unram, grh_avatar_compat_at, grh_step_field, grh_cm_type_2, grh_induced_prime, grh_std_space_2, grh_free_level_equiv, grh_is_spherical_off, grh_jumps, grh_jump, grh_poly_kills_at, grh_linear_frob, lib_algebraic_hecke_character, grh_avatar, grh_local_artin, grh_is_finite_type_at, grh_has_jumps_at, grh_jumps_rel_at, grh_is_good_at, grh_is_pot_crys, grh_is_killed_by, grh_is_step, grh_symmetrise, grh_idele_char, grh_level_of_2, grh_space_forms, grh_has_finite_type, grh_hecke_split, grh_has_hecke_poly_at, grh_spherical_compat, grh_attached, grh_weight_2, grh_weyl_index, grh_std_tableau, grh_is_std_tableau_set, grh_dpcris, lib_unitary_group_hermitian_adelic, grh_fin_place, grh_level_space]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "avatarCompatAt_of_stablyUnram"
  module: "Lib.GaloisRep.Main.AvatarCompatibility"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AvatarCompatibility.lean"
  lines: "162-211"
  statement_hash: "982bf5333444"
  proof_hash: "c1fe940a6a90"
---

## Statement

Let $`\ell`$ be a prime and fix a field isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity, so that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Let $`w`$ be any finite place of $`E`$, with residue-field cardinality $`q_w`$, and let $`\theta=(\chi,n)`$ be any algebraic Hecke character of $`E`$. Here $`\chi\colon(\mathbb A_{E,f})^\times\to\mathbb C^\times`$ is a homomorphism with open kernel and $`n=(n_\sigma)_{\sigma:E\hookrightarrow\mathbb C}`$ is an integer-valued infinity type satisfying $`\chi(a)=\prod_\sigma\sigma(a)^{-n_\sigma}`$ on principal ideles $`a\in E^\times`$. Write $`r_\theta`$ for the rank-one representation of $`G_E=\mathrm{Gal}(\Omega/E)`$ given by the $`\ell`$-adic avatar of $`\theta`$. Write $`\chi_w(x)=\chi([x]_w)`$, where the finite idele $`[x]_w`$ has component $`x`$ at $`w`$ and $`1`$ elsewhere.

For every valuation subring $`A`$ of $`\Omega`$ whose maximal ideal contracts to $`w`$ in $`\mathcal O_E`$, let $`D_A`$ and $`I_A`$ be its decomposition and inertia groups in $`G_E`$. The following three assertions hold; together they say that the $`\ell`$-adic [avatar](../definitions/grh_avatar_compat_at.md) of $`\theta`$ is compatible at $`w`$.

1. If $`v_A(\ell)=1`$ for the multiplicatively written valuation of $`A`$, then $`r_\theta(s)=1`$ for all $`s\in I_A`$ sufficiently near $`1`$ in $`G_E`$. For every $`\ell`$-adic embedding inducing $`A`$, $`L\in\mathrm{Emb}_\ell(A)`$, the restriction of $`r_\theta`$ to $`D_A`$ is potentially crystalline with respect to that choice.
2. For every such $`L`$, with underlying field embedding $`e_L\colon\Omega\hookrightarrow\overline{\mathbb Q}_\ell`$, every $`g\in\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$, and every $`\mathbb Z_\ell`$-algebra map $`\gamma\colon\overline{\mathbb Q}_\ell\to\mathbb C_\ell`$ agreeing pointwise with $`g`$ followed by the inclusion into $`\mathbb C_\ell`$, the multiplicity of each integer $`j`$ as a Hodge–Tate jump at $`\gamma`$ is its multiplicity in the singleton multiset $`\{-n_\sigma\}`$, where $`\sigma=\iota_\ell^{-1}\circ g^{-1}\circ e_L|_E`$. The multiplicity is the [jump multiplicity](../definitions/grh_jump.md) of the restricted representation, computed by the dimension of the space of Hodge–Tate maps, with the convention that this dimension is zero when the space is infinite-dimensional.
3. For every $`s\in G_E`$ and every $`m\in\mathbb N`$ with $`m\le 1`$, if $`s^{-1}`$ stabilizes $`A`$ and acts on its residue field by $`z\mapsto z^{q_w^m}`$, there is an $`x\in E_w^\times`$ with normalized additive valuation $`\mathrm{ord}_w(x)=m`$ and $`\mathrm{Art}_{A,w}(x)=[s]`$ in the topological abelianization of $`D_A`$ (with $`\mathrm{Art}_{A,w}=\mathrm{Art}_{E_w,A}`$ the chosen [local Artin map](../definitions/grh_local_artin.md)) such that $`P=X-\iota_\ell(\chi_w(x))`$ [annihilates](../definitions/grh_poly_kills_at.md) $`r_\theta`$ at $`(A,s)`$. Explicitly, if $`v_A(\ell)=1`$ then $`P(r_\theta(s))=0`$. For every choice $`L`$ as above and every $`k\in\mathbb N`$ for which the image $`j_L(s)`$ of $`s`$ under the structure map of $`L`$ is a Weil element of degree $`k`$, the restricted representation is potentially crystalline and $`P`$ annihilates the corresponding [linear Frobenius](../definitions/grh_linear_frob.md) $`\beta_{s,k}`$ on its crystalline period module, with coefficients acting through the representation factor. The Weil condition means that the inverse of that image acts on the residue field of $`\overline{\mathbb Q}_\ell`$ by $`z\mapsto z^{\ell^k}`$.

## Proof

A place $`w`$ is *split* if $`\bar w\ne w`$. For split $`w`$, $`\theta`$ is compared with the determinant of the rank-one Galois representation attached to a weight-$`\kappa`$ eigenform on the definite unitary group $`U(1)`$. The quotient character then has infinity type zero at $`w`$, and characters of that kind are handled directly (Part I). A non-split $`w`$ is reduced to the split case by passing to a quadratic step field $`E'`$ in which $`w`$ splits completely and becomes split (Part II).

**Conventions.** Put $`K=\overline{\mathbb Q}_\ell`$. For an [algebraic Hecke character](../library/schappacher_periods_hecke_characters/definitions/lib_algebraic_hecke_character.md) $`\vartheta=(\chi_\vartheta,n_\vartheta)`$ of a totally complex number field $`F\subset\Omega`$, write $`\mathrm{av}(\vartheta)\colon G_F\to K^\times`$ for its $`\ell`$-adic [avatar](../definitions/grh_avatar.md). This is continuous, and $`\vartheta\mapsto\mathrm{av}(\vartheta)`$ is a group homomorphism into the pointwise product of characters. Write $`r_\vartheta`$ for the $`1\times1`$ representation $`g\mapsto(\mathrm{av}(\vartheta)(g))`$. For a finite place $`x`$ of $`F`$ and $`y\in F_x^\times`$, $`[y]_x`$ is the finite idele with component $`y`$ at $`x`$ and $`1`$ elsewhere, and $`v_x`$ is the normalized multiplicative valuation, so $`v_x(y)=\exp(-\mathrm{ord}_x y)`$. The finite place [induced](../definitions/grh_induced_prime.md) by an embedding $`\sigma\colon F\to\mathbb C`$ is $`w_\sigma=\{a\in\mathcal O_F:|\iota_\ell(\sigma(a))|<1\}`$. For a finite place $`x`$ of $`F`$ and an algebraic Hecke character $`\vartheta`$, we write $`\mathrm{AC}(F,x,\vartheta)`$ for the conjunction, at every valuation subring $`A`$ of $`\Omega`$ over $`x`$, of the three assertions of the statement. This is the [compatibility](../definitions/grh_avatar_compat_at.md) at $`x`$. The target is $`\mathrm{AC}(E,w,\theta)`$.

**Claim 1 (annihilation passes to multiples).** Let $`F\subset\Omega`$ be a number field, $`r\colon G_F\to\mathrm{GL}_m(K)`$ a homomorphism, $`B`$ a valuation subring of $`\Omega`$, $`s\in G_F`$, and $`P,Q\in K[X]`$ with $`P\mid Q`$. If $`P`$ [annihilates](../definitions/grh_poly_kills_at.md) $`r`$ at $`(B,s)`$, so does $`Q`$.

*Proof.* Write $`Q=RP`$. If $`v_B(\ell)=1`$ then $`Q(r(s))=R(r(s))P(r(s))=0`$, because evaluation at a matrix is a ring homomorphism $`K[X]\to\mathrm{Mat}_m(K)`$.

Now take an $`\ell`$-adic embedding $`L=(e_L,j_L)\in\mathrm{Emb}_\ell(B)`$ and $`k\in\mathbb N`$ with $`s\in D_B`$, and write $`t`$ for $`s`$ viewed in $`D_B`$. Assume that $`(j_L(t),k)`$ is a Weil pair; this is exactly the situation of clause 2 of the [annihilation definition](../definitions/grh_poly_kills_at.md). By that clause for $`P`$, the representation $`\rho=r|_{D_B}`$ on $`T=K^m`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md) relative to $`j_L`$, so the set $`D_{\mathrm{pcris}}(\rho)`$ of [potentially crystalline periods](../definitions/grh_dpcris.md) spans $`V=B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}T`$ over $`B_{\mathrm{cris}}`$, and $`P(\beta)=0`$ for $`\beta=\beta_{t,k}`$, the [linear Frobenius](../definitions/grh_linear_frob.md). We must show $`Q(\beta)=0`$ (potential crystallinity of $`\rho`$ is already known).

The definition of $`\beta_{t,k}`$ fixes its values on $`D_{\mathrm{pcris}}(\rho)`$ only when some $`B_{\mathrm{cris}}`$-linear endomorphism agreeing there with $`A_{t,k}=(\varphi^k\circ j_L(t))\otimes\rho(t)`$ exists. Here that is guaranteed. The map $`j_L\colon D_B\to\mathrm{Gal}(K/\mathbb Q_\ell)`$ has open image (part of the data of $`L`$), $`K`$ is a commutative $`\mathbb Z_\ell`$-algebra and $`T=K^m`$ a $`K`$-module, $`\rho`$ is potentially crystalline, and $`(j_L(t),k)`$ is a Weil pair. So [the linear Frobenius on periods](grh_linear_frob_apply.md), with $`\Gamma=D_B`$, $`j=j_L`$, $`R=K`$ and $`m=k`$, gives

```math
\beta(d)=A_{t,k}(d)\qquad\text{for every }d\in D_{\mathrm{pcris}}(\rho).
```

For $`a\in K`$ let $`L_a`$ be the $`B_{\mathrm{cris}}`$-linear operator $`b\otimes x\mapsto b\otimes ax`$ of $`V`$; it is well defined because multiplication by $`a`$ on $`T`$ is $`\mathbb Z_\ell`$-linear. For every $`g\in D_B`$, the matrix $`\rho(g)=r(g)`$ is $`K`$-linear, so $`(j_L(g)\otimes\rho(g))L_a=L_a(j_L(g)\otimes\rho(g))`$ on pure tensors, hence on $`V`$. Consequently, if $`d`$ is fixed by all $`j_L(g)\otimes\rho(g)`$ with $`j_L(g)`$ near $`1`$, so is $`L_ad`$: thus $`L_a`$ maps $`D_{\mathrm{pcris}}(\rho)`$ into itself. In the same way $`A_{t,k}L_a=L_aA_{t,k}`$, checked on pure tensors: both send $`b\otimes x`$ to $`\varphi^k(j_L(t)b)\otimes a\,\rho(t)x`$. Hence for $`d\in D_{\mathrm{pcris}}(\rho)`$, using the displayed identity twice (for $`L_ad`$ and for $`d`$),

```math
\beta L_a d=A_{t,k}L_ad=L_aA_{t,k}d=L_a\beta d .
```

Both $`\beta L_a`$ and $`L_a\beta`$ are $`B_{\mathrm{cris}}`$-linear and agree on the spanning set $`D_{\mathrm{pcris}}(\rho)`$, so $`\beta L_a=L_a\beta`$. Since also $`L_{a+a'}=L_a+L_{a'}`$ and $`L_{aa'}=L_aL_{a'}`$, the map $`\sum_ia_iX^i\mapsto\sum_iL_{a_i}\beta^i`$ is a ring homomorphism $`K[X]\to\mathrm{End}_{B_{\mathrm{cris}}}(V)`$; it is the evaluation used in the definition (with $`L_{a}=1\otimes a`$). Therefore $`Q(\beta)=R(\beta)P(\beta)=0`$. $`\square`$

**Claim 2 (characters of infinity type zero at $`w`$).** Let $`F\subset\Omega`$ be a totally complex number field, $`x`$ a finite place of $`F`$, and $`\vartheta=(\chi_\vartheta,n_\vartheta)`$ an algebraic Hecke character of $`F`$ with $`n_\vartheta(\sigma)=0`$ for every $`\sigma`$ with $`w_\sigma=x`$. Let $`A`$ lie over $`x`$. Then:

- (a) $`r_\vartheta`$ is [of finite type](../definitions/grh_is_finite_type_at.md) at $`A`$;
- (b) $`r_\vartheta`$ [has jumps](../definitions/grh_has_jumps_at.md) $`\tau\mapsto\{-n_\vartheta(\tau)\}`$ at $`A`$;
- (c) for every $`s\in G_F`$ and $`m\in\mathbb N`$ such that $`s^{-1}`$ stabilizes $`A`$ and acts on its residue field by $`z\mapsto z^{q_x^m}`$, there is $`y\in F_x^\times`$ with $`v_x(y)=\exp(-m)`$ and $`\mathrm{Art}_{A,x}(y)=[s]`$ such that $`X-\iota_\ell(\chi_\vartheta([y]_x))`$ annihilates $`r_\vartheta`$ at $`(A,s)`$.

*Proof.* Put $`\mu=\mathrm{av}(\vartheta)`$, which is continuous. First, $`\mu(I_A)`$ is finite. Let $`g\in I_A`$. Then $`g^{-1}\in I_A`$ stabilizes $`A`$ and acts on the residue field by $`z\mapsto z^{q_x^0}`$. By [the existence of local Artin preimages](grh_exists_local_artin_eq.md) with $`q=1`$ and $`n=0`$, there is $`y\in F_x^\times`$ with $`v_x(y)=1`$ and $`\mathrm{Art}_{A,x}(y)=[g]`$. By [the avatar on local Artin images](grh_avatar_local_artin.md), using its second alternative (the hypothesis on $`n_\vartheta`$), $`\mu(g)=\iota_\ell(\chi_\vartheta([y]_x))`$. Here $`[y]_x`$ lies in the unit ideles $`\widehat{\mathcal O}_F^\times`$, which form a compact group. Since $`\ker\chi_\vartheta`$ is open, $`\ker\chi_\vartheta\cap\widehat{\mathcal O}_F^\times`$ has finite index in $`\widehat{\mathcal O}_F^\times`$. So $`\chi_\vartheta(\widehat{\mathcal O}_F^\times)`$ is finite, and hence so is $`\mu(I_A)`$. Now [the finite-type criterion for characters](grh_is_finite_type_at_char.md) gives (a), jumps $`\tau\mapsto\{0\}`$ at $`A`$, and annihilation of $`r_\vartheta`$ at $`(A,s)`$ by $`X-\mu(s)`$ for every $`s`$.

For (b), the jump condition at $`A`$ only involves $`\tau=\iota_\ell^{-1}\circ g^{-1}\circ e_L|_F`$ for data $`L=(e_L,j_L)`$ inducing $`A`$ and $`g\in\mathrm{Gal}(K/\mathbb Q_\ell)`$. For such $`\tau`$ and $`a\in\mathcal O_F`$, we have $`|\iota_\ell\tau(a)|=|g^{-1}e_L(a)|=|e_L(a)|`$, since Galois automorphisms preserve the unique extension of $`|\cdot|_\ell`$. Also $`|e_L(a)|<1`$ iff $`a\in\mathfrak m_A`$, since $`e_L^{-1}(\mathcal O_K)=A`$. So $`w_\tau=x`$ and $`n_\vartheta(\tau)=0`$, and the jumps $`\{0\}`$ are the jumps $`\{-n_\vartheta(\tau)\}`$.

For (c), [the existence of local Artin preimages](grh_exists_local_artin_eq.md) with $`q=q_x^m`$ gives $`y`$ with $`v_x(y)=\exp(-m)`$ and $`\mathrm{Art}_{A,x}(y)=[s]`$. Then [the avatar on local Artin images](grh_avatar_local_artin.md) gives $`\mu(s)=\iota_\ell(\chi_\vartheta([y]_x))`$, and $`X-\mu(s)`$ annihilates $`r_\vartheta`$ at $`(A,s)`$. $`\square`$

### Part I: the split case

Assume $`\bar w\ne w`$. Fix $`A`$ over $`w`$.

**Step I.1 (auxiliary choices).** Fix any CM type $`\Phi`$ on $`E`$, a choice of complex embedding $`\Phi_\tau`$ inducing each infinite place $`\tau`$. The statement does not involve $`\Phi`$. A number field has only finitely many prime ideals of norm at most $`2^{[E:\mathbb Q]}`$ (each lies over a rational prime $`p\le2^{[E:\mathbb Q]}`$, and each $`p`$ has finitely many primes above it). So we may choose a finite place $`v`$ with $`q_v>2^{[E:\mathbb Q]}`$, $`v\ne w`$ and $`v\ne\bar w`$. For an embedding $`\sigma\colon E\to\mathbb C`$ write $`\bar\sigma=c\circ\sigma`$, where $`c`$ is complex conjugation. Since $`E`$ is CM, $`\bar\sigma=\sigma\circ c_E`$ with $`c_E`$ the CM involution. Define

```math
k(\sigma)=\begin{cases}n_\sigma,& w_\sigma=w,\\ -n_{\bar\sigma},& w_\sigma\ne w,\end{cases}
```

and the weight $`\kappa=(\kappa_1,\kappa_2)`$ with $`\kappa_1(\tau)=0`$ and $`\kappa_2(\tau)=k(\Phi_\tau)`$ for every infinite place $`\tau`$.

**Step I.2 (a nonzero finite-dimensional space of forms).** Let $`G_f=\{g\in\mathbb A_{E,f}^\times:g\bar g=1\}`$ be the finite adelic unitary group of the [standard rank-one space](../definitions/grh_std_space_2.md), $`\Gamma_f`$ the diagonal image of $`\{\gamma\in E^\times:\gamma\bar\gamma=1\}`$, and $`K_0`$ the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Let $`\mathcal K=K(\,(v),\{1\})\le K_0`$ be the [congruence level](../definitions/grh_level_of_2.md) of elements reducing to $`1`$ at $`v`$, and let $`\mathcal L`$ be the space of [forms of weight](../definitions/grh_space_forms.md) $`\kappa`$ on the rank-one standard space that are right $`\mathcal K`$-invariant. These take values in $`W_\kappa=\mathbb C^{I_{1,0}}`$.

- The level $`\mathcal K`$ is open and compact in $`G_f`$. It is the kernel of reduction at $`v`$ on the compact open group $`K_0`$, and its target is finite. The group $`U(1)`$ is defined over the maximal totally real subfield of $`E`$, and its real points are compact. So by [finiteness of class numbers for definite groups](../library/borel_finiteness_properties/assets/lib_finite_class_number_definite_groups.md), the double coset set $`\mathcal D=\Gamma_f\backslash G_f/\mathcal K`$ is finite and all stabilizers $`\Gamma_f\cap g\mathcal Kg^{-1}`$ are finite. Thus $`(\Gamma_f,\mathcal K)`$ is [of finite type](../definitions/grh_has_finite_type.md).
- $`E`$ contains a primitive $`5040`$th root of unity, so $`[E:\mathbb Q]\ge\varphi(5040)>2`$ and $`E`$ has at least two infinite places. Also $`(2\cdot1)^{[E:\mathbb Q]}< q_v`$. So [the triviality of class stabilizers](grh_class_aut_eq_bot.md), applied with the injective family $`(v)`$, gives $`\Gamma_f\cap g\mathcal Kg^{-1}=\{1\}`$ for every $`g\in G_f`$.

The [evaluation isomorphism](../definitions/grh_free_level_equiv.md), for the injective diagonal embedding, the weight representation and the trivial character of $`\mathcal K`$, therefore gives a linear isomorphism $`\mathcal L\cong W_\kappa^{\mathcal D}`$. Here $`\mathcal D`$ is finite and nonempty. The index set $`I_{1,0}`$ is nonempty. By [its definition](../definitions/grh_weyl_index.md), it is the product over the infinite places $`\tau`$ of the sets of [chosen standard tableaux](../definitions/grh_std_tableau.md) for row set $`\{0\}`$, height $`1`$ and column data $`\kappa_1(\tau)=0`$. With all column multiplicities zero, a filling has empty domain, so there is exactly one filling $`T_\varnothing`$, with empty minor product $`1`$ and empty monomial $`1`$. The set $`\{T_\varnothing\}`$ is a [standard tableau set](../definitions/grh_is_std_tableau_set.md): the family $`(1)`$ is linearly independent over every commutative ring and contains the minor product of the only filling, and condition 2 reads $`1\cdot\mathrm{Alt}_M(x\circ e,\mathbf 0)=\mathrm{Alt}_M(x\circ e,\mathbf 0)`$, since the tableau shift $`\ell_{\mathrm{tab}}`$ is identically $`0`$. The empty set is not one, because over $`\mathbb Z`$ the polynomial $`1`$ is not in the zero span. So the chosen set is $`\{T_\varnothing\}`$ at every $`\tau`$, and $`I_{1,0}`$ is a singleton. So $`\mathcal L`$ is finite-dimensional and nonzero.

**Step I.3 (an eigenform).** Let $`S=\{v\}`$ and $`K(S)=K_0\cap G_f^{S}`$, the elements of $`K_0`$ with component $`1`$ at $`v`$. These reduce to $`1`$ at $`v`$, so $`K(S)\subseteq\mathcal K`$ by [the inclusion](grh_inf_trivial_on_le_level_of.md) of trivial-at-$`S`$ points in the level. Hence $`\mathcal L`$ is fixed pointwise by $`K(S)`$. Next we show that $`\mathcal L`$ is stable under the [split Hecke operators](../definitions/grh_hecke_split.md) $`T_{w',j}`$ for split $`w'`$ with $`w',\bar w'\notin S`$.

Let $`F\in\mathcal L`$ and write $`R`$ for right translation on forms. The group $`K_{w'}`$ of elements of $`K_0`$ with components $`1`$ outside $`\{w',\bar w'\}`$ has component $`1`$ at $`v`$, so $`K_{w'}\subseteq K(S)`$ and $`F`$ is spherical at $`w'`$. Let $`\kappa_0\in\mathcal K`$. By [the level inclusion](grh_level_of_le_kf.md), $`\mathcal K\le K_0`$, so the $`w'`$-component $`\kappa_{w'}`$ of $`\kappa_0`$ lies in $`U_{w'}=\mathrm{GL}_1(\mathcal O_{w'})`$. Write $`\kappa_0=\iota_{w'}(\kappa_{w'})\kappa''`$, where $`\kappa''`$ has components $`1`$ at $`w',\bar w'`$. Then $`\kappa''`$ commutes with $`\iota_{w'}(\mathrm{GL}_1(E_{w'}))`$, so $`\kappa_0\iota_{w'}(h)\kappa_0^{-1}=\iota_{w'}(\kappa_{w'}h\kappa_{w'}^{-1})`$. Hence

```math
R(\kappa_0)T_{w',j}F=\sum_hf_{w',j}(h)R(\iota_{w'}(\kappa_{w'}h\kappa_{w'}^{-1}))R(\kappa_0)F=\sum_hf_{w',j}(h)R(\iota_{w'}(\kappa_{w'}h))F=T_{w',j}F .
```

Here the sum runs over coset representatives $`h`$ of $`hU_{w'}`$. The second equality uses $`R(\kappa_0)F=F`$ and the sphericity of $`F`$. The last uses that left multiplication by $`\kappa_{w'}\in U_{w'}`$ permutes the cosets $`hU_{w'}`$ and preserves the bi-$`U_{w'}`$-invariant indicator $`f_{w',j}`$. So $`T_{w',j}F\in\mathcal L`$.

Now [the spanning by eigenforms](grh_le_span_is_spherical_off.md) applies to $`M=\mathcal L`$, with $`S=\{v\}`$. Since $`\mathcal L\ne0`$, the spanning set is nonempty. So there are $`f\in\mathcal L`$ and $`P\colon\Sigma_f\to\mathbb C[X]`$ such that: $`f\ne0`$; $`f`$ is fixed by $`K(S)`$; and for every split $`w'`$ with $`w',\bar w'\notin\{v\}`$, $`f`$ is fixed by $`K_{w'}`$ and $`f`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`P(w')`$ at $`w'`$.

**Step I.4 (eigenform property and the polynomial at $`w`$).** Outside the finite set $`\{v,\bar v\}`$, every finite place $`w'`$ with $`q_{w'}`$ prime is split by [the splitting of prime-norm places](grh_is_split_of_q_prime.md), and $`w',\bar w'\ne v`$. So $`f`$ has Hecke polynomial $`P(w')`$ there, and $`f`$ is an eigenform for $`P`$ in the sense of the [spherical compatibility definition](../definitions/grh_spherical_compat.md). At $`w`$ (split, with $`w,\bar w\ne v`$), $`f`$ is fixed by $`K_w`$, and $`P(w)=t_0X-t_1`$ with $`T_{w,0}f=t_0f`$ and $`T_{w,1}f=t_1f`$. The indicator $`f_{w,0}`$ is supported on $`U_w`$, a single coset, so $`T_{w,0}f=f`$. Since $`f\ne0`$, $`t_0=1`$ and $`P(w)=X-t_1`$.

**Step I.5 (the attached representation and its behaviour at $`A`$).** By [spherical compatibility in odd rank](grh_spherical_compat_of_odd.md) with $`a=1`$ (this uses $`E`$ CM with CM type $`\Phi`$ and stably unramified), clause 1 of the [definition](../definitions/grh_spherical_compat.md) gives $`r\colon G_E\to\mathrm{GL}_1(K)`$ [attached](../definitions/grh_attached.md) to $`P`$. Clause 2 applies because $`f`$ is right $`K_w`$-invariant and $`A`$ lies over $`w`$. It gives: $`r`$ is [good](../definitions/grh_is_good_at.md) at $`A`$; $`r`$ has jumps $`J_{\kappa,1}`$ at $`A`$, the [jump multisets](../definitions/grh_jumps.md); and, by Step I.4, for every $`s`$ such that $`s^{-1}`$ stabilizes $`A`$ and acts on the residue field by $`z\mapsto z^{q_w}`$, the polynomial $`X-\iota_\ell(t_1)`$ annihilates $`r`$ at $`(A,s)`$. By [the goodness criterion](grh_is_good_at_iff.md), $`r`$ is of finite type at $`A`$, and $`X-1`$ annihilates $`r`$ at $`(A,s)`$ for every $`s\in I_A`$.

For $`N=1`$ and $`\kappa_1=0`$, the only index is $`j=0`$ and $`u_0=\kappa_2(\tau_\sigma)=k(\Phi_{\tau_\sigma})`$. So $`J_{\kappa,1}(\sigma)=\{-\kappa_2(\tau_\sigma)\}`$ if $`\sigma=\Phi_{\tau_\sigma}`$ and $`\{\kappa_2(\tau_\sigma)\}`$ otherwise.

**Step I.6 (the determinant character).** By [the determinant of an attached representation](grh_exists_det_eq_avatar.md) (with $`N=1`$, $`\kappa_1=0`$), there is an algebraic Hecke character $`\theta_1=(\chi_1,m)`$ with

```math
m(\sigma)=\begin{cases}\kappa_2(\tau_\sigma),&\sigma=\Phi_{\tau_\sigma},\\-\kappa_2(\tau_\sigma),&\sigma\ne\Phi_{\tau_\sigma},\end{cases}
```

so that $`J_{\kappa,1}(\sigma)=\{-m(\sigma)\}`$ for every $`\sigma`$. It also satisfies $`\det r=\mathrm{av}(\theta_1)`$, that is, $`r=r_{\theta_1}`$. Finally, for $`x\in E_w^\times`$: if $`v_w(x)=1`$ and $`R(\iota_w(x))f=cf`$, then $`\chi_1([x]_w)=c`$; if $`v_w(x)=\exp(-1)`$ and $`f`$ has Hecke polynomial $`Q`$ at $`w`$, then $`\chi_1([x]_w)=-Q(0)`$.

**Step I.7 (the quotient has type zero at $`w`$).** Put $`\theta_2=\theta/\theta_1=(\chi/\chi_1,n-m)`$. Let $`\sigma`$ satisfy $`w_\sigma=w`$, and let $`\tau`$ be its infinite place. The two embeddings inducing $`\tau`$ are $`\Phi_\tau`$ and $`\bar\Phi_\tau`$.

- If $`\sigma=\Phi_\tau`$, then $`m(\sigma)=k(\sigma)=n_\sigma`$.
- Otherwise $`\Phi_\tau=\bar\sigma`$. For $`a\in\mathcal O_E`$ we have $`|\iota_\ell\bar\sigma(a)|=|\iota_\ell\sigma(c_Ea)|`$, so $`w_{\bar\sigma}=c_E(w_\sigma)=\bar w\ne w`$. Hence $`k(\bar\sigma)=-n_{\sigma}`$, because conjugating $`\bar\sigma`$ gives back $`\sigma`$. So $`m(\sigma)=-k(\bar\sigma)=n_\sigma`$.

Thus $`n_{\theta_2}(\sigma)=0`$ whenever $`w_\sigma=w`$, and Claim 2 applies to $`\theta_2`$ at $`w`$.

**Step I.8 (twisting).** Since $`\mathrm{av}`$ is a homomorphism, $`\mathrm{av}(\theta)(g)=\mathrm{av}(\theta_2)(g)\,\mathrm{av}(\theta_1)(g)`$. So $`r_\theta(g)=\mu(g)r(g)`$ with $`\mu=\mathrm{av}(\theta_2)`$, and the one-dimensional representation of $`\mu`$ is $`\nu=r_{\theta_2}`$. Apply [the twisting of local clauses](grh_local_clauses_twist.md) at $`A`$.

- *Assertion 1.* $`r`$ is of finite type at $`A`$ (Step I.5), and so is $`\nu`$ (Claim 2(a)). Hence $`r_\theta`$ is of finite type at $`A`$.
- *Assertion 2.* $`r`$ has jumps $`\tau\mapsto\{-m(\tau)\}`$ at $`A`$ (Steps I.5 and I.6), and $`\nu`$ has jumps $`\tau\mapsto\{-n(\tau)+m(\tau)\}`$ (Claim 2(b)). By clause 3 of the twisting lemma with $`R`$ equality, $`r_\theta`$ has jumps $`\tau\mapsto\{-m(\tau)+(-n(\tau)+m(\tau))\}=\{-n_\tau\}`$ at $`A`$. Unwinding the [jump condition](../definitions/grh_has_jumps_at.md) gives assertion 2.
- *Assertion 3.* Let $`s\in G_E`$ and $`m_0\le1`$, with $`s^{-1}`$ stabilizing $`A`$ and acting by $`z\mapsto z^{q_w^{m_0}}`$. Claim 2(c) gives $`x\in E_w^\times`$ with $`\mathrm{ord}_w(x)=m_0`$ and $`\mathrm{Art}_{A,w}(x)=[s]`$ such that $`X-c`$ annihilates $`\nu`$ at $`(A,s)`$, where $`c=\iota_\ell(\chi_2([x]_w))`$. Put $`Q=X-\iota_\ell(\chi([x]_w))`$. Since $`\chi=\chi_2\chi_1`$, $`Q(cX)=c\bigl(X-\iota_\ell(\chi_1([x]_w))\bigr)`$. By Claim 1 and clause 4 of the twisting lemma, it suffices to show that $`X-\iota_\ell(\chi_1([x]_w))`$ annihilates $`r`$ at $`(A,s)`$.
  - If $`m_0=0`$, then $`x\in\mathcal O_w^\times`$. The element $`\iota_w(x)`$ has component $`x`$ at $`w`$, $`\bar x^{-1}`$ at $`\bar w`$ and $`1`$ elsewhere, so it lies in $`K_w`$. Thus $`R(\iota_w(x))f=f`$, and Step I.6 gives $`\chi_1([x]_w)=1`$. Moreover $`s^{-1}\in I_A`$, so $`s\in I_A`$, and $`X-1`$ annihilates $`r`$ at $`(A,s)`$ by Step I.5.
  - If $`m_0=1`$, then $`v_w(x)=\exp(-1)`$. Step I.6 with $`Q=P(w)=X-t_1`$ gives $`\chi_1([x]_w)=t_1`$. Since $`s^{-1}`$ acts by $`z\mapsto z^{q_w}`$, Step I.5 shows that $`X-\iota_\ell(t_1)`$ annihilates $`r`$ at $`(A,s)`$.

So $`\mathrm{AC}(E,w,\theta)`$ holds for every stably unramified CM field $`E`$, every split finite place $`w`$ and every $`\theta`$.

### Part II: the non-split case

Assume $`\bar w=w`$ and fix $`A`$ over $`w`$. Put $`n_0=q_w\ne0`$. Then $`n_0\in w`$, since $`q_w=|\mathcal O_E/w|`$ annihilates $`\mathcal O_E/w`$.

**Step II.1 (the step field).** By [the quadratic step lemma](grh_exists_quadratic_step.md) with $`n=n_0`$, there are $`\chi_0`$, $`U=\ker\chi_0^{\mathrm{sym}}`$, the step field $`E'=\Omega^U`$, an integer $`D\equiv3\pmod4`$ and a $`\mathbb Q(\sqrt{-D})`$-algebra structure on $`E'`$ satisfying assertions 1–4 there. By assertion 1, $`(E',\chi_{0,\mathbb A})`$ is a [step](../definitions/grh_is_step.md). So $`E'`$ is a CM number field, Galois of prime degree over $`E`$. It contains $`E`$, hence a primitive $`5040`$th root of unity, so it is stably unramified. Assertion 4 gives $`D_A\le U`$, so every element of $`D_A`$ fixes $`E'`$ pointwise. Let $`j\colon G_{E'}\to G_E`$ be the restriction map, sending an automorphism of $`\Omega`$ over $`E'`$ to itself. It satisfies $`j(g)(z)=g(z)`$. Since $`[E':E]<\infty`$, $`j`$ is an open embedding: it is an injective continuous homomorphism of profinite groups onto the closed subgroup $`\mathrm{Gal}(\Omega/E')`$ of finite index $`[E':E]`$, which is therefore open.

**Step II.2 (the place $`u`$).** Let $`u`$ be the finite place of $`E'`$ given by the contraction of $`\mathfrak m_A`$ to $`\mathcal O_{E'}`$. Then $`A`$ lies over $`u`$, and $`u`$ lies over $`w`$. We have $`D_A\le\mathrm{Gal}(\Omega/E')`$, so part 4 of [decomposition and inertia in the algebraic closure](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) gives $`e(u|w)=f(u|w)=1`$, hence $`q_u=q_w=n_0`$. In particular $`n_0\in u`$. Assertion 3 of the step lemma then gives $`b\in\mathbb Z`$ with $`x_b=\frac{1+\sqrt{-D}}2-b\in u_0`$ and $`(x_b)+(\bar x_b)=(1)`$, where $`u_0`$ is the place of $`\mathbb Q(\sqrt{-D})`$ below $`u`$. If $`\bar u_0=u_0`$, then $`\bar x_b\in u_0`$, so $`1\in u_0`$, which is absurd. Hence $`\bar u_0\ne u_0`$. The CM involution of $`E'`$ restricts to the nontrivial automorphism of the imaginary quadratic subfield $`\mathbb Q(\sqrt{-D})`$, so the place below $`\bar u`$ is $`\bar u_0\ne u_0`$. Therefore $`\bar u\ne u`$: $`u`$ is split in $`E'`$.

**Step II.3 (base change).** Let $`\theta'=(\chi\circ\mathrm N,\,n')`$, where $`\mathrm N\colon\mathbb A_{E',f}^\times\to\mathbb A_{E,f}^\times`$ is the idelic norm and $`n'(\tau')=n(\tau'|_E)`$. The kernel of $`\chi\circ\mathrm N`$ is open. For $`a\in E'^\times`$, we have $`\mathrm N(a_f)=(\mathrm N_{E'/E}a)_f`$ and $`\sigma(\mathrm N_{E'/E}a)=\prod_{\tau'|_E=\sigma}\tau'(a)`$. Hence $`\chi(\mathrm N(a_f))=\prod_\sigma\prod_{\tau'|_E=\sigma}\tau'(a)^{-n_\sigma}=\prod_{\tau'}\tau'(a)^{-n'(\tau')}`$, and $`\theta'`$ is an algebraic Hecke character of $`E'`$. For a finite place $`u'`$ of $`E'`$ with $`w'=u'|_E`$ and $`y\in E'^\times_{u'}`$, the components of $`\mathrm N([y]_{u'})`$ are products of local norms of the components of $`[y]_{u'}`$. So $`\mathrm N([y]_{u'})=[\mathrm N_{E'_{u'}/E_{w'}}y]_{w'}`$, and therefore $`\chi\circ\mathrm N([y]_{u'})=\chi([\mathrm N_{E'_{u'}/E_{w'}}y]_{w'})`$. $`(\ast)`$

*Claim 3.* $`\mathrm{av}(\theta')(g)=\mathrm{av}(\theta)(j(g))`$ for all $`g\in G_{E'}`$.

*Proof.* Both sides are continuous in $`g`$, because $`j`$ is continuous. So the set where they agree is closed, and it suffices to show that it is dense. Let $`S`$ be the finite set of finite places of $`E'`$ above $`\ell`$ (finite since $`\ell\ne 0`$, by [cofinite avoidance](grh_eventually_not_mem_star_not_mem.md) with empty set of places). Let $`u'\notin S`$ be a finite place of $`E'`$ with $`q_{u'}`$ prime, let $`A'`$ lie over $`u'`$, and let $`s\in G_{E'}`$ be such that $`s^{-1}`$ is an arithmetic $`q_{u'}`$-Frobenius at $`A'`$.

- [The existence of local Artin preimages](grh_exists_local_artin_eq.md) with $`n=1`$ gives $`z\in E'^\times_{u'}`$ with $`\mathrm{Art}_{A',u'}(z)=[s]`$.
- As $`\ell\notin u'`$ and $`E'`$ is totally complex, [the avatar on local Artin images](grh_avatar_local_artin.md) gives $`\mathrm{av}(\theta')(s)=\iota_\ell(\chi\circ\mathrm N([z]_{u'}))=\iota_\ell(\chi([\mathrm N z]_{w'}))`$, by $`(\ast)`$, where $`w'=u'|_E`$.
- [The norm compatibility of local Artin maps](grh_local_artin_adele_norm.md), with $`\psi=j`$ and the identity of $`\Omega`$, gives $`\mathrm{Art}_{A',w'}(\mathrm Nz)=[j(s)]`$. Here $`A'`$ lies over $`w'`$.
- Since $`\ell\notin w'`$ (because $`\ell\in w'`$ iff $`\ell\in u'`$), [the avatar on local Artin images](grh_avatar_local_artin.md) for $`E`$ gives $`\mathrm{av}(\theta)(j(s))=\iota_\ell(\chi([\mathrm Nz]_{w'}))`$.

So the two sides agree at every such $`s`$. By [density of Frobenius elements](grh_dense_of_most_frobenii.md), taking $`O=V`$ for each nonempty open $`V\subseteq G_{E'}`$ and this finite exceptional set $`S`$, the set where the two sides agree is dense in $`G_{E'}`$. $`\square`$

**Step II.4 (transfer).** By Part I applied to $`E'`$ (stably unramified CM), its split place $`u`$ and $`\theta'`$, the assertions $`\mathrm{AC}(E',u,\theta')`$ hold at $`A`$. Apply [the retract lemma](grh_local_clauses_of_retract.md) with $`m=m'`$ a singleton, $`P=P'=(1)`$, $`c=\mathrm{id}_\Omega`$, $`i\colon E\hookrightarrow E'`$, $`\phi=j`$, the neighbourhood $`S=G_{E'}`$, $`r=r_\theta`$ and $`r'=r_{\theta'}`$. Its hypotheses hold: $`c(a_{E'}(i(x)))=a_E(x)`$; $`j(g)(c(z))=c(g(z))`$; $`j`$ is an open embedding (Step II.1); $`r'(g)P=Pr(j(g))`$ by Claim 3; and $`P'P=PP'=(1)`$. Also $`c^{-1}(A)=A`$.

- *Assertion 1.* $`r_{\theta'}`$ is of finite type at $`A`$, hence so is $`r_\theta`$.
- *Assertion 2.* With $`J(\tau)=\{-n_\tau\}`$ we get $`J(\tau'\circ i)=\{-n'(\tau')\}`$. These are the jumps of $`r_{\theta'}`$ at $`A`$, so the jumps of $`r_\theta`$ at $`A`$ are $`J`$.
- *Assertion 3.* Let $`s\in G_E`$ and $`m_0\le1`$, with $`s^{-1}`$ stabilizing $`A`$ and acting by $`z\mapsto z^{q_w^{m_0}}`$. Then $`s^{-1}\in D_A\le U`$, so $`s`$ fixes $`E'`$ pointwise and $`s=j(s')`$ with $`s'\in G_{E'}`$ the same automorphism of $`\Omega`$. As $`q_u=q_w`$, $`s'^{-1}`$ stabilizes $`A`$ and acts by $`z\mapsto z^{q_u^{m_0}}`$. Assertion 3 of $`\mathrm{AC}(E',u,\theta')`$ gives $`y\in E'^\times_u`$ with $`v_u(y)=\exp(-m_0)`$ and $`\mathrm{Art}_{A,u}(y)=[s']`$ such that $`X-\iota_\ell(\chi\circ\mathrm N([y]_u))`$ annihilates $`r_{\theta'}`$ at $`(A,s')`$. Put $`x=\mathrm N_{E'_u/E_w}y`$. Then:
  - $`v_w(x)=v_u(y)^1=\exp(-m_0)`$ by [the valuation of local norms](grh_v_local_norm.md) with $`f=1`$, since $`q_w^1=q_u`$;
  - $`\mathrm{Art}_{A,w}(x)=[j(s')]=[s]`$ by [the norm compatibility of local Artin maps](grh_local_artin_adele_norm.md);
  - $`\chi\circ\mathrm N([y]_u)=\chi([x]_w)`$ by $`(\ast)`$.

  By clause 3 of the retract lemma ($`s'\in S`$), $`X-\iota_\ell(\chi([x]_w))`$ annihilates $`r_\theta`$ at $`(A,j(s'))=(A,s)`$.

Hence $`\mathrm{AC}(E,w,\theta)`$ holds for non-split $`w`$ as well, which completes the proof. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AvatarCompatibility.lean#L162-L211)

```lean
/-- For a stably unramified CM field E, the ℓ-adic avatar μ of an algebraic character θ of type
n satisfies the local clauses `AvatarCompatAt` (finite type, jumps, killing polynomials in
degrees 0 and 1) at every place A above every finite place w.

Known result: ℓ-adic avatar of an algebraic Hecke character and its local behaviour. -/
lemma avatarCompatAt_of_stablyUnram {ℓ} [ThePrime ℓ] [PadicIso ℓ] {E} [Field E]
  [EmbeddedNumberField E] {w : FinPlace E}
  [NumberField.IsCMField E] [StablyUnram E] θ : AvatarCompatAt w θ := fun A hA ↦ by
  wlog hw : w.IsSplit generalizing E
  · choose χ _ _ _ _ S H using exists_quadratic_step E _ w.one_lt_q.ne_bot
    let j : Gal(Ω/QZChar.stepField χ) →* _ := AlgEquiv.restrictScalarsHom E
    obtain ⟨a, c, u, hu, rfl⟩ := (H hA w.1.absNorm_mem).1,
      isOpenEmbedding_galois_restrict j (by tauto), hA.exists_above (L := QZChar.stepField χ)
    have k := (hA.split_completely a u rfl).1
    refine have T :=
        local_clauses_of_retract 1 _ (by simp) (by tauto) c Filter.univ_mem ?_ (one_mul 1)
      (this θ.baseChange hu (S u (k ▸ u.1.absNorm_mem)).star_ne).imp T.1 (.imp (T.2.1 (by simp))
        fun c s m l t ↦ (c (.ofRingEquiv (·.2 ⟨_, a (inv_mem t.1)⟩)) m l (by rwa [k])).elim fun y
        ⟨o, e, p⟩ ↦ ⟨_, by simp [v_localNorm (f := 1), *], (hu.localArtin_adeleNorm j).1 e,
      by simpa [← adeleNorm_locIdele] using! T.2.2 _ ⟨⟩ p⟩)
    simp; refine (dense_of_mostFrobenii (eventually_mostFrobenii
      (eventually_notMem_star_notMem ℓ {u}) fun y l ↦ (y.isPlaceOver.exists_localArtin_eq
      y.isFrob 1).elim fun z e ↦ ?_)).induction (fun _ ↦ id) (by apply isClosed_eq <;> fun_prop)
    erw [AlgHeckeChar.avatar_localArtin _ y.isPlaceOver (.inl l.2.2) e.2, θ.1.1.comp_apply,
      adeleNorm_locIdele, θ.avatar_localArtin y.isPlaceOver.isPlaceOver_below _
      ((y.isPlaceOver.localArtin_adeleNorm j).1 e.2)]; simp [l]
  have : CMType E := {}
  let ⟨v, o⟩ := (((Northcott.finite_le (h := FinPlace.q) (2 ^ Module.finrank ℚ E)).insert w).insert
    (star w)).exists_notMem
  let k s := ite (inducedPrime s = w) (θ.1.2.toAdd s) (-θ.1.2.toAdd (star s))
  have e : levelSpace ((stdSpace E (Fin 1)).formTranslation (0, k ∘ Φ)) _ ≃ₗ[ℂ] _ :=
    freeLevelEquiv _ _ _ (classAut_eq_bot (w := ![v]) (by simp [·.ext_iff]) (by aesop) le_rfl)
  obtain ⟨f, ⟨-, P, hP⟩, -⟩ := have := e.symm.finiteDimensional; not_forall₂.1
    (Submodule.nontrivial_iff_ne_bot.1 e.nontrivial <| eq_bot_mono (levelSpace_anti
      (.trans (by simp) inf_trivialOn_le_levelOf) |> (le_span_isSphericalOff (S := {v}) _ · (by
    intros; apply_rules [heckeSplit_mem_levelSpace, levelSpace_le_sphericalAt, levelOf_le_Kf]))) <|
      Submodule.span_eq_bot.2 ·)
  have he : IsEigenform _ P := ⟨hP.1,
    (eventually_notMem_star_notMem 1 {v}).mono (by grind [IsSphericalOff, isSplit_of_q_prime])⟩
  obtain ⟨hP, ⟨r, hr⟩, hS⟩ := hP.2.2 w hw (by aesop) (by aesop),
    sphericalCompat_of_odd odd_one w f.2 he
  obtain ⟨⟨t, e⟩, ⟨a₁, b₁, c₁⟩, θ₁, h₁, H, D⟩ := by simpa [Polynomial.isMonicOfDegree_one_iff] using
    (hP.isMonicOfDegree he.1), (hS hr hP.1 A hA).imp_left isGoodAt_iff.1,
    hr.exists_det_eq_avatar f.2 he
  refine (local_clauses_twist A (by simp [← Matrix.ext_iff, by simpa using D])).elim fun T U ↦
    (avatarCompatAt_of_type_eq_zero (θ / θ₁) (fun σ h ↦ ?_) hA).imp (T a₁.1) (.imp (by
    convert U.2.1 b₁ ·; simp [jumps, Multiset.range, *]; lia) fun c ↦ ?_)
  simp [h₁]; grind [Φ_eq_or σ, congr(inducedPrime $(NumberField.IsCMField.isConj_complexConj E
    _)).trans (placeOfEmb_comp_star (ιℓ.toRingHom.comp _))]
  peel c with s m hm hs x v _ k
  refine U.2.2 (.of_dvd ?_ (Polynomial.dvd_iff_isRoot (a :=
    ιℓ (θ₁.1.1 (locIdele w x))).2 (by simp))) k
  interval_cases m
  simpa [(H w hw x).1 v (hP.1 ⟨_, by simp [mem_intGL, mem_LocInt, v]⟩)] using a₁.2 _ (inv_mem hs)
  simpa [(H ..).2 v hP, e] using c₁ _ _ hP _ (pow_one w.q ▸ hs)
```
