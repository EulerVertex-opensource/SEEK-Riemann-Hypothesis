---
type: lemma
title: "Local–global compatibility for an Iwahori eigencharacter at a split place"
status: draft
source:
  kind: note
depends_on: [grh_exists_frob_inv_eq_local_artin, grh_char_pow_q_sub_one_eq_one, grh_index_pow_local_le, grh_is_unitary_local_form_rep, grh_exists_is_exponent, grh_has_hecke_poly_at_iff_local_form_rep, grh_partial_hecke_zero_eq_hecke_gl, grh_spherical_compat_std, grh_of_mem_cyclic_span, grh_is_good_at_iff, grh_exists_step_of_local_char, grh_exists_base_change_is_iwahori_eigen, grh_v_local_norm, grh_exists_local_norm_of_abelian_lift_artin_at, grh_artin_at_eq_of_local_artin_eq, grh_apply_eq_one_of_principal_unit, grh_local_artin_tame_symbol, grh_abelian_lift_artin_at_of_mem_closure, grh_norm_local_norm, grh_artin_map_loc_idele, grh_exists_local_artin_eq, grh_local_artin_adele_norm, grh_gap_eq_zero_of_eq_zero_on_spherical, grh_gap_apply_partial_hecke, lib_spherical_hecke_algebra_commutative, grh_gap_exists_attached_descent, grh_gap_finite_form_translation_level_space, grh_linear_frob_apply]
uses_definitions: [lib_amax_bmax, lib_spherical_hecke_operators_gln, grh_weil_data, grh_embedded_number_field, grh_attached, grh_uniformizer_2, grh_local_artin, grh_is_finite_type_at, grh_has_jumps_at, grh_jumps, grh_poly_kills_at, grh_norm_abs_char, grh_hecke_poly_2, grh_step_field, grh_of_base, grh_stably_unram, grh_splitting_char, grh_linear_frob, grh_is_exponent, grh_hecke_gl, grh_idele_char, grh_is_step, grh_artin_at, grh_cm_over, grh_closure_place, grh_is_frob_2, grh_is_place_over_2, grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Attached.local_global_of_eigencharacter"
  module: "Lib.GaloisRep.LocalGlobal.EigencharCompatibility"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/EigencharCompatibility.lean"
  lines: "37-112"
  statement_hash: "8d7ca4fedd03"
  proof_hash: "51215e5d18f0"
---

## Statement

Let $`\ell`$ be a rational prime, put $`K=\overline{\mathbb Q}_\ell`$, and fix a field isomorphism $`\iota_\ell:\mathbb C\to K`$. Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ at each infinite place $`v`$. Let $`n`$ be a finite index set, put $`N=|n|`$, and let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$. Write $`E_w`$ for the completion, $`q_w`$ for the residue-field cardinality, and $`\varpi_w`$ for the chosen uniformizer. Normalize $`\mathrm{ord}_w`$ by $`\mathrm{ord}_w(\varpi_w)=1`$ and set $`|z|_w=q_w^{-\mathrm{ord}_w(z)}`$ for $`z\in E_w^\times`$.

Fix a weight $`\kappa=(\kappa_1,\kappa_2)`$, where $`\kappa_1(v,h)\in\mathbb N`$ for every infinite place $`v`$ and $`h\in\mathbb N`$, and $`\kappa_2(v)\in\mathbb Z`$. Let $`P`$ assign a polynomial in $`\mathbb C[X]`$ to every finite place of $`E`$. Let $`f`$ be a form of weight $`\kappa`$ on the standard definite unitary space with Hermitian matrix and adelic point both equal to the identity. For $`0\le i< N`$ let $`\xi_i:E_w^\times\to\mathbb C^\times`$ be multiplicative characters. Assume that $`f`$ is a nonzero pro-$`p`$ Iwahori eigenvector in the local right-translation representation $`\pi_w`$ of $`\mathrm{GL}_N(E_w)`$ on these forms. More precisely, $`f`$ is fixed by the subgroup $`I_1`$ whose reduction is upper unitriangular, and for every $`t=(t_i)\in(E_w^\times)^N`$ with $`|t_i|_w\le |t_j|_w`$ whenever $`i\le j`$, averaging $`\pi_w(\mathrm{diag}(t))f`$ over $`I_1`$ gives $`\bigl(\prod_{i=0}^{N-1}\xi_i(t_i)|t_i|_w^{N-1-i}\bigr)f`$.

Assume now that $`n`$ is nonempty and that $`E`$ is equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. It consists of the hypothesis that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), that is, contains a primitive $`5040`$th root of unity, a [splitting character](../definitions/grh_splitting_char.md) $`\upsilon`$, an element $`j\in E`$, and a finite idele $`\alpha`$. The character $`\upsilon`$ is a continuous unitary idele character trivial on $`E^\times`$, satisfies $`\upsilon(\bar a)=\upsilon(a)^{-1}`$, equals $`\prod_v a_v/|a_v|`$ when the finite component of $`a`$ is an integral idele unit, and takes value $`-1`$ on the idele supported at the chosen uniformizer of each conjugation-fixed finite place. The element $`j`$ satisfies $`\bar j=-j`$, $`\mathrm{Im}\Phi_v(j)>0`$ at every infinite place, and $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$. For every finite place $`b`$, $`\mathrm{ord}_b((j\alpha\bar\alpha)_b)`$ is the negative of the multiplicity of $`b`$ in the different of $`E/\mathbb Q`$.

Fix an embedding of $`E`$ in a fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, a homomorphism $`r:\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_n(K)`$, and a valuation subring $`A`$ of $`\Omega`$. Suppose that $`f`$ is an eigenform for $`P`$, meaning that at all but finitely many finite places of prime residue-field cardinality it is spherical at a split place and has spherical Hecke polynomial $`P`$ there. Suppose that $`r`$ is attached to $`P`$ with comparison map the identity. This means that $`r`$ is continuous, the trace pairing on the $`K`$-span of its image is nondegenerate, and the following coefficientwise approximation holds. For each $`\eta>0`$, every nonempty open subset of $`\mathrm{Gal}(\Omega/E)`$ contains a nonempty open subset $`O`$ such that, for all but finitely many places $`b`$ of prime residue-field cardinality, every geometric Frobenius $`g\in O`$ at any place of $`\Omega`$ over $`b`$ has characteristic polynomial differing from $`\iota_\ell P(b)`$ by at most $`\eta`$ in the $`\ell`$-adic norm of each coefficient. Assume also that $`i\mapsto |\xi_i(\varpi_w)|`$ is nonincreasing and that $`A`$ lies over $`w`$, meaning that its maximal ideal contracts to $`w`$ in $`\mathcal O_E`$.

Let $`D_A`$ be the decomposition group of $`A`$ in $`\mathrm{Gal}(\Omega/E)`$, and write $`[s]`$ for the class of $`s\in D_A`$ in its topological abelianization. For every $`s\in D_A`$, $`x\in E_w^\times`$, and $`k\in\mathbb N`$ including $`0`$, suppose that $`s^{-1}`$ induces $`a\mapsto a^{q_w^k}`$ on the residue field of $`A`$, that $`\mathrm{Art}_{A,w}(x)=[s]`$ for the local Artin map into that abelianization, and that $`\mathrm{ord}_w(x)=k`$. Then all three of the following hold.

1. The representation $`r`$ is of finite type at $`A`$. If $`\ell`$ is a unit in $`A`$, then $`r`$ is trivial on inertia elements in some neighborhood of the identity. For every $`\ell`$-adic place embedding inducing $`A`$, the restriction $`\rho=r|_{D_A}`$ on $`T=K^n`$ is potentially crystalline. Here a place embedding consists of an embedding $`e:\Omega\to K`$ pulling back the valuation ring to $`A`$, with an equivariant open embedding $`J:D_A\to\mathrm{Gal}(K/\mathbb Q_\ell)`$ onto the subgroup fixing $`e(E)`$ pointwise.

2. The representation has the jumps of $`\kappa`$ in rank $`N`$ at $`A`$. Explicitly, for every such place embedding $`(e,J)`$, every $`g\in\mathrm{Gal}(K/\mathbb Q_\ell)`$, and each integer $`b`$, the Hodge–Tate jump multiplicity at $`b`$ for $`\rho`$ and the coefficient embedding $`K\xrightarrow{g}K\hookrightarrow\mathbb C_\ell`$ is the multiplicity of $`b`$ in the following multiset. For $`\sigma=\iota_\ell^{-1}\circ g^{-1}\circ e|_E`$, let $`v`$ be the infinite place of $`\sigma`$ and put $`u_i=\kappa_2(v)+\sum_{i< h< N}\kappa_1(v,h)+N-1-i`$ for $`0\le i< N`$. The multiset has one entry for each such $`i`$, equal to $`N-1-u_i`$ if $`\sigma=\Phi_v`$ and to $`u_i`$ otherwise.

3. The polynomial

   $`\displaystyle Q_x(X)=\prod_{i=0}^{N-1}\bigl(X-\iota_\ell(\xi_i(x))\bigr)`$

   [annihilates](../definitions/grh_poly_kills_at.md) $`r`$ at $`(A,s)`$ in the following sense. If $`\ell`$ is a unit in $`A`$, then $`Q_x(r(s))=0`$. For every place embedding $`(e,J)`$ as above and every $`m\in\mathbb N`$ for which $`J(s)^{-1}`$ acts by the $`\ell^m`$-power map on the residue field of $`K`$, the representation $`\rho`$ is potentially crystalline and $`Q_x`$ annihilates $`\beta_{s,m}`$ on $`B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}T`$, with coefficients acting on the $`T`$ factor. The period ring $`B_{\mathrm{cris}}`$ here is [Colmez's period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$. The operator $`\beta_{s,m}`$ is the [linear Frobenius](../definitions/grh_linear_frob.md), the chosen $`B_{\mathrm{cris}}`$-linear endomorphism agreeing on the potentially crystalline periods with the tensor action of $`\varphi^m J(s)`$ and $`\rho(s)`$, with an arbitrary value if no such endomorphism exists.

## Proof

First suppose $`k>0`$. Put $`q=q_w`$ and write $`F`$ for the homomorphism
```math
F(z)=(|z|_w,(\xi_i(z))_{0\le i< N})
```
from $`E_w^\times`$ to $`\mathbb C^\times\times(\mathbb C^\times)^N`$, with the absolute value viewed as a positive complex number. By [triviality of the norm and Iwahori eigencharacters on residue-order powers](grh_char_pow_q_sub_one_eq_one.md), $`F(z^{q-1})=1`$ for every $`z`$ of order zero. In particular, the character values on $`x/\varpi_w^k`$ have absolute value $`1`$, so $`|\xi_i(x)|=|\xi_i(\varpi_w)|^k`$. Thus the character values at $`x`$ are nonincreasing in absolute value. We prove the positive-degree assertion by strong induction, allowing the field, forms, place, and positive degree to vary and using the ordering at $`x`$ as the hypothesis of the induction.

Let $`D=F^{-1}(\langle F(x)\rangle)`$, where the cyclic subgroup includes all integer powers. For any $`z\in E_w^\times`$, set $`d=\mathrm{ord}_w(z)`$. Then $`z^kx^{-d}`$ has order zero. Applying the preceding identity to it gives
```math
F(z^{k(q-1)})=F(x)^{d(q-1)}.
```
Hence $`D`$ contains every $`k(q-1)`$st power. Since $`q>1`$ and $`k>0`$, [finiteness of the index of local powers](grh_index_pow_local_le.md) implies that the subgroup of these powers has finite index. Thus $`M=[E_w^\times:D]`$ is a positive finite integer, and we induct on $`M`$.

If $`M=1`$, then $`F(\varpi_w)=F(x)^a`$ for some $`a\in\mathbb Z`$. The absolute-value component gives $`q^{-1}=q^{-ka}`$, so $`ka=1`$ and $`k=1`$. For any local unit $`z`$ of order zero we likewise have $`F(z)=F(x)^b`$ for some $`b\in\mathbb Z`$. The first component gives $`1=q^{-b}`$, so $`b=0`$. Consequently every $`\xi_i`$ is trivial on the local integer units. Also $`x`$ is a uniformizer, and $`i\mapsto |\xi_i(x)|`$ has the required ordering.

We construct a spherical form with roots $`\xi_i(x)`$ in its Hecke polynomial. Put $`K_w^0=\mathrm{GL}_N(\mathcal O_{E_w})`$ and let $`e_0`$ be the averaging operator over $`K_w^0`$. By [unitarity of the local representation](grh_is_unitary_local_form_rep.md), $`\pi_w`$ has a positive-definite invariant sesquilinear form $`B`$, conjugate-linear in its first variable. The representation $`\pi_w`$ is smooth because each algebraic modular form has an open right stabilizer in the finite adelic unitary group $`G_f`$, whose preimage under the continuous embedding $`\iota_w:\mathrm{GL}_N(E_w)\to G_f`$ at $`\{w,\bar w\}`$ is an open subgroup fixing the form. To see that the $`I_1`$-fixed vectors in the cyclic span of $`f`$ form a finite-dimensional space, let $`H_f\le G_f`$ be the open right stabilizer of $`f`$. Replacing the $`w`$- and $`\bar w`$-components of an element of $`G_f`$ by $`1`$ defines a continuous homomorphism $`\phi:G_f\to G_f`$, so $`H'=\phi^{-1}(H_f)`$ is open in $`G_f`$; intersecting $`H'`$ with the open subgroup of elements whose $`w`$-component (under the chosen numbering of $`n`$) lies in $`I_1`$ gives an open subgroup $`K\le G_f`$. Any $`k\in K`$ factors as $`k=\phi(k)\iota_w(k_w)`$ with $`k_w\in I_1`$. Because $`\phi(k)`$ is trivial at $`\{w,\bar w\}`$, it commutes with the image of $`\iota_w`$, and because $`\phi(k)\in H_f`$ fixes $`f`$, it fixes every $`\pi_w`$-translate of $`f`$ and hence the entire cyclic span of $`f`$. Every $`I_1`$-fixed form in the cyclic span of $`f`$ is therefore also fixed by $`\iota_w(k_w)`$ and hence by $`k`$, so this space is a subspace of the level-$`K`$ forms. By [finite-dimensionality of algebraic modular forms of fixed level and character](grh_gap_finite_form_translation_level_space.md) (with trivial character), the space of level-$`K`$ forms is finite-dimensional, and hence so is the space of $`I_1`$-fixed vectors in the cyclic span of $`f`$. Apply [the existence of an exponent functional for an Iwahori eigenvector](grh_exists_is_exponent.md) to $`f`$ in its own cyclic span to obtain a vector $`a`$ in that span with $`B(a,a)\ne0`$ such that $`L=B(a,-)`$ is an [exponent](../definitions/grh_is_exponent.md) for the same torus character. In particular it obeys the defining functional identity on the dominant torus. Set $`a_0=e_0a`$. It is spherical and belongs to the cyclic span since the averaging operator takes values in fixed vectors and preserves the cyclic span. For any spherical vector $`v`$, self-adjointness of the average and $`e_0v=v`$ give $`B(a_0,v)=L(v)`$. If $`a_0=0`$, the exponent $`L`$ vanishes on all spherical vectors. Since the $`\xi_i`$ are trivial on integer units and ordered in absolute value at the uniformizer $`x`$, the [vanishing criterion for exponents that vanish on spherical vectors](grh_gap_eq_zero_of_eq_zero_on_spherical.md) then gives $`L(a)=0`$, a contradiction. Thus $`a_0\ne0`$, and [preservation of the Hecke polynomial system under local translates](grh_of_mem_cyclic_span.md) makes it an eigenform for $`P`$.

For each $`j\in\mathbb N`$ write $`T_j`$ for the [local Hecke endomorphism](../definitions/grh_hecke_gl.md) of $`\pi_w`$ associated with the indicator of the set $`D_j=\{g\in\mathrm{GL}_N(E_w): g\text{ and }\varpi_w g^{-1}\text{ are integral and }\mathrm{ord}_w(\det g)=j\}`$. For $`j\le N`$, $`D_j`$ is the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) $`K_w^0\varpi^{(j)}K_w^0`$ with $`j`$ uniformizer entries and $`N-j`$ unit entries; for $`j>N`$, since the elementary divisors have exponents in $`\{0,1\}`$ summing to $`j`$, $`D_j`$ is empty and hence $`T_j=0`$. Write $`e_j(\xi(x))`$ for the elementary symmetric function of degree $`j`$ in the list $`(\xi_i(x))_{i=0}^{N-1}`$, with $`e_0(\xi(x))=1`$ and $`e_j(\xi(x))=0`$ for $`j>N`$. By the [action of partial Hecke operators on exponents](grh_gap_apply_partial_hecke.md), with first index zero, and since [the partial Hecke operator at zero is the full Hecke operator](grh_partial_hecke_zero_eq_hecke_gl.md), for every spherical $`v`$ one has
```math
L(T_jv)=t_j L(v),\qquad t_j=q^{-\binom j2}e_j(\xi(x)).
```
On the spherical subspace the operator $`T_j`$ preserves that subspace, and its adjoint $`S_j`$ is the Hecke operator of the inverse indicator, by bi-invariance of the basic double coset indicator, preservation of fixed vectors by Hecke operators of bi-invariant functions, and the adjoint formula for such Hecke operators. The two operators commute there by [commutativity of Hecke operators of bi-invariant functions](../library/satake_spherical_functions/assets/lib_spherical_hecke_algebra_commutative.md). Thus
```math
B(S_ja_0,v)=B(a_0,T_jv)=t_j B(a_0,v)
```
for every spherical $`v`$. Positive definiteness on the spherical subspace gives $`S_ja_0=\overline{t_j}a_0`$. With $`U=T_j-t_jI`$, the adjoint $`U^*=S_j-\overline{t_j}I`$ commutes with $`U`$ and kills $`a_0`$. It follows that $`B(Ua_0,Ua_0)=B(a_0,U^*Ua_0)=0`$, so $`T_ja_0=t_ja_0`$.

By [the description of Hecke polynomials in the local representation](grh_has_hecke_poly_at_iff_local_form_rep.md), the spherical Hecke polynomial of $`a_0`$ at $`w`$ is
```math
\sum_{j=0}^N(-1)^j q^{\binom j2}t_jX^{N-j}=\prod_{i=0}^{N-1}(X-\xi_i(x)).
```
The equality is the elementary symmetric expansion. Apply [spherical local–global compatibility](grh_spherical_compat_std.md) to $`a_0`$, the system $`P`$, the given attached $`r`$, and $`A`$ over $`w`$. It gives goodness and the asserted jumps at $`A`$. Goodness gives finite type, since [goodness is finite type plus the inertia condition](grh_is_good_at_iff.md). Since $`k=1`$, the hypothesis on $`s^{-1}`$ makes $`s`$ a geometric Frobenius of degree one. Spherical compatibility shows that the displayed Hecke polynomial mapped by $`\iota_\ell`$, which is $`Q_x`$, [annihilates](../definitions/grh_poly_kills_at.md) $`r`$ at $`(A,s)`$.

Suppose now that $`M>1`$. Choose a prime $`p\mid M`$. The character group of the finite abelian quotient $`E_w^\times/D`$ with values in $`\mathbb Q/\mathbb Z`$ has order $`M`$ by counting homomorphisms to $`\mathbb Q/\mathbb Z`$. It therefore has a character of order $`p`$ by Cauchy's theorem. Write $`\chi`$ for its pullback to $`E_w^\times`$, using additive notation for $`\mathbb Q/\mathbb Z`$. It is nonzero, $`p\chi=0`$, and $`\chi(z^{q-1})=0`$ for every $`z`$ of order zero because $`F(z^{q-1})=1`$. Also $`\chi(x)=0`$ since $`x\in D`$.

Apply [the existence of a prime-degree CM step realizing a local character](grh_exists_step_of_local_char.md) to $`\chi`$. It gives a continuous global character $`\nu:\mathrm{Gal}(\Omega/E)\to\mathbb Q/\mathbb Z`$, its step field $`L=\Omega^{\ker(\nu^+)}`$ for $`\nu^+(g)=\nu(g)+\nu(g^c)`$, and a split finite place $`u`$ of $`L`$ that is the unique place over $`w`$, with $`A`$ over $`u`$. For the [finite idele character](../definitions/grh_idele_char.md) $`\mu=\nu_{\mathbb A}`$, $`(L,\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$, with $`[L:E]=p`$. On the image $`\mathrm{Art}_w(z)`$ under the [local Artin homomorphism](../definitions/grh_artin_at.md) into the abelianization of $`\mathrm{Gal}(\Omega/E)`$, the abelianized character induced by $`\nu`$ has value $`0`$, and the one induced by $`\nu^+`$ has value $`\chi(z)`$, for every $`z\in E_w^\times`$.

The same existential conclusion of [the existence of a prime-degree CM step realizing a local character](grh_exists_step_of_local_char.md) directly supplies a Weil datum $`\mathcal W_L`$ on $`L`$ for the [CM type](../definitions/grh_cm_over.md) on $`L`$ compatible with that of $`E`$ (which chooses at each infinite place of $`L`$ the embedding restricting to the chosen embedding at the place of $`E`$ below it). We fix this Weil datum $`\mathcal W_L`$ and use it for both spherical compatibility over $`L`$ and the induction hypothesis over $`L`$.

By [the global Artin map on an idele supported at one place](grh_artin_map_loc_idele.md) and the identity for $`\nu`$, the finite idele character $`\mu`$ is trivial on the local ideles at $`w`$. The split-place and uniqueness conditions now allow [weak base change with norm pullback of Iwahori eigencharacters](grh_exists_base_change_is_iwahori_eigen.md) to give a weak base change $`f'`$ for $`\mu`$, an eigenform for a system $`P'`$ of weight $`\kappa^{\mathrm{bc}}`$, and a pro-$`p_u`$ Iwahori eigencharacter at $`u`$ (where $`p_u`$ is the residue characteristic at $`u`$) with factors $`\xi'_i=\xi_i\circ\mathcal N`$, where $`\mathcal N:L_u^\times\to E_w^\times`$ is the local norm. The weight $`\kappa^{\mathrm{bc}}`$ pulls back both components of $`\kappa`$ along restriction of infinite places. The existence part of [spherical local–global compatibility](grh_spherical_compat_std.md) at $`u`$ gives an attached representation $`r'`$ for $`P'`$. This use of the existence part requires only that $`f'`$ be an eigenform on the standard space.

Since [the local Artin symbol at a place](grh_artin_at_eq_of_local_artin_eq.md) over $`w`$ determines $`\mathrm{Art}_w`$, $`\mathrm{Art}_w(x)`$ is the class of $`s`$ in the topological abelianization of $`\mathrm{Gal}(\Omega/E)`$. The identities for $`\nu`$ and $`\nu^+`$, together with $`\chi(x)=0`$, give $`s\in\ker\nu\cap\ker\nu^+`$. In particular $`s`$ fixes $`L`$. Denote by $`s_L`$ the corresponding element of the decomposition group at $`A`$ in $`\mathrm{Gal}(\Omega/L)`$. The vanishing of $`\nu^+`$ on $`\mathrm{Art}_w(x)`$ also gives a norm preimage $`y_0\in L_u^\times`$ of $`x`$ by [local norm membership from triviality under the Artin character](grh_exists_local_norm_of_abelian_lift_artin_at.md), applied to the field fixed by $`\ker\nu^+`$. If $`d=f(u/w)`$ is the residue degree, then $`q_u=q_w^d`$, and [the valuation of the local norm](grh_v_local_norm.md) gives $`k=d\mathrm{ord}_u(y_0)`$. Consequently $`m=k/d`$ is a positive integer, and $`s_L^{-1}`$ acts on the residue field of $`A`$ by the $`q_u^m`$-power map. By [realizing inverse Frobenius powers at a prescribed valuation](grh_exists_local_artin_eq.md) at $`u`$, there is a $`y\in L_u^\times`$ with $`\mathrm{ord}_u(y)=m`$ and $`\mathrm{Art}_{A,u}(y)=[s_L]`$.

[Norm compatibility of local Artin symbols](grh_local_artin_adele_norm.md) gives $`\mathrm{Art}_{A,w}(\mathcal N y)=[s]`$. Thus $`z=x/(\mathcal N y)`$ has trivial local Artin class and order zero. To see that $`z`$ is a principal unit, choose a uniformizer $`\varpi'`$ in $`E`$ at $`w`$, using the existence of uniformizers and the uniformizer criterion, and choose a $`(q-1)`$st root of $`\varpi'`$ in $`\Omega^\times`$. Apply [the tame symbol formula for the local Artin map](grh_local_artin_tame_symbol.md) with local unit $`z`$, the identity element of the decomposition group, and residue representative $`1`$. The identity fixes the root, so the congruence on the Galois side of the tame-symbol equivalence holds. It follows that $`z\equiv1`$ modulo the maximal ideal of $`E_w`$. By [triviality of Iwahori eigencharacters on principal units](grh_apply_eq_one_of_principal_unit.md), $`F(z)=1`$. In particular $`F(\mathcal N y)=F(x)`$ and $`\xi'_i(y)=\xi_i(x)`$ for every $`i`$. The ordering at $`y`$ and equality of the two polynomials follow.

To check strict descent of the induction parameter, define $`F_L`$ using the normalized absolute value at $`u`$ and the characters $`\xi'_i`$. Since [the local norm preserves absolute values](grh_norm_local_norm.md), $`F_L=F\circ\mathcal N`$. Since $`F_L(y)=F(x)`$, the subgroup $`F_L^{-1}(\langle F_L(y)\rangle)`$ is exactly $`\mathcal N^{-1}(D)`$. Therefore the norm induces an injection
```math
L_u^\times/\mathcal N^{-1}(D)\longrightarrow E_w^\times/D.
```
Its image lies in the kernel of the chosen nonzero character of $`E_w^\times/D`$. Indeed, because $`u`$ is the unique place of $`L`$ over $`w`$, the completion decomposition identifies $`L\otimes_E E_w`$ with $`L_u`$. For any $`z\in L_u^\times`$, density of $`L`$ in $`L_u`$ yields a sequence $`z_n\in L^\times`$ converging to $`z`$ in $`L_u`$. Under this identification the determinant norm commutes with base change to $`E_w`$, so the image of $`N_{L/E}(z_n)`$ in $`E_w^\times`$ equals $`\mathcal N(z_n)`$, which converges to $`\mathcal N(z)`$ by continuity of the local norm $`\mathcal N\colon L_u^\times\to E_w^\times`$. Thus every local norm $`\mathcal N(z)`$ lies in the closure of the global norms $`N_{L/E}(L^\times)`$ in $`E_w^\times`$. Since [the Artin character vanishes on limits of global norms](grh_abelian_lift_artin_at_of_mem_closure.md), its Artin image is killed by $`\nu^+`$, so it is killed by $`\chi`$. The quotient on the left therefore has strictly fewer than $`M`$ elements.

Apply the induction hypothesis to $`L,u,f',P',r',A,s_L,y,m`$. It gives finite type, the jumps of $`\kappa^{\mathrm{bc}}`$, and the polynomial-killing property for $`s_L`$ and $`Q_x`$. Apply [descent of attached representations along weak base change](grh_gap_exists_attached_descent.md) to the weak base change, the two eigenforms and the attached representations. Its finite-type and jump implications give the first two conclusions for $`r`$. Its polynomial implication applies to $`s`$ because $`s\in\ker\nu\cap\ker\nu^+`$, and sends the property for $`s_L`$ and $`Q_x`$ to the one for $`s`$ and the same polynomial. This completes the induction and proves the assertion for positive degrees.

Finally suppose $`k=0`$. Since [the local Artin symbol of a uniformizer is the class of an inverse Frobenius](grh_exists_frob_inv_eq_local_artin.md) and the chosen uniformizer has valuation one, there is a degree-one geometric Frobenius lift $`t\in D_A`$ with $`\mathrm{Art}_{A,w}(\varpi_w)=[t]`$. The positive-degree result for $`t,\varpi_w,1`$ gives finite type, the jumps, and that $`Q_{\varpi_w}`$ annihilates $`r`$ at $`(A,t)`$. For every positive integer $`a`$, powers of Frobenius elements and left cancellation for Frobenius elements show that $`(st^a)^{-1}=t^{-a}s^{-1}`$ induces the $`q_w^a`$-power map on the residue field. The local Artin class of $`x\varpi_w^a`$ is $`[st^a]`$, and $`\mathrm{ord}_w(x\varpi_w^a)=a`$ since $`\mathrm{ord}_w(x)=0`$ and $`\mathrm{ord}_w(\varpi_w)=1`$. The positive-degree result thus shows that $`Q_{x\varpi_w^a}`$ annihilates $`r`$ at $`(A,st^a)`$. If $`\alpha_i=\iota_\ell(\xi_i(x))`$ and $`b_i=\iota_\ell(\xi_i(\varpi_w))`$, the roots of this last polynomial are $`\alpha_i b_i^a`$, and every $`b_i`$ is nonzero.

We record the algebraic root-shifting lemma needed for both evaluations below. Let $`R_0`$ be a ring with a unital ring homomorphism $`K\to R_0`$, let $`S,U\in R_0`$ centralize the image of $`K`$, and let $`\alpha_i,b_i\in K`$ ($`0\le i< N`$) with $`b_i\ne 0`$ for all $`i`$. Suppose $`q(U)=0`$, where $`q(X)=\prod_{i=0}^{N-1}(X-b_i)\in K[X]`$, and suppose $`\prod_{i=0}^{N-1}(SU^a-\alpha_i b_i^a)=0`$ for every integer $`a\ge 1`$. We claim that $`\prod_{i=0}^{N-1}(S-\alpha_i)=0`$. Indeed, let $`Z\subseteq R_0`$ be the centralizer of the image of $`K`$, viewed as a $`K`$-algebra containing $`S`$ and $`U`$. Put $`B=K[X]/(q)`$ and let $`x\in B`$ be the image of $`X`$. Since $`q`$ is monic, $`B`$ is finite-dimensional over $`K`$, and since $`q(0)=(-1)^N\prod_i b_i\ne 0`$, the element $`x`$ is invertible in $`B`$. Hence $`B^{\otimes N}`$ is a finite-dimensional $`K`$-algebra and $`y=x\otimes\cdots\otimes x`$ is invertible in $`B^{\otimes N}`$. By finite-dimensionality, $`y`$ satisfies a nontrivial polynomial relation over $`K`$; factoring out the highest power of $`y`$ using invertibility gives a polynomial $`p(X)=\sum_{a=0}^d c_a X^a\in K[X]`$ with $`c_0\ne 0`$ and $`p(y)=0`$ in $`B^{\otimes N}`$. For each $`i`$, because $`q(U)=0`$ and $`q(b_i)=0`$, the $`K`$-algebra homomorphism $`K[X]\to Z\times K`$, $`X\mapsto(U,b_i)`$, factors through $`B`$; composing with the $`K`$-linear map $`(z,c)\mapsto Sz-\alpha_i c`$ yields a $`K`$-linear map $`\phi_i\colon B\to Z`$ with $`\phi_i(x^a)=SU^a-\alpha_i b_i^a`$ for every $`a\ge 0`$. The $`K`$-multilinear map $`(v_0,\ldots,v_{N-1})\mapsto\phi_0(v_0)\cdots\phi_{N-1}(v_{N-1})`$ induces a $`K`$-linear map $`\Phi\colon B^{\otimes N}\to Z`$ satisfying $`\Phi(x^a\otimes\cdots\otimes x^a)=\prod_{i=0}^{N-1}(SU^a-\alpha_i b_i^a)`$ for all $`a\ge 0`$. Applying $`\Phi`$ to $`p(y)=0`$ makes every $`a\ge 1`$ term vanish by hypothesis, leaving $`c_0\prod_{i=0}^{N-1}(S-\alpha_i)=0`$. Dividing by $`c_0\in K^\times`$ gives $`\prod_{i=0}^{N-1}(S-\alpha_i)=0`$.

If $`\ell`$ is a unit in $`A`$, apply this root-shifting lemma in the matrix ring over $`K`$ with $`S=r(s)`$ and $`U=r(t)`$. These matrices centralize scalar coefficients. The degree-one assertion says that $`\prod_i(X-b_i)`$ vanishes at $`U`$, and the assertions for $`st^a`$ say that $`\prod_i(X-\alpha_i b_i^a)`$ vanishes at $`SU^a`$ for every $`a>0`$. The lemma therefore gives $`Q_x(S)=0`$.

For the period-ring assertion, fix an arbitrary place embedding $`(e,J)`$ inducing $`A`$ and a Weil pair $`(J(s),m_0)`$ as in the statement. Finite type gives potential crystallinity for $`\rho`$ with this place embedding. The valuation of $`\ell`$ at $`A`$ is less than $`1`$ by the valuation of $`\ell`$ in the pulled-back $`\ell`$-adic valuation ring; hence $`\ell`$ belongs to $`w`$ by the criterion for valuation below one of natural numbers. Write $`q_w=\ell^f`$, using the residue-field cardinality criterion. Since $`t`$ is geometric Frobenius of degree one at $`w`$, the equivalence of residue-field power actions under an $`\ell`$-adic embedding gives the Weil pair $`(J(t),f)`$. Take $`S=\beta_{s,m_0}`$ and $`U=\beta_{t,f}`$ on $`V=B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}K^n`$, and write $`G_\ell^{\mathrm{loc}}=\mathrm{Gal}(K/\mathbb Q_\ell)`$ for the codomain of $`J`$. Put $`L_g=J(g)\otimes\rho(g)`$ and $`A_{h,m}=(\varphi^m\circ J(h))\otimes\rho(h)`$ on $`V`$. By [the linear Frobenius agrees with the semilinear Frobenius on potentially crystalline periods](grh_linear_frob_apply.md), for any Weil pair $`(J(h),m)`$ we have $`\beta_{h,m}(d)=A_{h,m}(d)`$ for every $`d\in D_{\mathrm{pcris}}(\rho)`$. For any $`c\in K`$, let $`M_c=\mathrm{id}_{B_{\mathrm{cris}}}\otimes(c\cdot\mathrm{id}_{K^n})\in\mathrm{End}_{B_{\mathrm{cris}}}(V)`$ be multiplication by $`c`$ on the second tensor factor. Because $`\rho`$ is $`K`$-linear, $`M_c`$ commutes with $`L_g`$ for all $`g\in D_A`$ and with $`A_{h,m}`$ for all $`h,m`$; in particular $`M_c`$ preserves $`D_{\mathrm{pcris}}(\rho)`$, and for every $`d\in D_{\mathrm{pcris}}(\rho)`$ we have $`\beta_{h,m}(M_c(d))=A_{h,m}(M_c(d))=M_c(A_{h,m}(d))=M_c(\beta_{h,m}(d))`$. Since both $`\beta_{h,m}\circ M_c`$ and $`M_c\circ\beta_{h,m}`$ are $`B_{\mathrm{cris}}`$-linear and $`D_{\mathrm{pcris}}(\rho)`$ spans $`V`$ over $`B_{\mathrm{cris}}`$ by potential crystallinity, they agree on all of $`V`$. Applying this to $`(s,m_0)`$ and $`(t,f)`$ shows that both $`S`$ and $`U`$ centralize the coefficient map $`c\mapsto M_c`$. The polynomial with roots $`b_i`$ annihilates $`U`$ by the result for $`t`$. For each integer $`a\ge 1`$, since $`J(s)^{-1}`$ and $`J(t)^{-1}`$ stabilize the valuation ring of $`\overline{\mathbb Q}_\ell`$ and act on its residue field as the $`\ell^{m_0}`$- and $`\ell^f`$-power maps, $`J(st^a)^{-1}=(J(t)^{-1})^a J(s)^{-1}`$ stabilizes the valuation ring and acts on its residue field as the $`\ell^{m_0+af}`$-power map, so $`(J(st^a),m_0+af)`$ is a Weil pair. Because the Frobenius $`\varphi`$ commutes with the $`G_\ell^{\mathrm{loc}}`$-action on $`B_{\mathrm{cris}}`$ and $`J,\rho`$ are homomorphisms, we have $`L_g\circ A_{h,m}=A_{h,m}\circ L_{h^{-1}gh}`$ for all $`g,h\in D_A`$ and $`A_{h_1,m_1}\circ A_{h_2,m_2}=A_{h_1h_2,m_1+m_2}`$. If $`d\in D_{\mathrm{pcris}}(\rho)`$ is fixed by $`L_{g'}`$ for all $`g'\in D_A`$ with $`J(g')`$ in a neighborhood $`W`$ of $`1`$ in $`G_\ell^{\mathrm{loc}}`$, then $`A_{h,m}(d)`$ is fixed by $`L_g`$ for all $`g\in D_A`$ with $`J(g)`$ in the neighborhood $`J(h)WJ(h)^{-1}`$ of $`1`$, so $`A_{h,m}`$ preserves $`D_{\mathrm{pcris}}(\rho)`$. By induction on $`a`$ using [the linear Frobenius agrees with the semilinear Frobenius on potentially crystalline periods](grh_linear_frob_apply.md), every $`d\in D_{\mathrm{pcris}}(\rho)`$ satisfies $`U^a(d)=A_{t^a,af}(d)\in D_{\mathrm{pcris}}(\rho)`$ and hence $`(SU^a)(d)=S(A_{t^a,af}(d))=A_{s,m_0}(A_{t^a,af}(d))=A_{st^a,m_0+af}(d)=\beta_{st^a,m_0+af}(d)`$. Since both $`SU^a`$ and $`\beta_{st^a,m_0+af}`$ are $`B_{\mathrm{cris}}`$-linear and $`D_{\mathrm{pcris}}(\rho)`$ spans $`V`$ over $`B_{\mathrm{cris}}`$, we conclude $`SU^a=\beta_{st^a,m_0+af}`$ on $`V`$. The result for $`st^a`$ therefore gives the polynomial with roots $`\alpha_i b_i^a`$ at $`SU^a`$ for every $`a>0`$. Applying the same lemma again, this time with the period-tensor coefficient map, gives $`Q_x(\beta_{s,m_0})=0`$. This proves the annihilation condition for every required place embedding and Weil pair, and completes the degree-zero case.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/EigencharCompatibility.lean#L37-L112)

```lean
/-- Let r be attached to an eigenform f (Weil data) with Iwahori eigencharacter ∏
ξ_i(t_i)|t_i|^{N−i} at split w, |ξ_1(ϖ)| ≥ … ≥ |ξ_N(ϖ)|. Above w, r has finite type and the
jumps of κ, and ∏(X − ιξ_i(x)) kills each s of degree k ≥ 0 with Artin preimage x of order
k.

Known result: Local-global compatibility at tame level, away from and at l. -/
lemma Attached.local_global_of_eigencharacter [Nonempty n] [WeilData E]
    [EmbeddedNumberField E] {r : GalRep ℓ E n} {A :
  ClosurePlace} (he : IsEigenform f.1 P) (hr : Attached P r) (hs : Antitone (‖ξ · (uniformizer
  w) |>.1‖)) (hA : IsPlaceOver A w) (s : decompGroup _ A) x (k : ℕ) (hQ : IsFrob A (w.q ^ k) s.1⁻¹)
  (hx : localArtin Gal(Ω/E) A w x = s) (hv : v x.1 = .exp (-k)) : IsFiniteTypeAt r A ∧
  HasJumpsAt r A (jumps κ (card n)) ∧ PolyKillsAt r A s.1 (∏ i, (X - C (ιℓ (ξ i x)))) := by
  wlog k₀ : 0 < k generalizing s x k
  · obtain ⟨⟨⟩, φ, hφ, e⟩ := not_lt.1 k₀,
      hA.exists_frob_inv_eq_localArtin (Γ := Gal(Ω/E)) (v_uniformizer w)
    have ⟨a, b, z⟩ := this _ _ 1 (by simpa) e (by simp) one_pos
    have G n h := (this (s * φ⁻¹ ^ n) (x * uniformizer w ^ n) n
      (by simpa using (hφ.pow n).mul_iff.2 hQ) (by simp_all) (by simp [*]) h).2.2
    use a, b, fun l ↦ eval₂_eq_zero_of_pos_pow ⟨_, by simp [commutes]⟩ ⟨_, by simp
                  [commutes]⟩ (z.1 l) (by simp) (by simpa using! G · · |>.1 l), @fun j d _ c ↦ ?_
    obtain ⟨⟨f, hf, -⟩, p⟩ := w.exists_q_eq_pow (hA.valuation_natCast_lt_one_iff.1
      (j.inducesPlace.1.1 ▸ valuation_comap_intQpBar_lt_one _)), a.2
    have W : IsWeilPair (j.toGp φ⁻¹) f := by simpa [IsWeilPair, j.isFrob_iff, ← hf]
    use p, eval₂_eq_zero_of_pos_pow ⟨_, forall_mem_range.2 (commute_coefEnd_linearFrob p c)⟩ ⟨_,
      forall_mem_range.2
      (commute_coefEnd_linearFrob p W)⟩ (z.2 W).2 (by simp) fun n h ↦ linearFrob_pow p W _ ▸
      linearFrob_mul p c (W.pow _) ▸ by simpa using! ((G n h).2 (c.mul (W.pow _))).2
  replace hs : Antitone (‖ξ · x |>.1‖) := fun i j c ↦ le_of_pow_le_pow_left₀ w.q_bounds.1.ne'
    (by simp) (by simpa [← norm_pow, by simpa [div_pow, div_eq_iff, ← pow_mul]
    using (H.char_pow_q_sub_one_eq_one (x / uniformizer w ^ k) (by simp [*]))] using
    pow_le_pow_left₀ (by simp) (hs c) _)
  let D := (zpowers (normAbsChar.prod (.pi ξ) x)).comap (normAbsChar.prod (.pi ξ))
  induction' m : D.index using Nat.strongRec with _ ih generalizing E k
  have := @finiteIndex_of_le _ _ _ D ⟨(@index_pow_local_le _ _ _ _ ⟨(mul_pos k₀
    w.q_bounds.1).ne'⟩ w).1⟩ fun _ ⟨y, t⟩ ↦ t ▸ ⟨-(v y.1).log * (w.q - 1), by simpa
    [mul_zpow, zpow_mul, ← zpow_natCast, inv_eq_iff_mul_eq_one] using (H.char_pow_q_sub_one_eq_one
        (x ^ (v y.1).log * y ^ k) (by rw [← exp_log (x := v _)] <;> simp [*, mul_comm]))⟩
  obtain G | ⟨p, hp, h⟩ := not_or_of_imp D.index.exists_prime_and_dvd
  · simp [D, hv, -zpow_neg, (zpow_right_strictMono₀ (by simp : (1 : ℂ) < w.q)).injective.eq_iff,
      eq_top_iff', mem_zpowers_iff, ← zpow_mul] at G
    cases Int.eq_one_of_dvd_one k.cast_nonneg ((G (uniformizer w)).imp (by simp +contextual))
    exact isUnitary_localFormRep |> fun b ↦ (H.exists_isExponent b self_mem_cyclicSpan).elim fun u
      ⟨h, o, l⟩ ↦ hasHeckePolyAt_iff_localFormRep.2 ⟨compactMean_mem_levelSpace u, fun
      j ↦ Multiset.esymm (List.ofFn (ξ · x |>.1)) j / w.q ^ j.choose 2,
      (Multiset.prod_X_sub_X_eq_sum_esymm (List.ofFn (ξ · x |>.1))).trans (by simp [heckePoly,
      mul_div_cancel₀, mul_assoc]), fun j ↦ sub_eq_zero.1 (Not.imp_symm (b.1 _) (by
      simp +contextual (maxDischargeDepth := 4) [-mem_levelSpace, (isBiInvariant_basicDoubleCoset
        j).heckeFun_adjoint _ _ b.2, IsBiInvariant, ↓(isBiInvariant_basicDoubleCoset
      j).heckeFun_adjoint _ (compactMean_mem_levelSpace u) b.2 (compactMean_mem_levelSpace u),
        IsBiInvariant.heckeFun_mem, compactMean_mem_levelSpace, b.compactMean_adjoint,
        ← (isBiInvariant_basicDoubleCoset j).heckeFun_comm, by
        simpa [partialHecke_zero_eq_heckeGL, -mem_levelSpace] using (l.apply_partialHecke (x := ·)
          hv · bot_le j)]))⟩ |> fun k ↦ ((sphericalCompat_std w (by simp) (he.of_mem_cyclicSpan (by
      simpa using compactMean_mem_cyclicSpan 1 h) fun c ↦ o (l.eq_zero_of_eq_zero_on_spherical hv
      (fun y ↦ (by simpa [·, eq_comm] using G y)) hs (by simp [c, ← compactMean_eq_self (H := Kw ..)
      · · ▸ b.compactMean_adjoint u _])))).2 hr k.1 A hA).imp (isGoodAt_iff.1 · |>.1) (.imp_right
      (by simpa [Polynomial.map_prod, Fin.prod_ofFn] using · _ _ k s (by simpa using hQ)))
  obtain ⟨χ, o, ⟨x₀⟩, h⟩ := by simpa [addOrderOf_eq_prime_iff (hp := ⟨hp⟩), DFunLike.ext_iff] using
    @exists_prime_addOrderOf_dvd_card' (Additive (_ ⧸ D) →+ QZ) _ _ p ⟨hp⟩ (by rwa [card_hom_QZ])
  choose μ u _ _ _ hu hb B hD hk using
    exists_step_of_local_char hw hA hp (χ.toMultiplicativeRight.comp (mk' D)) h (o ·) fun y a ↦
    χ.map_zero ▸ congrArg χ ((eq_one_iff _).2 ⟨0, (H.char_pow_q_sub_one_eq_one y a).symm⟩)
  cases (hb u).2 rfl
  obtain ⟨Y, X, f', _, he', hS, hξ'⟩ := hD x, (hk x).trans (χ.map_zero ▸ congrArg χ
    ((eq_one_iff x).2 (mem_zpowers _))), exists_baseChange_isIwahoriEigen hu hb (by simp [*]) H
  obtain ⟨⟨_, hr'⟩, n, rfl⟩ := (sphericalCompat_std u f'.2 he').1, Int.ofNat_dvd.1 (dvd_neg.1 ⟨_, by
    simpa [v_localNorm (absNorm_pow_inertiaDeg ..), *] using
      congr(log (v $((exists_localNorm_of_abelianLift_artinAt X).choose_spec).1)).symm⟩)
  rw [pow_mul, absNorm_pow_inertiaDeg, hA.artinAt_eq_of_localArtin_eq hx] at *
  obtain ⟨⟨y, o, d⟩, a, b, c⟩ := B.exists_localArtin_eq (g := (stepField μ).fixingSubgroupEquiv
    ⟨s, (·.2 ⟨s, X⟩)⟩) hQ n, (hS.exists_attached_descent hr' he' he).2.1 hr A
  have e := (div_mem_ker_iff _).1 (H.apply_eq_one_of_principal_unit (by simpa using
    (hA.localArtin_tame_symbol (x := 1) (hA.isUniformiser_iff.2 (hA.exists_uniformiser
    Gal(Ω/E)).choose_spec.1) (by simp [v_localNorm (absNorm_pow_inertiaDeg ..), *])
    ((div_mem_ker_iff _).2 (hx ▸ (B.localArtin_adeleNorm (AlgEquiv.restrictScalarsHom E)).1 d))
    congr($(((DiscreteUnits.ofBase Gal(Ω/E) Ω _).1.exists_nsmul
    (FinPlace.q_bounds _).1.ne').choose_spec).1))))
  simp_rw [← by simpa using congr($e.2)] at hs ⊢
  exact (ih _ (m ▸ Finite.card_subtype_lt fun ⟨y, e⟩ ↦ h (congr(χ $e) ▸ hk _ ▸
    abelianLift_artinAt_of_mem_closure (L := stepField μ))) hξ' he' hr' B _ _ _ ‹_› d o
    (by nlinarith) hs (.trans (by rcongr; simp; simp [D, ↓← e, mem_zpowers_iff, ↓norm_localNorm])
    (index_ker ((mk' D).comp (localNorm E u))))).imp a (.imp (b _) ((c ⟨s, X, Y⟩).2 _))
```
