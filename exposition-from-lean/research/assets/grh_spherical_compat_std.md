---
type: lemma
title: "Spherical local–global compatibility for Galois representations of definite unitary groups in every positive rank"
status: draft
source:
  kind: note
depends_on: [grh_exists_has_weight_of_prod_eq_one, lib_kronecker_roots_of_unity, lib_ideles_to_ideal_class_group, lib_class_group_finite_prime_to_ideal, grh_hilbert90_finite_idele, grh_eventually_most_frobenii, grh_eventually_avatar_frob, grh_exists_theta_lift_hecke_poly, grh_spherical_compat_of_odd, grh_tendsto_charpoly_coeff, grh_tendsto_most_frobenii_at, grh_dense_of_most_frobenii, lib_semisimple_modules_same_character, grh_avatar_compat_at_of_stably_unram, grh_char_unramified_at_to_algebraic, grh_is_good_at_iff, grh_local_clauses_twist, grh_local_clauses_of_trace_limit, grh_base_change_linear_frob, grh_charpoly_eq_mul_of_trace_pow_add, grh_norm_eq_one_of_continuous]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_embedded_number_field, grh_cm_type_2, grh_weil_data, grh_spherical_compat, grh_has_weight_to_algebraic, grh_attached, grh_jumps, lib_algebraic_hecke_character, grh_poly_kills_at, grh_is_killed_by, grh_weyl_index, grh_weight_rep, grh_has_hecke_poly_at, grh_hecke_split, grh_most_frobenii, grh_jump, grh_linear_frob, grh_aut_char, grh_has_weight, grh_avatar, grh_avatar_compat_at, grh_stably_unram, grh_alg_form, grh_space_forms, grh_std_space_2, grh_frobenius_datum, grh_most_frobenii_at, grh_uniformizer_2, grh_is_trace_nondeg, grh_is_good_at, grh_has_jumps_at, grh_jumps_rel_at, grh_hecke_gl]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "sphericalCompat_std"
  module: "Lib.GaloisRep.Main.SphericalAllRanks"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/SphericalAllRanks.lean"
  lines: "16-88"
  statement_hash: "a3b47c8bd318"
  proof_hash: "4c004b52dca6"
---

## Statement

Let $`\ell`$ be a prime and fix a field isomorphism $`\iota_\ell:\mathbb C\simeq K`$, where $`K=\overline{\mathbb Q}_\ell`$. Let $`E`$ be a CM number field embedded in a fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, with a CM type $`v\mapsto\Phi_v`$ choosing a complex embedding at each infinite place $`v`$. Assume $`E`$ is equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. This includes the existence of a primitive $`5040`$th root of unity in $`E`$, an element $`\delta\in E`$ with $`\bar\delta=-\delta`$, $`\mathrm{Im}\Phi_v(\delta)>0`$ at each infinite place, and $`(1-\delta^{-1})/2`$ integral over $`\mathbb Z`$. It also includes a finite idele $`\alpha`$ satisfying $`\mathrm{ord}_u((\delta\alpha\bar\alpha)_u)=-\mathrm{mult}_u(\mathfrak D_{E/\mathbb Q})`$ at every finite place $`u`$, with additive valuations normalized to give uniformizers order $`1`$. The splitting character $`\upsilon`$ in these data is a continuous circle-valued Hecke character trivial on principal ideles, with $`\upsilon(\bar x)=\upsilon(x)^{-1}`$. It has value $`\prod_v x_v/|x_v|`$ when the finite part of $`x`$ is an integral unit, and value $`-1`$ on the idele of the chosen uniformizer at each finite place $`u=\bar u`$.

Let $`n`$ be a nonempty finite index set, put $`d=|n|`$, and fix any finite place $`w`$ of $`E`$. Write $`G=\mathrm{Gal}(\Omega/E)`$. Use the standard definite Hermitian space with identity Gram matrix and standard lattice. Its finite adelic unitary group $`G_f`$ consists of matrices in $`\mathrm{GL}_n(\mathbb A_{E,f})`$ satisfying $`g^*g=1`$. For each finite place $`u`$, let $`K_u`$ be the subgroup of the standard lattice stabilizer whose components away from $`u`$ and $`\bar u`$ are the identity. Here $`I_{n,k}`$ is the [index set of standard fillings](../definitions/grh_weyl_index.md). A weight $`\kappa=(k,e)`$ consists of a function $`k(v,h)\in\mathbb N`$ of an infinite place $`v`$ and a natural number $`h`$, and a function $`e(v)\in\mathbb Z`$ of the infinite place. A form of this weight is a function $`f:G_f\to\mathbb C^{I_{n,k}}`$ with open right stabilizer and $`f(\gamma g)=\rho_\kappa(\gamma)f(g)`$ for all rational unitary elements $`\gamma`$, where $`\rho_\kappa=\rho^{I_n}_{k,e}`$ is the [weight representation](../definitions/grh_weight_rep.md) of the standard space for $`\kappa`$.

Write $`q_u`$ for the residue-field order at $`u`$. For a split place $`u`$, meaning $`u\ne\bar u`$, $`f`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`Q\in\mathbb C[X]`$ at $`u`$ if $`K_u`$ fixes $`f`$ under right translation and there is a sequence $`(t_j)_{j\in\mathbb N}`$ such that $`T_{u,j}f=t_jf`$ for every $`j\in\mathbb N`$, with $`T_{u,j}`$ the [Hecke operator](../definitions/grh_hecke_split.md) at $`u`$, and

```math
Q(X)=\sum_{j=0}^{d}(-1)^j q_u^{\binom{j}{2}}t_jX^{d-j}.
```

For every family $`P=(P_u)_u`$ of complex polynomials indexed by the finite places, every weight $`\kappa`$, and every form $`f`$ of weight $`\kappa`$, suppose $`f\ne0`$ and that, outside a finite set of places, every $`u`$ for which $`q_u`$ is prime is split and $`f`$ has Hecke polynomial $`P_u`$ there. Then there exists a homomorphism $`r:G\to\mathrm{GL}_n(K)`$ [attached](../definitions/grh_attached.md) to $`P`$. Attachment means that $`r`$ is continuous, the pairing $`(B,C)\mapsto\mathrm{tr}(BC)`$ is nondegenerate on the $`K`$-span of $`r(G)`$, and for every real $`\eta>0`$, for most Frobenius data $`(u,A,s)`$, that is, eventually along the [filter](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$, one has

```math
\left|[X^j]\bigl(\det(XI-r(s))-\iota_\ell P_u\bigr)\right|_\ell\le\eta
\qquad\text{for every }j\in\mathbb N.
```

Here $`\iota_\ell P_u`$ denotes coefficientwise transport. A Frobenius datum consists of a finite place $`u`$ of prime residue order, a valuation subring $`A`$ of $`\Omega`$ above $`u`$, and a geometric Frobenius lift $`s\in G`$ at $`A`$. Being above $`u`$ means that the maximal ideal of $`A`$ cuts out $`u`$ on $`\mathcal O_E`$. A geometric Frobenius lift stabilizes $`A`$ and acts on its residue field by the inverse of the $`q_u`$-power map. A property holds for most Frobenius data if every nonempty open subset of $`G`$ contains a nonempty open subset $`O`$ such that, outside a finite set of places $`u`$, the property holds for every datum at $`u`$ whose $`s`$ lies in $`O`$.

Moreover, for every $`r`$ attached to $`P`$, if $`K_w`$ fixes $`f`$, then for every valuation subring $`A`$ of $`\Omega`$ above $`w`$ all three assertions hold.

1. If $`\ell`$ is a unit in $`A`$, then $`r`$ is trivial on the inertia group at $`A`$. For every $`\ell`$-adic embedding inducing $`A`$, $`L\in\mathrm{Emb}_\ell(A)`$, the restriction $`r|_{D_A}`$ to the decomposition group is crystalline with respect to the map $`j_L:D_A\to G_\ell`$ supplied by $`L`$, where $`G_\ell=\mathrm{Gal}(K/\mathbb Q_\ell)`$.
2. Write $`e_L:\Omega\to K`$ for the embedding supplied by $`L`$. For every such $`L`$, every $`g\in G_\ell`$, and every $`\mathbb Z_\ell`$-algebra map $`\gamma:K\to\mathbb C_\ell`$ agreeing with $`g`$ under the inclusion $`K\hookrightarrow\mathbb C_\ell`$, set $`\sigma=\iota_\ell^{-1}\circ g^{-1}\circ e_L|_E`$. If $`v`$ is the infinite place of $`\sigma`$, put $`\lambda_j=e(v)+\sum_{j< h< d}k(v,h)`$ for $`0\le j< d`$. The [multiset of jumps](../definitions/grh_jumps.md) $`J_\kappa^d(\sigma)`$ has one entry for each such $`j`$, equal to $`j-\lambda_j`$ if $`\sigma=\Phi_v`$ and $`\lambda_j+d-1-j`$ otherwise. For every integer $`a`$, the [Hodge–Tate jump multiplicity](../definitions/grh_jump.md) of $`r|_{D_A}`$ at $`(\gamma,a)`$ equals the multiplicity of $`a`$ in $`J_\kappa^d(\sigma)`$.
3. If $`w`$ is split, then for every $`Q\in\mathbb C[X]`$ such that $`f`$ has Hecke polynomial $`Q`$ at $`w`$, and every geometric Frobenius lift $`s`$ at $`A`$, the polynomial $`\iota_\ell Q`$ [annihilates](../definitions/grh_poly_kills_at.md) $`r`$ at $`(A,s)`$. If $`\ell`$ is a unit in $`A`$, this requires $`(\iota_\ell Q)(r(s))=0`$. For every $`L\in\mathrm{Emb}_\ell(A)`$ and every $`m\in\mathbb N`$ for which $`(j_L(s),m)`$ is a Weil pair, it requires that $`r|_{D_A}`$ be potentially crystalline and that $`\iota_\ell Q`$ annihilate the [linear Frobenius](../definitions/grh_linear_frob.md) $`\beta_{s,m}`$ on $`B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell} K^n`$, with coefficients acting through $`K^n`$. The Weil-pair condition says that $`j_L(s)`$ acts on the residue field of the integers of $`K`$ by the inverse of the $`\ell^m`$-power map. Here $`B_{\mathrm{cris}}`$ is the project's Colmez period ring. The operator $`\beta_{s,m}`$ is a chosen $`B_{\mathrm{cris}}`$-linear extension of the action $`\varphi^m j_L(s)\otimes r(s)`$ on potentially crystalline periods when such an extension exists, with an arbitrary value otherwise.

## Proof

The idea is to twist by two auxiliary unitary characters and theta-lift $`f`$ to the odd rank $`2d+1`$, where the odd-rank result applies. The extra characters are then cancelled from the two representations obtained this way.

**Conventions.** Put $`K=\overline{\mathbb Q}_\ell`$, $`\iota=\iota_\ell`$ and $`G=\mathrm{Gal}(\Omega/E)`$, a compact group for its Krull topology. Write $`\kappa=(k,e)`$ for the weight, $`d=|n|\ge1`$, $`t=d+1`$ and $`N'=d+t=2d+1`$. A Frobenius datum $`(v,A,s)`$ is as in [the definition](../definitions/grh_frobenius_datum.md): $`q_v`$ is prime, $`A`$ lies over $`v`$, and $`s`$ is a geometric Frobenius at $`A`$. $`\mathcal F_E`$ is the [filter of most Frobenius data](../definitions/grh_most_frobenii.md), and $`\mathcal F_{E,g}=\mathcal F_E\wedge\pi^*\mathcal N(g)`$ is the [filter of most Frobenius data tending](../definitions/grh_most_frobenii_at.md) to $`g`$, where $`\pi(v,A,s)=s`$. Since $`\mathcal F_{E,g}\le\mathcal F_E`$, every member of $`\mathcal F_E`$ is a member of $`\mathcal F_{E,g}`$. For a polynomial $`Q=\sum_ia_iX^i`$ of degree $`D`$ and a scalar $`z`$, put $`Q^{[z]}=\sum_ia_iz^{D-i}X^i`$. Then $`Q^{[z]}(zX)=z^DQ(X)`$. For a matrix $`M`$ of size $`N`$ write $`\chi_M(X)=\det(XI-M)`$.

**Step 0 (two auxiliary characters).** Let $`T_E\ge1`$ be the order of the finite group of roots of unity of $`E`$, fix an infinite place $`v_0`$, and for $`i\in\{0,1\}`$ put

```math
c_i(v)=-T_E\bigl(\max(-e(v),0)+i\,[v=v_0]\bigr)\in\mathbb Z .
```

We check the hypotheses of [the existence of characters with prescribed weight](grh_exists_has_weight_of_prod_eq_one.md) with $`S=\varnothing`$, all $`\psi_w=1`$ and weight $`c_i`$. The first is empty. For the second, let $`u\in E`$ with $`u\bar u=1`$ and $`j_f(u)`$ integral at every finite place. Then $`u`$ is an algebraic integer. Every embedding $`\sigma\colon E\to\mathbb C`$ is $`\Phi_v`$ or $`\overline{\Phi_v}`$ for some $`v`$. Since $`E`$ is CM, $`\Phi_v(\bar u)=\overline{\Phi_v(u)}`$, so $`|\sigma(u)|^2=\Phi_v(u\bar u)=1`$. The conjugates of $`u`$ are among the $`\sigma(u)`$, so $`u`$ is a root of unity by [Kronecker's theorem](../library/washington_cyclotomic_fields/assets/lib_kronecker_roots_of_unity.md). Hence $`u^{T_E}=1`$, and each factor $`\Phi_v(u)^{c_i(v)}=(\Phi_v(u)^{T_E})^{-\max(-e(v),0)-i[v=v_0]}`$ equals $`1`$. This gives continuous characters $`\mu_0,\mu_1`$ of the norm-one adeles, trivial on $`E^1=\{\gamma\in E:\gamma\bar\gamma=1\}`$, such that $`\mu_i`$ [has weight](../definitions/grh_has_weight.md) $`c_i`$ with trivial tame residue characters. Moreover

```math
c_i(v)\le e(v),\qquad c_0(v)-c_1(v)=T_E\,[v=v_0]. \qquad\text{(0.1)}
```

For the inequality: if $`e(v)\ge0`$ then $`c_i(v)\le0\le e(v)`$; if $`e(v)<0`$ then $`c_i(v)\le T_Ee(v)\le e(v)`$.

For integers $`k',j'`$ let $`\mu^{\mathrm{alg}}_{i;k',j'}`$ be the [algebraic Hecke character](../definitions/grh_has_weight_to_algebraic.md) attached to $`\mu_i`$ and $`(k',j')`$. Its infinity type is $`m(\Phi_v)=j'+c_i(v)-k'`$ and $`m(\overline{\Phi_v})=j'-c_i(v)`$. Define:

- $`X_i=\mu^{\mathrm{alg}}_{i;t,t}`$, with finite character $`\chi_i`$, $`\ell`$-adic [avatar](../definitions/grh_avatar.md) $`\alpha_i\colon G\to K^\times`$, and $`b_i(v)=\chi_i([\varpi_v]_v)`$;
- for $`0\le l< t`$, $`\Theta_{i,l}=\mu^{\mathrm{alg}}_{i;N',t-l}`$, with finite character $`\chi_{i,l}`$, avatar $`\psi_{i,l}`$, and $`h_{i,l}(v)=\chi_{i,l}([\varpi_v]_v)`$;
- $`R_i(v)=\prod_{l=0}^{t-1}(X-h_{i,l}(v))\in\mathbb C[X]`$, which is monic of degree $`t`$.

Here $`\varpi_v`$ is the [chosen uniformizer](../definitions/grh_uniformizer_2.md). The infinity types are

```math
m_{X_i}(\Phi_v)=c_i(v),\quad m_{X_i}(\overline{\Phi_v})=t-c_i(v),\quad m_{\Theta_{i,l}}(\Phi_v)=c_i(v)-d-l,\quad m_{\Theta_{i,l}}(\overline{\Phi_v})=t-l-c_i(v). \qquad\text{(0.2)}
```

All avatars are continuous homomorphisms by definition.

**Step 1 (Claim A: separation at split places).** *For every finite place $`v`$ with $`\bar v\ne v`$ and all $`l,l'\in\{0,\dots,t-1\}`$, $`h_{0,l}(v)\ne h_{1,l'}(v)`$.*

Suppose $`h_{0,l}(v)=h_{1,l'}(v)`$. Let $`x=[\varpi_v]_v`$ and $`y=(1,x)`$. Then $`|x|_{\mathbb A_f}=q_v^{-1}`$, and by definition

```math
h_{i,l}(v)=\mu_i(y/\bar y)\,\upsilon(y)^{-N'}\,\bigl(q_v^{-1/2}\bigr)^{2(t-l)-N'}.
```

Since $`\mu_i`$ and $`\upsilon`$ are circle-valued, dividing each side of the assumed equality by its modulus gives $`\mu_0(z)=\mu_1(z)`$ for $`z=y/\bar y`$. Now $`z`$ is a norm-one adele with archimedean components $`1`$ and finite part $`x/\bar x`$. Since $`\bar v\ne v`$, the $`v`$-component of $`\bar x`$ is the conjugate of $`x_{\bar v}=1`$, so $`z_v=\varpi_v`$. Put $`\nu=\mu_0\mu_1^{-1}`$. It is trivial on $`E^1`$, and $`\nu(z)=1`$. By the weight formulas, the trivial tame parts and (0.1), every norm-one adele $`b`$ with integral finite part satisfies $`\nu(b)=b_{v_0}^{T_E}`$.

*Claim A1.* Let $`U(1)(\mathbb A_E)`$ be the group of norm-one adeles, let $`U\le U(1)(\mathbb A_E)`$ be the subgroup of elements with integral finite part, and let $`H=E^1U`$. Then $`[U(1)(\mathbb A_E):H]<\infty`$.

To see this, note first that an element $`b\in U`$ has $`b_f^{-1}=\bar b_f`$ integral, so $`b_f\in\widehat{\mathcal O}_E^\times`$. Let $`\delta\colon\mathbb A_{E,f}^\times\to U(1)(\mathbb A_E)`$ send $`c`$ to the element with archimedean components $`1`$ and finite part $`c/\bar c`$, and put $`W=\delta^{-1}(H)`$. If $`c\in\widehat{\mathcal O}_E^\times`$ then $`\delta(c)\in U`$. For $`a\in E^\times`$, $`\delta(a_f)`$ is the diagonal image of $`a/\bar a\in E^1`$ times the element with archimedean components $`\Phi_v(\bar a/a)`$ and finite part $`1`$, which lies in $`U`$. Hence $`W\supseteq E^\times\widehat{\mathcal O}_E^\times`$. The ideal map is surjective from $`\mathbb A_{E,f}^\times`$ onto the fractional ideals, with kernel $`\widehat{\mathcal O}_E^\times`$, and it carries $`E^\times`$ onto the principal ideals ([ideles and the ideal class group](../library/neukirch_algebraic_number_theory/assets/lib_ideles_to_ideal_class_group.md), whose ideal map depends only on finite components). So $`[\mathbb A_{E,f}^\times:E^\times\widehat{\mathcal O}_E^\times]`$ is the class number, which is finite by [finiteness of the class group](../library/neukirch_algebraic_number_theory/assets/lib_class_group_finite_prime_to_ideal.md). Finally, $`\delta`$ induces a surjection $`\mathbb A_{E,f}^\times/W\to U(1)(\mathbb A_E)/H`$. Indeed, for $`u'\in U(1)(\mathbb A_E)`$ we have $`u'_f\overline{u'_f}=1`$, and complex conjugation has order $`2`$ on $`E`$ over its maximal real subfield. So [Hilbert 90 for finite ideles](grh_hilbert90_finite_idele.md) gives $`c`$ with $`u'_f\bar c=c`$. Then $`u'\delta(c)^{-1}`$ has finite part $`1`$, hence lies in $`U\subseteq H`$. This proves Claim A1.

Let $`N_0`$ be this index. As $`U(1)(\mathbb A_E)`$ is abelian, $`z^{N_0}\in H`$. Write $`z^{N_0}=\gamma^{-1}b`$ with $`\gamma\in E^1`$ and $`b\in U`$. Then $`b=z^{N_0}\gamma`$ has archimedean components $`\Phi_v(\gamma)`$, so

```math
1=\nu(z)^{N_0}=\nu(b)=\Phi_{v_0}(\gamma)^{T_E}.
```

Hence $`\gamma^{T_E}=1`$, so $`\gamma`$ is a unit at $`v`$. But $`b_v=\varpi_v^{N_0}\gamma`$ must be a unit, since $`b_f\in\widehat{\mathcal O}_E^\times`$. Its order at $`v`$ is $`N_0\ge1`$, a contradiction. This proves Claim A.

**Step 2 (Claim B: Hecke polynomials of nonzero forms).** *If a nonzero form $`\phi`$ on the standard space of rank $`M`$ has Hecke polynomial $`Q`$ at a split place $`v`$, then $`Q`$ is monic of degree $`M`$.*

By [definition](../definitions/grh_has_hecke_poly_at.md), $`\phi`$ is $`K_v`$-invariant, $`T_{v,j}\phi=t_j\phi`$, and $`Q=\sum_{j=0}^M(-1)^jq_v^{\binom j2}t_jX^{M-j}`$. In the [local Hecke operator](../definitions/grh_hecke_gl.md) of index $`0`$, the set $`D_0`$ consists of integral matrices with unit determinant. Their inverses are integral, so $`D_0=\mathrm{GL}_M(\mathcal O_v)`$ is a single coset, and its representative acts on $`K_v`$-invariant vectors trivially through the [split-place embedding](../definitions/grh_hecke_split.md). Thus $`T_{v,0}\phi=\phi`$, so $`t_0=1`$ because $`\phi\ne0`$. The coefficient of $`X^M`$ is therefore $`1`$, and no higher power occurs.

**Step 3 (a good set of Frobenius data).** Let $`\mathcal N`$ be the set of Frobenius data $`y=(v,A,s)`$ such that (a) $`\bar v\ne v`$ and $`f`$ has Hecke polynomial $`P_v`$ at $`v`$; and (b) for $`i=0,1`$ and all $`l`$, $`\alpha_i(s)=\iota(b_i(v))`$ and $`\psi_{i,l}(s)=\iota(h_{i,l}(v))`$. Then $`\mathcal N\in\mathcal F_E`$. Indeed, (a) holds eventually by [eventuality along most Frobenii](grh_eventually_most_frobenii.md), applied to the cofinite predicate "$`q_v`$ prime implies (a)" given by the eigenform hypothesis. Each equality in (b) holds eventually by [the Frobenius values of avatars](grh_eventually_avatar_frob.md), since $`E`$ is totally complex. There are finitely many such conditions, and $`\mathcal F_E`$ is a filter.

**Step 4 (theta lifts to odd rank).** Fix $`i`$ and set $`\kappa'_i(v,h)=k(v,h)`$ for $`h< d`$, $`\kappa'_i(v,d)=e(v)-c_i(v)\ (\ge0)`$, and $`\kappa'_i(v,h)=0`$ for $`h>d`$. By (0.1) and $`d< t`$, [the theta lift](grh_exists_theta_lift_hecke_poly.md) applies with $`b=\mu_i`$, $`c=c_i`$, $`s=t`$, and our $`f`$. It gives a nonzero form $`F_i`$ of weight $`(\kappa'_i,0)`$ on the standard space $`I_{N'}`$, right $`K_v`$-invariant wherever $`f`$ is. Whenever $`f`$ has Hecke polynomial $`P`$ at a split $`v`$, it also gives a polynomial $`Q_i(v,P)`$ such that $`F_i`$ has Hecke polynomial $`Q_i(v,P)`$ at $`v`$ and

```math
Q_i(v,P)^{[b_i(v)]}=P\cdot R_i(v). \qquad\text{(4.1)}
```

Put $`Q_i(v)=Q_i(v,P_v)`$ when $`v`$ is split and $`f`$ has Hecke polynomial $`P_v`$ at $`v`$, and $`Q_i(v)=0`$ otherwise. Outside the finite exceptional set of $`f`$, every $`v`$ with $`q_v`$ prime is split and $`F_i`$ has Hecke polynomial $`Q_i(v)`$ there. Since $`F_i\ne0`$, $`F_i`$ is an eigenform for the system $`Q_i`$. Now $`N'`$ is odd, and $`E`$ is stably unramified because its Weil data contain a primitive $`5040`$th root of unity. So [spherical compatibility in odd rank](grh_spherical_compat_of_odd.md) gives a representation $`\sigma_i\colon G\to\mathrm{GL}_{N'}(K)`$ [attached](../definitions/grh_attached.md) to $`Q_i`$. Its second part will be used in Step 11.

**Step 5 (the twists $`\rho_i=\alpha_i\sigma_i`$ are attached to $`P\cdot R_i`$).** Put $`\rho_i(g)=\alpha_i(g)\sigma_i(g)`$.

*Claim C.* $`|\alpha_i(g)|=1`$ for all $`g`$, and likewise for every avatar. The map $`g\mapsto|\alpha_i(g)|`$ is a continuous homomorphism from the compact group $`G`$ to $`\mathbb R_{>0}`$. Its image is a compact subgroup, and $`\{1\}`$ is the only compact subgroup of $`\mathbb R_{>0}`$.

Now $`\rho_i`$ is continuous. The spans of $`\rho_i(G)`$ and $`\sigma_i(G)`$ coincide, because $`\alpha_i(g)\ne0`$. Also $`\mathrm{tr}(Y\rho_i(g))=\alpha_i(g)\mathrm{tr}(Y\sigma_i(g))`$, so the trace form of $`\rho_i`$ is [nondegenerate](../definitions/grh_is_trace_nondeg.md). The map to $`G`$ is the identity, which is open. For the coefficient condition, fix $`\eta>0`$. The set of data where $`\sigma_i`$ satisfies its $`\eta`$-bound for $`Q_i`$ is in $`\mathcal F_E`$, so its intersection with $`\mathcal N`$ is in $`\mathcal F_E`$. Let $`(v,A,s)`$ lie in this intersection and put $`Q=Q_i(v)=Q_i(v,P_v)`$. By Claim B, $`Q`$ is monic of degree $`N'`$. By (4.1) and $`\alpha_i(s)=\iota b_i(v)`$, $`\iota(P_vR_i(v))=(\iota Q)^{[\alpha_i(s)]}`$. Since $`\chi_{cM}(X)=c^{N'}\chi_M(X/c)`$, for $`j\le N'`$ we get

```math
[X^j]\bigl(\chi_{\rho_i(s)}-\iota(P_vR_i(v))\bigr)=\alpha_i(s)^{N'-j}\,[X^j]\bigl(\chi_{\sigma_i(s)}-\iota Q\bigr),
```

and both sides vanish for $`j>N'`$. By Claim C the left side has norm at most $`\eta`$. So $`\rho_i`$ is attached to the system $`v\mapsto P_vR_i(v)`$.

**Step 6 (trace limits).** *Claim D.* For every $`g\in G`$, the filter $`\mathcal F_{E,g}`$ is proper. Let $`Y\in\mathcal F_E`$ and let $`V'`$ be an open neighbourhood of $`g`$. Let $`p(s)`$ say that some datum $`(v,A,s)`$ lies in $`Y`$. Given a nonempty open $`V`$, membership of $`Y`$ in $`\mathcal F_E`$ gives a nonempty open $`O\subseteq V`$ and a finite set $`S`$ such that every datum $`(v,A,s)`$ with $`v\notin S`$ and $`s\in O`$ lies in $`Y`$. Each such $`s`$ satisfies $`p`$. So $`\{s:p(s)\}`$ is dense by [density along most Frobenii](grh_dense_of_most_frobenii.md), and it meets $`V'`$. Thus $`Y\cap\pi^{-1}(V')\ne\varnothing`$, which is properness of the infimum.

Fix $`g\in G`$ and $`i`$. By [convergence of characteristic-polynomial coefficients](grh_tendsto_charpoly_coeff.md) for $`\rho_i`$ (Step 5), $`\iota[X^{N'-1}](P_vR_i(v))\to[X^{N'-1}]\chi_{\rho_i(g)}=-\mathrm{tr}\rho_i(g)`$ along $`\mathcal F_{E,g}`$. By [convergence along most Frobenii](grh_tendsto_most_frobenii_at.md), applied to the continuous function $`\sum_l\psi_{i,l}`$, $`\sum_l\psi_{i,l}(s)\to\sum_l\psi_{i,l}(g)`$. On $`\mathcal N`$, $`P_v`$ is monic of degree $`d`$ (Claim B, $`f\ne0`$) and $`R_i(v)`$ is monic of degree $`t`$, so $`[X^{N'-1}](P_vR_i(v))=[X^{d-1}]P_v-\sum_lh_{i,l}(v)`$, and $`\iota h_{i,l}(v)=\psi_{i,l}(s)`$. Hence, along $`\mathcal F_{E,g}`$,

```math
-\iota\,[X^{d-1}]P_v\ \longrightarrow\ \mathrm{tr}\rho_i(g)-\sum_{l}\psi_{i,l}(g)\qquad(i=0,1). \qquad\text{(6.1)}
```

By Claim D, limits in the Hausdorff space $`K`$ are unique. So

```math
\Delta(g):=\mathrm{tr}\rho_0(g)-\sum_l\psi_{0,l}(g)=\mathrm{tr}\rho_1(g)-\sum_l\psi_{1,l}(g).
```

The function $`\Delta`$ is continuous.

**Step 7 (the extra characters differ).** For all $`l,l'`$, $`\psi_{0,l}\ne\psi_{1,l'}`$. Given a nonempty open $`V`$, take $`O\subseteq V`$ and a finite $`S`$ for $`\mathcal N\in\mathcal F_E`$. Every datum $`(v,A,s)`$ with $`v\notin S`$ and $`s\in O`$ lies in $`\mathcal N`$, so $`v`$ is split and $`\psi_{0,l}(s)=\iota h_{0,l}(v)\ne\iota h_{1,l'}(v)=\psi_{1,l'}(s)`$, by Claim A and injectivity of $`\iota`$. By [density along most Frobenii](grh_dense_of_most_frobenii.md), the set where $`\psi_{0,l}\ne\psi_{1,l'}`$ is dense, hence nonempty.

**Step 8 (Claim E: cancelling characters).** *Let $`\Gamma`$ be a group and let $`r_0,r_1\colon\Gamma\to\mathrm{GL}_{N'}(K)`$ have nondegenerate trace forms. Let $`\phi_{i,l}\colon\Gamma\to K^\times`$ ($`0\le l< t`$) be characters with $`\phi_{0,l}\ne\phi_{1,l'}`$ for all $`l,l'`$, and let $`\Delta\colon\Gamma\to K`$ satisfy $`\mathrm{tr}r_i=\Delta+\sum_l\phi_{i,l}`$ for $`i=0,1`$. Then there is $`s\colon\Gamma\to\mathrm{GL}_n(K)`$ with nondegenerate trace form and $`\mathrm{tr}s=\Delta`$.*

We use the standard theory of semisimple finite-dimensional algebras (Wedderburn–Artin and the Jacobson radical; Lang, *Algebra*, rev. 3rd ed., Ch. XVII).

(i) *Nondegenerate trace form implies semisimplicity.* Let $`\rho\colon\Gamma\to\mathrm{GL}_m(K)`$ have nondegenerate trace form and let $`\mathcal A=\mathrm{span}\rho(\Gamma)`$, a subalgebra containing $`1`$. Every $`x`$ in the Jacobson radical of $`\mathcal A`$ has $`x\rho(\gamma)`$ nilpotent, so $`\mathrm{tr}(x\rho(\gamma))=0`$ for all $`\gamma`$, and hence $`x=0`$. So $`\mathcal A`$ is semisimple, and $`K^m`$ is a semisimple $`\mathcal A`$-module, equivalently a semisimple $`K[\Gamma]`$-module.

(ii) *Semisimplicity implies nondegeneracy.* Let $`M'\cong K^{d'}`$ be a semisimple $`K[\Gamma]`$-module and let $`\mathcal A'\subseteq\mathrm{End}_K(M')`$ be the span of the image. The radical of $`\mathcal A'`$ kills every simple module, hence the faithful semisimple module $`M'`$, so it is zero. As $`K`$ is algebraically closed, $`\mathcal A'\cong\prod_j M_{n_j}(K)`$ and $`M'\cong\bigoplus_jS_j^{m_j}`$ with every $`m_j\ge1`$ by faithfulness. Thus $`\mathrm{tr}_{M'}(x)=\sum_jm_j\mathrm{tr}(x_j)`$. If $`\mathrm{tr}(xy)=0`$ for all $`y`$ in the image of $`\Gamma`$, then by linearity this holds for all $`y\in\mathcal A'`$. Testing against matrix units gives $`m_jx_j=0`$, so $`x=0`$ since $`\mathrm{char}K=0`$.

(iii) Let $`M_i`$ be $`K^{N'}`$ with $`\Gamma`$ acting through $`r_i`$, and let $`L_\phi`$ be the line on which $`\Gamma`$ acts by $`\phi`$. The modules $`M_0\oplus\bigoplus_lL_{\phi_{1,l}}`$ and $`M_1\oplus\bigoplus_lL_{\phi_{0,l}}`$ are semisimple by (i). Both have trace $`\Delta+\sum_l\phi_{0,l}+\sum_l\phi_{1,l}`$ on $`\Gamma`$, hence on $`K[\Gamma]`$ by linearity. They are isomorphic by [the character determines semisimple modules in characteristic zero](../library/curtis_representation_theory/assets/lib_semisimple_modules_same_character.md). Comparing multiplicities of the simple module $`L_\chi`$, with $`\chi=\phi_{0,l}`$, gives

```math
\mathrm{mult}_{M_0}(L_\chi)=\mathrm{mult}_{M_1}(L_\chi)+\#\{l':\phi_{0,l'}=\chi\}-\#\{l':\phi_{1,l'}=\chi\}\ge\#\{l':\phi_{0,l'}=\chi\},
```

since the last count is $`0`$. Hence $`M_0\cong M'\oplus\bigoplus_lL_{\phi_{0,l}}`$ for a semisimple $`M'`$ of dimension $`N'-t=d`$. Choose a basis of $`M'`$ indexed by $`n`$ and let $`s`$ be the resulting matrix representation. Then $`\mathrm{tr}s=\mathrm{tr}r_0-\sum_l\phi_{0,l}=\Delta`$, and $`s`$ has nondegenerate trace form by (ii).

**Step 9 (existence of an attached $`r`$).** Apply Claim E to $`\Gamma=G`$, $`r_i=\rho_i`$ (Step 5), $`\phi_{i,l}=\psi_{i,l}`$ (Step 7) and $`\Delta`$ (Step 6). We obtain $`r\colon G\to\mathrm{GL}_n(K)`$ with nondegenerate trace form and $`\mathrm{tr}r=\Delta`$.

*Claim F (continuity).* Choose $`g_1,\dots,g_p`$ such that the $`r(g_a)`$ form a basis of $`\mathcal A=\mathrm{span}r(G)`$. Nondegeneracy makes the Gram matrix $`B=(\mathrm{tr}r(g_ag_b))_{a,b}`$ invertible. Writing $`r(g)=\sum_ac_a(g)r(g_a)`$, we have $`\sum_ac_a(g)B_{ab}=\mathrm{tr}r(gg_b)=\Delta(gg_b)`$, so $`c(g)=B^{-1}`$ applied to the vector $`(\Delta(gg_b))_b`$. This is continuous in $`g`$. Hence $`g\mapsto r(g)`$ is continuous, and so is $`g\mapsto r(g)^{-1}=r(g^{-1})`$. Thus $`r`$ is continuous into $`\mathrm{GL}_n(K)`$.

*Claim G (characteristic polynomials from power traces).* Let $`M\in M_{N'}(K)`$, $`B'\in M_d(K)`$ and $`a_0,\dots,a_{t-1}\in K`$ satisfy $`\mathrm{tr}M^q=\mathrm{tr}B'^q+\sum_la_l^q`$ for all $`q\in\mathbb N`$. Then $`\chi_M=\chi_{B'}\prod_l(X-a_l)`$. Both sides are monic of degree $`N'`$ and split over $`K`$. The two multisets of roots, of size $`N'`$, have equal power sums $`p_q`$ for all $`q\ge1`$. By Newton's identities $`qe_q=\sum_{a=1}^q(-1)^{a-1}e_{q-a}p_a`$, which can be solved for $`e_q`$ in characteristic $`0`$, they have equal elementary symmetric functions, so the two polynomials coincide.

*Claim H (Gauss norm).* Let $`D,R\in K[X]`$ with $`R`$ monic, and suppose every coefficient of $`DR`$ has norm at most $`\eta`$. Then every coefficient of $`D`$ has norm at most $`\eta`$. For $`D\ne0`$ let $`\|D\|=\max_i|[X^i]D|`$, and choose $`i_0`$ and $`j_0`$ maximal with $`|[X^{i_0}]D|=\|D\|`$ and $`|[X^{j_0}]R|=\|R\|`$. In $`[X^{i_0+j_0}](DR)`$ every other product has a factor of strictly smaller norm, so the ultrametric inequality gives $`|[X^{i_0+j_0}](DR)|=\|D\|\|R\|\ge\|D\|`$, as $`\|R\|\ge1`$.

Now $`r`$ is attached to $`P`$. It is continuous (Claim F), its trace form is nondegenerate, and the identity map is open. Fix $`\eta>0`$ and let $`(v,A,s)`$ lie in $`\mathcal N`$ and in the $`\eta`$-set of $`\rho_0`$ from Step 5. For every $`q`$, $`\mathrm{tr}\rho_0(s)^q=\Delta(s^q)+\sum_l\psi_{0,l}(s)^q=\mathrm{tr}r(s)^q+\sum_l\psi_{0,l}(s)^q`$. By Claim G and $`\psi_{0,l}(s)=\iota h_{0,l}(v)`$,

```math
\chi_{\rho_0(s)}-\iota(P_vR_0(v))=\bigl(\chi_{r(s)}-\iota P_v\bigr)\cdot\iota R_0(v).
```

Since $`\iota R_0(v)`$ is monic, Claim H bounds every coefficient of $`\chi_{r(s)}-\iota P_v`$ by $`\eta`$. This proves the existence assertion.

**Step 10 (any attached $`r`$ has trace $`\Delta`$).** Let $`r`$ be any representation attached to $`P`$. By [convergence of characteristic-polynomial coefficients](grh_tendsto_charpoly_coeff.md), $`-\iota[X^{d-1}]P_v\to\mathrm{tr}r(g)`$ along $`\mathcal F_{E,g}`$. Comparing with (6.1), uniqueness of limits (Claim D) gives

```math
\mathrm{tr}r(g)=\mathrm{tr}\rho_i(g)-\sum_l\psi_{i,l}(g)\qquad(g\in G,\ i=0,1). \qquad\text{(10.1)}
```

Assume from now on that $`f`$ is right $`K_w`$-invariant, and let $`A`$ be a valuation subring of $`\Omega`$ above $`w`$.

**Step 11 (local data of the constituents).** *Claim I.* Let $`i\in\{0,1\}`$ and $`k',j'\in\mathbb Z`$, put $`Y=\mu^{\mathrm{alg}}_{i;k',j'}`$ with finite character $`\chi_Y`$, infinity type $`m_Y`$ and avatar $`y`$, viewed as a one-dimensional representation. Then $`y`$ is [good](../definitions/grh_is_good_at.md) at $`A`$, it [has jumps](../definitions/grh_has_jumps_at.md) $`\tau\mapsto\{-m_Y(\tau)\}`$ at $`A`$, and $`X-\iota\chi_Y([\varpi_w]_w)`$ annihilates $`y`$ at $`(A,s)`$ for every geometric Frobenius $`s`$ at $`A`$.

To prove Claim I, note that $`E`$ is CM and contains a primitive $`5040`$th root of unity, so [compatibility of avatars over stably unramified fields](grh_avatar_compat_at_of_stably_unram.md) applies to $`Y`$ at $`w`$. The tame characters of $`\mu_i`$ are trivial at $`w`$ and $`\bar w`$, so $`\chi_Y`$ is [unramified](grh_char_unramified_at_to_algebraic.md) at $`w`$: $`\chi_Y([u]_w)=1`$ for every unit $`u`$ of $`E_w`$. Clause 2 of the compatibility is the jump statement. For $`s\in I_A`$, $`s^{-1}\in I_A`$ acts trivially on the residue field, so clause 3 with exponent $`0`$ gives a unit $`x`$ such that $`X-\iota\chi_Y([x]_w)=X-1`$ annihilates $`y`$ at $`(A,s)`$. Together with finite type (clause 1), [the goodness criterion](grh_is_good_at_iff.md) shows that $`y`$ is good at $`A`$. For a geometric Frobenius $`s`$, clause 3 with exponent $`1`$ gives $`x=\varpi_wu`$ with $`u`$ a unit and $`X-\iota\chi_Y([x]_w)`$ annihilating $`y`$. Here $`\chi_Y([x]_w)=\chi_Y([\varpi_w]_w)`$. This proves Claim I.

By Step 4, $`F_i`$ is right $`K_w`$-invariant. The second part of [odd-rank compatibility](grh_spherical_compat_of_odd.md), applied to $`\sigma_i`$, gives three facts. First, $`\sigma_i`$ is good at $`A`$. Second, it has jumps $`J^{N'}_{\kappa'_i}`$ at $`A`$, for the weight $`(\kappa'_i,0)`$. Third, if $`\bar w\ne w`$, then $`\iota Q'`$ annihilates $`\sigma_i`$ at $`(A,s)`$ for every $`Q'`$ that is a Hecke polynomial of $`F_i`$ at $`w`$ and every geometric Frobenius $`s`$ at $`A`$. By Claim I for $`Y=X_i`$, $`\alpha_i`$ is good at $`A`$ with jumps $`\tau\mapsto\{-m_{X_i}(\tau)\}`$. Clauses 2 and 3 of [the local properties under a character twist](grh_local_clauses_twist.md), with the relation equality, then show that $`\rho_i`$ is good at $`A`$. They also show that $`\rho_i`$ has jumps $`\tau\mapsto J^{N'}_{\kappa'_i}(\tau)-m_{X_i}(\tau)`$, meaning every entry shifted by $`-m_{X_i}(\tau)`$.

*Claim K (jump bookkeeping).* For every $`\tau\colon E\to\mathbb C`$ we have the multiset identity

```math
J^{N'}_{\kappa'_i}(\tau)-m_{X_i}(\tau)=J^d_\kappa(\tau)+\sum_{l=0}^{t-1}\{-m_{\Theta_{i,l}}(\tau)\}.
```

Let $`v`$ be the place of $`\tau`$ and $`c=c_i(v)`$, and let $`\lambda_j=e(v)+\sum_{j< h< d}k(v,h)`$. For the weight $`(\kappa'_i,0)`$ and $`0\le j< N'`$, $`\lambda'_j=\sum_{j< h< N'}\kappa'_i(v,h)`$ equals $`\lambda_j-e(v)+(e(v)-c)=\lambda_j-c`$ for $`j< d`$, and $`0`$ for $`j\ge d`$. We use (0.2).
- If $`\tau=\Phi_v`$, the left side is $`\{j-\lambda'_j-c\}=\{j-\lambda_j:j< d\}\cup\{j-c:d\le j< N'\}`$. The right side is $`\{j-\lambda_j:j< d\}\cup\{d+l-c:0\le l< t\}`$. These agree, with $`j=d+l`$.
- If $`\tau=\overline{\Phi_v}`$, the left side is $`\{\lambda'_j+N'-1-j-t+c\}=\{\lambda_j+d-1-j:j< d\}\cup\{c-1-(j-d):d\le j< N'\}`$. The right side is $`\{\lambda_j+d-1-j:j< d\}\cup\{c+l-t:0\le l< t\}`$. These agree, with $`j-d=t-1-l`$.

**Step 12 (goodness and jumps of $`r`$).** Fix $`i`$ and apply [the trace-limit local clauses](grh_local_clauses_of_trace_limit.md) to $`r`$, which is continuous with nondegenerate trace form. Take the one-point index set $`\{\star\}`$ with its principal filter, which is proper. The finite index set is $`\{*\}\sqcup\{0,\dots,t-1\}`$. The constituent $`\rho_i`$ (index $`*`$) has coefficient $`1`$ and multiplicities $`J^d_\kappa+\sum_l\{-m_{\Theta_{i,l}}\}`$. The one-dimensional $`\psi_{i,l}`$ (index $`l`$) has coefficient $`-1`$ and multiplicities $`\{-m_{\Theta_{i,l}}\}`$. Both relations are equality, and the target multiplicities are $`J=J^d_\kappa`$. A family converges, uniformly or not, along the principal filter of a point exactly when its value at that point equals the limit. The hypotheses then hold for the following reasons.
- Continuity of all constituents holds (Step 5 and the avatar definition).
- Goodness holds by Step 11 and Claim I.
- The jump relations hold by Step 11 with Claim K, and by Claim I for $`Y=\Theta_{i,l}`$.
- The index set is finite.
- The trace identity is (10.1).
- For the multiplicity condition, fix $`\tau`$, $`u`$, $`x`$ and $`N`$. The relation gives $`x_*=\mathrm{mult}_u J^d_\kappa(\tau)+\sum_l\mathrm{mult}_u\{-m_{\Theta_{i,l}}(\tau)\}`$ and $`x_l=\mathrm{mult}_u\{-m_{\Theta_{i,l}}(\tau)\}`$. The convergence hypothesis says $`x_*-\sum_lx_l=N`$ in $`K`$, so $`N=\mathrm{mult}_uJ^d_\kappa(\tau)`$, since $`K`$ has characteristic $`0`$.

Hence $`r`$ is good at $`A`$, which is assertion 1, and has jumps $`J^d_\kappa`$ at $`A`$, which is assertion 2.

**Step 13 (Frobenius annihilation).** *Claim J.* For any representation $`r`$ over $`K`$ and any $`s\in G`$, annihilation at $`(A,s)`$ is stable under sums and under passing to multiples. If $`s\in D_A`$, view it as an element of $`D_A`$ and write $`\beta_{s,m}`$ for the linear Frobenius of $`r|_{D_A}`$ relative to $`L`$, for each $`L\in\mathrm{Emb}_\ell(A)`$ and each $`m\in\mathbb N`$ for which $`(j_L(s),m)`$ is a Weil pair. Matrix evaluation at $`r(s)`$ and evaluation at each such Frobenius are additive in the polynomial. Potential crystallinity is independent of the polynomial. For multiples, let $`P_1`$ annihilate $`r`$ at $`(A,s)`$ and put $`P_2=HP_1`$. If $`\ell`$ is a unit in $`A`$, then $`P_2(r(s))=H(r(s))P_1(r(s))=0`$. For each of the local conditions above, $`r|_{D_A}`$ is potentially crystalline. For $`c\in K`$, scalar multiplication by $`c`$ on the representation space commutes with the action. By [base change of the linear Frobenius](grh_base_change_linear_frob.md), applied to this scalar map, $`1\otimes c`$ commutes with $`\beta_{s,m}`$. Therefore evaluation at $`\beta_{s,m}`$ is multiplicative and $`P_2(\beta_{s,m})=H(\beta_{s,m})P_1(\beta_{s,m})=0`$.

Let $`w`$ be split, let $`f`$ have Hecke polynomial $`Q`$ at $`w`$, and let $`s`$ be a geometric Frobenius at $`A`$. Fix $`i`$, put $`Q'=Q_i(w,Q)`$, $`c=\iota b_i(w)`$ and $`\Pi_i=\iota(QR_i(w))`$. Then $`F_i`$ has Hecke polynomial $`Q'`$ at $`w`$, and by (4.1) $`\Pi_i(cX)=\iota\bigl(Q'^{[b_i(w)]}(b_i(w)X)\bigr)=c^{N'}\iota Q'`$. By Step 11, $`\iota Q'`$ annihilates $`\sigma_i`$, so $`\Pi_i(cX)`$ does too (Claim J). By Claim I, $`X-c`$ annihilates $`\alpha_i`$. Clause 4 of [the local properties under a twist](grh_local_clauses_twist.md) then shows that $`\Pi_i`$ annihilates $`\rho_i`$ at $`(A,s)`$. By Claim I, $`X-\iota h_{i,l}(w)`$ annihilates $`\psi_{i,l}`$ and divides $`\Pi_i`$, so $`\Pi_i`$ annihilates each $`\psi_{i,l}`$ (Claim J). Apply the third conclusion of [the trace-limit local clauses](grh_local_clauses_of_trace_limit.md), with the data of Step 12, $`N=\deg\Pi_i+1`$, and all polynomials equal to $`\Pi_i`$. Write $`\widetilde\rho_o`$ for the Step 12 constituent of index $`o`$ and $`a_o`$ for its coefficient. The coefficient condition holds because $`\sum_oa_o[X^l]\Pi_i\mathrm{tr}\widetilde\rho_o(g)=[X^l]\Pi_i(\mathrm{tr}\rho_i(g)-\sum_l\psi_{i,l}(g))=[X^l]\Pi_i\mathrm{tr}r(g)`$, by (10.1). Hence $`\Pi_i`$ annihilates $`r`$ at $`(A,s)`$ for $`i=0,1`$.

The roots $`h_{0,l}(w)`$ of $`R_0(w)`$ and $`h_{1,l'}(w)`$ of $`R_1(w)`$ are pairwise different by Claim A. So $`R_0(w)`$ and $`R_1(w)`$ are coprime, and $`aR_0(w)+bR_1(w)=1`$ for some $`a,b\in\mathbb C[X]`$. Then $`\iota Q=\Pi_0\,\iota a+\Pi_1\,\iota b`$ annihilates $`r`$ at $`(A,s)`$ by Claim J. This is assertion 3, which completes the proof. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/SphericalAllRanks.lean#L16-L88)

```lean
/-- For E with Weil data, every eigenform f on the definite U(n) has an attached ℓ-adic
representation. If K_w fixes f, each attached one is unramified or crystalline at w, with
the jumps of f's weight, and any Hecke polynomial there kills geometric Frobenius.

Known result: Galois representations attached to forms on definite unitary groups. -/
lemma sphericalCompat_std {ℓ E n} [ThePrime ℓ] [PadicIso ℓ] [Field E] [EmbeddedNumberField E]
  [CMType E]
  [Fintype n] [Nonempty n] [WeilData E] w : SphericalCompat E n (card n) w := fun P κ f hf h ↦ by
  let t := card n + 1
  -- two unramified characters of U(1) with different values at every split place (Kronecker)
  let c (i : Fin 2) u : ℤ := -torsionOrder E * ((-κ.2 u).toNat + ite (u = ofNonempty) i.1 0)
  choose μ hμ using (exists_hasWeight_of_prod_eq_one (S := ∅) (e := c ·) (by tauto)
    (by simp_all [c, _root_.zpow_mul, ← map_pow, _root_.pow_torsionOrder_eq_one]))
  have e {i} u : c i u ≤ κ.2 u := by simp [c]; grw [← (torsionOrder_pos E).nat_succ_le]; lia
  let θ i (l : Fin t) := (hμ i).toAlgebraic (card n + t) (t - l)
  have X₀ {l l' w} (_ : w.IsSplit) : heckeCoeff (θ 0 l).1.1 ∅ w ≠ heckeCoeff (θ 1 l').1.1 ∅ w :=
    fun e ↦ by
    choose n _ γ a k using ((hμ 0).mul (hμ 1).inv).exists_pow_eq_prod (divStar (locFullIdele w _))
      (Unitary.coe_mul_star_self 1)
    rcases a w, congrArg (w.valuation E) ((Φ _).injective (by simpa [c, mul_add] using (k.symm.trans
      congr($(div_eq_one.2
      (Circle.ext (by simpa [θ, heckeCoeff, HasWeight.toAlgebraic, HeckeChar.finPart, abs_of_nonneg,
      Real.sqrt_eq_zero'] using! congr($e / ‖$e‖)))).1 ^ n))) : γ.1 ^ _ = 1)
    simp_all [coe_divStar, locFullIdele, ← map_inv, NeZero.ne]
  have N := (eventually_mostFrobenii h.2 fun y ↦ (· y.prime_q)).and (.all fun i ↦
    ((hμ i).toAlgebraic t t).eventually_avatar_frob.and (.all (eventually_avatar_frob <| θ i ·)))
  let R i w := ∏ l, (X - C (heckeCoeff (θ i l).1.1 ∅ w))
  choose! F hF o h' Q q e' using fun {i} ↦ exists_theta_lift_heckePoly (hμ i) e rfl ⟨f,
    hf⟩ h.1 t.le_refl
  choose H σ s using
    (sphericalCompat_of_odd (by grind) w hF ⟨@o ·, by peel h.2 using q this.1 this⟩ |>.symm)
  let ρ i := twistByChar ((hμ i).toAlgebraic t t).avatar (σ i)
  have c i : Attached (P * R i) (ρ i) := (s i).imp (fun _ ↦ .of_coeHom_comp (.smul (by fun_prop) (by
    fun_prop))) (.imp (·.twist _) (.imp_right (· · · |>.mp <| N.mono fun y ⟨⟨_, p⟩, a⟩ ↦ by simp [R,
    θ, ← e' p.1 p, ρ, Units.smul_def, charpoly_smul_coeff, ← (a i).1, ← mul_sub, ((q p.1
    p).isMonicOfDegree o).1, mul_comm (ιℓ _), norm_eq_one_of_continuous, continuous_avatar])))
  have K {g} i := (ρ i g).1.trace_eq_neg_charpoly_coeff ▸ (((c i).tendsto_charpoly_coeff ..).neg.sub
    (tendsto_mostFrobeniiAt fun g ↦ ∑ l, ((θ i l).avatar g).1)).congr' (mem_inf_of_left (N.mono
    fun y a ↦ ((a.1.2.isMonicOfDegree h.1).rec fun d m ↦ by simp [R, a, by
    simpa [↓prod_X_sub_C_nextCoeff, nextCoeff, m.natDegree_mul, d, monic_prod_X_sub_C] using
      m.nextCoeff_mul (q := R i y.w) (monic_prod_X_sub_C ..)] :
    _ = -ιℓ ((P y.w).coeff (card n - 1)))))
  refine ⟨(IsTraceNondeg.exists_cancel_chars (by simp) (c · |>.2.1) (fun _ _ ↦ DFunLike.ne_iff.2
    (dense_of_mostFrobenii (N.mono fun y a e ↦ X₀ a.1.1 (by simpa [a] using congr($e.1)))).nonempty)
    fun _ _ ↦ eq_add_of_sub_eq (tendsto_nhds_unique (K _) (K 0))).imp fun r ⟨nr, hr⟩ ↦
    ⟨nr.continuous_of_trace (.congr (by cases c 0; fun_prop) hr), nr, .id, ((c 0).2.2.2 · · |>.mp <|
    N.mono fun y a b ↦ forall_eq.2 (norm_coeff_le_of_mul_monic (monic_prod_X_sub_C ..) (by
    simpa [sub_mul, charpoly_eq_mul_of_trace_pow_add _ _ _ (by simpa [sub_eq_iff_eq_add] using hr <|
      y.frob ^ ·), a, R, Polynomial.map_prod] using b)))⟩, fun r b x A hA ↦ ?_⟩
  have U i g := (r g).1.trace_eq_neg_charpoly_coeff ▸ tendsto_nhds_unique
    (b.tendsto_charpoly_coeff ..).neg (K i)
  choose T J H using (H · (s _) (h' x) A hA)
  choose x y G using fun {i a l} ↦ (avatarCompatAt_of_stablyUnram _).sphericalClause_of_unramified
    ((hμ i).charUnramifiedAt_toAlgebraic rfl rfl a l) hA
  choose _ u v z using (local_clauses_twist A (r' := ρ ·) fun _ ↦ rfl)
  choose Y Z K using fun i ↦ local_clauses_of_trace_limit (J := jumps κ (card n)) b.1 b.2.1 Eq (pure
    ()) (fun _ ↦ Option.elim' 1 (-1)) (fun _ ↦ (fun j ↦ Option.elim' (jumps κ (card n) + ∑ l, j l)
    j) _) (fun _ ↦ Option.elim' ⟨ρ i⟩ (⟨(GeneralLinearGroup.scalar _).comp <| θ i · |>.avatar⟩))
    (fun _ ↦ (·.rec (c i).1 fun _ ↦ .of_coeHom_comp <| .matrix_diagonal (by
    simp +instances; fun_prop))) (fun _ ↦ (·.rec (u i (T i) x) fun _ ↦ x)) (fun _ ↦ Option.rec (by
    convert! v _ (J i) y
    simp [jumps, HasWeight.toAlgebraic, IsHeckeOfType.toAlgebraic, sum_ite, e, ← range_val,
      ← sum_multiset_singleton, ← Multiset.coe_mapAddMonoidHom, sum_range, Fin.sum_univ_add]
    apply congrArg₂ _ (by clear * -; grind); split
    exacts [by ring, sum_equiv Fin.revPerm _ _ (by simp +arith)]) fun _ ↦ y) (.inl inferInstance)
    (by simp +instances [tendstoUniformly_iff, U i])
    (by simp +contextual [eq_comm, Multiset.count_sum'])
  use Y 0, Z 0, fun hw P p s hs ↦ ?_
  have K i c := (K i .refl (fun _ o ↦ ⟨.refl, o.rec (z i ((H i _ _ (q p.1 p) s hs).of_dvd (by
    erw [← e' p.1 p, Polynomial.comp, eval₂_map, scaleRoots_eval₂_mul]; simp [Polynomial.map]))
    (G s hs)) fun l ↦ (G s hs).of_dvd (by simp [dvd_iff_isRoot, R, θ, eval_map, eval₂_finsetProd,
       prod_eq_zero (mem_univ l)])⟩) (by simp +instances [tendstoUniformly_iff, U i, mul_sub,
       mul_sum])).of_dvd (Polynomial.map_dvd ιℓ.toRingHom (dvd_mul_right (P * R i w) c))
  have ⟨a, b, e⟩ : IsCoprime (R ..) (R ..) := .prod_left fun _ _ ↦ .prod_right fun _ _ ↦
    pairwise_coprime_X_sub_C (fun _ _ ↦ id) (X₀ hw)
  rw [← mul_one P, ← e, mul_add]
  clear * - K
  grind [PolyKillsAt, IsKilledBy, eval₂_add, Polynomial.map_add, K 0 a, K 1 b]
```
