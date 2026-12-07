---
type: lemma
title: "Spherical local–global compatibility in odd rank at places split over an imaginary quadratic subfield"
status: draft
source:
  kind: note
depends_on: [grh_avatar_local_artin, grh_dense_of_most_frobenii, grh_eventually_avatar_frob, grh_exists_eigenvector_of_commute, grh_exists_has_sign_type_mul_iff, grh_exists_i_c0, grh_exists_induces_place, grh_exists_is_hodge_tate_frame, grh_exists_local_artin_eq, grh_finrank_sq_eq_rel_index, grh_gap_eq_one_of_congr_large_norm, grh_is_admissible_exists_basis, grh_is_split_of_q_prime, grh_is_std_tableau_set_epsilon, grh_le_span_is_spherical_off, grh_local_clauses_of_retract, grh_local_clauses_of_trace_limit, grh_local_clauses_twist, grh_schur_diagonal, grh_schur_lemma, grh_schur_smul, grh_smul_eq_of_fixed_near_one, grh_std_space_weight_rep_apply, grh_sum_coords_nabla_basis, grh_theta_space_le_of_theta_shift_mem, lib_amax_bmax_inclusions, lib_bm_bounded_valuation_product_cover, lib_bm_torsion_etale_arc_descent, lib_chebotarev_density, lib_class_group_finite_prime_to_ideal, lib_colmez_bcris_into_bmax, lib_complex_gaussian_integral_accretive, lib_cyclotomic_galois_group, lib_cyclotomic_unramified_away_from_n, lib_cyclotomic_unramified_frobenius, lib_degree_one_primes_density_one, lib_embedding_into_padic_field_completion, lib_faltings_algebraic_hodge_tate_comparison, lib_finite_adele_character_annihilator_inverse_different, lib_finite_class_number, lib_finite_class_number_definite_groups, lib_hilbert_ramification_galois, lib_kp_coherent_correspondence_trace_formula, lib_kp_relative_duality_etale_normalization, lib_landherr_hasse_principle_hermitian, lib_le_stum_rigid_site_comparison, lib_milne_proper_adic_finite_generation, lib_milne_proper_finite_etale_cohomology, lib_ns_smooth_verdier_transitivity, lib_pro_p_iwahori_hecke_invertible, lib_s_unit_theorem, lib_stacks_absolute_frobenius_constant_action, lib_stacks_aic_constant_etale_vanishing, lib_stacks_covering_site_equivalence, lib_stacks_discrete_galois_stalks, lib_stacks_frobenius_inverse_action, lib_stacks_galois_stalk_equivariance, lib_stacks_perfect_tensor_duality, lib_stacks_proper_base_change, lib_stacks_proper_cohomology_bound, lib_stacks_sheaf_presheaf_injectives, lib_stacks_smooth_base_change, lib_stacks_strict_local_etale_acyclicity, lib_stacks_strict_local_stalk_formula, lib_t_frobenius_galois_amax, lib_tate_cp_galois_invariants, lib_unramified_norm_units_surjective, lib_wu_full_rigid_crystalline_specialization, lib_wu_good_reduction_comparison, lib_zb_proper_overconvergent_descent, lib_spherical_hecke_algebra_commutative, grh_is_signed_frame_for_one, grh_eventually_most_frobenii, grh_eventually_not_mem_star_not_mem, grh_hecke_gl_eq_sum, grh_coeff_hecke_poly]
uses_definitions: [grh_avatar, grh_cm_type_2, grh_diagram_weight, grh_embedded_number_field, grh_has_hecke_poly_at, grh_has_jumps_at, grh_is_appell_humbert, grh_is_crystalline, grh_is_good_at, grh_is_killed_by, grh_is_pot_crys, grh_is_std_tableau_set, grh_jumps, grh_jumps_rel_at, grh_padic_iso, grh_poly_kills_at, grh_riemann_form, grh_spherical_compat, grh_stably_unram, grh_std_space_2, grh_the_prime, grh_theta_shift, grh_theta_space, grh_weyl_rep, lib_bm_derived_descent, lib_bm_valuation_cover, lib_colmez_bcris_bmax_rings, lib_faltings_hodge_tate_base, lib_kp_lax_correspondence, lib_kp_transverse_coincidences, lib_le_stum_good_overconvergent_isocrystal, lib_milne_flat_adic_sheaf, lib_ns_ordinary_duality, lib_ns_smooth_composition_map, lib_ns_verdier_isomorphism, lib_stacks_absolutely_integrally_closed_ring, lib_stacks_discrete_valuation_ring, lib_stacks_duality_tensor_map, lib_stacks_etale_strict_henselization, lib_stacks_frobenius_conventions, lib_stacks_perfect_complex, lib_stacks_strictly_henselian_local_ring, lib_wu_specialization_base, lib_zb_overconvergent_base, lib_zb_overconvergent_modules_descent, lib_zb_overconvergent_site, grh_is_signed_frame_for]
tags: [lean, local-global-compatibility, draft-proof-at-import]
formal:
  system: lean4
  decl: "sphericalCompat_of_split"
  module: "Lib.GaloisRep.Main.AvatarCompatibility"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AvatarCompatibility.lean"
  lines: "32-103"
---

## Statement

Fix a [prime](../definitions/grh_the_prime.md) $`\ell`$ and a [ring isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`E`$ be a CM number field with a [chosen embedding](../definitions/grh_embedded_number_field.md) into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$ and a [CM type](../definitions/grh_cm_type_2.md), a choice of complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Assume that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), that is, $`E`$ contains a primitive $`5040`$th root of unity. Let $`a\in\mathbb N`$ be odd.

Let $`D\in\mathbb N`$ with $`D\equiv3\pmod 4`$, let $`K_0=\mathbb Q(\sqrt{-D})=\mathbb Q(i\sqrt D)\subset\mathbb C`$ with ring of integers $`\mathcal O_{K_0}`$, and put $`c_0=\tfrac{1+\sqrt{-D}}2\in\mathcal O_{K_0}`$. Fix a $`K_0`$-algebra structure on $`E`$ (no compatibility with the embedding of $`E`$ into $`\Omega`$ or with the CM type is required). For a finite place $`v`$ of $`E`$, let $`v_0`$ be the finite place of $`K_0`$ below $`v`$, whose prime ideal is the inverse image of the prime ideal of $`v`$ under the induced map $`\mathcal O_{K_0}\to\mathcal O_E`$. Call a finite place $`y`$ of $`K_0`$ *split prime to the discriminant* if there is $`b\in\mathbb Z`$ such that $`x_b=c_0-b`$ lies in the prime ideal of $`y`$ and $`x_b`$ and its complex conjugate $`\bar x_b`$ are coprime in $`\mathcal O_{K_0}`$, that is, $`x_b\mathcal O_{K_0}+\bar x_b\mathcal O_{K_0}=\mathcal O_{K_0}`$.

Let $`u`$ be a finite place of $`E`$. Assume that for every finite place $`v`$ of $`E`$ such that $`\ell\in v`$ or $`v=u`$, the place $`v_0`$ of $`K_0`$ below $`v`$ is split prime to the discriminant. Then [spherical local–global compatibility](../definitions/grh_spherical_compat.md) holds at $`u`$, with parameter $`N=a`$, for the [standard definite hermitian space](../definitions/grh_std_space_2.md) $`I_n`$ of rank $`a`$, indexed by $`n=\{0,1,\ldots,a-1\}`$.

## Proof

Put $`p=\ell`$, $`F=\overline{\mathbb Q}_p`$, $`\iota=\iota_\ell`$ and $`G_E=\mathrm{Gal}(\Omega/E)`$. Keep the given algebra map $`i:K_0\to E`$ throughout. In particular none of the changes of auxiliary CM type below changes this map or the fixed embedding of $`E`$ in $`\Omega`$. Since $`a`$ is odd, $`a\ge1`$.

We prove the two clauses of spherical compatibility. Thus fix a weight $`\kappa`$, a polynomial system $`P`$, and a nonzero form $`f`$ which is an eigenform for $`P`$. We first construct representations for the typed approximations to $`f`$, and then construct the representation attached to $`P`$ by a uniform trace limit. The same limit identifies the trace of every attached representation, to which the local trace theorem applies.

For an embedding $`\tau:E\to\mathbb C`$ inducing the infinite place $`v`$, write $`J(\tau)=J_{\kappa,a}(\tau)`$. Its entries, indexed by $`0\le j< a`$, are

```math
\begin{cases}
j-\kappa_2(v)-\sum_{j< h< a}\kappa_1(v,h),&\tau=\Phi_v,\\
\kappa_2(v)+\sum_{j< h< a}\kappa_1(v,h)+(a-1-j),&\tau=\bar\Phi_v.
\end{cases}
```

A tuple $`(e_1,\ldots,e_a)`$ is called free below if two tuples of nonnegative integers of the same total degree at most $`(a+1)^2`$ have the same scalar product with $`e`$ only when they are equal. Empty products and empty determinants have value $`1`$; an empty Hecke sum is zero. The rank-one case is included in each argument.

The period ring denoted $`B`$ below is $`B_{\max}`$; denote Fontaine's crystalline ring by $`B_c`$. The natural inclusion $`B_c\to B`$ respects Galois and Frobenius. All period tensors for the local predicates are over $`\mathbb Z_p`$, or equivalently over $`\mathbb Q_p`$ when the representation is rational. The field $`F`$ acts on the representation factor and has trivial Galois action in these tensors. No embedding of $`F`$ into a completed period ring is used to collapse that factor.

The proof uses the exact draft premises listed below, in the forms stated at their applications. The geometric lemmas within the proof are established before the seed construction uses them. The local trace-limit theorem is applied with all its permitted local embeddings, coefficient embeddings, integer weights and full period modules.

<a id="proof-1"></a>

### 1. Splitting and auxiliary places

Write $`i:K_0\to E`$ for the algebra structure in the statement, and $`c_E,c_{K_0}`$ for the respective CM involutions. They satisfy $`c_E i=i c_{K_0}`$. Indeed, for any complex embedding $`\tau:E\to\mathbb C`$, the defining property of CM conjugation gives

```math
\tau(c_E i(t))=\overline{\tau(i(t))}=\tau(i(c_{K_0}t))\qquad(t\in K_0),
```

and $`\tau`$ is injective. In particular restriction of prime ideals along $`i`$ commutes with conjugation. This argument uses neither the chosen embedding into $`\Omega`$ nor the chosen CM type.

Let $`y`$ be a prime of $`K_0`$ satisfying the criterion in the statement, and let $`p`$ be its rational residue characteristic. Choose the stated integer $`b`$ and put $`x=c_0-b`$. Coprimality of $`x`$ and $`\bar x`$ implies $`\bar x\notin y`$, since $`x\in y`$. If $`y=\bar y`$, conjugating $`x\in y`$ would give $`\bar x\in y`$, a contradiction. Thus $`y\ne\bar y`$.

For completeness, its residue field is $`\mathbb F_p`$, including when the displayed $`D`$ is not squarefree. Write $`D=d f^2`$ with $`d`$ positive squarefree and $`f`$ positive. Since $`D\equiv3\pmod4`$, both $`d`$ and $`f`$ are odd and $`d\equiv3\pmod4`$. Put $`\omega=(1+\sqrt{-d})/2`$, so the elementary quadratic-integer calculation gives $`\mathcal O_{K_0}=\mathbb Z[\omega]`$ and $`c_0=f\omega+(1-f)/2`$. If $`p\mid f`$, then $`p`$ is odd and $`\bar x-x=-f\sqrt{-d}\in p\mathcal O_{K_0}\subset y`$, contradicting $`\bar x\notin y`$. Hence $`f`$ is invertible in $`\mathcal O_{K_0}/y`$. Since the image of $`c_0`$ is the integer $`b`$, the image of $`\omega=f^{-1}(b+(f-1)/2)`$ lies in $`\mathbb F_p`$. As $`\omega`$ generates the ring of integers, the residue field is exactly $`\mathbb F_p`$. The two distinct conjugate primes above $`p`$ exhaust the primes of this quadratic field above $`p`$; their ramification indices and residue degrees are all $`1`$, by the degree formula. Thus $`p`$ splits in $`K_0`$.

For any two primes $`a_1,a_2`$ of $`E`$, there is a prime $`t`$ of $`E`$ restricting to $`y`$ and outside

```math
\{a_1,\bar a_1,a_2,\bar a_2\}.
```

Suppose otherwise. Every prime of $`E`$ above $`y`$ belongs to this set. By conjugation the same is true of every prime above $`\bar y`$. Since these are the only primes of $`K_0`$ above $`p`$, $`E`$ would have at most four primes above $`p`$.

Choose a primitive root $`\zeta`$ of order $`5040`$ in $`E`$. The elements $`\zeta^{63}`$ and $`\zeta^{80}`$ have orders $`80`$ and $`63`$, respectively. If $`p\nmid80`$, use $`L=\mathbb Q(\zeta^{63})`$; otherwise $`p\nmid63`$ and use $`L=\mathbb Q(\zeta^{80})`$. In the first case $`[L:\mathbb Q]=\varphi(80)=32`$ and every element of $`(\mathbb Z/80\mathbb Z)^\times`$ has order dividing $`4`$: this follows from the Chinese remainder decomposition into the unit groups modulo $`16`$ and $`5`$, each of exponent $`4`$. Thus the residue degree at $`p`$ is at most $`4`$ and $`L`$ has at least $`32/4=8`$ primes above $`p`$. In the second case $`[L:\mathbb Q]=\varphi(63)=36`$ and the unit group modulo $`63`$ has exponent $`6`$, by the decomposition modulo $`9`$ and $`7`$; hence $`L`$ has at least $`36/6=6`$ primes above $`p`$. Here the degree, unramifiedness, residue-degree computation and prime count are precisely [the cyclotomic Galois-group theorem](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_galois_group.md), [unramifiedness away from the level](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_unramified_away_from_n.md), [the Frobenius action](../library/serre_local_fields/assets/lib_cyclotomic_unramified_frobenius.md) on prime-to-$`p`$ roots of unity, and [the degree formula for primes in a Galois extension](../library/neukirch_algebraic_number_theory/assets/lib_hilbert_ramification_galois.md). Every prime of $`L`$ has a prime above it in $`E`$, and distinct primes of $`L`$ require distinct primes of $`E`$. Both cases contradict the bound four. This proves the assertion, also when the two forbidden primes coincide or are conjugate.

Apply it as follows. Choose $`z\mid\ell`$, with $`z=u`$ if $`u\mid\ell`$; when $`u\nmid\ell`$, choose any prime above $`\ell`$. Such a prime exists by lying over for $`\mathbb Z\subset\mathcal O_E`$. Let $`y`$ be the prime below $`z`$ in $`K_0`$. The hypothesis at $`z`$ applies, so $`y`$ satisfies the splitting criterion. First choose $`v`$ above $`y`$ avoiding the conjugate pair of $`u`$, by using $`a_1=a_2=u`$. Then choose $`x`$ above $`y`$ avoiding the conjugate pairs of both $`v`$ and $`u`$. The places $`v,x`$ are above $`\ell`$, are distinct from their conjugates, and have mutually disjoint conjugate pairs, each disjoint from that of $`u`$. All have the same restriction $`y`$ to $`K_0`$. The place below $`u`$ satisfies the splitting criterion as well. If $`u\mid\ell`$, its restriction is $`y`$, since then $`z=u`$.

Choose embeddings $`\epsilon_x,\epsilon_v:\Omega\to\overline{\mathbb Q}_\ell`$ inducing $`x,v`$. Existence of the restrictions to $`E`$ is [the embedding–completion theorem](../library/neukirch_algebraic_number_theory/assets/lib_embedding_into_padic_field_completion.md), and extension to $`\Omega`$ follows by extending a field embedding to an algebraic closure: the partially defined extensions, ordered by inclusion, have unions along chains; a maximal extension must contain each algebraic element since its transported minimal polynomial has a root in the algebraically closed target. Define complex embeddings $`\sigma_x=\iota_\ell^{-1}\epsilon_x|_E`$ and $`\sigma_v=\iota_\ell^{-1}\epsilon_v|_E`$, and their infinite places $`\theta_x,\theta_v`$. At a given infinite place $`\theta`$, the chosen embedding $`\Phi_\theta`$ equals the corresponding $`\sigma`$ or its complex conjugate. Therefore the $`\ell`$-adic place induced by $`\iota_\ell\Phi_\theta c_E`$ is one of the corresponding prime and its conjugate. In particular, at $`\theta_x`$ it is $`x`$ or $`\bar x`$, and at $`\theta_v`$ it is $`v`$ or $`\bar v`$. Neither is in the pair of $`u`$, and $`\theta_x\ne\theta_v`$ because their pairs of induced primes are disjoint. This verifies exactly the embedding independence needed in [§1](#proof-1) (splitting and auxiliary places).


<a id="proof-2"></a>

### 2. The character and its level

Oddness of $`a`$ gives $`a\ge1`$. Work at $`v`$ and put $`F=E_v`$, $`\mathcal O=\mathcal O_F`$, choose a uniformizer $`\pi`$, and put $`k=\mathcal O/\pi\mathcal O`$. Let

```math
J_1=1+\pi\mathrm{Mat}_a(\mathcal O),\qquad J_2=1+\pi^2\mathrm{Mat}_a(\mathcal O).
```

These are subgroups of $`\mathrm{GL}_a(F)`$, and reduction sends $`1+\pi Z`$ to $`\bar Z`$, inducing $`J_1/J_2\simeq\mathrm{Mat}_a(k)`$ as additive groups. The product law follows by discarding $`\pi^2ZZ'`$, and invertibility holds since these matrices have determinant congruent to $`1`$ modulo $`\pi`$.

Choose an irreducible polynomial of degree $`a`$ over $`k`$ and its companion matrix $`\bar B\in\mathrm{Mat}_a(k)`$. Existence follows from the finite field extension of degree $`a`$: a generator over $`k`$ has an irreducible minimal polynomial of that degree. Lift $`\bar B`$ to $`B\in\mathrm{Mat}_a(\mathcal O)`$. Choose a nontrivial additive character $`\psi:k\to\mathbb C^\times`$; for example choose a nonzero $`\mathbb F_p`$-linear form $`k\to\mathbb F_p`$ and compose with $`t\mapsto\exp(2\pi i t/p)`$. Define

```math
\vartheta(1+\pi Z)=\psi\bigl(\mathrm{tr}(\bar B\bar Z)\bigr).
```

The additive quotient calculation makes $`\vartheta`$ a character of $`J_1`$. It is trivial on $`J_2`$, hence smooth.

It has the precise cuspidal-type property used in the source: for every idempotent $`e\in\mathrm{Mat}_a(F)`$ with $`e\ne0,1`$, there are $`j\in J_1`$ and $`Y\in\mathrm{Mat}_a(F)`$ with $`j=1+eY(1-e)`$ and $`\vartheta(j)\ne1`$. To prove this, put $`W=eF^a`$; then $`0<\dim W< a`$. The lattice $`W\cap\mathcal O^a`$ is saturated in $`\mathcal O^a`$: if $`\lambda t\in W`$ for $`\lambda\in\mathcal O\setminus\{0\}`$ and $`t\in\mathcal O^a`$, then $`t\in W`$ because $`W`$ is an $`F`$-space. Over the [discrete valuation ring](../library/stacks_etale_descent_specialization/definitions/lib_stacks_discrete_valuation_ring.md) $`\mathcal O`$, its quotient in $`\mathcal O^a`$ is thus torsion-free and free, so the lattice is a direct summand. A basis of it extends to an $`\mathcal O`$-basis of $`\mathcal O^a`$. Let $`h\in\mathrm{GL}_a(\mathcal O)`$ carry the first $`r=\dim W`$ coordinate vectors to that basis.

The matrix $`\bar h^{-1}\bar B\bar h`$ cannot preserve the first $`r`$ coordinate subspace: otherwise its characteristic polynomial factors into the characteristic polynomials of its two diagonal blocks of positive degree, contradicting irreducibility. Thus there are indices $`i\le r< j`$ for which its $`(j,i)`$ entry $`\beta`$ is nonzero. Since $`t\mapsto\beta t`$ is a bijection of $`k`$ and $`\psi`$ is nontrivial, choose $`t\in k`$ with $`\psi(\beta t)\ne1`$, and choose a lift $`\tilde t\in\mathcal O`$. Put $`Z=h(\tilde t E_{ij})h^{-1}`$, $`N=\pi Z`$ and $`j_0=1+N`$. Then $`j_0\in J_1`$ and

```math
\vartheta(j_0)=\psi\bigl(\mathrm{tr}(\bar h^{-1}\bar B\bar h\,t E_{ij})\bigr)=\psi(\beta t)\ne1.
```

Moreover $`N`$ has image in $`W`$ and kills $`W`$, so $`eN=N`$ and $`Ne=0`$. Consequently $`eN(1-e)=N`$. Taking $`Y=N`$ proves the required property for the original, possibly nonintegral and nonorthogonal, idempotent $`e`$. For $`a=1`$ the property is vacuous; the construction of a smooth character still applies.

We also verify the auxiliary level and the invariance condition for varying weights. Write $`G_f`$ for the finite adelic unitary group and $`K^{\mathrm{int}}`$ for its standard integral compact open subgroup. Put $`H=\mathrm{Stab}_{\mathrm{right}}(f)`$; it is an open subgroup by the definition of a form. At a split pair $`\{t,\bar t\}`$, let $`o_t:G_f\to G_f`$ replace those two components by the identity. This is a continuous homomorphism: the unitary group is a product of its factors indexed by conjugate pairs. Set

```math
V=o_x^{-1}(H),\qquad K=\{d\in K^{\mathrm{int}}:d_v\in J_1,\ o_v(d)\in V\},\qquad\chi(d)=\vartheta(d_v).
```

Thus $`K`$ is compact open and $`\chi`$ is a smooth character. Let $`T`$ be the set of infinite places $`\theta`$ at which the prime induced by $`\iota_\ell\Phi_\theta c_E`$ is outside $`\{u,\bar u\}`$. The preceding construction gives $`\theta_x,\theta_v\in T`$. Denote by $`z_\theta(d)`$ the matrix obtained from the local component of $`d`$ at that induced prime through the corresponding field embedding into $`\overline{\mathbb Q}_\ell`$; this is the component used to move an algebraic weight to $`\ell`$. The field embeddings are injective, so $`z_{\theta_x}(d)=1`$ forces the component of $`d`$ at $`x`$ or $`\bar x`$ to be the identity, and the unitary relation forces the other component to be the identity as well. The same applies to $`v`$ using $`\theta_v`$.

If $`d\in K`$ and $`z_\theta(d)=1`$ for every $`\theta\in T`$, then both its $`x`$-pair and its $`v`$-pair are the identity. Hence $`o_x(d)=d=o_v(d)`$. The definition of $`K`$ gives $`d\in V`$, and the definition of $`V`$ then gives $`d\in H`$; moreover $`\chi(d)=\vartheta(1)=1`$. This is exactly the stabilizer condition in the uniform-approximation step.


<a id="proof-3"></a>

### 3. Ultrametric module patching

We first prove the approximation lemma needed below, without a completeness hypothesis on the coefficient field. Let $`X`$ be a nonempty compact topological space, $`k`$ an ultrametric normed field, $`N\subset C(X,k)`$ a $`k`$-linear subspace, and $`\varphi\in C(X,k)`$. Put

```math
A=\{u\in C(X,k):uN\subset N\}.
```

Suppose that, for each $`a\in X`$, there is $`d_a\in N`$ such that $`\varphi(x)=d_a(x)`$ whenever $`u(x)=u(a)`$ for all $`u\in A`$. Then $`\varphi`$ lies in the uniform closure of $`N`$.

Fix $`\varepsilon>0`$ and suppose there is no $`d\in N`$ with $`\|\varphi-d\|_\infty\le\varepsilon`$. The ring $`B=\{u\in A:\|u\|_\infty\le1\}`$ contains $`1`$. The subset

```math
I=\{b\in B:\text{there exists }d\in N\text{ with }\|b\varphi-d\|_\infty\le\varepsilon\}
```

is an ideal: use the ultrametric triangle inequality for addition, and $`bN\subset N`$, $`\|b\|_\infty\le1`$ for multiplication by $`b\in B`$. It is proper by the supposition. Let $`\mathfrak m`$ be a maximal ideal containing $`I`$, put $`P=B\setminus\mathfrak m`$, and define the closed subset

```math
Z=\{x\in X:|p(x)|=1\text{ for all }p\in P\}.
```

It is nonempty. Otherwise compactness gives $`p_1,\ldots,p_t\in P`$ such that, at every $`x`$, some $`|p_i(x)|<1`$. Their product $`p\in P`$ has $`\|p\|_\infty<1`$, since it is continuous on a compact space. For large $`m`$, $`\|p^m\varphi\|_\infty\le\varepsilon`$, so $`p^m\in I\subset\mathfrak m`$, contrary to primality of $`\mathfrak m`$.

Here is the cutoff fact used twice: if $`g\in C(X,k)`$, $`r>0`$, and $`|g(x)|\le r`$ on $`Z`$, then some $`p\in P`$ satisfies $`\|pg\|_\infty\le r`$. At $`x\notin Z`$, choose $`q\in P`$ with $`|q(x)|<1`$ and raise it to a power making $`|q(x)^m g(x)|\le r`$. At $`x\in Z`$, use $`q=1`$. For each resulting $`q`$, the set $`\{|qg|\le r\}`$ is open: a closed ball of positive radius in an ultrametric field is also open. These sets cover $`X`$; take finitely many and multiply their $`q`$'s. Each extra factor has absolute value at most $`1`$, so the product works and remains in $`P`$.

All multipliers are constant on $`Z`$. Indeed fix $`a\in Z`$ and $`u\in A`$. If $`v=u-u(a)`$ is nonzero somewhere on $`Z`$, its absolute value has a positive maximum $`r=|v(y)|`$ there. Apply the cutoff fact to $`v`$ and obtain $`p\in P`$ with $`\|pv\|_\infty\le r`$. Then $`b=pv/v(y)\in B`$. Since $`b(a)=0`$, we have $`b\notin P`$ and therefore $`b\in\mathfrak m`$. Also $`(p-b)(y)=0`$, so $`p-b\notin P`$ and $`p-b\in\mathfrak m`$. This implies $`p\in\mathfrak m`$, a contradiction. By the hypothesis choose $`d_a\in N`$ agreeing with $`\varphi`$ on $`Z`$. The cutoff fact with $`g=\varphi-d_a`$ and $`r=\varepsilon`$ gives $`p\in P`$ with $`\|p\varphi-pd_a\|_\infty\le\varepsilon`$. Thus $`p\in I`$, another contradiction. This proves the lemma.


<a id="proof-4"></a>

### 4. Coefficients with free exponents

Let $`X`$ be a nonempty compact topological space. Let $`k=\overline{\mathbb Q}_\ell`$, let $`L\subset k`$ be finite over $`\mathbb Q_\ell`$, let $`\Theta`$ be finite, and let $`z:X\to\prod_{\theta\in\Theta}\mathrm{GL}_a(k)`$ be continuous with all matrix entries in $`L`$. Every continuous scalar function $`\varphi`$ constant on the fibers of $`z`$ is uniformly approximable by linear combinations of coefficients $`\beta\rho_\nu(z)\xi`$, with

```math
e_{\theta,j}=-\sum_{j< h< a}(\nu_1(\theta,h)+1)
```

free in the homogeneous-degree sense defined at the start of the proof.

Choose $`v_0,\ldots,v_{a-1}\in k`$ linearly independent over $`L`$. They exist: an Eisenstein polynomial of degree at least $`a`$ over the valuation ring of $`L`$ supplies an extension in $`k`$ of that degree, and the first $`a`$ powers of a generator are independent. Let $`Y`$ be the matrix with $`Y_{ij}=v_i`$ for $`j\le i`$ and $`0`$ otherwise; every leading minor of positive size is nonzero. Use an independent variable matrix $`U_\theta`$ at each $`\theta`$, with the same fixed evaluation array $`Y`$.

Put $`C=(a+1)^4`$. For $`d:\Theta\to\mathbb N`$, prescribe $`c_{\theta,h}=C^{a-h}+\mathbf1_{h=1}d_\theta`$ for $`1\le h\le a`$. Let $`V_d`$ be the polynomial span of all products, separately in each block $`\theta`$, of $`c_{\theta,h}`$ minors of the first $`h`$ columns with arbitrary ordered choices of $`h`$ rows. At height $`a`$ every such minor is $`\det U_\theta`$ up to sign; at smaller heights these are exactly the tableau minor products. Row substitution preserves $`V_d`$, by the determinant expansion of a minor of $`gU`$ as a sum of products of minors of $`g`$ and $`U`$. Multiplication by a coordinate in column $`0`$ sends $`V_d`$ into $`V_{d+\mathbf1_\theta}`$.

Define $`\mathcal N\subset C(X,k)`$ to be the span of the functions $`x\mapsto F((z_\theta(x)Y)_\theta)`$ for $`F\in V_d`$ and arbitrary $`d`$. Each function

```math
a_{\theta,i}(x)=\sum_{b=0}^{a-1}z_\theta(x)_{ib}v_b
```

is a multiplier of $`\mathcal N`$, by the preceding column-$`0`$ multiplication. If these multipliers have equal values at $`x,x'`$, independence over $`L`$ gives $`z(x)=z(x')`$ entry by entry. Fix $`x`$. Let $`w(U)`$ be the product of leading minors with the multiplicities $`c_{\theta,h}`$ for $`d=0`$. Row substitution gives $`F_x(U)=w((z_\theta(x)^{-1}U_\theta)_\theta)\in V_0`$, and $`F_x((z_\theta(x)Y)_\theta)=w(Y)\ne0`$. The function $`\varphi(x)F_x(z(\cdot)Y)/w(Y)`$ belongs to $`\mathcal N`$ and agrees with $`\varphi`$ wherever all multipliers of $`\mathcal N`$ equal their values at $`x`$. [§3](#proof-3) (ultrametric module patching) proves $`\varphi\in\overline{\mathcal N}`$.

To identify its generators with the required coefficient functions, set $`\nu_1(\theta,h)=c_{\theta,h}`$ for $`h< a`$ and $`\nu_2(\theta)=c_{\theta,a}`$. The height-$`a`$ factors give the determinant twist; the remaining tableau products expand in the chosen standard-tableau basis. We use [the coordinate-expansion lemma](grh_sum_coords_nabla_basis.md) conditionally as an existing draft premise: the remaining products satisfy its Borel semi-invariance identity because a minor of the first $`h`$ columns gains $`\prod_{j< h}\beta_{jj}`$ under an upper triangular column substitution, so their column weight is exactly $`\sum_{j< h< a}\nu_1(\theta,h)`$. Its conclusion puts these products in the stipulated tableau basis. Consequently, for $`F\in V_d`$ and suitable $`\beta`$, evaluation after row substitution is

```math
F(z(x)Y)=\beta\rho_\nu(z(x))\xi,\qquad
\xi_i=b_i(Y)\prod_\theta\det(Y)^{\nu_2(\theta)},
```

by the defining coefficient expansion of the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md). This checks the representation and determinant conventions, rather than merely identifying highest weights.

Finally put $`D_*=(a+1)^2`$ and $`y_j=-e_{\theta,j}`$. For $`a=1`$, the one exponent is $`0`$ and there is only one nonnegative tuple of each specified total degree. For $`a\ge2`$, $`y_{a-1}=0`$ and $`y_j>D_*y_{j+1}`$ for $`j< a-1`$. The last inequality is immediate when $`j=a-2`$; otherwise $`y_j\ge C^{a-j-1}`$ while $`y_{j+1}\le2C^{a-j-2}`$, and $`C>2D_*`$. The geometric-series bound follows from $`C\ge a+1`$; the added $`d_\theta`$ affects only $`y_0`$ and increases it. If two different tuples $`\alpha,\beta`$ have equal total degree $`d\le D_*`$, let $`j`$ be their first different index. It cannot be $`a-1`$. The first contribution to $`\sum_i(\alpha_i-\beta_i)y_i`$ has absolute value at least $`y_j`$, whereas the absolute value of the tail is at most $`d\,y_{j+1}`$: each of its two nonnegative weighted sums is at most $`d\,y_{j+1}`$. They cannot cancel. This proves the full freeness condition for every $`d\le D_*`$.


<a id="proof-5"></a>

### 5. Passing from compact coefficients to forms

Write $`\Gamma`$ for the rational unitary group, acting in $`G_f`$ through its finite embedding. The [finite-class and finite-stabilizer theorem](../library/borel_finiteness_properties/assets/lib_finite_class_number_definite_groups.md) is used conditionally as a draft premise, with the unitary group over the maximal totally real subfield of $`E`$ and with the compact open $`K`$ of [§2](#proof-2) (the character and its level). Its real group is a product of compact $`U(a)`$'s. Choose the resulting finite set of representatives $`c`$ for $`\Gamma\backslash G_f/K`$, and let $`m_c=|\Gamma\cap cKc^{-1}|>0`$.

All spaces and matrices in the following calculation are transported to $`k`$ through $`\iota_\ell`$. For a form $`h`$ of weight $`\nu`$ and a $`k`$-linear map $`M:W_\nu\to W_\kappa`$, define its moved scalar-coordinate function by

```math
F_{\nu,M,h}(d,r)=\bigl[M\rho_\nu(z(d)^{-1})\iota_\ell h(d)\bigr]_r,
```

where $`d\in G_f`$ and $`r`$ indexes the fixed coordinate basis of $`W_\kappa`$; the weight spaces in this formula have been transported to $`k`$. Factor $`W_\kappa=W_{\kappa,T}\otimes W_{\kappa,T^c}`$, abbreviate the two factors of its algebraic representation by $`\rho_T,\rho_{T^c}`$, and put $`\theta(k)=\iota_\ell\chi(k)`$ for $`k\in K`$. Define on $`K`$

```math
\Psi_c(k)=\theta(k)^{-1}\bigl(\rho_T(z(ck)^{-1})\otimes1\bigr)\iota_\ell f(ck).
```

It is continuous. The form is locally constant, the character is smooth, and the algebraic matrices are continuous. It factors through $`z_T(ck)^{-1}`$. Indeed if its arguments at $`k,k'`$ agree, then $`d=k^{-1}k'\in K`$ has $`z_T(d)=1`$. [§2](#proof-2) (the character and its level) gives $`d\in\mathrm{Stab}_{\mathrm{right}}(f)`$ and $`\chi(d)=1`$, so the two displayed values agree.

The entries of $`z_T(ck)^{-1}`$ lie in one fixed finite extension $`L`$ of $`\mathbb Q_\ell`$: for each of the finitely many embeddings the local component belongs to the image of a completion of $`E`$, which has finite degree, and take their compositum in $`k`$. Apply [§4](#proof-4) (coefficients with free exponents) to every coordinate of $`\Psi_c`$ with $`X=K`$ and the map $`k\mapsto z_T(ck)^{-1}`$. The subgroup $`K`$ contains the identity and is closed in the compact group $`K^{\mathrm{int}}`$ because it is open. Thus it is approximable by finite sums

```math
H_c(k)=\sum_\alpha(e_{p_\alpha}\otimes e_{q_\alpha})\,
\beta_\alpha\rho_{\nu_\alpha,T}(z_T(ck)^{-1})\xi_\alpha,
```

where all the $`\nu_\alpha`$ are free on $`T`$ and are set equal to $`\kappa`$ on $`T^c`$.

Here is the extension to the whole adelic group, including its stabilizers. For a $`k`$-valued vector function $`h`$ on $`K`$, define $`\mathcal P_c h`$ to be zero off $`\Gamma cK`$, and at $`g\in\Gamma cK`$ define it to be the average of $`h(k)`$ over the $`m_c`$ pairs $`(\gamma,k)`$ with $`g=\gamma ck`$. There are exactly $`m_c`$ such pairs: choose one pair and multiply by the stabilizer of $`cK`$. The sup norm of this linear extension is at most $`|m_c|_\ell^{-1}`$. The moved target function $`F_{\kappa,1,f}`$ is rationally left invariant, since

```math
\iota_\ell\rho_\kappa(\gamma)=\rho_\kappa(z(\gamma))
```

on rational points, by applying the same embedding and conjugation in the two weight constructions. Therefore its restriction to $`\Gamma cK`$ is the extension by $`\mathcal P_c`$ of

```math
\theta(k)\bigl(1\otimes\rho_{T^c}(z(ck)^{-1})\bigr)\Psi_c(k).
```

The multiplying matrix is bounded on compact $`K`$. Hence the approximation above, followed by $`\mathcal P_c`$, is still uniform. There are only finitely many classes, so their sums are uniform approximations on all $`G_f`$ and every coordinate.

Each extended summand is a moved model of a genuine form, as follows. For $`v\in W_\nu`$, define the delta form supported on $`\Gamma cK`$ by

```math
\delta_{c,\nu}(v)(g)=\sum_{g=\gamma ck}\rho_\nu(\gamma)\chi(k)v.
```

The finite sum is rationally equivariant; right multiplication by $`k_0\in K`$ replaces $`k`$ by $`kk_0`$ and multiplies it by $`\chi(k_0)`$. Its right stabilizer contains the open kernel of $`\chi`$, so it is a form with the required level and character. For a single summand of $`H_c`$, take the complex vector corresponding to $`\xi_\alpha\otimes e_{q_\alpha}`$ through $`\iota_\ell`$, and take

```math
M_\alpha=(e_{p_\alpha}\beta_\alpha)\otimes1:
W_{\nu_\alpha,T}\otimes W_{\kappa,T^c}\longrightarrow
W_{\kappa,T}\otimes W_{\kappa,T^c}.
```

For $`d=\gamma ck`$, rational equivariance and $`z(d)^{-1}=z(ck)^{-1}z(\gamma)^{-1}`$ give the vector identity

```math
M_\alpha\rho_{\nu_\alpha}(z(d)^{-1})\iota_\ell\delta_{c,\nu_\alpha}(v)(d)
=\sum_{d=\gamma ck}\theta(k)M_\alpha\rho_{\nu_\alpha}(z(ck)^{-1})\iota_\ell v.
```

Indeed $`\iota_\ell\rho_{\nu_\alpha}(\gamma)=\rho_{\nu_\alpha}(z(\gamma))`$, so these two rational matrices cancel in each term. Substituting $`\iota_\ell v=\xi_\alpha\otimes e_{q_\alpha}`$ and the displayed tensor formula for $`M_\alpha`$ shows that $`m_c^{-1}F_{\nu_\alpha,M_\alpha,\delta_{c,\nu_\alpha}(v)}`$ is exactly the extension of that summand multiplied by $`\theta(k)(1\otimes\rho_{T^c}(z(ck)^{-1}))`$. Moreover $`M_\alpha`$ intertwines every tuple that is the identity on $`T`$, since both remaining factors are the identical representation of weight $`\kappa`$ on $`T^c`$. This proves the required uniform approximation assertion.


<a id="proof-6"></a>

### 6. Finite fields of values and Hecke contractions

The values of $`\iota_\ell f`$ lie in a finite extension of $`\mathbb Q_\ell`$. Indeed use the finite-class theorem at $`K'=K^{\mathrm{int}}\cap\mathrm{Stab}_{\mathrm{right}}(f)`$. At finitely many representatives $`c`$, adjoin all coordinates of $`\iota_\ell f(c)`$, and adjoin the images of $`E`$ under the finitely many weight embeddings. The resulting field $`L_f\subset k`$ has finite degree. For $`g=\gamma ck`$ with $`k\in K'`$, equivariance gives $`\iota_\ell f(g)=\iota_\ell\rho_\kappa(\gamma)\iota_\ell f(c)`$, whose entries lie in $`L_f`$, because the weight representation is formed by rational polynomial operations in these embeddings and inverse determinants. The same argument works for every form used in the approximation. No assertion about continuity of $`\iota_\ell`$ on the complex numbers is used.

For later use, the following bound for monic division is elementary. Over $`k`$ the Gauss norm $`\|D\|_G=\max_i|D_i|`$ is multiplicative: divide each nonzero factor by a coefficient of maximal absolute value, reduce the resulting integral polynomials modulo the maximal ideal, and use that a product of two nonzero residue polynomials is nonzero. Thus if $`R`$ is monic and every coefficient of $`DR`$ has absolute value at most $`\eta`$, then $`\|R\|_G\ge1`$ gives $`\|D\|_G\le\eta`$.

Now fix a split place $`w`$, a polynomial coordinate $`j`$, and target weight $`\kappa`$. If $`0\le j\le a`$, put $`b=(-1)^{a-j}q_w^{\binom{a-j}{2}}\in\mathbb Z`$. Choose the coset representatives $`s_U`$ for $`T_{w,a-j}`$ at this split place. If $`f`$ is right $`K_w`$-invariant, the [coset-sum formula](grh_hecke_gl_eq_sum.md) gives $`(T_{w,a-j}f)(g)=\sum_U f(g s_U)`$. If $`f`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`R`$ at $`w`$, it has this invariance and $`T_{w,a-j}f=t_{a-j}f`$ for its local Hecke eigenvalue $`t_{a-j}`$. Since $`0\le j\le a`$, the [coefficient formula](grh_coeff_hecke_poly.md) gives $`[X^j]R=b\,t_{a-j}`$, hence

```math
b\sum_U f(g s_U)=\bigl([X^j]R\bigr)f(g).
```

The global eigenform hypothesis supplies $`R=P(w)`$ at all but finitely many places of prime norm. At $`u`$ the local hypothesis in [§93.6c](#proof-93-part-6c) supplies $`R=Q`$. The contraction below is defined for every split $`w`$.

Set $`Y_U=\rho_\kappa(z(s_U))`$. Choose $`y\in k^\times`$ whose absolute value is $`\max(1,\max_{U,r,s}|(Y_U)_{rs}|)`$, by taking either $`1`$ or an entry attaining that maximum, and put $`a_{w,j}=-y^{-1}`$. Define a linear operator on all scalar-coordinate functions by

```math
(\mathcal T_{w,j}H)(g,r)=-y^{-1}b\sum_{U,s}(Y_U)_{rs}H(gs_U,s).
```

It has sup norm at most $`1`$, by $`|b|_\ell\le1`$ and the ultrametric inequality. For every moved model $`F_{\nu,M,g}`$ such that $`g`$ has Hecke polynomial $`P`$ at $`w`$, if

```math
\rho_\kappa(z(s))M\rho_\nu(z(s))^{-1}=M
\quad(s\text{ supported at }\{w,\bar w\}),
```

then, with $`Y_U=\rho_\kappa(z(s_U))`$, the exact cancellation is

```math
Y_UM\rho_\nu(z(ds_U)^{-1})
=Y_UM\rho_\nu(z(s_U)^{-1})\rho_\nu(z(d)^{-1})
=M\rho_\nu(z(d)^{-1}).
```

Insert the moved-model definition into $`\mathcal T_{w,j}`$, use this identity term by term, and apply the Hecke equation for $`g`$. It gives

```math
\mathcal T_{w,j}F_{\nu,M,g}=a_{w,j}\,\iota_\ell([X^j]P)\,F_{\nu,M,g}.
```

If $`j>a`$, use the zero operator and $`a_{w,j}=-1`$. If $`w\nmid\ell`$, all $`z(s_U)=1`$, so $`y`$ can be chosen as $`1`$ and $`a_{w,j}=-1`$. At the target place $`u`$, a tuple supported on $`\{u,\bar u\}`$ has identity matrix at each component indexed by $`T`$, since every such index induces a prime outside that pair, so every $`M`$ constructed in [§5](#proof-5) (passing from compact coefficients to forms) has the needed intertwining property. This supplies the norm contractions with the unchanged original weight at $`u`$.


<a id="proof-7"></a>

### 7. Simultaneous eigenforms at the same typed level

Fix one approximating weight $`\nu`$ and let $`M_\nu=\mathcal A_\nu(I_a)^{K,\chi}`$. Evaluation at the finitely many representatives of $`\Gamma\backslash G_f/K`$ is injective: equivariance and the character recover a form at every $`\gamma ck`$ from its value at $`c`$. Thus $`M_\nu`$ is finite-dimensional.

The subgroup $`K\cap\ker\chi`$ is open, so it contains the integral product subgroup trivial at some finite set of places $`S`$. We may choose $`v\in S`$ and $`x,\bar x\notin S`$. Indeed the full integral subgroup supported at $`\{x,\bar x\}`$ lies in $`K\cap\ker\chi`$: it is trivial at $`v`$, its $`v`$-off-part is itself, and its $`x`$-off-part is $`1`$, so the definitions of $`K,V,\chi`$ verify the claim. Divide this direct factor out before choosing the basic neighborhood for the remaining open subgroup. Enlarge $`S`$ to include $`v`$ and to be conjugation invariant without inserting $`x`$ or $`\bar x`$.

For $`w,\bar w\notin S`$, the split Hecke operators preserve $`M_\nu`$. To check this even when $`K`$ was initially described by coupled conditions, factor it as $`K_S\times K^{\mathrm{int},S}`$: for $`k\in K`$, its away-$`S`$ part lies in $`K^{\mathrm{int},S}\subset K\cap\ker\chi`$, so its $`S`$-part lies in $`K`$. The Hecke operator commutes with the $`S`$-part and takes integral-invariant vectors to integral-invariant vectors at its own factor; on the other factors the operators commute. It therefore preserves both the level and the character.

Apply [spanning by Hecke eigenforms off a finite set](grh_le_span_is_spherical_off.md) conditionally as an existing draft premise, with $`V=I_a`$, weight $`\nu`$, subspace $`M_\nu`$, and this $`S`$. The preceding paragraphs check its finite dimension, pointwise invariance under the integral group trivial at $`S`$, and Hecke stability. Every form used in [§5](#proof-5) (passing from compact coefficients to forms) is consequently a finite linear combination of nonzero $`\chi`$-eigenforms at the same weight, each spherical off $`S`$ with a polynomial system $`Q`$. They retain the type at $`v`$ and are spherical at $`x,\bar x`$; the free exponents are unaffected. The seed construction in [§92](#proof-92) therefore applies to each of these simultaneous eigenforms.


<a id="proof-8"></a>

### 8. Two elementary ingredients for the seed

First the idempotent property already proved has the exact local consequence that its character cannot occur in induction from any proper parabolic. Let $`P=MN`$ be a proper parabolic in $`\mathrm{GL}_a(E_v)`$ and let $`\sigma`$ be any smooth representation of $`M`$, extended trivially across $`N`$. A vector $`h`$ in its normalized induction is a function with $`h(pg)=\delta_P(p)^{1/2}\sigma(p)h(g)`$. If $`h(gj)=\vartheta(j)h(g)`$ for $`j\in J_1`$, fix $`g`$. The unipotent group $`g^{-1}Ng`$ contains all $`1+eY(1-e)`$ for an idempotent $`e\ne0,1`$: take $`\mathrm{im}e`$ to be the first nonzero proper step of the conjugated flag and choose a complementary sum of its remaining blocks. [§2](#proof-2) (the character and its level) gives $`j\in J_1\cap g^{-1}Ng`$ with $`\vartheta(j)\ne1`$. But $`gj=ng`$ for $`n\in N`$, so $`h(gj)=h(g)`$, forcing $`h(g)=0`$. This holds for every $`g`$, hence $`h=0`$.

This absence also holds in every smooth subquotient of that induction. In characteristic zero the $`\vartheta`$-isotypic functor for compact $`J_1`$ is exact: to lift a $`\vartheta`$-vector across a surjection, choose any smooth lift and average $`\vartheta(j)^{-1}j`$ over $`J_1`$ with total mass $`1`$. For each lift this is a finite average, since both its stabilizer and $`\ker\vartheta`$ are open. The average maps to the original vector. Injections and kernels pose no issue. Thus any irreducible representation containing $`\vartheta`$ cannot be a subquotient of a proper parabolic induction. This proves the local cuspidality implication directly. It does not identify the global discrete summands of a weak base change; the geometric route below still has to produce the seed.

Second, the largest simultaneous eigenquotient used by the geometric route exists by finite-dimensional linear algebra. Suppose $`V=\bigoplus_{i\in I}V_i`$ is a finite sum of finite-dimensional $`\mathbb Q_\ell`$-spaces with continuous $`\Gamma`$-actions, and $`T_s`$ are endomorphisms preserving each summand and commuting with $`\Gamma`$. For arbitrary $`\theta_s\in k`$, put

```math
W=(k\otimes_{\mathbb Q_\ell}V)\Big/
\sum_s\mathrm{im}(1\otimes T_s-\theta_s).
```

The relation subspace is $`\Gamma`$-stable because the operators commute with the action; the induced action on $`W`$ is invertible, and the maps $`V_i\to W`$ span it over $`k`$. They intertwine the actions and turn $`T_s`$ into $`\theta_s`$. Every family of $`\mathbb Q_\ell`$-linear maps with these Hecke equations extends $`k`$-linearly and kills the displayed relation subspace, hence factors uniquely through $`W`$.

The quotient action is continuous, including when there are infinitely many Hecke operators. The relation space has a finite basis; write each basis vector as a finite linear combination of its generating relations. Adjoin the finitely many coefficients in these expressions and the finitely many $`\theta_s`$ appearing in the generating relations used there. They generate a finite extension $`L/\mathbb Q_\ell`$ in $`k`$. These basis vectors have coordinates in $`L`$, so the relation space is the extension of an $`L`$-subspace $`R_L\subset L\otimes V`$. It is $`\Gamma`$-stable over $`L`$: its extension to $`k`$ is stable, and membership in $`R_L`$ is detected by $`L`$-linear equations, which remain the same equations after scalar extension. Choose an $`L`$-basis extending a basis of $`R_L`$. The quotient matrices are blocks of conjugates by one fixed matrix of the original continuous matrices over $`\mathbb Q_\ell`$, so they are continuous. Scalar extension gives the claimed continuity on $`W`$. The dimension of $`W`$ may be zero or larger than $`a`$; nonvanishing, occurrence of the needed jumps, the killing polynomials, and rank $`a`$ require the remaining geometric and free-weight arguments.


<a id="proof-9"></a>

### 9. Arithmetic PEL data, including the finite cut degree

The arithmetic datum in the construction just specified can be constructed before proving geometric occurrence. Here is its construction; it does not assert existence of a model or of a cohomological eigenclass. We use [the existing square-minus-one and trace-one elements](grh_exists_i_c0.md), [the finite-character annihilator theorem](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md), and, only in the localization paragraph below, [finiteness of the ideal class group](../library/neukirch_algebraic_number_theory/assets/lib_class_group_finite_prime_to_ideal.md), conditionally as existing draft premises. The combinatorial and arithmetic arguments below are supplied inline.

Fix a complex embedding $`\tau_0:E\to\mathbb C`$ and put $`v_0=[\tau_0]`$ and $`s_0=\tau_0 i`$, where $`i:K_0\to E`$ remains the given algebra structure. There is a CM type $`\Psi`$ whose embedding at $`v_0`$ is $`\tau_0`$ and whose embedding at every other infinite place restricts to $`\bar s_0`$ on $`K_0`$. Indeed, each conjugate pair of embeddings restricts to the two distinct embeddings $`s_0,\bar s_0`$ of $`K_0`$; choose the member with restriction $`\bar s_0`$, except at $`v_0`$. In particular, with $`\beta=i(c_0)`$, one has $`\bar\beta=1-\beta`$, $`\Psi_v(\beta)=\Psi_{v_0}(\bar\beta)`$ for $`v\ne v_0`$, and $`\Psi_{v_0}(\beta)\ne\Psi_{v_0}(\bar\beta)`$.

First we prove the padding assertion for every $`c\in\mathcal O_E`$. Let $`b_1,\ldots,b_m`$ be a $`\mathbb Z`$-basis of $`\mathcal O_E`$, and set $`v=(c,b_1,\ldots,b_m)`$ and $`S=\sum_j\bar v_jv_j`$. Write

```math
(m+1)-S=\sum_{j=1}^m n_jb_j,\qquad n_j\in\mathbb Z.
```

The left side is fixed by conjugation, so $`\sum_j n_j(b_j+\bar b_j)=2((m+1)-S)`$. Put $`q=\sum_j n_j^2`$, and form the list $`A`$ consisting of $`1`$, the entries of $`v`$, the entries $`b_j+n_j`$, and $`q+1`$ zeros. Its length is $`L=2m+q+3`$, it spans $`\mathcal O_E`$ over $`\mathbb Z`$, and expansion of the squares gives

```math
\bar c c+3+\sum_{x\in A}\bar x x
=\bar c c+4+S+\sum_j\bar b_jb_j
 +2((m+1)-S)+q=L+3.
```

Thus $`c`$ has a padding to $`L+3`$ in the source's precise sense. Appending $`t`$ entries equal to $`1`$ gives a padding to $`L+3+t`$ for every $`t\ge0`$. Consequently there is a common bound beyond which both $`1`$ and $`\beta`$ have paddings to every integer.

We next construct the alternating form with denominator controlled at any finite set of primes. Write $`F=E^+`$, and take $`\mathbf i,\omega\in\mathcal O_E`$ with $`\mathbf i^2=-1`$, $`\bar{\mathbf i}=-\mathbf i`$, $`\omega+\bar\omega=1`$, and $`\omega\bar\omega=2`$ from the stated existing draft premise. Put $`y=\mathbf i\omega`$. Then $`y-\bar y=\mathbf i`$ is a unit, and $`\mathcal O_E=\mathcal O_F\oplus\mathcal O_Fy`$. To see the equality, for $`z\in\mathcal O_E`$ the elements

```math
v=(z-\bar z)/\mathbf i,\qquad u=z-vy
```

are integral and fixed by conjugation, so belong to $`\mathcal O_F`$. The relative trace matrix on the basis $`(1,y)`$ has determinant $`(y-\bar y)^2=-1`$. Its inverse is therefore integral. If $`\mathfrak C_F`$ is the absolute codifferent of $`F`$, trace transitivity and this integral inverse matrix show that the absolute codifferent of $`E`$ is

```math
\mathfrak C_E=\mathfrak C_F\mathcal O_E.
```

Indeed, requiring the absolute trace of $`z`$ times both basis elements and all their $`\mathcal O_F`$-multiples to be integral is equivalent to the two relative trace coordinates lying in $`\mathfrak C_F`$; the invertible integral trace matrix makes this equivalent to the two coordinates of $`z`$ lying in $`\mathfrak C_F`$.

For the prescribed finite set $`B`$, choose an integer $`k\ge 2`$ larger than the padding bound and every residue-field cardinality $`q_w`$ for $`w\in B`$. Put $`s=k!`$ and $`R=s+1`$. Each $`q_w`$ divides $`s`$, so the residue characteristic at each $`w\in B`$ divides $`s`$. Choose $`q_0\in\mathfrak C_F`$ whose image in $`\mathfrak C_F/\mathfrak p\mathfrak C_F`$ is nonzero at every prime $`\mathfrak p\mid s`$ of $`F`$. Such choices exist by the Chinese remainder theorem for the invertible fractional ideal $`\mathfrak C_F`$; each displayed quotient is a one-dimensional residue-field space. We may replace $`q_0`$ by an element of $`q_0+s\mathfrak C_F`$ with any prescribed signs at all real embeddings of $`F`$. Here is an elementary justification of the sign assertion: the image of any nonzero fractional ideal in $`F\otimes_{\mathbb Q}\mathbb R\simeq\mathbb R^{[F:\mathbb Q]}`$ is a full lattice. A bounded fundamental parallelepiped gives lattice points in every sufficiently enlarged open orthant. Choose a lattice vector $`t\in s\mathfrak C_F`$ in the desired orthant; $`q_0+Nt`$ has the desired signs for all sufficiently large positive integers $`N`$. The image in each quotient at $`\mathfrak p\mid s`$ is unchanged.

Choose these signs so that $`\xi=\mathbf i(q_0+Nt)`$ has positive imaginary part at every embedding in $`\Psi`$. Then $`\bar\xi=-\xi`$, $`\xi\in\mathfrak C_E`$, and the integral ideal $`\xi\mathfrak D_E`$ is prime to $`s`$, where $`\mathfrak D_E=\mathfrak C_E^{-1}`$. The last assertion follows because $`q_0+Nt`$ generates $`\mathfrak C_F`$ locally at every prime over $`s`$. Thus there exist $`c\in\mathcal O_E`$ and $`d\in\mathfrak D_E`$ such that $`sc-1=d\xi`$. We have also proved $`\psi_f(\xi u)=1`$ for every $`u\in\widehat{\mathcal O}_E`$, by the stated character-annihilator premise.

Put $`\eta=R^2\xi`$ and $`L_0=\widehat{\mathcal O}_E^{\,a}`$. Define on the additive group of finite adelic vectors

```math
e(x,z)=\psi_f\!\left(\eta\sum_j\bar z_jx_j\right).
```

This is a bicharacter and is alternating: the relative trace to $`F`$ of $`\eta\sum_j\bar x_jx_j`$ is zero, so its absolute finite-adelic character is $`1`$. The annihilator theorem identifies

```math
L_0^\perp=(\eta\mathfrak D_E)^{-1}L_0.
```

It contains $`L_0`$. Set $`T=L_0^\perp/L_0`$, viewed inside $`\mathbb A_{E,f}^{\,a}/L_0`$. This is finite of order $`\mathrm{Norm}(\eta\mathfrak D_E)^a`$. The order is prime to $`s`$ because both $`R`$ and $`\xi\mathfrak D_E`$ are; in particular it is odd. The induced alternating pairing on $`T`$ is nondegenerate. This follows also directly by applying the local annihilator identity twice: the annihilator of $`L_0^\perp`$ is $`L_0`$.

The subgroup $`R^{-1}L_0/L_0`$ of $`T`$ is isotropic, since the factor $`R^2`$ cancels its two denominators. Extend it to a maximal isotropic subgroup $`\Lambda\subseteq T`$. This is self-annihilating: if $`x\in\Lambda^\perp`$, the subgroup generated by $`\Lambda`$ and $`x`$ is still isotropic, since $`e(x,x)=1`$ and all cross pairings are $`1`$; maximality gives $`x\in\Lambda`$. Its lift to the adelic vectors is likewise self-annihilating, since it contains $`L_0`$ and hence any vector annihilating it already belongs to $`L_0^\perp`$. The subgroup $`\Lambda`$ contains every element of $`\mathbb A_{E,f}^{\,a}/L_0`$ killed by $`R`$, exactly as required in the PEL datum.

Here is the finite cut degree argument needed to finish that datum. For a finite variable set $`J`$, an integer $`R\ge1`$, and any function $`\sigma:\mathbb N\to\mathbb N`$, there exists $`d`$ such that every monomial ideal omitting at most $`\sigma(j)`$ monomials of degree $`R^j`$ for $`j\le d`$ has the same bound for every $`j`$. Monomial ideals satisfy the ascending chain condition. One direct proof is Dickson's argument: from any infinite sequence in $`\mathbb N^J`$, successively pass to an infinite subsequence nondecreasing in each coordinate; an infinite sequence of natural numbers always has an infinite nondecreasing subsequence, since either a value repeats infinitely or every tail is unbounded. Thus some earlier exponent divides a later one, which precludes selecting a newly added monomial at every stage of a strictly ascending chain.

Use induction toward larger monomial ideals $`M`$. If $`M`$ satisfies all bounds, so does every larger ideal. Otherwise choose an index $`j`$ where it fails. There are finitely many degree-$`R^j`$ monomials outside $`M`$. Every larger ideal $`M'`$ satisfying the bound at $`j`$ must contain at least one of them, say $`x^\alpha`$; hence $`M'\supseteq M+(x^\alpha)`$, a strictly larger ideal. The induction hypothesis supplies a finite checking bound for each of the finitely many ideals $`M+(x^\alpha)`$. The maximum of those bounds and $`j`$ works for $`M`$. Starting at the zero monomial ideal proves the assertion.

Apply it with $`J`$ the underlying finite set of $`T`$ and

```math
\sigma(j)=\left\lfloor\sqrt{\#\{x\in\mathbb A_{E,f}^{\,a}/L_0:R^jx\in T\}}\right\rfloor.
```

These sets are finite: multiplication by $`R^j`$ is surjective, with finite kernel $`R^{-j}L_0/L_0`$, and $`T`$ is finite. This is exactly the source's theta rank function. Choose a checking degree $`d`$ and put $`N=R^{d+1}|T|`$. Since $`R=s+1`$ and $`|T|`$ are both prime to $`s`$, so is $`N`$. Thus no residue characteristic at a place in $`B`$ divides $`N`$. For any nonzero level $`\mathfrak n\in\mathcal O_E`$ divisible by $`N`$, and any $`j\le d`$, the implication $`R^jx\in T\Rightarrow\mathfrak n x=0`$ holds, because $`|T|`$ kills $`T`$ and $`|T|R^j`$ divides $`N`$. Along with the two paddings to $`R`$, the preceding construction verifies all the algebraic fields of the arithmetic PEL data with rank $`a`$, parameter $`r=R`$, degree $`d`$, alternating parameter $`\eta`$, and $`\beta=i(c_0)`$.

It also verifies the stipulated good-prime conditions. A safe prime $`w`$ for $`\mathfrak n`$ means: its restriction $`y`$ to $`K_0`$ satisfies the splitting criterion, $`\mathfrak n\notin w`$, and $`\mathfrak n`$ lies in no prime over $`\bar y`$. Since $`R|T|`$ divides $`\mathfrak n`$, neither $`R`$ nor $`|T|`$ belongs to $`w`$. Choose the integer $`b`$ from the splitting criterion and let $`p`$ be the rational residue characteristic. Then $`p,\beta-b\in w`$, and $`\beta-b`$ and $`\bar\beta-b`$ are coprime, since the Bezout identity in $`\mathcal O_{K_0}`$ remains one in $`\mathcal O_E`$. Every prime containing $`(p,\bar\beta-b)`$ lies over $`\bar y`$: [§1](#proof-1) (splitting and auxiliary places) gives exactly the two primes $`y,\bar y`$ over $`p`$, and $`\bar c_0-b`$ lies only in $`\bar y`$. Thus $`\mathfrak n`$ is prime to $`w(p,\bar\beta-b)`$. Finally [§1](#proof-1) (splitting and auxiliary places) provides another prime over $`y`$ distinct from $`w`$; it contains both $`p`$ and $`\beta-b`$. These are precisely the good-prime clauses in the construction just specified.

For clarity, the localization required later has no extra arithmetic obstruction. For any set $`\mathcal S`$ of nonzero primes of $`\mathcal O_E`$, put

```math
M=\bigcap_{w\in\mathcal S}(\mathcal O_E\setminus w),\qquad A=M^{-1}\mathcal O_E.
```

If $`\mathcal S`$ is nonempty then $`0\notin M`$, and $`A\subset E`$ is defined. Every prime in $`\mathcal S`$ survives in $`A`$. Conversely, if $`q\notin\mathcal S`$, finiteness of the class group gives $`q^h=(x)`$ for some $`h>0`$ and $`x\in\mathcal O_E\setminus\{0\}`$. All prime divisors of $`x`$ equal $`q`$, so $`x\in M\cap q`$ and $`q`$ disappears. Thus the surviving nonzero primes are exactly $`\mathcal S`$, even when $`\mathcal S`$ is infinite. Taking $`\mathcal S`$ to be the safe primes, with the auxiliary prime $`t`$ safe, gives the nonempty localization used in the source. If a valuation ring of $`\Omega`$ lies above a safe prime, it contains $`A`$: every denominator from $`M`$ is a unit in that valuation ring. This proves the exact base-ring inclusion needed for a model's good-reduction argument; it does not construct such a model.


<a id="proof-10"></a>

### 10. The algebraic engine of weighted Hecke-word occurrence

This continuation establishes the coefficient extraction and Schur–Lagrange calculation used in the construction just specified, and the exact finite-dimensional contradiction into which they fit. These are inline arguments, not invocations of that declaration. The existence of the regular test function, the marked-to-definite equality, and the representation with the required character are still obligations; the conditional implication at the end of this subsection does not assert any of them.

First, words in the Hecke operators require no commutativity assumption. If operators $`T_s`$ on a complex vector space have a common nonzero vector $`\phi`$ with $`T_s\phi=\theta_s\phi`$, induction on the length of an ordered word $`L`$ gives

```math
T_L\phi=\left(\prod_{s\text{ in }L}\theta_s\right)\phi.
```

The empty word acts as the identity. Thus every finite word combination $`C=\sum_L c_LT_L`$ with $`\sum_Lc_L\prod_{s\text{ in }L}\theta_s=1`$ satisfies $`C\phi=\phi`$. The same statement holds in the Hecke algebra before applying its action. In particular the occurrence definition does not require an eigensystem on the entire form space.

Here is coefficient extraction with exactly the variables arising from marked points. Put $`\Sigma=\mathrm{Hom}(E,\mathbb C)`$, fix a positive integer $`N`$, and take an integral basis $`b_1,\ldots,b_d`$ of $`\mathcal O_E`$, where $`d=[E:\mathbb Q]`$. The matrix $`(\tau(b_j))_{\tau,j}`$ is invertible: its squared determinant is the nonzero discriminant of the basis, since $`E/\mathbb Q`$ is separable. Consequently the points

```math
\bigl(\tau(2\alpha_i)\bigr)_{1\le i\le N,\,\tau\in\Sigma},
\qquad \alpha\in\mathcal O_E^N,
```

are Zariski dense in $`\mathbb C^{N|\Sigma|}`$. Indeed, substitution $`\alpha_i=\sum_j n_{ij}b_j`$ is an invertible complex linear change of variables, followed by the nonzero scaling $`2`$. A polynomial vanishing at all resulting points becomes a polynomial vanishing on $`\mathbb Z^{Nd}`$, hence is zero by induction on the number of variables and the fact that a nonzero one-variable polynomial has finitely many roots. The argument also applies to polynomial coefficients in an additional formal variable $`X`$, by comparing powers of $`X`$.

Let $`\mathcal B`$ be a finite set. For each $`b\in\mathcal B`$ and $`\tau\in\Sigma`$, let $`x_{b,\tau}`$ be a multiset of $`a`$ elements of $`\mathbb C[X]`$. Let $`\Lambda:(\mathbb C[X])^{\mathcal B}\to\mathbb C`$ be any complex linear map. Suppose

```math
\Lambda\left(b\longmapsto
\prod_{i=1}^N\prod_{\tau\in\Sigma}
\prod_{t\in x_{b,\tau}}(1-\tau(2\alpha_i)t)\right)=0
\quad(\alpha\in\mathcal O_E^N).
```

For each $`\tau`$, let $`q_\tau`$ be a polynomial in the $`a`$ coefficient variables $`c_0,\ldots,c_{a-1}`$, of total degree at most $`N`$. Denote by $`q_\tau[x]`$ its value on the coefficients below the leading coefficient of $`\prod_{t\in x}(T-t)`$. Then

```math
\Lambda\left(b\longmapsto\prod_{\tau\in\Sigma}q_\tau[x_{b,\tau}]\right)=0.
```

To prove this, replace each $`\tau(2\alpha_i)`$ by an independent variable $`A_{i,\tau}`$. Applying $`\Lambda`$ coefficientwise to the displayed finite polynomial and using the density just proved shows that every coefficient is zero. The factor indexed by $`(i,\tau)`$ is $`\sum_{k=0}^a(-1)^ke_k(x_{b,\tau})A_{i,\tau}^k`$. Hence $`\Lambda`$ kills every product of at most $`N`$ elementary symmetric functions in each block $`\tau`$: assign its factors to distinct slots $`i`$, and take degree zero at unused slots. The coefficient variables are $`c_{a-k}=(-1)^ke_k`$, so expansion of the $`q_\tau`$ proves the assertion. This slot argument explains why a bound on coefficient-polynomial total degree, rather than on its weighted degree as a symmetric function, is the required bound on the number of marked points. A sum of these degrees plus one, as chosen in the source, is sufficient.

Next let $`l=(l_0,\ldots,l_{a-1})`$ be any tuple of nonnegative integers; distinctness is not needed. There is a polynomial $`S_l`$ in the coefficients of a monic degree-$`a`$ polynomial with

```math
S_l(r)\,V(r)=\det(r_i^{l_j})_{0\le i,j< a},
\qquad V(r)=\det(r_i^j)_{0\le i,j< a}.
```

One construction, matching the generic Schur polynomial, is to divide $`T^{l_j}`$ by the generic monic polynomial and take the determinant of the coefficients of the remainders in degrees $`0,\ldots,a-1`$. Evaluating the remainders at $`r_i`$ gives the matrix identity whose determinant is the displayed formula. This also proves that $`S_l`$ is a polynomial in coefficient variables, including at repeated roots. It may be zero when the $`l_j`$ repeat.

Suppose now that $`r_0,\ldots,r_{a-1}`$ are distinct, put

```math
L_i(T)=\prod_{k\ne i}\frac{T-r_k}{r_i-r_k},
```

and let $`r^{(i)}(X)`$ be $`r`$ with its $`i`$th entry replaced by $`Xr_i`$. The exact identity is

```math
\sum_i L_i(Xr_i)S_l(r^{(i)}(X))
=S_l(r)\sum_jX^{l_j}.
```

Indeed, $`V(r^{(i)}(X))=L_i(Xr_i)V(r)`$. Multiplication of the desired identity by the nonzero constant $`V(r)`$ reduces it to the determinant expansion. In the $`i`$th summand each permutation term gains $`X^{l_{\pi(i)}}`$; summing over $`i`$ replaces this by $`\sum_jX^{l_j}`$ independently of the permutation. No division by $`S_l(r)`$ occurs. Polynomial identities preserve the calculation when some scaled roots coincide.

We record how this identity detects the precise Hodge exponent. Write $`h_E=|V_E^\infty|`$, let $`s_0:K_0\to\mathbb C`$, and let $`\Sigma_+=\{\tau:\tau i=s_0\}`$. Choose the CM type $`\Psi`$ of [§9](#proof-9) (arithmetic PEL data, including the finite cut degree) with distinguished embedding $`\sigma=\Psi_{v_0}\in\Sigma_+`$; at each other infinite place $`\Psi_v`$ restricts to $`\bar s_0`$. Let $`m\ge0`$, and for each $`\tau\in\Sigma_+`$ choose a nonnegative tuple $`l_\tau`$. For a multiset $`r`$ of $`a`$ roots define

```math
q_\tau[r]=
\begin{cases}
S_{l_\tau}(r),&\tau\in\Sigma_+,\\
(\prod_{r_j\in r}r_j)^m,&\tau\notin\Sigma_+.
\end{cases}
```

The second case is the coefficient polynomial $`((-1)^ac_0)^m`$; because $`a`$ is odd this is $`(-c_0)^m`$, exactly as in the source. For any separable degree-$`a`$ polynomial $`P`$ over $`E`$, write $`r_{\tau,j}`$ for its roots at $`\tau`$. For the marking $`i`$ at $`\sigma`$, form $`x_{i,\tau}(X)`$ by the Lie-root scaling rule: at $`\sigma`$ scale only $`r_{\sigma,i}`$ by $`X`$; at $`\bar\sigma`$ scale all roots except the conjugate of that root; at $`\Psi_v`$ for $`v\ne v_0`$ scale every root; at $`\bar\Psi_v`$ scale none. Put

```math
D=m\bigl((a-1)+a(h_E-1)\bigr)=m(ah_E-1),
\qquad F(P)=\prod_{\tau\in\Sigma}q_\tau[r_\tau].
```

All determinant factors except the one at $`\sigma`$ contribute the common factor $`X^D`$: their contributions are $`m(a-1)`$ at $`\bar\sigma`$ and $`ma`$ at each of the other $`h_E-1`$ selected embeddings. The remaining factors are constant except $`S_{l_\sigma}(r_\sigma^{(i)}(X))`$. Therefore the proved identity gives

```math
\sum_i L_i(Xr_{\sigma,i})
\prod_\tau q_\tau[x_{i,\tau}(X)]
=F(P)X^D\sum_jX^{l_{\sigma,j}}.
```

For $`d_*=D+l_{\sigma,j_*}`$, the coefficient on the right is $`M F(P)`$, where $`M=\#\{j:l_{\sigma,j}=l_{\sigma,j_*}\}>0`$. Thus the normalized weight

```math
\omega(P,i)=\frac1M[X^{d_*}]\left(
L_i(Xr_{\sigma,i})\prod_\tau q_\tau[x_{i,\tau}(X)]\right)
```

satisfies $`\sum_i\omega(P,i)=F(P)`$. This proves both the multiplicity denominator and its nonvanishing, including coincident exponents. If $`k_{\sigma,j}`$ are the unshifted jump exponents and $`l_{\sigma,j}=m+k_{\sigma,j}\ge0`$, then

```math
d_*=D+l_{\sigma,j_*}=ah_Em+k_{\sigma,j_*}.
```

In particular the common shift is $`\mu=ah_Em`$, not $`m`$. A common $`m`$ exists for all these finitely many exponents. This is the nonnegative exponent calculation in the occurrence source, independently of a representation-theoretic interpretation of $`F`$.

We use the following conditional occurrence implication; [§11](#proof-11)–19 discharge all its auxiliary hypotheses before it is applied. Suppose $`V`$ is a finite-dimensional definite form space carrying the Hecke action and containing $`\phi`$ as above. Suppose its coefficient representation $`\xi`$ has $`\mathrm{tr}\xi(y^{-1})=F(P_y)`$ for all regular $`y`$. Suppose a Hecke element $`B`$ can be chosen such that $`A=BC`$ satisfies $`A^r\phi\ne0`$ for every $`r\ge1`$ and every $`A^r`$ is regular and has the stipulated left cuspidal type. Suppose also the following two count formulas have been proved for those powers: the trace of $`A^r`$ on $`V`$ is its definite orbit sum with weight $`\omega`$, and that orbit sum equals its marked orbit sum; both unweighted supports are finite. These are hypotheses of this implication; their required instances are supplied in [§11](#proof-11)–19.

If every Hecke element times $`C`$ were null at weight $`d_*`$ in the exact sense of Hecke nullity, then every $`A^r=(BC)^{r-1}BC`$ would be null there. For each fixed $`r`$, its null equations, finite support, and the coefficient-extraction argument apply with

```math
\Lambda(H)=\sum_{b\text{ in marked support}}
\frac{\mathfrak c(\mathrm{marked},A^r,1)(b)}M
[X^{d_*}]\bigl(L_{i_b}(Xr_{\sigma,i_b})H(b)\bigr).
```

Here $`\mathfrak c(\mathrm{marked},f,\omega)(b)`$ denotes the marked rational-orbit count with Hecke input $`f`$, weight $`\omega`$ and orbit $`b`$, explicitly specified in [§13](#proof-13); thus $`\mathfrak c(\mathrm{marked},A^r,1)(b)`$ is its unweighted value. The $`x_{b,\tau}`$ are the Lie-root multisets of $`P_b`$ and the marking $`i_b`$. All these data and the finite support are fixed before varying $`\alpha`$. By the definition of the local-term polynomial, the null equations say exactly that this $`\Lambda`$ kills the product families in the coefficient-extraction lemma. It follows that the marked orbit sum with weight $`\omega`$ is zero. The two assumed count formulas then give $`\mathrm{tr}(A^r|V)=0`$ for every $`r\ge1`$.

Let $`n=\dim V>0`$. Newton's identities applied successively for $`1\le r\le n`$ show that every coefficient below the leading coefficient of $`\det(T-A)`$ is zero: if $`p_r=\mathrm{tr}(A^r)=0`$, the recursion $`r e_r=\sum_{j=1}^r(-1)^{j-1}e_{r-j}p_j`$ gives $`e_r=0`$, since the field has characteristic zero. Cayley–Hamilton yields $`A^n=0`$, contradicting $`A^n\phi\ne0`$. Thus those precise hypotheses imply weighted word occurrence. This closes the purely algebraic implication with no semisimplicity or spectral positivity assumption; it does not close its regular-test and orbit-count hypotheses.


<a id="proof-11"></a>

### 11. The local character projector used by the regular test

One part of the regular-test construction also has a direct elementary proof. Let $`G`$ be a locally profinite group, $`J\subseteq G`$ compact open, $`\chi:J\to\mathbb C^\times`$ a smooth character, and $`K\subseteq J\cap\ker\chi`$ compact open. In the compactly supported convolution algebra, write $`e_K`$ for normalized averaging over $`K`$ and $`e_\chi=\int_J\chi(j)^{-1}[j]\,dj`$, with $`J`$ assigned mass one. For $`t\in G`$ and central $`z\in G`$, put

```math
b=e_\chi*[zt]*e_K.
```

It is bi-$`K`$ invariant, is compactly supported in $`JztK`$, and sends every smooth representation's $`K`$-fixed vectors to its $`\chi`$-eigenvectors under $`J`$. The left invariance and eigenvector property follow by changing variable $`j\mapsto j_0^{-1}j`$ in the integral; the right invariance follows from $`e_K`$. Every integral on a fixed smooth vector is a finite sum, so no topological vector-space assumption is used. More explicitly, on a $`K`$-fixed vector $`x`$ choose an open subgroup

```math
U\subseteq J\cap\ker\chi\cap tKt^{-1}.
```

The function $`j\mapsto\chi(j)^{-1}\pi(jzt)x`$ is constant on right $`U`$-cosets. Thus

```math
\pi(b)x=\frac1{[J:U]}\sum_{j\in J/U}\chi(j)^{-1}\pi(jzt)x.
```

If a complex linear map $`T`$ and a vector $`y`$ satisfy $`T\pi(jt)x=\chi(j)y`$ for every $`j\in J`$, then centrality of $`z`$ gives

```math
T\pi(z^{-1})\pi(b)x
=\frac1{[J:U]}\sum_{j\in J/U}\chi(j)^{-1}T\pi(jt)x=y.
```

In particular, taking $`t=z=1`$, $`T=1`$ and $`x=y`$ a $`\chi`$-eigenvector gives $`\pi(b)x=x`$. This proves the character projector with its normalization. The adelic level, positive integral support, dominant Iwahori operator at the other place, and regularity of every positive power are established in §12.


<a id="proof-12"></a>

### 12. Construction of the regular test function

The regular-test assertion isolated in [§11](#proof-11) (the local character projector used by the regular test) is established here, conditional only on the existing draft [invertibility theorem](../library/vigneras_pro_p_iwahori/assets/lib_pro_p_iwahori_hecke_invertible.md) for the pro-$`p`$ Iwahori Hecke algebra. This is an exact local-field hypothesis match, not an invocation of a regular test-function assertion. The argument also proves the special, untwisted diagonalization needed for regularity; no twisted-conjugacy assertion is taken as a premise.

Use the notation of the test-vector conditions: $`w_0,w_1`$ are split places with disjoint conjugate pairs, $`K=K(\mathfrak N)`$ is the principal level, $`J\subseteq\mathrm{GL}_a(\mathcal O_{E_{w_0}})`$ carries $`\chi`$, and $`0\ne\phi`$ is $`K`$-fixed, is a $`\chi`$-eigenvector at $`w_0`$, and is fixed by $`\mathrm{GL}_a(\mathcal O_{E_{w_1}})`$ at $`w_1`$. The local inverse images of $`K`$ lie in $`J`$ at $`w_0`$ and in the pro-$`p`$ Iwahori $`I`$ at $`w_1`$. At $`w_0`$ they lie in $`\ker\chi`$, because they both fix the nonzero vector $`\phi`$ and act on it by $`\chi`$. The conjugate places $`\bar w_0,\bar w_1`$ do not divide $`\mathfrak N`$. Write $`\lambda_w(g)`$ for the split embedding, equal to $`g^{-\mathsf T}`$ at $`w`$, to the conjugate of $`g`$ at $`\bar w`$, and to $`1`$ elsewhere. Write $`\delta_w`$ for inverse transpose of the $`w`$-component, so $`\delta_w\lambda_w=1`$. Let $`C`$ be any Hecke element supported on unitary similitudes with $`\delta_{w_1}=1`$ and satisfying $`C\phi=\phi`$. Write $`\pi`$ for the given representation.

First choose a uniformizer $`\varpi`$ of $`F=E_{w_1}`$ and put $`t_i=\varpi^{-i}`$ for $`0\le i< a`$. Use the multiplicative absolute value $`v`$ with $`v(\varpi)<1`$, so $`v(t_i)`$ is strictly increasing. On the smooth vectors of the local representation, the operator

```math
U_t x=e_I\pi(\lambda_{w_1}(\mathrm{diag}(t)))x
\quad(x\in W^I)
```

is injective. Indeed the existing draft invertibility theorem applies to the nonarchimedean local field $`F`$, to its pro-$`p`$ Iwahori $`I`$, and to complex coefficients. With Haar measure giving $`I`$ mass one, let $`T_t`$ be the characteristic function of $`I\mathrm{diag}(t)I`$. If $`r=[I:I\cap\mathrm{diag}(t)I\mathrm{diag}(t)^{-1}]`$, then decomposing that double coset into $`r`$ right $`I`$-cosets gives $`\pi(T_t)x=rU_t x`$. The invertibility of $`T_t`$ in the complex Hecke algebra gives injectivity, since $`r`$ is a positive integer. Averaging and convolution are finite sums on smooth vectors: the integrands are locally constant on compact sets. Thus they act on the algebraic vector space, without any completion. Every $`I`$-fixed vector is locally smooth because $`I`$ is open.

We verify the adelic realization of both averaging operators. If $`w`$ is split and $`\bar w\nmid\mathfrak N`$, each $`k\in K`$ factors as

```math
k=\lambda_w(\delta_w(k))k',\qquad
\lambda_w(\delta_w(k))\in K,
```

where $`k'`$ centralizes the entire image of $`\lambda_w`$. At $`w`$ the displayed factor has the same component as $`k`$. At $`\bar w`$ it is integral with integral inverse; there is no congruence requirement there. At every other place it is $`1`$. It therefore lies in $`K`$. To check centralization, the $`w`$-component of $`k'`$ is $`1`$, and its $`\bar w`$-component is scalar: this follows directly from the similitude relation $`k^{\mathsf H}k=c\,1`$. All other components of $`\lambda_w`$ are $`1`$.

The character average of [§11](#proof-11) (the local character projector used by the regular test), with $`t=z=1`$ at $`w_0`$, consequently defines a Hecke element $`B_0`$ with support in $`\lambda_{w_0}(J)`$. Explicitly choose an open subgroup of $`J`$ contained in $`\ker\chi`$ and in $`\lambda_{w_0}^{-1}(K)`$ and use the normalized finite sum over its right cosets. Its action on every $`K`$-fixed vector is $`e_\chi`$ at $`w_0`$. Its coset function is left $`K`$-invariant by the factorization just proved: the local factor belongs to $`\ker\chi`$, and the remaining factor commutes with the summands and fixes the input. Its support consists of integral unitary matrices with integral inverse, hence belongs to the source's semigroup $`GU^+`$, defined by integrality of the inverse. Moreover $`B_0\phi=\phi`$, and $`B_0`$ sends $`K`$-fixed vectors to $`\chi`$-eigenvectors. Put $`D=B_0C`$. Its support still has $`\delta_{w_1}=1`$, and $`D\phi=\phi`$.

Choose a positive rational integer $`N`$ clearing the denominators of both $`\lambda_{w_1}(\mathrm{diag}(t))`$ and its inverse in the finite adeles. Such an $`N`$ exists: there are finitely many nonintegral entries and only finitely many places of nonintegrality, and a sufficiently divisible rational integer makes all these entries integral. Put $`z=N^{-1}1`$, a central rational similitude. Then $`z\lambda_{w_1}(\mathrm{diag}(t))`$ has integral inverse and belongs to $`GU^+`$. The trivial-character version of the finite average, over $`I`$ at $`w_1`$, gives a Hecke element $`B_1`$ supported in

```math
\lambda_{w_1}(I)z\lambda_{w_1}(\mathrm{diag}(t)).
```

For this finite sum take an open subgroup of $`I`$ contained in $`\lambda_{w_1}^{-1}(K)`$ and in $`\mathrm{diag}(t)\lambda_{w_1}^{-1}(K)\mathrm{diag}(t)^{-1}`$. The same level factorization proves left $`K`$-invariance. Multiplication on the left by $`\lambda_{w_1}(I)`$ preserves the integrality of the inverse. On every $`K`$-fixed, $`I`$-fixed vector $`x`$, its action is exactly $`\pi(z)U_t x`$; on every $`K`$-fixed vector its image is $`I`$-fixed. Centrality of $`z`$ and injectivity of $`U_t`$ show that $`B_1`$ is injective on the $`K`$-fixed, $`I`$-fixed vectors.

Every element in the support of $`D`$ commutes with $`\lambda_{w_1}(g)`$ for every $`g`$: its $`w_1`$-component is $`1`$ and its conjugate component is scalar by the similitude relation. It also commutes with $`z`$. Therefore $`D`$ commutes with $`B_1`$. Taking $`B=B_1B_0`$ gives $`BC=B_1D`$ and

```math
(BC)^m\phi=B_1^mD^m\phi=B_1^m\phi\ne0\qquad(m\ge0).
```

Here $`\phi`$ is $`I`$-fixed, and induction uses preservation of both the $`K`$-fixed and $`I`$-fixed spaces and the injectivity just proved.

Put $`A=BC=B_1B_0C`$ and fix $`m\ge1`$. In any representation $`\rho`$ of $`G`$, take a $`K`$-fixed vector $`x`$. The vector $`v=\rho(CA^{m-1})x`$ is $`K`$-fixed because Hecke elements preserve the $`K`$-fixed space. Write $`\lambda=\lambda_{w_0}`$. In the normalized average for $`\rho(B_0)v`$ from [§11](#proof-11), left multiplication by $`j\in J`$ permutes the cosets $`tU`$ of the averaging subgroup. The summand is independent of the representative since $`\chi`$ is trivial on $`U`$ and $`\lambda(U)\subseteq K`$ fixes $`v`$. Reindexing by $`sU=jtU`$ replaces the weight by $`\chi(j^{-1}s)^{-1}=\chi(j)\chi(s)^{-1}`$. Thus $`\rho(\lambda(j))\rho(B_0)v=\chi(j)\rho(B_0)v`$. Every summand of $`B_1`$ commutes with $`\lambda(j)`$ because its scalar factor is central and its other factors are supported on the disjoint pair at $`w_1`$. Applying $`\rho(B_1)`$ gives $`\rho(\lambda(j))\rho(A^m)x=\chi(j)\rho(A^m)x`$.

Now take the left permutation representation on $`\mathbb C[G/K]`$ and let $`x=e_K`$ be the basis vector at the identity coset, which $`K`$ fixes. By [§90.1](#proof-90-part-1), the coefficient of $`e_{gK}`$ in $`\rho(A^m)e_K`$ is the Hecke coset coefficient $`h(gK)`$ of $`A^m`$. Reading the eigenvector identity at $`\lambda(j)gK`$ gives $`h(gK)=\chi(j)h(\lambda(j)gK)`$. Hence $`h(\lambda(j)gK)=\chi(j)^{-1}h(gK)`$, the transformation law used in [§13](#proof-13).

It remains to prove regularity of every positive power. We supply the needed matrix argument. For a positive integer $`a`$, let $`I\subseteq\mathrm{GL}_a(F)`$ reduce to the upper unitriangular group. An element $`h\in I`$ has a factorization $`h=ULD`$, where $`U`$ is upper unitriangular over $`\mathcal O_F`$, $`L`$ is lower unitriangular with entries below the diagonal in the maximal ideal, and $`D`$ is diagonal with entries in $`1+\mathfrak p_F`$. This follows by Gaussian elimination starting at the bottom right: each trailing principal minor is $`1`$ modulo $`\mathfrak p_F`$, so every pivot is a unit; reducing the resulting factorization gives $`\bar L=\bar D=1`$. If $`s`$ has weakly increasing values $`v(s_i)`$, both $`\mathrm{diag}(s)U\mathrm{diag}(s)^{-1}`$ and $`\mathrm{diag}(s)^{-1}LD\mathrm{diag}(s)`$ lie in $`I`$, by their entrywise valuations. Consequently

```math
(I\mathrm{diag}(t)I)(I\mathrm{diag}(s)I)
\subseteq I\mathrm{diag}(ts)I
```

for dominant $`t,s`$. For strictly dominant tuples the pointwise product is strictly dominant. Hence the union of strictly dominant double cosets is closed under multiplication. The $`w_1`$ dual component of the support of $`BC`$ is in such a double coset, with tuple $`Nt`$; multiplication by the common scalar $`N`$ does not change strictness. The same holds for the support of every positive power and its right $`K`$-cosets, since $`\delta_{w_1}(K)\subseteq I`$.

Every matrix $`g\in I T I`$, $`T=\mathrm{diag}(s)`$ strictly dominant, has separable characteristic polynomial. Here is a compactness proof with no assumption about the characteristic polynomial. Define subgroups $`H_j=\{a:T^jaT^{-j}\in I\}`$ for $`j\in\mathbb Z`$, and $`X(k)=T^{-1}k^{-1}gk`$ for $`k\in I`$. Each $`H_j`$ is closed. If $`g=k_0Tr_0`$ then $`X(k_0)=r_0k_0\in I=H_0`$. Suppose $`X(k)\in H_j`$ for $`0\le j\le q`$. Its $`ULD`$ factorization gives an upper unitriangular $`u`$ such that $`T^{-1}u^{-1}X(k)T\in I`$. Also $`u\in H_j`$ for all $`j\ge0`$. Put $`b=u^{-1}X(k)`$. Then $`b\in H_j`$ for $`-1\le j\le q`$ and $`b\in I`$. Direct multiplication gives

```math
X(kb^{-1})=T^{-1}bT\,u\in H_j\qquad(0\le j\le q+1).
```

Induction therefore produces every nonnegative interval. To extend leftwards, suppose a $`k`$ works on $`[-p,q+1]`$ and put $`b=TX(k)T^{-1}\in I`$. Then $`X(kb)=b`$, and $`b\in H_j`$ whenever $`X(k)\in H_{j+1}`$. Induction on $`p`$ gives a $`k`$ for every interval $`[-p,q]`$. Thus the closed sets $`\{k\in I:X(k)\in\bigcap_{|j|\le r}H_j\}`$ are nonempty and nested. The group $`I`$ is compact, so some $`k`$ belongs to all of them. For $`i\ne j`$, integrality of every $`T^mX(k)T^{-m}`$ gives

```math
v(X(k)_{ij})\,v(s_i/s_j)^m\le1\qquad(m\in\mathbb Z).
```

Strictness forces $`X(k)_{ij}=0`$. Therefore $`k^{-1}gk=T\mathrm{diag}(d)`$ with $`\mathrm{diag}(d)\in I`$. The values of its diagonal entries are the distinct $`v(s_i)`$; its eigenvalues are distinct. This proves separability, including rank one.

Finally, a nonzero coset coefficient of $`(BC)^r`$ at $`x^{-1}y^{-1}x`$ requires an element of its support in that right $`K`$-coset. Its dual component at $`w_1`$ lies in the strictly dominant union. The preceding argument makes that local matrix separable. Inverse transpose of $`x^{-1}y^{-1}x`$ is conjugate to $`y^{\mathsf T}`$ over $`E_{w_1}`$, so its characteristic polynomial is the scalar extension of $`P_y`$. A repeated root over $`E`$ remains repeated after this extension. Thus $`P_y`$ is separable, proving exactly regularity of the Hecke element for every $`r\ge1`$.

This closes the first temporary hypothesis about $`B`$ in [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence), with the stated conditional use of the existing draft local Hecke-invertibility theorem. The count identities and the character formula used with it are established in [§13](#proof-13)–18.


<a id="proof-13"></a>

### 13. Marked-to-definite comparison with the precise support hypotheses

We prove the comparison needed in [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence), conditional on the existing draft [change-of-signs orbit permutation](grh_exists_has_sign_type_mul_iff.md). Here $`K=K(\mathfrak N)`$ is neat, $`f`$ is regular, $`f`$ has the left $`\chi`$-type at the split place $`w_0`$, and $`\chi`$ satisfies the idempotent property of [§2](#proof-2) (the character and its level). Assume, exactly as in the comparison assertion, that both unweighted count functions have finite support on rational orbits. This proves equality for every weight $`\omega(P,i)`$ under these hypotheses. The occurrence contradiction supplies marked finite support in [§15](#proof-15), and [§16](#proof-16) supplies definite finite support.

For precision, the orbits are those of $`\Gamma=\mathrm{GL}_a(E)`$ on $`(xK,y,i)`$, with action $`(xK,y,i)\mapsto(hxK,hyh^{-1},i)`$. Put $`\gamma=x^{-1}y^{-1}x`$, let $`h_f(\gamma K)`$ be the Hecke coset coefficient, and let $`P=P_y`$. The count is $`h_f(\gamma K)\omega(P,i)`$ when there is a rational matrix $`\beta`$ with $`x^{\mathsf H}\beta x`$ a scalar unit of $`\widehat{\mathbb Z}`$, $`\beta^{\Psi_v}`$ positive definite at $`v\ne v_0`$, and $`\beta^\sigma J_i`$ positive definite at $`v_0`$. In the marked case $`J_i`$ is the polynomial reflection with eigenvalue $`+1`$ at the $`i`$th numbered root of $`P^\sigma`$ and $`-1`$ at all others; in the definite case $`J_i=1`$. All these conditions and the count descend to rational orbits by conjugating $`\beta`$ and the polynomial reflection. Weighting restricts support to the assumed finite unweighted support.

First remove the terms with reducible $`P`$. At a nonzero term, regularity makes $`P`$ separable. In $`F=E_{w_0}`$ put $`g=\delta_{w_0}(\gamma)`$. Its characteristic polynomial is a scalar extension of $`P`$, so it too is separable and reducible. Choose, for each such polynomial, a coprime factorization into two factors of positive degree. The Chinese remainder theorem gives a polynomial idempotent $`e=e(g)`$ with $`e\ne0,1`$ commuting with $`g`$. Put $`V_1=eF^a`$ and $`V_2=(1-e)F^a`$. The additive group

```math
\mathfrak u=\{X:X(F^a)\subseteq V_1,\ X(V_1)=0\}
=eM_a(F)(1-e)
```

gives the unipotent group $`U=\{1+X:X\in\mathfrak u\}`$. Its multiplication is addition because $`XX'=0`$. The linear map $`A=\mathrm{Ad}_g-1`$ on $`\mathfrak u`$ is invertible. Over a splitting field it has eigenvalues $`r/s-1`$, where $`r`$ ranges over the roots on $`V_1`$ and $`s`$ over those on $`V_2`$; they are nonzero because the two factors are coprime. Extension of scalars detects invertibility. Moreover

```math
(1-X)g(1+X)=(1+AX)g.
```

Partition triples into blocks obtained by varying $`xK`$ to $`x\lambda_{w_0}(1+X)K`$, with $`y,i`$ fixed. These really form a partition even though the formula for $`e`$ changes with $`x`$: conjugating $`g`$ by an element of $`U`$ conjugates $`e`$ and leaves its image $`V_1`$ unchanged; the displayed definition of $`\mathfrak u`$ depends only on that image. Changing the representative of $`xK`$ transports the blocks, since the new local matrix is conjugate by $`\delta_{w_0}(K)`$. Rational changes of representative leave $`\gamma`$ unchanged and transport $`y`$ and its reflection. Thus $`\Gamma`$ permutes the blocks.

On a block, the signed-frame condition is constant: right multiplication by $`\lambda_{w_0}(1+X)`$ is unitary, and the rational matrix $`\beta`$ can be scaled by the positive rational similitude multiplier when necessary (here that multiplier is $`1`$). The weight is also constant, as $`y,i`$ are fixed. Only the Hecke coefficient varies. By the idempotent property choose $`j=1+Y\in J\cap U`$ with $`\chi(j)\ne1`$. Replacing $`X`$ by $`X+A^{-1}Y`$ multiplies the local matrix $`(1+AX)g`$ on the left by $`j`$. The whole adelic conjugate is likewise multiplied by $`\lambda_{w_0}(j)`$: its complementary factor centralizes the local image, by the similitude relation used in [§12](#proof-12) (construction of the regular test function). Consequently the Hecke coefficient is multiplied by $`\chi(j)^{-1}`$, which is different from $`1`$.

This translation descends to the distinct points of the block. Indeed its kernel in $`\mathfrak u`$ is the additive open subgroup $`\{X:\lambda_{w_0}(1+X)\in K\}`$, and translations preserve its cosets. Only finitely many of those points have nonzero coefficient. To see this directly, the local support of $`h_f`$ is compact, since $`f`$ has finitely many right $`K`$-cosets and $`K`$ is compact. The relation $`(1+AX)g`$ and invertibility of $`A`$ force the relevant $`X`$ to lie in a compact subset of the finite-dimensional local vector space $`\mathfrak u`$. Its image modulo the open kernel is finite. The sum on that block therefore equals $`\chi(j)^{-1}`$ times itself and is zero.

To pass from block sums to sums on rational orbits, neatness makes the rational stabilizer of every contributing triple trivial. A stabilizer fixes $`xK`$ and commutes with $`y`$, hence with its polynomial reflection; the defining neatness condition for that signed frame then makes it the identity. For a block meeting nonzero support, its setwise stabilizer in $`\Gamma`$ acts freely on the finite set of nonzero points in that block, so this stabilizer is finite. Each rational orbit intersecting that block contributes exactly its stabilizer's cardinality many points to it. Dividing its zero block sum by this positive integer proves cancellation for the corresponding orbits. The assumed finite support on rational orbits permits summing over the resulting finitely many orbit classes of blocks. This proves that all reducible terms sum to zero, on each of the marked and definite sides.

For irreducible $`P`$, set $`\eta_i(v,j)=1`$ except that $`\eta_i(v_0,j)=-1`$ when $`j\ne i`$. Its sign product is $`(-1)^{a-1}=1`$, since $`a`$ is odd. Apply the existing draft sign-change permutation with this family, $`Z=\{0,\ldots,a-1\}`$, the CM type $`\Psi`$, and the same subgroup $`K`$. Its finite adelic matrix $`U_{y,i}`$ commutes with $`y`$ (take $`z=y`$ in its centralizer clause), and its orbit permutation sends $`(xK,y,i)`$ to $`(U_{y,i}xK,y,i)`$. Thus

```math
(U_{y,i}x)^{-1}y^{-1}(U_{y,i}x)=x^{-1}y^{-1}x,
```

so it preserves the Hecke coefficient, the polynomial and the marking, and hence every weight.

Here is the required identification of its sign-type hypotheses with the signed frames. When the common Hecke coefficient is nonzero, $`\gamma`$ is a unitary similitude. Conjugation by the frame $`x`$ shows $`y^{\mathsf H}\beta y=\nu\beta`$ for a nonzero rational multiplier $`\nu`$, for every frame witness $`\beta`$. To check rationality, the resulting scalar matrix has entries in $`E`$ and its scalar belongs to the diagonal image of $`\mathbb A_{\mathbb Q,f}`$ by the similitude relation. Taking the $`E/\mathbb Q`$ trace on finite adeles identifies that scalar with its field trace divided by $`[E:\mathbb Q]`$, so it lies in $`\mathbb Q`$. A frame witness is Hermitian, because its finite Gram matrix is Hermitian and the diagonal embedding of $`E`$ is injective. At $`v\ne v_0`$ the positive matrix is $`\beta^{\Psi_v}`$; at $`v_0`$ it is $`\beta^\sigma J_i`$. The reflection $`J_i`$ commutes with $`y^\sigma`$, so $`y`$ is a similitude of each of these positive Hermitian matrices with multiplier $`\nu`$. Taking any eigenvector gives $`r\bar r=\nu>0`$ for every eigenvalue. Thus the irreducibility, nonzero multiplier, similitude and root-norm clauses of sign type all hold. The finite Gram set is exactly the scalar units of $`\widehat{\mathbb Z}`$. The interpolating polynomial for $`\eta_i`$ equals $`J_i`$ at $`v_0`$ and equals $`1`$ elsewhere, since it takes the same prescribed values at all $`a`$ distinct roots. Accordingly the marked signed-frame condition is exactly sign type $`\eta_i`$, and the definite condition is sign type $`1`$. The reverse implications follow directly by dropping the extra elliptic clauses from a sign-type witness.

The sign-change equivalence now identifies marked irreducible terms with definite irreducible terms under the orbit permutation, with their coefficients unchanged. Combining this with reducible cancellation proves the full weighted marked-to-definite equality under the stated finite-support and neatness hypotheses. This closes the count-comparison hypothesis of [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence) whenever those support hypotheses are supplied; no integral model or cohomological finite-support assertion is supplied by this argument.


<a id="proof-14"></a>

### 14. The finite definite trace calculation

Here is the elementary trace calculation, with its finiteness input separated explicitly. Let $`\mathcal X`$ be the subset of $`\mathrm{GL}_a(\mathbb A_{E,f})`$ admitting a definite signed frame. Suppose $`\Gamma\backslash\mathcal X/K`$ has finitely many representatives $`r_1,\ldots,r_h`$, and $`K`$ is neat. Let $`\xi:\Gamma\to\mathrm{GL}(W)`$ be a finite-dimensional complex representation. The space of right $`K`$-invariant, left $`\xi`$-equivariant functions supported on $`\mathcal X`$ identifies with $`W^{\oplus h}`$ by evaluation at these representatives. Indeed a rational stabilizer of $`r_iK`$ is trivial by neatness for the definite frame, so any choice of its values extends uniquely. A Hecke element supported in $`GU^+`$ preserves this function space, because right similitudes preserve the existence of a definite signed frame, and its coset function is left $`K`$-invariant.

Write $`f=\sum_g a_g[g]`$, with finite support. Its action is $`(T_fF)(x)=\sum_g a_gF(xg)`$. In the diagonal block at $`r_i`$, every $`g`$ with $`r_i g=\gamma r_i k`$, $`\gamma\in\Gamma`$, $`k\in K`$, contributes $`a_g\xi(\gamma)`$. For fixed $`g`$, this $`\gamma`$ is unique, since two choices differ by the trivial rational stabilizer of $`r_iK`$. Grouping by $`gK`$ therefore proves

```math
\mathrm{tr}(T_f)=
\sum_{i=1}^h\sum_{\gamma\in\Gamma}
 h_f(r_i^{-1}\gamma r_iK)\mathrm{tr}(\xi(\gamma)).
```

The inner sums are finite: for a given $`i`$, a contributing $`\gamma`$ determines a right coset in the finite support of $`h_f`$, and distinct $`\gamma`$ give distinct cosets. If $`f`$ is regular and $`\mathrm{tr}(\xi(y^{-1}))=\sum_{j=0}^{a-1}\omega(P_y,j)`$ for separable $`P_y`$, substitute $`\gamma=y^{-1}`$ in this formula. Every definite triple has a unique representative $`(r_iK,y,j)`$ on its rational orbit; existence uses the choice of $`r_i`$, and uniqueness again uses trivial stabilizers. The formula becomes exactly the definite orbit sum with weight $`\omega`$. The same argument proves finiteness of the unweighted definite orbit support. No commutativity or semisimplicity is used.

This establishes the definite trace identity once the signed-frame double classes are finite and the finite-dimensional coefficient representation has the stated character. [§16](#proof-16) proves this finiteness on the entire adelic domain $`\mathcal X`$, and [§17](#proof-17)–18 construct the representation and prove its character identity.


<a id="proof-15"></a>

### 15. Marked finite support in the contradiction

The marked-support input of [§13](#proof-13) (marked-to-definite comparison with the precise support hypotheses) needs no independent geometric finiteness theorem in the occurrence contradiction. The exact definition Hecke nullity in the construction just specified says that, for a regular Hecke element $`f`$, for every marking tuple $`\alpha\in\mathcal O_E^\nu`$, the unweighted marked support is finite and the specified coefficient sum vanishes. Under the contradiction hypothesis of [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence), each positive power $`f=(BC)^r`$ is a Hecke element times $`C`$ and is regular by [§12](#proof-12) (construction of the regular test function). Apply nullity to the zero tuple $`\alpha=0`$; that tuple exists for every number of markings, including zero. Its first conjunct supplies exactly $`(\mathfrak c(\mathrm{marked},f,1))`$'s finite support. The other tuples then supply the null equations on this same finite support, since this unweighted support is independent of $`\alpha`$. Thus the remaining finiteness obligation for the occurrence argument is the definite signed-frame double-class input of [§14](#proof-14) (the finite definite trace calculation). This is a logical extraction from the definition, not a construction of a model or its cohomology.


<a id="proof-16"></a>

### 16. Finiteness of all signed-frame double classes

This supplies the finiteness input of [§14](#proof-14) (the finite definite trace calculation), including the varying rational Hermitian form. The existing draft premises used here are [Landherr's Hermitian Hasse principle](../library/landherr_aquivalenz_hermitescher/assets/lib_landherr_hasse_principle_hermitian.md), [surjectivity of unramified norms on units](../library/serre_local_fields/assets/lib_unramified_norm_units_surjective.md), and [finiteness of class numbers of linear algebraic groups](../library/borel_finiteness_properties/assets/lib_finite_class_number.md). We use their exact statements; finiteness for a single fixed definite unitary group alone would not settle this claim.

Put $`F=E^{c_E}`$ and $`\Gamma=\mathrm{GL}_a(E)`$. Let $`V`$ be any open subgroup of $`\mathrm{GL}_a(\mathbb A_{E,f})`$, and $`K=GU\cap V`$. We prove that only finitely many $`\Gamma`$--$`K`$ double classes contain a signed frame for some complex matrix at the distinguished infinite place. Choose a compact open subgroup $`V_0\subseteq V`$ and put $`K_{\mathrm{sm}}=GU\cap V_0`$. It suffices to prove finiteness at $`K_{\mathrm{sm}}`$, because passing to $`K`$ is a quotient. Here $`GU`$ is the standard unitary similitude group with finite rational-adelic multiplier. This agrees with the source's definition: every $`c\in\mathbb A_{\mathbb Q,f}^{\times}`$ is a positive rational number times a unit of $`\widehat{\mathbb Z}`$, by taking the rational number with the finitely many prescribed prime valuations.

If $`x`$ has a signed-frame witness $`\beta`$, then

```math
x^*\beta x=\varepsilon I_a,\qquad \varepsilon\in\widehat{\mathbb Z}^{\times}.
```

Consequently $`\beta`$ is nondegenerate and Hermitian: invertibility follows at the finite adeles, and the identity obtained by taking adjoints gives $`\beta^*=\beta`$ by injectivity of $`E\to\mathbb A_{E,f}`$. At every finite place $`v`$ of $`F`$ above $`p`$, the Hermitian form $`\beta_v`$ is isometric to $`\varepsilon_p I_a`$ over $`E\otimes_F F_v`$. If $`E/F`$ splits at $`v`$, every $`u\in F_v^{\times}`$ is a norm from $`F_v\times F_v`$, namely the norm of $`(u,1)`$. If $`E/F`$ is unramified and nonsplit at $`v`$, every unit is a norm by the stated unramified-norm theorem. In either case scalar change of basis makes $`\varepsilon_p I_a`$ isometric to $`I_a`$. Thus only the finitely many ramified finite places allow variation. They are finite because they divide a nonzero discriminant of an integral basis after inverting finitely many denominators.

At a ramified place above $`p`$, it is enough to keep track of $`\varepsilon_p`$ modulo squares of $`\mathbb Q_p^{\times}`$: if two such units have ratio $`b^2`$, the scalar matrix $`bI_a`$ gives an isometry after embedding $`\mathbb Q_p`$ in $`F_v`$. There are finitely many unit square classes. Here is an elementary version sufficient for this use. For odd $`p`$, every unit congruent to $`1`$ modulo $`p`$ is a square: starting with $`b_1=1`$, a square root correct modulo $`p^n`$ can be corrected modulo $`p^{n+1}`$ by replacing $`b_n`$ by $`b_n+t p^n`$, since $`2b_n`$ is invertible modulo $`p`$. The corrections converge in $`\mathbb Q_p`$. For $`p=2`$, every unit congruent to $`1`$ modulo $`8`$ is a square: from an odd root correct modulo $`2^n`$, $`n\ge3`$, replacement by $`b_n+t2^{n-1}`$ toggles the error at $`2^n`$ and corrects it modulo $`2^{n+1}`$. Again the corrections converge. The finite residue groups modulo $`p`$ or $`8`$ therefore bound the number of unit square classes.

At real places of $`F`$, a nondegenerate Hermitian form has one of $`a+1`$ signatures, by diagonalizing its Hermitian matrix. All but the distinguished place have the prescribed positive signature, but even allowing all signatures gives finitely many possibilities. Hence there are only finitely many possible tuples of local isometry classes of frame witnesses $`\beta`$. By the local-to-global clause of Landherr's theorem, each such tuple comes from at most one global isometry class. Choose representatives $`\beta_1,\ldots,\beta_t`$ of the classes that actually occur, and choose a frame $`x_j`$ for each $`\beta_j`$.

For each $`j`$, define the linear algebraic group $`H_j`$ over $`\mathbb Q`$ by

```math
H_j(R)=\{(h,c):h\in\mathrm{GL}_a(E\otimes_{\mathbb Q}R),\ c\in R^{\times},\ h^*\beta_jh=c\beta_j\}.
```

The multiplier is unique since $`a\ge1`$, so we also regard $`H_j(R)`$ as a matrix group. Conjugation by $`x_j`$ identifies $`GU`$ with $`H_j(\mathbb A_{\mathbb Q,f})`$: the scalar Gram factor $`\varepsilon_j`$ cancels in the equation. The subgroup $`K_j=x_jK_{\mathrm{sm}}x_j^{-1}`$ is compact open there. Apply the exact class-number theorem over $`\mathbb Q`$ to $`H_j`$ and $`K_j`$. Choose finitely many representatives $`r_{j,b}`$ for its double classes.

Given any signed frame $`x`$, rational change of basis first makes its witness equal to some $`\beta_j`$, replacing $`x`$ by $`qx`$ for some $`q\in\Gamma`$. Now $`g=x_j^{-1}qx`$ satisfies $`g^*g=(\varepsilon_j^{-1}\varepsilon)I_a`$, and so $`g\in GU`$. Equivalently $`h=qx x_j^{-1}\in H_j(\mathbb A_{\mathbb Q,f})`$. Write $`h=h_0r_{j,b}k_j`$ with $`h_0\in H_j(\mathbb Q)\subseteq\Gamma`$ and $`k_j=x_jk_0x_j^{-1}`$, $`k_0\in K_{\mathrm{sm}}`$. Then

```math
qx=h_0r_{j,b}x_jk_0.
```

Thus the finitely many matrices $`r_{j,b}x_j`$ cover all relevant $`\Gamma`$--$`K_{\mathrm{sm}}`$ double classes. They need not themselves be frames; each class under consideration contains one, which is all the covering assertion needs. This proves the entire signed-frame finiteness assertion from the construction just specified, without assuming that declaration. In particular the definite domain in [§14](#proof-14) (the finite definite trace calculation) has finitely many double classes. Its unweighted orbit support is finite for every finite Hecke element, and the definite trace formula of [§14](#proof-14) (the finite definite trace calculation) now applies to every finite-dimensional coefficient representation at neat level.


<a id="proof-17"></a>

### 17. The coefficient representation, its restriction and central character

We construct the representation required by the occurrence argument with its precise conventions. Fix the original CM type $`\Phi`$ underlying the weight $`\kappa=(\kappa_1,\kappa_2)`$; this need not be the subsequently chosen CM type $`\Psi`$. Put $`h_E=|V_E^\infty|`$, $`\Sigma=\mathrm{Hom}(E,\mathbb C)`$, and, for $`v\in V_E^\infty`$, $`0\le j< a`$, set

```math
\lambda_{v,j}=\sum_{j< r< a}\kappa_1(v,r),\qquad e_v=\kappa_2(v),\qquad b_v=ae_v+\sum_{j=0}^{a-1}\lambda_{v,j}.
```

Thus $`\lambda`$ is exactly the [diagram weight](../definitions/grh_diagram_weight.md). Fix $`s_0:K_0\to\mathbb C`$ and put $`\Sigma_+=\{\tau:\tau i=s_0\}`$. Conjugation exchanges the two embeddings of the imaginary quadratic field, so exactly one of $`\tau,\bar\tau`$ lies in $`\Sigma_+`$. Define $`\epsilon_v=1`$ if $`\Phi_v\in\Sigma_+`$ and $`\epsilon_v=-1`$ otherwise. For each complex embedding define an integer tuple by

```math
k_{\Phi_v,j}=j-e_v-\lambda_{v,j},\qquad
k_{\bar\Phi_v,j}=e_v+\lambda_{v,a-1-j}+j.
```

The multisets of these tuples are exactly the [jumps](../definitions/grh_jumps.md) at the corresponding embeddings: on the $`\Phi_v`$ side this is direct substitution in the definition, and on the other side reindex its $`j`$ by $`a-1-j`$. Choose an integer $`m\ge0`$ so large that $`l_{\tau,j}=m+k_{\tau,j}\ge0`$ for every $`\tau,j`$. All these sets are finite. Set

```math
\mu=ah_Em,\qquad B=\sum_v\epsilon_v b_v.
```

For $`z\in\Gamma`$, let

```math
\Theta_v(z)=
\begin{cases}
\Phi_v(z),&\Phi_v\in\Sigma_+,\\
\bigl(\bar\Phi_v(z)^{-1}\bigr)^{\mathsf T},&\Phi_v\notin\Sigma_+,
\end{cases}
\qquad
D(z)=\prod_{\tau\in\Sigma}\tau(\det z).
```

Here embeddings act entrywise on matrices. Both branches of $`\Theta_v`$ are group homomorphisms: inverse and transpose each reverse multiplication, so their composition preserves it. Also $`D`$ is a character with nonzero values. Let $`R_\kappa=\rho_{\kappa_1,\kappa_2}`$ be the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), on its finite tableau coordinate space $`W`$. Define

```math
\xi(z)=D(z)^{-m}R_\kappa\bigl((\Theta_v(z))_v\bigr).
```

It is a representation because each factor is multiplicative, and all its matrices are invertible by applying multiplicativity at $`z^{-1}`$. Its matrix entries are polynomial expressions in embedded entries of $`z`$ and inverse determinants, so it is a rational algebraic representation of the restriction of scalars of $`\mathrm{GL}_a`$.

For a rational standard-unitary matrix $`y`$, the equation $`y^*y=1`$ gives $`(\bar\Phi_v(y)^{-1})^{\mathsf T}=\Phi_v(y)`$, while $`D(y)=1`$, by taking determinants of that equation at every conjugate pair. Hence

```math
\xi(y)=R_\kappa((\Phi_v(y))_v)
=\rho^{I_a}_\kappa(c_E(y)).
```

The last identity uses the exact draft [standard-space weight formula](grh_std_space_weight_rep_apply.md), at the entrywise conjugate $`c_E(y)`$; applying conjugation twice gives the displayed matrices. This is the restriction identity used in the seed source, including its entrywise-conjugation convention.

For $`x\in K_0^{\times}`$ put $`t=s_0(x)`$ and $`\bar t=\bar s_0(x)`$. The central matrix $`z=c_E(i(x))I_a`$ satisfies $`D(z)=(t\bar t)^{ah_E}`$ and $`\Theta_v(z)=\bar t^{\epsilon_v}I_a`$. Every tableau at $`v`$ has $`\sum_j\lambda_{v,j}=\sum_{r< a}r\kappa_1(v,r)`$ boxes, by exchanging the two finite sums. The exact draft [homogeneity of Schur matrices](grh_schur_smul.md), with identical source and target ranks $`a`$, therefore gives scalar degree $`b_v`$ for the determinant-twisted factor at $`v`$. It follows that

```math
\xi(c_E(i(x))I_a)=t^{-\mu}\bar t^{B-\mu}\mathrm{id}_W.
```

Define $`A(s_0)=\mu`$ and $`A(\bar s_0)=\mu-B`$. These are all embeddings of $`K_0`$ and the formula is exactly $`\prod_s s(x)^{-A(s)}\mathrm{id}_W`$, with $`A(s_0)=\mu`$, as required. No character-existence theorem is being used to replace this calculation.


<a id="proof-18"></a>

### 18. Exact character and shifted Hodge exponent

The character identity is proved from the tableau model, rather than assumed from the coefficient-character identity. The extra existing draft premises are [Schur matrices of diagonal inputs](grh_schur_diagonal.md) and [the chosen tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md). The latter supplies clause 2 of the exact [standard-tableau-set definition](../definitions/grh_is_std_tableau_set.md), for rank $`a`$ and the multiplicities at $`v`$.

For distinct nonzero numbers $`r_0,\ldots,r_{a-1}`$ write $`V(r)=\det(r_i^j)_{i,j}`$. The diagonal Schur formula makes its trace the sum of the tableau monomials. Multiplying that sum by $`V(r)`$ and applying the cited clause 2 gives

```math
\mathrm{tr}R_{\kappa,v}(\mathrm{diag}r)
=\frac{\det(r_i^{e_v+\lambda_{v,a-1-j}+j})_{i,j}}{V(r)}.
```

Here $`R_{\kappa,v}`$ denotes the single-place determinant-twisted factor. Tensor factorization follows directly from the product tableau index: the sum of the diagonal entries over the product of its finite index sets is the product of the single-place sums. The same character formula applies to every matrix with these distinct eigenvalues, since diagonalization conjugates its image under a representation, preserving trace. This also proves the assertion for the full product of matrices, without a claim about unitary eigenvalues or an extension from a compact torus.

For the inverse roots the exact calculation is

```math
\frac{\det(r_i^{-(e_v+\lambda_{v,a-1-j}+j)})}{V(r^{-1})}
=\frac{\det(r_i^{j-e_v-\lambda_{v,j}})}{V(r)}.
```

Indeed, reverse the columns in the numerator; its new exponents are $`j-e_v-\lambda_{v,j}-(a-1)`$. Factor $`r_i^{-(a-1)}`$ from each row. The numerator gains the factor $`(-1)^{a(a-1)/2}(\prod_i r_i)^{-(a-1)}`$, which is exactly the factor relating $`V(r^{-1})`$ to $`V(r)`$. All cancellations are permitted because the roots are distinct and nonzero.

Now let $`y\in\Gamma`$ have separable characteristic polynomial $`P_y`$, and let $`r_{\tau,j}`$ be its numbered roots at $`\tau`$. They are all nonzero. Let $`S_l`$ be the coefficient polynomial constructed by generic remainders in [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence), so $`S_l(r)V(r)=\det(r_i^{l_j})`$. Define the same coefficient polynomials as there:

```math
q_\tau[r]=
\begin{cases}
S_{l_\tau}(r),&\tau\in\Sigma_+,\\
(\prod_j r_j)^m,&\tau\notin\Sigma_+.
\end{cases}
```

For a pair $`\{\Phi_v,\bar\Phi_v\}`$, write $`\tau_+`$ for its member in $`\Sigma_+`$ and $`\tau_-`$ for the other. If $`\Phi_v\in\Sigma_+`$, the eigenvalues of $`\Theta_v(y^{-1})`$ are $`r_{\Phi_v,j}^{-1}`$, and the inverse-root formula gives determinant exponents $`k_{\Phi_v,j}`$. Otherwise its eigenvalues are $`r_{\bar\Phi_v,j}`$, and the direct formula gives exponents $`k_{\bar\Phi_v,j}`$. In either case multiply this single-place trace by

```math
\left(\prod_jr_{\tau_+,j}\right)^m
\left(\prod_jr_{\tau_-,j}\right)^m.
```

The first factor shifts every numerator exponent by $`m`$, giving $`S_{l_{\tau_+}}(r_{\tau_+})`$; the second is $`q_{\tau_-}[r_{\tau_-}]`$. Multiplying over pairs, and observing $`D(y^{-1})^{-m}=D(y)^m=\prod_\tau(\prod_jr_{\tau,j})^m`$, proves the exact identity

```math
\mathrm{tr}\xi(y^{-1})=\prod_{\tau\in\Sigma}q_\tau[r_\tau]=F(P_y).
```

Thus the character input of [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence) and [§14](#proof-14) (the finite definite trace calculation) holds for every separable $`P_y`$, including polynomials with reducible rational factors. The oddness of $`a`$ identifies the second case with the source's coefficient polynomial $`(-c_0)^m`$, because $`\prod_jr_j=(-1)^ac_0`$.

For $`\sigma\in\Sigma_+`$ and any prescribed jump $`z=k_{\sigma,j_*}`$, the exponent in [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence) is

```math
d_*=m(ah_E-1)+l_{\sigma,j_*}=\mu+z\ge0.
```

Nonnegativity follows from $`m\ge0`$, $`l_{\sigma,j_*}\ge0`$, and $`ah_E\ge1`$. The equality uses $`l=m+k`$. This checks both the common shift and the exact exponent for each input jump. All $`q_\tau`$ are polynomials in finitely many coefficient variables; choose the positive number of markings $`\nu=1+\sum_\tau\deg(q_\tau)`$, with degree zero for the zero polynomial. This meets the coefficient-interpolation degree bound in [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence).


<a id="proof-19"></a>

### 19. Occurrence for a supplied definite test eigenform

The following conditional assertion is now established; it is the precise occurrence statement in the construction just specified. Supply the data in that statement: a CM type $`\Psi`$ with distinguished $`\sigma\in\Sigma_+`$ and all other $`\Psi_v\notin\Sigma_+`$, a neat level, and a nonzero definite form $`\phi`$ with coefficient representation $`\xi`$, satisfying the test-vector conditions of [§12](#proof-12) (construction of the regular test function) at $`w_0,w_1`$ and the safe Hecke eigenvalue equations. Then each $`z\in J_{\kappa,a}(\sigma)`$ occurs in weight $`\mu+z`$ with $`\nu`$ marked points, in the exact word-polynomial sense of the Lefschetz definition.

Here are the logical dependencies needed to apply the earlier implication. For any finite safe-word combination $`p`$ with $`p(\theta)=1`$, set $`C=p(\tau)`$ in the Hecke algebra. The eigenvalue equations give $`C\phi=\phi`$. [§12](#proof-12) (construction of the regular test function), with its already identified draft local Hecke-invertibility premise, supplies $`B`$ so that all positive powers of $`BC`$ are regular, have the required left cuspidal type, and do not kill $`\phi`$. By [§16](#proof-16) (finiteness of all signed-frame double classes) the definite form space is finite-dimensional and its unweighted orbit support is finite. [§14](#proof-14) (the finite definite trace calculation) and the identity in [§18](#proof-18) (exact character and shifted Hodge exponent) give its weighted trace formula. If every $`b\,C`$ were null in weight $`\mu+z`$, [§15](#proof-15) (marked finite support in the contradiction) supplies the marked finite support for each power $`(BC)^r`$, and [§13](#proof-13) (marked-to-definite comparison with the precise support hypotheses), with its already identified draft sign-change premise, identifies its marked and definite orbit sums. The degree bound just chosen permits exactly the coefficient extraction of [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence), including its positive multiplicity denominator. Thus every $`\mathrm{tr}((BC)^r)`$ vanishes. Newton identities and Cayley--Hamilton, as written in [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence), contradict the nonvanishing of $`(BC)^r\phi`$. Therefore some $`b\,C`$ is not null. This holds for every such $`p`$, which is exactly the claimed word occurrence.

No additional temporary count, trace, finite-support or character hypothesis from [§10](#proof-10) (the algebraic engine of weighted Hecke-word occurrence) remains in this assertion. Its use of existing draft theorems is conditional as recorded in [§12](#proof-12) (construction of the regular test function), [§13](#proof-13) (marked-to-definite comparison with the precise support hypotheses), [§16](#proof-16) (finiteness of all signed-frame double classes) and [§18](#proof-18) (exact character and shifted Hodge exponent). The definite test eigenform needed here is constructed from the original standard-unitary eigenform in [§20](#proof-20)–22; the geometric and cohomological constructions follow in [§23](#proof-23)–92.


<a id="proof-20"></a>

### 20. A neat level preserving the required safe places

We now transport the original nonzero eigenform $`f`$ in the seed claim to the domain of [§19](#proof-19) (occurrence for a supplied definite test eigenform). Besides the previously recorded premises, we use the exact draft [degree-one-prime infinitude](../library/neukirch_algebraic_number_theory/assets/lib_degree_one_primes_density_one.md), [splitting at prime absolute norm](grh_is_split_of_q_prime.md), and [neatness of congruence levels of large norm](grh_gap_eq_one_of_congr_large_norm.md). The level construction below uses the already recorded finite class group premise. None is a seed-representation theorem.

Write $`y_0=w_0|_{K_0}`$, $`y'=w'|_{K_0}`$ and $`T=S\cup\bar S`$. Both $`y_0,y'`$ differ from their conjugates. Also $`y'\ne\bar y_0`$: if $`w'\mid\ell`$ this follows from the hypothesis $`y'=y_0`$, whereas otherwise their rational residue characteristics differ, since the given embedding forces $`v\mid\ell`$ and $`v|_{K_0}=y_0`$. Take the positive integer $`N`$ supplied by [§9](#proof-9) (arithmetic PEL data, including the finite cut degree) prime to the residue characteristics of $`y_0,y'`$. Choose a degree-one prime $`w_1`$ whose restriction and conjugate restriction avoid those of $`S\cup\{w'\}`$ and all prime divisors of $`N`$, and with $`q_{w_1}>(2a)^{[E:\mathbb Q]}`$. These exclusions are finite: a fixed prime in $`K_0`$ has only finitely many primes above it, and there are only finitely many ideals of bounded norm. The stated infinitude supplies $`w_1`$, and the splitting premise gives $`w_1\ne\bar w_1`$. In particular $`w_1,\bar w_1\notin S`$ and its conjugate pair is disjoint from those of $`w_0,w'`$.

Let $`U`$ be the finite adelic standard unitary group, $`K_U=U\cap\mathrm{GL}_a(\widehat{\mathcal O}_E)`$, and $`\iota_w:\mathrm{GL}_a(E_w)\to U`$ the split embedding used by the original Hecke operators. Let $`J_0`$ be the first principal congruence subgroup at $`w_0`$, with the given character $`\chi`$. Let $`I_1`$ be the pro-unipotent Iwahori at $`w_1`$. The open subgroup

```math
H=\mathrm{Stab}_U(f)\cap\{u:u_{w_0}\in J_0\}\cap\{u:u_{w_1}\in I_1\}
```

contains the integral unitary elements trivial at $`S\cup\{w_1\}`$: the stabilizer assertion is the global integral invariance in the definition of sphericity outside $`S`$, and both specified components are then $`1`$. Put

```math
B=\{w_1\}\cup\{w\in T:\overline{w|_{K_0}}\notin\{y_0,y'\}\}.
```

Every $`w\in S\cup\{w_1\}`$ has $`w\in B`$ or $`\bar w\in B`$. Indeed, if $`w\in S`$ is excluded, $`w|_{K_0}`$ is one of $`\bar y_0,\bar y'`$, so $`\bar w`$ is included; the fact that $`\{y_0,y'\}`$ contains no conjugate pair is exactly what is needed here.

Here is the principal-level construction with its support controlled. On $`U`$ put $`J(u)=u^{-\mathsf T}=\bar u`$, a group automorphism. The compact set $`K_U\setminus H`$ contains no element whose components at all places in $`B`$ are $`1`$: for a unitary matrix, identity at $`w`$ forces identity at $`\bar w`$, so such an element would be trivial at $`S\cup\{w_1\}`$ and hence in $`H`$. The image of this compact set in the finite product of local groups at $`B`$ therefore avoids the identity. Choose sufficiently small principal congruence neighborhoods of the identity at these places so that their product avoids that image, also after applying inverse transpose. Thus there are positive integers $`r_w`$, $`w\in B`$, such that $`J(u)`$ integral everywhere and congruent to $`1`$ modulo $`w^{r_w}`$ for all $`w\in B`$ implies $`u\in H`$.

Set $`I=\prod_{w\in B}w^{r_w}`$. A positive power of $`I`$ is principal by finiteness of the class group; write $`I^h=(\alpha)`$ with $`\alpha\ne0`$ integral, and put $`\mathfrak n=N\alpha`$. Then

```math
N\mid\mathfrak n,\qquad
\mathfrak n\in w\ \Longleftrightarrow\ N\in w\text{ or }w\in B,\qquad
J(u)\in K(\mathfrak n)\ \Longrightarrow\ u\in H.
```

Here $`K(\mathfrak n)=GU\cap\{g\in\mathrm{GL}_a(\widehat{\mathcal O}_E):g\equiv1\pmod{\mathfrak n}\}`$. The implication follows because $`J(u)\in K(\mathfrak n)`$ meets each of the local congruences just chosen. This proves, rather than assumes, the level assertion used at lines 51–54 of the seed source.

The level has

```math
\mathfrak n\in w_0,\quad\mathfrak n\notin\bar w_0,\quad
\mathfrak n\in w_1,\quad\mathfrak n\notin\bar w_1.
```

For $`w_0`$, its membership in $`B`$ uses $`w_0\in S`$ and $`\bar y_0\notin\{y_0,y'\}`$; every place over $`\bar y_0`$ is excluded from $`B`$ and from the support of $`N`$. The assertions at $`w_1`$ use its choice outside $`T`$ and the support of $`N`$. The given $`v`$ is safe: $`v,\bar v\notin S`$, so $`v\notin B`$, and every prime over $`\bar y_0`$ avoids $`\mathfrak n`$. If $`w',\bar w'\notin S`$, the same argument over $`y'`$ makes $`w'`$ safe. Conversely, a safe $`w`$ has $`w,\bar w\notin S`$: otherwise the covering property of $`B`$ places either $`w`$ or $`\bar w`$ in the support of $`\mathfrak n`$, contrary to safety. Thus every safe Hecke polynomial $`P(w)`$ is among the originally prescribed ones.

For use of the neatness premise, first note that every $`k\in K(\mathfrak n)`$ and its inverse are frames for the scalar form $`1`$. By the definition of $`GU`$, $`k^*k=c^{-1}\varepsilon I_a`$ with $`c>0`$ rational and $`\varepsilon\in\widehat{\mathbb Z}^{\times}`$. Integrality of $`k`$ and $`k^{-1}`$ forces $`c^{-1}\varepsilon`$ and its inverse to be integral, so $`c`$ is a unit at every rational prime. Hence $`c=1`$. In the neatness premise take the adelic ideal $`\mathfrak n\widehat{\mathcal O}_E`$ and the ideal $`w_1`$ of $`\mathcal O_E`$. The intersection of the former with $`\mathcal O_E`$ lies in $`w_1`$, and its norm satisfies the required strict bound. All other hypotheses are precisely a signed frame and a rational stabilizer preserving its complex matrix, as in the definition of neatness. That premise therefore makes $`\mathfrak n`$ neat, for the chosen CM type $`\Psi`$ as well as for the original type. The field has at least two infinite places because it contains the stated cyclotomic field.


<a id="proof-21"></a>

### 21. Extension to the definite quotient and its local transfer identity

Put $`G=\mathrm{GL}_a(\mathbb A_{E,f})`$, $`\Gamma=\mathrm{GL}_a(E)`$, $`K=K(\mathfrak n)`$, and let $`\xi,W`$ be as in [§17](#proof-17) (the coefficient representation, its restriction and central character). Define

```math
Q:\Gamma\times U\longrightarrow G/K,\qquad Q(y,u)=yJ(u)K.
```

The rule $`\phi(Q(y,u))=\xi(y)f(u)`$ is well-defined. To prove this, suppose $`yJ(u)K=zJ(t)K`$. Put $`r=z^{-1}y`$, so $`rJ(u)k=J(t)`$ for some $`k\in K`$. Since $`k^*k`$ is a scalar unit from $`\widehat{\mathbb Z}^{\times}`$ and $`J(u),J(t)`$ are unitary, $`r^*r`$ is a scalar matrix whose scalar is such a unit. Its scalar lies in $`E\cap\mathbb A_{\mathbb Q,f}=\mathbb Q`$. For precision, the intersection identity follows by choosing a rational basis of $`E`$ starting with $`1`$ and comparing its coordinates in $`E\otimes\mathbb Q_p\simeq\prod_{w\mid p}E_w`$: a scalar from $`\mathbb Q_p`$ has all nonconstant coordinates zero. The resulting rational scalar is a unit at every prime, hence $`\pm1`$; positive definiteness of $`r^*r`$ under any complex embedding gives $`+1`$. Therefore $`r\in U(E)`$.

The equality $`rJ(u)k=J(t)`$ now implies $`k\in U`$ too. Since $`J`$ is an involution, write $`k=J(h)`$ with $`h\in U`$. The last implication of [§20](#proof-20) (a neat level preserving the required safe places) gives $`h\in H\subseteq\mathrm{Stab}_U(f)`$. Applying $`J`$ to the equality yields $`t=\bar r\,u h`$. Original rational equivariance and the restriction identity of [§17](#proof-17) (the coefficient representation, its restriction and central character) give

```math
f(t)=\rho^{I_a}_\kappa(\bar r)f(u)=\xi(r)f(u),\qquad
\xi(z)f(t)=\xi(y)f(u).
```

Extend this well-defined rule by zero outside the image of $`Q`$. Its pullback to $`G`$, again denoted $`\phi`$, is right $`K`$-invariant and left $`\xi`$-equivariant. The image of $`Q`$ is left $`\Gamma`$-stable, so this includes the zero values. For any representative $`x=yJ(u)k`$ of $`Q(y,u)`$, with $`k\in K`$, take $`\beta=(y^{-1})^*y^{-1}\in M_a(E)`$. At each infinite place $`w`$, $`\Phi_w(\beta)`$ is the Gram matrix of the invertible matrix $`\Phi_w(y^{-1})`$, so it is positive definite. Since $`J(u)`$ is unitary, it is a [signed frame for the identity](grh_is_signed_frame_for_one.md) with Gram matrix $`I_a`$. Writing $`\beta_f`$ for the finite adelic image of $`\beta`$, we obtain

```math
x^*\beta_f x=k^*J(u)^*J(u)k=k^*k=\iota_f(\varepsilon)I_a
```

for some $`\varepsilon\in\widehat{\mathbb Z}^{\times}`$ by [§20](#proof-20), where $`\iota_f`$ is the inclusion of the rational finite adeles into $`\mathbb A_{E,f}`$. These two conditions make $`x`$ a [signed frame](../definitions/grh_is_signed_frame_for.md) for $`(I_a,\beta)`$. Hence $`\phi`$ vanishes outside the required signed-frame set and lies in the definite form space of [§14](#proof-14) (the finite definite trace calculation). It is nonzero, since $`\phi(J(u))=f(u)`$ for every $`u`$ and $`f\ne0`$.

We need more than equivariance of this extension. For a split place $`w`$ with $`\mathfrak n\notin\bar w`$, put $`j_w=J\circ\iota_w`$; it has component $`g^{-\mathsf T}`$ at $`w`$. For each $`x\in G`$ there is a linear map $`L_{w,x}`$ from the original function space to $`W`$ such that, for all $`y\in\Gamma`$ and $`g\in\mathrm{GL}_a(E_w)`$,

<a id="eq-p21.*"></a>

```math
\phi(yxj_w(g))=\xi(y)L_{w,x}(R(\iota_w(g))f).
\qquad\text{(p21.*)}
```

Here $`R(h)F(x)=F(xh)`$. We give the coset calculation. For $`k\in K`$, let $`c=k_w^{-\mathsf T}`$. Then $`j_w(c)\in K`$: at $`w`$ its component equals $`k_w`$; at $`\bar w`$ it is integral with integral inverse, and there is no congruence condition because $`\mathfrak n\notin\bar w`$; at all other places it is $`1`$. The matrix $`d=j_w(c)^{-1}k`$ has identity component at $`w`$. It is a similitude, so conjugation by it on the whole image of $`j_w`$ is determined by its component at $`w`$, and consequently $`d`$ commutes with every $`j_w(g)`$. This last assertion can also be read directly at $`w,\bar w`$: the similitude relation makes the $`\bar w`$ component scalar when the $`w`$ component is $`1`$. Finally $`\iota_w(c)\in\mathrm{Stab}_U(f)`$ by [§20](#proof-20) (a neat level preserving the required safe places).

If no $`xj_w(g)K`$ is in the image of $`Q`$, take $`L_{w,x}=0`$. Otherwise choose $`g_0,r,u,k`$ with $`xj_w(g_0)=rJ(u)k`$. With $`c`$ attached to this $`k`$, commutation of $`d`$ gives

```math
xj_w(g)=rJ(u)j_w(cg_0^{-1}gc^{-1})k.
```

Thus the whole local orbit is in the image, and its values are

```math
\phi(xj_w(g))=\xi(r)f(u\iota_w(cg_0^{-1}gc^{-1}))
=\xi(r)(R(\iota_w(g))f)(u\iota_w(cg_0^{-1})).
```

The second equality uses the right invariance of $`f`$ under $`\iota_w(c^{-1})`$. Take $`L_{w,x}`$ to be $`\xi(r)`$ times evaluation at $`u\iota_w(cg_0^{-1})`$; rational left equivariance proves $`(p21.*)`$ for every $`y`$. This proves the needed identity without asserting that the extension commutes with arbitrary right translations.


<a id="proof-22"></a>

### 22. A central eigenvector with every test and Hecke condition

For a finite idele $`b`$ of $`K_0`$, put $`s(b)=\overline{i(b)}I_a\in G`$. It is central and belongs to $`GU`$: $`s(b)^*s(b)`$ is the image of the idele norm $`b\bar b`$ from $`\mathbb Q`$, and a finite rational idele is a positive rational number times a unit of $`\widehat{\mathbb Z}`$. Right translation by $`s(b)`$ preserves left equivariance, level and signed-frame support. Therefore

```math
V=\mathrm{span}_{\mathbb C}\{R(s(b))\phi:b\in\mathbb A_{K_0,f}^{\times}\}
```

is a nonzero subspace of the finite-dimensional definite form space supplied by [§14](#proof-14) (the finite definite trace calculation) and [§16](#proof-16) (finiteness of all signed-frame double classes). The commuting central translations preserve $`V`$. Apply the exact draft [common-eigenvector result](grh_exists_eigenvector_of_commute.md) with this $`V`$, the field $`\mathbb C`$ and the proper subspace $`0`$. It gives $`\psi\ne0`$ in $`V`$ with $`R(s(b))\psi=\omega(b)\psi`$. Invertibility of the translations makes every $`\omega(b)`$ nonzero; evaluating the identities for $`1`$ and $`bb'`$ on $`\psi`$ proves $`\omega(1)=1`$ and $`\omega(bb')=\omega(b)\omega(b')`$. Thus $`\omega`$ is a character to $`\mathbb C^{\times}`$.

Its kernel is open. The inverse image under $`s`$ of the open principal congruence subgroup of $`\mathrm{GL}_a(\mathbb A_{E,f})`$ lies in the kernel, since $`s(b)\in GU`$ automatically and $`\psi`$ is $`K`$-fixed. A subgroup containing an open identity neighborhood is open. On principal ideles $`b\in K_0^{\times}`$, centrality and left equivariance give

```math
\omega(b)\psi(x)=\psi(xs(b))=\psi(s(b)x)
=\xi(\overline{i(b)}I_a)\psi(x)
=\left(\prod_{s:K_0\to\mathbb C}s(b)^{-A(s)}\right)\psi(x).
```

Choose $`x`$ with $`\psi(x)\ne0`$ to cancel. This is exactly an algebraic Hecke character with infinity type $`A`$ from [§17](#proof-17) (the coefficient representation, its restriction and central character), including $`A(s_0)=\mu`$.

Write $`\psi=\sum_b a_bR(s(b))\phi`$ with finitely many nonzero $`a_b`$. Since $`s(b)`$ commutes with $`j_w(g)`$, identity [(p21.*)](#eq-p21.*) gives linear maps

<a id="eq-p22.**"></a>

```math
\mathcal L_{w,x}=\sum_ba_bL_{w,xs(b)},\qquad
\psi(xj_w(g))=\mathcal L_{w,x}(R(\iota_w(g))f),\qquad
\psi(x)=\mathcal L_{w,x}(f).
\qquad\text{(p22.**)}
```

These identities verify every local condition. At $`w_0`$, the original equation $`R(\iota_{w_0}(g))f=\chi(g)f`$ for $`g\in J_0`$ gives $`R(j_{w_0}(g))\psi=\chi(g)\psi`$. The pullback of $`K`$ under $`j_{w_0}`$ lies in $`J_0`$, by [§20](#proof-20) (a neat level preserving the required safe places), and $`J_0\subseteq\mathrm{GL}_a(\mathcal O_{E_{w_0}})`$. At $`w_1`$ the pullback of $`K`$ lies in $`I_1`$, again by [§20](#proof-20) (a neat level preserving the required safe places), and $`\psi`$ is fixed by $`j_{w_1}(\mathrm{GL}_a(\mathcal O_{E_{w_1}}))`$ because $`w_1,\bar w_1\notin S`$ and the original form is spherical there. Both applications of $`(p22.**)`$ are allowed since $`\mathfrak n\notin\bar w_0,\bar w_1`$. Together with $`w_0\ne w_1`$, the four divisibility facts in [§20](#proof-20) (a neat level preserving the required safe places), $`\psi\ne0`$ and the given cuspidal-type property of $`\chi`$, these are all seven clauses of the test-vector definition at the construction just specified.

Finally let $`w`$ be safe and choose the original spherical eigenvalues $`t_w(j)`$ from $`P(w)`$. Safety implies $`w,\bar w\notin S`$ and $`\mathfrak n\notin\bar w`$. Thus $`(p22.**)`$ first makes $`\psi`$ spherical through $`j_w`$, then carries every finite local Hecke sum to the same scalar $`t_w(j)`$. Indeed, express that operator as the sum of $`R(\iota_w(g_U))`$ over the usual representatives $`g_U=(b_U)^{\mathsf T}`$ indexed by $`j`$-dimensional residue subspaces; apply $`(p22.**)`$ term by term and use the original Hecke equation. The same representatives are used in the definition of $`\tau_{w,j}`$, with the extra central factor $`s(\upsilon_w)^{-j}`$. The central eigenvector equation therefore gives the exact normalization

```math
R(\tau_{w,j})\psi=\theta_w(j)\psi,\qquad
\theta_w(j)=t_w(j)\,\omega(\upsilon_w)^{-j}.
```

Here $`\upsilon_w`$ is the norm to $`K_0`$ of the idele equal to the chosen uniformizer at $`w`$ and $`1`$ elsewhere. This verifies every safe Hecke index, including $`j>a`$, for which both local sums are empty. For completeness their support is trivial at the dual component at $`w_1`$, as required by the regular-test argument: safety excludes $`w_1,\bar w_1`$, and excludes $`w|_{K_0}=\overline{w_1|_{K_0}}`$ because $`\mathfrak n\in w_1`$; the local factor and the central factor thus both have identity component at $`w_1`$.

Consequently [§19](#proof-19) (occurrence for a supplied definite test eigenform) applies to $`\psi`$, at the neat level just constructed, for the distinguished embedding $`\sigma`$ over $`s_0`$ used to choose $`\Psi`$ and every prescribed jump $`z\in J_{\kappa,a}(\sigma)`$. It gives word occurrence of $`\theta`$ in the exact nonnegative weight $`\mu+z`$ and with the number of markings chosen in [§18](#proof-18) (exact character and shifted Hodge exponent). Repeating the PEL and level choices gives this assertion for each $`\sigma`$ over $`s_0`$; it does not assert that the same PEL datum has different distinguished embeddings. The definite test eigenform is now constructed from the original form; it is no longer an extra supplied datum. This conclusion is conditional only on the exact existing draft premises recorded in [§9](#proof-9) (arithmetic PEL data, including the finite cut degree), [§12](#proof-12) (construction of the regular test function), [§13](#proof-13) (marked-to-definite comparison with the precise support hypotheses), [§16](#proof-16) (finiteness of all signed-frame double classes), [§17](#proof-17) (the coefficient representation, its restriction and central character), [§18](#proof-18) (exact character and shifted Hodge exponent) and [§20](#proof-20) (a neat level preserving the required safe places)–[§22](#proof-22) (a central eigenvector with every test and Hecke condition). It does not produce a universal family or a smooth proper model.


<a id="proof-23"></a>

### 23. Canonical theta coordinates have no common zero

We begin the universal-family construction without assuming its existence theorem. The additional existing draft premises used in this step are [Frobenius' dimension formula and spanning by twisted translations](grh_finrank_sq_eq_rel_index.md) and [the dual-lattice translates of a nonzero theta function span the theta space](grh_theta_space_le_of_theta_shift_mem.md). Their hypotheses concern complex lattices only and do not involve Galois representations or this target.

Fix a complex theta torus for the PEL datum $`D`$ constructed above. Write $`V`$ for its complex vector space, $`L`$ for its period lattice, $`B`$ for its real–complex form, $`e=E_B`$ for its [Riemann form](../definitions/grh_riemann_form.md), and $`r\ge3`$ for the integer in $`D`$. Thus $`\mathrm{Re}B`$ is symmetric, $`e(u,iu)>0`$ for $`u\ne0`$, and the period map identifies the alternating pairing with the trace pairing of the PEL datum. Write $`L_+`$ for the inverse image of the finite self-annihilating subgroup $`\Lambda`$ of [§9](#proof-9) (arithmetic PEL data, including the finite cut degree) in the rational period vectors. The finite group $`T`$ of that step is the quotient $`L^\perp/L`$, and

```math
L\subseteq r^{-1}L\subseteq L_+\subseteq L^\perp,
\qquad L_+^\perp=L_+.
```

Here duals use $`e`$. We justify these identifications, since they are needed before invoking a theta theorem. For rational period vectors, exponentiating the real trace pairing gives the finite adelic pairing defining $`T`$ and $`\Lambda`$, up to a unit of $`\widehat{\mathbb Z}`$. Such a unit does not change its annihilator: if the additive character is trivial on $`\alpha\mathbb Z`$, continuity makes it trivial on $`\alpha\widehat{\mathbb Z}`$, so multiplication by any unit, and then by its inverse, preserves triviality. This uses density of $`\mathbb Z`$ in $`\widehat{\mathbb Z}`$. Consequently the defining annihilator identities of $`T`$ and $`\Lambda`$ give the displayed dual identities on rational period vectors. They also give integrality of $`e`$ on $`L`$. Positivity makes this alternating form nondegenerate. In a $`\mathbb Z`$-basis of the full lattice $`L`$, its matrix is therefore an invertible integral matrix. A vector pairing integrally with $`L`$ has rational coordinates, by applying the inverse of this matrix to its integral pairing coordinates. Thus no extra real vectors occur in either dual; the rational calculation proves the full identities. Finally $`r^{-1}L\subseteq L_+`$ is exactly the requirement that $`\Lambda`$ contain the $`r`$-torsion. In particular $`e(L,L)\subseteq r^2\mathbb Z`$, since $`e(L_+,L_+)\subseteq\mathbb Z`$.

Let $`b`$ be the complex endomorphism induced by $`|T|\beta-\lfloor |T|/2\rfloor`$, and define $`\chi(u)=\exp(\pi i e(bu,u))`$. It preserves $`L_+`$: multiplication by $`|T|`$ sends $`L_+`$ into $`L`$, and the integral action of $`\beta`$ preserves $`L`$. Oddness of $`|T|`$ and $`\beta+\bar\beta=1`$ give $`b+b^*=1`$ with respect to $`e`$. Hence $`|\chi|=1`$, and expanding $`e(b(l+m),l+m)`$, using $`b+b^*=1`$ and $`e(bL_+,L_+)\subseteq\mathbb Z`$, gives

```math
\chi(l+m)=\chi(l)\chi(m)\exp(\pi i e(m,l))
\qquad(l,m\in L_+).
```

Indeed the difference of the two cross terms and $`e(m,l)`$ is $`2e(bl,m)`$, an even integer. Thus these are [Appell–Humbert data](../definitions/grh_is_appell_humbert.md) for both $`L_+`$ and $`L`$. The dimension formula at $`L_+`$ gives a one-dimensional [theta space](../definitions/grh_theta_space.md), since $`[L_+^\perp:L_+]=1`$. Choose a nonzero generator $`\theta`$. For each $`s\in T`$ choose a lift $`a_s\in L^\perp`$, with $`a_0=0`$, and put

```math
\theta_s(z)=\chi(a_s)^{-1}\exp(-B(a_s,z)-B(a_s,a_s)/2)\theta(z+a_s).
```

Each belongs to $`\Theta_L(B,\chi)`$, by its automorphy formula and $`a_s\in L^\perp`$. They span that space. In fact every $`a\in L^\perp`$ differs from some $`a_s`$ by an element of $`L`$; the automorphy formula makes $`\mathrm{sh}^B_a\theta`$ a nonzero scalar multiple of $`\mathrm{sh}^B_{a_s}\theta`$. The cited spanning result applied to $`\theta\ne0`$ now gives the assertion. The displayed exponential is the [twisted translation](../definitions/grh_theta_shift.md); changing the chosen generator only rescales all coordinates together.

For completeness, the absence of common zeros follows here from a product construction; it is not being assumed as a property of a purported theta embedding. Put $`B_1=B/r`$, so its Riemann form is integral on $`L`$. There is a unitary semicharacter $`\chi_1`$ for $`B_1`$ on $`L`$ with $`\chi_1^r=\chi|_L`$. To see this, choose a lattice basis $`l_1,\ldots,l_{2\dim V}`$, unit complex numbers $`c_i`$ with $`c_i^r=\chi(l_i)`$, and set

```math
\chi_1\left(\sum_i n_i l_i\right)
=\prod_i c_i^{n_i}
\exp\left(\pi i\sum_{i< j} n_i n_j E_{B_1}(l_j,l_i)\right).
```

Its cocycle identity follows by expanding the quadratic exponent: exchanging the order of two lattice basis vectors changes it by an even integer. Raising to the $`r`$th power gives a semicharacter for $`B`$ agreeing with $`\chi`$ on every basis vector; their quotient is a character trivial on the basis, so they agree on $`L`$. Extend $`\chi_1`$ arbitrarily off $`L`$, which does not affect its theta space. The same dimension formula for $`(L,B_1,\chi_1)`$ supplies a nonzero entire function $`h`$ in that theta space.

Fix $`z\in V`$. Choose $`u_1,\ldots,u_r\in V`$ with $`\sum_i u_i=0`$ and $`h(z+u_i)\ne0`$ for all $`i`$. Such a tuple exists: on $`V^{r-1}`$, each of the first $`r-1`$ factors $`h(z+u_i)`$ and the last factor $`h(z-\sum_{i< r}u_i)`$ is a nonzero entire function, since its argument map is surjective. Its nonvanishing locus is open and dense by the identity theorem, and finitely many such loci meet. If $`V=0`$, a nonzero theta function is a nonzero constant and the assertion is immediate. Define $`H_z(w)=\prod_{i=1}^r h(w+u_i)`$. Multiplying the $`r`$ automorphy formulas and using $`\sum_i u_i=0`$ gives

```math
H_z(w+l)=\chi(l)\exp(B(l,w)+B(l,l)/2)H_z(w),
\qquad H_z(z)\ne0.
```

Since $`H_z`$ lies in the span of the $`\theta_s`$, at least one $`\theta_s(z)`$ is nonzero. This proves the required finite-coordinate nonvanishing at every complex vector, including each chosen lift of a level-torsion point. In particular it proves more than nonvanishing of the individual theta functions.


<a id="proof-24"></a>

### 24. The projective flat closure of the theta-null data

Let $`F_D`$ be the finite level-torsion module consisting of classes killed by the nonzero level $`\mathfrak n`$. It is finite: for any integral lattice with its $`\mathcal O_E`$-action, the classes killed by $`\mathfrak n`$ form $`\mathfrak n^{-1}L/L`$, a finite lattice quotient. For every complex theta torus $`x`$ and every $`\omega\in F_D`$ choose a period lift $`a_\omega`$. [§23](#proof-23) (canonical theta coordinates have no common zero) defines the point

```math
q(x)=\left([\theta_s(a_\omega)]_{s\in T}\right)_{\omega\in F_D}
\quad\text{in}\quad
P_A=\prod_{\omega\in F_D}\mathbb P_A^{|T|-1},
\qquad A=M^{-1}\mathcal O_E.
```

We use the fixed complex embedding of $`A`$ associated with the distinguished place of the PEL datum. The point is independent of the chosen generator $`\theta`$ and of the period lifts: changing a lift by $`l\in L`$ multiplies every entry of that vector by the same nonzero factor $`\chi(l)\exp(B(l,a_\omega)+B(l,l)/2)`$. Each factor is therefore an actual projective point. For each fixed torus, $`z\mapsto[\theta_s(z)]`$ is a holomorphic map, by the entire coordinate functions and the no-common-zero result; this assertion alone does not claim holomorphic dependence on the torus parameter.

Take $`S\subseteq P_A`$ to be the reduced closed subscheme whose underlying closed set is the Zariski closure of all the $`q(x)`$, with $`x`$ ranging over the tori in all analytic families for $`D`$. This construction is defined without a moduli representability assertion. The ring $`A`$ is a localization of the Dedekind domain $`\mathcal O_E`$, hence is Noetherian. The ambient finite product is projective by the Segre embedding. Therefore $`S\to\mathrm{Spec}A`$ is projective and of finite presentation. Each of the given complex points factors through $`S`$: the ideal of the closed subset vanishes at it, and a map to a field kills its radical. Their images are Zariski dense in $`S`$ by construction, and $`S`$ is reduced.

In fact $`S`$ is flat over $`A`$. Let $`U\subseteq S`$ be affine, let $`0\ne c\in A`$, and suppose $`cf=0`$ for $`f\in\mathcal O_S(U)`$. At every selected complex point landing in $`U`$, the image of $`c`$ is nonzero, because $`A\hookrightarrow\mathbb C`$ is injective. Hence $`f`$ vanishes at every such point. These points are dense in $`U`$, so the zero set of $`f`$ is all of $`U`$ and $`f`$ belongs to every prime ideal of $`\mathcal O_S(U)`$. Reducedness gives $`f=0`$. Thus $`\mathcal O_S(U)`$ is torsion-free as an $`A`$-module. Localizing at any prime of $`A`$ gives a torsion-free module over a field or a [discrete valuation ring](../library/stacks_etale_descent_specialization/definitions/lib_stacks_discrete_valuation_ring.md). Over a [discrete valuation ring](../library/stacks_etale_descent_specialization/definitions/lib_stacks_discrete_valuation_ring.md), such a module is the directed union of its finitely generated torsion-free submodules, each free by elementary divisor reduction; filtered unions of flat modules are flat. This proves flatness locally on the base and hence on $`S`$.

For each $`\omega`$ the pullback of the hyperplane bundle of the corresponding factor of $`P_A`$ gives a line bundle $`C_\omega`$ on $`S`$ with its $`T`$-indexed sections. These sections generate $`C_\omega`$ everywhere, since the standard projective coordinates do. Their product gives the Segre embedding, and their restrictions at $`q(x)`$ have the required theta coordinates. Moreover any two morphisms from $`S`$ to a separated $`A`$-scheme agreeing on all the $`q(x)`$ are equal. Indeed their equalizer is closed, contains the dense family, and its defining ideal vanishes at that family; reducedness makes that ideal zero. This last argument applies on affine charts to sections and will justify uniqueness of extensions after existence is proved.

This establishes the projective, reduced, finite-presentation, flat base and its coordinate line bundles. It does not establish smoothness of that base, geometrically reduced special fibres of a theta-family closure, an abelian scheme, or extension of addition and the PEL action. None of those properties follows merely from flatness over the Dedekind base.


<a id="proof-25"></a>

### 25. Integral parameters and primitive coordinates on valuation arcs

The localization in [§9](#proof-9) (arithmetic PEL data, including the finite cut degree) makes $`r`$, $`|T|`$, and $`\bar\beta-\beta`$ units of $`A`$. To check the last assertion, let $`\mathfrak m`$ be any maximal ideal of $`A`$ and $`w`$ its inverse image in $`\mathcal O_E`$. The good-prime condition supplies an integer $`b_0`$ with $`\beta-b_0\in w`$ and $`(\beta-b_0,\bar\beta-b_0)=1`$. Thus $`\bar\beta-b_0\notin w`$, and subtracting gives $`\bar\beta-\beta\notin w`$. The same condition explicitly excludes $`r`$ and $`|T|`$ from $`w`$. Their images avoid every maximal ideal of $`A`$, which is exactly the assertion that they are units. Localization also makes $`\mathrm{Spec}A\to\mathrm{Spec}\mathcal O_E`$ a monomorphism: a ring map out of $`M^{-1}\mathcal O_E`$ is uniquely determined by its restriction, since all elements of $`M`$ must map to invertible elements. These are the algebraic base hypotheses in the family-from-points construction; they no longer remain implicit.

For any valuation subring $`V_0\subseteq\mathbb C`$ and any of the nonzero finite theta vectors at a level point, there is a primitive integral representative. Choose a coordinate $`c`$ of maximal valuation among its finitely many coordinates, for the multiplicative convention in which $`V_0=\{z:v(z)\le1\}`$. Its value is positive because the vector is nonzero. Dividing the whole vector by that coordinate puts every entry in $`V_0`$ and makes the $`c`$th entry $`1`$. Its reduction is consequently still nonzero. If an arc $`\alpha:\mathrm{Spec}V_0\to S`$ with generic point $`q(x)`$ is supplied, these representatives give its reduced projective coordinates: they define the unique extension of each generic projective point to $`\mathrm{Spec}V_0`$, by separatedness of projective space and the explicit integral ratios in the chart $`c\ne0`$. This is a coordinate calculation for an existing arc; neither existence of all required arcs nor preservation of the theta section ranks has been inferred from it.


<a id="proof-26"></a>

### 26. Boundedness of the torsion supremum for an arbitrary valuation

This step uses only the two existing draft complex theta premises already matched in [§23](#proof-23) (canonical theta coordinates have no common zero). In particular, [compactness for the usual complex absolute value](grh_is_compact_range_norm_theta_shift.md) is not a bound for the valuation considered here and is not used. Fix a full lattice $`L`$ in a finite-dimensional complex space $`V`$, positive Appell–Humbert data $`(C,\eta)`$ for $`L`$, and an integer $`n>0`$ such that $`\eta(l)^n=1`$ for every $`l\in L`$. Write $`U_u^C=\mathrm{sh}_u^C`$, let $`\mathcal T=(\mathbb QL)/L`$, and let $`v:\mathbb C\to\mathbb R_{\ge0}`$ be a multiplicative nonarchimedean valuation with $`v(0)=0`$ and $`v(1)=1`$. Here $`\mathbb QL`$ means the rational span of the lattice, not a tensor product equipped with an additional topology. For $`f\in\Theta_L(C,\eta)`$ put

```math
\phi_f(u)=v((U_u^C f)(0)).
```

The form $`E_C`$ is integral on $`L\times L`$: compare the multiplier identity with the same identity after exchanging its two arguments, obtaining $`\exp(2\pi i E_C(l,m))=1`$. Consequently $`E_C(u,z)`$ is rational whenever $`u,z\in\mathbb QL`$. Every factor $`\exp(\pi i E_C(u,z))`$ is a root of unity and has valuation $`1`$, since raising its valuation to a positive power gives $`1`$. Direct expansion of the definition of twisted translation gives

```math
U_u^C U_z^C=\exp(\pi i E_C(u,z))U_{u+z}^C.
```

For $`l\in L`$, automorphy gives $`U_l^C f=\eta(l)f`$. These facts prove that $`\phi_f`$ is independent of a representative of $`u\in\mathcal T`$, and that the size of $`U_z^C f`$ at $`u`$ is $`\phi_f(u+z)`$ for torsion $`z`$. If $`mz\in L`$, the multiplier of $`U_z^C f`$ is $`l\mapsto\eta(l)\exp(2\pi i E_C(l,z))`$, whose $`nm`$th power is $`1`$. Thus torsion translation preserves the class of data under consideration. Products also preserve it: sizes multiply pointwise, degrees add, and the product multiplier has finite order. Powers have degree $`kC`$ and size $`\phi_f^k`$.

We prove boundedness without a good-prime hypothesis. The case $`f=0`$ is immediate. Otherwise put $`D_1=4nC`$ and $`t(z)=f(2z)^n`$. The function $`t`$ is nonzero because $`z\mapsto2z`$ is surjective. Both $`t`$ and $`f^{4n}`$ belong to $`\Theta_L(D_1,1)`$. For $`t`$, this follows from $`\eta(2l)=\eta(l)^2`$ and

```math
t(z+l)=\eta(l)^{2n}\exp(4nC(l,z)+2nC(l,l))t(z)
=\exp(D_1(l,z)+D_1(l,l)/2)t(z).
```

The assertion for $`f^{4n}`$ follows by raising its automorphy formula to the $`4n`$th power. The form $`D_1`$ is positive, and its Riemann form is even integral on $`L`$, so $`(D_1,1)`$ is indeed Appell–Humbert data. Apply the [dual-translation spanning result](grh_theta_space_le_of_theta_shift_mem.md) to the nonzero function $`t`$. There are finitely many $`a_j\in L_{D_1}^{\perp}`$ and $`c_j\in\mathbb C`$ with

```math
f^{4n}=\sum_j c_j U_{a_j}^{D_1}t.
```

Each $`a_j`$ lies in $`\mathbb QL`$: the matrix of the nondegenerate integral alternating form $`E_{D_1}`$ in a lattice basis has a rational inverse. Choose $`N>0`$ with $`Na_j\in L`$ for every $`j`$, and set $`K=\max_j v(c_j)`$. The index set is nonempty, since $`f^{4n}\ne0`$. Applying $`U_x^{D_1}`$ to the displayed identity, evaluating at zero, and discarding the valuation-one commutation factors gives, for every torsion $`x`$,

```math
\phi_f(x)^{4n}\le K\max_j\phi_f(2x+2a_j)^n.
```

Indeed $`(U_y^{D_1}t)(0)=\bigl((U_{2y}^C f)(0)\bigr)^n`$, directly from real bilinearity of $`C`$. To bound a specified $`u\in\mathcal T`$, choose $`m>0`$ with $`mu=0`$ and take the finite group $`G_{Nm}=((Nm)^{-1}L)/L`$. It contains $`u`$ and every $`a_j`$ and is stable under $`x\mapsto2x+2a_j`$. If $`M`$ is the maximum of $`\phi_f`$ on that group, the preceding inequality at a maximum gives $`M^{4n}\le KM^n`$. When $`M>0`$, cancellation yields $`M^{3n}\le K`$; when $`M=0`$ there is nothing to prove. Therefore, for every $`u`$,

```math
\phi_f(u)\le\max(1,K),\qquad \|f\|_v:=\sup_{u\in\mathcal T}\phi_f(u)<\infty.
```

This constant depends on the single finite spanning identity, not on the torsion order of $`u`$. Also $`\|f\|_v>0`$ when $`f\ne0`$: rational lattice coordinates are dense in the underlying real vector space, so a continuous function vanishing on all of $`\mathbb QL`$ is zero, while the exponential factors never vanish. We now have genuine finite positive suprema for nonzero theta functions at any such valuation. In particular all subsequent products and translated-product suprema are finite. This settles the boundedness part of the valuation claim in the earlier boundary.


<a id="proof-27"></a>

### 27. Sharp translation bounds imply multiplicativity

For a positive degree $`C`$ and $`w\in\mathcal T`$, say that its translation defect is at most $`D\ge0`$ if every size $`\phi`$ of degree $`C`$ and finite-order multiplier satisfies

```math
\phi(y)^2\le D\sup_x\phi(x)\phi(x+w)\qquad(y\in\mathcal T).
```

This is a local definition used in this proof. The supremum exists by [§26](#proof-26) (boundedness of the torsion supremum for an arbitrary valuation). We next prove the mixed-product consequence in full. Let $`\phi,\psi`$ have degrees $`C,C'`$, fix $`x,y,w\in\mathcal T`$, and put $`d=y-x-w`$. Assume that the degree $`C+C'`$ has translation defect at most $`1`$ at $`d`$. For integers $`j`$ set

```math
F_j=\sup_z\phi(z)\psi(z+w+jd).
```

The functions $`z\mapsto\phi(z)\psi(z+w+jd)`$ are sizes of degree $`C+C'`$, by [§26](#proof-26) (boundedness of the torsion supremum for an arbitrary valuation). The assumed bound and the identity

```math
\phi(z)\psi(z+w+jd)\phi(z+d)\psi(z+w+(j+1)d)
=\bigl(\phi(z)\psi(z+w+(j+1)d)\bigr)
 \bigl(\phi(z+d)\psi(z+w+jd)\bigr)
```

give $`F_j^2\le F_{j-1}F_{j+1}`$. Passing from pointwise squares to the square of the supremum is valid for bounded nonnegative sets. Since $`d`$ is torsion, the finite-valued sequence indexed by integers modulo its order has a maximum $`M`$. If $`M=0`$ all its terms are zero. Otherwise, at an index attaining $`M`$, both adjacent terms are at most $`M`$, and $`M^2\le F_{j-1}F_{j+1}`$ forces both of them to equal $`M`$. Repetition around the cycle proves that every $`F_j=M`$. Since $`x+w+d=y`$, this proves

```math
\phi(x)\psi(y)\le F_1=F_0=\sup_z\phi(z)\psi(z+w).
```

In particular, if every positive degree has translation defect at most $`1`$ at every torsion point, take $`w=0`$ and then take suprema independently over $`x`$ and $`y`$. One obtains

```math
\left(\sup_x\phi(x)\right)\left(\sup_y\psi(y)\right)
\le\sup_z\phi(z)\psi(z).
```

The reverse inequality follows pointwise from the two separate upper bounds. Thus the desired multiplicativity follows exactly from those sharp defect bounds. This argument includes zeros and does not assume that a supremum is attained on all torsion points.

We also record the precise contraction calculation needed later. Fix any family $`(C_i,w_i)`$. Suppose there is one finite common defect bound $`D_0`$ for the family, and suppose $`C_*>0`$ has the following property: whenever $`D`$ is a common bound for that family, $`DC_*`$ is a common bound for the doubled degrees $`(2C_i,w_i)`$. Applying the latter bound to $`f^2`$ gives

```math
\phi_f(y)^4\le DC_*\left(\sup_x\phi_f(x)\phi_f(x+w_i)\right)^2.
```

Taking square roots shows that $`\sqrt{DC_*}`$ is a common bound for the original family. If $`D_0=0`$, every larger bound already works. Otherwise iteration gives common bounds $`C_*(D_0/C_*)^{2^{-k}}`$, tending to $`C_*`$. Taking limits in the real inequalities proves that $`C_*`$ itself is a common bound. Thus a descent estimate with a fixed loss becomes a sharp estimate when that loss equals $`1`$. This is an implication with explicit hypotheses; neither the initial common bound nor the descent estimate has been assumed to hold for the present PEL datum.


<a id="proof-28"></a>

### 28. Expanding coprime endomorphisms at a good centre

The additional exact draft premise here is [Dirichlet's S-unit theorem](../library/neukirch_algebraic_number_theory/assets/lib_s_unit_theorem.md), used with just the infinite places, in its full-lattice formulation. Retain the theta torus of [§23](#proof-23) (canonical theta coordinates have no common zero), and write $`\sigma_0=\Psi_{v_0}`$. Suppose the valuation ring of $`v`$ contains $`\sigma_0(\mathcal O_E)`$ and has a good centre $`\mathfrak w`$ there. The good-prime condition supplies a rational prime $`p`$, an integer $`b_0`$, and a nonzero prime $`\mathfrak q\ne\mathfrak w`$ with

```math
p,\beta-b_0\in\mathfrak q,\qquad
p,\beta-b_0\in\mathfrak w,\qquad
(\beta-b_0,\bar\beta-b_0)=1.
```

In particular $`v(p)<1`$, $`v(\sigma_0(\bar\beta-b_0))=1`$, and $`\mathfrak q\ne\bar{\mathfrak q}`$. For the second equality, the element lies outside the centre and is integral; for the last assertion, equality of the primes would place both coprime elements in $`\mathfrak q`$.

By the already used finite-class-group premise, choose $`h>0`$ and $`a_0\ne0`$ integral with $`(a_0)=\mathfrak q^h`$. Let $`d=[E:\mathbb Q]/2`$ and list one embedding $`\sigma`$ for each infinite place. Put $`\kappa=d^{-1}\sum_\sigma\log|\sigma(a_0)|>0`$. Positivity follows from $`|N_{E/\mathbb Q}(a_0)|=N(\mathfrak q)^h>1`$, and each complex place occurs twice in that norm. The logarithms of the absolute values of units form a full lattice in the hyperplane of coordinate sum zero, by the stated S-unit premise (the normalized complex absolute values square the usual ones, which only rescales the lattice). A bounded fundamental parallelepiped therefore supplies units $`u_j`$ and a constant $`R_0`$ such that

```math
\left|\log|\sigma(u_j)|-j\bigl(\kappa-\log|\sigma(a_0)|\bigr)\right|\le R_0
\quad\text{for all }\sigma\text{ and }j\ge1.
```

Set $`a_j=u_ja_0^j`$ and $`c_j=\bar a_j`$. Both are integral and $`(a_j)=\mathfrak q^{hj}`$, while $`|\sigma(a_j)|\ge\exp(j\kappa-R_0)`$ at every complex embedding; the same lower bound holds for $`c_j`$. The ideals of $`c_j`$ and $`\bar c_j`$ are supported at the distinct primes $`\bar{\mathfrak q}`$ and $`\mathfrak q`$, so these elements are coprime nonunits. Since $`p\in\mathfrak q`$, $`a_j\mid p^{hj}`$, hence $`c_j\mid p^{hj}`$ too. In particular $`c_j-\bar c_j\ne0`$, as otherwise their nontrivial principal ideals would have both disjoint supports.

Let $`F(x)`$ be the complex-linear action of $`x\in\mathcal O_E`$ on $`V`$ transported by the period map. It preserves $`L`$. Its fixed standard complex decomposition has eigencharacters $`\sigma_0`$, $`\bar\sigma_0`$, and $`\Psi_v`$ for $`v\ne v_0`$, with respective multiplicities $`1,a-1,a`$. Thus $`\|F(c_j)^{-1}\|\to0`$: in that fixed decomposition all inverse scalar factors tend to zero, and transport through one fixed linear isomorphism preserves this convergence.

We check the determinant-unit condition without identifying valuations of different embeddings. Every algebraic integer $`z\in\mathbb C`$ has $`v(z)\le1`$. Indeed, if $`v(z)>1`$, in a monic integral polynomial for $`z`$ its top power has strictly larger valuation than every lower term, contradicting the nonarchimedean inequality after moving that power to the other side; integer coefficients have valuation at most $`1`$. Choose $`t\in\mathfrak q\setminus\mathfrak w`$, possible because distinct nonzero primes are maximal. The relation $`a_j\mid t^{hj}`$ and $`v(\sigma_0(t))=1`$ then force $`v(\sigma_0(a_j))=1`$, since both factors in this divisibility relation have valuation at most $`1`$. For any embedding $`\tau`$ with $`\tau(\beta)=\sigma_0(\bar\beta)`$, the relation $`a_j\mid(\beta-b_0)^{hj}`$ likewise forces $`v(\tau(a_j))=1`$: the image of $`\beta-b_0`$ is the unit $`\sigma_0(\bar\beta-b_0)`$. The PEL embedding condition says exactly that each $`\Psi_v`$, $`v\ne v_0`$, has this property; so does $`\bar\sigma_0`$. All the scalar factors in the above complex determinant of $`F(a_j)`$ therefore have valuation $`1`$. Since $`\bar c_j=a_j`$, we have proved

```math
v(\det_{\mathbb C}F(\bar c_j))=1.
```

For clarity, these actions admit the positive Hermitian form required in the next kernel calculation. Put $`H(x,y)=(B(x,y)+B(ix,iy))/2`$. Symmetry of $`\mathrm{Re}B`$ and complex linearity in the second argument give $`H(y,x)=\overline{H(x,y)}`$, $`E_H=E_B`$, and $`H(x,x)=\pi E_B(x,ix)>0`$ for $`x\ne0`$. These identities follow by expanding the two terms; for the diagonal identity use $`\mathrm{Re}B(ix,x)=-\mathrm{Im}B(x,x)`$. The adjoint identity for $`B`$ passes to $`H`$, since $`F(x)`$ commutes with $`i`$. Thus $`F(\bar x)`$ is the $`H`$-adjoint of $`F(x)`$, $`E_H`$ is integral on $`L`$, and $`\beta+\bar\beta=1`$ still holds. Its dual lattice is exactly that of $`B`$, so $`|T|L_H^\perp\subseteq L`$ and $`p\nmid|T|`$.

There is also no outstanding arithmetic issue in imposing the finite congruences for the kernel argument. Fix an integer $`i>0`$ prime to $`p`$ and put $`N=|T|`$. The elements $`c_j,\bar c_j`$ are units in the finite ring $`\mathcal O_E/(Ni)`$, because their ideals are supported over $`p`$. Replacing $`c_j`$ by a common positive power of these two residue-unit orders makes both $`c_j`$ and $`\bar c_j`$ congruent to $`1`$ modulo $`Ni`$. Hence both act as the identity on $`L_{iH}^\perp/L`$, since $`NiL_{iH}^\perp\subseteq L`$. All previously established coprimality, $`p`$-power divisibility and determinant-unit conditions persist. Taking $`j`$ sufficiently large first makes every scalar absolute value exceed any chosen bound greater than $`1`$; any subsequent positive power preserves that bound and the smallness of the inverse. Integers $`i`$ prime to $`p`$ are unbounded, and $`iH-C`$ is Riemann-positive for all sufficiently large $`i`$, for any fixed positive degree $`C`$, by compactness of the unit sphere and the strict positivity of $`H`$. This gives the expansion and congruence hypotheses for the kernel calculation.


<a id="proof-29"></a>

### 29. The kernel averaging operator and its normalization

The only additional draft premise in this step is [the Gaussian integral for an accretive matrix](../library/folland_harmonic_phase_space/assets/lib_complex_gaussian_integral_accretive.md). With Lebesgue measure divided by $`\pi^{\dim V}`$, the integral of $`\exp(-z^*Az)`$ is $`\det(A)^{-1}`$ when $`A+A^*`$ is positive definite. This calculation also uses the [theta dimension and spanning theorem](grh_finrank_sq_eq_rel_index.md). [Schur’s lemma](grh_schur_lemma.md) is used only for the scalar conclusion, which also follows directly from that spanning theorem. The calculation is conditional on the stated premises and derives the kernel normalization below.

Here and in the next steps suppress $`F`$ in actions, put $`e=E_H`$, $`\chi(x)=\exp(\pi i e(\beta x,x))`$, and write $`N_x=\chi(x)^{-1}U_x^H`$. The identities used below, obtained by expanding these definitions, are

```math
N_xN_y=\exp(2\pi i e(\beta x,y))N_{x+y},\qquad
N_xN_y=\exp(2\pi i e(x,y))N_yN_x.
```

The adjoint identity gives $`e(\beta x,y)+e(x,\beta y)=e(x,y)`$. Consequently $`\chi`$ is a semicharacter on $`L`$; $`\chi(l)^2=1`$ there, because $`\beta l,l\in L`$. The theta space $`\Theta=\Theta_L(H,\chi)`$ consists of entire functions fixed by every $`N_l`$, $`l\in L`$. Both $`\beta`$ and all integral endomorphisms preserve $`L^\perp`$, by their adjoints preserving $`L`$. If $`x,y`$ are torsion modulo $`L`$, every phase in these two identities has valuation $`1`$.

Fix nonzero coprime $`c,d=\bar c`$ with $`\kappa=c-d\ne0`$, and suppose $`c,d`$ act identically on $`L^\perp/L`$. Set $`K_d=d^{-1}L/L`$, $`n_d=|K_d|`$, $`P(t)=t\circ c\circ d^{-1}`$ and

```math
Q_c(t)=\sum_{z\in K_d}N_{dz}P(t).
```

Representative choices are harmless. Indeed $`N_{dl}P=P N_{cl}`$ for $`l\in L`$, as follows from $`d=c^*`$ in the definition, and $`N_{cl}t=t`$. The cocycle between $`dz\in L`$ and $`dl\in L`$ is $`1`$. Replacing $`z`$ by $`z+l`$ therefore changes no summand on $`\Theta`$. The same argument shows $`N_lQ_ct=Q_ct`$ for $`l\in L`$: write $`l=du`$, $`u\in d^{-1}L`$, and reindex the summands by $`z\mapsto z+u`$; all cocycles between their lattice translation vectors are $`1`$. The summands are entire, so $`Q_c`$ is an endomorphism of $`\Theta`$.

It is scalar. For $`a\in L^\perp`$, the intertwining identity $`PN_{ca}=N_{da}P`$ and $`e(da,dz)=e(a,cdz)\in\mathbb Z`$ show $`Q_cN_{ca}=N_{da}Q_c`$. Moreover $`ca-da\in L`$, and

```math
N_{ca}t=\exp(-2\pi i e(\beta da,(c-d)a))N_{da}t=N_{da}t
\quad(t\in\Theta),
```

since $`\beta da\in L^\perp`$. Each of these operators is a nonzero scalar multiple of $`N_a`$, because $`ca-a,da-a\in L`$. Thus $`Q_c`$ commutes with $`N_a`$, and hence with $`U_a^H`$, for all $`a\in L^\perp`$. Indeed $`Q_c`$ has a complex eigenvalue $`\mu`$ because the theta space is nonzero and finite dimensional. Its $`\mu`$-eigenspace is nonzero and stable under all dual translations, since these commute with $`Q_c`$. The translates of any nonzero eigenvector span the theta space by the theta spanning premise. Hence the eigenspace is the whole theta space and $`Q_c=\mu\,\mathrm{id}_\Theta`$.

We calculate the scalar rather than merely asserting its nonvanishing. Define

```math
K(x,y)=\sum_{l\in L}\chi(l)^{-1}
 \exp\bigl(H(x,y-x+l)-H(l,y)-H(l,l)/2\bigr).
```

The series converges absolutely and locally uniformly: its summands have modulus at most $`\exp(-H(l,l)/2+C\|l\|+C)`$ on a compact set of $`(x,y)`$, and a positive definite quadratic form dominates the linear term. Automorphy in $`y`$ follows by reindexing $`l\mapsto l-m`$, $`m\in L`$, using the semicharacter law; so $`K(x,\cdot)\in\Theta`$. Reindexing in the first variable gives

```math
K(x+l,y)=\chi(l)^{-1}\exp(-H(l,x)-H(l,l)/2)K(x,y).
```

On the diagonal the sum is

```math
K(x,x)=\sum_{l\in L}\chi(l)^{-1}\exp(-H(l,l)/2)
                         \exp(2\pi i e(x,l)).
```

Its mean over $`V/L`$ is $`1`$: termwise integration is allowed by the preceding Gaussian bound; a nonzero $`l`$ defines a nontrivial character, since $`e`$ is nondegenerate, and translation invariance makes its mean zero. The zero term is $`1`$. In particular $`\Theta\ne0`$ without an additional kernel hypothesis.

Use the first-variable transformation on $`Q_c(K(dx,\cdot))(dx)`$. Term by term this gives

```math
\mu K(dx,dx)=\sum_{z\in K_d}K(d(x+z),c(x+z)).
```

The function on the right before translation is $`L`$-periodic: for $`l\in L`$, transform both arguments by $`dl,cl`$, and cancel the exponents using adjointness and $`cd=dc`$; the canonical multipliers cancel by the same identity. Taking means, and using that the surjective torus endomorphism $`d`$ preserves normalized Haar mean, yields

```math
\mu=n_d M_c,\qquad M_c=\mathrm{mean}_{V/L}K(dx,cx).
```

For completeness, the opposite operator $`Q_d`$ has scalar $`\nu=\overline\mu`$. The lattice index is $`n_c=n_d=\delta\overline\delta`$, where $`\delta=\det_{\mathbb C}d`$: in a real lattice basis the index of $`dL`$ is its real determinant, equal to the squared modulus of its complex determinant. Conjugating the summand indexed by $`l`$ in $`K(dx,cx)`$ gives the summand indexed by $`-l`$ in $`K(cx,dx)`$. Here $`H(cx,cx)=H(dx,dx)`$, and $`\chi(-l)=\overline{\chi(l)}`$. Hence the means and their scalar multiples are conjugate.

We next compute $`Q_dQ_c`$ explicitly. Intertwining $`P^{-1}N_{dz}=N_{cz}P^{-1}`$ gives

```math
Q_dQ_ct=\sum_{z\in K_d}\sum_{y\in K_c}N_{cy}N_{cz}t
=\sum_{z\in K_d}\left(\sum_{y\in K_c}\exp(2\pi i e(cy,cz))\right)N_{cz}t.
```

The inner phase is a well-defined character of $`K_c`$, since $`dcz\in L`$. Its sum is zero unless it is trivial: translating a finite character sum by an element where the character is not $`1`$ proves this elementary assertion. Triviality means $`cz\in L^\perp`$, as $`cy`$ ranges through all of $`L`$ modulo $`cL`$. Then $`dcz-cz\in L`$, by the identity action of $`d`$ on $`L^\perp/L`$, and $`dcz\in L`$, so $`cz\in L`$. Coprimality and $`dz\in L`$ imply $`z\in L`$: apply a relation $`uc+vd=1`$ to $`z`$. Thus only $`z=0`$ survives, and its contribution is $`n_c t`$. Consequently

```math
\mu\overline\mu=n_d=\delta\overline\delta>0.
```

It remains to control the phase of $`\mu`$. This is the part for which an absolute-value or a scalar-operator argument alone would not suffice. Put $`a=\bar\beta\kappa-c`$; its adjoint is itself, since $`\bar\kappa=-\kappa`$ and $`\beta+\bar\beta=1`$. On $`K_\kappa=\kappa^{-1}L/L`$ define

```math
q(z)=\exp H(z,\kappa a z),\qquad G=\sum_{z\in K_\kappa}q(z).
```

This is well-defined. If $`x-y=l\in L`$ and $`\kappa x\in L`$, set $`m=a(\kappa x-\beta\kappa l)\in L`$. Expansion using $`a^*=a`$, $`\kappa^*=-\kappa`$ gives

```math
H(x,\kappa ax)-H(y,\kappa ay)=H(l,m)-H(m,l)\in2\pi i\mathbb Z.
```

In particular $`q(l)=1`$. If $`n=|K_\kappa|`$, then $`nz\in L`$ and $`q(z)^{n^2}=q(nz)=1`$.

Here is an elementary proof that $`G^4`$ is real, including the finite quadratic-sum step. There are integers $`a_1,a_2,a_3,a_4`$ with $`S=\sum a_i^2\equiv-1\pmod{n^2}`$. For an odd prime $`r`$, the two subsets of $`\mathbb F_r`$ consisting of squares and of $`-1`$ minus squares have cardinalities $`(r+1)/2`$, so intersect. This gives a solution $`x^2+y^2=-1`$ with at least one nonzero coordinate; changing that coordinate by a multiple of $`r^j`$ lifts a solution modulo $`r^j`$ to one modulo $`r^{j+1}`$, since its derivative is a unit modulo $`r`$. At $`2`$, the four coordinates $`(2,1,1,1)`$ give $`-1`$ modulo $`8`$; for $`j\ge3`$, changing an odd coordinate by $`2^{j-1}`$ toggles its square by $`2^j`$ modulo $`2^{j+1}`$, so gives successive lifts. The solutions modulo $`2`$ and $`4`$ are obtained by reduction. The Chinese remainder theorem, applied separately to each coordinate, gives the stated congruence modulo $`n^2`$; for $`n=1`$ there is nothing to prove.

Let

```math
M=\begin{pmatrix}
a_1&a_2&a_3&a_4\\
-a_2&a_1&-a_4&a_3\\
-a_3&a_4&a_1&-a_2\\
-a_4&-a_3&a_2&a_1
\end{pmatrix}.
```

One has $`M^tM=MM^t=S I`$. On $`K_\kappa^4`$, this matrix is invertible with inverse $`-M^t`$, since $`S\equiv-1\pmod n`$. Bilinearity cancels all cross terms and gives $`\prod_i q((Mz)_i)=\prod_i q(z_i)^S=\prod_i\overline{q(z_i)}`$. Reindexing the finite sum over $`K_\kappa^4`$ by $`M`$ proves $`G^4=\overline G^4`$.

To connect this sum to the mean, choose a complex basis, write $`H(x,y)=x^*Jy`$ with $`J`$ positive Hermitian, and give $`V`$ the corresponding measure $`d\lambda/\pi^{\dim V}`$. Denote the positive covolume of $`L`$ for this measure by $`b_L`$. Every lattice vector has a unique description $`\kappa(z+l)`$ with $`z`$ ranging over fixed lifts of $`K_\kappa`$ and $`l\in L`$. A direct substitution in the exponent of $`K(dx,cx)`$ gives the identity

```math
\chi(\kappa u)^{-1}
\exp\bigl(H(dx,\kappa x+\kappa u)-H(\kappa u,cx)-H(\kappa u,\kappa u)/2\bigr)
=q(u)\exp H(x+u,\kappa c(x+u)).
```

Indeed the terms involving $`u`$ alone on the left are $`H(u,\bar\beta\kappa^2u)`$, and subtracting $`H(u,\kappa cu)`$ is exactly the exponent of $`q(u)`$. Since $`q(z+l)=q(z)`$, unfolding over a fundamental domain yields

```math
M_c=\frac{G}{b_L}\int_V\exp H(x,\kappa cx)\,\frac{d\lambda(x)}{\pi^{\dim V}}
=\frac{G}{b_L\det(-J\kappa c)}.
```

All exchanges are absolutely integrable: the real part of $`H(x,\kappa cx)`$ is $`-H(\kappa x,\kappa x)/2`$, and $`\kappa`$ is invertible. Thus $`-J\kappa c`$ has positive Hermitian part, exactly the checked hypothesis of [the accretive Gaussian-integral formula](../library/folland_harmonic_phase_space/assets/lib_complex_gaussian_integral_accretive.md). Since $`\det c=\overline\delta`$,

```math
M_c\overline\delta=\frac{G}{b_L\det J\det(-\kappa)}.
```

The first two factors in the denominator are positive real numbers. Also $`\det\kappa`$ has real fourth power, because $`\kappa^*=-\kappa`$ implies $`\overline{\det\kappa}=(-1)^{\dim V}\det\kappa`$. Therefore $`(M_c\overline\delta)^4`$, and hence $`(\mu\overline\delta)^4`$, is real. Combining this with $`\mu\overline\mu=\delta\overline\delta`$ gives

```math
\mu^4\overline\delta^{4}=\overline\mu^{4}\delta^4,
\qquad \mu^8=\delta^8.
```

The last implication follows by multiplying the first equality by $`\mu^4`$ and cancelling the nonzero $`\overline\delta^4`$. In particular the determinant-unit condition of [§28](#proof-28) (expanding coprime endomorphisms at a good centre) proves $`v(\mu)=1`$. This establishes the complete kernel identity, including its unit normalization.


<a id="proof-30"></a>

### 30. The sharp bound at a kernel point

Keep the hypotheses of [§29](#proof-29) (the kernel averaging operator and its normalization), let $`p`$ be prime with $`v(p)<1`$, suppose $`v(\det d)=1`$, and let $`w\in\mathcal T`$ satisfy $`cw=0`$ and $`p^nw=0`$. We first prove the bound for the canonical theta space of $`H`$. For $`\zeta^{p^n}=1`$ one has $`v(\zeta)=1`$ and

```math
v(\zeta-1)\le\rho:=v(p)^{1/p^n}<1.
```

Indeed $`\zeta`$ and $`\zeta-1`$ lie in the valuation ring. In its quotient modulo $`p`$, the binomial identity is $`(\zeta-1)^{p^n}=\zeta^{p^n}-1=0`$: for $`0< j< p^n`$ the binomial coefficients are divisible by $`p`$, as follows either by iterating $`(X+Y)^p=X^p+Y^p`$ in characteristic $`p`$ or by expanding that identity $`n`$ times. Thus $`(\zeta-1)^{p^n}\in p\mathcal O_v`$, giving the inequality. This includes $`n=0`$, when $`\zeta=1`$.

Choose $`\alpha,\gamma\in\mathcal O_E`$ with $`\alpha c+\gamma d=1`$ and put $`u=\gamma w`$. Then $`cu\in L`$ and $`du-w\in L`$. Let $`f\in\Theta`$ and $`M=\sup_x v(N_xf(0))`$, finite by [§26](#proof-26) (boundedness of the torsion supremum for an arbitrary valuation). Apply $`N_{dq}(N_{du}-1)`$ to $`Q_cf=\mu f`$. Since $`N_{du}P=P N_{cu}`$, and $`N_{cu}f=f`$, commute $`N_{du}`$ through each $`N_{dz}`$ in the sum. This gives

```math
\mu N_{dq}(N_{du}-1)f
=\sum_{z\in K_d}(\zeta_z-1)N_{dq}N_{dz}P f,
\qquad \zeta_z=\exp(2\pi i e(du,dz)).
```

Here $`\zeta_z^{p^n}=1`$, because $`p^ndu,dz\in L`$. At zero every summand following $`\zeta_z-1`$ has valuation at most $`M`$: use $`N_{dq}P=P N_{cq}`$ and the same identity for $`z`$, then evaluate $`P`$ at zero; the only additional factors are phases at torsion arguments. The nonarchimedean sum inequality and $`v(\mu)=1`$ therefore give

```math
v\bigl(N_{dq}N_{du}f(0)-N_{dq}f(0)\bigr)\le\rho M.
```

The map $`q\mapsto dq`$ is surjective on $`\mathcal T`$: $`d^{-1}`$ maps rational lattice vectors to rational lattice vectors, since $`d`$ has an integral invertible matrix over $`\mathbb Q`$. Set $`x=dq`$. The two terms on the left have respective valuations $`\phi_f(x+w)`$ and $`\phi_f(x)`$. If $`\phi_f(x)>\rho M`$, the ultrametric inequality forces these valuations to be equal. For $`M>0`$, take $`x`$ with $`\phi_f(x)`$ arbitrarily close to $`M`$; these points eventually satisfy that strict inequality. Hence

```math
M^2\le\sup_x\phi_f(x)\phi_f(x+w).
```

The reverse inequality is immediate; $`M=0`$ is harmless. This proves defect at most $`1`$ on the canonical theta space.

We explain the passage to an arbitrary positive datum $`(C,\eta)`$ when $`H-C`$ is Riemann-positive. Choose a nonzero $`g`$ for the positive datum $`(H-C,\chi\eta^{-1})`$ by the checked dimension premise. This multiplier has finite order and satisfies the required semicharacter law. Put $`M_g=\sup\phi_g>0`$. Fix torsion $`x,s`$, put $`h=s-x`$, and choose the torsion vector $`b`$ uniquely characterized by $`e(l,b)=E_C(l,h)`$ for all real $`l`$. Such a vector exists by nondegeneracy, and is torsion because the two integral alternating matrices in a lattice basis have rational inverses. Set $`a=b-h`$. The product $`(U_a^Cf)(U_b^{H-C}g)`$ has degree $`H`$ and canonical multiplier: its additional character is

```math
\exp\bigl(2\pi i(E_C(l,a)+E_{H-C}(l,b))\bigr)=1.
```

Its size at $`s-b`$ is $`\phi_f(x)\phi_g(s)`$. The canonical bound and the separate upper bounds for $`g`$ give

```math
\phi_f(x)^2\phi_g(s)^2
\le M_g^2\sup_z\phi_f(z)\phi_f(z+w).
```

Take the supremum over $`s`$ and cancel $`M_g^2>0`$. Thus every positive degree $`C`$ with $`H-C`$ positive has defect at most $`1`$ at $`w`$, for every finite-order multiplier.

Applying this to the expanding $`c_j`$ of [§28](#proof-28) (expanding coprime endomorphisms at a good centre) gives the following stronger usable conclusion. For each $`c_j`$ and every positive degree $`C`$, every $`w`$ killed by $`c_j`$ has defect at most $`1`$ in degree $`C`$. To see this, $`c_j\mid p^k`$ makes $`p^kw\in L`$. Choose $`i`$ prime to $`p`$ with $`iH-C`$ positive, and take a positive power of $`c_j`$ and $`d_j`$ acting identically on $`L_{iH}^\perp/L`$, as [§28](#proof-28) (expanding coprime endomorphisms at a good centre) allows. The hypotheses of [§29](#proof-29) (the kernel averaging operator and its normalization) and the determinant unit persist, and the power of $`c_j`$ still kills $`w`$. Use the preceding result with Hermitian form $`iH`$. We have therefore proved, rather than assumed, sharp bounds in every degree at every kernel point for endomorphisms with arbitrarily small inverse.


<a id="proof-31"></a>

### 31. Descent with its cardinality loss

Fix a nonzero integral endomorphism $`c`$ for which every point of $`K_c`$ has defect at most $`1`$ in every positive degree. Write $`n_c=|K_c|`$ and $`L_c=v(n_c)^{-2}`$, a finite positive real number. If degree $`H`$ has defect at most $`D`$ at $`cw`$, and $`c^*H-C`$ is Riemann-positive, we claim that degree $`C`$ has defect at most $`DL_c`$ at $`w`$.

It suffices first to handle the canonical theta space for the pulled-back form $`c^*H`$: the transfer argument at the end of [§30](#proof-30) (the sharp bound at a kernel point) works with any constant and then passes to $`C`$. For $`t`$ in that canonical theta space put $`g=t\circ c^{-1}`$ and, for a character $`\xi:K_c\to\mathbb C^\times`$, set

```math
s_\xi=\sum_{k\in K_c}\xi(-k)N_{ck}g.
```

Here $`N`$ refers to $`H`$. The cocycle on lattice vectors is $`1`$, $`g`$ is fixed by $`N_{cl}`$, and translation of this finite sum by $`N_{cy}`$, $`y\in c^{-1}L`$, multiplies it by $`\xi(y)`$. Thus $`s_\xi`$ is a theta function of degree $`H`$ with multiplier $`l\mapsto\chi(l)\xi(c^{-1}l)`$, of finite order dividing $`2n_c`$. Character orthogonality gives

```math
\sum_\xi s_\xi=n_c g.
```

There are $`n_c`$ characters and their sums vanish at nonzero elements: this follows by expressing the finite abelian group as a product of cyclic groups and summing the corresponding geometric series. Evaluate after $`N_{cx}`$, use $`N_{cy}g=(N_y^{c^*H}t)\circ c^{-1}`$, and apply the degree-$`H`$ bound to each $`s_\xi`$. The ultrametric inequality gives

```math
v(n_c)^2\phi_t(x)^2
\le D\max_\xi\sup_y\phi_{s_\xi}(y)\phi_{s_\xi}(y+cw).
```

On expanding the two finite sums, each product on the right is at most the maximum of

```math
\phi_t(c^{-1}y+i)\phi_t(c^{-1}y+w+j),\qquad i,j\in K_c;
```

phases and character values have valuation $`1`$. For any such $`i,j`$, [§27](#proof-27) (sharp translation bounds imply multiplicativity)'s mixed-product implication, applied to the two sizes of degree $`c^*H`$, shift $`w`$, and difference $`j-i`$, bounds this expression by $`\sup_z\phi_t(z)\phi_t(z+w)`$. Its hypothesis is the sharp bound in degree $`2c^*H`$ at $`j-i\in K_c`$, supplied by the assumption on $`c`$. This proves the claim after division by $`v(n_c)^2`$. In particular the loss is exactly $`L_c`$; no valuation-unit assertion about $`n_c`$ was used.


<a id="proof-32"></a>

### 32. The initial finite bound from small mesh

Suppose there are endomorphisms $`c`$ with arbitrarily small inverse for which [§30](#proof-30) (the sharp bound at a kernel point)'s sharp kernel conclusion holds in every degree. Fix a positive canonical Hermitian form $`B`$ (any positive integral multiple of $`H`$ will do) and $`w\in\mathcal T`$. We prove existence of one finite bound for every finite-order multiplier of degree $`B`$ at $`w`$.

In the finite-dimensional space $`\Theta_L(2B,1)`$ consider the functionals

```math
e_y(t)=(U_y^{2B}t)(0),\qquad
Y=\{y\in\mathcal T:\text{degree }2B\text{ has defect at most }1\text{ at }2y-w\}.
```

Their common kernel is zero. Indeed $`Y`$ contains all $`(w+z)/2`$ with $`z\in c^{-1}L`$ for any of the above endomorphisms. These sets have arbitrarily small mesh in $`V`$: choose a bounded fundamental parallelepiped $`P`$ for $`L`$, and for any $`x`$ choose $`l\in L`$ with $`cx-l\in P`$. Then $`\|x-c^{-1}l\|\le\|c^{-1}\|\sup_{u\in P}\|u\|\to0`$. Translation by $`w/2`$ and dilation by $`1/2`$ preserve this density assertion. If all $`e_y(t)`$ vanish, the nonzero exponential in their definition implies that $`t`$ vanishes on those sets; continuity implies $`t=0`$.

Finite-dimensional linear algebra now gives a finite identity $`e_0=\sum_{y\in Y_0}a_y e_y`$ with $`Y_0\subseteq Y`$ finite: the annihilator of the span of all $`e_y`$ is zero, so their span is the full dual. Put $`D_0=\max(1,\max_{y\in Y_0}v(a_y))`$. For any theta function $`f`$ of degree $`B`$ with any finite-order multiplier, and any torsion $`x`$, the entire function

```math
t_x(z)=\exp(-B(x,x))f(x-z)f(x+z)
```

belongs to $`\Theta_L(2B,1)`$. The two multipliers at $`l`$ and $`-l`$ cancel, and the two automorphy exponents add to $`2B(l,z)+B(l,l)`$. Moreover

```math
v(e_y(t_x))=\phi_f(x-y)\phi_f(x+y),\qquad
v(e_0(t_x))=\phi_f(x)^2,
```

by expanding $`B(x-y,x-y)+B(x+y,x+y)=2B(x,x)+2B(y,y)`$. The finite identity and the ultrametric inequality imply

```math
\phi_f(x)^2\le D_0\max_{y\in Y_0}\phi_f(x-y)\phi_f(x+y)
\le D_0\sup_z\phi_f(z)\phi_f(z+w).
```

For the last inequality use [§27](#proof-27) (sharp translation bounds imply multiplicativity) with difference $`2y-w`$, whose sharp degree-$`2B`$ bound is precisely the definition of $`Y`$. This bound is uniform in $`f`$ and its multiplier. For finitely many prescribed $`w`$, taking the maximum of their constants gives a common finite bound.


<a id="proof-33"></a>

### 33. Contraction, degree reduction, and multiplicativity

Choose once and for all one of the endomorphisms $`c`$ from [§30](#proof-30) (the sharp bound at a kernel point) so expanding that $`c^*H-2H`$ is Riemann-positive. This is possible because $`H-(c^{-1})^*(2H)`$ is positive when $`c^{-1}`$ is sufficiently small; pulling back by $`c`$ gives the asserted inequality. Its kernel has sharp bounds in every degree. Keep its fixed finite loss $`L_c=v(|K_c|)^{-2}`$.

Fix $`w\in\mathcal T`$ and let $`W=\{c^jw:j\ge0\}`$. This set is finite, because if $`nw=0`$ then it lies in the finite group $`n^{-1}L/L`$, which is preserved by $`c`$. For any integer $`m>0`$, [§32](#proof-32) (the initial finite bound from small mesh) supplies a common finite bound $`D_0`$ in degree $`mH`$ at all points of $`W`$. Whenever $`D`$ is such a common bound, [§31](#proof-31) (descent with its cardinality loss), with source degree $`mH`$ and target degree $`2mH`$, gives the common bound $`DL_c`$ in degree $`2mH`$ at $`W`$: one has $`cW\subseteq W`$, and $`c^*(mH)-2mH`$ is positive. Apply this to squares of degree-$`mH`$ functions and use the contraction calculation of [§27](#proof-27) (sharp translation bounds imply multiplicativity). It proves that $`L_c`$ itself is a common bound in degree $`mH`$ at $`W`$. This conclusion holds for every $`m>0`$, with the same $`L_c`$.

Now let $`C`$ be any positive degree. Choose $`m`$ so large that $`mH-C`$ is positive. The multiplier-transfer argument of [§30](#proof-30) (the sharp bound at a kernel point), with the bound $`L_c`$ in the canonical degree $`mH`$, gives bound $`L_c`$ for every finite-order multiplier of degree $`C`$ at $`w`$. This is uniform in $`C`$. Finally apply it in degree $`kC`$ to $`f^k`$, for every $`k>0`$:

```math
\phi_f(y)^{2k}\le L_c\left(\sup_x\phi_f(x)\phi_f(x+w)\right)^k.
```

Taking $`k`$th roots and letting $`k\to\infty`$ proves defect at most $`1`$ in degree $`C`$ at $`w`$. If the product supremum is zero the displayed inequalities already force $`\phi_f=0`$, so the limiting argument includes that case. Thus the loss from descent was removed by contraction and powers, rather than by claiming that the kernel cardinality is a unit.

Every positive degree and every torsion point now has sharp defect. [§27](#proof-27) (sharp translation bounds imply multiplicativity) therefore proves, for all positive finite-order theta data and their theta functions $`h,k`$,

```math
\sup_u \phi_h(u)\phi_k(u)=\left(\sup_u \phi_h(u)\right)\left(\sup_u \phi_k(u)\right).
```

Together with [§26](#proof-26) (boundedness of the torsion supremum for an arbitrary valuation) this completes the valuation assertion at every good centre. The additional explicitly checked draft premise is the Gaussian integral named in [§29](#proof-29) (the kernel averaging operator and its normalization) (besides the previously recorded theta dimension/spanning and arithmetic premises).


<a id="proof-34"></a>

### 34. Integral theta-group projectors and the norm lattice

We now supply the integral linear algebra behind the section ranks, rather than assume the declarations in the construction just specified. No additional research premise is used. The complex dimension/spanning premise already named in [§23](#proof-23) (canonical theta coordinates have no common zero) is used with each lattice and positive Appell–Humbert datum appearing below.

Write $`O=\{c\in\mathbb C:v(c)\le1\}`$, $`\mathfrak m=\{c:v(c)<1\}`$, and $`k=O/\mathfrak m`$. For positive finite-order data $`(C,\eta)`$ on a full lattice $`L_1`$, suppose that $`N L_{1,C}^{\perp}\subseteq L_1`$ and $`v(N)=1`$. The rational spans of all the finite-index lattices considered here agree, so their torsion-value norms use the same rational vectors. Put

```math
\Theta_1=\Theta_{L_1}(C,\eta),\qquad K=L_{1,C}^{\perp}/L_1,
\qquad \delta=\dim_{\mathbb C}\Theta_1,\qquad |K|=\delta^2.
```

The alternating commutator pairing of $`K`$ is perfect. Indeed its radical consists of the classes pairing integrally with $`L_{1,C}^{\perp}`$; in a lattice basis the matrix calculation for a dual lattice gives $`(L_{1,C}^{\perp})^{\perp}=L_1`$. The integer $`|K|`$ is a valuation unit: $`K`$ is killed by $`N`$ and is generated by at most $`\mathrm{rank}_{\mathbb Z}L_1`$ elements, so its order divides a power of $`N`$. Every divisor of a positive valuation-unit integer is itself a unit, since both factors have valuation at most $`1`$. The same observation applies to all subgroup orders below.

Choose a maximal isotropic subgroup $`H\subseteq K`$. It is self-annihilating: an element of $`H^{\perp}`$ could otherwise be added to $`H`$ while keeping the subgroup isotropic. The perfect pairing gives $`K/H^{\perp}\simeq\widehat H`$, whence $`|H|=\delta`$. To justify the surjectivity here without an extra duality premise, a character of a subgroup of a finite abelian group extends one generator at a time: let $`n>0`$ be the order of $`x`$ modulo the subgroup, choose an $`n`$th root in $`\mathbb C^\times`$ of the character value at $`nx`$, and use that root as the value at $`x`$. Thus characters extend to $`K`$, and perfectness identifies those extended characters with pairing against elements of $`K`$.

Choose lifts of $`K`$ in $`L_{1,C}^{\perp}`$ and write $`U_a=U_a^C`$. Products of these operators differ from the operator at the sum class by roots of unity. The phases $`\exp(\pi iE_C(a,b))`$ are roots of unity, since the lifts have rational lattice coordinates, and lattice translations act by the finite-order values of $`\eta`$. Consequently all such scalar factors have valuation $`1`$. The operators lifted from $`H`$ commute and are semisimple: a positive power of each is a root of unity times the identity, so its minimal polynomial divides a polynomial with distinct roots in characteristic zero. Commuting semisimple operators admit a common eigenvector $`e_0\ne0`$, by successive restriction to eigenspaces. Normalize each $`U_h`$, $`h\in H`$, by its eigenvalue on $`e_0`$. The resulting operators $`W_h`$ form an actual representation of $`H`$: the possible scalar in a product is forced to be $`1`$ by evaluation on $`e_0`$. Their normalizing eigenvalues are roots of unity.

Conjugating by $`U_a`$ changes the character of this common eigenspace by the commutator character of $`a`$. Perfectness and $`H=H^{\perp}`$ show that the $`K`$-translates of $`e_0`$ have $`|H|=\delta`$ distinct $`H`$-characters. They are linearly independent, and the complex dimension formula says that they form a basis $`e_1,\ldots,e_\delta`$ of $`\Theta_1`$. Choose each $`e_i`$ to be a translate of $`e_0`$. Every $`U_a`$ permutes these basis lines with root-of-unity coefficients: changing a coset representative only applies a lift of $`H`$, which acts on $`e_0`$ by a root of unity, together with the root-of-unity product factors above.

The projector onto an $`H`$-character $`\lambda`$ is the explicit operator

```math
\Pi_\lambda=\frac1{|H|}\sum_{h\in H}\lambda(h)^{-1}W_h.
```

Character sums give its asserted action: the sum of a nontrivial character is zero after translation by an element where that character is not $`1`$. All its coefficients belong to $`O`$, because $`|H|`$ is a unit. Translations preserve the torsion-value norm, so these projectors do not increase that norm. All $`e_i`$ have the same positive norm, say $`b`$. Therefore, for $`t=\sum_i c_i e_i`$, the triangle inequality and the projectors give both inequalities in

```math
\|t\|_v=b\max_i v(c_i).
```

In particular every nonzero $`f\in\Theta_1`$ has $`\|f\|_v=b\,v(c)`$ for some $`c\ne0`$. Its norm ball is the finite free $`O`$-module

```math
\mathcal B_C(f)=\{t\in\Theta_1:\|t\|_v\le\|f\|_v\}
               =\bigoplus_{i=1}^{\delta}O\,c e_i.
```

It is also exactly the $`O`$-span of the dual-lattice translates of $`f`$. One inclusion follows from norm invariance. For the other, a projector isolates a coefficient of maximal valuation in $`f`$; translating this one basis component produces a generator on every basis line with valuation $`v(c)`$. The projectors are integral combinations of translations and products of translations have unit factors, so every one of these generators belongs to that orbit span. Thus any $`O`$-module containing the dual translates of $`f`$ contains its whole norm ball. We have also proved the exact scaling assertion: for every nonzero $`g\in\Theta_1`$ there are $`a\in\mathbb C^\times`$ and $`h\in\mathcal B_C(f)`$ with $`g=ah`$ and $`\|g\|_v=v(a)\|f\|_v`$; choose $`v(a)`$ as the ratio of the two maximal basis coefficients.

These statements apply to the larger lattices used below. Their multipliers have finite order because their restrictions to $`L`$ do and the lattices have finite index: if $`mL_1\subseteq L`$, the semicharacter identity on the repeated vector gives $`\eta(l)^m=\eta(ml)`$ for $`l\in L_1`$. Uniformly finite order on $`L`$ therefore implies uniformly finite order on $`L_1`$. Positivity is unchanged, and the relevant annihilating integers will be checked explicitly.


<a id="proof-35"></a>

### 35. Integral normal generation in the required powers

Retain the good-reduction datum $`(B,\chi,r)`$, with $`v(r)=1`$ and $`r>1`$. Suppose $`L\subseteq L_0`$, $`r^{-1}L\subseteq L_0`$, and $`f\ne0`$ belongs both to $`\Theta_L(B,\chi)`$ and to $`\Theta_{L_0}(B,\zeta)`$. This includes each canonical coordinate of [§23](#proof-23) (canonical theta coordinates have no common zero), using $`L_0=L_+`$ and its shifted multiplier. Let $`\mathcal M=\mathcal B_B(f)^r`$, meaning the $`O`$-span of products of $`r`$ members of that ball. Multiplicativity gives

```math
\mathcal M\subseteq\mathcal B_{rB}(f^r).
```

To prove the converse, fix $`u\in L_{rB}^{\perp}`$, so $`ru\in L_B^{\perp}`$, and put $`h=f^{r-1}U_{ru}^Bf`$. This is a product of $`r`$ members of $`\mathcal B_B(f)`$, hence belongs to $`\mathcal M`$. Its norm is $`\|f\|_v^r`$, by multiplicativity and translation invariance. Both $`h`$ and $`U_u^{rB}(f^r)`$ are theta functions on $`L_0`$ of degree $`rB`$ with multiplier

```math
l\longmapsto\zeta(l)^r\exp(2\pi i rE_B(l,u)).
```

This follows by multiplying their automorphy formulas; for $`h`$, the extra character comes from the single translate by $`ru`$. This is the reason for using $`U_{ru}f`$ in $`h`$, rather than $`U_uf`$.

For every $`z\in(L_0)_{rB}^{\perp}`$, one has $`z\in L_B^{\perp}`$: pair $`z`$ with $`l/r\in L_0`$ to obtain $`E_B(z,l)\in\mathbb Z`$. Thus

```math
U_z^{rB}h=(U_z^Bf)^{r-1}\,(U_z^B U_{ru}^Bf)\in\mathcal M.
```

Each factor is in the original degree-$`B`$ norm ball, including the second, since $`z,ru\in L_B^{\perp}`$. If $`N L_B^{\perp}\subseteq L`$ with $`v(N)=1`$, the same $`N`$ kills $`(L_0)_{rB}^{\perp}/L_0`$. All hypotheses of [§34](#proof-34) (integral theta-group projectors and the norm lattice) are consequently valid for this degree and lattice. Its orbit-ball assertion puts $`U_u^{rB}(f^r)`$ in $`\mathcal M`$, because this function has the same norm as $`h`$.

This holds for every $`u\in L_{rB}^{\perp}`$. Here $`rN`$ is a valuation-unit annihilator, since $`L_{rB}^{\perp}=r^{-1}L_B^{\perp}`$. Applying [§34](#proof-34) (integral theta-group projectors and the norm lattice) on $`L`$ now shows that $`\mathcal M`$ contains $`\mathcal B_{rB}(f^r)`$. We have proved equality of these two modules. The case $`f=0`$ is immediate from positivity of the norm on nonzero theta functions.

Iterate this equality. At degree $`r^jB`$ the same larger lattice $`L_0`$ contains $`r^{-1}L`$, the function $`f^{r^j}`$ has multiplier $`\zeta^{r^j}`$ on it, and $`Nr^{j+1}`$ is a unit annihilator for the next dual quotient. Hence

```math
\mathcal B_B(f)^{r^j}=\mathcal B_{r^jB}(f^{r^j})\qquad(j\ge0).
```

For canonical theta coordinates all their norms are equal, say $`C>0`$, because they are dual translates with root-of-unity normalization. Their $`O`$-span is $`\mathcal B_B(\theta_c)`$ for any $`c`$: the translation formula permutes the coordinates with root-of-unity coefficients, so this span contains the orbit of $`\theta_c`$, and [§34](#proof-34) (integral theta-group projectors and the norm lattice) gives equality. Consequently the degree-$`r^j`$ homogeneous polynomials over $`O`$ in the coordinates map onto the whole ball

```math
\mathcal B_j=\{t\in\Theta_L(r^jB,\chi^{r^j}):\|t\|_v\le C^{r^j}\}.
```

This is the required integral normal generation. It asserts precisely the powers needed here; it does not claim surjectivity of every multiplication map in every integer degree.


<a id="proof-36"></a>

### 36. Reduction ranks and detection by primitive coordinates

The basis calculation in [§34](#proof-34) (integral theta-group projectors and the norm lattice) gives, for every nonzero $`f`$ and every degree with a unit annihilator,

```math
\{t\in\mathcal B_C(f):\|t\|_v<\|f\|_v\}
       =\mathfrak m\mathcal B_C(f),\qquad
\dim_k\mathcal B_C(f)/\mathfrak m\mathcal B_C(f)
       =\dim_{\mathbb C}\Theta_L(C,\eta).
```

Indeed in the displayed finite free basis, strict inequality means that each coefficient lies in $`\mathfrak m`$. In particular no finite-generation or completeness theorem for an arbitrary normed space is being assumed.

Here is the coordinate test needed to apply that rank calculation. Let a finite family $`x_i`$ generate $`\mathcal B_C(f)`$ over $`O`$, and choose points $`a_b`$ representing every class of $`L_C^{\perp}/L`$. At each such point suppose $`p_{b,i}=x_i(a_b)/s_b\in O`$, with at least one $`p_{b,i}`$ a unit. The functional $`\lambda_b(t)=t(a_b)/s_b`$ maps the ball onto $`O`$: it is integral on the generators, and a unit generator value makes its image contain $`1`$. Translation by any dual vector permutes these functionals up to unit factors. In fact automorphy identifies evaluation at $`a_b+u`$ with evaluation at its representative $`a_d`$, so $`\lambda_b(U_ut)=c_{b,u}\lambda_d(t)`$ for a scalar $`c_{b,u}`$. Both sides map the ball onto $`O`$, since $`U_u`$ is an automorphism of that ball. Thus $`c_{b,u}O=O`$, which is exactly that $`c_{b,u}`$ is a valuation unit.

If $`\|t\|_v<\|f\|_v`$, [§34](#proof-34) (integral theta-group projectors and the norm lattice) writes $`t=ah`$ with $`h`$ in the ball and $`v(a)<1`$, so every $`\lambda_b(t)`$ is a nonunit. Conversely, the submodule of the ball where all $`\lambda_b`$ take values in $`\mathfrak m`$ is translation-stable by the preceding unit-permutation calculation. If it contained a $`t`$ of norm $`\|f\|_v`$, its orbit would generate the entire ball, by [§34](#proof-34) (integral theta-group projectors and the norm lattice). This contradicts surjectivity of any $`\lambda_b`$ onto $`O`$. Hence

```math
\|t\|_v<\|f\|_v\quad\Longleftrightarrow\quad
\lambda_b(t)\in\mathfrak m\text{ for every }b.
```

The same test holds for any larger collection of primitive evaluation rows: small norm makes every integral row a nonunit by scaling, and the rows at dual representatives give the converse. If a finite $`O`$-module $`W`$ maps onto the ball and a residue-semilinear map $`y`$ on $`W`$ vanishes exactly on elements whose theta images have smaller norm, its kernel is the inverse image of $`\mathfrak m\mathcal B_C(f)`$. Its image is therefore $`\mathcal B_C(f)/\mathfrak m\mathcal B_C(f)`$ and has the displayed dimension.


<a id="proof-37"></a>

### 37. Equations and ranks detected by the finite marked level

Fix primitive integral representatives $`q(z)=(\theta_s(z)/s_z)_{s\in T}`$ for every $`z\in V`$, as in [§25](#proof-25) (integral parameters and primitive coordinates on valuation arcs), and write $`\bar q(z)`$ for their reductions in $`k^T`$. Degree-$`m`$ monomials in $`q(z)`$ form a primitive evaluation row on $`\mathcal B_j`$ when $`m=r^j`$: integrality is immediate, and if $`q_c(z)`$ is a unit then its $`m`$th power is a unit. Thus the coordinate test of [§36](#proof-36) (reduction ranks and detection by primitive coordinates) applies to the map from homogeneous degree-$`m`$ polynomials to $`\mathcal B_j`$. Its reduced image has rank

```math
\delta_j=\dim_{\mathbb C}\Theta_L(r^jB,\chi^{r^j})
         =\sqrt{[(L_{r^jB}^{\perp}):L]}
         =\left\lfloor\sqrt{\#\{y:r^jy\in T\}}\right\rfloor.
```

The last equality uses $`L_{r^jB}^{\perp}=r^{-j}L_B^{\perp}`$ and the identification of rational period classes with the ambient torsion module. The order is a square by the complex dimension formula, so the floor does not change it. This is the function called the theta rank function in [§9](#proof-9) (arithmetic PEL data, including the finite cut degree). A homogeneous polynomial $`F`$ over $`k`$ vanishes on every $`\bar q(z)`$ if and only if any homogeneous lift $`\widetilde F`$ over $`O`$ satisfies $`\|\widetilde F(\theta)\|_v< C^m`$. Indeed [§35](#proof-35) (integral normal generation in the required powers) supplies the surjection onto $`\mathcal B_j`$, and [§36](#proof-36) (reduction ranks and detection by primitive coordinates) identifies its reduction kernel. Lifting coefficients is possible because $`O\to k`$ is surjective.

For $`j\le d`$, where $`d`$ is the checking index fixed in [§9](#proof-9) (arithmetic PEL data, including the finite cut degree), representatives of every class of $`L_{r^jB}^{\perp}/L`$ occur among the marked level points: the PEL level kills each class with $`r^jy\in T`$, exactly as proved in [§9](#proof-9) (arithmetic PEL data, including the finite cut degree). Therefore the same strict norm inequality is equivalent to vanishing of $`F`$ at all the reduced marked theta vectors. In particular those finitely many points detect exactly the same homogeneous equations as all the vectors, in the prescribed checking degrees.

One must also check affine charts; restricting to vectors with a chosen coordinate nonzero cannot simply be presumed harmless. For $`c\in T`$, let $`I_c`$ be the intersection of the evaluation kernels at the affine vectors $`\bar q(z)/\bar q_c(z)`$ with $`\bar q_c(z)\ne0`$. It contains $`X_c-1`$. If a degree-$`m=r^j`$ form $`F`$ vanishes on that chart, then $`FX_c^e`$ vanishes on every reduced vector, where $`e=r^{j+1}-r^j>0`$: on the complement $`\bar q_c=0`$, and on the chart $`F=0`$. Apply the preceding norm criterion in degree $`r^{j+1}`$ and multiplicativity to obtain

```math
\|\widetilde F(\theta)\|_v\,C^e
 =\|\widetilde F(\theta)\theta_c^e\|_v< C^{m+e},
```

so $`\|\widetilde F(\theta)\|_v< C^m`$. Conversely this strict inequality makes $`F`$ vanish on every reduced vector and hence on the chart. Thus the degree-$`r^j`$ image modulo $`I_c`$ has dimension $`\delta_j`$ for every $`j`$, and for $`j\le d`$ membership in $`I_c`$ is equivalent to vanishing at every marked level point. Individual choices of nonzero projective coordinates at those level points only rescale evaluations and do not change vanishing. These are exactly the three finite cutout conditions: $`X_c-1`$, all the ranks, and the checking-degree equations. This proves them for the reduction of any supplied good-centre valuation arc, without assuming an integral theta family. The finite cut degree has now been used in its actual role; it has not by itself been turned into a flatness theorem.


<a id="proof-38"></a>

### 38. The Riemann multiplication identity from Schur averaging

We next prove the identity used to extend addition. Write $`q=|T|`$, $`h=(q-1)/2`$, and $`b=q\beta-h`$, the rescaled endomorphism of [§23](#proof-23) (canonical theta coordinates have no common zero). For $`u,v\in L_B^{\perp}`$ put

```math
\rho(u,v)=\exp(2\pi iE_B(bu,v))
          =\exp(-2\pi i h E_B(u,v)).
```

The second equality follows because $`q\beta u\in L`$. This proves that $`\rho`$ descends to an alternating bicharacter on $`T`$, and also that the canonical $`\chi(u)=\exp(\pi iE_B(bu,u))`$ satisfies $`\chi(u)^2=1`$ on $`L_B^{\perp}`$. Expanding the normalized translations $`N_u=\chi(u)^{-1}U_u^B`$ gives $`N_uN_v=\rho(u,v)N_{u+v}`$. Consequently

```math
U_u^B\theta_\mu=\chi(u)\rho(u,a_\mu)\theta_{\mu+s}
\qquad(s=u\bmod L).
```

Changing a chosen lift by a lattice vector changes neither side: $`b`$ and its adjoint preserve $`L`$, so all the corresponding bicharacter factors with one lattice argument are $`1`$. This checks the normalization needed for the following formula.

Let finite lists $`(a_i,b_i)`$ and $`(a'_i,b'_i)`$ in $`\mathcal O_E^2`$ satisfy

```math
\sum_i\bar a_i a_i=\sum_i\bar a'_i a'_i=r,
\qquad \sum_i\bar a_i b_i=\sum_i\bar a'_i b'_i=0.
```

For index lists $`\mu,\mu'`$ with $`\sum_i\bar a_i\mu_i=\sum_i\bar a'_i\mu'_i=t\in T`$, and fixed $`w\in V`$, set

```math
P_\mu(z)=\prod_i\theta_{\mu_i}(a_i z+b_i w),\qquad
Q_{\mu'}(z)=\prod_i\theta_{\mu'_i}(a'_i z+b'_i w).
```

Both are theta functions on $`L_r=r^{-1}L`$ for the same degree $`rB`$ and multiplier $`l\mapsto\chi(l)^r\exp(2\pi iE_B(l,a_t))`$. To see this directly, $`a_i l\in r^{-1}L\subseteq L_+`$, so use the larger-lattice automorphy of $`\theta_{\mu_i}`$ and multiply. Adjointness gives the degree $`\sum\bar a_i a_i=r`$, while $`\sum\bar a_i b_i=0`$ cancels the exponent involving $`w`$. The remaining character depends only on $`t`$. These operations also prove that the functions are entire. The dual lattice of $`(L_r,rB)`$ is $`L_B^{\perp}`$, and its theta dimension is

```math
\delta'=\sqrt{[T:T[r]]}.
```

On this common theta space consider the rank-one sum $`A(f)=\sum_{s\in T}(U_{-a_s}^{rB}f)(0)\,U_{a_s}^{rB}Q_{\mu'}`$. Conjugation by any dual translation reindexes its summands, with the two scalar factors cancelling. Representatives differing by $`L_r`$ also give the same rank-one summand. The complex spanning premise therefore makes $`A`$ scalar. Each summand has trace $`Q_{\mu'}(0)`$, since $`U_{-a_s}U_{a_s}=1`$ and the trace of $`v\otimes\lambda`$ is $`\lambda(v)`$. Thus $`A=(q/\delta')Q_{\mu'}(0)\,\mathrm{id}`$.

Finally multiply the coordinate translation formula factor by factor. The two coefficient-list identities cancel all the quadratic and $`w`$ terms, giving

```math
U_u^{rB}P_\mu=\chi(u)^r\rho(u,a_t)P_{\mu+a s},
\qquad
U_u^{rB}Q_{\mu'}=\chi(u)^r\rho(u,a_t)Q_{\mu'+a's}.
```

In the opposite shifts in $`A`$, these factors multiply to $`1`$, by alternation of $`\rho`$ and $`\chi(-u)=\chi(u)`$ with $`\chi(u)^2=1`$. Applying $`A`$ to $`P_\mu`$ proves the precise Riemann identity

```math
q\,Q_{\mu'}(0)P_\mu(z)
 =\delta'\sum_{s\in T}P_{\mu-a s}(0)Q_{\mu'+a's}(z).
```

No existence of a family or of an addition morphism has entered this identity.


<a id="proof-39"></a>

### 39. Simultaneous unit-coordinate covering along good arcs

Write $`A_s=v(\theta_s(0))`$ and $`M=\max_s A_s>0`$. Positivity follows from the no-common-zero result at $`0`$. Reflection preserves the one-dimensional theta space for $`L_+`$, so $`\theta_0(-z)=\epsilon\theta_0(z)`$ for some $`\epsilon`$ with $`\epsilon^2=1`$. Applying the normalized translations gives $`\theta_s(-z)=\epsilon\theta_{-s}(z)`$; hence $`A_s=A_{-s}`$.

For any fixed $`s\in T`$, put $`m_s=\max_u\min(A_u,A_{s-u})`$. We prove $`m_s=M`$. Choose $`o`$ with $`A_o=M`$ and apply [§38](#proof-38) (the Riemann multiplication identity from Schur averaging) with $`r`$ coefficient pairs all $`(1,0)`$ in each list, $`\mu'=(o,\ldots,o)`$, and

```math
\mu=(s,\underbrace{0,\ldots,0}_{r-2\text{ terms}},ro-s).
```

Both weighted sums are $`ro`$. The norm of the left side of the Riemann identity is $`M^r C^r`$, because $`v(q)=1`$ and multiplicativity gives norm $`C^r`$ for the product of the $`r`$ nonzero degree-$`B`$ coordinates. A constant coefficient on the right, before its integer factor $`\delta'`$, has valuation

```math
A_{s-u}A_{-u}^{r-2}A_{ro-s-u}\le m_sM^{r-1}.
```

Here $`r\ge3`$ allows one factor each of $`A_{s-u}`$ and $`A_u=A_{-u}`$ to be singled out, and their product is at most $`M\min(A_{s-u},A_u)`$. All other factors are at most $`M`$. Every coordinate product on the right has norm $`C^r`$, and $`v(\delta')\le1`$ since $`\delta'`$ is an integer. The ultrametric inequality gives $`M^rC^r\le m_sM^{r-1}C^r`$. Cancelling positive factors proves $`m_s\ge M`$, and the reverse inequality is immediate. Choose a maximizing $`o_s`$. We have proved

```math
A_{o_s}=A_{-o_s}=A_{s-o_s}=M.
```

At the marked point lifted by $`a_l`$, the coordinate translation formula gives

```math
v(\theta_k(a_l))=v(\exp(B(a_l,a_l)/2))\,A_{l+k}.
```

The omitted canonical multiplier and bicharacter have valuation $`1`$, as proved in [§38](#proof-38) (the Riemann multiplication identity from Schur averaging). Thus in a primitive integral theta vector at that point, coordinate $`k`$ is a unit whenever $`l+k`$ belongs to $`\{o_s,-o_s,s-o_s\}`$. [§25](#proof-25) (integral parameters and primitive coordinates on valuation arcs) identifies these primitive reductions with the coordinate line bundles on the closed point of any supplied arc. Therefore that point lies simultaneously in all the opens required by the simultaneous coordinate covering in the construction just specified: for each $`s`$, the single choice $`o_s`$ works for every pair $`l,k`$ with $`l+k`$ in this three-element list. The assertion also holds at every generalization of this closed image, since an open set contains all generalizations of each of its points.

Together, [§37](#proof-37) (equations and ranks detected by the finite marked level) and [§39](#proof-39) (simultaneous unit-coordinate covering along good arcs) prove the equations, ranks and covering hypotheses at the closed images of supplied good-centre arcs. The covering assertion also holds at their generalizations; no generalization assertion for the ranks has been used. The global specialization hypotheses needed to apply these local arguments at every base point are discharged in [§50](#proof-50); the flat closure is then given by [§40](#proof-40)–41.


<a id="proof-40"></a>

### 40. The standard-monomial and determinant flatness argument

Here is the local algebra needed for the closure. Its hypotheses will be kept explicit when it is applied. Let $`R`$ be a local ring, let $`\phi:R\to k`$ be a local homomorphism to a field, and let $`\psi_n:R\to K_n`$ be homomorphisms to fields that are jointly injective. The fields $`K_n`$ need not coincide. Fix finitely many variables $`X_j`$, one distinguished variable $`X_c`$, an integer $`r>1`$, and the checking index $`d`$ for a rank function $`\sigma`$ as in [§9](#proof-9) (arithmetic PEL data, including the finite cut degree). Let $`P_a\in R^J`$ be marked vectors. Suppose ideals $`I_0\subset k[X_J]`$ and $`I_n\subset K_n[X_J]`$ have these three properties: they contain $`X_c-1`$; the image of the degree-$`r^j`$ forms in their quotients has dimension $`\sigma(j)`$ for every $`j`$; and, for $`j\le d`$, a degree-$`r^j`$ form belongs to the ideal exactly when it vanishes at all the corresponding marked vectors $`\phi(P_a)`$ or $`\psi_n(P_a)`$. Put

```math
T=\{f\in R[X_J]:\psi_n(f)\in I_n\text{ for every }n\},
\qquad U=T\cap\phi^{-1}(I_0).
```

We will prove $`\phi(T)k[X_J]=I_0`$ and $`R[X_J]/T`$ flat over $`R`$. Here $`\phi(T)k[X_J]`$ means the ideal generated by the coefficientwise images, not the set of such images. No surjectivity of $`\phi`$ is assumed.

Choose a monomial order. Let $`W`$ consist of the leading exponents of $`\phi(g)`$ for homogeneous $`g\in U`$ with $`\phi(g)\ne0`$. Multiplication by a monomial shows that $`W`$ is a monomial ideal. For an integer $`m\ge0`$, let $`D_m`$ be the finite set of degree-$`m`$ exponents outside $`W`$, and write $`E_m(R)`$ for the free module on their monomials. For each degree-$`m`$ exponent $`b\in W`$, choose a homogeneous $`g_b\in U`$ whose reduction has leading exponent $`b`$. In the matrix of coefficients of the $`g_b`$ at the degree-$`m`$ exponents in $`W`$, reduction by $`\phi`$ is triangular with nonzero diagonal. Its determinant is a unit of $`R`$: its image under the local map $`\phi`$ is nonzero. The matrix is therefore invertible over $`R`$, by the adjugate formula. Subtracting an $`R`$-linear combination of the $`g_b`$ consequently removes all the coefficients in $`W`$ from any degree-$`m`$ form. The same calculation holds after every change of coefficients. Thus the standard monomials $`D_m`$ span the degree-$`m`$ image modulo $`U`$, modulo $`I_0`$, and modulo every $`I_n`$.

We first show $`|D_{r^j}|\le\sigma(j)`$ for $`j\le d`$. Put $`m=r^j`$ and $`s=\sigma(j)`$. The standard monomials span the degree-$`m`$ image modulo $`I_0`$, of dimension $`s`$. Choose $`s`$ of them, $`b_1,\ldots,b_s`$, giving a basis. Evaluation at the marked vectors is injective on this image, by the checking-degree membership hypothesis. Hence there are $`s`$ marked rows $`a_1,\ldots,a_s`$ such that the evaluation matrix of these $`s`$ monomials has nonzero determinant over $`k`$. This assertion follows by selecting independent coordinate functionals on an $`s`$-dimensional space, so it does not require that the set of marked rows itself be finite.

If $`D_m`$ had another exponent $`b_0`$, form the following degree-$`m`$ polynomial over $`R`$: take the determinant with columns indexed by $`b_0,b_1,\ldots,b_s`$, first row $`X^{b_0},X^{b_1},\ldots,X^{b_s}`$, and subsequent rows their values at $`P_{a_1},\ldots,P_{a_s}`$. Call it $`g`$. Its coefficient at $`X^{b_0}`$ has nonzero image in $`k`$. In each of the fields $`k,K_n`$, the evaluation map on degree-$`m`$ forms has rank $`s`$, because its kernel on those forms is the corresponding ideal. Evaluating $`g`$ at any marked row therefore gives a determinant of size $`s+1`$ in a matrix of rank at most $`s`$, hence zero. The checking-degree hypothesis puts $`\phi(g)`$ in $`I_0`$ and each $`\psi_n(g)`$ in $`I_n`$. Thus $`g\in U`$. But $`\phi(g)`$ is nonzero and is supported entirely on $`D_m`$, so its leading exponent both belongs to $`W`$ by definition and lies outside $`W`$. This contradiction proves the bound. When $`s=0`$ the argument reads $`g=X^{b_0}`$, with the empty determinant equal to $`1`$, and remains valid.

The finite-cut property from [§9](#proof-9) (arithmetic PEL data, including the finite cut degree) now gives $`|D_{r^j}|\le\sigma(j)`$ for every $`j`$. The reverse inequality follows from spanning the $`I_0`$-quotient. Therefore equality holds in every such degree. In each of the fields $`k,K_n`$, these standard monomials are a basis of the degree-$`r^j`$ image: they span a space whose dimension equals their cardinality. In particular, if $`f\in E_{r^j}(R)\cap T`$, then each coefficient of $`f`$ maps to zero under every $`\psi_n`$, by independence of that basis. Joint injectivity gives $`f=0`$.

The polynomial $`X_c-1`$ belongs to $`U`$. Any polynomial of total degree at most $`r^j`$ is therefore congruent modulo $`U`$ to a homogeneous degree-$`r^j`$ form, by replacing each monomial $`X^a`$ with $`X^aX_c^{r^j-|a|}`$. The preceding elimination then reduces it modulo $`U`$ to an element of $`E_{r^j}(R)`$. If the original polynomial belongs to $`T`$, this remainder belongs to $`T`$ and is zero by the last paragraph. Hence $`T=U`$. This proves $`\phi(T)k[X_J]\subseteq I_0`$. Conversely, do the same homogenization and elimination over $`k`$ for a polynomial in $`I_0`$. The resulting standard remainder belongs to $`I_0`$, so it is zero by the standard basis there. All the subtracted relations are in the ideal generated by $`\phi(U)=\phi(T)`$. This proves the reverse inclusion, without lifting the polynomial's coefficients to $`R`$.

Finally, inside $`R[X_J]/T`$ the image of $`E_{r^j}(R)`$ is exactly the image of all degree-$`r^j`$ forms and is finite free, by the established injectivity. These images are nested: multiplying a representative by $`X_c^{r^{j+1}-r^j}`$ changes neither its class nor its image in the quotient. Every polynomial class occurs in one of them by homogenization. Thus

```math
R[X_J]/T=\varinjlim_j E_{r^j}(R)
```

with the displayed modules identified with their images. This union is flat. Indeed tensoring an injection with each finite free module preserves injectivity, and filtered direct limits of modules preserve injections; equivalently an element represented at one stage that becomes zero in a filtered limit is already zero at a later stage. This proves the local flatness assertion in full. The only inputs beyond elementary linear algebra and polynomial arithmetic were the explicit three ideal conditions, the checking-degree property already proved in [§9](#proof-9) (arithmetic PEL data, including the finite cut degree), and joint injectivity.


<a id="proof-41"></a>

### 41. Applying the local algebra and gluing the projective closure

We record a conditional geometric consequence and name its outstanding hypotheses. In the base $`S`$ constructed in [§24](#proof-24) (the projective flat closure of the theta-null data), assume there are finitely many actual source tori $`x_1,\ldots,x_h`$ such that their theta-null maps $`\eta_i:\mathrm{Spec}\mathbb C\to S`$ have dense images. Also assume that every base point has a specialization $`s`$ and a field-valued point $`t:\mathrm{Spec}k\to S`$ at $`s`$ for which the coordinate line systems satisfy the three chartwise ideal conditions of [§40](#proof-40) (the standard-monomial and determinant flatness argument) with ranks $`\sigma(j)=\delta_j`$. The latter conditions must be the ones supplied by primitive reduced theta vectors along a good-centre arc, as in [§37](#proof-37) (equations and ranks detected by the finite marked level); they are not being asserted for unspecified special fibres. These are respectively the finite-source-density and good-specialization hypotheses still open below.

For a source $`i`$, map $`V`$ to $`\mathbb P_S^{T-1}`$ over $`\eta_i`$ by the nowhere-zero vectors $`(\theta_{i,a}(z))_a`$. Let $`Z`$ be the reduced closed subscheme which is the closure of these points for $`1\le i\le h`$ and all $`z\in V`$. It is projective and of finite presentation over $`S`$, since $`S`$ is Noetherian. No flatness assertion is used in defining this closure.

The density assertion needed after passage to a base stalk has the following direct justification. Let a reduced finite-type $`S`$-scheme $`Y`$ have a dense family of field-valued points whose base images lie in a finite set $`p_1,\ldots,p_h`$. At a base point $`s`$, remove the closures of those $`p_i`$ that do not specialize to $`s`$. This removes no point above $`s`$. Each remaining source point factors through $`\mathrm{Spec}\mathcal O_{S,s}`$: every open neighborhood of $`s`$ contains $`p_i`$, so the ring map inverts the elements inverted in that stalk. On an affine chart of the base and of $`Y`$, passage to this stalk is a localization. A regular function on the localized chart is represented by a fraction whose denominator is invertible there; shrinking the base about $`s`$ makes that representation valid before localization. If its evaluations vanish at all the lifted source points, its numerator vanishes at the remaining dense source points in that chart after the shrink. Reducedness makes the numerator zero. Thus the lifted source points separate the localized scheme. The localized scheme is itself reduced, since localizations of reduced rings are reduced. Applying the same argument to $`Y=S`$ shows that the maps $`\mathcal O_{S,s}\to\mathbb C`$ induced by those $`\eta_i`$ which factor through the stalk are jointly injective. Finiteness of the set of base images is used in the initial shrink and cannot be dropped from this argument.

Fix a supplied good specialization $`t`$ at $`s`$, put $`R=\mathcal O_{S,s}`$, and use the local map $`\phi:R\to k`$ determined by $`t`$. Trivialize each marked-coordinate line bundle $`C_\omega`$ over this local base by a coordinate nonzero at $`s`$. This gives marked vectors $`P_\omega\in R^T`$. Fix also a projective chart $`X_c\ne0`$ of $`\mathbb P_R^{T-1}`$, represented in $`R[X_T]`$ by the equation $`X_c=1`$. At each lifted source point $`\psi_i:R\to\mathbb C`$, let $`I_i`$ be the vanishing ideal of the affine theta vectors $`\theta_i(z)/\theta_{i,c}(z)`$ with $`\theta_{i,c}(z)\ne0`$. The ideal $`T`$ of $`Z_R`$ in this chart is exactly

```math
T=\bigcap_i\psi_i^{-1}(I_i).
```

One inclusion holds because all the source points lie in $`Z`$. For the other, a polynomial in the intersection vanishes at every lifted source point in the chart, hence is zero on the chart of $`Z_R`$ by the separating argument just given. This proves equality of ideals, not merely equality of their radicals. For each complex source, take the trivial valuation $`v`$ on $`\mathbb C`$. Its valuation ring and residue field are both $`\mathbb C`$. By [§26](#proof-26), the size of a theta function $`f`$ at a rational period vector $`u`$ is $`v(\exp(-C(u,u)/2)f(u))`$, where $`C`$ is the form of $`f`$. Thus the size is $`1`$ if $`f(u)\ne0`$ and $`0`$ otherwise. The rational span of the full period lattice is dense in $`V`$, so every nonzero entire theta function is nonzero at some such $`u`$ and has torsion-value norm $`1`$. If $`f`$ and $`g`$ are both nonzero, the identity theorem on the connected space $`V`$ gives $`fg\ne0`$, so $`\|fg\|_v=1=\|f\|_v\|g\|_v`$. If either factor is zero, both sides vanish.

Every positive integer has valuation $`1`$, including $`r`$ and the annihilators of the finite dual-lattice quotients. With the multiplicativity just proved, [§35](#proof-35)–[§37](#proof-37) give all three properties of [§40](#proof-40) for each source ideal. Rescaling a marked primitive vector by a nonzero complex scalar preserves homogeneous vanishing. The supplied special ideal $`I_0`$ has the same properties by hypothesis. [§40](#proof-40) (the standard-monomial and determinant flatness argument) therefore proves flatness of this chart over $`R`$ and identifies its fibre ideal at $`t`$ with $`I_0`$.

The charts glue because they are the charts of the single closed subscheme $`Z`$ already constructed. Each $`I_0`$ is an intersection of evaluation kernels in a polynomial ring over $`k`$, hence is radical. Consequently $`Z_t`$ is reduced on every chart and is reduced. Every point $`y`$ of the base generalizes some supplied $`s`$. Localizing the just established flatness over $`\mathcal O_{S,s}`$ at the prime representing $`y`$ proves flatness over $`\mathcal O_{S,y}`$; this covers every point of $`Z`$. Thus $`Z\to S`$ is flat.

The same stalk argument can be applied with $`t=\eta_x`$ for any actual source torus $`x`$, even one outside the chosen finite family. Its chart ideals satisfy [§37](#proof-37) (equations and ranks detected by the finite marked level) with the trivial valuation, so the fibre ideals of $`Z_{\eta_x}`$ are exactly the vanishing ideals of its affine theta images. In particular the theta map for $`x`$ factors through $`Z_{\eta_x}`$, the fibre is reduced, and that map has dense image. Factoring follows chartwise from the equality of ideals, and density follows from the definition of the vanishing ideal: the radical ideal of the closure of a set of field-valued affine points is the intersection of their evaluation kernels. This proves every closure conclusion required before extending operations in the construction just specified, conditional on the two outstanding hypotheses at the start of this step. It does not discharge those hypotheses or assert existence of a theta family over the actual $`S`$ yet.


<a id="proof-42"></a>

### 42. Separating pairs and triples on the flat closure

Under the same hypotheses, we can also justify the density needed for extending identities to products. The finite dense base family contains every generic point of every irreducible component of $`S`$. Indeed the closure of this finite family is the union of its members' closures; an irreducible component, being maximal among irreducible closed subsets, must be the closure of a member. Its generic point is that member's base image. Hence every generic residue field has characteristic zero. By [§41](#proof-41) (applying the local algebra and gluing the projective closure), the generic fibre of $`Z`$ becomes reduced after extension along the corresponding residue embedding into $`\mathbb C`$, and is itself reduced by faithful extension of fields. A finite-type reduced algebra over a characteristic-zero field is geometrically reduced: embed it in the product of the fraction fields of its minimal-prime quotients. Tensoring with a finite separable field extension preserves this injection and turns the field factors into products of fields. Purely transcendental extension preserves reducedness by polynomial extension and localization. An arbitrary field extension is algebraic and separable over a purely transcendental one, so the conclusion follows by filtered unions of finite separable extensions. This gives geometrically reduced generic fibres of $`Z`$. Their finite products are reduced as well: embed one reduced coordinate algebra in the product of its minimal-prime fraction fields and tensor with the other; geometric reducedness makes each resulting factor reduced. Iterate this argument for the finite fibre powers.

For completeness, flatness now proves that those fibre powers are reduced over $`S`$, despite the fact that not every special fibre was assumed reduced. On an affine base chart with reduced Noetherian ring $`R`$, let $`\mathfrak p_1,\ldots,\mathfrak p_b`$ be its minimal primes. The map $`R\to\prod_\alpha\mathrm{Frac}(R/\mathfrak p_\alpha)`$ is injective, since their intersection is zero. For any affine chart of a flat fibre power, its ring $`B`$ is $`R`$-flat, so tensoring gives an injection

```math
B\hookrightarrow\prod_\alpha
 B\otimes_R\mathrm{Frac}(R/\mathfrak p_\alpha).
```

All factors are reduced by the generic-fibre assertion, and therefore $`B`$ is reduced. Flatness of finite fibre powers follows by repeated flat base change and composition. This proves reducedness for $`Z\times_S Z`$ and $`Z\times_S Z\times_S Z`$ in particular.

The pairs of theta points in the same source fibre are dense in $`Z\times_S Z`$. A nonempty open subset has nonempty open image under projection to the first factor, since that projection is flat and of finite presentation and hence open. This image meets one of the selected source points $`e_i(u)`$, by the defining density in $`Z`$. Over this $`\mathbb C`$-point the original open has a nonempty open intersection with $`Z_{\eta_i}`$, and that intersection meets $`e_i(v)`$ by the source-fibre density proved in [§41](#proof-41) (applying the local algebra and gluing the projective closure). Thus the original open contains $`(e_i(u),e_i(v))`$. Repeating this argument proves density for triples. Together with the reducedness just proved, these are separating families: a regular function zero at all such points is zero, and morphisms to a separated scheme that agree there agree everywhere. This gives the required means of verifying group identities once their operations are constructed; it does not construct an addition morphism merely from its values on dense points.


<a id="proof-43"></a>

### 43. The zero and marked sections on the closure

Each marked linear system $`C_\omega`$ defines a morphism $`s_\omega:S\to\mathbb P_S^{T-1}`$. Its value at every selected $`\eta_i`$ is the theta vector at the period lift of $`\omega`$, so lies in $`Z`$. The pulled-back defining ideal of $`Z`$ vanishes at this finite dense base family. On every local trivialization its sections are regular functions on the reduced scheme $`S`$; vanishing on that family makes them zero. Hence $`s_\omega`$ factors through $`Z`$. At every other source point its value is also the required marked theta point by the original construction of the line systems. In particular $`s_0`$ is an actual zero section candidate over $`S`$. Addition among the $`s_\omega`$ is not asserted before the group law exists. This finishes the section-extension part without presuming an abelian scheme.


<a id="proof-44"></a>

### 44. Extending addition and the integral action by the padded Riemann identity

Continue under the two explicit hypotheses of [§41](#proof-41) (applying the local algebra and gluing the projective closure), with each good specialization supplied by an arc as in [§37](#proof-37) (equations and ranks detected by the finite marked level) and [§39](#proof-39) (simultaneous unit-coordinate covering along good arcs). The covering assertion of [§39](#proof-39) (simultaneous unit-coordinate covering along good arcs) holds at those specializations and at all their generalizations. Since every base point has such a specialization, it holds everywhere on $`S`$. Thus for every $`y\in T`$ the base has a cover on which some pair of theta-null coordinates indexed by $`o,y-o`$ is simultaneously invertible. The integer $`q=|T|`$ is a unit by [§25](#proof-25) (integral parameters and primitive coordinates on valuation arcs). Write $`N`$ for the coordinate line bundle of $`Z\hookrightarrow\mathbb P_S^{T-1}`$.

We first give the elementary extension argument for coordinate vectors. Suppose a reduced scheme $`Y`$ has a separating family of complex points and a generated line bundle $`L`$ with coordinate vector $`w_0`$ at these points. Suppose a second nonzero vector $`w_1`$ with the same finite index set has, near every point of $`Y`$, each of its coordinates expressed as a regular linear combination of the coordinates of $`w_0`$. Suppose conversely each coordinate of $`w_0`$ locally is a regular linear combination of the coordinates of $`w_1`$. Substitute the sections of $`L`$ in the first expressions. The resulting local sections agree on overlaps, since at the separating points they have the same values, with the same fibre scaling as $`w_0`$. Reducedness and density give equality of the sections themselves. They therefore glue to sections of $`L`$ with coordinates $`w_1`$. The reverse expressions hold as section identities by the same argument, and show that these sections generate $`L`$, since those with coordinates $`w_0`$ do. Thus $`w_1`$ defines a morphism to the same projective space. If its values at the separating points lie in a fixed closed subscheme, its defining ideal pulls back to zero on that family and hence to zero everywhere, so the morphism factors through the closed subscheme. This proves existence as well as uniqueness; agreement on dense points alone would give only uniqueness.

Choose a padding $`a_1,\ldots,a_{r-3}`$ for $`1`$ from [§9](#proof-9) (arithmetic PEL data, including the finite cut degree) which spans $`\mathcal O_E`$ over $`\mathbb Z`$. It also pads $`-1`$, since the two norms equal $`1`$, and

```math
4+\sum_j\bar a_j a_j=r.
```

Use an index set $`K`$ with two distinguished indices $`\alpha,\gamma`$ and $`r-1`$ further indices. Let $`p_0,p_1:K\to\mathcal O_E^2`$ be the following lists, with entries written as ordered coefficient pairs:

```math
\begin{aligned}
p_0&=((1,0),(1,0),(0,1),(1,0),
                 \underbrace{(1,0),\ldots,(1,0)}_{r-3}),\\
p_1&=((1,0),(1,0),(-1,1),(1,1),
                 (a_1,0),\ldots,(a_{r-3},0)).
\end{aligned}
```

Thus $`|K|=r+1`$. For each list, the sum of the squared norms of its first coefficients is $`r`$ and the sum of the conjugate-first-times-second coefficients is zero. In particular both lists meet the exact hypotheses of [§38](#proof-38) (the Riemann multiplication identity from Schur averaging). Write $`p_b(l)=(A_{b,l},B_{b,l})`$ for $`b=0,1`$. For a double index $`\mu=(\mu_1,\mu_2)\in T^K\times T^K`$, define on a source torus

```math
w_b(\mu;z,w)=
 \prod_{l\in K}\theta_{\mu_{1,l}}(B_{1-b,l}w)
 \prod_{l\in K}\theta_{\mu_{2,l}}(A_{b,l}z+B_{b,l}w).
```

Every argument appearing in $`w_0`$ is $`0,z`$, or $`w`$. Hence these vectors are the homogeneous coordinates of the tensor product of the appropriate pullbacks of $`N`$ along the two projections and the zero section on $`Y=Z\times_S Z`$. They form a generated linear system there, since a tensor product of generated line systems is generated by the products of their sections. Every vector $`w_b`$ is nonzero: in each factor one can choose a nonzero theta coordinate, and the coordinate with those choices in the product vector is nonzero.

Here is the precise regular coordinate exchange. Fix $`b,\mu`$, and put

```math
y=\sum_{l\in K}\bar A_{b,l}\mu_{2,l}
  -\sum_{l\ne\alpha,\gamma}\bar A_{1-b,l}\mu_{1,l}.
```

On a base open where coordinates $`o,y-o`$ at zero are units, set $`\nu_\alpha=o`$, $`\nu_\gamma=y-o`$, and $`\nu_l=\mu_{1,l}`$ otherwise. Then the weighted first-coefficient sums of $`\mu_2`$ for $`p_b`$ and of $`\nu`$ for $`p_{1-b}`$ agree. Let

```math
\delta'=\sqrt{[T:T[r]]},\qquad
e_s=(\mu_2-A_b s,\ \nu+A_{1-b}s)\quad(s\in T).
```

The relation of [§38](#proof-38) (the Riemann multiplication identity from Schur averaging), multiplied by the two anchor theta constants, gives the identity

```math
q\,\theta_o(0)\theta_{y-o}(0)\,w_b(\mu;z,w)
=\delta'\theta_{\mu_{1,\alpha}}(0)
          \theta_{\mu_{1,\gamma}}(0)
        \sum_{s\in T}w_{1-b}(e_s;z,w).
```

To check it without cancelling any possibly zero theta factor, the product at $`z=0`$ in the left coefficient of the original Riemann relation is

```math
\theta_o(0)\theta_{y-o}(0)
       \prod_{l\ne\alpha,\gamma}
           \theta_{\mu_{1,l}}(B_{1-b,l}w).
```

Multiplying that relation by $`\theta_{\mu_{1,\alpha}}(0)\theta_{\mu_{1,\gamma}}(0)`$ gives exactly the displayed identity. On the right, the evaluations at $`z=0`$ are the first-copy factors of $`w_{1-b}(e_s;z,w)`$, and its translated product gives the second-copy factors. Thus the identity holds even when one of the remaining theta constants is zero.

After division by the two invertible anchor coordinates and by $`q`$, this expresses a coordinate of $`w_b`$ as a regular scalar times a finite sum of coordinates of $`w_{1-b}`$. The scalar is regular on the chosen open: the ratio of the two numerator coordinates to the two denominator coordinates is a ratio of sections of the same line bundle $`C_0^{\otimes2}`$, with denominator nowhere zero there; $`\delta'/q`$ is a regular scalar from the base ring. The theta-null coordinate interpretation in [§24](#proof-24) (the projective flat closure of the theta-null data) identifies this regular ratio with the displayed complex ratio at every source. These opens cover by the global covering assertion, and exchanging $`b`$ gives the reverse expressions as well.

Apply the coordinate extension argument on the reduced scheme $`Y`$, using the separating pairs of [§42](#proof-42) (separating pairs and triples on the flat closure). The vector $`w_1`$ defines a generated line system on $`Y`$. At every source pair it is the Segre vector of $`2|K|`$ points of $`Z`$, namely the points with the arguments in its definition. Its morphism to projective space therefore factors through the closed Segre embedding of $`Z^{2|K|}_S`$. Projection to the factors in the second copy produces morphisms with source values

```math
(z,w)\longmapsto w-z,\qquad
(z,w)\longmapsto z+w,\qquad
(z,w)\longmapsto a_jz.
```

Call the addition morphism $`m`$ and the first one $`d`$. The inverse morphism is $`z\mapsto d(z,0)`$, and composing the last morphisms with $`z\mapsto(z,0)`$ gives morphisms $`f_j`$ whose source values are $`a_jz`$. The identity, inverse, commutativity, and associativity identities hold at the separating source points, pairs, or triples as appropriate, because their values are those of addition on $`V`$. [§42](#proof-42) (separating pairs and triples on the flat closure) extends each to the entire scheme. This equips $`Z`$ with a commutative group scheme structure over $`S`$ and with zero section $`s_0`$.

Each $`f_j`$ is a homomorphism of this group scheme: check the homomorphism identity on the separating pairs. For $`c\in\mathcal O_E`$, choose $`c=\sum_j n_j a_j`$ with $`n_j\in\mathbb Z`$ and define $`[c]=\sum_j n_jf_j`$, using the group law on morphisms. Its value on every source is $`z\mapsto cz`$. A different integer expression gives the same morphism by separation on $`Z`$. The identities $`[1]=1`$, $`[c+c']=[c]+[c']`$, and $`[cc']=[c]\circ[c']`$ follow in the same way from their source values. This constructs the full $`\mathcal O_E`$-action rather than assuming extension of arbitrary scalar maps. The marked sections satisfy their linear relations after this construction: the period lifts of each such relation differ by a period, whose common theta automorphy factor leaves the projective point unchanged, and equality at the dense base family extends over reduced $`S`$.


<a id="proof-45"></a>

### 45. Smoothness and connected fibres of the group scheme

The group scheme just constructed is proper, flat, and of finite presentation over $`S`$. At every supplied good specialization it becomes a reduced finite-type group scheme over the residue field of a valuation of $`\mathbb C`$. This residue field is algebraically closed: lift a monic polynomial over it to the valuation ring, take a root in $`\mathbb C`$, and note that a root of a monic integral polynomial is in the valuation ring, since otherwise its leading term strictly dominates all other terms. Reducing the root proves the assertion. A reduced finite-type scheme over a perfect field has a nonempty smooth open in each component, by separability at its generic points. For a group scheme of finite type over the algebraically closed field $`k`$, every closed point is $`k`$-rational, so translating a closed point in the nonempty smooth open to any closed point is a $`k`$-automorphism and gives smoothness there. Since a finite-type scheme over a field has a closed point in every nonempty locally closed subset, the nonsmooth closed subset must be empty. Thus each of the supplied fibres is smooth. Smoothness descends along its field extension from the residue field of the base point, and flatness together with finite presentation makes $`Z\to S`$ smooth at all the points of these fibres.

This gives smoothness everywhere. Given $`z\in Z`$ above $`y\in S`$, choose a supplied good specialization $`s`$ of $`y`$. The closure of $`z`$ is proper over $`S`$, so its image is closed and contains $`y`$, hence contains $`s`$. It therefore contains a point $`z'`$ above $`s`$ specializing $`z`$. The morphism is smooth at $`z'`$, by the preceding paragraph. Its smooth locus is open and contains every generalization of $`z'`$, including $`z`$. Hence $`Z\to S`$ is smooth.

For each positive integer $`n`$, multiplication $`[n]:Z\to Z`$ is proper: its graph is closed because $`Z/S`$ is separated, and projection from $`Z\times_S Z`$ is proper. Its image contains every selected source point, since $`e_i(z)=[n]e_i(z/n)`$ on a complex source. This image is closed and the selected source family is dense in $`Z`$, so $`[n]`$ is surjective. Surjectivity survives field extension: a nonempty fibre remains nonempty after extending its residue field, since extension of fields is faithfully flat. A smooth proper geometric fibre has finitely many connected components, and translation makes their set a finite group. If its order is $`b>0`$, multiplication by $`b`$ sends every component to the identity component. The proved surjectivity of $`[b]`$ forces that component to be the only one. Every geometric fibre is therefore connected. This proves that $`Z`$ is an abelian scheme over $`S`$, with the constructed integral action, under the finite-density and good-specialization hypotheses discharged in §50. Relative dimension, class laws, theta structure, signature and uniformization are supplied in [§51](#proof-51)–56.


<a id="proof-46"></a>

### 46. Holomorphic theta-null coordinates from a Gaussian series

We first supply analytic variation without using a theta family. Fix an analytic family on its connected open parameter domain $`U`$, and a parameter $`b_0\in U`$. Identify its underlying real vector space with a fixed $`W`$, and write its period maps as $`Q_b:W\longrightarrow V`$. Its frame, rational alternating form and integral action on $`W`$ are fixed. The defining constancy condition for an analytic family is that

```math
A(u,z):=B_b(Q_bu,z)
```

is independent of $`b`$. It is real-linear in $`u`$ and complex-linear in $`z`$, and $`b\mapsto Q_bu`$ is holomorphic for each fixed $`u`$. Write $`\Gamma\subset W`$ for the fixed lattice whose image is $`L_{+,b}`$. Both the alternating pairing $`e_b(Q_bu,Q_bv)`$ and the canonical multiplier $`\chi_b(Q_bu)`$, for fixed rational period vectors, are independent of $`b`$: the first is the trace pairing of the fixed frame and the second is its value at the fixed integral endomorphism $`\beta_1`$. Denote the multiplier on $`\Gamma`$ simply by $`\chi(l)`$.

The positivity needed for the Gaussian may first require a holomorphic gauge. At $`b_0`$, let $`H`$ be the positive Hermitian representative of its positive Riemann form, as in [§28](#proof-28). Concretely, for that alternating form $`e`$ on $`V`$, the normalization is $`H(u,v)=\pi e(u,iv)+\pi i e(u,v)`$, so its skew part is $`2\pi i e`$ and $`H(u,u)>0`$ for $`u\ne0`$. The same symmetric-difference calculation used in [§47](#proof-47) shows that $`C=H-B_{b_0}`$ is symmetric complex-bilinear. Put

```math
\widehat B_b=B_b+C,\qquad
\widehat A_b(u,z)=A(u,z)+C(Q_bu,z).
```

The alternating form and its canonical multiplier $`\chi`$ are unchanged. The function $`\widehat A_b(u,z)`$ is holomorphic in $`(b,z)`$ for each fixed $`u`$, which is all that the Gaussian argument requires; it need not be constant in $`b`$. At $`b_0`$ the form $`\widehat B_{b_0}=H`$ has strictly positive real diagonal, and this positivity persists uniformly on the unit sphere for $`b`$ nearby by continuity. Here is the Gaussian series for these gauged forms. For $`w\in W`$ set $`w_b=Q_bw`$ and

```math
\widehat K_{b,w}(z)=\sum_{l\in\Gamma}\chi(l)^{-1}
 \exp\!\left(\widehat A_b(w,z-w_b+Q_bl)-\widehat A_b(l,z)-\tfrac12\widehat A_b(l,Q_bl)\right).
```

Every summand is jointly holomorphic in $`(b,z)`$. Shrink around $`b_0`$. Strict positivity of $`\mathrm{Re}\widehat B_{b_0}`$ and compactness of the unit sphere give a constant $`c>0`$ such that $`\mathrm{Re}\widehat A_b(l,Q_bl)\ge c\|l\|^2`$ throughout a neighborhood. This uses continuity of the finite matrix of $`Q_b`$; positivity at $`b_0`$ is uniform on that sphere. On compact subsets in $`(b,z)`$ the other terms in the exponent have real part bounded above by $`C_0+C_1\|l\|`$. Also $`|\chi(l)|=1`$. Thus the summands are bounded by

```math
\exp(C_0+C_1\|l\|-c\|l\|^2/2).
```

Their sum over a full lattice is finite: a lattice has $`O((N+1)^{\dim_{\mathbb R}W})`$ points in a ball of radius $`N`$, whereas this Gaussian bound decreases faster than every inverse power of $`N`$. The series therefore converges locally uniformly. The sum is holomorphic, by the locally uniform limit theorem for holomorphic functions. Reindexing by $`l\mapsto l+m`$ and using the semicharacter identity from [§23](#proof-23) (canonical theta coordinates have no common zero) gives

```math
\widehat K_{b,w}(z+Q_bm)=\chi(m)
 \exp\!\left(\widehat B_b(Q_bm,z)+\widehat B_b(Q_bm,Q_bm)/2\right)\widehat K_{b,w}(z)
 \quad(m\in\Gamma).
```

The reindexing is justified by the same absolute convergence. Consequently $`\widehat K_{b,w}`$ belongs to the one-dimensional theta space for $`L_{+,b}`$.

For some $`w`$ this theta function is nonzero at $`b_0`$. To see this without an extra nonvanishing premise, put $`B=\widehat B_{b_0}`$, $`L_+=Q_{b_0}\Gamma`$, and, temporarily, let the variable $`x`$ range over $`V`$. The diagonal of this same kernel is

```math
\widehat K_x(x)=\sum_{l\in L_+}\chi(l)^{-1}
 \exp(-B(l,l)/2)\exp(2\pi i e(x,l)).
```

Indeed $`B(x,l)-B(l,x)=2\pi i e(x,l)`$ for Appell--Humbert data. This is an absolutely uniformly convergent Fourier series on the real compact torus $`V/L_+`$. The character indexed by $`l`$ is well defined because $`e(L_+,L_+)\subseteq\mathbb Z`$; it is nontrivial for $`l\ne0`$ by nondegeneracy of $`e`$. Its normalized Haar integral is zero: translate the integral by a point at which the character is not $`1`$. Termwise integration is legitimate by uniform convergence. Only the term $`l=0`$ remains, and it equals $`1`$. Thus the mean of $`\widehat K_x(x)`$ is $`1`$, so choose $`w`$ with $`\widehat K_{b_0,w}(w_{b_0})\ne0`$. Joint continuity makes $`\widehat K_{b,w}(w_b)\ne0`$ near $`b_0`$.

Now remove the gauge by setting

```math
K_{b,w}(z)=\exp(-C(z,z)/2)\widehat K_{b,w}(z).
```

The identity $`C(z+l,z+l)/2-C(z,z)/2=C(l,z)+C(l,l)/2`$ makes this a theta function for the original $`B_b`$ and unchanged $`\chi`$, still jointly holomorphic and nonzero near $`b_0`$. It also intertwines the normalized translations: the exponential factor $`C(l,z)+C(l,l)/2`$ cancels the corresponding change in their normalization. Thus the subsequent translation and coordinate calculation uses the original $`A`$, $`B_b`$ and canonical theta coordinates. Let $`\theta_b`$ be the chosen nonzero generator used in the canonical theta coordinates of this source torus. On this neighborhood, the one-dimensionality proved in [§23](#proof-23) (canonical theta coordinates have no common zero) gives

```math
K_{b,w}=c(b)\theta_b,\qquad c(b)\ne0.
```

No regularity of the arbitrary originally chosen generators is asserted or needed. For a fixed rational period lift $`a\in W`$, normalized translation of $`K_{b,w}`$ by $`Q_ba`$ is jointly holomorphic: its factors are $`K_{b,w}(z+Q_ba)`$, the exponential of $`-A(a,z)-A(a,Q_ba)/2`$, and the constant nonzero multiplier $`\chi_b(Q_ba)^{-1}`$. These are exactly $`c(b)\theta_{b,s}(z)`$ for the fixed lifts of $`s\in T`$. Marked level lifts have the form $`Q_ba_\omega`$ with $`a_\omega`$ fixed in $`W`$. Substitution therefore shows that

```math
\bigl(c(b)\theta_{b,s}(Q_ba_\omega)\bigr)_{s\in T}
```

is a holomorphic, nowhere-zero coordinate vector, for every $`\omega`$. The nonvanishing follows from [§23](#proof-23) (canonical theta coordinates have no common zero) and $`c(b)\ne0`$. This proves that $`b\mapsto q(x_b)`$ is holomorphic into the finite product of complex projective spaces, locally at every parameter. In particular every multihomogeneous equation with coefficients in the fixed embedded ring $`A`$ has a holomorphic zero locus on $`U`$. Nothing in this argument presupposes an integral model, the closure $`Z`$, or an algebraic group law.


<a id="proof-47"></a>

### 47. Level invariance and finitely many connected source domains

We check the level invariance needed before using arithmetic finiteness. Suppose two source data have frames $`g,g'`$, and let $`z\in\mathrm{GL}_a(E)`$ identify their reflections and satisfy

```math
k=g'^{-1}zg\in K(\mathfrak n)=GU\cap\ker(\mathrm{GL}_a(\widehat{\mathcal O}_E)
 \longrightarrow\mathrm{GL}_a(\widehat{\mathcal O}_E/\mathfrak n)).
```

The induced real map transports the period lattice for $`g`$ onto that for $`g'`$, because $`k`$ and $`k^{-1}`$ are integral. It also induces the identity on all the labeled $`\mathfrak n`$-torsion classes: if $`\mathfrak n y`$ is integral, then $`(k-1)y`$ is integral. These classes include $`T`$ and $`\Lambda`$, since $`|T|`$ divides the rational integer $`N`$ of [§9](#proof-9) (arithmetic PEL data, including the finite cut degree) and $`N`$ divides $`\mathfrak n`$. Thus the map transports $`L_+`$ and each labeled dual-lattice lift modulo the period lattice as well as each marked level lift.

It preserves the alternating form. Here is the scalar check in this claim. An integral invertible similitude $`k`$ has multiplier in $`\widehat{\mathbb Z}^{\times}`$: both its multiplier and its inverse are integral, using the Gram equation and the inverse matrix. If $`\beta,\beta'`$ are the rational Hermitian frame witnesses, their frame equations show that $`z^*\beta'z=c\beta`$ with $`c`$ a scalar belonging both to $`E`$ and to the scalar finite adeles of $`\mathbb Q`$. This intersection is $`\mathbb Q`$: expand in a rational basis of $`E`$ beginning with $`1`$ and compare the other coordinates after tensoring with $`\mathbb A_{\mathbb Q,f}`$. The frame unit factors and the unit multiplier of $`k`$ then show that $`c\in\mathbb Q\cap\widehat{\mathbb Z}^{\times}=\{1,-1\}`$. Positivity at any infinite place other than the distinguished place, which exists for this $`E`$, forces $`c=1`$. The trace formula defining the alternating form now gives its preservation. This argument also proves uniqueness of the positive frame witness when the frame is fixed.

Transport through the two period maps gives a complex-linear isomorphism $`F:V\to V'`$: the reflection conjugacy says precisely that the real map commutes with the complex structures. Put $`C=F^*B'-B`$. Equality of alternating forms and symmetry of the real parts imply $`C(u,v)=C(v,u)`$; hence $`C`$ is a symmetric complex-bilinear form, since it is complex-linear in its second argument. The function

```math
G(z)=\exp(C(z,z)/2)
```

corrects this harmless change of form. The canonical multiplier is preserved, because it uses only the alternating form and the commuting integral action of $`\beta_1`$. Multiplication by $`G`$ identifies the two one-dimensional theta spaces after pullback by $`F`$. This follows directly from

```math
C(z+l,z+l)/2-C(z,z)/2=C(l,z)+C(l,l)/2.
```

The same identity proves that multiplication by $`G`$ intertwines the normalized translations for $`B`$ and $`B+C`$. The resulting theta-coordinate vectors therefore agree up to a common nonzero scalar and the common factor $`G(z)`$, provided the dual lifts match.

Matching lifts modulo the period lattice is sufficient here, and requires a check because a coordinate-dependent scalar would be unacceptable. For $`a\in L^\perp`$ and $`l\in L`$, the normalized-translation law reads

```math
\widetilde U_l\widetilde U_a
 =\exp(2\pi i e(\beta_1l,a))\widetilde U_{l+a}.
```

The exponential is $`1`$, since $`\beta_1l\in L`$ and $`a\in L^\perp`$. Also $`\widetilde U_l`$ fixes every theta function for $`L`$ with the canonical multiplier. Thus $`\widetilde U_{a+l}\theta=\widetilde U_a\theta`$ exactly. Changing the lift of a marked argument by $`L`$ then multiplies all coordinates of that marked vector by its single automorphy factor. We have proved

```math
q(x)=q(x')
```

for these level-isomorphic source data, using only complex theta functions. No assertion separating algebraic objects by coordinates is being used in this direction.

[§16](#proof-16) (finiteness of all signed-frame double classes) now gives a finite list of classes of frames under left $`\mathrm{GL}_a(E)`$ and right $`K(\mathfrak n)`$; choose an actual signed frame $`g_j`$ in each nonempty class. Fix its positive witness $`\beta_j`$. All reflections allowed with this frame correspond to positive complex lines for the distinguished Hermitian form of signature $`(1,a-1)`$. To verify this correspondence, $`H\ell`$ is Hermitian positive definite, while $`H`$ is Hermitian and $`\ell^2=1`$. Hence $`H\ell=\ell^*H`$, its two eigenspaces are $`H`$-orthogonal, $`H`$ is positive on the one-dimensional $`+1`$ eigenspace and negative on the $`-1`$ eigenspace. Conversely the reflection which is $`1`$ on a positive line and $`-1`$ on its $`H`$-orthogonal complement has these properties. After a fixed linear change of coordinates the positive lines are represented by $`(1,b)`$ with $`\|b\|<1`$. Thus a single connected ball suffices for each frame, including the one-point ball when $`a=1`$.

These balls have analytic period maps of the kind used in [§46](#proof-46) (holomorphic theta-null coordinates from a Gaussian series); here their existence can be checked explicitly. Use the real coordinates determined by the auxiliary CM type $`\Psi`$, so a rational vector $`y`$ has components $`y_v=\Psi_v(y)`$. After a fixed change of basis taking $`\Psi_{v_0}(\beta_j)`$ to $`\mathrm{diag}(1,-1,\ldots,-1)`$, use

```math
Q_b(w_0,w')=(w_0-b\mathbin{\cdot}w',\ \overline{w'}-\overline{w_0}b)
```

at the distinguished place, and the fixed positive coordinates at the other places. Its kernel is zero, since the second equation implies $`w'=w_0\overline b`$ and the first then gives $`(1-\|b\|^2)w_0=0`$. It intertwines the complex structure given by reflection in the line of $`(1,\overline b)`$ with multiplication by $`i`$. Put $`c_v=2\pi\mathrm{Im}\Psi_v(\eta)`$. This is positive since $`\eta=R^2\xi`$ and $`\mathrm{Im}\Psi_v(\xi)>0`$ by [§9](#proof-9). After diagonalizing the other positive Hermitian forms to the identity, the corresponding form is specified by

```math
B_b(Q_bw,z)=c_{v_0}(\overline{w_0}z_0+w'\mathbin{\cdot}z')
 +\sum_{v\ne v_0}c_v\overline{w_v}\mathbin{\cdot}z_v.
```

Its distinguished diagonal real part, divided by $`c_{v_0}`$, is

```math
|w_0|^2+\|w'\|^2-2\mathrm{Re}(\overline{w_0}b\mathbin{\cdot}w')>0
\quad((w_0,w')\ne0),
```

by $`\|b\|<1`$ and Cauchy--Schwarz. In the original coordinates put $`h_v=z_v^*H_vy_v`$, where $`H_v=\Psi_v(\beta_j)`$. On subtracting $`B_b(Q_bz,Q_by)`$ from $`B_b(Q_by,Q_bz)`$, the terms involving $`b`$ cancel and the contribution at $`v`$ is $`c_v(\overline{h_v}-h_v)`$. Since $`\Psi_v(\eta)`$ is purely imaginary, taking the imaginary part and dividing by $`2\pi`$ gives

```math
E_{B_b}(Q_by,Q_bz)=\sum_v 2\mathrm{Re}\bigl(\Psi_v(\eta)h_v\bigr)
=\mathrm{Tr}_{E/\mathbb Q}(\eta z^*\beta_j y)\qquad(y,z\in E^a).
```

Write $`x=g_j^{-1}y`$ and $`t=g_j^{-1}z`$ in the finite adeles. The frame equation $`g_j^*\beta_jg_j=\epsilon I`$ identifies the exponential of this trace with $`\psi_f(\epsilon\eta\,t^*x)`$. Since $`\epsilon\in\widehat{\mathbb Z}^{\times}`$, the annihilator of $`L_0`$ is $`(\eta\mathfrak D_E)^{-1}L_0`$, as in [§9](#proof-9). The map $`y\mapsto g_j^{-1}y\bmod L_0`$ is surjective by density and openness of $`L_0`$. Under $`y\mapsto Q_by`$, the inverse images of $`0,T,\Lambda`$ give $`L,L^\perp,L_+`$ respectively, by the duality calculation in [§23](#proof-23). Hence $`L^\perp/L`$ carries exactly the prescribed labels in $`T`$, with $`L_+/L`$ labeled by $`\Lambda`$. The displayed formula also gives symmetry of the real part. It constructs the required positive forms with $`B_b(Q_bu,\cdot)`$ constant and periods holomorphic. On the distinguished summand an integral scalar $`c\in\mathcal O_E`$ satisfies $`Q_b(cw)=\mathrm{diag}(\Psi_{v_0}(c),\overline{\Psi_{v_0}(c)}I_{a-1})Q_bw`$; this verifies the adjoint identity for $`B_b`$ directly from its defining formula. Thus the transported integral action has the prescribed one-dimensional character and its conjugate complement there, and is the fixed character on the other summands.

These are analytic families in the full sense of the reading source, including its infinitesimal nonconstancy condition. In a parameter direction $`v`$ the derivative on the distinguished summand is $`\dot Q_v(w)=(-v\mathbin{\cdot}w',-\overline{w_0}v)`$. If $`\dot Q_vQ_b^{-1}`$ were complex-linear, apply that identity to $`Q_bu`$ where $`u=(1,\overline b)`$ spans the positive reflection line. Since the complex structure on $`u`$ is $`iu`$, it would imply $`\dot Q_v(iu)=i\dot Q_v(u)`$. The second components of these two vectors are $`iv`$ and $`-iv`$, so $`v=0`$. This verifies the remaining family condition and ensures that the chosen ball members really are in the original analytic source set. No algebraic immersion or deformation bound is being assumed.

Every original source datum is level-isomorphic to one in one of these finitely many balls: move its frame to $`g_j`$ by its double-class expression, transport its reflection, and choose the corresponding positive line. Its complex realization may differ from the just chosen period map and positive form, but the gauge argument above applies to these as well. Therefore the image of all source points $`q(x)`$ is the union of the images of these finitely many connected holomorphic source domains.


<a id="proof-48"></a>

### 48. A finite dense family of analytic source points

The ring $`A\subset E`$ is countable. Hence the set of multihomogeneous polynomials with coefficients in $`A`$ in the finitely many coordinates of $`P_A`$ is countable. Fix one of the connected balls $`U_j`$ of [§47](#proof-47) (level invariance and finitely many connected source domains). For each such polynomial $`F`$, its vanishing at $`q(x_{j,b})`$ is a holomorphic zero condition, by [§46](#proof-46) (holomorphic theta-null coordinates from a Gaussian series). More explicitly the polynomial evaluated on the locally rescaled vectors is a holomorphic function, and changing a local rescaling multiplies it by a nowhere-zero function. Its zero locus is therefore a closed complex analytic subset of $`U_j`$. On a connected complex domain it is either the whole domain or has empty interior: local identity of the function propagates across overlapping coordinate neighborhoods by the identity theorem.

Each proper such zero locus is nowhere dense. An open subset of a finite-dimensional complex vector space is a Baire space, so their countable union does not fill the nonempty ball. Choose $`b_j\in U_j`$ outside that union. This is an actual parameter, not a point with formal or independently adjoined theta coordinates. By its choice,

```math
F(q(x_{j,b_j}))=0\quad\Longrightarrow\quad
 F(q(x_{j,b}))=0\ \text{for every }b\in U_j.
```

Multihomogeneous equations over $`A`$ cut out closed subsets of $`P_A`$. For completeness one may embed the product by Segre and use ordinary homogeneous equations of that projective space: substituting its product coordinates gives a subcollection of the multihomogeneous polynomials just considered, and every closed subset of the embedded product is cut out by such homogeneous equations. It follows that the Zariski closure of $`q(x_{j,b_j})`$ contains the entire image of $`U_j`$. [§47](#proof-47) (level invariance and finitely many connected source domains) then shows that the finite list

```math
\eta_j=q(x_{j,b_j}):\mathrm{Spec}\mathbb C\longrightarrow S
```

has dense image in $`S`$. Each member is one of the original source tori. This proves the first hypothesis of [§41](#proof-41) (applying the local algebra and gluing the projective closure). The argument uses the finite signed-frame classes, analytic theta variation and countability of $`A`$; Noetherianity of $`S`$ by itself would not produce these points.


<a id="proof-49"></a>

### 49. Constructing a real-valued valuation arc with its centre

We prove the arc assertion needed here, including the rank reduction. Let $`s\in S`$. Since finitely many $`\eta_j`$ have dense image, $`s`$ lies in the closure of some $`\eta_i`$: closure commutes with finite unions. Write $`R=\mathcal O_{S,s}`$. The chosen source map gives $`R\to\mathbb C`$, since every neighborhood of $`s`$ contains its image. Let $`D`$ be the quotient by its kernel. Thus $`D\subset\mathbb C`$ is a Noetherian local domain, its fraction field $`K`$ embeds in $`\mathbb C`$, and the map $`R\to D`$ is local. We will construct a real-valued valuation ring of $`\mathbb C`$ dominating $`D`$. If $`D`$ is a field, its maximal ideal is zero and the trivial valuation suffices. Suppose otherwise, and write $`\mathfrak m`$ for its nonzero maximal ideal.

We use the elementary valuation-domination lemma: a local domain embedded in a field has a valuation ring of that field dominating it, also when the ambient field extends its fraction field. Here is its ring-theoretic argument. Apply Zorn's lemma to local subrings of the field dominating the given ring; the union of a chain is still such a local ring. Let $`(C,\mathfrak a)`$ be maximal. If $`z\notin C`$ and $`\mathfrak aC[z]`$ were proper, localization at a prime containing that ideal would be a strictly larger local subring dominating $`C`$, a contradiction. Hence $`1=\sum_{j=0}^n a_jz^j`$ for $`a_j\in\mathfrak a`$ and $`n\ge1`$. Multiplication by $`z^{-n}`$ and division by the unit $`1-a_0`$ show that $`t=z^{-1}`$ satisfies a monic polynomial over $`C`$. Thus $`C[t]`$ is a nonzero finite $`C`$-module and $`\mathfrak aC[t]`$ is proper by Nakayama's elementary determinant argument: a finite module equal to its maximal-ideal multiple is killed by the unit determinant of a matrix congruent to the identity. Localizing $`C[t]`$ at a prime containing that proper ideal gives a local subring dominating $`C`$. Maximality forces it to equal $`C`$, so $`z^{-1}\in C`$. This proves that $`C`$ is a valuation ring. This lemma supplies only an arbitrary ordered value group, not the rank-one conclusion to be proved below.

Choose such a valuation ring $`W`$ of $`\mathbb C`$ dominating $`D`$. Fix generators $`d_1,\ldots,d_t`$ of $`\mathfrak m`$, omit zero generators, and choose among them $`x`$ of smallest additive valuation. Total ordering ensures that $`d_j/x\in W`$ for all $`j`$. Form the actual subring

```math
D'=D[d_1/x,\ldots,d_t/x]\subset W.
```

It is a Noetherian domain with fraction field $`K`$, and $`\mathfrak mD'=xD'`$. The element $`x`$ is a nonunit in $`W`$, so $`xD'`$ is proper. Choose a prime $`\mathfrak p`$ minimal over $`(x)`$ contained in the contraction of the maximal ideal of $`W`$. The principal ideal theorem gives $`\mathrm{ht}\mathfrak p=1`$: the height is at most one, and it is nonzero because $`D'`$ is a domain and $`x\ne0`$. Put $`D_0=D'_{\mathfrak p}`$. It is a one-dimensional Noetherian local domain, with maximal ideal $`\mathfrak m_0=\sqrt{xD_0}`$, and it dominates $`D`$, since $`\mathfrak mD'=xD'\subseteq\mathfrak p`$.

Choose a transcendence basis $`T`$ of $`\mathbb C/K`$, using the actual embedded field $`K`$. The ring

```math
B=D_0[T]_{\mathfrak m_0D_0[T]}\subset\mathbb C
```

is local and dominates $`D_0`$. It is the union of its subrings

```math
B_{T_0}=D_0[T_0]_{\mathfrak m_0D_0[T_0]}
\quad(T_0\subset T\text{ finite}).
```

Each $`B_{T_0}`$ is a one-dimensional Noetherian local domain. Indeed
$`\sqrt{xD_0[T_0]}=\mathfrak m_0D_0[T_0]`$, since radicals commute with adjoining polynomial variables. Thus the indicated prime is minimal over the nonzero principal ideal $`(x)`$, and the principal ideal theorem gives height one again. Its localization has dimension one.

Take a valuation ring $`U`$ of $`\mathbb C`$ dominating $`B`$, using the elementary domination lemma once more. Write $`u:\mathbb C^\times\to\Gamma`$ for its surjective additive valuation and $`\gamma=u(x)>0`$. Every element of $`K(T)^\times`$ has value bounded in absolute value by an integer multiple of $`\gamma`$. To check this for an element of $`B_{T_0}\setminus\{0\}`$, it is immediate for a unit. For a nonunit $`a`$, the only nonzero prime of the one-dimensional local domain $`B_{T_0}`$ is its maximal ideal; hence $`\sqrt{aB_{T_0}}`$ is that ideal and $`x^n\in aB_{T_0}`$ for some $`n`$. It follows that $`0\le u(a)\le n\gamma`$. For a fraction subtract the values of its numerator and denominator. Any element of $`K(T)`$ uses only finitely many variables, which proves the claim.

Every $`z\in\mathbb C^\times`$ is algebraic over $`K(T)`$. In an equation $`\sum_j a_jz^j=0`$ with nonzero coefficients there must be two terms with the same least valuation; a unique least term cannot be canceled in a nonarchimedean sum. Thus for some $`j\ne k`$,

```math
(j-k)u(z)=u(a_k)-u(a_j).
```

The right side is bounded in absolute value by a multiple of $`\gamma`$, as just proved. Hence $`u(z)`$ is too. Since $`u`$ is surjective, every element of $`\Gamma`$ is bounded in absolute value by an integer multiple of $`\gamma`$.

Remove just the infinitesimals relative to $`\gamma`$:

```math
\Delta=\{\delta\in\Gamma:n|\delta|<\gamma\text{ for every integer }n\ge1\}.
```

It is a convex subgroup. Closure under addition follows by applying the defining inequality with $`2n`$ to each summand; inverses and convexity are immediate. The ordered quotient $`\overline\Gamma=\Gamma/\Delta`$ is Archimedean. Its positive element $`\overline\gamma`$ bounds every element up to an integer multiple; every positive $`\overline\delta`$ has some multiple at least $`\overline\gamma`$, since a positive representative outside $`\Delta`$ satisfies $`n\delta\ge\gamma`$ for some $`n`$. Combining these assertions is the Archimedean property. Also $`\overline\gamma>0`$.

There is an order embedding $`h:\overline\Gamma\hookrightarrow\mathbb R`$ with $`h(\overline\gamma)=1`$. Explicitly, assign to $`\delta`$ the supremum of the rational numbers $`m/n`$ such that $`m\overline\gamma\le n\delta`$. Boundedness gives a finite supremum. Rational approximations from below and above show additivity; the Archimedean property makes the map strictly order preserving. This is the usual elementary proof of the embedding, and requires no discreteness of the value group. Define

```math
v(0)=0,\qquad v(z)=\exp(-h(\overline{u(z)}))\quad(z\ne0).
```

Coarsening an ordered valuation by a convex subgroup preserves its valuation inequalities, so this is a multiplicative nonarchimedean valuation with values in $`\mathbb R_{\ge0}`$. Its ring $`V=\{z:v(z)\le1\}`$ dominates $`D`$. Indeed $`D\subset D'\subset D_0\subset B\subset U\subset V`$, every unit of $`D`$ has value zero additively, and every generator $`d_j=x(d_j/x)`$ has $`u(d_j)\ge\gamma`$. Thus the entire maximal ideal of $`D`$ has strictly positive image in $`\overline\Gamma`$, whereas its units still have value zero. This proves $`\mathfrak m_V\cap D=\mathfrak m`$; in particular the coarsening has not lost the required centre.

The composite $`R\to D\to V`$ is local and defines

```math
\alpha:\mathrm{Spec}V\longrightarrow\mathrm{Spec}\mathcal O_{S,s}\longrightarrow S.
```

Its restriction along $`\mathrm{Spec}\mathbb C\to\mathrm{Spec}V`$ is the original $`\eta_i`$, because all the subrings and fraction fields above were taken with their given embeddings in $`\mathbb C`$. Its closed point maps to $`s`$ by the domination just proved. The residue map gives an injective field map $`\kappa(s)\to\kappa(V)`$. This constructs the exact real-valued arc, rather than an unspecified higher-rank valuation or an arc through an unrelated formal source.


<a id="proof-50"></a>

### 50. Good specializations discharge the two global hypotheses

Let $`y\in S`$. Choose a maximal ideal $`\mathfrak q`$ of $`A`$ containing the prime below $`y`$. Such a maximal ideal is nonzero: the safe set is nonempty by [§9](#proof-9) (arithmetic PEL data, including the finite cut degree), so $`A`$ is a nonfield localization of a Dedekind domain. The closure $`Y=\overline{\{y\}}`$ in $`S`$ is proper over $`A`$, since it is a closed subscheme of the projective $`S`$. Its image is closed and contains the prime below $`y`$, and therefore contains its specialization $`\mathfrak q`$. Choose $`s\in Y`$ above $`\mathfrak q`$. Thus $`s`$ specializes $`y`$.

Apply [§49](#proof-49) (constructing a real-valued valuation arc with its centre) at $`s`$. It gives an arc $`\alpha:\mathrm{Spec}V\to S`$ for a real-valued valuation of $`\mathbb C`$ with generic source one of the actual tori selected in [§48](#proof-48) (a finite dense family of analytic source points). The composite $`A\to V\to\mathbb C`$ equals the fixed embedding $`\sigma_0|_A`$, because the generic restriction is that source map. It follows that $`\sigma_0(\mathcal O_E)\subset V`$ and the centre in $`\mathcal O_E`$ is exactly the inverse image $`\mathfrak w`$ of $`\mathfrak q`$. [§9](#proof-9) (arithmetic PEL data, including the finite cut degree) proves that this is a safe prime and is good for $`D`$. Also $`r`$ and $`|T|`$ are valuation units by [§25](#proof-25) (integral parameters and primitive coordinates on valuation arcs). These are precisely the centre and unit hypotheses used in [§28](#proof-28) (expanding coprime endomorphisms at a good centre)--[§39](#proof-39) (simultaneous unit-coordinate covering along good arcs), now for a supplied arc.

Every finite theta vector at a marked level point has a primitive integral representative as in [§25](#proof-25) (integral parameters and primitive coordinates on valuation arcs), and that same step identifies its reduction with the coordinate line system pulled back along the closed point of $`\alpha`$. Apply [§26](#proof-26) (boundedness of the torsion supremum for an arbitrary valuation)--[§37](#proof-37) (equations and ranks detected by the finite marked level) to this valuation and this source torus. They supply on every coordinate chart the ideals $`I_0`$ with the three properties of [§40](#proof-40) (the standard-monomial and determinant flatness argument) and ranks $`\delta_j`$. The field-valued specialization is $`t:\mathrm{Spec}\kappa(V)\to S`$, with base image $`s`$ and residue embedding $`\kappa(s)\hookrightarrow\kappa(V)`$ from [§49](#proof-49) (constructing a real-valued valuation arc with its centre). [§39](#proof-39) (simultaneous unit-coordinate covering along good arcs) supplies the simultaneous coordinate-unit cover there as well. The residue field $`\kappa(V)`$ is algebraically closed, by the monic-root argument in [§45](#proof-45) (smoothness and connected fibres of the group scheme). Thus these are the exact good specializations required in [§41](#proof-41) (applying the local algebra and gluing the projective closure), for every $`y`$, and not merely unspecified reduced special fibres.

Both global hypotheses of [§41](#proof-41) (applying the local algebra and gluing the projective closure) are now proved. Consequently the deductions in [§41](#proof-41) (applying the local algebra and gluing the projective closure)--[§45](#proof-45) (smoothness and connected fibres of the group scheme) apply to the actual $`S`$: its theta-image closure $`Z`$ is flat and projective, its fibres at all actual complex source points are their reduced theta-image closures, the indicated source pairs and triples separate the fibre products, and the constructed addition and integral action make $`Z\to S`$ an abelian scheme. These conclusions retain the already named draft complex-theta, Gaussian, arithmetic finiteness and unit premises used in those steps. There is no further finite-density or valuation-arc assumption. This still does not supply the polarization/class laws, the theta-group structure over $`S`$, the relative-dimension and uniformization assertions, or separation of objects by the finite theta-null data. Those are additional fields of the desired theta family and are the next task.


<a id="proof-51"></a>

### 51. The padded line-bundle comparisons and all three class laws

Put $`c_N=[N]\in\mathrm{Pic}(Z)`$. For any $`S`$-scheme $`Y`$ and $`Y`$-points $`x,y`$ of $`Z`$, write

```math
F(x)=x^*c_N-0^*c_N\in\mathrm{Pic}(Y),\qquad
P(x,y)=F(x+y)-F(x)-F(y).
```

In particular $`F(0)=0`$. We prove identities of line-bundle classes over arbitrary $`Y`$, rather than infer them from their complex values. Let $`c\in\mathcal O_E`$ have a padding $`a_1,\ldots,a_{r-3}`$, so that $`\bar c c+3+\sum_j\bar a_j a_j=r`$. Use the two lists

```math
\begin{aligned}
p_0&=((1,0),(1,0),(0,1),(1,0),
                   (1,0),\ldots,(1,0)),\\
p_1&=((1,0),(1,0),(c,1),(1,-\bar c),
                   (a_1,0),\ldots,(a_{r-3},0)).
\end{aligned}
```

Both have first-coefficient squared-norm sum $`r`$ and mixed sum zero. The calculation of [§44](#proof-44) (extending addition and the integral action by the padded Riemann identity) applies verbatim with these lists: its two distinguished coefficients remain $`(1,0)`$, its index $`y`$ and the two unit anchor coordinates are formed by the same formula, and the identity of [§38](#proof-38) (the Riemann multiplication identity from Schur averaging) expresses each product coordinate as a regular linear combination of the other product coordinates. It applies in both directions. All the maps in either list now already exist by [§44](#proof-44) (extending addition and the integral action by the padded Riemann identity). The extension argument therefore identifies the two generated line bundles on $`Z\times_S Z`$, not just their coordinate maps at sources. Pull this actual identification back by $`(x,y):Y\to Z\times_S Z`$.

The first product bundle has class

```math
(r-1)0^*c_N+2y^*c_N+(-\bar c y)^*c_N+r x^*c_N,
```

and the second has class

```math
r0^*c_N+y^*c_N+2x^*c_N+(cx+y)^*c_N
 +(x-\bar c y)^*c_N+\sum_j(a_jx)^*c_N.
```

Indeed the first-copy arguments are the second coefficients of the opposite list applied to $`y`$, and the second-copy arguments are the chosen list applied to $`(x,y)`$, exactly as in the doubled vectors of [§44](#proof-44) (extending addition and the integral action by the padded Riemann identity). Counting their zero arguments gives the displayed constants. Equality, after subtracting the zero classes, is

<a id="eq-p51.1"></a>

```math
F(cx+y)+F(x-\bar c y)+\sum_jF(a_jx)
 =(r-2)F(x)+F(y)+F(-\bar c y). \qquad\text{(p51.1)}
```

Use the same padding for $`c=1`$ and $`c=-1`$. Formula [(p51.1)](#eq-p51.1) for $`c=1,y=0`$ says $`\sum_jF(a_jx)=(r-4)F(x)`$. Substitute this into [(p51.1)](#eq-p51.1) for $`c=-1`$ to obtain

```math
F(y-x)+F(x+y)=2F(x)+2F(y).
```

Setting $`y=0`$ gives $`F(-x)=F(x)`$. Hence the displayed identity is the parallelogram law, with precisely the $`2\,0^*c_N`$ term when written in terms of $`x^*c_N`$. It also gives $`P(x,-y)=-P(x,y)`$ by expanding both pairings.

Next use a padding $`b_j`$ of $`\beta`$. Subtract [(p51.1)](#eq-p51.1) for $`c=\beta,y=0`$ from [(p51.1)](#eq-p51.1) for $`c=\beta,x,y`$. Evenness of $`F`$ gives

```math
F(\beta x+y)+F(x-\bar\beta y)
 =F(\beta x)+F(x)+F(y)+F(\bar\beta y).
```

Consequently $`P(\beta x,y)=-P(x,-\bar\beta y)=P(x,\bar\beta y)`$. Since $`\bar\beta=1-\beta`$, this is the required adjoint class law. Finally the same $`b_j`$ pads $`-\bar\beta`$. Formula [(p51.1)](#eq-p51.1) for $`c=\beta,x=z,y=0`$ is

```math
F(\beta z)+F(z)+\sum_jF(b_jz)=(r-2)F(z).
```

For $`c=-\bar\beta,x=y=z`$, it is

```math
F(\beta z)+F((1+\beta)z)+\sum_jF(b_jz)
 =(r-1)F(z)+F(\beta z).
```

Subtracting gives $`F((1+\beta)z)=2F(z)+F(\beta z)`$, or $`P(\beta z,z)=F(z)`$. In the original notation this is $`z^*c_N=P(\beta z,z)+0^*c_N`$. Thus all three fields of the three PEL class laws hold for $`N`$, over every $`Y`$, by actual padded line-bundle identifications. No assertion about Picard classes has been extended merely from equality at complex points.


<a id="proof-52"></a>

### 52. Regular unit factors for the theta translations

Write $`C_l=s_l^*N`$ for the marked coordinate line system, for $`l\in T`$, and $`C_{l,t}`$ for its coordinate section with index $`t`$. These are the original marked systems: both are the pullback of the tautological coordinate system along the same morphism $`s_l`$ of [§43](#proof-43) (the zero and marked sections on the closure). At a complex source they have representatives $`\theta_t(a_l)`$; $`C_{0,t}`$ has representative $`\theta_t(0)`$.

Fix $`s,t\in T`$. At any point of $`S`$, choose the peak index $`o`$ supplied by the global version of [§39](#proof-39) (simultaneous unit-coordinate covering along good arcs) for $`t`$. The four coordinate sections

```math
C_{s,-o-s},\quad C_{s,t-o-s},\quad C_{0,-o},\quad C_{0,t-o}
```

are all nonzero there. Their nonvanishing defines an open neighborhood. On it define the regular unit

<a id="eq-p52.2"></a>

```math
R(s,t)=
\frac{C_{s,t-o-s}\,C_{0,-o}}
     {C_{s,-o-s}\,C_{0,t-o}}. \qquad\text{(p52.2)}
```

This is a ratio of sections of the very same line bundle $`C_s\otimes C_0`$ and both numerator and denominator are nowhere zero on this neighborhood. Thus it is a regular unit, with no choice of trivializations needed. At a complex source, [§38](#proof-38) (the Riemann multiplication identity from Schur averaging) gives

```math
\theta_k(a_s)=\chi(a_s)\exp(B(a_s,a_s)/2)
                  \rho(s,k)\theta_{s+k}(0).
```

Substitution in [(p52.2)](#eq-p52.2) cancels the common exponential, multiplier, and anchor coordinates, leaving

```math
R(s,t)=\rho(s,t-o-s)/\rho(s,-o-s)=\rho(s,t).
```

On overlaps any two choices of $`o`$ therefore give the same regular function: the selected base sources separate reduced $`S`$, and retain that property on opens. The local units glue to a global unit $`R(s,t)\in\Gamma(S,\mathcal O_S)^\times`$. This argument constructs an actual regular factor; the pointwise formula for $`\rho`$ alone would not do so.

The equations

```math
\begin{gathered}
R(0,t)=R(s,0)=1,\qquad
R(s+s',t)=R(s,t)R(s',t),\\
R(s,t+t')=R(s,t)R(s,t'),\qquad
R(s,-t)=R(t,s),\qquad R(s,s)=1
\end{gathered}
```

hold on $`S`$. Each is an equality of regular functions, and at every selected source it is the bicharacter identity of [§38](#proof-38) (the Riemann multiplication identity from Schur averaging). Reducedness and density give the equality itself. In particular $`R(s,t)^q=1`$ for $`q=|T|`$. For $`s\ne0`$ one also has the regular character identity

<a id="eq-p52.3"></a>

```math
\sum_{t\in T}R(s,t)=0. \qquad\text{(p52.3)}
```

At a source, $`\rho(s,t)=\exp(-2\pi i h e(a_s,a_t))`$ with $`h=(q-1)/2`$. The original pairing of $`T`$ is nondegenerate, and $`\gcd(h,q)=1`$, so this character is nontrivial when $`s\ne0`$. Translating its finite sum by an element on which its value is not $`1`$ proves that the sum is zero over $`\mathbb C`$; density again proves [(p52.3)](#eq-p52.3) on $`S`$. Since $`q`$ is a unit, [(p52.3)](#eq-p52.3) proves that the induced bicharacter on every geometric fibre is nondegenerate: a radical element $`s\ne0`$ would make its sum equal to the nonzero element $`q`$ in that residue field.

The analogous identity needed for the self-annihilating subgroup is

<a id="eq-p52.4"></a>

```math
\sum_{l\in\Lambda}R(s,l)^2=0\qquad(s\notin\Lambda). \qquad\text{(p52.4)}
```

Indeed $`\rho(s,l)^2=\exp(2\pi i e(a_s,a_l))`$, because $`2h=q-1`$ and $`q e(a_s,a_l)\in\mathbb Z`$. Self-annihilation of $`\Lambda`$ makes this character on $`\Lambda`$ nontrivial for $`s\notin\Lambda`$, so the same sum argument and separation prove [(p52.4)](#eq-p52.4). The order of $`\Lambda`$ divides $`q`$, hence is a unit as well. These checks establish the required nondegeneracy and character sums after every base change, including in positive characteristic.


<a id="proof-53"></a>

### 53. The theta-group lifts and their group law

Let $`X_t`$ be the generating sections of $`N`$. For $`m\in\{1,-1\}`$ and $`s\in T`$, the formula

<a id="eq-p53.5"></a>

```math
(X_t)_t\longmapsto\bigl(R(s,t)X_{m(s+t)}\bigr)_t \qquad\text{(p53.5)}
```

defines an automorphism of the ambient projective space over $`S`$: its matrix is a permutation matrix times a diagonal matrix of units. At a complex source its value at the theta point of $`z`$ is the theta point of $`mz+a_s`$. For $`m=1`$ this is the normalized-shift formula in [§38](#proof-38) (the Riemann multiplication identity from Schur averaging). For $`m=-1`$ use in addition $`\theta_t(-z)=\epsilon\theta_{-t}(z)`$ from [§39](#proof-39) (simultaneous unit-coordinate covering along good arcs); its common nonzero factor disappears in projective coordinates. Thus the composite of the embedding $`Z\hookrightarrow\mathbb P_S^{T-1}`$ with the group-scheme map $`f_{m,s}(z)=mz+s_s`$ equals [(p53.5)](#eq-p53.5) composed with the embedding. The two morphisms agree on the separating source points of $`Z`$, so they agree over $`S`$. In particular the projective automorphism in [(p53.5)](#eq-p53.5) preserves $`Z`$, with that actual restriction.

Pull the tautological $`\mathcal O(1)`$ identification of the projective automorphism back to $`Z`$. It gives an isomorphism $`f_{m,s}^*N\simeq N`$ whose induced map on sections satisfies

<a id="eq-p53.6"></a>

```math
\Phi_{m,s}(X_t)=R(s,t)X_{m(s+t)}. \qquad\text{(p53.6)}
```

This constructs a lift on the line bundle itself and hence an operator on all its sections; it does not require that arbitrary sections have unique expressions in the $`X_t`$. It remains valid after any base change. Pulling to any local ring over $`S`$ supplies the section lift in the definition of a symmetric theta structure for either unit of $`\mathbb Z`$.

For clarity, the group multiplication is checked at the level of these lifts. Put $`\Phi_s=\Phi_{1,s}`$. The bicharacter identities and [(p53.6)](#eq-p53.6) give on every generating coordinate

```math
\Phi_s\Phi_u(X_t)=R(s,u)\Phi_{s+u}(X_t).
```

Since the $`X_t`$ generate the line bundle, the corresponding composed bundle isomorphisms agree; thus the same identity holds for the full operators. Their central commutator is $`R(s,u)/R(u,s)=R(s,u)^2`$. This squared pairing is also perfect on every geometric fibre: its values have order dividing the odd integer $`q`$, so a value whose square is $`1`$ is itself $`1`$, and the radical calculation of [§52](#proof-52) (regular unit factors for the theta translations) applies. Hence these lifts are the required central theta-group action with its perfect commutator pairing, rather than merely a collection of pointwise scalars.

For $`l\in\Lambda`$, normalized translation by its lift fixes the chosen generator of the one-dimensional theta space for $`L_+`$; the canonical multiplier is precisely its automorphy multiplier there. Therefore $`\theta_l=\theta_0`$ at each source. The sections $`X_l,X_0`$ consequently agree on the separating source points of $`Z`$, and agree globally. Together with [(p52.4)](#eq-p52.4), invertibility of $`q`$, [(p53.6)](#eq-p53.6), and $`R(s,-t)=R(t,s)`$, this proves every field of a symmetric theta structure, for each local base change required in a theta family. Neither an integral theta-structure theorem nor the declaration in the construction just specified is being used as a premise.


<a id="proof-54"></a>

### 54. Relative dimension from the already computed homogeneous ranks

Let $`g=\dim_{\mathbb C}V=a[E^+:\mathbb Q]`$. At any actual complex source $`x`$, the homogeneous degree-$`r^j`$ polynomials in the theta coordinates span $`\Theta_L(r^jB,\chi^{r^j})`$, by [§35](#proof-35) (integral normal generation in the required powers) with the trivial valuation. Their kernel consists exactly of the homogeneous equations of the theta image, hence of its reduced projective closure $`Z_x`$, by [§41](#proof-41) (applying the local algebra and gluing the projective closure). The dimension of that homogeneous coordinate-ring piece is consequently

<a id="eq-p54.7"></a>

```math
\delta_j=\sqrt{[r^{-j}L_B^\perp:L]}
        =\sqrt q\,(r^j)^g. \qquad\text{(p54.7)}
```

Here $`L`$ has real rank $`2g`$, so multiplication by $`r^j`$ changes the index by $`(r^j)^{2g}`$. No assertion about the dimension of a purported moduli space occurs in this calculation.

A nonempty projective scheme of dimension $`d`$ over $`\mathbb C`$ has homogeneous coordinate-ring growth $`\Theta(m^d)`$ as $`m`$ tends to infinity. Here the ring is standard graded over the infinite field $`\mathbb C`$, so homogeneous Noether normalization can be chosen in degree one: $`d+1`$ general linear forms have no common projective zero, the quotient by them is finite dimensional, and degree reduction makes the coordinate ring finite over their polynomial subring. Containment of that subring gives the lower degree-counting bound, and finitely many homogeneous module generators give the upper bound, both for every sufficiently large $`m`$. Equivalently its eventual Hilbert polynomial has degree $`d`$. Formula [(p54.7)](#eq-p54.7) along the unbounded sequence $`m=r^j`$ forces $`d=g`$. Thus each actual complex source fibre has dimension $`g`$.

The morphism $`Z\to S`$ is already smooth by [§45](#proof-45) (smoothness and connected fibres of the group scheme). Its relative dimension is locally constant on $`Z`$, since its relative tangent sheaf is locally free of that rank. The locus on which this rank differs from $`g`$ is open. If nonempty, it would contain one of the selected source points, because those points are dense in $`Z`$ by construction. This contradicts the source-fibre dimension calculation. Therefore $`Z\to S`$ is smooth of relative dimension $`g`$ everywhere. This also fixes the rank of its relative Lie bundle at zero.


<a id="proof-55"></a>

### 55. Exact complex uniformization for every source

Fix any original complex source, not only one of the finite selected sources. Its theta map $`e:V\to Z_x(\mathbb C)`$ is a group homomorphism by the already constructed group law. It is holomorphic: on a chart with $`\theta_t(z)\ne0`$ all its projective coordinate ratios are holomorphic, and [§23](#proof-23) (canonical theta coordinates have no common zero) supplies such a chart at every point. The Appell--Humbert automorphy makes $`L`$ a subgroup of its kernel.

We prove that no further kernel exists. Suppose $`e(u)=0`$. Then $`e(z+u)=e(z)`$ for every $`z`$. Since the two theta vectors have no common zero, there is a unique nowhere-zero entire function $`G`$ such that

<a id="eq-p55.8"></a>

```math
\theta_t(z+u)=G(z)\theta_t(z)\quad\text{for every }t. \qquad\text{(p55.8)}
```

Indeed on $`\theta_t\ne0`$ define $`G`$ by that ratio; projective equality makes the ratios agree on overlaps, and nonvanishing of the translated vector makes their common value nonzero. Comparing [(p55.8)](#eq-p55.8) at $`z`$ and $`z+l`$ using automorphy gives

```math
G(z+l)/G(z)=\exp(B(l,u))\qquad(l\in L).
```

The simply connected vector space $`V`$ admits an entire logarithm $`G=\exp(H)`$. Thus $`H(z+l)-H(z)-B(l,u)`$ is an integral multiple of $`2\pi i`$ and is constant in $`z`$. The differential $`dH`$ is $`L`$-periodic. Its entries are entire and bounded on a compact lattice fundamental parallelepiped, hence bounded everywhere and constant by Liouville's theorem. Consequently $`H(z)=A(z)+c`$ for a complex-linear functional $`A`$, and

```math
A(l)-B(l,u)\in2\pi i\mathbb Z\quad(l\in L).
```

The real parts satisfy $`\mathrm{Re}A(l)=\mathrm{Re}B(l,u)=\mathrm{Re}B(u,l)`$, using symmetry of $`\mathrm{Re}B`$. Since $`L`$ spans the underlying real space and both $`A`$ and $`B(u,\cdot)`$ are complex-linear, $`A=B(u,\cdot)`$. Therefore $`B(u,l)-B(l,u)\in2\pi i\mathbb Z`$, or $`e_B(u,l)\in\mathbb Z`$, for all $`l\in L`$. We have proved $`u\in L_B^\perp`$.

Moreover [(p55.8)](#eq-p55.8) and $`A=B(u,\cdot)`$ show that the twisted translation $`U_u^B`$ acts by one nonzero scalar on every $`\theta_t`$, hence on their span, the entire theta space. For any $`v\in L_B^\perp`$, the twisted-translation commutator on that space is $`\exp(2\pi i e_B(u,v))`$, up to the immaterial inverse determined by the order of composition. A scalar operator commutes with $`U_v^B`$, so this value is $`1`$ for every $`v`$. Duality of full lattices for a nondegenerate alternating form now gives $`u\in(L_B^\perp)^\perp=L`$. This proves $`\ker(e)=L`$ exactly.

The differential of $`e`$ is injective. If $`de_0(v)=0`$, the derivative of the holomorphic curve $`t\mapsto e(tv)`$ vanishes at every $`t`$, by the homomorphism identity and translation of the derivative at zero. The curve is constant, so $`\mathbb Cv`$ lies in the discrete kernel $`L`$, forcing $`v=0`$. By [§54](#proof-54) (relative dimension from the already computed homogeneous ranks) the source and target have the same complex dimension $`g`$. Hence the induced holomorphic injective homomorphism

```math
\bar e:V/L\longrightarrow Z_x(\mathbb C)
```

is a local biholomorphism, by the holomorphic inverse function theorem. Its image is open. The full-lattice quotient $`V/L`$ is compact, so the image is also closed in the Hausdorff target. A smooth connected complex algebraic group is analytically connected, and $`Z_x`$ is geometrically connected by [§45](#proof-45) (smoothness and connected fibres of the group scheme). Thus the image is the entire target. The bijective local biholomorphism $`\bar e`$ is a holomorphic isomorphism. This supplies the claimed uniformization, its precise period lattice and its dimension, without citing the uniformization declaration in the construction just specified.

The other model fields already match: the structure map on $`\mathcal O_E`$ is the chosen $`\Psi_{v_0}`$, the coordinate line system pulls back to the actual functions $`\theta_t`$, the integral action is equivariant by [§44](#proof-44) (extending addition and the integral action by the padded Riemann identity), and every marked section is the image of its prescribed torsion lift by [§43](#proof-43) (the zero and marked sections on the closure). Thus every original source has a torus model with exactly its prescribed theta coordinates. No extra complex torus has been substituted for it.


<a id="proof-56"></a>

### 56. Signature and separation of objects complete the theta family

Let $`\mathcal L=0^*\mathcal T_{Z/S}`$, a vector bundle of rank $`g`$ by [§54](#proof-54) (relative dimension from the already computed homogeneous ranks), and let $`M_c`$ be the derivative of the integral action of $`c\in\mathcal O_E`$ on it. Write $`\sigma(c)`$ for the regular base scalar coming from $`A`$. The element $`d=\sigma(\beta)-\sigma(\bar\beta)`$ is a unit by [§25](#proof-25) (integral parameters and primitive coordinates on valuation arcs). Define the actual bundle endomorphism

```math
J=d^{-1}\bigl(M_\beta-\sigma(\bar\beta)I\bigr).
```

At every selected complex source, the uniformization of [§55](#proof-55) (exact complex uniformization for every source) identifies this derivative with the original complex action on $`V`$. The PEL signature of the source says that $`\beta`$ acts by $`\Psi_{v_0}(\beta)`$ on one line and by $`\Psi_{v_0}(\bar\beta)`$ on its complement. This is also seen in the explicit period maps in [§47](#proof-47) (level invariance and finitely many connected source domains): there is one distinguished first coordinate, its conjugate complement, and at all other infinite places the chosen CM type sends $`\beta`$ to $`\Psi_{v_0}(\bar\beta)`$. On that line every $`c`$ acts by $`\Psi_{v_0}(c)`$. Hence, on these source fibres,

```math
J^2=J,\qquad M_cJ=\sigma(c)J\quad(c\in\mathcal O_E),
\qquad\mathrm{rank}J=1.
```

The first two are bundle-matrix identities over reduced $`S`$; their entries vanish at a separating dense family, so the identities hold globally. An idempotent splits a vector bundle into its image and kernel. Their ranks are locally constant. The locus where the image rank differs from $`1`$ is open and has no selected base source, so is empty. Thus $`\mathrm{im}J`$ is an invertible direct summand everywhere.

Pull back to any local ring $`B`$ over $`S`$ and choose a basis for the Lie bundle and a generator $`X`$ for this summand. Its inclusion is split, so its coordinate ideal is the unit ideal; over a local ring some coordinate $`X_k`$ is a unit. There is a row $`\lambda`$ with $`J=X\lambda`$, $`\lambda X=1`$, and $`M_c X=\sigma(c)X`$ for all $`c`$. For any integer $`b`$, use $`M_{\bar\beta}=I-M_\beta`$ to compute

<a id="eq-p56.9"></a>

```math
M_{\bar\beta-b}-\sigma(\beta-b)I
 =\sigma(\bar\beta)I-M_\beta
 =-dJ=X(-d\lambda). \qquad\text{(p56.9)}
```

These are exactly the primitive eigenvector and rank-one difference required by the signature condition, with the pair $`\bar\beta-b,\beta-b`$ and base homomorphism $`\sigma`$. Lie charts with these derivative matrices exist locally at zero: smoothness gives $`g`$ etale coordinates there, first-order pullback of an action gives its derivative matrix, and first-order pullback of the group law is addition of tangent vectors. For a local base the chart containing the closed zero point contains the entire zero section after pullback, since every other point generalizes that point. Thus the same chart verifies the square-zero infinitesimal formulation over all further rings. In that chart [(p56.9)](#eq-p56.9) supplies the stated signature. This proves the signature field over arbitrary local bases, rather than only at complex points.

Finally suppose $`t,t':\mathrm{Spec}B\to S`$ have the same composite to $`\mathrm{Spec}\mathcal O_E`$ and the same pulled-back marked coordinate line systems. The monomorphism $`\mathrm{Spec}A\to\mathrm{Spec}\mathcal O_E`$ of [§25](#proof-25) (integral parameters and primitive coordinates on valuation arcs) makes their maps to $`\mathrm{Spec}A`$ equal. Since $`s_\omega^*N=C_\omega`$ as generated coordinate systems, their coordinate maps to every projective factor of $`P_A`$ are equal. The product map is therefore equal. The map $`S\hookrightarrow P_A`$ is a closed immersion, so a monomorphism, and gives $`t=t'`$. This holds for arbitrary $`B`$; no reducedness or density assertion over $`B`$ is being used.

Together [§51](#proof-51) (the padded line-bundle comparisons and all three class laws)--[§56](#proof-56) (signature and separation of objects complete the theta family) complete all the fields of the theta family over the actual base $`S`$: the abelian scheme and integral action, embedding and marked linear level map, local theta structures, class laws, relative dimension, signature and separation by marked coordinate systems. [§55](#proof-55) (exact complex uniformization for every source) supplies a torus model for every original source. These constructions retain precisely the earlier named draft complex-theta, Gaussian and arithmetic premises. Sections 57–68 prove joint holomorphicity, immersion and base smoothness. Sections 69–79 construct the marked model, including the coverage and congruence assertions needed in the later cohomology arguments.


<a id="proof-57"></a>

### 57. Joint holomorphicity of the source uniformizations

This field of the universal family can be settled before proving base smoothness. Let $`b\mapsto x_b`$ be any of the analytic source families on $`U`$, and let $`q(b)\in S(\mathbb C)`$ be its marked theta-null point. [§46](#proof-46) (holomorphic theta-null coordinates from a Gaussian series) proves that $`q`$ is holomorphic. Near any $`b_0\in U`$ it also constructs a jointly holomorphic Gaussian kernel $`K_{b,w}(z)=c(b)\theta_b(z)`$, where $`c(b)\ne0`$, without claiming that the arbitrary originally chosen generators themselves vary holomorphically.

For a fixed lift $`a_s`$ of $`s\in T`$ in the underlying real period vector space, form

```math
H_s(b,z)=\chi_b(Q_ba_s)^{-1}
 \exp\!\left(-B_b(Q_ba_s,z)-B_b(Q_ba_s,Q_ba_s)/2\right)
 K_{b,w}(z+Q_ba_s).
```

The analytic-family identities say that $`B_b(Q_ba_s,z)`$ is independent of $`b`$, that $`Q_ba_s`$ is holomorphic, and that its canonical multiplier is constant. Thus every $`H_s`$ is jointly holomorphic, by the same calculation as in [§46](#proof-46) (holomorphic theta-null coordinates from a Gaussian series). It equals $`c(b)\theta_{b,s}(z)`$. Since the common factor is nonzero and the theta coordinates have no common zero, the vector $`(H_s(b,z))_s`$ defines a holomorphic projective map near every $`(b_0,z_0)\in U\times V`$.

Together with $`q(b)`$ it defines a holomorphic map into the complex analytification of $`S\times_A\mathbb P_A^{T-1}`$, with the fixed embedding of $`A`$ used throughout. For each $`(b,z)`$ its value is the original source theta point and lies in $`Z`$. It factors holomorphically through the closed subscheme $`Z`$: on each analytic chart its defining regular equations pull back to holomorphic functions vanishing at all $`(b,z)`$, hence to zero on the reduced domain. The local maps agree on overlaps because their projective vectors differ only by the common rescaling of the theta generator. By [§55](#proof-55) (exact complex uniformization for every source) this map is exactly $`(b,z)\mapsto e_{x_b}(z)`$ for the torus models already constructed. Therefore those model uniformizations are jointly holomorphic in every analytic source family. No smoothness assertion about $`S`$ was used to prove this field.


<a id="proof-58"></a>

### 58. Immersion of each analytic source map

Write $`q:U\to S(\mathbb C)`$ for the source map of an analytic family and write $`e_b:V\to Z_{q(b)}(\mathbb C)`$ for its uniformization. [§57](#proof-57) (joint holomorphicity of the source uniformizations) gives joint holomorphicity of $`e_b(z)`$, and [§55](#proof-55) (exact complex uniformization for every source) identifies its kernel with $`Q_bL_{\mathrm{re}}`$, where $`L_{\mathrm{re}}`$ is the fixed full lattice in the underlying real period space. We show that the derivative of $`q`$ has zero kernel, without assuming that $`S`$ is smooth.

Fix $`b\in U`$ and a complex tangent vector $`v`$ such that $`dq_b(v)=0`$. Interpret this equality as equality of the first-order map to $`S`$ with the constant first-order map: every regular function on an affine neighborhood of $`q(b)`$ has zero derivative on $`v`$. Pulling $`Z`$ back by this first-order map therefore gives the constant abelian scheme $`Z_{q(b)}\times\mathrm{Spec}\mathbb C[\varepsilon]`$. This assertion is a base-change identity, so does not require a nonsingular ambient base. For each fixed $`z`$, the parameter derivative of $`e_{b'}(z)`$ on $`v`$ is consequently a tangent vector in the fixed fibre, at $`e_b(z)`$. Translate it by $`-e_b(z)`$ and denote the resulting element of $`\mathrm{Lie} Z_{q(b)}`$ by $`\eta(z)`$.

The map $`\eta`$ is holomorphic in $`z`$: on local analytic coordinates it is a derivative in the parameter of the jointly holomorphic map of [§57](#proof-57) (joint holomorphicity of the source uniformizations), followed by the differential of the algebraic translation map. Different choices of coordinates give the same tangent vector. Differentiate $`e_{b'}(z+w)=e_{b'}(z)+e_{b'}(w)`$ in this constant first-order fibre. The differential of addition, after translation to zero, adds the two tangent vectors. Thus

```math
\eta(z+w)=\eta(z)+\eta(w),\qquad \eta(0)=0.
```

A holomorphic additive map between finite-dimensional complex vector spaces is complex linear: differentiating the displayed identity in $`w`$ at zero makes its differential independent of $`z`$, and integrating along $`t\mapsto tz`$ gives the assertion. Put $`D=de_{b,0}`$; it is a complex-linear isomorphism by [§55](#proof-55) (exact complex uniformization for every source). For $`a\in L_{\mathrm{re}}`$, differentiate the actual identity $`e_{b'}(Q_{b'}a)=0_{q(b')}`$. The derivative of its right side is zero since $`dq_b(v)=0`$. Translation of the left side to zero gives

```math
\eta(Q_ba)+D\left(d_{b'}(Q_{b'}a)_b(v)\right)=0.
```

Set $`d(z)=d_{b'}(Q_{b'}Q_b^{-1}z)_b(v)`$. This is real linear in $`z`$, because every $`Q_{b'}`$ is real linear and its parameter derivative is taken on a fixed real vector. The last equality says $`d=-D^{-1}\eta`$ on the full lattice $`Q_bL_{\mathrm{re}}`$. That lattice spans $`V`$ over $`\mathbb R`$, so equality holds on all of $`V`$. In particular $`d`$ is complex linear. The infinitesimal nonconstancy condition of the analytic family, already verified for the explicit balls in [§47](#proof-47) (level invariance and finitely many connected source domains), now gives $`v=0`$. Together with [§46](#proof-46) (holomorphic theta-null coordinates from a Gaussian series)'s holomorphicity of $`q`$, this proves that every analytic source map is a holomorphic immersion on its domain. This also handles $`a=1`$, where its parameter space has dimension zero. No declaration about immersion in the construction just specified has been used as a premise.


<a id="proof-59"></a>

### 59. Source models and full structure over the existing valuation arcs

Let $`O\subseteq\mathbb C`$ be one of the valuation rings with fraction field $`\mathbb C`$ supplied in [§49](#proof-49) (constructing a real-valued valuation arc with its centre)--[§50](#proof-50) (good specializations discharge the two global hypotheses), let $`\alpha:\mathrm{Spec}O\to S`$ be its arc, and suppose its generic point is a source $`q(b)`$. Write $`A_O=Z\times_S\mathrm{Spec}O`$. This is an abelian scheme by [§45](#proof-45) (smoothness and connected fibres of the group scheme). Restriction gives a bijection

```math
A_O(O)\xrightarrow{\sim} A_O(\mathbb C).
```

Indeed existence is the valuative criterion for the proper morphism $`A_O\to\mathrm{Spec}O`$, applied to its generic point; uniqueness is separatedness. These criteria apply to an arbitrary valuation ring, with no discreteness or Noetherian hypothesis. Since addition and every integral endomorphism are already morphisms over $`O`$, this bijection respects addition and the $`\mathcal O_E`$-action.

For every $`z\in V`$, extend $`e_b(z)`$ by that bijection and call the resulting section $`\widetilde e(z)`$. All identities among these sections can be checked on the generic fibre. Thus $`\widetilde e`$ is an additive surjection onto $`A_O(O)`$, has exactly the same lattice kernel as $`e_b`$, is $`\mathcal O_E`$-equivariant, and sends every prescribed marked lift to the pulled-back marked section. Its analyticity, immersive differential and universal property mean those of its generic complex map, which is exactly $`e_b`$; hence they follow from [§55](#proof-55) (exact complex uniformization for every source). The equality of theta coordinates is likewise the existing generic equality for the pullback of $`N`$. The structure homomorphism $`\mathcal O_E\to O`$ has the prescribed composite to $`\mathbb C`$ because $`\alpha`$ extends the given source, and $`O\hookrightarrow\mathbb C`$ is injective. These observations verify each field of the torus model over the arc, with the same period map and lattice. They give the explicit extension required at the construction just specified rather than invoke its conclusion.

We also construct its full structure. For an adelic torsion class $`t`$, choose its rational period lift $`a_t`$ in the real period space and put

```math
\iota_O(t)=\widetilde e(Q_ba_t).
```

Changing the lift changes its argument by a period; thus this is well defined. The kernel calculation of [§55](#proof-55) (exact complex uniformization for every source) and the period-lattice identification give injectivity. Additivity and $`\mathcal O_E`$-linearity follow from those of $`\widetilde e`$. On the distinguished level module it is exactly the prescribed marked map. In particular this construction is an injection into sections over $`O`$; its reduction need not be an injection when the torsion order meets the residue characteristic.

Here is the pairing field of full structure, including its dependence on every ring map $`j:O\to\mathbb C`$. If $`mt=mu=0`$, translation by $`\iota_O(t)`$ or $`\iota_O(u)`$ lifts to $`N^{\otimes m}`$. In fact the class difference of translation of $`N`$ is the polarization pairing with the translating point; its $`m`$th multiple is the pairing with $`m\iota_O(t)=0`$, by the class laws. The possible residual class pulled back from the base is trivial on the local scheme $`\mathrm{Spec}O`$.

In detail, apply [§51](#proof-51) (the padded line-bundle comparisons and all three class laws) with $`Y=A_O`$, with $`x:A_O\to Z`$ the projection, and with $`s=\iota_O(t)\circ\pi`$, where $`\pi:A_O\to\mathrm{Spec}O`$ is the structure map; then $`x+s`$ is $`x`$ composed with the translation $`t_s`$ by $`\iota_O(t)`$. Write the parallelogram law of [§51](#proof-51) (the padded line-bundle comparisons and all three class laws) as $`F(y-x)+F(x+y)=2F(x)+2F(y)`$ and subtract its instance at the pair $`(s,ns)`$ from its instance at the pair $`(s,x+ns)`$. Expanding $`P`$ gives

```math
P(x,(n+1)s)+P(x,(n-1)s)=2P(x,ns)\qquad(n\ge1).
```

Since $`P(x,0)=F(x)-F(x)-F(0)=0`$, induction on $`n`$ gives $`P(x,ns)=nP(x,s)`$ for all $`n\ge0`$; hence $`mP(x,s)=P(x,m s)=P(x,0)=0`$ when $`m\iota_O(t)=0`$. By the definitions of $`F`$ and $`P`$,

```math
[t_s^*N]-[N]=F(x+s)-F(x)=P(x,s)+F(s),
```

and $`F(s)=\pi^*\bigl(\iota_O(t)^*c_N-0^*c_N\bigr)`$ is pulled back from $`\mathrm{Pic}(\mathrm{Spec}O)=0`$, as $`O`$ is local. Therefore $`[t_s^*N^{\otimes m}]-[N^{\otimes m}]=mP(x,s)=0`$ in $`\mathrm{Pic}(A_O)`$, and the same holds for $`u`$. Thus the line-bundle identifications and their section lifts exist over $`O`$.

On the complex generic fibre, trivialize by theta functions. The two lifted translations are nonzero scalar multiples of the twisted translations for $`mB_b`$. Direct multiplication of those operators gives the central commutator

```math
c(t,u)=\exp\!\left(2\pi i\,m E_{B_b}(Q_ba_t,Q_ba_u)\right),
```

where the operator product is the same order as in [§34](#proof-34) (integral theta-group projectors and the norm lattice). This is a root of unity since the lifts are rational periods. Every complex root of unity belongs to $`O^\times`$: it and its inverse are integral over $`\mathbb Z\subseteq O`$, and a valuation ring is integrally closed. The generic commutator identity therefore extends as an identity on the section lifts over $`O`$. To justify detection here, a regular function on an affine chart of $`A_O`$ that is zero generically is zero: $`A_O`$ is $`O`$-flat and $`O`$ is a domain, so its coordinate rings inject into their localization at $`O\setminus\{0\}`$. Apply this to local coefficients of the line-bundle maps. Thus the identity holds on all coordinate sections, as required, and is independent of which two lifts were chosen.

For a ring homomorphism $`j:O\to\mathbb C`$, restriction to each finite group of roots $`\mu_n\subset O^\times`$ is an automorphism. Its image has exact order $`n`$: cyclotomic factorization in characteristic zero, or the relatively prime cyclotomic factors over $`\mathbb Q`$, excludes a smaller order. The automorphisms are compatible as $`n`$ varies, so there is one $`\epsilon_j\in\widehat{\mathbb Z}^{\times}`$ with $`j(\zeta)=\zeta^{\epsilon_j}`$ for every root of unity $`\zeta`$. The signed-frame identity of the source period map expresses $`c(t,u)`$ as the finite adelic Fourier character of $`m`$ times its prescribed polarization form, multiplied by the source frame's fixed unit in $`\widehat{\mathbb Z}^{\times}`$. Applying $`j`$ multiplies that unit by $`\epsilon_j`$. More explicitly, for that original unit $`\epsilon_b`$ the identity is

```math
c(t,u)=\psi_f\!\left(\epsilon_b\,m\,\eta\,\tilde u^*\tilde t\right),\qquad
j(c(t,u))=\psi_f\!\left(\epsilon_j\epsilon_b\,m\,\eta\,\tilde u^*\tilde t\right).
```

Here $`\tilde t,\tilde u`$ represent $`t,u`$ in the finite adeles. Since $`m\tilde t,m\tilde u\in L_0`$ and $`\eta\mathcal O_E\subseteq\mathfrak C_E`$, changing either representative by $`L_0`$ preserves the character value. These equations are the period map's polarization identity followed by the just computed translation commutator, not an unproved Weil-pairing comparison. They verify the final field in full torsion structure: use the unit $`\epsilon_j\epsilon_b`$ for the map $`j`$. All parts of full structure along the arc are now available for the deformation argument.


<a id="proof-60"></a>

### 60. Geometric fibres are rigid, including after every local base change

We prove the exact rigidity property defined at the construction just specified. It asks that, for every base change of a geometric fibre to a Noetherian local algebra, its global functions are constant and its theta coordinate sections span the whole space of sections of $`N`$. The following argument works over every geometric fibre of $`Z/S`$; it uses the already constructed class laws and theta action, and no rigidity or theta-family declaration as a premise.

First fix an algebraically closed residue field $`k`$ at any point of $`S`$, put $`A_k=Z_k`$, $`L=N_k`$, and let $`g`$ be the dimension computed in [§54](#proof-54) (relative dimension from the already computed homogeneous ranks). Its Hilbert polynomial with respect to $`L`$ is

```math
P(t)=\delta t^g,\qquad \delta=\sqrt{|T|}.
```

To see that this computation applies at every point, recall that $`Z/S`$ is projective, flat and of finite presentation. Its fibre Hilbert polynomial is locally constant: locally on the Noetherian base, sufficiently high twists have vanishing higher cohomology, and their direct images are finite locally free with formation commuting with residue-field base change, so each of their ranks is locally constant. This is also obtained by taking the finite graded presentations on the projective charts in [§41](#proof-41) (applying the local algebra and gluing the projective closure) and the usual high-twist Cech complex. The selected source points are dense. Every neighborhood on which the Hilbert polynomial is constant therefore meets a selected source. At that source [§54](#proof-54) (relative dimension from the already computed homogeneous ranks) gives $`P(r^j)=\delta(r^j)^g`$ for all sufficiently large $`j`$; equality at infinitely many integers determines the displayed polynomial. Thus the same polynomial holds at the chosen $`k`$-point. This assertion concerns the already flat abelian scheme, not smoothness of $`S`$.

Normalize $`L`$ by its zero fibre, which is a one-dimensional $`k`$-space and hence has trivial class. The parallelogram and evenness laws give

```math
[n]^*L\simeq L^{\otimes n^2}\qquad(n\ge1).
```

For completeness, pull the parallelogram identity back by $`([n],\mathrm{id})`$ to obtain $`F(n+1)+F(n-1)=2F(n)+2F(1)`$ in the Picard group, with $`F(0)=0`$ and $`F(1)=[L]`$. Induction gives $`F(n)=n^2[L]`$. Choose arbitrarily large $`n`$ prime to $`\mathrm{char}k`$, with every positive $`n`$ permitted in characteristic zero. The morphism $`[n]`$ is finite: its pullback of the ample bundle $`L`$ is ample, so a positive-dimensional proper fibre would make an ample bundle trivial there, which is impossible by its positive projective Hilbert degree. Its differential on the Lie algebra is $`nI`$, and translations give that differential at every point. Thus $`[n]`$ is etale; its image is both open and closed and is nonempty, hence all of the connected $`A_k`$. The leading Hilbert coefficient of $`[n]^*L=L^{n^2}`$ gives its finite degree $`n^{2g}`$, a unit in $`k`$.

The normalized trace for this finite etale map splits the inclusion $`\mathcal O_{A_k}\to[n]_*\mathcal O_{A_k}`$. Projection formula consequently makes

```math
H^i(A_k,L)\longrightarrow H^i(A_k,[n]^*L)
              =H^i(A_k,L^{n^2})
```

injective. The group on the right is zero for every $`i>0`$ once $`n`$ is sufficiently large, by Serre vanishing. Hence all $`H^i(A_k,L)`$ with $`i>0`$ vanish. Also $`\chi(A_k,L)=P(1)=\delta`$, with no restriction that $`1`$ be in the asymptotic range: embed $`A_k`$ by $`L`$, resolve its graded coordinate module by a finite graded free resolution on the ambient projective space, and use $`\chi(\mathcal O_{\mathbb P^d}(t))=\binom{t+d}{d}`$, obtained from its standard affine Cech cover. Additivity of Euler characteristic makes that polynomial equal $`\chi(L^t)`$ for every integer $`t`$ and equal the Hilbert polynomial for large $`t`$. Thus

```math
\dim_k H^0(A_k,L)=\delta.
```

The existing theta coordinates span a subspace of exactly this dimension. Here is a direct independence check, which also prevents all of their reductions from disappearing. Write $`\Lambda\subseteq T`$ for the fixed self-annihilating subgroup, so $`|\Lambda|=\delta`$ and $`|T/\Lambda|=\delta`$. The lifts $`\Phi_s`$ from [§53](#proof-53) (the theta-group lifts and their group law) obey $`\Phi_s\Phi_t=R(s,t)\Phi_{s+t}`$, have commutator $`R(s,t)^2`$, and $`\Phi_lX_0=X_l=X_0`$ for $`l\in\Lambda`$. At least one coordinate is a nonzero section because the coordinates generate $`L`$. Since $`\Phi_sX_0=X_s`$ and each $`\Phi_s`$ is invertible, $`X_0`$ and every $`X_s`$ are nonzero. For coset representatives $`s`$ of $`T/\Lambda`$, the vectors $`X_s`$ have characters

```math
l\longmapsto R(l,s)^2\qquad(l\in\Lambda)
```

under the commuting operators $`\Phi_l`$. The characters are distinct: self-annihilation and the perfect commutator pairing identify the annihilator of $`\Lambda`$ with $`\Lambda`$. This remains true in $`k`$ by [§52](#proof-52) (regular unit factors for the theta translations)'s character sums and invertibility of $`|T|`$. More explicitly, the projector $`|\Lambda|^{-1}\sum_{l\in\Lambda}\lambda(l)^{-1}\Phi_l`$ isolates any given character. Applying those projectors to a relation among the $`X_s`$ makes each coefficient zero. There are $`\delta`$ independent vectors, so they form a basis of $`H^0(A_k,L)`$; every original coordinate lies in their span.

Finally $`H^0(A_k,\mathcal O_{A_k})=k`$. Indeed a proper connected reduced variety over an algebraically closed field has no nonconstant regular functions: a function gives a proper image in the affine line, which is a finite closed set, and connectedness makes it a point. If $`B`$ is any $`k`$-algebra, tensor a finite affine Cech complex for the separated projective $`A_k`$ with $`B`$. Tensoring is exact over the field $`k`$, so taking its degree-zero kernel shows

```math
H^0(A_k\times_k B,\mathcal O)=B,\qquad
H^0(A_k\times_k B,L_B)=H^0(A_k,L)\otimes_k B.
```

The theta coordinate sections therefore span after every such base change. In particular this holds for every Noetherian local $`B`$ and every object that is the pullback of this $`k`$-object: its abelian scheme, line bundle and coordinates are precisely these base changes. This is exactly coordinate rigidity. It applies in particular to every geometric reduction of each model in [§59](#proof-59) (source models and full structure over the existing valuation arcs). Neither the good place nor the arc was needed for this rigidity conclusion.


<a id="proof-61"></a>

### 61. The natural logarithmic obstruction supplied by a first-order deformation

We construct the tangent obstruction whose dimension bound is proved in [§62](#proof-62)–68. Let $`k`$ be algebraically closed at a good centre, $`w=\ker(\rho:\mathcal O_E\to k)`$, and let $`x`$ be a first-order deformation of $`x_0`$ over $`B=k\oplus M^*`$, where $`M^*=\mathrm{Hom}_k(M,k)`$ and the second summand is square zero. Assume the structure homomorphism is the constant lift of $`\rho`$. The good-prime condition gives an integer $`b`$ with $`\rho(\beta-b)=0`$ and a nonzero $`c\in w`$. The signature in [§56](#proof-56) (signature and separation of objects complete the theta family) supplies a split rank-one $`\rho`$-eigenline and hence an additive, natural logarithm $`\omega`$ on infinitesimal points with

```math
\omega(a z)=\rho(a)\omega(z),\qquad
\omega(z)=0\ \Longrightarrow\ (\bar\beta-b)z=0.
```

This logarithm can be read directly in a Lie chart: apply the matrix $`M_{\bar\beta-b}`$ to the infinitesimal coordinate vector, write its image as a multiple of the primitive eigenvector $`X`$, and take that scalar. One coordinate of $`X`$ is a unit, so the scalar is well defined; the first-order group law makes it additive, the eigenline makes it $`\rho`$-semilinear, and its vanishing gives the displayed kernel assertion. This also verifies compatibility with arbitrary changes of the coefficient algebra.

For a local $`k`$-algebra $`C`$, put $`B_C=C\oplus\mathrm{Hom}_k(M,C)`$. A point $`y\in A_{x_0}[w](C)`$ has lifts $`\widetilde y`$ to $`A_x(B_C)`$ locally for the etale topology by smoothness and its square-zero lifting property. Local lifts suffice here: the calculation in the next paragraph shows that the resulting scalar is independent of the lift and hence descends to $`C`$. Equivalently one may use formal smoothness over the affine square-zero extension to choose a global lift. Since $`cy=0`$, the point $`c\widetilde y`$ is infinitesimal for $`B_C\to C`$. Define

```math
f_C(y)=\omega(c\widetilde y)\in\mathrm{Hom}_k(M,C).
```

It is independent of the lift: the difference $`z`$ of two lifts is infinitesimal and $`\omega(cz)=\rho(c)\omega(z)=0`$. The same independence makes the etale-local definition descend if a lift is chosen only locally. It also proves additivity by choosing the sum of two lifts, and $`\mathcal O_E`$-semilinearity by choosing an integral multiple of a lift. For a homomorphism $`\phi:C\to C'`$, the pulled-back lift and naturality of the Lie coordinates give

```math
f_{C'}(\phi_*y)=\phi\circ f_C(y).
```

This constructs the natural obstruction map. [§62](#proof-62) proves its vanishing on tangent points, [§63](#proof-63)–64 bound its independent scalar evaluations on the finite $`w`$-torsion group scheme, and [§65](#proof-65)–67 show that zero evaluations force the constant deformation. [§68](#proof-68) uses these facts to prove the required smoothness criterion.


<a id="proof-62"></a>

### 62. The obstruction vanishes on tangent points

Retain the notation of [§61](#proof-61) (the natural logarithmic obstruction supplied by a first-order deformation) and write $`p=\mathrm{char}k>0`$, as ensured by goodness. We now choose its element $`c`$ somewhat more precisely, without changing any conclusion already obtained there. Since the nonzero prime $`w`$ is invertible in the Dedekind ring $`\mathcal O_E`$, choose $`c\in w\setminus w^2`$. Write $`(c)=wJ`$, where $`J+w=\mathcal O_E`$, and choose $`t\in J`$ with $`t\equiv1\pmod w`$. Then

```math
tw\subset(c),\qquad t(t-1)\in(c),\qquad \rho(c)=0.
```

These choices supply the $`c,t`$ in the good-prime arithmetic used by the source; in particular they are not new premises. The construction and all independence assertions in [§61](#proof-61) (the natural logarithmic obstruction supplied by a first-order deformation) apply to this $`c`$.

Here is a coordinate check of the zero-differential condition. Put $`R=k\oplus M^*`$ and $`C=k[\eta]/(\eta^2)`$, so that $`B_C=R[\eta]/(\eta^2)`$. The signature is available over $`R`$, not only over its residue field. It gives a primitive vector $`X`$ and an $`R`$-linear functional $`\lambda`$ on $`\mathrm{Lie}(A_x/R)`$ characterized by

```math
d[\bar\beta-b](v)=\lambda(v)X,\qquad
\lambda(d[a]v)=\rho(a)\lambda(v).
```

Here $`\rho`$ is regarded as the constant structure homomorphism into $`R`$. To justify these formulas, the signature expresses the matrix of $`d[\bar\beta-b]`$ as the outer product $`X\lambda`$. A unit coordinate of $`X`$ gives uniqueness of $`\lambda`$; commutation of the integral actions and the eigenvector equation $`d[a]X=\rho(a)X`$ give the second formula. The logarithm of [§61](#proof-61) (the natural logarithmic obstruction supplied by a first-order deformation) is this same functional on the square-zero tangent coordinates.

Let $`y\in A_{x_0}[w](C)`$ reduce to zero under $`\eta\mapsto0`$. Choose a lift $`\widetilde y`$ to $`A_x(B_C)`$. Subtract from it the pullback of its value under $`\eta\mapsto0`$. That value reduces to zero over $`k`$, so it is an infinitesimal point $`z`$ over $`R\to k`$. This subtraction does not change $`f_C(y)`$, since $`\omega(cz)=\rho(c)\omega(z)=0`$. The adjusted lift vanishes at $`\eta=0`$, hence is uniquely represented by $`\eta v`$ for a vector $`v\in\mathrm{Lie}(A_x/R)`$. This is the ordinary square-zero description of the kernel of $`A_x(R[\eta])\to A_x(R)`$, which holds for every smooth group scheme. The point $`c\widetilde y`$ also vanishes modulo $`M^*`$, since $`cy=0`$. Its logarithm is therefore the $`M^*\eta`$ component of

```math
\eta\lambda(d[c]v)=\eta\rho(c)\lambda(v)=0.
```

Thus $`f_{k[\eta]}(y)=0`$ for every tangent point at zero. The two square-zero ideals have been kept distinct here: the representation $`\eta v`$ uses reduction in $`\eta`$, whereas $`f_C`$ uses reduction in $`M^*`$. No assertion that a general $`w`$-torsion scheme is etale is used.


<a id="proof-63"></a>

### 63. A finite flat torsion projector and its parameter count

We supply the finite-kernel argument directly, using the $`c,t`$ just chosen. Let $`V\subset\mathbb C`$ be the valuation ring of an arc in [§59](#proof-59) (source models and full structure over the existing valuation arcs) and $`A_V`$ its abelian scheme. If the kernel of $`V\to k`$ is not maximal, first replace $`V`$ by its localization at that kernel; all the sections, line bundles, full structure and their reductions pull back. Its fraction field remains $`\mathbb C`$.

For every nonzero $`d\in\mathcal O_E`$, the morphism $`[d]`$ of $`A_V`$ is finite flat and surjective. Here is the needed justification over this possibly non-Noetherian valuation ring. Choose $`d'\in\mathcal O_E`$ with $`dd'`$ a nonzero integer. The class law gives $`[m]^*L=L^{m^2}`$ on every geometric fibre, so $`[m]`$ has finite fibres: on a positive-dimensional proper fibre the pullback of an ample bundle could not be trivial. Properness then gives finiteness, and its image is a closed subgroup of the same dimension as the connected geometric fibre, hence is that fibre. The equality $`[dd']=[d']\circ[d]`$ shows that $`[d]`$ also has finite fibres and is surjective. For a finite morphism between smooth varieties of equal dimension over a field, flatness follows locally by applying the regular system of parameters of the target to the Cohen--Macaulay local ring of the source; the resulting finite module is free over the regular local target. This proves geometric fibre flatness. Both the source and target abelian schemes are flat and of finite presentation over $`V`$, so the fibrewise flatness criterion proves flatness of $`[d]`$ itself. Its finite flat kernel is consequently finite locally free over $`V`$.

Apply this to $`K=\ker[c]`$. On $`K`$ the endomorphism $`e=[t]`$ is idempotent, since $`t^2-t\in(c)`$. Define $`H=\ker(1-e)`$ and $`H'=\ker e`$ inside $`K`$. On every test scheme the mutually inverse maps are

```math
K\longrightarrow H\times H',\quad z\longmapsto(ez,(1-e)z),
\qquad (u,v)\longmapsto u+v.
```

Thus they are an isomorphism of finite group schemes. In particular the coordinate ring of $`H`$ is a direct summand, as a $`V`$-module, of the coordinate ring of $`K`$: use the projection $`K\to H`$ and its section $`H\to K`$. It is finite projective, hence finite free over the local ring $`V`$. The same holds for $`H'`$. Moreover $`H`$ is exactly $`A_V[w]`$ on every test scheme. Indeed $`wz=0`$ implies $`cz=0`$ and $`tz=z`$; conversely $`z=tz`$ and $`cz=0`$ imply $`az=atz=0`$ for all $`a\in w`$, because $`at\in(c)`$. This proves representability and flatness of the entire $`w`$-torsion scheme without assuming either its flatness or its etaleness.

Put $`F=\mathcal O_E/w`$ and $`q=|F|`$. The generic full structure identifies $`H(\mathbb C)`$ with $`(w^{-1}/\mathcal O_E)^a`$, which has cardinality $`q^a`$. For completeness, this follows from the exact complex uniformization in [§55](#proof-55) (exact complex uniformization for every source): a generic point killed by $`w`$ has period lift in $`w^{-1}`$ times the period lattice, and conversely all these rational period lifts are the full-structure points in [§59](#proof-59) (source models and full structure over the existing valuation arcs). The generic kernel is etale in characteristic zero, so $`H/V`$ has rank $`q^a`$.

Let $`H_k`$ be its special fibre. Its Lie algebra is exactly the rank-one $`\rho`$-eigenline in the signature. That line is killed by every $`a\in w`$. Conversely, if a Lie vector $`v`$ is killed by $`w`$, it is killed by $`\beta-b`$. Write $`u(\beta-b)+v'(\bar\beta-b)=1`$ using their coprimality. Then the Lie vector equals $`v'd[\bar\beta-b](v)`$ and hence lies in that line. Thus the cotangent space of the local Artinian ring $`Q`$ of $`H_k`$ at zero has dimension one. Choose $`T\in\mathfrak m_Q`$ generating $`\mathfrak m_Q/\mathfrak m_Q^2`$. Nakayama gives $`\mathfrak m_Q=(T)`$; repeated division by $`T`$, which terminates by nilpotence, shows that $`k[T]\to Q`$ is surjective. Its kernel is $`(T^N)`$ for some $`N>1`$. Therefore

```math
H_k^0=\mathrm{Spec}k[T]/(T^N).
```

All connected components are translations of this one. The group $`H_k(k)`$ is an $`F`$-vector space; put $`r=\dim_F H_k(k)`$. Since $`H_k`$ has length $`q^a`$, counting its $`q^r`$ components gives

```math
N=q^{a-r},\qquad s:=a-r\ge1.
```

This also supplies the exact reduction-fibre count appearing in the source. A valuation ring with algebraically closed fraction field is henselian: factor a monic polynomial over that field, note that its roots are integral and therefore in the valuation ring, and group the roots by their reductions; distinct groups have unit resultants and give the required lifted coprime factors. Equivalently this is the factorization form of Hensel's property. Finite algebras over a henselian local ring have their special-fibre idempotents lifted uniquely. Apply it to the finite free algebra of $`H`$. Each local special factor of length $`N`$ lifts to a finite free factor of rank $`N`$ and consequently contains exactly $`N`$ generic points. The residue field of this localized valuation ring is algebraically closed as well: lift a monic residue polynomial and reduce one of its integral roots. Base change from that residue field to $`k`$ therefore changes neither the components nor these lengths. Hence reduction of full $`w`$-torsion onto $`H_k(k)`$ is surjective, with every fibre of cardinality $`N=q^s`$; in particular it has nonzero kernel. The kernel is not assumed to vanish on reduction.

Finally, if $`C`$ is a local $`k`$-algebra, $`\pi:C\to k`$ and $`y\in H_k(C)`$, then $`y`$ lies in the connected component of $`\pi(y)`$. Translating this component to zero and using the coordinate $`T`$ above gives one $`\tau\in\ker\pi`$ with

```math
\tau^{q^s}=0,
```

and $`y`$ becomes its constant point after any base change killing $`\tau`$. This is the parameter and counting assertion needed from the construction just specified, now with the exact exponent and an explicit finite flat torsion projector in place of the source's interpolation argument.


<a id="proof-64"></a>

### 64. Semilinear functions with zero differential have dimension at most $`a-1`$

We prove the precise finite-function bound, leaving the separation of deformation directions to the next step. Let $`\mathcal P`$ be the $`k`$-space of regular maps of group schemes $`h:H_k\to\mathbb G_a`$ with $`h(az)=\rho(a)h(z)`$ for all $`a\in\mathcal O_E`$, and with zero differential at zero. The subgroup of $`k`$-points gives a constant group scheme with $`q^r`$ points. Translation by these points gives

```math
H_k\simeq H_k^0\times \underline{H_k(k)}.
```

Every additive $`h`$ is the sum of its restrictions to these two factors. On the second factor its restriction is an $`F`$-linear map $`F^r\to k`$, a space of $`k`$-dimension $`r`$.

On the first factor write $`h(T)=\sum_{i=1}^{N-1}h_iT^i`$. Filter the space of such functions by order of vanishing at zero. Suppose its first nonzero coefficient has index $`i`$. The formal group law has initial term $`T_1+T_2`$, since zero is the identity. In the equation expressing additivity of $`h`$, the degree-$`i`$ part is therefore

```math
h_i\big((T_1+T_2)^i-T_1^i-T_2^i\big)=0.
```

All the intermediate monomials survive in $`k[T_1,T_2]/(T_1^N,T_2^N)`$ because $`i< N`$. Thus all intermediate binomial coefficients vanish in characteristic $`p`$, forcing $`i=p^j`$. One direct verification uses the base-$`p`$ digits: in $`(1+X)^i=\prod_j(1+X^{p^j})^{i_j}`$ the lowest nonzero digit produces a surviving intermediate term unless there is exactly one digit and it equals $`1`$. The action of $`a\in F`$ on the parameter has initial term $`aT`$, by the Lie eigenline. Semilinearity forces $`a^i=a`$ for every $`a\in F`$. For $`i=p^j`$ this says that the $`j`$th power of the $`p`$-Frobenius is the identity on $`F=\mathbb F_{p^f}`$, so $`f\mid j`$ and $`i=q^h`$. This last assertion follows, for example, because the fixed field of that Frobenius power has $`p^{\gcd(f,j)}`$ elements, as seen from the roots of $`X^{p^j}-X`$.

A nonzero graded piece of the vanishing-order filtration has dimension at most one, since its first coefficient determines its class. The only possible leading indices below $`N=q^s`$ are $`1,q,\ldots,q^{s-1}`$. Zero differential excludes index $`1`$. Therefore the connected contribution has dimension at most $`s-1`$, and

```math
\dim_k\mathcal P\le r+s-1=a-1.
```

Apply this to the natural family $`f_C`$ from [§61](#proof-61) (the natural logarithmic obstruction supplied by a first-order deformation)--[§62](#proof-62) (the obstruction vanishes on tangent points). For $`m\in M`$, evaluation $`f_C(-)(m)`$ is represented by an element of $`\mathcal P`$. Indeed evaluate it at the universal point in each finite local coordinate ring of a component of $`H_k`$. Naturality identifies its value at every point factoring through that component with pullback of this regular function. Additivity and semilinearity can be tested on finite local factors of the coordinate rings of $`H_k\times H_k`$ and $`H_k`$; hence they give actual identities of regular functions. [§62](#proof-62) (the obstruction vanishes on tangent points) gives the required zero differential. We consequently have a linear map

```math
M\longrightarrow\mathcal P,\qquad m\longmapsto\big(y\longmapsto f_C(y)(m)\big),
```

into a space of dimension at most $`a-1`$. Its kernel consists exactly of directions annihilated by every scalar evaluation over finite local $`k`$-algebras: the universal component rings just used are themselves finite and local. [§65](#proof-65)–[§67](#proof-67) prove that zero obstruction forces the corresponding deformation to be constant. Combining that injectivity with this parameter count gives $`\dim_k M\le a-1`$.


<a id="proof-65"></a>

### 65. Drinfeld lifting and the first division from zero obstruction

We now prove the missing injectivity. Fix $`m\in M`$ killed by all the scalar evaluations in [§64](#proof-64) (semilinear functions with zero differential have dimension at most $`a-1`$). Pull the deformation back by evaluation on $`m`$ to $`R=k[\varepsilon]/(\varepsilon^2)`$. Write $`A`$ for the resulting deformation and $`A^c=A_{x_0}\times_kR`$ for the constant one, and put

```math
e=\beta-b,\qquad d=\bar\beta-b.
```

All comparisons in what follows are between these actual pullbacks, with their common reduction $`A_0=A_{x_0}`$.

First, on every $`R`$-algebra $`C`$, an infinitesimal point of $`A`$ over $`C\to C/\varepsilon C`$ is killed by $`p`$ and by $`da`$ for every $`a\in w`$. The first assertion is the additive square-zero tangent description in characteristic $`p`$. For the second apply the logarithm: $`\omega(az)=\rho(a)\omega(z)=0`$, hence $`daz=0`$. In particular $`dc`$ kills these infinitesimal points.

We construct a homomorphism

```math
G:A^c\longrightarrow A
```

reducing to $`[dc]`$. For a $`C`$-point $`y`$ of $`A^c`$, smoothness of $`A`$ lifts its reduction to a point $`y'`$ of $`A`$, locally in the etale topology on $`\mathrm{Spec}C`$. Put $`G(y)=dc\,y'`$. Two lifts differ by an infinitesimal point, killed by $`dc`$; hence this definition is independent of the lift and descends. It is natural, additive and $`\mathcal O_E`$-linear, since the corresponding assertions can be checked after choosing lifts. These natural transformations are morphisms of the represented functors. This is the Drinfeld lift in the present situation, with its full pointwise formula proved rather than assumed.

We claim that $`G`$ kills $`\ker[c]`$ in the constant source. It is enough to check the universal points over the finite local factors of the coordinate ring of that kernel; these are finite local $`R`$-algebras and also finite local $`k`$-algebras. Let $`y`$ be such a point over $`C`$. Then $`ty\in A_0[w](C)`$ by $`tw\subset(c)`$. Choose a lift $`Y`$ of the point $`y\in A_0(C)`$ over

```math
B_C=C\oplus\mathrm{Hom}_k(M,C).
```

There is a ring homomorphism $`B_C\to C`$ given by $`(z,\alpha)\mapsto z+\varepsilon_C\alpha(m)`$, where $`\varepsilon_C`$ is the image of $`\varepsilon`$ in $`C`$. It pulls the large deformation back to $`A_C`$; let $`y'`$ denote the image of $`Y`$. It agrees with $`y`$ modulo $`\varepsilon_C`$. The zero-obstruction hypothesis, applied to $`ty`$ and the lift $`tY`$, gives after this specialization

```math
\omega(cty')=0.
```

The point $`cy'`$ is infinitesimal because $`cy=0`$. Since $`\rho(t)=1`$, logarithmic semilinearity gives $`\omega(cty')=\omega(cy')`$. Consequently $`dcy'=0`$. The pointwise formula for the Drinfeld lift says $`G(y)=dcy'`$, proving the claim. This argument uses zero obstruction over finite local algebras exactly as in [§64](#proof-64) (semilinear functions with zero differential have dimension at most $`a-1`$).

The isogeny $`[c]:A^c\to A^c`$ is finite flat and surjective, by the fibrewise argument in [§63](#proof-63) (a finite flat torsion projector and its parameter count) (now over $`R`$). Its relation scheme is $`A^c\times\ker[c]`$, with the two maps given by $`(y,h)\mapsto y`$ and $`(y,h)\mapsto y+h`$. Since $`G`$ kills this kernel, it agrees on the two maps. Descent of morphisms for this faithfully flat cover gives a unique additive morphism

```math
F:A^c\longrightarrow A,\qquad F\circ[c]=G.
```

On reduction, cancellation of the surjective $`[c]`$ gives $`F_0=[d]`$. Thus zero obstruction has supplied an actual lift of $`[d]`$.


<a id="proof-66"></a>

### 66. Pairing preservation and removal of the second scalar

We record the rigidity and line-bundle arguments needed for the second division. Any homomorphism between abelian schemes over $`R`$ that reduces to zero is zero. Indeed its values lie in the square-zero infinitesimal kernel and are killed by $`p`$; precomposition by the finite flat surjective $`[p]`$ is therefore zero, and faithful-flat cancellation gives the assertion. In particular every lift of a scalar endomorphism of $`A_0`$ is $`\mathcal O_E`$-linear: its commutator with any integral endomorphism reduces to zero. This applies to $`F`$ and to the lifts constructed below.

If $`U:A^c\to A'`$ is any homomorphism of deformations with $`U_0=[a]`$, then its polarization pairing satisfies

```math
\langle Uy,Uz\rangle_{L'}=\langle ay,az\rangle_{L^c}.
```

Here is a proof in the constant source that does not assume a comparison theorem for lifted isogenies. The bundle

```math
P=U^*L'\otimes([a]^*L^c)^{-1}
```

reduces to the trivial bundle on $`A_0`$. By the exact sequence of units $`1+\varepsilon\mathcal O\to\mathcal O_R^\times\to\mathcal O_k^\times`$, its class lies in $`H^1(A_0,\mathcal O_{A_0})\varepsilon`$; the same calculation after a base change $`R\to C`$ uses $`H^1(A_0,\mathcal O_{A_0})\otimes_k\varepsilon C`$. This follows directly by writing transition functions $`1+u_{ij}`$ with $`u_{ij}\in\varepsilon\mathcal O`$ on an affine Cech cover; products of two $`u_{ij}`$ vanish. The translation action on $`H^1(A_0,\mathcal O_{A_0})`$ is trivial. Indeed universal translation induces an algebraic action of the proper connected variety $`A_0`$ on this finite-dimensional cohomology space. Its matrix entries are regular functions on $`A_0`$ (compute cohomology after base change using a finite affine Cech complex), so are constant; at zero the matrix is the identity. This argument gives the identity after every coefficient base change as well. Thus $`P_C`$ is translation invariant for every $`C`$. Pulling its translation identity back by arbitrary points shows that its normalized pairing is zero. The displayed equality follows by additivity of pairings in the line-bundle class. This supplies the pairing assertion actually used here, with a constant source.

We also need that a $`p`$-torsion point in the polarization radical of the constant object is zero, including over every finite local $`R`$-algebra $`C`$. To see this from the already constructed theta structure, let $`v`$ be in that radical. The identity $`t_v^*L^c\simeq L^c`$ gives a lift $`\Psi`$ of translation to sections; the base is local, so a line bundle from the base causes no ambiguity. By [§60](#proof-60) (geometric fibres are rigid, including after every local base change) the section module is free of rank $`\delta=\sqrt{|T|}`$, with the theta basis, and global functions are $`C`$. For every theta-translation lift $`U_s`$, the commutator with $`\Psi`$ is a scalar $`a_s\in C^\times`$, because the underlying translations commute. Taking determinants gives $`a_s^\delta=1`$. Hence $`\Psi^\delta`$ commutes with every $`U_s`$. Their centralizer consists of scalars: the character projectors of [§60](#proof-60) (geometric fibres are rigid, including after every local base change) first force a commuting endomorphism to be diagonal in the theta basis, and the transitive shift operators force all diagonal entries to agree. The projectors work over $`C`$, since their denominators are units and the character identities hold over the constant object. Thus translation by $`\delta v`$ is projectively the identity. The projective embedding by the coordinates makes $`\delta v=0`$. Goodness makes $`\delta`$ prime to $`p`$, so $`pv=0`$ implies $`v=0`$ by an integral Bezout identity. This proves the required radical assertion without an assumption that special-fibre torsion is reduced.

The morphism $`F`$ of [§65](#proof-65) (Drinfeld lifting and the first division from zero obstruction) is an isogeny. It is proper, its reduction $`[d]`$ is finite and surjective, and nilpotent thickening does not change the underlying topological spaces. Thus it is quasi-finite and hence finite, and is surjective. The fibrewise flatness criterion, applied over $`R`$ with flat source and target and finite flat reduction, proves that $`F`$ is flat. Let $`K=\ker F`$.

Every point of $`K`$ is killed by $`d^2`$. Here is the relevant square-zero calculation, which also proves the needed division-of-lifts assertion in this case. Since $`F`$ is $`\mathcal O_E`$-linear, $`[d]`$ acts on $`K`$; write $`S`$ for its finite free coordinate algebra, $`\gamma:S\to S`$ for this action, and $`o:S\to R\to S`$ for the zero-section action. The reduction of $`[d]`$ on $`K`$ is zero because $`F_0=[d]`$. Therefore $`\gamma(s)-o(s)\in\varepsilon S`$. Also $`\gamma o=o\gamma=o`$. Write $`\gamma(s)=o(s)+\varepsilon u`$. Then

```math
\gamma^2(s)=o(s)+\varepsilon\gamma(u),\qquad
 o(s)=o\gamma(s)=o(s)+\varepsilon o(u).
```

Since $`\gamma(u)-o(u)\in\varepsilon S`$, these equalities give $`\gamma^2(s)=o(s)`$. Thus $`[d]^2`$ is the zero morphism on $`K`$.

Let $`y`$ be its universal point over a finite local factor $`C`$ of $`S`$. Reduction of $`Fy=0`$ gives $`dy\equiv0\pmod\varepsilon`$, so $`pdy=0`$. Pairing preservation gives

```math
\langle dy,dz\rangle_{L^c}=0
```

for every $`z`$, universally over all further bases. The adjoint class law for $`d=\bar\beta-b`$ rewrites this as $`\langle edy,z\rangle_{L^c}=0`$. The point $`edy`$ is killed by $`p`$, so the radical assertion just proved gives $`edy=0`$. We already have $`d^2y=0`$. Since $`(e,d)=1`$, a Bezout identity gives $`dy=0`$. This holds on every local factor, so $`[d]`$ kills $`K`$ as a group scheme.

Descent along the finite flat surjective $`F`$ therefore factors $`[d]:A^c\to A^c`$ as

```math
A^c\xrightarrow{F}A\xrightarrow{J}A^c.
```

Canceling $`[d]`$ on reduction gives $`J_0=1`$. The same finiteness and flatness argument shows that $`J`$ is finite flat; its rank is $`1`$ since this is its special-fibre rank. A finite locally free algebra of rank one with its unit is the base algebra, so $`J`$ is an isomorphism. Put $`\mu=J^{-1}:A^c\to A`$. It reduces to the identity, is $`\mathcal O_E`$-linear by homomorphism rigidity, and preserves the pairing by the constant-source line-bundle argument above.


<a id="proof-67"></a>

### 67. Matching the marking and recovering the constant theta point

For a level element $`l`$, put $`v_l=\mu(P_l^c)-P_l`$ on $`A`$. Its reduction is zero. Hence it is infinitesimal, and the beginning of [§65](#proof-65) (Drinfeld lifting and the first division from zero obstruction) proves that the ideal $`w(p,d)`$ kills it. It is also killed by the level element $`\mathfrak n`$, because both level sections are. The good-prime condition is exactly

```math
(\mathfrak n)+w(p,d)=\mathcal O_E.
```

An expression of $`1`$ in this sum gives $`v_l=0`$. Thus $`\mu`$ respects every level point; no assumption that the level integer itself is prime to $`p`$ has been substituted for this ideal condition.

We spell out how the theta coordinates now recover the same base point. The diagonal class law $`y^*[L]=\langle\beta y,y\rangle+0^*[L]`$, the $`\mathcal O_E`$-linearity of $`\mu`$ and pairing preservation imply

```math
[\mu^*L]=[L^c].
```

The zero-fibre terms are pulled back from the local base and have trivial Picard class. Choose a line-bundle isomorphism, giving an isomorphism $`T`$ from the target sections to the constant section module. The latter is free with the theta basis by [§60](#proof-60) (geometric fibres are rigid, including after every local base change). The former is free of the same rank: $`H^1(A_0,L_0)=0`$ by [§60](#proof-60) (geometric fibres are rigid, including after every local base change), so the square-zero cohomology sequence lifts a basis, and the reduced theta basis lifts to a basis by Nakayama. This also follows from the chosen line-bundle isomorphism.

For clarity, the uniqueness of these symmetric theta coordinates can be checked with the actual lifts. Write $`U_s`$ and $`U'_s`$ for their theta-translation operators. They have the same factors $`R(s,t)`$ after the present pullbacks: these are bicharacters of the fixed group $`T`$, whose values have order dividing $`|T|`$, and a root of unity of that invertible order has a unique lift through a square-zero ideal (expand $`(z+u)^{|T|}`$). The isomorphism $`\mu`$ respects the marked translation points, so

```math
TU'_s=b_sU_sT\qquad(b_s\in R^\times).
```

The product laws imply $`b_{s+t}=b_sb_t`$. The same comparison for inversion gives a scalar multiple of the inversion lift. Conjugating the preceding equation by inversion on both sides gives $`b_{-s}=b_s`$, while the character law gives $`b_{-s}=b_s^{-1}`$. Thus $`b_s^2=1`$. Since $`T`$ has odd order, $`b_s^{|T|}=1`$ as well, and therefore $`b_s=1`$. The image under $`T`$ of the target zero-coordinate section is fixed by every $`U_l`$, $`l\in\Lambda`$. The character projectors show that their common fixed module is the rank-one module generated by $`X_0`$. It follows that $`T(X'_0)=uX_0`$; the scalar $`u`$ is a unit since reduction is nonzero and $`T`$ is an isomorphism. Applying the translation operators yields

```math
T(X'_s)=uX_s\qquad(s\in T).
```

This proves equality of the projective coordinate maps. Evaluating at all the marked level sections, which $`\mu`$ respects, gives equality in every projective factor of $`P_A`$. The closed embedding $`S\hookrightarrow P_A`$ then identifies the deformed base point with the constant one. Thus zero obstruction for $`m`$ forces its first-order deformation to be constant.

For a deformation satisfying the separation condition in the tangent-bound statement, this last equality implies $`m=0`$. Consequently the map $`M\to\mathcal P`$ of [§64](#proof-64) (semilinear functions with zero differential have dimension at most $`a-1`$) is injective, and its proved dimension bound gives

```math
\dim_k M\le a-1.
```

This completes the entire upper tangent bound over each good-centre geometric field, including vanishing on tangent points, the finite-kernel parameter and count, both scalar divisions, marking compatibility and the zero-obstruction implication.


<a id="proof-68"></a>

### 68. Smoothness of the base from flatness, immersion and the tangent bound

We finish base smoothness using the flatness already proved for $`S/A`$ in [§24](#proof-24) (the projective flat closure of the theta-null data); this avoids needing the more general normal-base criterion in the construction just specified. Put $`d_0=a-1`$. First every irreducible component of the generic fibre of $`S/A`$ has dimension at least $`d_0`$. Indeed the finitely many points $`\eta_j`$ of [§48](#proof-48) (a finite dense family of analytic source points) have dense union. Their closures have as maximal members exactly the irreducible components of $`S`$. The closure of each $`\eta_j`$ contains its entire source ball, by the polynomial identity argument in that step. After base change to $`\mathbb C`$, its generic fibre therefore contains the image of that ball. The immersion in [§58](#proof-58) (immersion of each analytic source map) makes this image locally a complex submanifold of dimension $`d_0`$; the dimension of an algebraic variety containing such an image is at least $`d_0`$. One may check this last assertion by taking $`d_0`$ ambient coordinate functions with independent derivatives and applying the holomorphic inverse function theorem to their restrictions. Hence the generic dimension of every component of $`S`$ is at least $`d_0`$.

Let $`s`$ be a closed point of a fibre over a nonzero maximal ideal $`\mathfrak q`$ of $`A`$. [§49](#proof-49) (constructing a real-valued valuation arc with its centre) gives an actual-source arc through $`s`$. Its residue field $`k`$ is algebraically closed, and [§59](#proof-59) (source models and full structure over the existing valuation arcs) and [§60](#proof-60) (geometric fibres are rigid, including after every local base change) give its full structure and rigidity. The prime is good by [§9](#proof-9) (arithmetic PEL data, including the finite cut degree). Apply the tangent bound of [§67](#proof-67) (matching the marking and recovering the constant theta point) to the universal relative first-order point at $`s`$ over $`k`$. Concretely its vector space $`M`$ is the dual of $`\Omega_{S/A}\otimes k`$, and the universal derivation defines the map from $`\mathrm{Spec}(k\oplus M^*)`$; a direction gives the constant map only when its tangent vector is zero. The base structure homomorphism is constant because these are relative derivations. Thus

```math
\dim_k T_{S_{\mathfrak q},s}\le d_0.
```

The same bound holds after passing to an algebraic closure of $`\kappa(s)`$, since the tangent-space dimension is unchanged by a field extension.

The geometric fibre has local dimension at least $`d_0`$ at such a point. Here the needed commutative-algebra input has particularly simple hypotheses: $`A_{\mathfrak q}`$ is a localization of the ring of integers of a number field, hence an excellent [discrete valuation ring](../library/stacks_etale_descent_specialization/definitions/lib_stacks_discrete_valuation_ring.md); $`S`$ is flat and of finite type over it. For any irreducible component $`Y`$ of $`S`$ through $`s`$, its generic dimension $`d_Y`$ is at least $`d_0`$. Every irreducible component of its special fibre has dimension $`d_Y`$. This is the dimension formula for a finite-type domain over an excellent [discrete valuation ring](../library/stacks_etale_descent_specialization/definitions/lib_stacks_discrete_valuation_ring.md): the uniformizer is nonzero, a minimal prime over it has height one by the principal ideal theorem, and catenarity and the transcendence-degree dimension formula give dimension $`d_Y`$ for its quotient. Passing to the algebraic closure of the finite residue field preserves that dimension. At a closed point of the special fibre its local dimension is the dimension of a component through it, so is at least $`d_0`$. This use of the dimension formula concerns the already flat actual base, and does not assume smoothness or equidimensionality of it.

Embedding dimension is at least local dimension for any Noetherian local ring. Combining the preceding two bounds shows that the geometric-fibre local ring is regular of dimension exactly $`d_0`$. Thus $`S/A`$ is smooth at every closed point of every nonzero closed fibre: it is flat and of finite presentation, and geometric regularity of the fibre is the fibre criterion for smoothness. Equivalently, over the perfect residue field a regular local ring of a finite-type fibre is geometrically regular; the same conclusion follows from the geometric local rings just used.

Finally this proves smoothness everywhere, including the generic fibre. The nonsmooth locus is closed because the morphism is of finite presentation, and its image in $`\mathrm{Spec}A`$ is closed because $`S/A`$ is proper. If it were nonempty, its closed image would contain a nonzero maximal ideal: $`A`$ is a nonfield Dedekind localization by [§50](#proof-50) (good specializations discharge the two global hypotheses), and a closed set containing the generic point is the whole base. Its fibre there, being a nonempty closed subset of a finite-type scheme over a finite field, would have a closed point, contrary to the previous paragraph. The same argument applied to the closed-and-open union of components of a smooth morphism on which the relative dimension differs from $`d_0`$ shows that the relative dimension is everywhere $`d_0`$; or use local constancy of smooth relative dimension and properness on each such component.

Therefore the constructed base $`S`$ is projective and smooth over $`A`$ of relative dimension $`a-1`$. Together with [§46](#proof-46) (holomorphic theta-null coordinates from a Gaussian series), [§48](#proof-48) (a finite dense family of analytic source points), [§55](#proof-55) (exact complex uniformization for every source), [§57](#proof-57) (joint holomorphicity of the source uniformizations) and [§58](#proof-58) (immersion of each analytic source map) this completes the universal-family obligations, including the dense actual source objects and their immersive holomorphic models. It does not construct the further tower of marked level covers or the cohomological Galois representation.


<a id="proof-69"></a>

### 69. Fibre powers, marked points and their equality criterion

Write $`\mathcal A\to S`$ for the abelian scheme already constructed, $`g=a[E^+:\mathbb Q]`$ for its relative dimension, and $`\mathfrak n`$ for its original nonzero neat level. For a nonzero $`m\in\mathcal O_E`$, put

```math
T_m=\{t\in(\mathbb A_{E,f}/\widehat{\mathcal O}_E)^a:mt=0,\ t\ne0\},
\qquad Y_{m,\nu}=\mathcal A^{T_m\sqcup\{1,\ldots,\nu\}}_S.
```

The set $`T_m`$ is finite. Multiplication by $`m`$ identifies its version including zero with $`(m^{-1}\widehat{\mathcal O}_E/\widehat{\mathcal O}_E)^a`$, whose factors are zero away from the finitely many primes dividing $`m`$, and finite at those primes. At $`m=1`$ it is empty, so $`Z_\nu=Y_{1,\nu}=\mathcal A_S^\nu`$. Empty fibre powers mean $`S`$. Every $`Y_{m,\nu}`$ is projective and smooth over $`S`$, of relative dimension $`(|T_m|+\nu)g`$: take products of the projective embeddings, use the Segre embedding, and use stability of smooth morphisms and their dimensions under base change and composition. In particular

```math
Z_\nu/A\text{ is smooth and projective of relative dimension }
 d=a-1+\nu g.
```

For an actual source datum $`b=(x,\lambda,P_1,\ldots,P_\nu)`$, with reflection $`\lambda`$ and vectors in its real period space, the exact model from [§55](#proof-55) (exact complex uniformization for every source) gives the complex point

```math
c_m(b)=\bigl(q(b),\ (\tau_x(t))_{t\in T_m},\ (\pi_x(P_i))_{1\le i\le\nu}\bigr)\in Y_{m,\nu}(\mathbb C).
```

Here $`q(b)`$ forgets the $`P_i`$, $`\tau_x`$ is the model's full labelled adelic torsion map, and $`\pi_x`$ is its uniformization. These are points over the fixed embedding $`A\to\mathbb C`$. The fibre-product universal property says that two such points are equal precisely when their base points and every displayed abelian coordinate agree. The definition is independent of which model for the same source is used: [§47](#proof-47) (level invariance and finitely many connected source domains)'s gauge comparison fixes all the labelled torsion classes, and identifies the projective theta maps at every argument; the common scalar and common exponential disappear in projective space.

We prove the exact criterion, for actual source data $`b,b'`$,

<a id="eq-p69.10"></a>

```math
c_m(b)=c_m(b')\quad\Longleftrightarrow\quad
\exists z\in\mathrm{GL}_a(E):\quad
k=x'^{-1}zx\in K(\mathfrak n)\cap K(m),\quad
z\lambda z^{-1}=\lambda',\quad
zP_i-P'_i\in\Lambda_{x'}\ (1\le i\le\nu). \qquad\text{(p69.10)}
```

The conjugacy here uses the distinguished complex embedding, and $`\Lambda_x=E^a\cap x\widehat{\mathcal O}_E^a`$ is embedded in the real period space. For the reverse direction use the full calculation in [§47](#proof-47) (level invariance and finitely many connected source domains) with this $`k`$: it identifies the base theta-null points, the two uniformizations, and the projective theta maps at all arguments. Its integral unit-multiplier calculation is applicable because $`k\in K(\mathfrak n)`$. The condition $`k\in K(m)`$ means $`(k-1)m^{-1}\widehat{\mathcal O}_E^a\subset\widehat{\mathcal O}_E^a`$, so it fixes every $`m`$-torsion label. The last condition of [(p69.10)](#eq-p69.10) identifies the $`P_i`$-coordinates. Thus all coordinates in the fibre product agree. This direction uses the explicit theta gauge computation; it does not assume a moduli property for $`S`$.

Conversely equality in the fibre power first gives $`q(b)=q(b')`$. Both exact uniformizations now have the same target abelian variety, with the same integral action, line bundle and original labelled level points. The identity of that target lifts to a complex-linear isomorphism $`F:V_x\to V_{x'}`$ carrying its period lattice onto the other period lattice. To check the lifting assertion, lift the map from the simply connected vector space $`V_x`$ through the covering $`V_{x'}\to V_{x'}/L_{x'}`$ with value zero at zero. Its additive defect has values in the discrete lattice, hence is constant and zero. The same argument applied to its differential shows that the lift is linear. Integral-action compatibility follows by uniqueness of the lift. On the rational spans of the lattices it is therefore $`E`$-linear. These rational spans identify with $`E^a`$, since the full lattices $`\Lambda_x,\Lambda_{x'}`$ span $`E^a`$ over $`\mathbb Q`$. Consequently $`F`$ is the real extension of a unique $`z\in\mathrm{GL}_a(E)`$. Commutation with the complex structures gives the reflection equation in [(p69.10)](#eq-p69.10).

The lattice equality gives both integrality of $`k=x'^{-1}zx`$ and of its inverse. More explicitly it gives this on $`E^a`$; completing the lattices at each finite prime gives $`k\widehat{\mathcal O}_E^a=\widehat{\mathcal O}_E^a`$. Equality of the line-bundle classes gives equality of the alternating Riemann forms. Their trace descriptions and nondegeneracy of the trace pairing give $`z^*\beta'z=\beta`$. One may test each matrix entry by varying one rational coordinate through $`E`$ in the two slots. Comparing the two frame equations then gives $`k^*k`$ equal to a scalar unit finite idele of $`\mathbb Q`$; thus $`k\in GU\cap\mathrm{GL}_a(\widehat{\mathcal O}_E)`$. The torsion formula for $`z`$ is

<a id="eq-p69.11"></a>

```math
\tau_x([v])=\tau_{x'}([kv]). \qquad\text{(p69.11)}
```

For rational vectors this is the identity of their two exponential maps. Rational vectors are dense in the finite adeles, while both maps to the adelic torsion module are locally constant, proving [(p69.11)](#eq-p69.11) for every finite adelic vector. Equality of the original $`\mathfrak n`$-level markings and injectivity of $`\tau_{x'}`$ imply that $`k-1`$ is divisible by $`\mathfrak n`$: test [(p69.11)](#eq-p69.11) on the classes of $`\mathfrak n^{-1}e_j`$ times arbitrary integral adelic coefficients. This proves $`k\in K(\mathfrak n)`$. Equality of the additional $`T_m`$-coordinates similarly proves $`k\in K(m)`$, using $`m^{-1}e_j`$ and the same test. The zero torsion class needs no additional coordinate because both maps are additive. Finally equality of the $`\nu`$ free coordinates says exactly $`zP_i-P'_i\in\Lambda_{x'}`$, by the exact kernel in [§55](#proof-55) (exact complex uniformization for every source). This proves [(p69.10)](#eq-p69.10), including both directions.

Neatness has the following precise consequence. If $`z`$ in [(p69.10)](#eq-p69.10) is an automorphism of the datum after forgetting the $`P_i`$, then $`z=1`$: its frame is signed, it preserves the reflection, and $`x^{-1}zx\in K(\mathfrak n)`$, which are exactly the neatness hypotheses established for this level in [§9](#proof-9) (arithmetic PEL data, including the finite cut degree). Thus whenever a level isomorphism between two fixed data exists, it is unique, by applying this assertion to the quotient of two of them. [§73](#proof-73) proves that every complex point of the relevant closure is an actual datum, allowing this uniqueness assertion to be applied there.

The points $`c_1(b)`$ are dense in $`Z_\nu`$. If a nonempty open subset of $`Z_\nu`$ is given, its image in $`S`$ is open since $`Z_\nu\to S`$ is smooth. Some actual source base point lies in this image by [§48](#proof-48) (a finite dense family of analytic source points). In that fibre the exact uniformization is surjective, and arbitrary choices of the $`P_i`$ realize every complex point. A nonempty open of that complex fibre has a complex point, proving the density assertion. The endomorphism $`m_\alpha`$ that acts by $`[\alpha_i]`$ in the $`i`$th free factor is defined over $`A`$ for every $`\alpha\in\mathcal O_E^\nu`$, and

<a id="eq-p69.12"></a>

```math
c_1(b\cdot g)\,m_\alpha=c_1(b\cdot(g,\alpha)). \qquad\text{(p69.12)}
```

This is integral-action equivariance of the exact model, factor by factor. It holds for arbitrary similitude translates that enlarge the lattice, as their models are also actual sources.


<a id="proof-70"></a>

### 70. Reduced projective graph closures, their analytic charts and arcs

For a finite list $`\gamma=((m_j,g_j))_{j\in J}`$, with $`m_j\ne0`$ and $`g_j\in GU^+`$, form over $`A`$ the finite product of the $`Y_{m_j,\nu}`$ and its reduced closed subscheme

```math
C_\gamma=\overline{\{(c_{m_j}(b\cdot g_j))_{j\in J}:b\text{ an actual datum}\}}^{\,\mathrm{red}}.
```

Concretely its ideal sheaf is the intersection of the kernels of evaluation at these complex points on affine charts. It is reduced, projective and of finite type over $`A`$, with the displayed separating dense family $`p_\gamma(b)`$. The coordinate projections will be denoted $`v_j`$. A morphism from a reduced source scheme with a separating dense family factors through $`C_\gamma`$ whenever its coordinate values on that family are the displayed tuples: pullback of every defining equation vanishes at the separating family, hence vanishes. This proves the lifting principle needed below for the particular coordinate-permutation maps and projections; it is not an assumption about arbitrary set maps between point families.

There is a nonzero principal level $`h`$ such that

<a id="eq-p70.13"></a>

```math
g_j^{-1}K(h)g_j\subset K(\mathfrak n)\cap K(m_j)\quad(j\in J).
 \qquad\text{(p70.13)}
```

Indeed conjugation is continuous, each target principal congruence subgroup is open, and principal levels form a neighbourhood basis at the identity inside the integral adelic matrices. Intersect the finitely many inverse neighbourhoods and take a nonzero level inside it; multiply its generator by $`\mathfrak n`$ if needed. The same inclusion for the two extra pairs $`(1,1),(h,1)`$ then holds as well. For the self-pair it is $`K(h)\subset K(\mathfrak n)\cap K(h)`$. These levels have finite index in $`K(\mathfrak n)`$, because reduction modulo a nonzero integral ideal has finite image.

If $`b`$ and $`b'`$ are level-isomorphic at $`K(h)`$, then their translates by $`g_j`$ satisfy [(p69.10)](#eq-p69.10) at $`K(\mathfrak n)\cap K(m_j)`$. Their vector differences remain in the translated period lattice: $`g_j^{-1}`$ is integral by the definition of $`GU^+`$, so $`\Lambda_{x'}\subset\Lambda_{x'g_j}`$. Hence

<a id="eq-p70.14"></a>

```math
p_\gamma(b)=p_\gamma(b'). \qquad\text{(p70.14)}
```

This checks the lattice direction, which is essential for Hecke translates. In particular the finite-frame and connected-ball argument of [§47](#proof-47) (level invariance and finitely many connected source domains) applies to $`C_\gamma`$ at level $`h`$, now with the $`\nu`$ free complex vectors as well. It supplies finitely many connected domains $`U_j\times V^\nu`$ whose images cover its actual datum family.

Each such domain maps holomorphically into $`C_\gamma`$: composing with every projective coordinate factor gives the jointly holomorphic uniformizations of [§57](#proof-57) (joint holomorphicity of the source uniformizations) for the Hecke-translated family. The product map is holomorphic, and factors through the closed complex subspace $`C_\gamma`$. The map to $`Y_{m,\nu}`$ attached to any single source family is an immersion. Indeed its composite with the base map has injective differential in the ball variables by [§58](#proof-58) (immersion of each analytic source map). A tangent vector in its kernel therefore has zero ball component. The remaining differential is the product of the exponential-map differentials in the free vector slots, each injective by [§55](#proof-55) (exact complex uniformization for every source). Thus every free vector component is zero. The labelled torsion slots do not need independent parameters. This proves immersion of the marked datum chart, without claiming that its image is open in an arbitrary graph closure.

The generic-source and valuation-arc constructions of [§48](#proof-48) (a finite dense family of analytic source points)--[§49](#proof-49) (constructing a real-valued valuation arc with its centre) apply to these finite domains with exactly the same countability hypotheses: $`A`$ is countable and the ambient projective space has finitely many coordinates. The identity theorem and Baire choose one actual source point in each domain whose closure contains the whole domain image. Their finitely many closures cover $`C_\gamma`$ by [(p70.14)](#eq-p70.14). The local-domain, height-one blowup and Archimedean coarsening argument in [§49](#proof-49) (constructing a real-valued valuation arc with its centre) therefore supplies, through every point of $`C_\gamma`$, a real-valued valuation subring of $`\mathbb C`$ with generic point an actual datum tuple. All coordinate projections are along the same arc. Projectivity of the abelian scheme and separatedness imply that its projected torsion and vector sections agree with the extensions from their generic sections. The base-model extension of [§59](#proof-59) (source models and full structure over the existing valuation arcs) consequently identifies each projected arc with the model of its prescribed original source and its prescribed markings. This is the simultaneous arc assertion needed later. It does not identify an arbitrary complex specialization with an original source over the same coefficient embedding.


<a id="proof-71"></a>

### 71. The normal-core tower, deck maps and Hecke transitions

Put $`K=K(\mathfrak n)`$. Index the tower by finite sets $`I`$ of pairs $`(m,g)`$ as above. Choose $`M_I\ne0`$ satisfying [(p70.13)](#eq-p70.13) for $`I\cup\{(1,1),(M_I,1)\}`$. Set

```math
H_I=K\cap K(M_I),\qquad N_I=\bigcap_{k\in K}kH_Ik^{-1},\qquad \Delta_I=K/N_I.
```

These quotient groups are finite: $`H_I`$ has finite index by finite reduction, the core is the kernel of the action on its finitely many cosets, and therefore has finite index as well. Choose representatives $`r(\delta)\in K`$. Define $`W_I`$ to be the preceding reduced graph closure with coordinates

<a id="eq-p71.15"></a>

```math
c_m\bigl(b\cdot(r(\delta)g)\bigr),\qquad
\delta\in\Delta_I,\quad (m,g)\in I\cup\{(1,1),(M_I,1)\}. \qquad\text{(p71.15)}
```

The element $`r(\delta)g`$ belongs to $`GU^+`$ because $`r(\delta)`$ and its inverse are integral. Changing the representative changes the datum by a level isomorphism in the required coordinate group: a representative error belongs to $`N_I`$, every conjugate of which is in $`K(M_I)`$, and [(p70.13)](#eq-p70.13) applies. Thus all expressions in [(p71.15)](#eq-p71.15) are independent of that choice as complex points. They define reduced projective $`A`$-schemes and a separating family $`p_I(b)`$.

Every $`\kappa\in K`$ gives an automorphism $`D_\kappa`$ of $`W_I`$ with

<a id="eq-p71.16"></a>

```math
p_I(b)D_\kappa=p_I(b\cdot\kappa^{-1}). \qquad\text{(p71.16)}
```

It is obtained by permuting the coordinate $`\delta`$ to $`[\kappa^{-1}]\delta`$. After changing representatives the coordinate identities are those just checked; hence the product-coordinate permutation carries the dense tuples into the same reduced closed subscheme. Its inverse is the permutation for $`\kappa^{-1}`$, so it is an automorphism. The product law follows by evaluating [(p71.16)](#eq-p71.16) on the separating family. If $`\kappa\in N_I`$ the permutation fixes every coordinate, so it is the identity. Consequently [(p71.16)](#eq-p71.16) is an actual action of the finite group $`\Delta_I`$ on $`W_I`$, with this specified convention.

The coordinate $`(\delta,m,g)=(1,1,1)`$ is a map $`\pi_I:W_I\to Z_\nu`$ satisfying $`p_I(b)\pi_I=c_1(b)`$. Its image is closed by properness and contains the dense family of [§69](#proof-69) (fibre powers, marked points and their equality criterion), so $`\pi_I`$ is surjective on underlying points. It is invariant under every deck map: $`b`$ and $`b\cdot\kappa^{-1}`$ are level-isomorphic at $`K`$, with rational matrix $`1`$, and hence have equal $`c_1`$ by [(p69.10)](#eq-p69.10). The equality of morphisms follows on the separating family.

For completeness one can construct all the partial Hecke legs without arbitrarily extending point maps. If a morphism $`u:W_I\to Z_\nu`$ has $`p_I(b)u=c_1(b\cdot g)`$ for all $`b`$, it is unique for $`gK`$, by [(p69.10)](#eq-p69.10), and unique as a morphism by separation. Let $`S_I`$ be the set of $`g\in GU^+`$ for which such a morphism exists; call it $`u_{I,gK}`$. The original pairs $`(1,g)`$ in $`I`$ supply these morphisms as projections, and $`1\in S_I`$. The action gives $`D_\kappa u_{I,gK}=u_{I,\kappa^{-1}gK}`$ whenever $`g\in S_I`$, again by evaluating on actual data. Equality [(p69.12)](#eq-p69.12) gives the multiplication compatibility with $`m_\alpha`$.

Here is also the full eventual-transition assertion. Given $`J`$ and $`g\in GU^+`$, choose $`I`$ containing every pair $`(m,r_J(\delta)h)`$ from the coordinate list of $`W_J`$, translated on the left by $`g`$; there are finitely many. The projections of $`W_I`$ at $`(m,gr_J(\delta)h)`$ form the product-coordinate map to the ambient product for $`W_J`$. At its separating datum points they are precisely the tuple for $`b\cdot g`$. Thus the lifting principle of [§70](#proof-70) (reduced projective graph closures, their analytic charts and arcs) gives a morphism

```math
f:W_I\longrightarrow W_J,\qquad p_I(b)f=p_J(b\cdot g).
```

The same construction works for every larger finite set $`I`$; no divisibility relation between independently chosen $`M_I,M_J`$ is needed, since the necessary coordinate pairs themselves are included. For every $`q\in S_J`$ it satisfies

```math
f u_{J,qK}=u_{I,gqK}.
```

This identity proves simultaneously that $`gq\in S_I`$ and the required transition law. In particular $`g\in S_I`$ eventually. Smoothness of the $`W_I`$ is not asserted by the closure construction.

On the actual datum points the deck group acts simply transitively on every fibre of $`\pi_I`$. Existence follows from [(p69.10)](#eq-p69.10): if $`c_1(b)=c_1(b')`$ choose its $`z`$ and $`k=x'^{-1}zx\in K`$; then $`b\cdot k^{-1}`$ and $`b'`$ have coordinate-level isomorphism with adelic matrix $`1`$ in every factor of [(p71.15)](#eq-p71.15). Their vector differences still belong to every translated lattice because all these similitudes enlarge the lattice. Thus [(p71.16)](#eq-p71.16) gives a deck element carrying $`p_I(b)`$ to $`p_I(b')`$.

For uniqueness suppose $`p_I(b\cdot\kappa^{-1})=p_I(b\cdot\kappa'^{-1})`$. Project to each coordinate $`(\delta,M_I,1)`$. Criterion [(p69.10)](#eq-p69.10) supplies a rational matrix preserving the reflection, whose conjugate by the original frame lies in $`K`$, since $`\kappa,\kappa'`$ and $`r(\delta)`$ all lie in $`K`$. Neatness forces that rational matrix to be $`1`$. The $`M_I`$-congruence part then gives

```math
r(\delta)^{-1}\kappa'\kappa^{-1}r(\delta)\in H_I\qquad(\delta\in\Delta_I).
```

Representatives of $`\Delta_I`$ suffice to test every conjugate: for $`k=r(\delta)n`$, $`n\in N_I`$, membership is unchanged by conjugation by $`n`$, since $`N_I\subset H_I`$ and $`n`$ normalizes $`H_I`$ as an element of $`H_I`$. Therefore $`\kappa'\kappa^{-1}\in N_I`$, and the two deck elements coincide. This proves uniqueness on the actual datum family. The coverage theorem in [§73](#proof-73) extends it to every complex point of the closure.


<a id="proof-72"></a>

### 72. Reduction of the characteristic-zero pointwise covering property to coverage

There is a short algebraic reduction once the outstanding complex-point coverage is proved. We record the argument with that antecedent explicit; it does not assert coverage or a completed model. Every homomorphism $`A\to k`$ into a characteristic-zero field is injective. Its restriction to $`\mathcal O_E`$ has zero kernel: if a nonzero algebraic integer $`c`$ were in the kernel, its nonzero rational norm, which belongs to $`(c)\cap\mathbb Z`$, would be in the kernel as well, contradicting characteristic zero. Localization preserves injectivity. Hence the structure map factors uniquely through $`E=\mathrm{Frac}(A)`$.

Suppose now that all complex points of $`W_I`$ are actual datum points, as in the first outstanding claim below. [§71](#proof-71) (the normal-core tower, deck maps and Hecke transitions) then proves simple transitivity on every nonempty complex fibre of $`\pi_I`$. Form over $`E`$ the finite-type relation scheme

```math
B_I=(W_I)_E\times_{(Z_\nu)_E}(W_I)_E.
```

For each $`\delta\in\Delta_I`$, its deck graph $`G_\delta\subset B_I`$ is closed because $`W_I`$ is separated. The complement of their finite union is open of finite type over $`E`$. If nonempty, it has a closed point with residue field finite over $`E`$: take a nonempty affine open and a maximal ideal, then apply the elementary finite-type field lemma. That finite residue field embeds into $`\mathbb C`$ extending the fixed embedding of $`E`$. It would give a complex pair of points in the same fibre outside every deck graph, contradicting existence of a deck element. Thus the complement is empty. Similarly, $`G_\delta\cap G_{\delta'}`$ is empty for $`\delta\ne\delta'`$: a nonempty intersection would have a finite-residue closed point and hence a complex point, contradicting uniqueness. These arguments concern the underlying closed sets, which suffice for field-valued points, since a map from a field kills every function vanishing at its image.

It follows that for every characteristic-zero field $`k`$ over $`A`$ and every pair $`y,y'\in W_I(k)`$ with the same image in $`Z_\nu(k)`$, there exists a unique $`\delta`$ with $`D_\delta(y)=y'`$. Together with invariance and the unconditional surjectivity of $`\pi_I`$ in [§71](#proof-71) (the normal-core tower, deck maps and Hecke transitions), this proves the characteristic-zero pointwise Galois-cover assertion **conditional on the still outstanding complex-point coverage**. This reduction is independent of the stronger finite-etaleness assertion. The reduction uses only finite type over the number field. No conditional coverage claim is being added to the target's assumptions; coverage must still be established before this step can discharge that field of the model.


<a id="proof-73"></a>

### 73. Complex-point coverage by reconstruction of transported objects

The following argument supplies the coverage antecedent left open in [§72](#proof-72) (reduction of the characteristic-zero pointwise covering property to coverage). It reconstructs the transported object itself and compares all its neighbours using one arc. The complex theta dimensions and spanning assertions use exactly the two existing conditional draft premises already named in [§23](#proof-23) (canonical theta coordinates have no common zero); there is no additional PEL-uniformization or extension premise. The elementary analytic background used here is the complex exponential map, Chern connections, Fourier series on a real torus and projective algebraicity of compact analytic subvarieties. The finite-presentation input for a flat finite-type algebra over a valuation ring is the ordinary commutative-algebra statement [Stacks 053E](https://stacks.math.columbia.edu/tag/053E).

The Fourier character is normalized as in [§59](#proof-59) (source models and full structure over the existing valuation arcs): on diagonal field elements it is the exponential of the rational trace. The alternating Riemann form is oriented by the order of the two translation operators in that step. These two conventions are used together throughout [(p73.A2)](#eq-p73.A2)--[(p73.A4)](#eq-p73.A4).

Let $`B`$ denote a complex abelian variety of dimension $`g=a[E^+:\mathbb Q]`$ obtained by pulling one of the objects on an arc along a local map from its valuation ring to C. Its coefficient map on $`\mathcal O_E`$ is the required $`\Psi_{v_0}`$; it has the constructed $`\mathcal O_E`$-action, embedding bundle N, class laws, signature, symmetric theta structure and full structure

```math
\tau:(\mathbb A_{E,f}/\widehat{\mathcal O}_E)^a\longrightarrow B(\mathbb C).
```

Full structure here includes injectivity, all original level labels, and the one-unit-for-all-orders translation-commutator identity in [§59](#proof-59) (source models and full structure over the existing valuation arcs). It is essential to retain that last quantifier.

#### A1. Uniformize this object itself

Put $`V=\mathrm{Lie}(B(\mathbb C))`$. Translation identifies its tangent spaces. Every invariant real vector field is complete because $`B(\mathbb C)`$ is compact; the fields obtained by multiplication by i commute with these and each other. Their commuting flows give an additive holomorphic exponential $`u:V\to B(\mathbb C)`$, with differential the identity at zero. The inverse function theorem gives a neighborhood on which u is biholomorphic. Its image is an open subgroup; $`B(\mathbb C)`$ is connected, so it is all of $`B(\mathbb C)`$. Its kernel $`\Lambda`$ is discrete, and compactness of $`V/\Lambda`$ forces $`\Lambda`$ to have full real rank $`2g`$. Thus u induces a holomorphic isomorphism $`V/\Lambda\simeq B(\mathbb C)`$. Connectedness used here is the ordinary fact that a connected smooth complex algebraic variety is analytically connected; the variety in question is an abelian variety, not an unproved moduli space.

Every integral action $`[c]`$ lifts uniquely to its derivative $`F_c`$ on V: both $`u(F_cz)`$ and $`[c]u(z)`$ are holomorphic homomorphisms with the same derivative, so their difference is locally, and therefore globally, zero. The same uniqueness proves $`F_{c+d}=F_c+F_d`$ and $`F_{cd}=F_cF_d`$. In particular $`\Lambda`$ is $`\mathcal O_E`$-stable. On $`H=\Lambda\otimes\mathbb Q`$ the action extends to E (a nonzero c has inverse $`d/n`$ using $`cd=n\ne 0`$). Hence H is an E-space of dimension a. Choose an E-basis, identifying H with $`E^a`$; real extension is an isomorphism

```math
Q:(E\otimes\mathbb R)^a\xrightarrow{\sim}V.
```

Write $`M=Q^{-1}\Lambda`$. It is a full $`\mathcal O_E`$-lattice in $`E^a`$. Its completion is free of rank a at each finite place: a torsion-free finite module over each [discrete valuation ring](../library/stacks_etale_descent_specialization/definitions/lib_stacks_discrete_valuation_ring.md) is free. Choose bases equal to standard bases away from finitely many places, giving $`x_0\in\mathrm{GL}_a(\mathbb A_{E,f})`$ with $`\widehat M=x_0\widehat{\mathcal O}_E^a`$. Intersecting with $`E^a`$ recovers M; this follows place by place from the elementary criterion that a fractional lattice element is integral precisely when it is integral at every finite prime.

The resulting map $`\tau_0`$ from the labelled adelic torsion module to $`B(\mathbb C)_{\mathrm{tors}}`$ sends frame class $`[x_0^{-1}y]`$, $`y\in E^a`$, to $`u(Qy)`$. It is well defined and bijective. Surjectivity of the frame-class map is additive strong approximation, equivalently the Chinese remainder theorem with a common denominator for a finite adele modulo $`\widehat{\mathcal O}_E`$. Its kernel is M, which proves the assertion.

The injection $`\tau`$ in fact exhausts torsion. On n-torsion the domain has $`n^{a[E:\mathbb Q]}=n^{2g}`$ elements, and $`V/\Lambda`$ has exactly $`n^{2g}`$ n-torsion points, represented by $`n^{-1}\Lambda/\Lambda`$. An injection between these finite sets is a bijection. Taking all n proves the claim.

An $`\mathcal O_E`$-automorphism of $`(\mathbb A_{E,f}/\widehat{\mathcal O}_E)^a`$ is a matrix $`\kappa\in\mathrm{GL}_a(\widehat{\mathcal O}_E)`$. To see this without a continuity assumption, decompose the torsion module into its prime-primary summands. On the summand $`E_p/\mathcal O_p`$, the subgroup killed by $`\pi_p^n`$ is $`\pi_p^{-n}\mathcal O_p/\mathcal O_p`$, canonically free of rank one over $`\mathcal O_p/\pi_p^n`$ after multiplying by $`\pi_p^n`$. An endomorphism on its a-th power is a matrix modulo $`\pi_p^n`$, and compatibility on nested annihilators gives a matrix over $`\mathcal O_p`$. These decompositions and actions already commute with the original $`\mathcal O_E`$-action, since $`\mathcal O_E`$ is dense modulo each power of p. Taking the product over primes gives a matrix over $`\widehat{\mathcal O}_E`$; applying the argument to the inverse makes it invertible. Conversely those matrices act. Apply this to $`\tau_0^{-1}\tau`$, and put $`x=x_0\kappa`$. Then

<a id="eq-p73.A1"></a>

```math
\tau([x^{-1}y])=u(Qy)\quad(y\in E^a),\qquad
\ker(uQ)=E^a\cap x\widehat{\mathcal O}_E^a. \qquad\text{(p73.A1)}
```

These are exact equalities of all torsion labels, not only of the original level.

#### A2. Obtain Appell–Humbert coordinates for the transported bundle

This part is proved here for N; it does not apply [§55](#proof-55) (exact complex uniformization for every source) to an object not known to be an original source. Restrict the Fubini–Study metric of its projective embedding to N. Its real Chern curvature $`\omega`$ is a positive closed $`(1,1)`$-form on the compact torus $`V/\Lambda`$. Average it over translations, obtaining a constant positive $`(1,1)`$-form $`\omega_0`$ in the same cohomology class.

Here is an explicit reason the averaging can be realized by changing the metric. Expand $`\omega`$ in the smooth Fourier series on $`V_{\mathbb R}/\Lambda`$. For a nonzero character with real differential k, closedness gives $`k\wedge\omega_k=0`$. Decompose $`k=\alpha+\overline\alpha`$ into types. Type decomposition gives $`\alpha\wedge\omega_k=\overline\alpha\wedge\omega_k=0`$, so the $`(1,1)`$-coefficient $`\omega_k`$ is a scalar multiple of $`\alpha\wedge\overline\alpha`$. It is therefore the $`i\partial\bar\partial`$ of one scalar Fourier coefficient. Dividing by this quadratic symbol costs only $`O(|k|^{-2})`$; smooth Fourier coefficients decay faster than every inverse power, and the resulting scalar series and all its derivatives converge. Conjugate Fourier coefficients give a real smooth function f with $`\omega-\omega_0=i\partial\bar\partial f`$, with the conventional constant absorbed in f. Multiplying the metric by $`\exp(f)`$ or $`\exp(-f)`$, according to the curvature convention, makes its curvature $`\omega_0`$.

There is a unique positive Hermitian form, written B with the second slot complex linear, whose associated Chern form is $`\omega_0`$ and whose alternating form is

```math
R(v,w)=\frac{\mathrm{Im}(B(v,w)-B(w,v))}{2\pi}.
```

Normalize B by this equation; then R is integral on $`\Lambda`$ and $`R(v,iv)>0`$ for $`v\ne 0`$. The trivial holomorphic line on V with metric $`\exp(-B(z,z))`$ has this same curvature. Tensoring its inverse with the pullback of N gives a flat unitary line with its Chern connection. Since V is simply connected, parallel transport provides a global parallel frame, which is holomorphic because the $`(0,1)`$-part of a Chern connection is $`\bar\partial`$. This produces a holomorphic frame of $`u^*N`$ with the indicated metric, without appealing to a classification theorem for torus line bundles.

For $`l\in \Lambda`$ its deck factor $`a_l(z)`$ is holomorphic. Metric invariance says

```math
|a_l(z)|=\exp\bigl(\mathrm{Re}B(l,z)+B(l,l)/2\bigr).
```

Consequently $`a_l(z)\exp(-B(l,z)-B(l,l)/2)`$ has constant modulus 1 and is a constant chi(l). The deck cocycle identity gives exactly

```math
\chi(l+m)=\chi(l)\chi(m)\exp(\pi iR(m,l)),\qquad |\chi(l)|=1.
```

Every coordinate section of N becomes an entire function $`\theta_t`$ with this automorphy; they have no common zero since N defines the given embedding. This proves every theta-coordinate condition for this uniformization, with $`\mathrm{Re}B`$ symmetric and positive Riemann form. It also proves that line bundles of the same Riemann form differ by a flat character and have zero Picard pairing. In particular no unproved Appell–Humbert declaration is an antecedent of the argument.

#### A3. The full pairing forces the adelic frame to be polarised

Pull R back by Q and continue to denote it R. It is rational on $`E^a\times E^a`$, because M is a full lattice and R is integral on M. Let $`\epsilon\in\widehat{\mathbb Z}^{\times}`$ be the unit of the transported full structure. The commutator of twisted translations by $`Qy,Qz`$ on $`N^m`$ is $`\exp(2\pi i mR(y,z))`$: multiply the two displayed automorphy operators, and the four linear exponents cancel leaving B(y,z)-B(z,y). Scalars chosen in the two translation lifts cancel out.

For arbitrary $`y,z\in E^a`$ choose n with $`ny,nz\in M`$. Apply the full-structure identity to Q(y/n),Q(z/n), which are killed by $`n^{2}`$, and to $`N^{n^{2}}`$. This cancels all $`n^{2}`$ factors, giving

<a id="eq-p73.A2"></a>

```math
\exp(2\pi iR(y,z))=
\psi_f\!\left(\eta\,z^*\bigl(\epsilon x^{-*}x^{-1}\bigr)y\right). \qquad\text{(p73.A2)}
```

The signed global character convention is the same as the already checked period-pairing convention of [§59](#proof-59) (source models and full structure over the existing valuation arcs). In particular its restriction to diagonal E is $`\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q})`$. Set $`C=\epsilon x^{-*}x^{-1}`$.

For fixed coordinate i,j, the Q-linear functional $`t\mapsto R(e_jt,e_i)`$ is rational valued. Nondegeneracy of the field trace gives a unique $`\beta_{ij}\in E`$ with

```math
R(e_jt,e_i)=\mathrm{Tr}_{E/\mathbb Q}(\eta\beta_{ij}t).
```

Equation [(p73.A2)](#eq-p73.A2), tested at these arguments, says $`\psi_f(\eta(C_{ij}-\beta_{ij})t)=1`$ for every $`t\in E`$. The diagonal E is dense in its finite adeles (again common denominators and the Chinese remainder theorem). Thus this character is identically 1. Nondegeneracy of the local trace characters forces $`C_{ij}=\beta_{ij}`$. Hence C is the diagonal image of one matrix $`\beta`$ over E. In particular $`\beta`$ is Hermitian and invertible, as C is, and

<a id="eq-p73.A3"></a>

```math
x^*\beta x=\epsilon I. \qquad\text{(p73.A3)}
```

Equation [(p73.A2)](#eq-p73.A2) now makes $`R(y,z)-\mathrm{Tr}(\eta z^*\beta y)`$ an integer for every rational pair. Replacing y by y/N for every positive integer N forces this difference to be zero. Using the real coordinates of $`\Psi`$, so that $`y_v=\Psi_v(y)`$ and $`z_v=\Psi_v(z)`$ on rational vectors, density gives on the whole real space

<a id="eq-p73.A4"></a>

```math
R(y,z)=\sum_v2\mathrm{Re}\bigl(\Psi_v(\eta)z_v^*\Psi_v(\beta)y_v\bigr).
\qquad\text{(p73.A4)}
```

This establishes the exact Riemann form and the unit frame equation. Pairing only at the original finite level would not establish [(p73.A3)](#eq-p73.A3).

#### A4. Signature gives the precise reflection and the signs

The complex structure $`C=Q^{-1}iQ`$ on $`(E\otimes\mathbb R)^a`$ commutes with $`E\otimes\mathbb R`$, because its action was lifted to complex-linear maps on V. On each chosen complex factor $`W_v`$ it is therefore an ordinary complex-linear matrix with square -1. Its $`+i`$ and $`-i`$ eigenspaces carry the characters $`\Psi_v`$ and $`\bar\Psi_v`$ after transport to $`V`$. Write $`d`$ for the integral PEL action element obtained by applying the fixed algebra map of [§9](#proof-9) to $`c_0`$. By [§56](#proof-56) (signature and separation of objects complete the theta family), the $`\Psi_{v_0}(d)`$-eigenspace is one line on which every integral scalar acts through $`\Psi_{v_0}`$. Since $`\Psi_v(d)=\Psi_{v_0}(\bar d)\ne\Psi_{v_0}(d)`$ for $`v\ne v_0`$, a $`-i`$ eigendirection there would contribute a line of character $`\bar\Psi_v\ne\Psi_{v_0}`$ to that same eigenspace. Thus $`C_v=i`$ for $`v\ne v_0`$, and at $`v_0`$ it is $`i`$ on one line and $`-i`$ on its complement.

Let J be projection onto that line along the complement. Set $`\ell=2J-I`$. Choose a nonzero column u on the line and a row lambda with $`J=u\lambda`$ and $`\lambda u=1`$; then $`\ell=u(2\lambda)-I`$ and $`(2\lambda)u=2`$. This is the required reflection, not merely an involution of unspecified signature. The identity $`Q(i\ell w_{v_0},(iw_v)_{v\ne v_0})=iQw`$ is precisely the period-map equation.

Put $`J_{v_0}=\ell`$, $`J_v=I`$ for $`v\ne v_0`$, and $`H_v=\Psi_v(\beta)`$, so $`C_v=iJ_v`$. By [(p73.A4)](#eq-p73.A4), invariance under $`C`$ gives $`J_v^*H_vJ_v=H_v`$ (test single-place vectors and their multiples by $`i`$). Thus $`J_v^*H_v=H_vJ_v`$, since $`J_v^2=I`$. Write $`\Psi_v(\eta)=i b_v`$ with $`b_v>0`$ by [§9](#proof-9). For a nonzero $`y`$ supported at $`v`$, the same formula gives $`0< R(y,Cy)=2b_v\,y_v^*H_vJ_vy_v`$. Hence $`H_vJ_v`$ is positive definite at every place. Together with [(p73.A3)](#eq-p73.A3), this is exactly a signed frame. Equations [(p73.A1)](#eq-p73.A1), [(p73.A4)](#eq-p73.A4), the coordinates in A2, integral-action equivariance and the original level part of $`\tau`$ give every field of a torus model on $`(x,\ell)`$, with full structure exactly $`\tau`$.

#### A5. Identify it with the original source having these data

The earlier ball construction gives an original source for this signed frame and reflection. Use its exact source model from [§55](#proof-55) (exact complex uniformization for every source). Its period vector space need not literally be V: the two period maps identify complex linearly through their common complex structure $`i\ell`$ at $`v_0`$ and i elsewhere. Consequently the two exponentials identify both complex tori with the same $`(E\otimes\mathbb R)^a`$/M, carry every labelled torsion point to its counterpart, and have the same Riemann form [(p73.A4)](#eq-p73.A4). It remains to check the embedding and the base point; a bare isomorphism of complex tori would be insufficient.

The difference of the two embedding classes has zero Riemann form, so its Picard pairing is zero by A2. Both obey the class law $`F_N(y)=P_N(D.\beta y,y)`$, where $`D.\beta`$ is the original integral PEL action element, distinct from the reconstructed polarization matrix $`\beta`$. Subtracting those identities shows its normalized class is zero. The zero-fibre normalization is a one-dimensional complex line, hence trivial. The embedding bundles therefore agree under the torus identification.

Here is the needed theta-coordinate rigidity, in the actual form rather than as a declaration from the source. Write $`\mathrm{Lg}`$ for the fixed maximal isotropic subgroup of the finite theta index group, the subgroup denoted $`\Lambda`$ in the original theta-coordinate construction. Let T identify the two section spaces. They are spanned by their coordinates, by [§60](#proof-60) (geometric fibres are rigid, including after every local base change); after passage to theta functions the dimension/spanning premise checked above gives the same assertion for the source. Any two lifts of a fixed translation or inversion differ by a scalar, because global functions on a compact torus are constant. Denote the lifts of labelled translations by $`U_s`$ and inversion by J0. Their specified actions on coordinates imply

```math
U_{2s}J_0U_s=U_sJ_0.
```

More explicitly, write $`TU'_s=a_sU_sT`$ and $`TJ'_0=bJ_0T`$. Comparison of this identity for the two theta structures gives $`a_{2s}ba_s=a_sb`$, hence $`a_{2s}=1`$. Since the index group has odd order, doubling is bijective, and all $`a_t=1`$. Evaluating on $`X'_0`$ gives

```math
T(X'_t)=U_tT(X'_0).
```

In particular $`T(X'_0)`$ is fixed by every $`U_l`$ for l in the lagrangian, since $`X'_l=X'_0`$. The operator

```math
|\mathrm{Lg}|^{-1}\sum_{l\in\mathrm{Lg}}U_{-l}
```

has image $`\mathbb C X_0`$: on $`X_t`$ it acts by the average of $`c(t,l)^2`$, which is 0 off the lagrangian and 1 on it, exactly the theta-structure character-sum identity. Hence $`T(X'_0)=dX_0`$ with $`d\ne 0`$, and then $`T(X'_t)=dX_t`$ for all t. All projective coordinates agree at every argument and every original level marking. [§56](#proof-56) (signature and separation of objects complete the theta family)'s closed embedding into the product of marked projective coordinate systems identifies the base points. Thus the arbitrary transported object is the original source for $`(x,\ell)`$, with the prescribed full torsion map. This closes the earlier [§55](#proof-55) (exact complex uniformization for every source)-versus-transport gap.

#### B. Simultaneous Hecke neighbours over a characteristic-zero arc

Let $`\mathcal O\subset\mathbb C`$ be the valuation ring of an arc whose closed residue field k has characteristic zero, and let $`B_{\mathcal O},B'_{\mathcal O}`$ be two of its projected abelian schemes. Every nonzero integer is a unit of O. A generic Hecke map between the original source models is holomorphic and additive, from the inclusion $`M\subset M_g`$; its graph is a compact analytic subvariety in the product of projective complex abelian varieties and is therefore algebraic. This is the usual projective algebraicity theorem, not the source $`exists_isogeny`$ declaration.

The generic homomorphism extends over O by the following direct graph argument. Let $`\Gamma`$ be its schematic closure in $`B_{\mathcal O}\times B'_{\mathcal O}`$. Its affine rings are O-torsion-free, so $`\Gamma`$ is O-flat. It is finite type (a closed subscheme of a finite-type scheme), hence finitely presented by the valuation-ring finite-presentation lemma cited above. The generic fibre is scheme-theoretically dense. $`\Gamma\times\Gamma`$ is also flat and has dense generic fibre; hence multiplication and inversion factor through $`\Gamma`$. Thus $`\Gamma`$ is a proper flat finitely presented closed group scheme.

Both its geometric generic and closed fibres are group schemes of finite type in characteristic zero, so they are smooth: [Cartier smoothness, Stacks 047N](https://stacks.math.columbia.edu/tag/047N), applies to the possibly nonreduced subgroup, not an assumed reduced special fibre. Therefore $`\Gamma/\mathcal O`$ is smooth. Proper smooth families have a finite etale scheme of components; its generic fibre has one point, so all fibres are connected. $`\Gamma`$ is consequently an abelian scheme. (For the rank-one valuation arcs here these are the only two base points; the same argument works at every prime if a higher-rank valuation is used.)

Let $`p:\Gamma\to B_{\mathcal O}`$ be the first projection. For every $`n>0`$, $`\Gamma[n]`$ and $`B_{\mathcal O}[n]`$ are finite etale, and p is an isomorphism between their generic fibres. A map of finite etale schemes over the normal integral ring O that is generically an isomorphism is an isomorphism: etale locally the schemes are finite constant sets and the corresponding map has locally constant fibre maps; equivalently finite etale algebras are their integral closures in their generic algebras. Thus p is injective on all geometric n-torsion. Its fibre kernel cannot have positive dimension, since a positive-dimensional proper smooth connected group contains $`n^{2h}>1`$ n-torsion points for $`n>1`$; nor can its remaining finite kernel be nontrivial, since in characteristic zero it is reduced and killed by its order. Thus every fibre kernel is trivial. The proper homomorphism p is quasi-finite and surjective (its closed image contains the dense generic fibre), hence finite; its kernel-free group fibres are isomorphisms, so p itself is an isomorphism. One can see the last assertion by flatness and the fibre criterion or by the group monomorphism criterion. The second projection gives the required extension of the generic homomorphism. Addition and $`\mathcal O_E`$-linearity extend by flat generic density.

All full-torsion identities and free-section identities of the generic Hecke map extend by separatedness: properness extends each section and the two possible composites agree generically. We now derive the generic polarization multiplier of $`\psi_g`$ directly from the signed-frame equation. For $`g\in GU^+`$, write $`g^*g=cuI`$ with $`c\in\mathbb Q_{>0}`$ and $`u\in\widehat{\mathbb Z}^\times`$. Let $`x^*\beta x=\varepsilon I`$ ($`\varepsilon\in\widehat{\mathbb Z}^\times`$) be the signed-frame equation for $`(x,\ell)`$, with $`\Phi_w(\beta)`$ positive definite for $`w\ne v_0`$ and $`\Phi_{v_0}(\beta)\ell`$ positive definite. Then $`(xg)^*(c^{-1}\beta)(xg)=\varepsilon u I`$. Since $`c^{-1}>0`$, the positivity conditions hold for $`c^{-1}\beta`$ with the unchanged reflection $`\ell`$, and uniqueness of the signed-frame witness identifies $`c^{-1}\beta`$ as the signed witness for $`(xg,\ell)`$: if $`(xg)^*\beta'(xg)=\varepsilon' I`$ with $`\Phi_w(\beta')`$ positive definite at an infinite place $`w\ne v_0`$, then $`\beta'`$ and $`c^{-1}\beta`$ have the same finite-adelic matrix up to the unit $`\varepsilon'(\varepsilon u)^{-1}\in\widehat{\mathbb Z}^\times`$, forcing $`\beta'=s\,c^{-1}\beta`$ with $`s\in\mathbb Q_{>0}\cap\widehat{\mathbb Z}^\times=\{1\}`$. Because the generic lattice-quotient map $`\psi_g:V/\Lambda_x\to V/\Lambda_{xg}`$ is induced by the identity on the common real period space, the trace formula of A4 gives $`\psi_g^*R_{xg}=c^{-1}R_x`$. Moreover, since $`g\in GU^+`$ has integral inverse $`g^{-1}`$, inverting $`g^*g=cuI`$ gives $`c^{-1}I=u(g^{-1})^*g^{-1}`$, whose entries lie in $`\widehat{\mathcal O}_E`$; hence $`c^{-1}\in\mathbb Q_{>0}\cap\widehat{\mathcal O}_E=\mathbb Z_{>0}`$ is a positive integer. Consequently, on the generic fibre, the translation commutator of $`N_{xg}`$ pulled back along $`\psi_g`$ equals the $`c^{-1}`$-th power of that of $`N_x`$. Generic relations between these translation commutators extend over $`\mathcal O`$: the commutators are scalar roots of unity in $`\mathcal O`$, using the lifts available from the class laws, equality generically is equality in $`\mathcal O`$, and their line-map identities are detected generically on flat affine charts. After any coefficient transport $`\varphi`$, testing the resulting integer-power commutator identity on arbitrarily divided rational lifts $`y/n,z/n`$ as in A3 recovers the exact Riemann-form identity $`\psi_{g,\varphi}^*R'_{xg}=c^{-1}R'_x`$ with the same positive integer multiplier $`c^{-1}`$. A comparison theorem for isogenies has not been assumed.

Reconstruct both transported complex objects by A, with frames x,x', reflections $`\ell,\ell'`$ and maps Q,Q'. The transported homomorphism lifts, by the covering-space lifting argument, to a complex-linear $`F:V\to V'`$. On rational lattice spans it is E-linear, so

```math
FQ=Q' z\quad\text{for a matrix }z\in M_a(E).
```

The nonzero polarization multiplier and positive Riemann forms make F injective and hence bijective, so $`z\in \mathrm{GL} _a(E)`$. Complex-linearity gives $`\ell'=z\ell z^{-1}`$ at $`v_0`$. On rational classes, [(p73.A1)](#eq-p73.A1) gives the torsion matrix $`x'^{-1}zx`$. The identity extends to all finite adelic classes by local constancy and density of rational vectors.

For the neighbour indexed by g, the original generic relation was

```math
\psi_g\tau(t)=\tau_g([g^{-1}t]).
```

Its extension and transport give this exact relation again. Injectivity of $`\tau_g`$ implies that $`x_g^{-1}z_gx`$ and $`g^{-1}`$ act equally on *every* class of $`\mathbb A_f^a/\widehat{\mathcal O}^a`$. Their difference is zero: test at a single coordinate with arbitrary finite adelic scalar and arbitrarily large negative valuation at each prime. Hence

<a id="eq-p73.B1"></a>

```math
x_g=z_gxg,\qquad \ell_g=z_g\ell z_g^{-1}. \qquad\text{(p73.B1)}
```

Choose real vectors $`P_i`$ mapping under $`uQ`$ to the transported free sections of the base object. The neighbour free sections are $`\psi_g(uQP_i)`$, by the extended generic section identity; they are therefore $`u_gQ_g(z_gP_i)`$. The reconstructed neighbour datum is exactly isomorphic to $`(xg,\ell,P_i)`$ by $`z_g`$, with comparison adelic matrix equal to 1. It has all prescribed extra m-torsion labels as well. By A5 and the already established actual-source equality calculation of [§69](#proof-69) (fibre powers, marked points and their equality criterion), its point in every displayed fibre power equals $`c_m(b·g)`$. This is a simultaneous statement for every coordinate, not an individual reconstruction followed by unrelated choices of frames.

#### C. Apply reconstruction to every complex point of the graph closure

Let t:Spec $`C\to C_\gamma`$ be any A-complex point, and let z be its underlying scheme point. Its residue field $`\kappa(z)`$ is countable: it is a finitely generated field extension of a quotient of the countable coefficient ring on an affine chart. The simultaneous arc construction gives $`\mathcal O\subset\mathbb C`$, $`\alpha`$:Spec $`O\to C_\gamma`$, an original source datum b0 at its generic point and an injection $`j:\kappa(z)\to \kappa(O)`$, identifying the closed point of $`\alpha`$ with z after this residue extension. Because z lies in characteristic zero, so does $`\kappa(\mathcal O)`$; hence this is precisely an arc to which B applies.

There exists an embedding $`h:\kappa(O)\to C`$ extending the embedding $`\kappa(z)\to C`$ specified by t. To construct it, extend over algebraic closures and choose a transcendence basis for $`\kappa(\mathcal O)`$ over its countable subfield; it has cardinal at most continuum, while C has continuum transcendence degree over any countable subfield. Send that basis to an algebraically independent family in C and extend the remaining algebraic embedding into its algebraically closed target. This proves the required extension even when the arc residue field is not countable. Write $`\varphi=h\circ \mathrm{res} :O\to C`$. It is local, and base change of $`\alpha`$ along $`\varphi`$ is the original morphism t, not merely a point at the same support.

Every torsion section in the arc full structure remains injective under $`\varphi`$. A difference of torsion sections is killed by some positive integer n, which is a unit of O. The finite etale group scheme $`B_{\mathcal O}[n]`$ has no nonidentity section reducing to the identity: its identity section is open and closed, and a section meeting it at the closed point of a local base lies in it everywhere. Thus reduction of the full torsion map is injective, and extension of the residue field preserves that assertion. The class laws, signature, level markings and commutator identity all commute with base change; the roots-of-unity unit in [§59](#proof-59) (source models and full structure over the existing valuation arcs) is multiplied by the automorphism of roots of unity induced by $`\varphi`$. Consequently each transported projection has exactly the full structure required in A.

Use the specified forgetful map $`c:C_\gamma \to Z_\nu`$ to select the base object. Since $`\nu \ge 1`$, a point of this fibre power explicitly supplies its base object and the free sections; in fact once such c is supplied, choosing the object also works for $`\nu=0`$. Its $`\mathcal O_E`$ coefficient map after transport is $`\Psi_{v_0}`$ because t is an A-point and c is over A. Apply A to it and lift its free sections, obtaining $`b=(x,\ell,P_1,...,P_\nu)`$. Apply B to every indexed Hecke neighbour, using the same arc and the same $`\varphi`$. Equation [(p73.B1)](#eq-p73.B1) and the free-section identities identify every projection of t with the corresponding projection of $`p_\gamma(b)`$. The graph closure is a closed subscheme of the finite product, so its projections are jointly monic. Therefore

```math
t=p_\gamma(b).
```

In particular every complex point of each $`W_I`$ is an actual datum point. The simple transitivity calculation in [§71](#proof-71) (the normal-core tower, deck maps and Hecke transitions) therefore holds on every complex fibre, and the descent reduction in [§72](#proof-72) (reduction of the characteristic-zero pointwise covering property to coverage) now applies without a coverage antecedent.


<a id="proof-74"></a>

### 74. The geometric Galois-cover fields

Coverage in [§73](#proof-73) (complex-point coverage by reconstruction of transported objects) applies to the coordinate list defining every $`W_I`$, with the distinguished projection to $`Z_\nu`$. Hence every complex point is $`p_I(b)`$. The existence and uniqueness argument of [§71](#proof-71) (the normal-core tower, deck maps and Hecke transitions) consequently applies to every pair of complex points in one fibre. [§72](#proof-72) (reduction of the characteristic-zero pointwise covering property to coverage) then applies without an antecedent: the graphs of the finitely many deck transformations cover the relation scheme on underlying points in characteristic zero and are pairwise disjoint there. For every characteristic-zero field over $`A`$, two points above the same base point therefore differ by a unique deck element. The projection is surjective on underlying points by [§71](#proof-71) (the normal-core tower, deck maps and Hecke transitions), and deck invariance is an identity of morphisms, checked on its separating family. These are exactly the three fields of the geometric torsor condition in the construction just specified.

Thus the normal-core tower already supplies the projective reduced covers, their actual finite deck actions, their Galois-cover property in characteristic zero, every Hecke leg and every eventual translation map. In particular finite etaleness or smoothness of the $`W_I`$ is not needed for any of those fields: the source definition of the geometric model explicitly asks only that they be projective and reduced. Its base is the already smooth proper $`Z_\nu`$, of relative dimension $`d=a-1+\nu a[E^+:\mathbb Q]`$. The tangent assertion is proved in [§75](#proof-75), and the safe-place congruence relation in [§76](#proof-76)–79.


<a id="proof-75"></a>

### 75. The tangent polynomial of a Hecke coincidence

We write out the local calculation from the ball periods, rather than assume the declaration a ball-family existence assertion. Let $`b=(x,\lambda,P_i)`$ be a coincidence, and let $`z\in\mathrm{GL}_a(E)`$ give its level isomorphism from $`b\cdot(g,\alpha)`$ back to $`b`$. Let $`P_z`$ be its separable characteristic polynomial. Let $`v_0`$ be the distinguished infinite place, let $`\mu`$ be its specified characteristic root at $`\Psi_{v_0}`$, and assume $`\lambda`$ is the reflection with positive line the $`\mu`$-eigenline. This is precisely the hypothesis in the tangent field of the geometric model, not a condition on every coincidence. Write $`R_v`$ for the multiset of roots of $`\Psi_v(P_z)`$. All roots are nonzero, and $`\mu`$ occurs once.

Choose the positive-line ball coordinates of [§47](#proof-47) (level invariance and finitely many connected source domains) and [§58](#proof-58) (immersion of each analytic source map) so its centre is zero. The coordinate change $`e`$ sends the conjugate of a positive eigenvector to $`(1,0)`$. If $`H`$ is the Hermitian polarization matrix at $`v_0`$, its period map $`Q_{b'}`$ at $`b'\in\mathbb C^{a-1}`$ is the real-linear ball period map. Write $`(y_1,y')=e(\overline{w_{v_0}})`$. Its first pair is

```math
\bigl(e^{-1}(1,b')^{\mathsf T}Hw_{v_0}\bigr)(1,0)+e(\overline{w_{v_0}})-y_1(1,b').
```

At the other infinite places its coordinate is $`w_v`$. This fixes the sign convention. Positivity holds on an open neighbourhood of zero, by the positive-line construction. These periods and their theta maps vary holomorphically by [§57](#proof-57) (joint holomorphicity of the source uniformizations).

The level isomorphism and the two frame equations give

```math
z_{v}^{*}H_vz_v=cH_v\quad\text{at every infinite place }v
```

for one positive rational number $`c`$, where $`z_v=\Psi_v(z)`$ and $`H_v=\Psi_v(\beta)`$. At $`v_0`$, $`z_{v_0}`$ commutes with the reflection, hence preserves its positive line and negative complement. It is a similitude for a definite Hermitian form on each of those two subspaces. Diagonalizing its unitary multiple shows that each $`r\in R_{v_0}`$ has $`r\overline r=c`$; in particular $`\mu\overline\mu=c`$.

In the $`e`$-coordinates the conjugate action is consequently block diagonal,

```math
e\overline{z_{v_0}}e^{-1}=\overline\mu\oplus N,
```

where the roots of $`N`$ are the $`\overline r`$ for $`r\in R_{v_0}\setminus\{\mu\}`$. The positive-line ball action is the linear map $`B_0=\overline\mu^{-1}N`$. For $`a_0\in\mathcal O_E`$, define on the fixed period-vector space

```math
G(a_0)=\bigl(\Psi_{v_0}(a_0)\mu\ \oplus\ \overline{\Psi_{v_0}(a_0)}N\bigr)
\ \oplus\ \bigoplus_{v\ne v_0}\Psi_v(a_0)z_v.
```

Substitution into the displayed the ball period map formula gives

<a id="eq-p75.17"></a>

```math
Q_{B_0b'}(a_0zw)=G(a_0)Q_{b'}(w).\qquad\text{(p75.17)}
```

Here $`a_0zw`$ means the integral action followed by the rational action on the real period space. To check the first coordinate, use $`z_{v_0}^{*}H z_{v_0}=cH`$, the first-row eigenvalue $`\overline\mu`$ and $`c=\mu\overline\mu`$; the second coordinate uses $`e\overline z e^{-1}=\overline\mu\oplus N`$. At every other place the equality is $`a_0z_vw_v=G(a_0)w_v`$. Thus [(p75.17)](#eq-p75.17) checks every coordinate, with no deformation or tangent theorem as an input.

Put $`T=\mathbb C^{a-1}\oplus\bigoplus_{i=1}^{\nu}V`$ and

```math
K=B_0\oplus\bigoplus_{i=1}^{\nu}G(\alpha_i),\qquad \dim_{\mathbb C}T=d.
```

Parametrize the marked points by $`P_i+Q_{b'}^{-1}v_i`$, with centre $`(b',v_i)=0`$. The centre's lattice differences $`\alpha_i zP_i-P_i`$ stay in the same frame lattice throughout this ball. Equation [(p75.17)](#eq-p75.17) identifies their variable parts. The rational matrix $`z`$ has the unchanged congruence condition at this fixed frame. Hence, on a neighbourhood where $`b'`$ and $`B_0b'`$ both lie in the ball, it gives the exact level isomorphism

```math
b(q)\cdot(g,\alpha)\simeq_z b(Kq).
```

Applying the already proved theta gauge equality and the Hecke-leg identity gives equality of holomorphic maps to $`Z_\nu`$. Their first jets therefore satisfy $`u(v(t))=c(v(Kt))`$, with $`c=\pi_I`$ and $`u=u_{I,gK}\circ m_\alpha`$. The jet $`v`$ itself is an algebraic point of $`W_I`$ over $`\mathbb C\oplus T^*`$: evaluate each regular function at zero and add its differential; the product rule makes this a ring map. These chartwise maps glue and satisfy every defining equation since the analytic chart lands in $`W_I`$. Its composition with $`c`$ is injective on tangent vectors by the base immersion in [§58](#proof-58) (immersion of each analytic source map) and the exponential differential in the free slots. This supplies the required tangent module and universal jet even when $`W_I`$ is singular.

For completeness compute its polynomial. For a complex embedding $`\sigma`$, mark a root $`r`$ of $`\sigma(P_z)`$ as a Lie root when it is $`\mu`$ for $`\sigma=\Psi_{v_0}`$, when it differs from $`\overline\mu`$ for $`\sigma=\overline{\Psi_{v_0}}`$, or when $`\sigma=\Psi_v`$, $`v\ne v_0`$; no roots at the conjugate embeddings of these latter places are Lie roots. The source's local term is exactly

```math
L(t)=\prod_{r\in R_{v_0}\setminus\{\mu\}}\frac{r-\mu t}{r-\mu}
\ \prod_i\prod_\sigma\prod_{r\text{ root of }\sigma(P_z)}
\begin{cases}1-\sigma(\alpha_i)rt,&r\text{ a Lie root},\\
1-\sigma(\alpha_i)r,&r\text{ not a Lie root}.
\end{cases}
```

Separable $`P_z`$ makes all displayed denominators nonzero. The roots of $`B_0`$ are $`\overline r/\overline\mu=\mu/r`$. The roots of $`G(\alpha_i)`$ are exactly the $`\sigma(\alpha_i)r`$ at the Lie roots just listed. Factoring $`r-\mu t=r(1-(\mu/r)t)`$ therefore proves, as a polynomial identity,

<a id="eq-p75.18"></a>

```math
L(t)=L(0)\det(1-tK).\qquad\text{(p75.18)}
```

This uses multiplication, not division by $`L(0)`$: it remains valid when an unselected-root constant factor is zero. The module, jet, injection, intertwining and [(p75.18)](#eq-p75.18) are all five assertions in the tangent-polynomial condition. Consequently the tangent field of the geometric model is now established.


<a id="proof-76"></a>

### 76. Finite-flat kernel comparison by a single monogenic parameter

This strengthens [§63](#proof-63) (a finite flat torsion projector and its parameter count) from the scalar torsion count to the precise two-sided comparison in the construction just specified. It applies to any already given isogeny of the abelian schemes on the arc; existence of the positive-characteristic Hecke isogenies is a separate issue below. Localize the arc valuation ring $`O`$ at the residue kernel as in [§63](#proof-63) (a finite flat torsion projector and its parameter count), so its fraction field is $`\mathbb C`$ and its residue field $`k`$ is algebraically closed. Put $`a_0=\beta-b`$, which is coprime to $`\bar\beta-b`$; after reduction, $`M_{a_0}=d(J-I)`$ with $`d=\sigma(\beta)-\sigma(\bar\beta)`$ a unit (where $`J`$ is the rank-one signature-line projector of [(p56.9)](#eq-p56.9)), so $`M_{a_0}`$ vanishes on $`\mathrm{im} J`$ and acts by the unit $`-d`$ on $`\ker J`$. Fix $`M\ge0`$ and let

```math
H=\ker[a_0^{M+1}].
```

This is finite locally free by [§63](#proof-63) (a finite flat torsion projector and its parameter count). Its geometric generic fibre is etale, and all of its generic points are exactly its labelled full-structure torsion points. Its special-fibre tangent space at zero has dimension one: $`d[a_0]`$ vanishes on the signature line and is invertible on its complement, and the same assertion holds for its positive powers. Every local component of $`H_k`$ is therefore $`k[T]/(T^n)`$ for its length $`n`$, by the Nakayama argument in [§63](#proof-63) (a finite flat torsion projector and its parameter count). That argument also established henselianity of $`O`$. Lift its component idempotents to write $`H`$ as the disjoint union of finite free local-factor algebras $`S_j`$ of ranks $`n_j`$.

Choose $`T_j\in S_j`$ lifting the special component's nilpotent generator. The elements $`1,T_j,\ldots,T_j^{n_j-1}`$ form a basis over $`O`$: they are a basis after reduction, so their determinant in any free basis is a unit. The characteristic polynomial $`F_j`$ of multiplication by $`T_j`$ is monic of degree $`n_j`$, and Cayley--Hamilton gives an isomorphism

```math
S_j=O[T_j]/(F_j(T_j)).
```

In the generic fibre $`S_j\otimes_O\mathbb C=\mathbb C^{n_j}`$, this one generator must have distinct values $`t_s`$, one at every generic torsion point in that component. They are integral over $`O`$ and belong to $`\mathbb C`$, hence belong to $`O`$ by integral closedness; their reductions are zero. Consequently

```math
F_j(T)=\prod_{s\text{ in component }j}(T-t_s).
```

For any subset $`C`$ of generic points of $`H`$, its schematic closure $`D_C\subset H`$ has in component $`j`$ the equation

<a id="eq-p76.19"></a>

```math
\prod_{s\in C_j}(T_j-t_s)=0.\qquad\text{(p76.19)}
```

Indeed the indicated monic factor divides $`F_j`$, its quotient algebra is free of rank $`|C_j|`$, and its generic fibre is precisely that subset; flatness makes that generic fibre scheme-theoretically dense. Components with $`C_j=\varnothing`$ are empty. The closure $`D_C`$ is also closed in the abelian scheme, since $`H`$ is closed.

Let $`B`$ be a local $`k`$-algebra, let $`\pi:B\to k`$ be its specified $`k`$-point, and let $`y\in A_k(B)`$ be killed by $`a_0^M`$. It lies in the component $`j`$ of its residue point. Set $`\tau=T_j(y)\in\ker\pi`$. For a finite injectively labelled family $`C`$ of $`w`$-torsion points, put $`e=|C_j|`$, the number reducing to $`\pi(y)`$. Equation [(p76.19)](#eq-p76.19) reduces in this component to $`T_j^e=0`$.

Let $`\psi:A_O\to A'_O`$ be any isogeny, let $`G:B\to B'`$ be any ring map, and interpret all points after this base change. If every member of $`C`$ lies in $`\ker\psi`$, the morphism $`\psi`$ vanishes on $`D_C`$: it does so on its generic fibre and this finite free scheme has dense generic fibre. Thus

<a id="eq-p76.20"></a>

```math
(G\tau)^e=0\quad\Longrightarrow\quad\psi(Gy)=0.\qquad\text{(p76.20)}
```

Conversely suppose $`\upsilon u=y`$, that $`\psi(u)=0`$, and that multiplication by $`\upsilon\in\mathcal O_E`$ sends every labelled generic point of $`\ker\psi`$ to a member of $`C`$. The finite flat scheme $`\ker\psi`$ has reduced generic fibre in characteristic zero. Therefore its generic points separate its functions: after tensoring with $`\mathbb C`$ its algebra is a product of copies of $`\mathbb C`$, and flatness injects its original algebra into this product. The morphism $`[\upsilon]:\ker\psi\to A_O`$ consequently factors through the closed subscheme $`D_C`$, since each defining equation vanishes on every generic point. Applying that factorization to $`u`$ and then [(p76.19)](#eq-p76.19) gives

<a id="eq-p76.21"></a>

```math
\psi(u)=0\quad\Longrightarrow\quad (G\tau)^e=0.\qquad\text{(p76.21)}
```

These arguments are valid for arbitrary $`B'`$; they do not require it to be reduced or local. If $`e=0`$, the relevant component of $`D_C`$ is empty and the condition in [(p76.21)](#eq-p76.21) is impossible over a nonzero ring; [(p76.20)](#eq-p76.20) has the same interpretation $`1=0`$. Thus zero exponents cause no exception. The same $`\tau`$ was chosen before $`\psi,C,G,\upsilon,u`$; only the exponent changes. Equations [(p76.20)](#eq-p76.20)--[(p76.21)](#eq-p76.21) are precisely the two implications of the source kernel-parameter statement, including its uniformity and reduction-fibre exponent. No finite-flat-kernel comparison declaration was assumed.


<a id="proof-77"></a>

### 77. The subspace-lattice cancellation once the geometric dependence is known

The final combinatorial step of the congruence relation has no further geometric input. Let $`F=\mathcal O_E/w`$, $`q=|F|`$, and $`V_F=F^a`$. For a subspace $`A`$, write $`r(A)=\dim_F A`$. Suppose geometric special-fibre neighbours $`y_A`$ after their prescribed Frobenius powers depend only on $`A+W`$, for one fixed nonzero subspace $`W\subset V_F`$. We prove the required formal-sum identity with its exact coefficients.

The Moebius value from zero to $`A`$ in the subspace lattice is

```math
\mu(0,A)=(-1)^{r(A)}q^{\binom{r(A)}2}.
```

To verify it, the recursion for a nonzero $`m`$-dimensional space is the Gaussian binomial identity

```math
\sum_{j=0}^m{m\brack j}_q(-1)^jq^{\binom j2}
=\prod_{i=0}^{m-1}(1-q^i)=0,
```

obtained by expanding the product successively using the recursion for Gaussian binomial coefficients. For $`B\supset W`$ put $`c_B=\sum_{A+W=B}\mu(0,A)`$. For any $`U\supset W`$,

```math
\sum_{W\subset B\subset U}c_B
=\sum_{A\subset U}\mu(0,A)=0,
```

because $`U`$ is nonzero. Induction in the finite interval $`[W,V_F]`$ gives $`c_B=0`$ for every $`B`$. Grouping a formal sum by $`A+W`$ therefore proves

<a id="eq-p77.22"></a>

```math
\sum_{A\subset V_F}(-1)^{r(A)}q^{\binom{r(A)}2}[y_A]=0.\qquad\text{(p77.22)}
```

If $`q=p^f`$, the neighbour in the model is twisted by $`\mathrm{Frob}_p^{(a-r(A))f}`$, exactly the same as $`\mathrm{Frob}_q^{a-r(A)}`$. Hence [(p77.22)](#eq-p77.22) has exactly the exponents and coefficients in the congruence field of the geometric model. This paragraph is conditional only on the stated geometric dependence; it does not assert that dependence. A proof after an algebraically closed residue-field extension descends to the original field-valued formal sum, since extension to a field is faithfully flat and the target scheme is separated, so distinct original points remain distinct.


<a id="proof-78"></a>

### 78. Extend the Hecke isogenies over the good-place arcs

We use the actual rank-one valuation rings from [§49](#proof-49) (constructing a real-valued valuation arc with its centre) and [§70](#proof-70) (reduced projective graph closures, their analytic charts and arcs). Their fraction field is $`\mathbb C`$, and their abelian schemes are projective and smooth, so every hypothesis in the following graph argument applies. It removes the residue-characteristic-zero restriction in [§73](#proof-73) (complex-point coverage by reconstruction of transported objects); the special graph itself is not claimed smooth. A generic Hecke homomorphism is algebraic because its analytic graph in the product of projective abelian varieties is compact analytic and hence algebraic. The following argument then extends it.

#### Closure, presentation and fibre dimension

Let Gamma be the schematic closure of its graph in A×_V B. It is projective over V. On every affine open its coordinate algebra injects into that of the generic graph, by the definition of schematic closure. It is therefore V-torsionfree and V-flat, since torsionfree modules over a valuation ring are flat. It is of finite type, and a finite-type flat algebra over a valuation ring is finitely presented (the valuation-ring fact already verified for the characteristic-zero coverage argument at Stacks tag 053E). The projective flat finitely presented family has constant Hilbert polynomial on the connected Spec V; this can be checked after finite-presentation approximation to a Noetherian projective flat family. Thus every geometric fibre has dimension g=dim(A_K).

The closure is a group scheme: the product Gamma×_V Gamma is V-flat, and hence its generic fibre is schematically dense. Its generic group multiplication lands in the graph, so the pullback of the defining ideal of Gamma vanishes on that dense generic fibre and hence on the whole product. Inversion works the same way; the identity section lands in Gamma by closure. This checks group stability scheme-theoretically, including possible nonreduced special fibres.

#### All prime-to-residue-characteristic torsion sections lie in the closure

Fix a rational prime ell invertible in V, different from the residue characteristic if that is positive. For each r>=1, A[ell^r] and B[ell^r] are finite étale over V. They are split over V because V is normal and K is algebraically closed. More explicitly, their finite étale coordinate algebras are normal finite V-algebras with generic algebras products of K; the primitive idempotents of those generic products are integral and therefore belong to the normal algebras. Each factor is a finite birational extension of V and equals V by integral closedness. Thus each torsion point is the generic fibre of a unique V-section.

One may also check splitting without invoking normality of the finite étale algebra. A finite étale algebra is finite free over the local ring V. Embed it into its generic split algebra K^d. Each coordinate of an element is integral over V and hence lies in V. In a V-basis the resulting inclusion into V^d has a matrix M. The finite étale trace pairing is perfect, and after embedding its Gram matrix is M^T M; thus det(M)^2, and hence det(M), is a unit. The inclusion is therefore an isomorphism onto V^d.

The generic homomorphism f_K maps A[ell^r]_K to B[ell^r]_K. This finite set map of the split schemes extends to V, and its section graphs lie in Gamma: the equations defining Gamma vanish generically on each such section, and V injects into K. Consequently, on every geometric residue fibre, the projection Gamma→A contains every ell-power torsion point of A.

These points are Zariski dense in an abelian variety over an algebraically closed field of characteristic different from ell. To verify this, let H be the reduced Zariski closure of their union. It is a closed subgroup. Its identity component H0 is an abelian subvariety, say of dimension d, and H has finitely many components. Each component either contains no ell^r-torsion or intersects that torsion in a coset of H0[ell^r], which has ell^(2rd) points. Since A[ell^r] has ell^(2rg) points, containment would imply ell^(2rg)<=#pi0(H)*ell^(2rd) for every r. Hence d>=g and H=A. This proves the density used here by explicit cardinality comparison.

#### Finiteness and normality finish the extension

For each geometric fibre the projection $`\Gamma_s\to A_s`$ is a proper group homomorphism. Its image is closed and contains the dense torsion family, so it is surjective. Both fibres have dimension g. Every nonempty fibre of this group homomorphism is a translate of its kernel, even if the kernel is nonreduced, and therefore its kernel has dimension zero. Thus the projection has finite fibres at every geometric point. It is proper and of finite presentation, hence finite.

Gamma is integral: its generic graph is integral and schematically dense; the closure is irreducible, and its flatness/injection into the reduced generic fibre makes it reduced. The target A is normal, since it is smooth over the normal valuation ring V (locally a smooth affine chart is étale over a localization of a polynomial algebra over the integrally closed domain V, and normality is preserved under these operations). The finite projection Gamma→A is generically an isomorphism. On an affine open of A its finite algebra therefore lies inside the common function field and is integral over the normal coordinate ring; it equals that ring. Hence Gamma→A is an isomorphism.

Composing its inverse with Gamma→B supplies an actual V-homomorphism extending f_K. Uniqueness follows because A_K is schematically dense in A and B is separated. This establishes extension in residue characteristic p without invoking Cartier smoothness in characteristic p.

#### Isogenies and labelled structure

If f_K is an isogeny, choose its generic quasi-inverse g_K and a positive integer n with g_K f_K=[n] and f_K g_K=[n]. Apply the same extension argument to g_K. The two identities extend by generic density and separatedness. On every geometric fibre f_s and g_s therefore have finite kernels (contained in the kernels of [n]) and are surjective, since [n] is surjective. Thus f is proper with finite fibres and hence finite. Every f_s is flat: generic flatness over the algebraically closed residue field gives a nonempty open flat locus, and translation in the source and its image translation in the target carry a flat point to any other point. The open flat locus therefore contains every closed point and is the whole fibre. Since A and B are flat over V and the morphism is finitely presented, the fibrewise flatness criterion makes f flat. It is consequently a finite flat isogeny over V.

Commutation with O_E action, prescribed identities among several generic isogenies, compatibility with full labelled torsion and equality of pairing/marking morphisms extend whenever they are identities between the resulting morphisms of these schemes: equality holds on the dense generic fibre, and the respective targets are separated. In particular the neighbour isogenies used by the marked model extend simultaneously and preserve their specified compositions. No independence or smoothness of the graph's special kernel was inserted as an extra hypothesis.


<a id="proof-79"></a>

### 79. Frobenius-twisted kernels and the geometric congruence relation

We now prove the geometric dependence needed in [§77](#proof-77) (the subspace-lattice cancellation once the geometric dependence is known). Fix a safe place $`w`$, an algebraically closed good-centre residue field $`k`$ of characteristic $`p`$, and an arc simultaneously carrying the original datum and all its Hecke neighbours indexed by $`F`$-subspaces $`A\subset F^a`$, where $`F=\mathcal O_E/w`$ and $`q=|F|=p^f`$. [§78](#proof-78) (extend the Hecke isogenies over the good-place arcs) extends their generic homomorphisms to finite flat isogenies $`\psi_A`$ over this one valuation ring. The generic torsion formula is multiplication by $`H_{w,A}^{-1}`$, where $`H_{w,A}`$ is the normalized adelic Hecke matrix explicitly specified in [(p90.A11)](#eq-p90.A11). Its $`w`$-component has kernel exactly $`A`$ under the residue-torsion identification of [§63](#proof-63) (a finite flat torsion projector and its parameter count). At every other place above the same place of $`K_0`$ as $`w`$, it is the identity. Indeed the elementary-divisor representative at $`w`$ is the matrix whose residual kernel is $`A`$, and the adelic Hecke matrix has identity components away from $`w`$ and the conjugate place of $`K_0`$. These statements extend as identities of labelled sections by separatedness.

Here are the ordinary abelian-variety facts about polarization and formal groups used in this step. For an abelian scheme, a normalized line-bundle class defines a homomorphism to its dual by $`x\mapsto t_x^*L\otimes L^{-1}`$; the dual is separated. Consequently equality of such homomorphisms can be checked on a schematically dense generic fibre. For a positive integer $`m`$, Cartier duality for the multiplication isogeny gives a perfect pairing between $`A[m]`$ and $`A^\vee[m]`$. Composing with a polarization of degree prime to $`p`$ gives a perfect pairing on $`A[p^n]`$. The action-adjoint identity implies that the factors at $`\mathfrak v`$ and $`\bar{\mathfrak v}`$ are paired perfectly and all other prime pairs are orthogonal. This last assertion can also be checked by inserting complementary idempotents from $`\mathcal O_E\otimes\mathbb Z_p`$ into the two arguments. Finally the formal completion of a smooth group of dimension $`h`$ has ring $`k[[t_1,\ldots,t_h]]`$. An integral idempotent action splits it as a product; the dimension of each factor is its Lie rank. These are general duality and formal-completion facts, with no Shimura-model or congruence assertion among their hypotheses.

The polarization identity of the generic Hecke map is

<a id="eq-p79.23"></a>

```math
\psi_A^*[N_A]=q^{r(A)}[N],\qquad r(A)=\dim_F A.\qquad\text{(p79.23)}
```

We first establish [(p79.23)](#eq-p79.23) on the generic fibre. Put $`r=r(A)`$ and $`g=H_{w,A}=s(\upsilon_w)^{-r}j_w(g_A)`$ as in [(p90.A11)](#eq-p90.A11). The factor $`j_w(g_A)`$ is unitary ($`j_w(g_A)^*j_w(g_A)=I`$), while the central scalar $`s(\upsilon_w)`$ acts by $`\overline{i(\upsilon_w)}I_a`$. Because the prime below $`w`$ splits in $`K_0/\mathbb Q`$ with residue field $`\mathbb F_p`$, the scalar norm $`\upsilon_w\cdot\overline{\upsilon_w}\in\mathbb A_{\mathbb Q,f}^\times`$ has $`p`$-adic valuation $`f`$ (where $`q=p^f`$) and valuation $`0`$ at every other finite prime. Hence $`g^*g=p^{-fr}uI=q^{-r}uI`$ with $`u\in\widehat{\mathbb Z}^\times`$, giving similitude factor $`c=q^{-r}`$ and integer multiplier $`c^{-1}=q^r`$. By the signed-frame multiplier calculation in [§73(B)](#proof-73), the generic Riemann forms satisfy $`\psi_A^*R_{xH_{w,A}}=q^rR_x`$. Consequently, on the generic fibre, the normalized difference $`\psi_A^*[N_A]-q^r[N]`$ has zero Riemann form and therefore zero Picard pairing (by [§73(A2)](#proof-73)). Both $`\psi_A^*[N_A]`$ and $`q^r[N]`$ satisfy the diagonal class law $`F_N(y)=P_N(\beta y,y)`$ of [§51](#proof-51) (the padded line-bundle comparisons and all three class laws) by $`\mathcal O_E`$-linearity of $`\psi_A`$ and additivity, so subtracting gives $`\psi_A^*[N_A]-q^r[N]=0`$ on the generic fibre.

Identity [(p79.23)](#eq-p79.23) now extends to the normalized classes over the valuation ring. To see this, form the difference of the two normalized line bundles. Its associated homomorphism to the dual vanishes generically, hence vanishes over the base by separatedness. Thus it has zero polarization pairing; the diagonal class identity $`F_N(y)=P_N(\beta y,y)`$, already proved in [§51](#proof-51) (the padded line-bundle comparisons and all three class laws) for both bundles and preserved by the integral-linear map, makes its normalized class zero. Its value on the zero section is a line on the local valuation base, hence trivial. This proves [(p79.23)](#eq-p79.23) over the arc without assuming the class-extension field of the source's isogeny declaration.

Let $`B`$ be the special original abelian variety and $`B_A`$ its neighbour. Set

```math
h_A=a-r(A),\quad C_A=B_A^{(q^{h_A})},\quad
f_A=\mathrm{Frob}_{q}^{h_A}\circ(\psi_A)_k:B\longrightarrow C_A,\quad \mu=q^a.
```

Relative Frobenius pulls back a bundle to its $`q^{h_A}`$th power, so [(p79.23)](#eq-p79.23) gives

<a id="eq-p79.24"></a>

```math
f_A^*[N_{C_A}]=\mu[N].\qquad\text{(p79.24)}
```

Every embedding bundle in this family has the same degree, by the flat Hilbert polynomial established earlier. Taking top intersections in [(p79.24)](#eq-p79.24) therefore gives $`\deg f_A=\mu^{\dim B}`$. The theta index is a unit at $`w`$, and [§66](#proof-66) (pairing preservation and removal of the second scalar)'s theta-group argument says it kills the kernel of the polarization of $`N`$. That polarization consequently has degree prime to $`p`$. The kernel $`K_A=\ker f_A`$ is $`p`$-primary, is killed by $`\mu`$, and is a maximal isotropic subgroup of $`B[\mu]`$ for the just described perfect pairing. Indeed [(p79.24)](#eq-p79.24) makes the pairing trivial on $`K_A`$: the pullback bundle has its canonical trivial kernel action. Its order is $`\mu^{\dim B}`$, whose square is the order of $`B[\mu]`$. A subgroup's annihilator in a perfect finite-flat pairing has complementary order, so inclusion in its annihilator is equality. The killing assertion also follows directly from $`f_A^\vee\lambda_{N_{C_A}}f_A=\mu\lambda_N`$, since $`\lambda_N`$ is invertible on $`p`$-primary torsion.

We compute the factors of $`K_A`$ at places of $`E`$ above the chosen place of $`K_0`$. The good-prime splitting makes that place distinct from its conjugate. The signature identity says that the Lie algebra of the sum of these primary factors is exactly the distinguished one-dimensional line, and $`\mathcal O_E`$ acts on it through $`\rho:\mathcal O_E\to F\subset k`$. Thus the $`w`$-factor has a one-dimensional connected formal part, and all the other factors on this side are etale. This decomposition is obtained by the compatible Chinese-remainder idempotents on $`B[p^n]`$; on formal completions they converge to the corresponding product projections. On the complementary formal factors the Lie rank is zero, so their completed rings are $`k`$, which is the asserted etaleness. On the $`w`$-factor the completed ring is $`k[[t]]`$, with an arbitrary parameter $`t`$.

Let

```math
\rho_T:F^a\longrightarrow B[w](k)
```

be reduction of the full labelled $`w`$-torsion, and put $`W=\ker\rho_T`$. [§63](#proof-63) (a finite flat torsion projector and its parameter count) proves that this is a nonzero $`F`$-subspace. The $`w`$-primary part of $`\ker(\psi_A)_k`$ is the special fibre of the flat closure of the generic points labelled by $`A`$. This closure assertion follows from finite flatness of the isogeny and the generic-kernel formula: the primary component is a finite free direct factor, its generic fibre consists of exactly those points, and hence it is their schematic closure. [§76](#proof-76) (finite-flat kernel comparison by a single monogenic parameter) identifies its ideal at every point of its support with

<a id="eq-p79.25"></a>

```math
(t^{e_A}),\qquad e_A=|A\cap W|=q^{\dim_F(A\cap W)},\qquad\text{(p79.25)}
```

inside the one-dimensional formal $`w`$-factor; the support is $`\rho_T(A)`$. One may use any parameter here: the formal ring is a [discrete valuation ring](../library/stacks_etale_descent_specialization/definitions/lib_stacks_discrete_valuation_ring.md), so a quotient of length $`e_A`$ has precisely that ideal. This is also an immediate application of the monic-product closure [(p76.19)](#eq-p76.19).

Relative $`q^{h_A}`$-Frobenius on a one-dimensional formal smooth group pulls the parameter ideal back to its $`q^{h_A}`$th power. Composing with $`\psi_A`$ therefore multiplies the order in [(p79.25)](#eq-p79.25) by $`q^{h_A}`$. Frobenius is radicial, so it changes no support. Consequently the $`w`$-primary factor of $`K_A`$ has support $`\rho_T(A)`$ and the ideal at each support point is

<a id="eq-p79.26"></a>

```math
\left(t^{q^{h_A}e_A}\right)
=\left(t^{q^{a-\dim_F\rho_T(A)}}\right).\qquad\text{(p79.26)}
```

At all the other places on this side, the kernel is zero: the generic Hecke kernel there is zero, its flat closure is zero, and Frobenius is an isomorphism on the etale primary group. Thus the entire kernel on this side is determined by $`\rho_T(A)`$. If $`A+W=A'+W`$, these images are equal, so all these primary factors of $`K_A`$ and $`K_{A'}`$ are equal by [(p79.26)](#eq-p79.26). Maximal isotropy now identifies their conjugate primary factors too: each is the annihilator of the corresponding factor on this side. The primes above $`p`$ occur in these two disjoint sides because $`p`$ splits in $`K_0`$. There are no remaining primary factors. We obtain the scheme-theoretic equality

<a id="eq-p79.27"></a>

```math
K_A=K_{A'}\quad\text{whenever }A+W=A'+W.\qquad\text{(p79.27)}
```

#### Quotient isogenies and line-class data

Work over the algebraically closed residue field $`k`$, of any positive characteristic $`p`$, including $`p=2`$. Write

```math
C=C_A,\qquad C'=C_{A'},\qquad f=f_A:B\longrightarrow C,
\qquad f'=f_{A'}:B\longrightarrow C',\qquad \mu=q^a>0.
```

The direct inputs are the following already written conclusions of [§79](#proof-79) (Frobenius-twisted kernels and the geometric congruence relation):

1. $`B,C,C'`$ are abelian varieties with their integral $`\mathcal O_E`$-actions. The maps $`f,f'`$ are finite faithfully flat, $`\mathcal O_E`$-linear isogenies.
2. Their finite subgroup-scheme kernels agree, as in [(p79.27)](#eq-p79.27). They are killed by $`\mu`$. Thus quotient descent gives the unique isomorphism

   $`\displaystyle j:C\xrightarrow{\sim}C',\qquad jf=f'.`$

3. Their actual embedding line bundles, denoted here $`L_B,L,L'`$, satisfy [(p79.24)](#eq-p79.24):

   <a id="eq-p79.P1"></a>

   $`\displaystyle [f^*L]=\mu[L_B]=[f'^*L']\quad\text{in }\mathrm{Pic}(B). \qquad\text{(p79.P1)}`$

4. For the particular integral endomorphism $`\beta`$ fixed in [§51](#proof-51) (the padded line-bundle comparisons and all three class laws), both $`L`$ and $`L'`$ obey its diagonal class law over **every** test scheme. With

```math
F_H(z)=[z^*H]-[0_Y^*H],\qquad
P_H(x,y)=F_H(x+y)-F_H(x)-F_H(y),
```

this law is

<a id="eq-p79.P2"></a>

```math
F_L(z)=P_L(\beta z,z),\qquad
F_{L'}(z')=P_{L'}(\beta z',z').
\qquad\text{(p79.P2)}
```

Here $`x,y,z:Y\to C`$ and $`z':Y\to C'`$ are arbitrary morphisms, and the classes are in $`\mathrm{Pic}(Y)`$. The laws hold on the Frobenius-twisted varieties because [§51](#proof-51) (the padded line-bundle comparisons and all three class laws) established line-class identities universally, and a Frobenius twist is base change of the line bundle, action, and identities together. This assertion does not identify any two coefficient maps or any marked sections.

The ordinary duality framework used below is: the dual abelian variety represents rigidified algebraically trivial line bundles, with its normalized Poincare bundle; a line bundle $`H`$ has the homomorphism $`\lambda_H:x\mapsto[t_x^*H\otimes H^{-1}]`$ to the dual; multiplication by a nonzero integer on an abelian variety is finite faithfully flat. These are general abelian-variety facts, not the source's project-specific congruence declaration or an additional result premise. The cancellation and the passage back to the actual theta class are proved below.

<a id="proof-79-part-1"></a>

#### 1. Integral linearity of the quotient isomorphism

For $`c\in\mathcal O_E`$, let $`\alpha_B(c),\alpha_C(c),\alpha_{C'}(c)`$ be its actions. Then

```math
j\alpha_C(c)f=jf\alpha_B(c)=f'\alpha_B(c)
=\alpha_{C'}(c)f'=\alpha_{C'}(c)jf.
```

The map $`f`$ is faithfully flat and surjective, so equality of the two actual morphisms after composition with $`f`$ implies

<a id="eq-p79.P3"></a>

```math
j\alpha_C(c)=\alpha_{C'}(c)j.
\qquad\text{(p79.P3)}
```

In particular $`j\beta_C=\beta_{C'}j`$. This is descent/cancellation of morphisms, not cancellation in a Picard group.

<a id="proof-79-part-2"></a>

#### 2. Torsion-free homomorphisms, including characteristic 2

For abelian varieties $`X,Y`$ over $`k`$, the group $`\mathrm{Hom}_k(X,Y)`$ has no nonzero integer torsion. Indeed, if $`[n]_Y u=0`$ for $`n>0`$, the homomorphism $`u`$ factors through the finite group scheme $`Y[n]`$. A morphism from the reduced scheme $`X`$ to this finite scheme factors through $`Y[n]_{\mathrm{red}}`$: nilpotent functions pull back to zero. Over algebraically closed $`k`$, this reduced finite scheme is a disjoint union of points. Connectedness of $`X`$ makes the morphism constant, and its value at zero is zero. Thus $`u=0`$.

This argument does not suppose that $`Y[n]`$ is reduced or that $`n`$ is invertible in $`k`$. In particular it applies when $`n`$ is a power of $`p=2`$.

We will also use an explicit integral quasi-inverse for $`f`$. Since $`\ker f\subseteq B[\mu]`$, the map $`[\mu]_B`$ is equal on the two projections of the kernel relation $`B\times_C B`$: the projections differ by an element of $`\ker f`$. Faithfully flat descent therefore supplies

```math
g:C\longrightarrow B,\qquad gf=[\mu]_B.
```

Its group-homomorphism property follows after the faithfully flat cover $`f\times f`$. Moreover

```math
(fg)f=f[\mu]_B=[\mu]_C f,
```

so $`fg=[\mu]_C`$ by cancellation of $`f`$. On dual varieties this gives

<a id="eq-p79.P4"></a>

```math
g^\vee f^\vee=[\mu]_{C^\vee}.
\qquad\text{(p79.P4)}
```

<a id="proof-79-part-3"></a>

#### 3. Equality of polarizations

For any homomorphism $`u:X\to Y`$ and line bundle $`H`$ on $`Y`$,

<a id="eq-p79.P5"></a>

```math
\lambda_{u^*H}=u^\vee\lambda_Hu.
\qquad\text{(p79.P5)}
```

To check the formula, use $`u\circ t_x=t_{u(x)}\circ u`$: the line defining its left side at $`x`$ is $`u^*(t_{u(x)}^*H\otimes H^{-1})`$. The dual map $`u^\vee`$ is precisely pullback of the algebraically trivial line class. The same verification works on families, hence gives equality of homomorphisms. Tensor products add the homomorphisms $`\lambda_H`$.

Set

```math
D=j^\vee\lambda_{L'}j-\lambda_L:C\longrightarrow C^\vee.
```

By [(p79.P1)](#eq-p79.P1), [(p79.P5)](#eq-p79.P5), and $`jf=f'`$, we have an equality of actual homomorphisms

```math
f^\vee Df
=f'^\vee\lambda_{L'}f'-f^\vee\lambda_L f
=\mu\lambda_{L_B}-\mu\lambda_{L_B}=0.
```

Cancel $`f`$ on the right as a faithfully flat morphism to obtain $`f^\vee D=0`$. Composing on the left with $`g^\vee`$ and using [(p79.P4)](#eq-p79.P4) gives $`[\mu]_{C^\vee}D=0`$. [§79.2](#proof-79-part-2) proves $`D=0`$. Consequently

<a id="eq-p79.P6"></a>

```math
j^\vee\lambda_{L'}j=\lambda_L.
\qquad\text{(p79.P6)}
```

This establishes equality of polarizations. It does not yet identify $`j^*L'`$ and $`L`$: equality of $`\lambda`$ can leave an algebraically trivial line-bundle factor.

<a id="proof-79-part-4"></a>

#### 4. From the dual homomorphism to the normalized class pairing

We spell out this step because [(p79.P6)](#eq-p79.P6) alone must not be confused with cancellation of Picard-valued expressions.

For an abelian variety $`X`$ and a line bundle $`H`$ on it, let $`e:\mathrm{Spec}k\to X`$ and $`\pi:X\to\mathrm{Spec}k`$ be zero and the structure map. The normalized bundle

```math
H^0=H\otimes\pi^*(e^*H)^{-1}
```

has its canonical rigidification at zero. On $`X\times X`$, with addition $`m`$ and projections $`p_1,p_2`$, form

<a id="eq-p79.P7"></a>

```math
\mathcal Q_H=m^*H^0\otimes p_1^*(H^0)^{-1}
\otimes p_2^*(H^0)^{-1}.
\qquad\text{(p79.P7)}
```

It is canonically trivialized on both axes. For $`x,y:Y\to X`$, direct substitution shows

<a id="eq-p79.P8"></a>

```math
[(x,y)^*\mathcal Q_H]
=[(x+y)^*H]-[x^*H]-[y^*H]+[0_Y^*H]
=P_H(x,y).
\qquad\text{(p79.P8)}
```

Let $`\mathscr P_X`$ be the Poincare bundle on $`X\times X^\vee`$, normalized along both zero axes, with the convention that its restriction at $`\xi\in X^\vee`$ is the rigidified line bundle represented by $`\xi`$. Regard $`\mathcal Q_H`$ as a family of rigidified line bundles on the first copy of $`X`$, parametrized by the second. At a parameter $`y`$ its underlying relative Picard class is

```math
[t_y^*H\otimes H^{-1}]=\lambda_H(y).
```

The extra $`p_2`$-factor in [(p79.P7)](#eq-p79.P7) is exactly the correction that rigidifies this family along the zero section of the first factor. Thus the representing property of the dual, applied to this rigidified family, gives

<a id="eq-p79.P9"></a>

```math
\mathcal Q_H\simeq
(\mathrm{id}_X\times\lambda_H)^*\mathscr P_X.
\qquad\text{(p79.P9)}
```

This is an isomorphism of the normalized bundles, not just equality of their restrictions to geometric points. There is no residual bundle from the parameter scheme: a base-bundle factor would restrict along the zero section of the first factor to that same factor and is removed by its prescribed rigidification. Formula [(p79.P9)](#eq-p79.P9) equips $`\mathcal Q_H`$ with the normalized biextension structure, and shows directly that it is determined by $`\lambda_H`$.

Apply this with $`X=C`$ and $`H=j^*L'`$ and $`H=L`$. By [(p79.P5)](#eq-p79.P5)--[(p79.P6)](#eq-p79.P6), their homomorphisms to $`C^\vee`$ agree. Hence [(p79.P9)](#eq-p79.P9) identifies their normalized biextensions, and [(p79.P8)](#eq-p79.P8) gives, for every $`k`$-scheme $`Y`$ and all $`x,y:Y\to C`$,

<a id="eq-p79.P10"></a>

```math
P_{L'}(jx,jy)=P_{j^*L'}(x,y)=P_L(x,y)
\quad\text{in }\mathrm{Pic}(Y).
\qquad\text{(p79.P10)}
```

Thus the required pairing preservation holds universally, including nonreduced test schemes. It was obtained by first identifying homomorphisms and normalized Poincare bundles; no injectivity of pullback on Picard groups has been asserted.

<a id="proof-79-part-5"></a>

#### 5. The diagonal law recovers the actual theta line class

For any $`z:Y\to C`$, equations [(p79.P2)](#eq-p79.P2), [(p79.P3)](#eq-p79.P3), and [(p79.P10)](#eq-p79.P10) give

<a id="eq-p79.P11"></a>

```math
\begin{aligned}
F_{j^*L'}(z)
&=F_{L'}(jz)\\
&=P_{L'}(\beta_{C'}jz,jz)\\
&=P_{L'}(j\beta_Cz,jz)\\
&=P_L(\beta_Cz,z)\\
&=F_L(z).
\end{aligned}
\qquad\text{(p79.P11)}
```

Take $`Y=C`$ and $`z=\mathrm{id}_C`$. Since $`j`$ preserves zero, [(p79.P11)](#eq-p79.P11) is precisely

<a id="eq-p79.P12"></a>

```math
[j^*L']-[L]
=\pi^*\bigl([e'^*L']-[e^*L]\bigr).
\qquad\text{(p79.P12)}
```

Equivalently the normalized line bundles satisfy

<a id="eq-p79.P13"></a>

```math
j^*\bigl(L'\otimes\pi'^*(e'^*L')^{-1}\bigr)
\simeq L\otimes\pi^*(e^*L)^{-1}.
\qquad\text{(p79.P13)}
```

Every line on $`\mathrm{Spec}k`$ is trivial, so [(p79.P12)](#eq-p79.P12) implies the actual equality

<a id="eq-p79.P14"></a>

```math
[j^*L']=[L]\quad\text{in }\mathrm{Pic}(C).
\qquad\text{(p79.P14)}
```

One can choose the isomorphism [(p79.P13)](#eq-p79.P13) to respect the canonical rigidifications at zero: start with any isomorphism and rescale by its nonzero scalar at zero. It is then unique, because $`H^0(C,\mathcal O_C)^\times=k^\times`$. An unnormalized isomorphism in [(p79.P14)](#eq-p79.P14) depends on a choice of identification of the zero fibres, as expected; its existence and the line class are unambiguous.

For another view of the eliminated ambiguity, put $`M=j^*L'\otimes L^{-1}`$. Polarization equality gives $`\lambda_M=0`$, and [(p79.P9)](#eq-p79.P9) gives $`P_M=0`$. Subtracting the two diagonal laws gives $`F_M(z)=P_M(\beta z,z)=0`$, which is exactly [(p79.P12)](#eq-p79.P12). Thus the diagonal law removes every possible algebraically trivial factor, including any $`2`$-torsion factor that a symmetry condition alone would fail to remove. No argument divides by $`2`$, takes a square root, or supposes that torsion group schemes are etale.

#### Actual data, maps, and their domains

Write $`O`$ for the single valuation ring of the arc, with fraction field the chosen complex field, and $`red:O \to  k`$ for its residue homomorphism into the algebraically closed field of characteristic $`p`$. All neighbours are over this same ring. Write $`A_0`$ for the arithmetic localization called $`A`$ in [§9](#proof-9) (arithmetic PEL data, including the finite cut degree), to distinguish it from a subspace $`A \subset F^a`$. Put

```math
M=(\mathbb A_{E,f}/\widehat{\mathcal O}_E)^a,
\qquad M[\mathfrak n]=\{l\in M:\mathfrak n l=0\},
\qquad F=\mathcal O_E/w,\quad q=|F|.
```

The source the theta family (the construction just specified) is over an $`\mathcal O_E`$-scheme $`S`$. Its level map is $`\eta:M[n] \to  \mathrm{sections}(A/S)`$, $`\mathcal O_E`$-linear. An object $`y:\mathrm{Spec} O \to  S`$ has $`B_y=y^*A`$ and level sections $`\eta_y(l)=y^*\eta(l)`$. Write $`\sigma_S:S\to\mathrm{Spec}\mathcal O_E`$ for the structure morphism. The coefficient map satisfies

```math
\rho_y:\mathcal O_E\longrightarrow O,
\qquad \mathrm{Spec}(\rho_y)=\sigma_S\circ y.
```

Full torsion structure is an injective $`\mathcal O_E`$-linear map $`\tau_y:M \to  B_y(O)`$ extending $`\eta_y`$. Its extra Weil condition says: for each ring map $`\iota:O \to  C`$ there is a unit $`\epsilon \in \widehat{\mathbb Z}^{\times}`$ such that, whenever $`m[v]=m[z]=0`$, any lifts of translations by $`\tau_y([v]),\tau_y([z])`$ to $`N_y^m`$ commute on coordinates by a scalar $`c \in O`$ satisfying

```math
\iota(c)=\psi_f\bigl(\epsilon m\,(R^2\xi)\,z^*v\bigr).
```

The unit $`\epsilon`$ may depend on $`\iota`$; it is not an extra chosen coefficient homomorphism of the special object. Injectivity of the full structure over $`O`$ is not claimed after reduction. The finite theta structure below, rather than an unreduced injective full structure, is what enters coordinate separation.

For comparison, the exact a level isomorphism definition (the construction just specified) for $`(x,\lambda,P)`$ and $`(x',\lambda',P')`$ requires a rational matrix $`z`$ with $`x'^{-1}zx \in K`$, $`z \lambda z^{-1}=\lambda'`$, and $`zP_i-P'_i \in \Lambda_{x'}`$. It does not assert that an arbitrary quotient isomorphism is a level isomorphism. We prove its needed geometric level consequence directly below.

Let $`H_A=H_{w,A}`$ and $`b_A=b.(H_A,1)`$. The definition of the action on moduli data (the construction just specified) is exactly

<a id="eq-p79.M1"></a>

```math
b_A=(xH_A,\lambda,(P_i)_i).
\qquad\text{(p79.M1)}
```

Thus it changes the frame and leaves each free vector itself unchanged. By the actual-point condition (the construction just specified), the complex fibre point has coordinates $`\tau_y(t)`$ for the indicated nonzero auxiliary torsion labels and $`\pi_y(P_i)`$ for its free labels. For the marked-neighbour comparison below, the auxiliary level is $`m=1`$, so there are no nonzero auxiliary torsion labels; the original $`n`$-level is still part of the base theta object.

#### Why the original level labels have one common source

The lattice model for $`x`$ is $`V/\Lambda_x`$, with $`\Lambda_x=E^a intersect x \widehat{\mathcal O}_E^a`$. Since $`H_A^{-1}`$ is integral at every finite place, $`\Lambda_x \subset \Lambda_{xH_A}`$. The map induced by the identity on the real period space is therefore the quotient isogeny

<a id="eq-p79.M2"></a>

```math
\psi_A:V/\Lambda_x\longrightarrow V/\Lambda_{xH_A},
\qquad \psi_A\pi_x(P)=\pi_{xH_A}(P).
\qquad\text{(p79.M2)}
```

When the period maps have different coordinate spaces, the same map is $`Q_A Q^{-1}`$; the common argument $`P`$ belongs to the original real-vector space. This is the actual construction described in the construction just specified: the linear lift is $`Q_A\mathrm{id}Q^{-1}`$. Formula [(p79.M2)](#eq-p79.M2) is an identity of this lattice quotient, not an inference from preservation of polarization. The already constructed arc extension of this generic map consequently satisfies it on the marked $`O`$-sections, since the target abelian scheme is separated and $`\mathrm{Spec} \mathrm{Frac}(O)`$ is schematically dense in $`\mathrm{Spec} O`$.

For any rational vector $`v`$, its label in the source is $`[x^{-1}v]`$; its label in the target after the identity map is $`[(xH_A)^{-1}v]`$. Therefore, writing $`[u]`$ for the adelic torsion class, the torsion formula is

<a id="eq-p79.M3"></a>

```math
\psi_A\tau_x([u])=\tau_{xH_A}([H_A^{-1}u]).
\qquad\text{(p79.M3)}
```

The rational formulas extend to all finite adelic $`u`$: rational vectors are dense in the finite adeles, both class maps to the discrete torsion quotient are locally constant, and the linear adelic transformation is continuous. This is also the construction behind the construction just specified; it is rederived here to specify the direction of the inverse matrix.

Here is the full safe-support argument, including level elements with other primary components above $`p`$. Set $`y=w below K_0`$. From the construction just specified, $`j_w(g)`$ has components $`g^{-T}`$ at $`w`$, conjugate $`g`$ at $`\bar w`$, and identity elsewhere. Also $`s(\upsilon_w^r)`$ has support only at primes of $`E`$ over $`\bar y`$: the norm of the local uniformizer idele has support at $`y`$, and the conjugation in $`s(b)=\overline{i(b)}I_a`$ conjugates that support. Consequently

<a id="eq-p79.M4"></a>

```math
(H_A^{-1})_u=1
\quad\text{unless }u=w\text{ or }u|\bar y.
\qquad\text{(p79.M4)}
```

This conclusion follows immediately on multiplying these two supported factors; no claim of identity at all primes above $`p`$ is needed. Safety is exactly

<a id="eq-p79.M5"></a>

```math
\mathfrak n\notin w,\qquad
\mathfrak n\notin u\quad\text{for every }u|\bar y.
\qquad\text{(p79.M5)}
```

Take $`l=[u] \in M[n]`$. In each completion where $`n`$ is a unit, $`n u`$ integral implies $`u`$ integral. At each exceptional component in [(p79.M4)](#eq-p79.M4), this applies by [(p79.M5)](#eq-p79.M5), and $`H_A^{-1}`$ is integral, so both $`u`$ and $`H_A^{-1}u`$ are integral. At every remaining component their difference is zero by [(p79.M4)](#eq-p79.M4). Thus $`H_A^{-1}u-u \in \widehat{\mathcal O}_E^a`$, proving **exactly**

<a id="eq-p79.M6"></a>

```math
[H_A^{-1}u]=[u]\quad(l=[u]\in M[\mathfrak n]).
\qquad\text{(p79.M6)}
```

This does not require the rational integer $`p`$ to be coprime to the whole level. Equations [(p79.M3)](#eq-p79.M3),[(p79.M6)](#eq-p79.M6), and $`\eta=\tau|M[n]`$ now give, for all original labels and all free indices,

<a id="eq-p79.M7"></a>

```math
\psi_A\eta_x(l)=\eta_{xH_A}(l),
\qquad \psi_A Q_i=Q_{A,i},
\qquad Q_i=\pi_x(P_i),\quad Q_{A,i}=\pi_{xH_A}(P_i).
\qquad\text{(p79.M7)}
```

These hold over the arc and hence on its special fibre. Every label on the right is the image of the **same source section**, with no relabelling depending on $`A`$.

#### Frobenius transport and every coefficient map required by separation

Let $`B`$ and $`B_A`$ be the special fibres, $`h_A=a-\dim_F A`$, and $`Q_A=q^{h_A}`$ (this $`Q_A`$ is a scalar, not a free section). Define

```math
C_A=B_A^{(Q_A)}=B_A\times_{\mathrm{Spec}k,F_k^{fh_A}}\mathrm{Spec}k,
\quad f_A=F_{B_A/k}^{fh_A}\psi_A:B\longrightarrow C_A.
```

For a section $`s:\mathrm{Spec} k \to  B_A`$, its base change is $`s^{(Q_A)}:\mathrm{Spec} k \to  C_A`$. Naturality of absolute Frobenius, or the affine rule $`r \otimes c \to  r^{Q_A}c`$ for relative Frobenius, gives

<a id="eq-p79.M8"></a>

```math
F_{B_A/k}^{fh_A}s=s^{(Q_A)}.
\qquad\text{(p79.M8)}
```

In particular the theta level inherited by the twisted object is precisely $`\eta_{C_A}(l)=\eta_{B_A}(l)^{(Q_A)}`$, with the same element $`l`$ in the fixed constant group. Equations [(p79.M7)](#eq-p79.M7),[(p79.M8)](#eq-p79.M8) become

<a id="eq-p79.M9"></a>

```math
f_A\bar\eta_x(l)=\eta_{C_A}(l),\qquad
f_A\bar Q_i=Q_{C_A,i}.
\qquad\text{(p79.M9)}
```

Now assume [(p79.27)](#eq-p79.27), and take its descended isomorphism $`j:C_A \to  C_{A'}`$ with $`j f_A=f_{A'}`$. Applying this identity to each common source section in [(p79.M9)](#eq-p79.M9) proves

<a id="eq-p79.M10"></a>

```math
j\eta_{C_A}(l)=\eta_{C_{A'}}(l),\qquad
jQ_{C_A,i}=Q_{C_{A'},i}.
\qquad\text{(p79.M10)}
```

The base coefficient maps also have an exact common source. Each torus model over the one arc has $`\rho_y(c)`$ mapping in its fraction field to the fixed complex embedding of $`c \in \mathcal O_E`$; this is exactly the defining the base-homomorphism identity field in the construction just specified. Injectivity $`O \to  \mathrm{Frac}(O)`$ proves all these homomorphisms $`\mathcal O_E \to  O`$ are equal, without a polarization argument. On reduction let $`\rho:\mathcal O_E \to  k`$ be their common map. Its kernel is $`w`$, so it factors as

```math
\mathcal O_E\twoheadrightarrow F\hookrightarrow k.
```

For the twisted object the source definition the coefficient map and base change give, for every $`c \in \mathcal O_E`$,

<a id="eq-p79.M11"></a>

```math
\rho_{C_A}(c)=\rho(c)^{Q_A}=\rho(c).
\qquad\text{(p79.M11)}
```

The second equality holds because every element of the embedded field $`\mathbb F_q`$ is fixed by $`q`$-Frobenius. Thus the complete $`\mathcal O_E`$ coefficient homomorphisms agree, not just their values on $`\beta`$. On the arithmetic localization $`A_0`$ of [§9](#proof-9), the homomorphism has the forced value $`\rho(c)/\rho(d)`$ on $`c/d`$; each $`\rho(d)`$ is nonzero, so [(p79.M11)](#eq-p79.M11) also proves equality on this entire arithmetic base. Integer coefficients are automatically fixed by Frobenius. These are exactly the coefficient maps in equality of theta-family points from their coordinate lists: the common composite to $`\mathrm{Spec} \mathcal O_E`$ (and hence to $`\mathrm{Spec} A_0`$ in the constructed family). No extension of $`\rho`$ to a separately chosen cyclotomic field is part of that definition.

There are in addition actual theta-law scalar coefficients; these are addressed next. It would be incorrect to infer that all roots of unity in $`k`$ are fixed by $`q`$ merely from [(p79.M11)](#eq-p79.M11). Also the infinitely many Weil scalars in the full-structure Weil-pairing identity are not an additional chosen coefficient map in equality of theta-family points from their coordinate lists; their role is the commutator characterization above. The required finite theta scalars are compared exactly, not discarded.

#### Odd theta cocycles, including the twisted roots of unity

Let $`T`$ be the finite theta index group of [§9](#proof-9) (arithmetic PEL data, including the finite cut degree), $`d=|T|`$ odd and invertible in $`k`$, and $`\Lambda \subset T`$ its fixed Lagrangian. That construction gives $`T \subset M[n]`$ (indeed $`d`$ kills $`T`$ and the rational integer $`d`$ divides $`n`$ in $`\mathcal O_E`$). Thus all theta translation labels and all Lagrangian labels are among those already compared in [(p79.M10)](#eq-p79.M10). Also safety and $`d|n`$ imply $`p`$ does not divide $`d`$: otherwise $`d`$ and then $`n`$ would belong to $`w`$. The actual source definition a symmetric theta structure (the construction just specified) provides scalar functions

```math
c:T\longrightarrow\mathrm{Hom}(T,k^\times),
\qquad c(s,-t)=c(t,s),
```

and translation lifts with $`U_s X_t=c(s,t)X_{s+t}`$, together with an inversion lift $`V X_t=X_{-t}`$ and $`X_l=X_0`$ on $`\Lambda`$. First, $`c(s,t)c(t,s)=1`$, by the displayed symmetry and additivity in the second variable. This also makes $`c`$ additive in its first variable. All $`c(s,t)`$ are $`d`$th roots of unity, since $`d t=0`$. Using the coordinate spanning already proved in [§60](#proof-60) (geometric fibres are rigid, including after every local base change), compute on every coordinate:

<a id="eq-p79.M12"></a>

```math
U_sU_t=c(s,t)U_{s+t},\qquad
U_sU_t=c(s,t)^2U_tU_s.
\qquad\text{(p79.M12)}
```

Thus the theta-group commutator at the labelled translations $`s,t`$ is exactly $`c(s,t)^2`$, with this convention. This computation proves the scalar convention rather than assuming an untracked sign of the Weil pairing.

Choose theta data on the two arc neighbours, reduce their scalar laws to $`\bar c_A,\bar c_{A'}`$ and then base change by Frobenius. The two scalar laws that actually occur on $`C_A,C_{A'}`$ are

<a id="eq-p79.M13"></a>

```math
c_A^{\mathrm{tw}}(s,t)=\bar c_A(s,t)^{Q_A},\qquad
c_{A'}^{\mathrm{tw}}(s,t)=\bar c_{A'}(s,t)^{Q_{A'}}.
\qquad\text{(p79.M13)}
```

This follows by tensoring each scalar equality in the theta law along the ring map $`z \to  z^{Q_A}`$; it includes all roots of unity in that law.

Now invoke the polarization equality [(p79.P14)](#eq-p79.P14) proved in Part 5 above:

<a id="eq-p79.M14"></a>

```math
[N_{C_A}]=j^*[N_{C_{A'}}].
\qquad\text{(p79.M14)}
```

Choose a line-bundle isomorphism realizing [(p79.M14)](#eq-p79.M14), hence an isomorphism $`T_0:H^0(C_{A'},N_{C_{A'}}) \to  H^0(C_A,N_{C_A})`$. By [(p79.M10)](#eq-p79.M10), $`T_0 U'_s T_0^{-1}`$ and $`U_s`$ lift translation by the same point. The ratio of their line-bundle lifts is an invertible global function on the proper connected abelian variety, hence a scalar $`b_s \in k^{\times}`$. Conjugation and scalar multiplication leave commutators unchanged. Equation [(p79.M12)](#eq-p79.M12) therefore proves

```math
(c_A^{\mathrm{tw}}(s,t))^2=(c_{A'}^{\mathrm{tw}}(s,t))^2.
```

Both sides before squaring belong to $`\mu_d(k)`$. Their ratio has square and $`d`$th power equal to one; Bezout for $`\gcd(2,d)=1`$ makes the ratio one. Consequently

<a id="eq-p79.M15"></a>

```math
\bar c_A(s,t)^{Q_A}=\bar c_{A'}(s,t)^{Q_{A'}}\quad(s,t\in T).
\qquad\text{(p79.M15)}
```

This is exact equality of the twisted roots of unity. It uses no claim that $`q \equiv 1 mod d`$, that either untwisted cocycle is constant, or that square-zero lifting applies to these two objects.

For completeness the remaining scalar normalization in the projective coordinates is forced. With [(p79.M15)](#eq-p79.M15), $`T_0 U'_s=b_s U_s T_0`$ and [(p79.M12)](#eq-p79.M12) imply $`b_{s+t}=b_sb_t`$. Both inversion lifts cover the same inversion on the common abelian variety, so $`T_0 V'=e V T_0`$ for one scalar $`e`$. Directly on the coordinate formulas, $`V U_s V^{-1}=U_{-s}`$; conjugating the first relation gives $`b_{-s}=b_s`$. The character law gives $`b_{-s}=b_s^{-1}`$ and $`b_s^d=1`$. Since $`d`$ is odd, $`b_s=1`$ for every $`s`$.

The common fixed subspace of the $`U_l`$, $`l \in \Lambda`$, is the one-dimensional space $`k X_0`$, as proved by the character projectors in [§60](#proof-60) (geometric fibres are rigid, including after every local base change). Hence $`T_0 X'_0=u X_0`$, where $`u \ne  0`$ because $`T_0`$ is invertible and $`X'_0 \ne  0`$. Applying $`U_s`$, with $`c(s,0)=1`$, gives

<a id="eq-p79.M16"></a>

```math
T_0 X'_s=u X_s\qquad(s\in T).
\qquad\text{(p79.M16)}
```

There is a single common scalar $`u`$, independent of the coordinate and of the evaluation point. Changing the chosen line-bundle isomorphism rescales this common scalar only. Thus the projective theta embeddings commute with $`j`$ exactly. Evaluating [(p79.M16)](#eq-p79.M16) at each original labelled level section and using [(p79.M10)](#eq-p79.M10) gives equality of every marked generated coordinate line system, with the same fixed index labels. With [(p79.M11)](#eq-p79.M11), the already established separation by those marked coordinate systems ([§56](#proof-56) (signature and separation of objects complete the theta family), the closed embedding into $`P_{A_0}`$) identifies the two base points. The embeddings into the same family now satisfy $`emb_{C_{A'}} j=emb_{C_A}`$. Finally [(p79.M10)](#eq-p79.M10), evaluated on each free section, gives equality of its point in the family's abelian scheme; a fibre power is determined by its base and all its projections. This proves equality of marked $`m=1`$ neighbour points whenever $`A+W=A'+W`$, including every free factor, using [(p79.27)](#eq-p79.27), the arc maps of [§78](#proof-78), and [(p79.M14)](#eq-p79.M14) (established as [(p79.P14)](#eq-p79.P14)). It does not assert a comparison for arbitrary auxiliary $`m`$-torsion coordinate systems.

The last equality proves equality of marked neighbour points whenever $`A+W=A'+W`$ for the actual $`m=1`$ fibre power, including every free factor. Combining it with [§77](#proof-77) (the subspace-lattice cancellation once the geometric dependence is known)'s subspace-lattice cancellation [(p77.22)](#eq-p77.22), and descending the algebraic residue extension as there explained, proves the safe-place congruence relation on field-valued points. All arithmetic hypotheses remain those of [§79](#proof-79) (Frobenius-twisted kernels and the geometric congruence relation): good safe primes, the coefficient place $`w`$, the nonzero reduction kernel $`W`$, and $`q=p^f`$, giving the exact exponents $`(a-r(A))f`$.

Thus the earlier geometric construction now includes the exact marked-neighbour comparison and the resulting congruence relation. This conclusion remains conditional on the upstream construction and named draft prerequisites. The construction of a nonzero cohomological representation and the proof of spherical local–global compatibility are deferred to the subsequent sections.


<a id="proof-cohomology-finiteness"></a>

### Ordinary finite-dimensional continuous cohomology


The finiteness inputs are [Finiteness of constructible étale cohomology for complete varieties](../library/milne_etale_cohomology_2013/assets/lib_milne_proper_finite_etale_cohomology.md) and [Finite generation and coefficient sequence for flat adic sheaves](../library/milne_etale_cohomology_2013/assets/lib_milne_proper_adic_finite_generation.md); the Galois and dimension conventions use [Discrete continuous Galois action on étale stalks](../library/stacks_etale_descent_specialization/assets/lib_stacks_discrete_galois_stalks.md) and [The twice-dimension bound for proper étale direct images](../library/stacks_etale_descent_specialization/assets/lib_stacks_proper_cohomology_bound.md). The required general infrastructure is the following. For a smooth proper E-scheme Y of pure dimension d, each torsion geometric étale cohomology group Hⁿ(Y_Ω,Z/pʳ) is finite and is a discrete continuous G-module; it vanishes for n>2d. For the constant p-adic system, the inverse-limit cohomology module is finitely generated over Zₚ. Readable source locations are [Milne, Lectures on Étale Cohomology, v2.21](https://www.jmilne.org/math/CourseNotes/LEC.pdf), Theorems 15.1, 19.1–19.2, and Example 12.8. These are ordinary results about varieties over a separably closed field and their Galois descent; they do not concern the source's test-functor Ext construction.

Define $`C(Y)=R\varprojlim_r R\Gamma_{\mathrm{et}}(Y_\Omega,\mathbb Z/p^r)`$. The preceding finite groups are Mittag–Leffler: for each fixed r the descending images of later groups stabilize in a finite group. Thus lim¹_r H^{n−1}(Y_Ω,Z/pʳ)=0. The derived inverse-limit exact sequence gives

```math
H^n C(Y)=\lim_r H^n(Y_Ω,Z/p^r).
```

This proves the equality for the actual continuous coefficient definition, rather than erasing a possible lim¹ by convention. The finiteness theorem makes Mⁿ=HⁿC(Y) finitely generated over Zₚ. Its exact coefficient sequence identifies the kernel of Mⁿ→Hⁿ(Y_Ω,Z/pʳ) with pʳMⁿ. Therefore its inverse-limit topology is its p-adic module topology: the displayed kernels are exactly a neighborhood basis. Since the finite-level G-actions are continuous, the action G×Mⁿ→Mⁿ is continuous in this topology. After quotienting by the finite torsion and choosing a basis of the resulting finite free Zₚ-module, every representing matrix entry is continuous. Tensoring with Qₚ yields the finite-dimensional continuous Qₚ-representation

```math
V_Y^n=H^nC(Y)\otimes_{Z_p}Q_p,
\qquad V_Y^n=0\ (n>2d).
```

These arguments apply to the smooth proper Model base Z and every generic finite étale cover W_I. They are natural for scheme pullbacks, deck maps, and Galois automorphisms. Integral W_I need not be smooth. No finite-dimensionality assertion about their special p-adic étale cohomology is substituted for crystalline comparison.


<a id="proof-80"></a>

### 80. The algebraic cohomological quotient and missing-weight separator

The following algebraic lemmas construct the universal quotient, prove continuity, and separate a missing weight by a finite polynomial. Their geometric hypotheses are supplied by [§81](#proof-81), [§84](#proof-84), and [§90](#proof-90) before application in [§92](#proof-92).

#### Universal quotient of finitely many finite-dimensional representations

Let $`K=\mathbb Q_\ell,\ F=\overline{\mathbb Q}_\ell`$, let I be finite, and let $`V_i`$ be finite-dimensional K-vector spaces with continuous representations $`\rho_i`$ of a topological group Gamma. Let $`T_{i,s}`$ be K-linear endomorphisms commuting with $`\rho_i`$, and let $`\theta_s`$ be elements of F. Put $`V=\bigoplus_i(F\otimes_KV_i)`$, and let S be the F-span of all

```math
1\otimes T_{i,s}v-\theta_s(1\otimes v).
```

Each $`\rho_i`$ preserves S because it commutes with every $`T_{i,s}`$. Consequently $`W=V/S`$ carries a representation rho of Gamma; its dimension N over F is finite. Choose an F-basis of W and identify it with $`F^N`$. The quotient maps $`F_i:V_i\to W`$ span W over F, intertwine the representations, and satisfy $`F_iT_{i,s}=\theta_sF_i`$. Every family of K-linear maps $`f_i:V_i\to M`$ into an F-vector space satisfying the same scalar equations extends F-linearly to V and kills S, hence factors uniquely through W. These statements follow from the span definition of S and the elementary universal property of a quotient; no semisimplicity or nonzero eigenvector has been assumed.

The representation on W is continuous. Choose an F-basis from the spanning vectors $`F_i(v)`$, allowing finitely many constant F-linear combinations if needed. For each such vector its orbit is the image under a fixed K-linear map of the continuous orbit $`\rho_i(g)v`$, and is continuous: K-linear maps from finite-dimensional K-space into finite-dimensional F-space are finite matrices, whose coordinate functions are continuous in the l-adic topology. Finite constant F-linear combinations preserve continuity. Thus every column of the representing matrix is continuous, so the map to matrices, and therefore to $`\mathrm{GL} _N(F)`$ with its subspace topology, is continuous. The case $`N=0`$ has the trivial representation and causes no exception.

Any endomorphism identity made from the T's, scalar coefficients and an operator Phi commuting with the quotient maps passes to W by applying every $`F_i`$, because their images span. In particular a cohomological Frobenius relation $`\sum_bm_bT_{i,s_b}\Phi_i^{d_b}=0`$ gives

```math
\sum_b m_b\theta_{s_b}\Phi_W^{d_b}=0.
```

Likewise if a subgroup of Gamma fixes every $`V_i`$ then it fixes W, since it fixes the spanning images. This gives the unramified and Hecke-annihilation passages once the geometric statements on $`V_i`$ are actually supplied.

#### A finite polynomial separating a missing weight

The following purely algebraic step explains the word polynomial used by the cohomological proof. Let k be an algebraically closed field, M a finite-dimensional k-space, and $`A_s`$ a commuting family of endomorphisms. Let $`\eta _s`$ in k. If there is no nonzero simultaneous eigenvector with $`A_sv=\eta_sv`$ for all s, there is a polynomial c in finitely many variables such that

<a id="eq-p80.E1"></a>

```math
c((\eta_s)_s)=1,\qquad c((A_s)_s)=0\text{ on }M.
\qquad\text{(p80.E1)}
```

To prove it, let $`P=k[X_s:s]`$ (polynomials use finitely many variables) and let J be the kernel of its evaluation in $`\mathrm{End}(M)`$. Its image A is a finite-dimensional commutative algebra. If J is not contained in the maximal ideal $`\ker(\mathrm{ev}_\eta)`$, choose c in J with $`c(\eta)`$ nonzero and divide by that scalar. Suppose instead J is contained in that maximal ideal. Then evaluation at eta descends to a character $`A\to k`$ with maximal kernel m. A finite-dimensional commutative algebra is Artinian: its decreasing ideals stabilize by dimension, and its finitely many local factors follow from the Chinese remainder theorem applied to sufficiently large powers of its distinct maximal ideals. In the factor $`A_m`$, the maximal ideal is nilpotent. The representation of A on M is faithful by construction, so the corresponding idempotent has nonzero image $`M_m`$. Choose the last nonzero term $`m^r`$ $`M_m`$ before the next is zero. Any nonzero vector in that term is killed by m and is therefore an eigenvector of every $`A_s`$ with eigenvalue $`\eta _s`$, a contradiction. This proves [(p80.E1)](#eq-p80.E1), including $`M=0`$ by $`c=1`$.

Now suppose a local Hodge–Tate setting supplies finite-dimensional spaces

```math
H_i(u)=\mathrm{Hom}_{\Gamma,K}(V_i,k(u)).
```

with the usual scalar extension along an embedding $`\gamma :F\to k`$. The operators act on $`H_i(u)`$ by precomposition. Assume the $`T_{i,s}`$ commute with each other as well as Gamma. A simultaneous eigenvector of the resulting family on $`\bigoplus_iH_i(u)`$, with eigenvalues $`\gamma(\theta_s)`$, is exactly a nonzero family $`f_i`$ with $`f_i`$ $`T_{i,s}=\gamma(\theta_s)f_i`$. By the universal property above, it is exactly a nonzero Gamma-equivariant F-linear map $`W\to k(u)`$. Therefore, if the weight-u jump of W vanishes in the sense that this Hom-space is zero, [(p80.E1)](#eq-p80.E1) gives a finite polynomial $`c`$ with $`c(\gamma(\theta))=1`$ and with $`c(T)`$ killing every $`H_i(u)`$.

For the occurrence application the polynomial coefficients must remain in $`\gamma(F)`$, so they can be pulled back to F and then to the specified complex coefficient field; arbitrary completed coefficients would not suffice. This stronger conclusion follows from the same algebra argument. The algebra generated by all the original $`T_{i,s}`$ in the finite product of $`\mathrm{End} _K(V_i)`$ is finite-dimensional over K. After scalar extension to $`\gamma(F)`$, its image acting by precomposition on the weight-map space is a finite-dimensional algebra $`A_0`$ over $`\gamma(F)`$, even though the weight-map space need not be finite-dimensional over that subfield. It is faithful by taking the image algebra. Since $`\gamma(F)`$ is algebraically closed, $`A_0`$ decomposes into Artinian local factors with residue field $`\gamma(F)`$. If the eta-character descended to $`A_0`$, its nonzero idempotent and nilpotent maximal ideal would produce a nonzero simultaneous eta-eigenvector over k exactly as above. Hence a relation c with $`c(\eta )=1`$ can be chosen in $`\gamma(F)[X_s]`$. Pulling its finitely many coefficients back along gamma gives the required F-coefficient word polynomial. This avoids an unjustified inverse embedding on all of k.

When the geometric $`V_i`$ are Hodge–Tate with an actual weight decomposition, this also kills their weight-u vectors, not merely their maps. Choose a Hodge–Tate basis. Weight-u coordinate functionals form the dual basis to the weight-u vectors and annihilate all other weights. The T's preserve each weight space because they commute with Gamma. If $`c(T)`$ kills every such coordinate functional under precomposition, every coordinate of $`c(T)v`$ is zero for a weight-u vector v, so $`c(T)v=0`$. This is the exact finite-word annihilator needed in the occurrence contradiction. A monomial polynomial expands into a word in the commuting $`T_s`$, giving the source's finite list-of-words format without changing coefficients or evaluation at theta.


<a id="proof-81"></a>

### 81. Generic torsors, ordinary transfer

<a id="proof-81-part-2"></a>

#### 2. Generic covers are finite étale torsors: geometric argument

This paragraph uses only the geometric covering conditions in Model, together with the basic scheme theorem that a proper quasi-finite morphism is finite. Work over the generic characteristic-zero field $`E`$, or its algebraic closure. Put $`\pi:W\to Z`$ for a tower covering, and $`\Delta`$ for its finite deck group. The supplied conditions are: $`Z`$ is smooth, separated and of finite type, $`W`$ is reduced and proper, $`\pi`$ is surjective, the action is over $`Z`$, and every pair of points of a geometric fibre differs by a unique deck element. These conditions do not initially assert étaleness.

The map $`\pi`$ is proper: its graph in $`W\times_E Z`$ is closed because $`Z`$ is separated, and projection from that product is proper because $`W/E`$ is proper. Each geometric fibre is a nonempty free transitive $`\Delta`$-set, so has $`m=|\Delta|`$ points. A finite-type morphism with finite geometric fibres is quasi-finite. Proper quasi-finite therefore makes $`\pi`$ finite. These standard finiteness criteria are the only general scheme-theoretic reductions used here; all subsequent quotient and étaleness claims are proved below.

Restrict to one connected component of the smooth generic base. It is regular and integral, hence normal. There are finitely many irreducible components of $`W`$. Their images under the finite surjection are closed and cover the irreducible base, so at least one component $`C`$ dominates it. Its image is the entire component, since it is closed and dominant. Let $`H=\bigcup_{g\in\Delta}gC`$. This is a closed invariant subset, and its intersection with every geometric fibre is nonempty. Transitivity makes that intersection the entire fibre. Every point of $`W`$ lifts to a geometric point in its fibre, so $`H=|W|`$. In particular **every irreducible component is horizontal**. This proves horizontality directly from the covering conditions; it need not be added as a graph-closure assumption.

For an affine open $`U=\mathrm{Spec}A`$ of this base component, write $`\pi^{-1}U=\mathrm{Spec}B`$. Then $`A`$ is a normal domain and $`B`$ is finite and reduced. Every minimal prime of $`B`$ contracts to zero by horizontality. Consequently $`B\to B\otimes_A Q`$, $`Q=\mathrm{Frac}A`$, is injective: if $`ab=0`$, $`0\ne a\in A`$, then reduction in every minimal-prime domain gives $`b=0`$; the intersection of the minimal primes is zero because $`B`$ is reduced.

The generic finite algebra $`B_Q`$ is reduced over a characteristic-zero field, hence a product of finite separable field extensions. Over $`\overline Q`$ it is the algebra of functions on a free transitive $`\Delta`$-set. Its invariant algebra is $`\overline Q`$. Invariants commute with scalar extension: they are a finite equalizer, and tensoring with a field is exact. Therefore $`(B_Q)^\Delta=Q`$. It follows that $`B^\Delta`$ embeds in $`Q`$; each of its elements is integral over $`A`$, since $`B/A`$ is finite. Normality of $`A`$ gives

<a id="eq-p81.G1"></a>

```math
B^\Delta=A.\qquad\text{(p81.G1)}
```

Here is an algebraic proof of the free-quotient step, avoiding a silent invocation of a finite-group descent theorem. Consider

```math
\Theta:B\otimes_A B\longrightarrow\prod_{g\in\Delta}B,
\qquad x\otimes y\longmapsto(xg(y))_g.
```

Let $`J_g`$ be the kernel of its $`g`$-component. Each component is surjective. If $`J_g+J_h`$ were proper for $`g\ne h`$, a prime above this sum and an algebraically closed residue-field extension would yield a geometric point at which the $`g`$- and $`h`$-graphs meet. This would give a nonidentity stabilizer in a geometric fibre, contrary to the unique-deck-element condition. Thus the $`J_g`$ are pairwise comaximal, and the Chinese remainder theorem proves $`\Theta`$ surjective. Choose $`e=\sum_jx_j\otimes y_j`$ mapping to the tuple that is one at the identity and zero elsewhere. With $`t(b)=\sum_g g(b)\in A`$, one has

```math
\sum_jx_jt(y_jb)
=\sum_g\bigl(\sum_jx_jg(y_j)\bigr)g(b)=b.
```

This is a finite dual basis for $`B/A`$; therefore $`B`$ is finite projective. To compute its rank, take an algebraically closed residue field $`k`$ at any point of $`A`$, and let $`C=B\otimes_Ak`$. Averaging by $`m^{-1}\sum_g g`$ is an idempotent with image $`B^\Delta=A`$; it commutes with arbitrary base change, so $`C^\Delta=k`$. The finite-dimensional algebra $`C`$ is the product of its Artinian local factors. The deck group permutes its $`m`$ maximal ideals freely and transitively. Projection to any chosen local factor identifies $`C^\Delta`$ with that factor: an invariant tuple is determined by one entry, and the stabilizer is trivial, so that entry has no additional condition. Each factor is thus $`k`$, and $`C=k^m`$. Hence $`B`$ has rank $`m`$ everywhere.

Now $`\Theta`$ is a surjection between finite projective $`B`$-modules of the same rank $`m`$, so it is an isomorphism (localize and use determinants). The chosen $`e`$ consequently satisfies $`e^2=e`$, multiplication $`\mu(e)=1`$, and $`(b\otimes1)e=(1\otimes b)e`$ for all $`b\in B`$. For an $`A`$-derivation $`D:B\to M`$, apply $`x\otimes y\mapsto xD(y)`$ to the last equality. The two sides differ by $`D(b)\mu(e)=D(b)`$; hence $`D=0`$ and $`\Omega_{B/A}=0`$. A finite projective algebra with this separability idempotent is finite étale. The isomorphism $`\Theta`$ is precisely the torsor identity. This proves the generic covering is a finite étale $`\Delta`$-torsor component by component. If $`W`$ is empty, surjectivity forces the corresponding base to be empty and there is nothing to check.

This proof concerns the characteristic-zero generic fibre. It does not assert that integral graph closures or special fibres are finite étale.



<a id="proof-81-part-3"></a>

#### 3. Explicit ordinary étale transfer and its normalization

Let $`\pi:W\to Z`$ be the generic torsor just proved. On the ordinary étale site, after the surjective étale base change $`W\to Z`$, the covering is the disjoint union of $`m`$ copies of the base, by the torsor identity. For a constant finite coefficient ring $`\Lambda`$, define the unit and trace locally by

```math
\Lambda\longrightarrow\Lambda^m,\quad a\longmapsto(a,\ldots,a),
\qquad
\Lambda^m\longrightarrow\Lambda,\quad(a_g)_g\longmapsto\sum_ga_g.
```

Both commute with permutation of the sheets, so they descend to maps $`\Lambda_Z\to\pi_*\Lambda_W\to\Lambda_Z`$. Their composite is multiplication by $`m`$. After pullback to the cover, their reverse composite on $`\Lambda^m`$ sends a tuple to the constant tuple with entry its sum, which equals the sum of the deck permutations. These statements hold as sheaf maps, so in every cohomology degree

<a id="eq-p81.G2"></a>

```math
\mathrm{Tr}_\pi\pi^*=m\,1,
\qquad
\pi^*\mathrm{Tr}_\pi=\sum_{g\in\Delta}g^*.\qquad\text{(p81.G2)}
```

For completeness, no extra pushforward-acyclicity theorem is hidden here: finite étale pushforward is exact because its geometric stalk is a finite product of the corresponding stalks. Its right-derived functor is therefore itself. Moreover $`\pi_*`$ preserves injectives because it is right adjoint to exact inverse image, so sheaf cohomology on $`W`$ identifies with cohomology of $`\pi_*`$ on $`Z`$. Apply this argument to $`\mathbb Z/\ell^r`$ for every $`r`$. The unit, trace, and identities commute with reduction in $`r`$; applying derived inverse limit and rationalizing preserves the identities. This gives [(p81.G2)](#eq-p81.G2) for ordinary continuous $`\ell`$-adic cohomology without a claim about the source's Ext theory.

In rational cohomology put $`\pi_*=m^{-1}\mathrm{Tr}_\pi`$. Then

```math
\pi_*\pi^*=1,
\qquad
\pi^*\pi_*=m^{-1}\sum_{g\in\Delta}g^*.
```

Consequently $`\pi^*`$ is injective and its image is exactly the invariant subspace: its image is invariant since $`\pi g=\pi`$; if $`y`$ is invariant, the second identity gives $`\pi^*\pi_*y=y`$. This works even when $`\ell\mid m`$, because the normalization is performed only after rationalization. Since the local unit and trace commute with base change and permutations, all these maps are Galois-equivariant for a cover defined over $`E`$.

The natural comparison with test-functor Ext is proved in [§86](#proof-86), including its compatibility with pullback and the derived coefficient limit. Transporting the trace through that comparison gives the same identities [(p81.G2)](#eq-p81.G2) for that presentation of cohomology.



<a id="proof-81-part-4"></a>

#### 4. The elementary local part of the coincidence formula

Let $`k`$ be algebraically closed of characteristic zero, and let $`W,Z`$ be smooth $`d`$-dimensional $`k`$-schemes, with $`W`$ projective and $`Z`$ separated. Let $`c,u:W\to Z`$, and let $`y`$ be a coincidence. Suppose the tangent data supplied by the repaired Model give a $`d`$-space $`T`$, an injective $`j:T\to T_yW`$, an endomorphism $`A`$, an injective $`dc\circ j`$, and $`du\circ j=dc\circ j\circ A`$. Both $`j`$ and $`dc\circ j`$ are isomorphisms by dimension. If

```math
P(t)=P(0)\det(1-tA),\qquad P(1)\ne0,
```

then $`P(0)\ne0`$ and $`1-A`$ is invertible. Hence $`dc-du`$ is invertible. The tangent space to the scheme-theoretic coincidence locus at $`y`$ is its kernel, so is zero. In its noetherian local ring $`B`$, the maximal ideal satisfies $`\mathfrak m/\mathfrak m^2=0`$; Nakayama gives $`\mathfrak m=0`$. Its residue field is $`k`$, hence $`B=k`$. Thus every such coincidence is reduced and isolated. If the hypothesis holds at every coincidence, the equalizer is closed in the projective scheme $`W`$, hence proper and finite type; it has dimension zero by the local calculation, so is a finite reduced scheme. This proves the finiteness assertion in cohomological nullity, under exactly these smoothness and tangent hypotheses. The source handles this via its atlas/jet formulation; no trace formula has been used here.

The normalized tangent factor is exactly

```math
\frac{P(t)}{P(1)}=\frac{\det(1-tA)}{\det(1-A)},
\qquad
[t^h]\frac{P(t)}{P(1)}
=\frac{(-1)^h\mathrm{Tr}(\bigwedge^hA)}{\det(1-A)}.
```

To verify the last equality without diagonalizability, put $`A`$ in upper triangular form over $`k`$; its exterior power has diagonal entries the corresponding products of diagonal entries of $`A`$, and expansion of $`\prod_j(1-t\alpha_j)`$ gives the identity. In particular this coefficient is zero for $`h>d`$. Therefore for $`h>d`$ the local sum vanishes term by term once finiteness is established. For $`0\le h\le d`$, proving vanishing from a cohomological annihilator remains the substantive half-Lefschetz theorem.


<a id="proof-82"></a>

### 82. Scalar blocks, rank, and multiplicity-free local inheritance

<a id="proof-82-part-1"></a>

#### 1. Power minors and free integers

Let $`k`$ be a field, $`I`$ a finite set, $`n\geq 0`$, and $`e_1,\ldots,e_n\in\mathbb Z`$. Say these integers are free if, whenever $`\alpha,\beta\in\mathbb N^n`$ have the same total degree $`d\leq(n+1)^2`$, equality $`\sum_i\alpha_i e_i=\sum_i\beta_i e_i`$ implies $`\alpha=\beta`$. This is exactly the free integers definition in the definition fixed at the start of the proof.

For an $`I\times I`$ matrix $`Y`$, integer $`m\geq0`$, and a choice of $`m`$ matrix positions $`a_0,\ldots,a_{m-1}\in I\times I`$, define

```math
\Delta_{m,a}(Y)=\det\bigl((Y^j)_{a_h}\bigr)_{0\leq h,j< m}.
```

These are all maximal minors of the matrix whose columns are the coordinate vectors of $`1,Y,\ldots,Y^{m-1}`$. Consequently all these minors vanish over a field precisely when those powers are linearly dependent: Gaussian elimination gives a nonzero maximal minor if the columns are independent, and a linear dependence annihilates every determinant. This includes $`m>|I|^2`$, where independence is impossible. For $`m=0`$, the determinant is $`1`$, so vanishing cannot hold.

Let $`R=k[X_1,\ldots,X_n]`$, let $`c:I\to\{1,\ldots,n\}`$ be surjective, and let $`x\in\mathrm{GL}_I(k)`$. Set $`D=\mathrm{diag}(X_{c(a)})`$ and $`Y=Dx`$. Every coordinate of $`Y^j`$ is homogeneous of degree $`j`$, hence $`\Delta_{m,a}(Y)`$ is homogeneous of degree $`m(m-1)/2`$. The substitution $`X_i\mapsto T^{e_i}`$ into $`k[T,T^{-1}]`$ is injective on the space of homogeneous polynomials of any degree at most $`(n+1)^2`$: distinct monomials of that degree have distinct Laurent exponents by freeness, and Laurent monomials are linearly independent. Therefore, if $`m\leq n+1`$ and every $`\Delta_{m,a}(\mathrm{diag}(T^{e\circ c})x)`$ vanishes, every $`\Delta_{m,a}(Y)`$ vanishes. The degree bound used here is $`m(m-1)/2\leq n(n+1)/2\leq(n+1)^2`$.



<a id="proof-82-part-2"></a>

#### 2. Full proof of scalar inverse on weight blocks

Under the preceding hypotheses, suppose $`m\leq n+1`$ and all the Laurent power minors of order $`m`$ vanish. Then

```math
n< m,\qquad (x^{-1})_{ab}=0,\quad (x^{-1})_{aa}=(x^{-1})_{bb}
\quad\text{if }c(a)=c(b),\ a\ne b.
```

For $`n=0`$, the existence of $`c`$ forces $`I=\varnothing`$. The case $`m=0`$ is impossible, so $`m=1`$; the conclusion is immediate. Assume $`n>0`$. Let $`F=k(X_1,\ldots,X_n)`$. [§82.1](#proof-82-part-1) and the power-minor criterion give a monic minimal polynomial

```math
q(Z)=Z^r+q_{r-1}Z^{r-1}+\cdots+q_0\in F[Z],\qquad r< m.
```

Its coefficients lie in $`R`$. Here is the relevant denominator argument. The characteristic polynomial is monic in $`R[Z]`$, and is $`q h`$ for a monic $`h\in F[Z]`$. At any irreducible $`p\in R`$, let the Gauss valuation of a polynomial be the minimum $`p`$-adic valuation of its coefficients. This valuation is additive on products: after dividing out the minimum power of $`p`$, reduction modulo $`p`$ gives two nonzero polynomials over the fraction field of $`R/(p)`$, whose product is nonzero. Both $`q,h`$ have Gauss valuation at most zero because they are monic, whereas their monic product has valuation zero. Thus both minima are zero. No coefficient of $`q`$ has a denominator divisible by any irreducible, and unique factorization in $`R`$ gives $`q\in R[Z]`$. This also proves the claimed assertion for $`h`$.

For completeness, $`q_j`$ is homogeneous of degree $`r-j`$. Extend scalars to $`F(t)`$; the minimal polynomial is unchanged, since linear independence of finitely many matrices over $`F`$ remains independence over $`F(t)`$, as witnessed by a nonzero minor. The automorphism $`X_i\mapsto tX_i`$, $`t\mapsto t`$, takes $`Y`$ to $`tY`$ and takes $`q`$ to the minimal polynomial with coefficients $`q_j(tX)`$. On the other hand, the monic minimal polynomial of $`tY`$ is $`t^r q(Z/t)`$. Uniqueness gives $`q_j(tX)=t^{r-j}q_j(X)`$; comparison of coefficients in $`t`$ proves homogeneity.

Since $`Y`$ is invertible over $`F`$, $`q_0\ne0`$. Taking constant coefficients in $`q h=\mathrm{charpoly}_Y`$ shows

```math
q_0\mid \det Y=(\det x)\prod_iX_i^{|c^{-1}(i)|}.
```

Thus $`q_0=u\prod_iX_i^{\alpha_i}`$ with $`u\in k^\times`$. Each $`\alpha_i\geq1`$: choose a row $`a\in c^{-1}(i)`$, specialize $`X_i=0`$, and take entry ($`a,a`$) in $`q(Y)=0`$. Every positive power of $`Y`$ has that entire row zero, so $`q_0|_{X_i=0}=0`$. Homogeneity of $`q_0`$ gives $`\sum_i\alpha_i=r`$. Hence $`n\leq r< m\leq n+1`$, forcing $`r=n`$, $`m=n+1`$, and

```math
q_0=uX_1\cdots X_n.
```

Multiply $`q(Y)=0`$ on the right by $`x^{-1}`$. Because $`Y^jx^{-1}=Y^{j-1}D`$, its ($`a,b`$)-entry is

```math
q_0(x^{-1})_{ab}+q_1\delta_{ab}X_{c(b)}
+\sum_{j=2}^n q_j(Y^{j-1})_{ab}X_{c(b)}=0,
```

where $`q_n=1`$ (and $`q_1=1`$ if $`n=1`$). Fix $`c(a)=c(b)=i`$. Every summand in the final sum is divisible by $`X_i^2`$, since row $`a`$ of any positive power of $`Y`$ is divisible by $`X_i`$. Divide the displayed identity by $`X_i`$ in the polynomial ring and specialize $`X_i=0`$. The result is

```math
u\Bigl(\prod_{h\ne i}X_h\Bigr)(x^{-1})_{ab}
+(q_1|_{X_i=0})\delta_{ab}=0.
```

For $`a\ne b`$, the nonzero monomial factor forces $`(x^{-1})_{ab}=0`$. For diagonal entries the second term depends only on $`i`$, so subtracting the identities for $`a,a`$ and $`b,b`$ forces $`(x^{-1})_{aa}=(x^{-1})_{bb}`$. This proves the entire matrix assertion, .



<a id="proof-82-part-3"></a>

#### 3. Conditional rank and characteristic-polynomial conclusion

Here $`K\hookrightarrow k`$ is a continuous inclusion of normed fields, $`G=G_E`$, and $`r:G\to\mathrm{GL}_I(K)`$ is continuous. Suppose its $`K`$-linear image span contains every diagonal matrix. Let $`n>0`$, $`Q\in\mathrm{GL}_I(k)`$, and $`\kappa:I\to\mathbb Z`$. Suppose the free integers $`e_1,\ldots,e_n`$ all occur among the $`\kappa_a`$. Assume:

1. For Frobenius data $`y`$, write $`s_y`$ for its geometric Frobenius. For most such $`y`$, a monic degree-$`n`$ polynomial $`P_y\in K[Z]`$ kills $`r(s_y)`$.
2. For every polynomial function $`h`$ on $`I\times I`$ matrices over $`k`$, if $`h(Qr(g))=0`$ for all $`g`$ sufficiently near $`1`$, then

   $`\displaystyle h\bigl(\mathrm{diag}(T^\kappa)Q\bigr)=0\quad\text{in }k[T,T^{-1}].`$

3. The exact existing draft statement [density of most Frobenius data](grh_dense_of_most_frobenii.md) is available: a predicate holding for most Frobenius data holds on a dense set of $`G`$.

Then $`|I|=n`$, and for most Frobenius data $`y`$, $`P_y=\mathrm{charpoly}(r(s_y))`$.

**Proof.** Write $`\widetilde r(g)=Qr(g)Q^{-1}`$. Hypothesis 1 makes every power minor of order $`n+1`$ vanish on a dense set of group elements by hypothesis 3: a monic annihilator of degree $`n`$ expresses the $`n`$-th power as a combination of the previous powers. Each minor is a continuous function of $`g`$, so all such minors vanish for every $`g\in G`$. For a fixed $`x\in G`$ and position tuple $`a`$, apply hypothesis 2 to the polynomial function

```math
h_{m,a,x}(M)=\Delta_{m,a}(MQ^{-1}\widetilde r(x)).
```

Its value at $`Qr(g)`$ is $`\Delta_{m,a}(\widetilde r(gx))`$. For $`m=n+1`$ it vanishes everywhere, and consequently

```math
\Delta_{n+1,a}\bigl(\mathrm{diag}(T^\kappa)\widetilde r(x)\bigr)=0
\quad(x\in G).
```

Taking $`x=1`$, the diagonal matrix $`\mathrm{diag}(T^\kappa)`$, over $`k(T)`$, has minimal polynomial the product $`\prod_{z\in\kappa(I)}(Z-T^z)`$. Indeed a polynomial kills a diagonal matrix precisely when it vanishes at every diagonal entry, and distinct Laurent monomials are distinct elements of $`k(T)`$. The minor vanishing bounds the number of its distinct entries by $`n`$. Freeness implies the $`e_i`$ are pairwise distinct (use total degree one), and all occur; therefore $`\kappa(I)=\{e_1,\ldots,e_n\}`$. Define the surjection $`c:I\to\{1,\ldots,n\}`$ uniquely by $`\kappa_a=e_{c(a)}`$.

[§82.2](#proof-82-part-2) now applies to $`x=\widetilde r(g)`$. Since $`g^{-1}`$ ranges over $`G`$, it says every $`B`$ in the $`k`$-linear span of $`\widetilde r(G)`$ satisfies

```math
B_{ab}=0,\qquad B_{aa}=B_{bb}\quad(c(a)=c(b),\ a\ne b).
```

Suppose distinct $`a,b`$ were in one fibre. The span assumption implies that for every coordinate $`t\in I`$, the rank-one projector $`F_t=QE_{tt}Q^{-1}`$ belongs to this span. Since $`F_t`$ has rank one,

```math
(F_t)_{aa}(F_t)_{bb}=(F_t)_{ab}(F_t)_{ba}=0.
```

The equality of the two diagonal entries therefore forces both to be zero. But $`\sum_tF_t=1`$, contradicting its ($`a,a`$)-entry. Thus $`c`$ is injective as well as surjective, and $`|I|=n`$.

It remains to show equality of the polynomials; rank alone does not give it. Let $`U\subset G`$ be the locus where the matrices $`1,r(g),\ldots,r(g)^{n-1}`$ are independent. It is open, since it is the union of the nonvanishing loci of their minors. It is dense: otherwise its closed complement contains a nonempty open set $`V`$. Choose $`x\in V`$. For every tuple $`a`$, the function $`h_{n,a,x}(Qr(g))`$ vanishes for $`g`$ sufficiently near $`1`$, because $`gx\in V`$. Hypothesis 2 therefore gives all order-$`n`$ power minors of $`\mathrm{diag}(T^{e\circ c})\widetilde r(x)`$ equal to zero. [§82.2](#proof-82-part-2), now with $`m=n`$, would imply $`n< n`$, a contradiction.

The set of Frobenius data whose Frobenius belongs to an open dense $`U`$ is a member of the defining “most Frobenii” filter: in every nonempty open $`V`$, choose the nonempty open $`O=V\cap U`$, with no excluded places. Intersect this member with hypothesis 1. At each remaining datum, the minimal polynomial has degree at least $`n`$ by membership in $`U`$, and at most $`n`$ by the monic annihilator. Thus it has degree exactly $`n`$. Both $`P_y`$ and the characteristic polynomial are monic degree-$`n`$ multiples of it, so both equal it. This completes the conditional rank and characteristic-polynomial argument.

The sole density assertion assumed here is precisely the existing draft [density of most Frobenius data](grh_dense_of_most_frobenii.md); no attached representation, spherical compatibility theorem, or new helper-gap asset is used. Its arithmetic content is not silently proved by this algebra.



<a id="proof-82-part-4"></a>

#### 4. Finite-family semisimplification and diagonal span

Let $`K=\overline{\mathbb Q}_\ell`$, and suppose for every complex embedding $`\tau:E\to\mathbb C`$ we are given a finite-dimensional continuous $`K`$-representation $`\rho_\tau`$ of $`G_E`$. The indexing set $`T=\mathrm{Hom}(E,\mathbb C)`$ is finite: a primitive element of the characteristic-zero number field has at most $`[E:\mathbb Q]`$ possible images, determined by its minimal polynomial, and determines the embedding. Thus $`V=\bigoplus_{\tau\in T}\rho_\tau`$ is finite dimensional.

Choose an invariant composition series of $`V`$ by induction on its dimension, and let $`V^{\mathrm{ss}}`$ be the direct sum of its simple quotients. This is an actual continuous representation over $`K`$. To see continuity of each quotient, choose bases adapted to the invariant subspaces; its matrix entries are diagonal blocks of the conjugated continuous original matrices. Thus no topology of a completion, infinite sum, or representation-realization theorem is needed. Matrices of a filtration are block triangular, so

```math
\mathrm{tr}V^{\mathrm{ss}}(g)=\mathrm{tr}V(g)=\sum_{\tau\in T}\mathrm{tr}\rho_\tau(g).
```

Write $`V^{\mathrm{ss}}=\bigoplus_{i=1}^sS_i^{\oplus m_i}`$, where the $`S_i`$ are pairwise nonisomorphic simple representations and $`m_i\geq1`$. Let $`W=\bigoplus_{i=1}^sS_i`$, retaining one copy of each. It is a continuous direct summand of $`V^{\mathrm{ss}}`$.

Here is a direct proof of the image-span assertion, including the simultaneous version of the simple-module density argument. Put $`A=\mathrm{span}_K(W(G))`$, a unital algebra since products of group matrices remain group matrices. Each $`S_i`$ is simple over $`A`$, and they are still pairwise nonisomorphic. A nonzero homomorphism between simple modules is an isomorphism. An $`A`$-endomorphism of $`S_i`$ is scalar: it has an eigenvalue in the algebraically closed field $`K`$, and the nonzero eigenspace is invariant, hence is all of $`S_i`$. Thus

```math
\mathrm{Hom}_A(S_i,S_j)=0\ (i\ne j),\qquad\mathrm{End}_A(S_i)=K.
```

Choose a basis $`e_{i,1},\ldots,e_{i,d_i}`$ of $`S_i`$, and consider the vector $`v=(e_{i,j})_{i,j}`$ in $`H=\bigoplus_iS_i^{\oplus d_i}`$. We claim $`Av=H`$. A submodule of a finite direct sum of simple modules has a complement: choose a submodule $`C`$, maximal among direct sums of simple modules disjoint from the given submodule $`U`$. If $`U+C\ne H`$, some original simple summand $`S\subset H`$ is not contained in $`U+C`$, so $`S\cap`$U+C$`=0`$ by simplicity. Then $`C+S`$ remains disjoint from $`U`$, contradicting maximality. Therefore $`H=U\oplus C`$. If $`U=Av`$ were proper, a simple summand of the nonzero complement and projection onto it would give a nonzero $`A`$-map $`f:H\to S_h`$ with $`f(v)=0`$, for some $`h`$. By the displayed Hom computations it has the form $`f((z_{i,j}))=\sum_j\lambda_jz_{h,j}`$. Then $`0=f(v)=\sum_j\lambda_je_{h,j}`$ forces every $`\lambda_j=0`$, contradiction.

The equality $`Av=H`$ means that arbitrary prescribed images of all the basis vectors $`e_{i,j}`$ are achieved simultaneously by a single $`a\in A`$. Hence

```math
A=\prod_i\mathrm{End}_K(S_i)
```

in the basis of $`W`$ formed by concatenating these bases. In particular $`A`$ contains every diagonal matrix on $`W`$. The same algebra acts on $`V^{\mathrm{ss}}`$ by $`B_i`$ repeated $`m_i`$ times. Its trace pairing is

```math
(B,C)\longmapsto\sum_i m_i\mathrm{tr}(B_iC_i),
```

and is nondegenerate: testing $`C`$ supported in block $`i`$ and equal to each matrix unit extracts $`m_i`$ times each entry of $`B_i`$; $`m_i\ne0`$ in the characteristic-zero field $`K`$. This verifies exactly the trace-nondegeneracy hypothesis needed below. The empty representation gives the empty product, and the assertions remain valid.



<a id="proof-82-part-5"></a>

#### 5. Exact trace-limit specialization to the semisimplification

Assume, for a filter $`F`$ of finite places, that each $`\rho_\tau`$ satisfies for $`F`$-almost every $`w`$ the following clauses at every valuation ring $`A`$ above $`w`$: it is good at $`A`$; the multiset-valued function $`J_\tau=\mathbf1_{\{\tau\}}J`$ occurs among its jumps; and $`P_w`$ kills it at every geometric Frobenius at $`A`$. Here “occurs” is exactly the relation

```math
a\preccurlyeq_{\mathrm{occ}} b\quad\Longleftrightarrow\quad a\ne0\ \Longrightarrow\ b\ne0.
```

Since $`T`$ is finite, all the hypotheses hold simultaneously on an $`F`$-large set of places. Fix one such $`w`$, and fix any $`A`$ above it. Apply the exact Statement of the existing draft [the local trace-limit theorem](grh_local_clauses_of_trace_limit.md) as follows. Its target is $`V^{\mathrm{ss}}`$, its outer index set is the singleton $`\{*\}`$ with its principal filter, its finite inner index set is $`T`$, all coefficients are $`a_{*,\tau}=1`$, and both relations are positive-multiplicity occurrence. Its hypothesis 4 holds because the outer index set is finite, so no common full jump multiset is required. Continuity, trace nondegeneracy, goodness, and the input occurrence clauses were verified or assumed above. Uniform trace convergence is exact equality, by [§82.4](#proof-82-part-4).

Check the quantified multiplicity implication (hypothesis 6), rather than assuming it. Fix a complex embedding $`\sigma`$, an integer $`u`$, and natural numbers $`x_\tau`$ with positive-multiplicity occurrence from the multiplicity in $`J_\tau(\sigma)`$ to $`x_\tau`$. If their weighted sum converges to $`N\in\mathbb N`$, the singleton filter says the constant $`\sum_\tau x_\tau`$ equals $`N`$ in $`K`$, hence as natural numbers, by characteristic zero. If the multiplicity in $`J(\sigma)`$ is nonzero, then $`J_\sigma(\sigma)=J(\sigma)`$ forces $`x_\sigma>0`$. Thus $`N=\sum_\tau x_\tau>0`$. This is precisely the required positive-multiplicity occurrence implication.

Consequently $`V^{\mathrm{ss}}`$ is good and has $`J`$ occurring among its jumps at $`A`$. For the polynomial conclusion, fix a geometric Frobenius $`s`$ at $`A`$; take the theorem's target polynomial and every input polynomial equal to $`P_w`$, and choose an integer bound $`B>\deg P_w`$. The coefficient-weighted traces then agree identically:

```math
\sum_\tau [X^h]P_w\mathrm{tr}\rho_\tau(g)
=[X^h]P_w\mathrm{tr}V^{\mathrm{ss}}(g).
```

All degree and convergence hypotheses hold, so $`P_w`$ kills $`V^{\mathrm{ss}}`$ at ($`A,s`$). The choices of $`A,s`$ were arbitrary; this proves the full asserted spherical clause for $`V^{\mathrm{ss}}`$, conditionally only on the given input clauses and the exact draft trace-limit statement. No use is made of that theorem's proof or of any stronger unstated version.



<a id="proof-82-part-6"></a>

#### 6. Local clauses on the multiplicity-free summand

Choose $`G`$-equivariant inclusion $`i:W\to V^{\mathrm{ss}}`$ and projection $`p:V^{\mathrm{ss}}\to W`$, with $`pi=1`$, by retaining one chosen copy of each $`S_i`$.

**Goodness.** We use the actual fixed-period definition in [goodness at a valuation](../definitions/grh_is_good_at.md) and [the fixed-period spanning definition of crystallinity](../definitions/grh_is_crystalline.md). If $`v_A(\ell)=1`$, inertia acts trivially on $`V^{\mathrm{ss}}`$; hence $`W(s)=pV^{\mathrm{ss}}(s)i=pi=1`$ for each inertia element. For every allowed local embedding pair $`L=(e,j)`$, set $`B=B_{\max}`$. The tensor maps $`1\otimes i`$ and $`1\otimes p`$ are $`B`$-linear and commute with the diagonal decomposition-group action, and their composite is the identity. Thus $`1\otimes p`$ sends fixed periods for $`V^{\mathrm{ss}}`$ to fixed periods for $`W`$. Any $`z\in B\otimes_{\mathbb Z_\ell}W`$ lifts to $`(1\otimes i)z`$. Express this lift as a finite $`B`$-linear combination of fixed periods in the larger module and apply $`1\otimes p`$. This expresses $`z`$ as a $`B`$-linear combination of fixed periods for $`W`$. Thus $`W`$ is crystalline for every allowed $`L`$, including the vacuous case where no $`L`$ exists. This proves all parts of goodness.

**Occurrence of jumps.** Conclusion 2 of [inheritance of local clauses along a retract](grh_local_clauses_of_retract.md) requires also $`ip=1`$, which fails for a proper summand. Instead fix all the local embedding, coefficient embedding, Galois compatibility, and integer $`u`$ data in the definition of a jump. Let $`D_u(U)`$ be the $`K`$-space of the corresponding semilinear Hodge–Tate maps for a representation $`U`$. Restriction to finitely many direct summands identifies this map space with the direct sum of their map spaces. Restriction preserves the near-identity condition. Conversely, a finite family of component maps gives their sum; for each vector intersect the finitely many component neighborhoods on which their equivariance holds. The intersection is still a neighborhood, so the sum satisfies the required condition. Semilinearity and the specified cyclotomic twist are preserved by restriction and addition. Consequently

```math
D_u(V^{\mathrm{ss}})=\bigoplus_i D_u(S_i)^{\oplus m_i},
\qquad D_u(W)=\bigoplus_iD_u(S_i).
```

This also handles the convention that dimension recorded as zero for infinite-dimensional spaces is zero for infinite-dimensional spaces. Because there are finitely many indices and every $`m_i\geq1`$, the two displayed spaces are either both finite dimensional or both infinite dimensional. If both infinite, both jump values are zero by the convention. If finite, their dimensions are respectively $`\sum_i m_i d_i`$ and $`\sum_i d_i`$, where $`d_i=\dim_K D_u(S_i)\in\mathbb N`$; one is positive precisely when the other is. Thus their jump values have exactly the same positive support, without imposing finiteness of the Hodge–Tate map spaces. Since $`J`$ occurs in the jumps of $`V^{\mathrm{ss}}`$, it occurs in those of $`W`$, for every one of the allowed local data.

**Killing polynomials.** Apply exactly conclusion 3 of the draft [inheritance of local clauses along a retract](grh_local_clauses_of_retract.md): take $`E'=E`$, both field maps and the automorphism of $`\Omega`$ to be identities, $`\phi=\mathrm{id}_{G_E}`$, and the neighborhood $`S=G_E`$. Its larger representation $`r'`$ is $`V^{\mathrm{ss}}`$, smaller $`r`$ is $`W`$, and its matrices $`P,P'`$ are $`i,p`$. The map $`\phi`$ is an open embedding, $`r'(g)i=i r(g)`$ holds for every $`g`$, and $`pi=1`$. The transported valuation ring is exactly $`A`$. Every $`s\in G_E`$ belongs to $`S`$, so whenever $`P_w`$ kills $`V^{\mathrm{ss}}`$ at ($`A,s`$), this conclusion gives that $`P_w`$ kills $`W`$ at the same pair. In particular this includes every permitted geometric Frobenius. The theorem's extra hypothesis $`ip=1`$ is not used, since it occurs only in conclusion 2.

[§82.4](#proof-82-part-4)–[§82.6](#proof-82-part-6) prove the following full conditional construction: from the finite family of continuous representations with their individual embedding-supported occurrence clauses and common killing polynomial, one obtains a single continuous representation $`W`$, in a basis with every diagonal matrix in its image span, satisfying goodness, occurrence of all $`J`$, and the same killing polynomials on an $`F`$-large set of places. The only local-transfer premises are the exact existing draft Statements [the local trace-limit theorem](grh_local_clauses_of_trace_limit.md) and [inheritance of local clauses along a retract](grh_local_clauses_of_retract.md).


<a id="proof-83"></a>

### 83. The Hodge–Tate polynomial transfer for the rank argument

<a id="proof-83-part-1"></a>

#### 1. The precise three existing inputs

The following three results supply the conditional inputs.

1. [Tate vanishing for nonzero twists](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md), **[Galois invariants of the Tate twists of C (Tate's theorem)](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md)**. If $`L/\mathbb Q_p`$ is finite and $`C=\mathbb C_p`$, then $`C^{G_L}=L`$ and $`C(q)^{G_L}=0`$ for every nonzero integer $`q`$, where the action on $`C(q)`$ is $`g*x=\chi(g)^q g(x)`$. Only the second clause is needed below. Its Statement allows the more general complete discretely valued characteristic-zero field with perfect residue field; the finite-extension specialization suffices.

2. [the Hodge–Tate frame theorem](grh_exists_is_hodge_tate_frame.md), **[Hodge–Tate frames for potentially crystalline representations](./grh_exists_is_hodge_tate_frame.md)**. Let $`j:\Gamma\to G_p`$ have open image. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra algebraic over $`\mathbb Z_p`$, $`T`$ a finite free $`R`$-module with the compatible scalar tower, and $`\rho`$ an $`R`$-linear representation which is potentially crystalline in the project-defined sense. For every $`\mathbb Z_p`$-algebra map $`\gamma:R\to C`$, in a specified finite basis there are $`H\in\mathrm{GL}_I(C)`$ and $`\kappa:I\to\mathbb Z`$ such that, for $`j(g)`$ sufficiently near $`1`$,

   $`\displaystyle N_\gamma(g)\,j(g)(H)\,\mathrm{diag}(\chi(j(g))^{\kappa_i})=H.`$

   Here $`N_\gamma(g)`$ is the matrix of $`\rho(g)`$ with $`\gamma`$ applied entrywise. Its jump conclusion is

   $`\displaystyle \mathrm{jump}(\rho,\gamma,u)=\#\{i\in I:\kappa_i=u\}\qquad(u\in\mathbb Z).`$

   The Statement also gives a basis of semilinear Hodge–Tate maps with coordinate matrix $`H^{-1}`$, which is consistent with this sign convention but is not additionally needed.

3. [existence of a local decomposition-group embedding](grh_exists_induces_place.md), **[An open embedding of the decomposition group into the local Galois group](./grh_exists_induces_place.md)**. Let $`E`$ be a number field with its specified embedding $`a_E:E\to\Omega`$, let $`G_E=\mathrm{Gal}(\Omega/E)`$, fix $`\epsilon:\Omega\to\overline{\mathbb Q}_p`$, and set $`A=\epsilon^{-1}(\mathcal O_{\overline{\mathbb Q}_p})`$. The Statement provides $`j:D_A\to G_p`$ which is a homeomorphism onto an open subgroup, satisfies $`j(d)(\epsilon(x))=\epsilon(d(x))`$, and has image exactly the subgroup fixing $`\epsilon(a_E(E))`$. Its profinite-Galois hypotheses are the usual ones for this absolute Galois group. Thus $`(\epsilon,j)`$ is an allowed local embedding pair in the project's goodness and jump definitions, with the subspace topology on $`D_A`$.

No assertion named an attached-representation assertion, a standard compatibility assertion, or an odd-rank compatibility assertion is used. Neither [Hodge–Tate map injectivity](../library/fontaine_padic_galois_representations/assets/lib_hodge_tate_map_injective.md) nor a missing global cocharacter asset is needed.



<a id="proof-83-part-2"></a>

#### 2. Weight splitting of a stable subspace, proved directly from Tate vanishing

Let $`S`$ be a finite ordered set, let $`u_s\in\mathbb Z`$, and let $`U`$ be an open subgroup of $`G_p`$. Equip $`C^S`$ with the semilinear action

```math
\tau(g)(z)_s=\chi(g)^{u_s}g(z_s)\qquad(g\in U).
```

This is a group action: the Galois action fixes the values of $`\chi`$ in $`\mathbb Q_p`$, and $`\chi`$ is multiplicative. Let $`W\subset C^S`$ be a $`C`$-linear subspace stable under every $`\tau(g)`$, $`g\in U`$. Then $`W`$ is the direct sum of its intersections with the coordinate subspaces of equal weight:

```math
W=\bigoplus_{q\in u(S)}\left(W\cap C^{\{s:u_s=q\}}\right).
```

**Proof.** Gaussian elimination gives a reduced row-echelon basis $`(w_b)_{b\in B}`$ of $`W`$, where $`B\subset S`$ is the pivot set. The pivot-coordinate map $`W\to C^B`$ is an isomorphism; $`w_b`$ is the unique vector with pivot coordinates $`(w_b)_{b'}=\delta_{bb'}`$. For $`g\in U`$, the vector $`\chi(g)^{-u_b}\tau(g)w_b`$ belongs to $`W`$ and has exactly these same pivot coordinates, since $`g(0)=0`$ and $`g(1)=1`$. Uniqueness implies

```math
\chi(g)^{u_s-u_b}g((w_b)_s)=(w_b)_s
\qquad(s\in S,\ g\in U).
```

An open subgroup of $`G_p`$ is $`G_L`$ for a finite extension $`L/\mathbb Q_p`$ inside $`\overline{\mathbb Q}_p`$: it contains an open normal subgroup fixing a finite Galois extension, and finite Galois correspondence identifies the intermediate fixed field. Thus if $`u_s-u_b\ne0`$, the displayed coordinate is an invariant in $`C(u_s-u_b)^{G_L}`$, and is zero by precisely the nonzero-twist clause of input 1. Each $`w_b`$ is supported on coordinates of the single weight $`u_b`$. Grouping this basis by weight proves the direct-sum assertion. If $`W=0`$ or $`S`$ is empty, the assertion is immediate. This argument requires no descent of the weight-zero coordinates and no semisimplicity theorem.



<a id="proof-83-part-3"></a>

#### 3. Polynomial vanishing on a twisted orbit implies Laurent vanishing

Let $`B`$ be a finite set of variables, $`x=(x_b)_{b\in B}\in C^B`$, $`k_b\in\mathbb Z`$, and $`F\in C[X_b:b\in B]`$. Suppose that on some neighborhood of $`1`$ in $`G_p`$,

```math
F\bigl((\chi(g)^{-k_b}g(x_b))_{b\in B}\bigr)=0.
```

Then

```math
F\bigl((T^{k_b}x_b)_{b\in B}\bigr)=0
\quad\text{in }C[T,T^{-1}].
```

**Proof.** Write $`F=\sum_{\alpha\in S}a_\alpha X^\alpha`$, where $`S\subset\mathbb N^B`$ is its finite support; the zero polynomial is immediate. Put

```math
w_\alpha=\sum_b\alpha_b k_b,\qquad y_\alpha=x^\alpha.
```

Choose an open subgroup $`U\subset G_p`$ contained in the neighborhood of vanishing. This is possible because the Krull topology has a basis of open subgroups at $`1`$. On $`C^S`$ use [§83.2](#proof-83-part-2)'s action with $`u_\alpha=-w_\alpha`$. Let $`y=(y_\alpha)_{\alpha\in S}`$ and

```math
W=\mathrm{span}_C\{\tau(g)y:g\in U\}.
```

For $`h,g\in U`$, $`\tau(h)\tau(g)y=\tau(hg)y`$; applying $`\tau(h)`$ to a linear combination conjugates its coefficients and still gives a linear combination of orbit vectors. Thus $`W`$ is stable under every $`\tau(h)`$. The linear functional $`\lambda(z)=\sum_\alpha a_\alpha z_\alpha`$ annihilates each orbit vector because

```math
\lambda(\tau(g)y)
=\sum_\alpha a_\alpha\chi(g)^{-w_\alpha}g(x^\alpha)
=F\bigl((\chi(g)^{-k_b}g(x_b))_b\bigr)=0.
```

Hence $`\lambda(W)=0`$. Since $`1\in U`$, $`y\in W`$. By [§83.2](#proof-83-part-2), its coordinate projection $`y^{(w)}`$ onto $`\{\alpha:w_\alpha=w\}`$ belongs to $`W`$ for every integer $`w`$ occurring among these finitely many weights. Therefore

```math
\sum_{\alpha:w_\alpha=w}a_\alpha x^\alpha
=\lambda(y^{(w)})=0.
```

But these are exactly the Laurent coefficients:

```math
F\bigl((T^{k_b}x_b)_b\bigr)
=\sum_w T^w\sum_{\alpha:w_\alpha=w}a_\alpha x^\alpha=0.
```

The coefficients $`a_\alpha`$ are arbitrary elements of $`C`$; they were never assumed algebraic or fixed by $`U`$. Zero coordinates of $`x`$ and negative or repeated weights cause no problem. No freeness assumption on the integers is used at this stage. This proves the specific polynomial orbit assertion that the source calls the cocharacter polynomial-vanishing assertion, conditionally only on input 1 and without assuming that assertion.



<a id="proof-83-part-4"></a>

#### 4. Exact transfer from a local frame to the global matrix image

Let $`E`$ be as above, set $`K=\overline{\mathbb Q}_p`$, and let $`c:K\hookrightarrow C`$ be the canonical continuous inclusion. Let $`I`$ be finite and let $`r:G_E\to\mathrm{GL}_I(K)`$ be a continuous representation. Let $`D\le G_E`$ have the subspace topology and an open embedding $`j:D\to G_p`$. Suppose for some $`H\in\mathrm{GL}_I(C)`$ and $`\kappa:I\to\mathbb Z`$ the local frame identity of input 2 holds for $`N(g)=c(r(g))`$, for $`j(g)`$ sufficiently near $`1`$. Set $`Q=H^{-1}`$.

Then for every polynomial function $`h`$ on $`I\times I`$ matrices over $`C`$,

```math
\left[h\bigl(Qc(r(g))\bigr)=0\text{ for all }g\in G_E\text{ sufficiently near }1\right]
\ \Longrightarrow\ 
h\bigl(\mathrm{diag}(T^\kappa)Q\bigr)=0
\text{ in }C[T,T^{-1}].
```

**Proof.** Write $`D_\kappa(t)=\mathrm{diag}(t^{\kappa_i})`$. The frame identity is $`N(d)j(d)(H)D_\kappa(\chi(j(d)))=H`$. Right multiplication by $`D_\kappa(\chi(j(d)))^{-1}j(d)(H)^{-1}`$, followed by left multiplication by $`Q`$, gives exactly

```math
Qc(r(d))=D_\kappa(\chi(j(d)))^{-1}\,j(d)(Q).
```

In particular its $`(i,l)`$-entry is $`\chi(j(d))^{-\kappa_i}j(d)(Q_{il})`$. This is left multiplication by the diagonal matrix, not right multiplication, and the exponent is negative in the Galois orbit.

Let $`V\subset G_E`$ be an identity neighborhood on which the assumed vanishing holds. The inclusion $`D\to G_E`$ is continuous, so $`D\cap V`$ is an identity neighborhood in $`D`$. Because $`j`$ is a homeomorphism onto an open subgroup, its image contains an identity neighborhood in $`G_p`$. Intersect this neighborhood with one on which the frame identity holds and with $`j(D)`$, and choose an open subgroup $`U\le G_p`$ in the intersection. For every $`g\in U`$, its unique preimage $`d=j^{-1}(g)`$ then satisfies both identities. Thus

```math
h\bigl((\chi(g)^{-\kappa_i}g(Q_{il}))_{(i,l)\in I\times I}\bigr)=0
\qquad(g\in U).
```

Apply [§83.3](#proof-83-part-3) with variable set $`B=I\times I`$, $`x_{(i,l)}=Q_{il}`$, and $`k_{(i,l)}=\kappa_i`$. Its Laurent substitution is the matrix with entries $`T^{\kappa_i}Q_{il}`$, precisely $`\mathrm{diag}(T^\kappa)Q`$. This proves the transfer for every $`h`$ required in [§82.3](#proof-82-part-3). No openness of $`D`$ inside the global Galois group is required; the open image needed is that of $`j`$ in the local Galois group.

This also covers the empty matrix index set: polynomial functions are constants and the assumed constant vanishing implies the conclusion. In the rank application, the occurrence of $`n>0`$ free integers already excludes that case.



<a id="proof-83-part-5"></a>

#### 5. Goodness and jump occurrence supply the exact frame and free integers

Fix a ring isomorphism $`\iota_p:\mathbb C\to K`$, a number-field embedding $`a_E:E\to\Omega`$, and an embedding $`\epsilon:\Omega\to K`$. Set

```math
A=\epsilon^{-1}(\mathcal O_K),\qquad
\sigma=\iota_p^{-1}\circ\epsilon\circ a_E:E\to\mathbb C.
```

Assume $`r`$ is good at $`A`$ in the exact definition [goodness at a valuation](../definitions/grh_is_good_at.md). Let $`J`$ be the prescribed multiset-valued function on complex embeddings. Assume $`J`$ occurs among the jumps of $`r`$ at $`A`$, meaning [the quantified jump-multiplicity relation](../definitions/grh_jumps_rel_at.md) with the relation

```math
a\preccurlyeq_{\mathrm{occ}} b\quad\Longleftrightarrow\quad(a\ne0\Longrightarrow b\ne0).
```

Let $`n>0`$ and let $`e_1,\ldots,e_n\in\mathbb Z`$ be free integers in the bounded equal-total-degree sense of [§82.1](#proof-82-part-1), with each $`e_t\in J(\sigma)`$.

**Local embedding.** Apply input 3 to $`\Gamma=G_E`$, $`\epsilon`$, and the chosen $`A`$. This gives $`j:D_A\to G_p`$ and an actual allowed pair $`L=(\epsilon,j)`$, rather than relying on a potentially vacuous universal clause of goodness. The group $`G_E`$ has the absolute profinite Galois topology and action required by that Statement.

**Potential crystallinity.** By goodness, the restriction $`\rho=r|_{D_A}`$ is crystalline for this pair. Its globally $`D_A`$-fixed period vectors span $`B\otimes_{\mathbb Z_p}K^I`$ over $`B`$, with $`B=B_{\max}`$ as fixed in the opening convention for the project goodness predicate. Every such fixed vector is fixed on an identity neighborhood as well, so the near-identity fixed period vectors contain a spanning set. This is precisely [the near-fixed-period spanning definition of potential crystallinity](../definitions/grh_is_pot_crys.md), not an unmentioned comparison with another convention for potentially crystalline representations.

**Frame hypotheses.** Take $`R=K`$, $`T=K^I`$, its standard coordinate basis, and $`\gamma=c`$. The scalar tower with $`\mathbb Z_p`$ is the canonical one. Every element of $`K`$ is algebraic over $`\mathbb Q_p`$ and hence satisfies a nonzero polynomial with coefficients in $`\mathbb Z_p`$ after clearing finitely many coefficient denominators. Thus $`R`$ has exactly the algebraicity hypothesis in input 2. The free rank is $`|I|`$, and $`j`$ has open image by the preceding local embedding. Input 2 therefore supplies an invertible $`H`$ and integers $`\kappa_i`$, their frame identity, and

```math
\mathrm{jump}_L(\rho,c,u)=\#\{i\in I:\kappa_i=u\}.
```

**Occurrence check with the actual quantified embeddings.** In [the quantified jump-multiplicity relation](../definitions/grh_jumps_rel_at.md), take the allowed pair $`L=(\epsilon,j)`$, coefficient embedding $`\gamma=c`$, and coefficient Galois element $`g=1\in G_p`$. Its compatibility requirement $`\gamma(x)=c(g(x))`$ holds for every $`x\in K`$. Its complex embedding is then exactly $`\iota_p^{-1}\circ1^{-1}\circ\epsilon\circ a_E=\sigma`$. Since $`e_t\in J(\sigma)`$, its multiplicity is nonzero, and occurrence gives

```math
0\ne\mathrm{jump}_L(\rho,c,e_t)
=\#\{i\in I:\kappa_i=e_t\}.
```

Hence every $`e_t`$ is in the range of $`\kappa`$, exactly the free-integer occurrence required in [§82.3](#proof-82-part-3). Equality of the whole jump multisets is unnecessary. If the stronger [equality of jump multiplicities](../definitions/grh_has_jumps_at.md) holds, it implies this occurrence condition immediately. The frame jump formula also makes these particular jump spaces finite-dimensional, so the definition's convention of recording infinite dimension as zero creates no inference gap here.

Set $`Q=H^{-1}`$ and apply [§83.4](#proof-83-part-4). This supplies the full polynomial-transfer hypothesis over $`k=C`$ with $`K\hookrightarrow k`$ the canonical continuous inclusion, as well as every free integer in the range of $`\kappa`$. Freeness itself remains the stated assumption on $`e`$; it has not been inferred from Hodge–Tate theory.


<a id="proof-84"></a>

### 84. The ordinary-cohomology occurrence implication for arbitrary correspondences

The general source inputs used in this section are [Natural algebraic Hodge–Tate comparison for smooth proper schemes](../library/faltings_padic_hodge_1988/assets/lib_faltings_algebraic_hodge_tate_comparison.md), [Holomorphic Atiyah–Bott trace formula for correspondences](../library/kondyrev_prikhodko_correspondences/assets/lib_kp_coherent_correspondence_trace_formula.md), [Relative duality and étale normalization for smooth proper correspondences](../library/kondyrev_prikhodko_correspondences/assets/lib_kp_relative_duality_etale_normalization.md).

<a id="proof-84-part-1"></a>

#### 1. Scope and external theorem boundary

This route replaces the source test-functor Ext groups throughout by ordinary cohomology. It does not identify those Ext groups with anything. Write

```math
V^n(Y)=H^n_{\mathrm{et}}(Y_{\Omega},\mathbb Q_\ell),\qquad 0\leq n\leq 2d.
```

Here Y is a smooth proper E-scheme of pure dimension d. In the application $`Y=Z`$, the Model base; its generic covers $`W_I`$ have these same properties by the proved generic finite-étale torsor argument in [§81.2](#proof-81-part-2)–3. Integral $`W_I`$ are only projective and reduced; smooth integral covers are never assumed.

The natural algebraic Hodge–Tate comparison and the coherent correspondence trace formula supply the following general inputs. The former applies to smooth proper schemes over the fraction field of a complete mixed-characteristic [discrete valuation ring](../library/stacks_etale_descent_specialization/definitions/lib_stacks_discrete_valuation_ring.md) with perfect residue field, in [the Hodge–Tate comparison-base convention](../library/faltings_padic_hodge_1988/definitions/lib_faltings_hodge_tate_base.md). It identifies completed étale cohomology with coherent Hodge cohomology, with twist minus the differential degree, naturally for pullback. The latter is Kondyrev–Prikhodko, *Holomorphic Atiyah–Bott Formula for Correspondences*, Definitions 1.2–1.4 and Theorem 1.6: for smooth proper schemes over an algebraically closed field, a correspondence transverse to the diagonal whose first leg is étale at its coincidences, and a perfect coefficient complex with a map from second-leg pullback to first-leg exceptional pullback, its supertrace is the sum of local fibre supertraces divided by the tangent determinant. The coefficient target is $`c^!`$. Its duality right adjoint, adjunction counit and canonical étale trivialization are the ones used below. The global differential normalization needed for this application is constructed and proved in [§84.3](#proof-84-part-3).


<a id="proof-84-part-2"></a>

#### 2. Hodge–Tate weight, scalar embeddings, and normalized transfer

Fix a place v above ell and an embedding $`e:E\to \overline{\mathbb Q}_\ell`$ inducing it. Put $`K=E_v`$ and $`C=completion(\overline{\mathbb Q}_\ell)`$. Then K is a finite extension of $`Q_\ell`$, its ring of integers is a complete DVR, and its residue field is finite, hence perfect. Smoothness, properness and pure dimension survive $`E\to K`$. These verify all the geometric and base-field hypotheses of the algebraic Hodge–Tate theorem for Z and every generic $`W_I`$, with no good-reduction hypothesis needed. For $`n=q+h`$ the comparison is

<a id="eq-p84.O1"></a>

```math
C\otimes_{\mathbb Q_\ell}V^{q+h}(Y)
\simeq \bigoplus_{r+s=q+h}
H^s(Y_K,\Omega^r_{Y_K/K})\otimes_K C(-r).                 \qquad\text{(p84.O1)}
```

The degree-h summand is precisely $`H^q(\Omega^h)\otimes C(-h)`$, not $`H^h(\Omega^q)`$, and has semilinear Galois character $`\chi^{-h}`$. This is the stated Hodge–Tate weight convention. The jump predicate uses maps with $`f(\rho(g)x)=\chi(g)^{-h}g(f(x))`$ locally near 1; it has the same positive label h for a C(-h) constituent. Thus there is no unrecorded sign reversal in passing from the source's h to ordinary cohomology.

Naturality means that for every E-morphism $`u:W\to Z`$ the restriction of $`u^*`$ on the left of [(p84.O1)](#eq-p84.O1) to its h-summand is the ordinary coherent pullback

```math
H^q(Z_K,\Omega^h)\longrightarrow H^q(W_K,\Omega^h)
```

after tensoring by C(-h). It is one simultaneous natural comparison for all legs, not a choice of a different comparison for each leg. Only this pullback compatibility, not a comparison for arbitrary proper pushforwards, is required for [§84.4](#proof-84-part-4).

For a generic torsor $`\pi :W\to Z`$ of degree m and group $`\Delta`$, the previously proved ordinary transfer satisfies

<a id="eq-p84.O2"></a>

```math
\pi_*\pi^*=1,\qquad
\pi^*\pi_*={1\over m}\sum_{\delta\in\Delta}\delta^*,
\qquad \pi_*={1\over m}\mathrm{Tr}_{\pi}.              \qquad\text{(p84.O2)}
```

There is an identical coherent calculation: $`\pi`$ is étale, $`\Omega_W^h=\pi^*\Omega_Z^h`$; on an étale trivialization the coherent trace sums the sheets. Its two composites are m and the deck sum. Division by m is legal in characteristic zero. Consequently [(p84.O1)](#eq-p84.O1) commutes with normalized trace, without importing a separate trace-compatibility assertion: $`\pi^*`$ is an isomorphism onto $`\Delta`$-invariants in both theories, the comparison commutes with $`\pi^*`$ and with every $`\delta^*`$, and its normalized trace is the unique inverse of $`\pi^*`$ after the averaging projector. These facts determine the normalized trace on the entire space. They work also when ell divides m, since normalization is rational.

In particular every tower operator defined by invariant pullback descent has the same coherent operator on each Hodge–Tate summand. If a finite coset sum satisfies

<a id="eq-p84.O3"></a>

```math
\pi_I^*T_b=\sum_q b(q)u_{I,q}^*,                           \qquad\text{(p84.O3)}
```

then its coherent analogue satisfies exactly the same identity with exactly the same coefficients. The deck invariance required for this descent is explicit: the deck action replaces q by $`\kappa q`$; a Hecke coset function is left-K-invariant, so reindexing its finite support fixes the sum. Its image is therefore invariant, and [(p84.O2)](#eq-p84.O2) gives $`T_b`$ and [(p84.O3)](#eq-p84.O3). Refining levels preserves [(p84.O3)](#eq-p84.O3) by the transition identities and injectivity of $`\pi_I^*`$. This proves independence of the chosen sufficiently deep level for one finite coset sum.

Arithmetic coefficients must be handled before completion. Let $`F=\overline{\mathbb Q}_\ell`$, $`\gamma :F\to C`$ be the coefficient embedding, and $`\epsilon=\gamma \circ \iota_\ell :\mathbb C\to \gamma(F)`$. Every coefficient in a separator belongs to $`\gamma(F)`$ by the finite-algebra separator argument in [§80](#proof-80). Pull it back through $`\epsilon`$, obtaining a complex coefficient. Since $`\epsilon`$ is an injective field isomorphism onto $`\gamma(F)`$, and $`e=\epsilon |_E`$ for the embedding under consideration, a matrix identity after scalar extension to C is equivalent to the corresponding coherent matrix identity after extension to $`\mathbb C`$ along this E-embedding. Indeed the matrices for pullbacks on coherent E-cohomology are over E, and scalar extension by a field is faithful. This transfers vanishing; it never applies $`\epsilon^{-1}`$ to an arbitrary completed p-adic number. Repeating for another $`\gamma`$ repeats this check for its corresponding complex embedding.



<a id="proof-84-part-3"></a>

#### 3. The coefficient map for an arbitrary test correspondence

Let k be algebraically closed of characteristic zero. Let W,Z be smooth proper pure d-dimensional k-schemes, $`c,u:W\to Z`$. The map c in cohomological nullity is arbitrary; it need not be the torsor $`\pi`$ and need not be everywhere étale. This distinction is essential.

The precise duality inputs are [Smooth Verdier transitivity has the relative-forms-first normalization](../library/nayak_sastry_duality_transitivity_ii/assets/lib_ns_smooth_verdier_transitivity.md), with [Convention (ordinary exceptional pullback and its canonical comparisons)](../library/nayak_sastry_duality_transitivity_ii/definitions/lib_ns_ordinary_duality.md), [Definition (Nayak–Sastry specified Verdier isomorphism)](../library/nayak_sastry_duality_transitivity_ii/definitions/lib_ns_verdier_isomorphism.md) and [Definition (Verdier transform of the smooth composition map)](../library/nayak_sastry_duality_transitivity_ii/definitions/lib_ns_smooth_composition_map.md), and [Perfect tensor factors commute with the right adjoint of derived pushforward](../library/stacks_perfect_tensor_duality/assets/lib_stacks_perfect_tensor_duality.md).

The following construction fixes the duality isomorphism globally and proves its exact normalization on the étale locus. Its general inputs are the Verdier isomorphism and normalized smooth transitivity of Nayak–Sastry, *Grothendieck Duality and Transitivity II*, Definition 3.1.5 and Theorem 7.2.4, together with canonical étale exceptional pullback (equation (2.2.1)) and proper adjunction trace (equation (2.4.1)). Their companion *Transitivity I*, §3, includes every separated finite-type morphism of ordinary noetherian schemes in the permitted category. Perfect tensor compatibility is [Stacks Lemma 48.8.1, tag 0A9T](https://stacks.math.columbia.edu/tag/0A9T). All schemes below are smooth of finite type over a field, hence noetherian, and all morphisms used are separated and of finite type. Thus these hypotheses apply also on the nonproper étale open used in the normalization check.

Let k be a field of characteristic zero. Let W and Z be smooth proper k-schemes of pure dimension d, and let $`c:W\to Z`$ be a k-morphism. It is proper: its graph is closed since Z is separated, and the projection $`W\times Z\to Z`$ is proper. Write $`\omega_Y=\Omega^d_{Y/k}`$, and write $`c^!`$ for the right adjoint of $`Rc_*`$ on quasi-coherent derived categories. For every [perfect complex](../library/stacks_perfect_tensor_duality/definitions/lib_stacks_perfect_complex.md) E on Z there is a natural isomorphism

<a id="eq-p84.O4"></a>
<a id="eq-p84.N1"></a>

```math
J_{c,E}:c^!E\xrightarrow{\sim}Lc^*E\otimes^{\mathbf L}\omega_W\otimes c^*\omega_Z^{-1}.                 \qquad\text{(p84.N1)}
```

It can be chosen simultaneously for all c using the absolute Verdier isomorphisms. On the open locus $`U\subset W`$ where $`e=c|_U`$ is étale, the canonical map $`e^*E\to e^!E`$, followed by J, is

<a id="eq-p84.N2"></a>

```math
\alpha\longmapsto\alpha\otimes\det(de),                  \qquad\text{(p84.N2)}
```

where $`\det(de)`$ is the nowhere vanishing section of $`\omega_U\otimes e^*\omega_Z^{-1}`$ defined by top differential pullback. In particular J is normalized by the differential, rather than just specified up to an unspecified unit.

##### Global isomorphism

Put $`p_Y:Y\to\mathrm{Spec}k`$ and $`D_Y=p_Y^!k`$. Fix the absolute Verdier map $`v_Y:\omega_Y[d]\to D_Y`$ of Definition 3.1.5. These are genuine maps, not arbitrary choices of identifications of line bundles. Write $`L=c^!\mathcal O_Z`$. [Perfect tensor compatibility](../library/stacks_perfect_tensor_duality/definitions/lib_stacks_duality_tensor_map.md), applied to the perfect line complex $`D_Z`$, and transitivity give

<a id="eq-p84.N3"></a>

```math
c^*\omega_Z[d]\otimes^{\mathbf L}L
\xrightarrow{c^*v_Z\otimes1}Lc^*D_Z\otimes^{\mathbf L}c^!\mathcal O_Z
\xrightarrow{\chi_c}c^!D_Z
\xrightarrow{\tau}D_W
\xrightarrow{v_W^{-1}}\omega_W[d].                       \qquad\text{(p84.N3)}
```

Here $`\tau`$ is the canonical composition isomorphism of right adjoints to $`Rp_{W*}=Rp_{Z*}Rc_*`$. Since the first tensor factor is an invertible sheaf shifted by d, [(p84.N3)](#eq-p84.N3) forces L to have cohomology in degree zero alone, and that cohomology is an invertible sheaf. Hence L is canonically represented by that sheaf. Taking $`H^{-d}`$ in [(p84.N3)](#eq-p84.N3), in its displayed factor order, gives

<a id="eq-p84.N4"></a>

```math
Q_c:c^*\omega_Z\otimes L\xrightarrow{\sim}\omega_W.       \qquad\text{(p84.N4)}
```

Define $`J_{c,O}`$ by currying this ordinary line-bundle pairing:

```math
L\xrightarrow{\sim}\mathrm{Hom}(c^*\omega_Z,\omega_W)
=\omega_W\otimes c^*\omega_Z^{-1}.
```

Finally use $`\chi_c`$ for the perfect complex E to obtain [(p84.N1)](#eq-p84.N1). Every map used is global and natural. This construction works also for components on which c is nowhere étale. It never extends an isomorphism from a dense étale locus. Disconnected schemes are harmless because the pure dimension and the same shift d hold on each component.

For completeness, the perfect tensor isomorphism is formal from adjunction and the projection formula: for any M,

```math
\begin{aligned}
\mathrm{Hom}(M,c^!(E\otimes F))
&=\mathrm{Hom}(Rc_*M,E\otimes F)\\
&=\mathrm{Hom}(Rc_*M\otimes E^\vee,F)\\
&=\mathrm{Hom}(M\otimes Lc^*E^\vee,c^!F)\\
&=\mathrm{Hom}(M,Lc^*E\otimes c^!F).
\end{aligned}
```

Yoneda gives $`\chi_c`$. This is the argument of tag 0A9T and explains why no unstated global smoothness or finiteness of c is needed.

##### Étale normalization

Exceptional inverse image, its composition maps, and its perfect tensor maps restrict compatibly to open subsets. Consequently the restriction of [(p84.N3)](#eq-p84.N3) to U is exactly the analogous construction for $`e:U\to Z`$ and $`p_U`$. Although U need not be proper over k, its Verdier map and exceptional inverse image are defined for these separated finite-type maps. We do not identify $`e^!`$ with the right adjoint of $`Re_*`$ when e is nonproper.

First check the zero-dimensional normalization of the Verdier map itself. For a separated étale map e, its diagonal is an open and closed immersion. The fundamental local isomorphism for this immersion has regular-sequence length zero: its Koszul complex is O in degree zero and its determinant is the unit line with generator 1. In the defining diagram (3.1.2), canonical étale pullback (2.2.1) identifies both projections' exceptional pullbacks with ordinary pullback. Base change and composition become the usual pullback identifications. The length-zero fundamental local isomorphism and the bottom identity $`e\circ\mathrm{id}=e`$ introduce the identity map. Thus Definition 3.1.5 identifies $`v_e:\mathcal O_U\to e^!\mathcal O_Z`$ with the canonical étale identification. In particular its generator is +1, with no adjustable scalar or orientation sign.

Now apply Theorem 7.2.4 to the two smooth maps $`e:U\to Z`$ of relative dimension zero and $`p_Z:Z\to\mathrm{Spec}k`$ of relative dimension d. By (7.1.1), its lower composite is precisely the tensor/composition part of [(p84.N3)](#eq-p84.N3). By (7.2.1) its differential version sends a top form $`\beta`$ on Z, tensored with $`1\in \Omega^0_{U/Z}`$, to $`de(\beta)`$. Therefore

<a id="eq-p84.N5"></a>

```math
Q_e(\beta\otimes1)=de(\beta).                            \qquad\text{(p84.N5)}
```

The curried version says $`J_{e,O}(1)=\det(de)`$. Perfect tensor compatibility now gives [(p84.N2)](#eq-p84.N2) for E. This calculation is made on the entire étale open U, so its restrictions agree on overlaps. No local choices of coordinates enter the construction. If coordinates are used to express it, changing target top frame by a unit a and source top frame by a unit b changes the matrix determinant by $`e^*a/b`$ and changes the quotient frame by $`b/e^*a`$; their product is unchanged. Thus the displayed determinant section glues with exactly the global J.

The sign check is explicit: the smooth-composition formula places the relative e-forms before the pulled-back Z-forms. There are zero such relative forms, so no wedge permutation occurs. Equation [(p84.N4)](#eq-p84.N4) takes cohomology before any line-bundle rearrangement; it does not commute the two complexes shifted by d and $`-d`$. All subsequent contractions are of sheaves in degree zero. This avoids an unsupported shift-cancellation sign convention. ∎

##### Global coefficient and its local form

Let $`0\le h\le d`$ and $`E=\Omega_Z^h`$. The ordered perfect wedge pairing identifies

<a id="eq-p84.N6"></a>

```math
c^*\Omega_Z^h\otimes\omega_W\otimes c^*\omega_Z^{-1}
\simeq\mathrm{Hom}(c^*\Omega_Z^{d-h},\omega_W),
\quad
(\alpha\otimes\theta\otimes\lambda)(\beta)
=\lambda(\alpha\wedge\beta)\theta.                       \qquad\text{(p84.N6)}
```

Define $`\delta_c:\Omega_W^h\to c^!\Omega_Z^h`$ using [(p84.N1)](#eq-p84.N1), [(p84.N6)](#eq-p84.N6), and the formula

<a id="eq-p84.O5"></a>
<a id="eq-p84.N7"></a>

```math
\delta_c(\eta)(\beta)=\eta\wedge dc(\beta).               \qquad\text{(p84.N7)}
```

This is $`\mathcal O_W`$-linear and regular everywhere, including the ramification locus and components with no étale points. In particular, its definition never divides by the Jacobian. The order $`\eta \wedge dc(\beta)`$ matches the order $`\alpha \wedge \beta`$ in [(p84.N6)](#eq-p84.N6); replacing one order alone would introduce the unwanted factor $`(-1)^{h(d-h)}`$.

On U, let $`\eta =de(\alpha)`$, possible uniquely since e is étale. Then

```math
\eta\wedge de(\beta)=de(\alpha\wedge\beta).
```

By [(p84.N2)](#eq-p84.N2), canonical étale exceptional pullback sends $`\alpha`$ to $`\alpha \otimes\det(de)`$, whose image under [(p84.N6)](#eq-p84.N6) is exactly this functional. Hence under $`e^!=e^*`$, $`\delta_e`$ is $`(de^*)^{-1}`$ on h-forms. For any second map $`u:W\to Z`$, the global [lax coefficient](../library/kondyrev_prikhodko_correspondences/definitions/lib_kp_lax_correspondence.md)

<a id="eq-p84.O6"></a>
<a id="eq-p84.N8"></a>

```math
b_{c,u}:u^*\Omega_Z^h\xrightarrow{du}\Omega_W^h
\xrightarrow{\delta_c}c^!\Omega_Z^h                     \qquad\text{(p84.N8)}
```

therefore becomes $`(dc^*)^{-1}du^*`$ at every point where c is étale. Here $`dc^*`$ denotes the induced map on h-covectors; on one-forms it is the transpose of the tangent derivative. This local formula contains no inverse of du.

In coordinates, if C and D are the tangent matrices of c and u at a coincidence with C invertible, [(p84.N8)](#eq-p84.N8) on one-forms has matrix $`C^{-T}D^T=(DC^{-1})^T`$, and on h-forms its h-th exterior power. Consequently its fibre trace is $`\mathrm{Tr}(\bigwedge^h(DC^{-1}))`$. This also checks directly that the Jacobian denominator from J cancels the top-form Jacobian in [(p84.N7)](#eq-p84.N7).


At a coincidence y with $`x=c(y)=u(y)`$, assume the Model tangent data: an injective $`j:T\to T_yW`$ from a d-space, an endomorphism A of T, injective $`dc\circ j`$, $`du\circ j=dc\circ j\circ A`$, and $`P(t)=P(0)\det(1-tA)`$, $`P(1)\ne 0`$. Dimension makes j and $`dc\circ j`$ isomorphisms. Thus dc is invertible; the étale criterion for maps between smooth equidimensional schemes makes c étale at y. Also $`dc-du`$ is invertible. The coincidence scheme is [transverse](../library/kondyrev_prikhodko_correspondences/definitions/lib_kp_transverse_coincidences.md) and reduced at y, as shown in [§81.4](#proof-81-part-4). Properness makes its zero-dimensional locus finite when these conditions hold at every coincidence.

The tangent operator of the primary correspondence formula is $`du(dc)^{-1}`$ on $`T_xZ`$. It is conjugate to A. The fibre map of [(p84.N8)](#eq-p84.N8) is pullback by this operator on covectors, so its trace on $`\Omega^h`$ is $`\mathrm{Tr} (\wedge ^hA)`$. Transposition and conjugation preserve that trace; no inverse of A occurs. Therefore the primary formula applied to $`\Omega_Z^h`$, a vector bundle and hence perfect, gives

<a id="eq-p84.O7"></a>

```math
\sum_{q=0}^{d}(-1)^{q+h}
\mathrm{Tr}\bigl(C_{c,u,h}^q\bigr)
=\sum_{c(y)=u(y)}
{(-1)^h\mathrm{Tr}(\bigwedge^h A_y)\over\det(1-A_y)}, \qquad\text{(p84.O7)}
```

where $`C_{c,u,h}^q`$ is the composite

<a id="eq-p84.O8"></a>

```math
H^q(Z,\Omega_Z^h)\xrightarrow{u^*}H^q(W,\Omega_W^h)
\xrightarrow{H^q(\delta_c)}H^q(W,c^!\Omega_Z^h)
\xrightarrow{\mathrm{counit}}H^q(Z,\Omega_Z^h).              \qquad\text{(p84.O8)}
```

Every theorem hypothesis has now been checked: algebraically closed k, W and Z smooth proper, perfect coefficient $`\Omega^h`$, global coefficient map [(p84.N8)](#eq-p84.N8), c étale at every contributing coincidence, and transversality. The map $`W\to Z\times Z`$ need not be a closed immersion; the primary theorem defines a correspondence as a pair of maps. Disconnected W or Z cause no change: the component dimensions are d and the coherent traces split over their finite component decompositions. Empty coincidence sets are included.

The factor $`(-1)^h`$ is multiplication of the formula by that sign, not the alternating sign in coherent degree q. It gives exactly the coefficient identity

<a id="eq-p84.O9"></a>

```math
{[t^h]P(t)\over P(1)}
={(-1)^h\mathrm{Tr}(\bigwedge^h A)\over\det(1-A)}.    \qquad\text{(p84.O9)}
```

For $`h>d`$ the numerator vanishes identically; finiteness still follows from the same tangent argument.



<a id="proof-84-part-4"></a>

#### 4. Proved ordinary half-Lefschetz implication

Let $`u_i:W\to Z`$ be a finite family and $`a_i\in k`$. Suppose for every $`0\le q\le d`$

<a id="eq-p84.O10"></a>

```math
\sum_i a_i u_i^*=0:
H^q(Z,\Omega_Z^h)\longrightarrow H^q(W,\Omega_W^h).         \qquad\text{(p84.O10)}
```

For any test map c and any tangent polynomials allowed in cohomological nullity, the operator after $`u_i^*`$ in [(p84.O8)](#eq-p84.O8) is the same for every i. Consequently summing [(p84.O8)](#eq-p84.O8) with coefficients $`a_i`$ gives the zero endomorphism in each q. Its supertrace is zero. Equation [(p84.O7)](#eq-p84.O7) and [(p84.O9)](#eq-p84.O9) then give

<a id="eq-p84.O11"></a>

```math
\sum_i\sum_{y:c(y)=u_i(y)}a_i{[t^h]P_{i,y}(t)\over P_{i,y}(1)}=0. \qquad\text{(p84.O11)}
```

The joint coincidence set is finite, by the tangent calculation and finiteness of the index support. This is the full ordinary cohomological nullity conclusion, with its universal quantifier over c. For $`h>d`$ use the termwise vanishing just observed. Zero coefficients can be removed first. This proves the implication, relative only to the explicit published duality/Lefschetz inputs in [§84.1](#proof-84-part-1).

Now assume instead that the corresponding sum kills the entire weight-h summand in $`V^{q+h}(Z)`$ after C-scalar extension, for all $`q\le d`$. Apply naturality of [(p84.O1)](#eq-p84.O1). It gives [(p84.O10)](#eq-p84.O10) over C. The coherent maps and their coefficients descend through the specified field embeddings as in [§2](#proof-84-part-2); faithful scalar extension gives [(p84.O10)](#eq-p84.O10) over k. Thus killing ordinary Hodge–Tate vectors suffices for [(p84.O11)](#eq-p84.O11). There is no source $`\lambda_h`$, diagonal class, point-class independence, or source Ext comparison in this implication.



<a id="proof-84-part-5"></a>

#### 5. Marked-count normalization interface, proved in [§85](#proof-85) (exact marked-point counting and the Hecke nullity bridge)

[§85](#proof-85) (exact marked-point counting and the Hecke nullity bridge) proves the geometric-nullity to Hecke nullity count reduction with its explicit fibre bijection and normalization. Its exact conclusion is: for a regular Hecke element B and all marking tuples $`\alpha`$, nullity of the finite family of legs $`m_{2\alpha }\circ u_{I,q}`$ with its Hecke coset coefficients implies finite unweighted marked support and vanishing of the marked sum with coefficient $`[t^h]\ell_{2\alpha}(P,r)`$, with $`\ell`$ the root-product polynomial specified in [§85.2](#proof-85-part-2), without a denominator.

The normalization established in [§85](#proof-85) (exact marked-point counting and the Hecke nullity bridge) is as follows. If the map from geometric coincidence pairs (q,y) to a marked rational orbit t has fibre size m $`D_t`$, where $`m=|\Delta_I|`$ and $`D_t`$ is the cardinality of the marked lattice quotient, and if the actual local polynomial satisfies $`P_t(1)=D_t`$, then fibrewise summation of [(p84.O11)](#eq-p84.O11) is

<a id="eq-p84.O12"></a>

```math
0=\sum_t mD_t f(t)\frac{[t^h]P_t}{D_t}
=m\sum_t f(t)[t^h]P_t.                                  \qquad\text{(p84.O12)}
```

Dividing by m gives the required unnormalized marked coefficient sum. [§85](#proof-85) (exact marked-point counting and the Hecke nullity bridge) separately proves the fibre cardinality, removal of rational stabilizers by neatness, positivity/nonvanishing of $`D_t`$, and $`P_t(1)=D_t`$. The ordinary transfer identity [(p84.O2)](#eq-p84.O2) alone does not supply those geometric cardinality facts.



<a id="proof-84-part-6"></a>

#### 6. Occurrence consequence and its precise algebraic hypotheses

Suppose ordinary $`V^n(Z)`$, $`n\le 2d`$, have E-defined Hecke operators satisfying [(p84.O3)](#eq-p84.O3) and the finite-word identities at deep levels. Suppose the chosen safe spherical operators commute. Form the universal F-eigenquotient W for their scalars $`\theta`$, exactly as in [§80](#proof-80); that section proves finite dimension, continuity and the quotient property. Its same finite-algebra separator argument applies to the ordinary spaces.

If W has no jump h for the chosen coefficient/local embedding, the separator gives a finite word combination p with $`p(\theta)=1`$ and p(T) killing each h-summand. For any Hecke element b, $`T_b`$ p(T) also kills it. Precompose the input with $`m_{2\alpha }^*`$: because this multiplication is E-defined, it preserves the h-summand. The deep-level word identities and [(p84.O3)](#eq-p84.O3) consequently identify the pullback of $`T_b`$ $`p(T)m_{2\alpha }^*`$ with the finite sum of pullbacks along the legs occurring in b $`p(\tau)`$, followed by $`m_{2\alpha }`$. It is zero on the h-summand in every degree q+h. By [§84.2](#proof-84-part-2)–4 this leg combination is h-null. The count reduction of [§5](#proof-84-part-5), proved in [§85](#proof-85) (exact marked-point counting and the Hecke nullity bridge), then proves Hecke nullity for every b $`p(\tau)`$, contradicting the **exact** word occurrence condition in [§19](#proof-19) (occurrence for a supplied definite test eigenform). Therefore each supplied occurring h does occur in the quotient.

This argument uses $`q+h\le 2d`$, which holds for $`q,h\le d`$. An occurring $`h>d`$ is impossible by [§4](#proof-84-part-4)'s termwise zero formula and [§5](#proof-84-part-5); thus supplied occurrence automatically restricts h to the useful range. This is an occurrence implication, not the exact final multiset of jumps, rank a, or the final attached representation theorem.

The separator in [§80](#proof-80) requires commuting safe operators and agreement between Hecke multiplication and the tower word identities. [§90](#proof-90) proves both for the actual normalized safe generators, so these hypotheses hold when the occurrence implication is used in §92.


<a id="proof-85"></a>

### 85. Exact marked-point counting and the Hecke nullity bridge

<a id="proof-85-part-1"></a>

#### 1. Exact input, including the arbitrary-map quantifier

Fix the nonzero neat level $`K=K(\mathfrak N)`$, nonempty rank index set $`n`$, number of free markings $`\nu\geq0`$, a repaired Model $`X`$, and $`h\in\mathbb N`$. For its level $`i`$, write

```math
\pi_i:W_i\longrightarrow Z_\nu,\qquad
u_{i,q}:W_i\longrightarrow Z_\nu,\qquad
D_i=|\Delta_i|.
```

Here $`\pi_i=u_{i,K}`$, and the characteristic-zero fibres of $`\pi_i`$ are simply transitive sets for the finite deck group $`\Delta_i`$. Every complex point of $`W_i`$ is an actual datum point $`p_i(b)`$. For actual data, equality after $`\pi_i`$ is precisely level isomorphism by a rational matrix, and the Hecke-leg identity holds whenever the chosen representative of $`q`$ belongs to $`s_i`$. These are Model inputs, supplied by the earlier coverage and deck construction.

For $`b`$ in the Hecke algebra let $`h_b(q)`$ be its coefficient function on right $`K`$-cosets and put $`f(q)=h_b(q)`$. This is a finitely supported function on right $`K`$-cosets, invariant under left $`K`$, supported on cosets of $`GU^+`$. The input to be proved by cohomology is

<a id="eq-p85.H"></a>

```math
\forall^{\mathrm{eventually}} i\quad\forall\beta\in\mathcal O_E^\nu,
\quad \mathrm{Null}
\bigl((m_\beta\circ u_{i,q})_q,f,d,h\bigr).\qquad\text{(p85.H)}
```

Composition in this document is in the usual map order: [(p85.H)](#eq-p85.H) means first the leg and then multiplication on its target, as in the source's leg followed by multiplication. Its value is $`m_\beta(u_{i,q}(y))`$.

Here $`\mathrm{Null}((u_q)_q,f,d,h)`$ denotes cohomological nullity of the indicated family, with coefficient function $`f`$, relative dimension $`d`$ and weight $`h`$. Its exact **arbitrary-map** meaning in [(p85.H)](#eq-p85.H) is the following. For every $`c:W_i\to Z_\nu`$, put

```math
S(c)=\{(q,y):f(q)\ne0,\ c(y)=m_\beta(u_{i,q}(y))\}.
```

Write $`\mathrm{Tang}(d,c,u,y,P)`$ for the tangent-polynomial condition with its five data requirements established in [§75](#proof-75): the $`d`$-dimensional module, universal jet at $`y`$, injectivity after $`c`$, intertwining of the two jets by a tangent endomorphism $`A`$, and the polynomial identity $`P(t)=P(0)\det(1-tA)`$. For every choice of polynomials $`P_{q,y}`$, if all these coincidences satisfy $`\mathrm{Tang}(d,c,m_\beta u_{i,q},y,P_{q,y})`$ and $`P_{q,y}(1)\ne0`$, then $`S(c)`$ is finite and

<a id="eq-p85.N"></a>

```math
\sum_{(q,y)\in S(c)}f(q)\frac{[t^h]P_{q,y}(t)}{P_{q,y}(1)}=0.\qquad\text{(p85.N)}
```

We assume this assertion for every $`c`$, exactly as stated. The following proof applies it with $`c=\pi_i`$; it does not claim that testing only $`\pi_i`$ proves [(p85.H)](#eq-p85.H). Establishing [(p85.H)](#eq-p85.H) for arbitrary $`c`$ remains entirely in the separate cohomology/Lefschetz implication. No property of an arbitrary $`c`$, such as étaleness, is being silently added to that implication.

Fix now regular $`b`$ and an arbitrary $`\alpha\in\mathcal O_E^\nu`$. Choose one $`i`$ for which [(p85.H)](#eq-p85.H) holds and every chosen representative $`g_q`$, $`q\in\mathrm{supp}f`$, belongs to $`s_i`$. Such an $`i`$ exists: eventual translation with the empty lower index supplies the latter condition for each of the finitely many representatives, and a finite intersection of eventual conditions is eventual. Put $`\beta=2\alpha`$.



<a id="proof-85-part-2"></a>

#### 2. Integral kernel counts and their exact determinants

For $`z\in\mathrm{GL}_n(E)`$ and an adelic frame $`x`$, set

```math
\gamma(z,x)=x^{-1}z^{-1}x,
\qquad \Lambda_x=E^n\cap x\widehat{\mathcal O}_E^n
\subset (E\otimes_{\mathbb Q}\mathbb R)^n.
```

The lattice is a full $`\mathbb Z`$-lattice: for some nonzero integer $`M`$, the denominators of the finitely many nonintegral local entries of $`x`$ and $`x^{-1}`$ are cleared by $`M`$, giving $`M\mathcal O_E^n\subseteq\Lambda_x\subseteq M^{-1}\mathcal O_E^n`$. The displayed intersection has these same local completions.

Whenever $`f(\gamma(z,x)K)\ne0`$, the inverse-integrality condition defining $`GU^+`$ gives $`x^{-1}zx\in M_n(\widehat{\mathcal O}_E)`$. Hence $`z\Lambda_x\subseteq\Lambda_x`$. For every free slot $`j`$, define

```math
B_j=1-2\alpha_jz,
\qquad L_j=B_j^{-1}\Lambda_x,
\qquad Q_j=L_j/\Lambda_x.
```

Multiplication by $`\alpha_j`$ preserves $`\Lambda_x`$, so $`B_j\Lambda_x\subseteq\Lambda_x`$. In a $`\mathbb Z`$-basis of $`\Lambda_x`$, the matrix of $`B_j`$ is $`I-2A_j`$ with integral $`A_j`$. Its determinant is an odd integer, therefore nonzero. In particular $`B_j`$ is invertible on the real period space and $`\det_E B_j\ne0`$. The map $`B_j`$ identifies $`Q_j`$ with $`\Lambda_x/B_j\Lambda_x`$. Integer row and column reduction (or Smith normal form) gives

<a id="eq-p85.1"></a>

```math
|Q_j|=|\det_{\mathbb R}B_j|
=\prod_{\sigma:E\hookrightarrow\mathbb C}
\sigma(\det_E B_j)>0.\qquad\text{(p85.1)}
```

For the second equality, the real action decomposes into the complex matrices $`\Psi_v(B_j)`$, each contributing $`|\det\Psi_v(B_j)|^2`$. Thus the embedding product is positive and no absolute-value sign or orientation factor survives. This also verifies the measure implicit in [(p85.1)](#eq-p85.1): lattice covolumes are taken in the same real vector space, so their ratio is precisely this real determinant. No Haar measure on an adelic quotient is used.

Let $`P_z(T)=\det(T-z)`$, assumed separable, and let $`\mu`$ be its $`r`$-th numbered root at the distinguished embedding. Denote by $`\ell_\beta(P,r)(t)`$ the local-term polynomial given by the root product in [§75](#proof-75), for marking tuple $`\beta`$, characteristic polynomial $`P`$ and selected root index $`r`$. Let

```math
\mathcal L_{z,r}(t)=\ell_{2\alpha}(P_z,r)(t).
```

At $`t=1`$, its base factor is the Lagrange basis polynomial evaluated at its own node, hence is exactly $`1`$. In every marked factor all Lie and non-Lie roots now have the same factor $`1-2\sigma(\alpha_j)\rho`$. Therefore, directly from the root product and [(p85.1)](#eq-p85.1),

<a id="eq-p85.2"></a>

```math
\mathcal L_{z,r}(1)
=\prod_j\prod_\sigma\det(1-2\sigma(\alpha_j)\sigma(z))
=\prod_j|Q_j|=:N_{x,z}>0.\qquad\text{(p85.2)}
```

This uses all embeddings, including the non-Lie roots: discarding their constant factors would give an incorrect denominator. The identity is valid for every marking tuple, even tuples having zero entries. For $`\nu=0`$, all these products are empty, $`N_{x,z}=1`$. The factor $`2`$ is essential to the uniform nonvanishing argument; no unstated invertibility of $`\alpha_j`$ is assumed.



<a id="proof-85-part-3"></a>

#### 3. Coincidences, rational orbits and stabilizers

Write $`J_r(z)`$ for the polynomial reflection that is $`+1`$ on the selected eigenline and $`-1`$ on the other eigenspaces. A separable matrix has distinct eigenvalues and is diagonalizable over $`\mathbb C`$. Any reflection commuting with it preserves each eigenline, and its one-dimensional $`+1`$-space selects exactly one of them. Hence such a reflection is exactly one $`J_r(z)`$, with unique $`r`$. This is elementary diagonalization, not an invocation of a source reflection lemma.

For a datum $`p=(x,J,P_j)`$, a level isomorphism from $`p\cdot(g_q,2\alpha)`$ back to $`p`$, by $`z`$, says exactly

<a id="eq-p85.3"></a>

```math
\gamma(z,x)K=q,\qquad zJz^{-1}=J,
\qquad P_j\in B_j^{-1}\Lambda_x\quad(\text{every }j).\qquad\text{(p85.3)}
```

Indeed its level condition is $`x^{-1}zxg_q\in K`$, equivalent to the first condition, and its marked difference is $`2\alpha_jzP_j-P_j=-B_jP_j`$. By point coverage, the point-equality criterion and the Hecke-leg identity, [(p85.3)](#eq-p85.3) is equivalent to the geometric coincidence at $`y=p_i(p)`$. Regularity of $`b`$ makes $`P_z`$ separable at every such nonzero term. The reflection observation therefore supplies unique $`r`$ with $`J=J_r(z)`$.

The rational matrix in [(p85.3)](#eq-p85.3) is also unique for fixed $`p,q`$. If $`z,z'`$ both work, $`w=z'z^{-1}`$ is an automorphism of the target datum: $`x^{-1}wx\in K`$, and it preserves $`J`$. Neatness at the signed frame $`(x,J)`$ gives $`w=1`$. This uses the full neatness hypothesis, not merely torsion-freeness of one preferred rational group.

Let $`\mathscr C`$ be the set of $`\mathrm{GL}_n(E)`$-orbits of triples $`(xK,z,r)`$. The action is

```math
w:(xK,z,r)\longmapsto(wxK,wzw^{-1},r).
```

Let $`\mathscr A\subset\mathscr C`$ consist of the orbits with $`(x,J_r(z))`$ a signed frame and $`f(\gamma(z,x)K)\ne0`$. This is precisely the support of the unweighted marked count. These conditions and the weight $`\mathcal L_{z,r}`$ are independent of representatives. Under rational change of frame $`x\mapsto wx`$ and conjugation $`z\mapsto wzw^{-1}`$, $`\gamma`$ is unchanged, characteristic polynomials are unchanged, and the polynomial reflection is conjugated by $`w`$. Under $`x\mapsto xk`$, $`\gamma\mapsto k^{-1}\gamma k`$; left $`K`$-invariance and right-coset invariance of $`f`$ preserve its value. The signed-frame witness is transported by the same change of frame. Consequently the source's representative-defined count is exactly

<a id="eq-p85.4"></a>

```math
\mathfrak c(\mathrm{True},b,\omega)(a)
=f(\gamma(z,x)K)\,\omega(P_z,r)
\quad(a=[xK,z,r]\in\mathscr A),\qquad\text{(p85.4)}
```

and is zero elsewhere.

Every rational stabilizer of a contributing triple is trivial. Such a $`w`$ has $`wxK=xK`$ and $`wzw^{-1}=z`$, so $`x^{-1}wx\in K`$. It commutes with the polynomial $`J_r(z)`$, and neatness gives $`w=1`$. Thus neither a finite-centralizer denominator nor a rational-automorphism multiplicity is missing from [(p85.4)](#eq-p85.4).

Put $`S=S(\pi_i)`$ for $`\beta=2\alpha`$. Choose an actual representative $`p_y`$ for each complex point of $`W_i`$. Equations [(p85.3)](#eq-p85.3) give a map

<a id="eq-p85.5"></a>

```math
\rho:S\longrightarrow\mathscr A,
\qquad(q,y)\longmapsto[x_yK,z_{q,y},r_{q,y}].\qquad\text{(p85.5)}
```

The function [(p85.5)](#eq-p85.5) uses these fixed representatives throughout; we do not assume uniqueness of a datum representing a point of $`W_i`$, or that an arbitrary change of such representative fixes its assigned orbit. The fibre argument works for any fixed choice. The transport fact needed below is the following: if $`w:p\to p'`$ is a base-level isomorphism and $`z'=wzw^{-1}`$, then $`w\Lambda_x=\Lambda_{x'}`$, $`B'_jw=wB_j`$, and $`P'_j-wP_j\in\Lambda_{x'}`$. Integrality of $`B'_j`$ on that lattice transports the marked membership condition. The associated coset is recomputed from $`z',x'`$, rather than presumed unchanged.



<a id="proof-85-part-4"></a>

#### 4. Full fibre bijection

Fix $`a=[xK,z,r]\in\mathscr A`$. For

```math
U=(U_j)_j\in Q:=\prod_jQ_j,
```

choose representatives $`\widetilde U_j\in L_j`$ and put $`p_U=(x,J_r(z),\widetilde U_j)`$. Changing these representatives changes no base point $`p_i(p_U)\pi_i`$, by the level criterion with rational matrix $`1`$. Distinct $`U`$'s give distinct base points: a level isomorphism between $`p_U`$ and $`p_V`$ fixes $`xK`$ and $`J_r(z)`$, so neatness forces its rational matrix to be $`1`$; its marked congruences then give $`U=V`$.

Above each such base point lie exactly $`D_i`$ distinct complex points, namely

```math
y_{U,\delta}=p_i(p_U)\,D_\delta,
\qquad\delta\in\Delta_i.
```

This is the deck torsor condition over $`\mathbb C`$; it does not count a scheme fibre with multiplicities or assume an étale degree theorem. We now show that each such $`y`$ occurs in exactly one pair $`(q,y)\in\rho^{-1}(a)`$.

Choose its actual datum $`p_y`$. Since $`\pi_i(y)=\pi_i(p_i(p_U))`$, the level criterion supplies $`w:p_U\to p_y`$. Set $`z_y=wzw^{-1}`$. Write $`x_y=wxk`$ with $`k\in K`$; then

```math
\gamma(z_y,x_y)=k^{-1}\gamma(z,x)k,
\qquad f(\gamma(z_y,x_y)K)=f(\gamma(z,x)K)\ne0.
```

The transported marked congruences just checked give [(p85.3)](#eq-p85.3) for $`p_y,z_y`$ and $`q=\gamma(z_y,x_y)K`$. Its chosen representative belongs to $`s_i`$, by our choice of $`i`$. The Model leg identity thus proves the actual coincidence at $`y`$; its orbit is $`a`$. This proves existence for every deck lift without assuming that the coset label stays fixed under a deck transformation.

If two pairs with the same $`y`$ map to $`a`$, use the same $`p_y`$ to define them. Equality of their orbits yields $`w`$ fixing $`x_yK`$, conjugating their two matrices, and preserving the index $`r`$. Both polynomial reflections equal the reflection of $`p_y`$; therefore $`w`$ preserves that reflection. Neatness gives $`w=1`$, so both matrices and both coset labels coincide. This proves uniqueness.

Conversely take $`(q,y)\in\rho^{-1}(a)`$. Equality of rational orbits gives $`w`$ transporting $`(xK,z,r)`$ to its triple. Pulling $`p_y`$'s marked vectors back by $`w^{-1}`$ gives elements of the $`L_j`$, hence unique classes $`U_j\in Q_j`$. The level criterion gives $`\pi_i(y)=\pi_i(p_i(p_U))`$. The deck torsor supplies unique $`\delta`$ with $`y=y_{U,\delta}`$. This construction and the preceding one are inverse. We have proved the exact bijection

<a id="eq-p85.6"></a>

```math
\rho^{-1}(a)\simeq Q\times\Delta_i,
\qquad |\rho^{-1}(a)|=D_i N_{x,z}=D_i\mathcal L_{z,r}(1).\qquad\text{(p85.6)}
```

In particular $`\rho`$ is onto, since every $`Q_j`$ contains zero and every deck group contains its identity. The fibre calculation includes every rational orbit, not just a choice of diagonal or semisimple representative with a presumed centralizer volume.



<a id="proof-85-part-5"></a>

#### 5. Tangent hypotheses, finite support and cancellation

At $`(q,y)\in S`$, use its $`p_y,z,r`$ above. The Model tangent field supplies $`\mathrm{Tang}`$ for

```math
P_{q,y}(t)=\mathcal L_{z,r}(t).
```

Its hypotheses hold: $`g_q\in s_i`$, regularity gives separability, the reflection is $`J_r(z)`$, and [(p85.3)](#eq-p85.3) gives the required level isomorphism. Equation [(p85.2)](#eq-p85.2) verifies $`P_{q,y}(1)\ne0`$. Define the polynomials arbitrarily off $`S`$, as required for the globally indexed polynomial family in cohomological nullity. The earlier tangent calculation explicitly gives $`P(t)=P(0)\det(1-tA)`$, with the actual tangent action including all $`\nu`$ free factors. Thus all hypotheses of [(p85.N)](#eq-p85.N) for $`c=\pi_i`$ hold. It follows that $`S`$ is finite and its sum is zero. Surjectivity of [(p85.5)](#eq-p85.5) makes $`\mathscr A`$ finite. This proves the required unweighted support finiteness without a prior trace-formula finiteness assertion.

On a fibre of $`\rho`$, $`P_{q,y}=\mathcal L_{z,r}`$ and $`f(q)=f(\gamma(z,x)K)`$. Grouping the now finite sum by [(p85.6)](#eq-p85.6) gives

<a id="eq-p85.7"></a>

```math
\begin{aligned}
0
&=\sum_{(q,y)\in S}
 f(q)\frac{[t^h]P_{q,y}(t)}{P_{q,y}(1)}\\
&=\sum_{a=[xK,z,r]\in\mathscr A}
 D_i N_{x,z}\,f(\gamma(z,x)K)
 \frac{[t^h]\mathcal L_{z,r}(t)}{\mathcal L_{z,r}(1)}\\
&=D_i\sum_{a\in\mathscr C}
 \mathfrak c
 \bigl(\mathrm{True},b,(P,r)\mapsto[t^h]\ell_{2\alpha}(P,r)\bigr)(a).
\end{aligned}\qquad\text{(p85.7)}
```

The weighted count vanishes off $`\mathscr A`$, so the last sum is the precise finitely supported sum in the definition, equivalently its finite-support sum. Division by the positive integer $`D_i`$ in $`\mathbb C`$ proves its vanishing. The proof holds for every $`\alpha`$; together with support finiteness it is exactly Hecke nullity for $`(\nu,h,b)`$. If $`b`$ is not regular, the definition is an implication with false antecedent and imposes nothing. If $`f=0`$, both sets and all sums are empty and the conclusion is immediate.

There is no hidden coefficient sign in [(p85.7)](#eq-p85.7): by the tangent identity

```math
\frac{[t^h]\mathcal L(t)}{\mathcal L(1)}
=\frac{(-1)^h\mathrm{Tr}(\bigwedge^h A)}{\det(1-A)}.
```

The sign $`(-1)^h`$ is already in the polynomial coefficient on **both** sides of [(p85.7)](#eq-p85.7). The Lagrange factor at $`1`$ is $`+1`$, the real lattice determinant in [(p85.1)](#eq-p85.1) is positive, and the rational stabilizer has order one. No further sign or denominator occurs. For $`h>d`$, the coefficient is zero, consistent with the same calculation.



<a id="proof-85-part-6"></a>

#### 6. Auxiliary level, degree and finite Hecke words

The target is $`Z_\nu=Y_{1,\nu}`$. Its additional torsion labels are the nonzero points killed by $`1`$, hence an empty set; its only marked coordinates are exactly the $`\nu`$ free abelian factors counted in [(p85.1)](#eq-p85.1)–[(p85.2)](#eq-p85.2). In particular there is no torsion-label factorial or torsion-kernel multiplier at auxiliary level $`m=1`$. Deeper auxiliary levels enter the proof only through the deck group $`\Delta_i`$, whose size is precisely the one factor $`D_i`$ in [(p85.6)](#eq-p85.6). For $`\nu=0`$, the free-slot set is empty, so $`Q`$ is a singleton and [(p85.6)](#eq-p85.6) reads $`|\rho^{-1}(a)|=D_i`$, with base Lagrange denominator $`1`$.

On the generic finite étale torsor, the ordinary transfer construction in [§81](#proof-81) has $`\mathrm{Tr}_{\pi_i}\pi_i^*=D_i`$ and normalized transfer $`\pi_{i,*}=D_i^{-1}\mathrm{Tr}_{\pi_i}`$. Thus the same $`D_i`$ appearing in [(p85.7)](#eq-p85.7) is the generic covering degree; rational normalization is valid also when the cohomology prime divides $`D_i`$. If geometric nullity has already been supplied as [(p85.H)](#eq-p85.H), the counting proof needs only the torsor's cardinality statement. Scaling all geometric coefficients by $`D_i^{-1}`$ scales their sum by that scalar and leaves its support unchanged, so either normalized or unnormalized transfer convention gives exactly the same zero in [(p85.7)](#eq-p85.7). An arbitrary morphism $`c`$ in [(p85.H)](#eq-p85.H) is never assigned degree $`D_i`$; that degree belongs solely to $`\pi_i`$.

The Hecke algebra uses coset counting with the unit coset $`K`$ of weight one. To verify word multiplicities, for Hecke elements $`a,b`$ and a right coset $`q`$, finite expansion in the group algebra gives

<a id="eq-p85.8"></a>

```math
f_{ab}(q)=\sum_{rK}f_a(rK)f_b(r^{-1}q).\qquad\text{(p85.8)}
```

Indeed expand first over individual group elements in $`a`$, evaluate the second factor's coset function, and group the first factor's elements by $`rK`$; left $`K`$-invariance of $`f_b`$ makes that regrouping independent of representatives. The sum is finite. Repeated application proves [(p85.8)](#eq-p85.8) for every ordered finite word, including the empty word, without assuming that its factors commute. Therefore for

```math
B=b\sum_{L\in\mathcal F}c_L\prod_{s\in L}\tau_s,
```

the correct geometric coefficients are precisely $`f_B`$, already incorporating every repeated coset and path multiplicity. Apply [(p85.H)](#eq-p85.H) and [(p85.7)](#eq-p85.7) to this single element $`B`$ when it is regular. No extra degree to the word length, Hecke double-coset index, Haar-volume factor, or stabilizer factor should be inserted. If a chosen transfer representation of the word introduces intermediate covering degrees, the separate operator-to-[(p85.H)](#eq-p85.H) argument must cancel them using its normalized transfer identities before asserting [(p85.H)](#eq-p85.H); the present implication assumes [(p85.H)](#eq-p85.H) exactly, and [(p85.8)](#eq-p85.8) specifies the required coefficient convention.


<a id="proof-86"></a>

### 86. Finite-coefficient descent for the test category

The general source inputs used in this section are [Torsion étale cohomology satisfies arc-descent](../library/bhatt_mathew_arc_topology/assets/lib_bm_torsion_etale_arc_descent.md), [A bounded-cardinality product of AIC valuation rings gives a v-cover](../library/bhatt_mathew_arc_topology/assets/lib_bm_bounded_valuation_product_cover.md), [Étale constant-coefficient vanishing over absolutely integrally closed rings](../library/stacks_etale_descent_specialization/assets/lib_stacks_aic_constant_etale_vanishing.md), [Equivalence of topoi from a covering site functor](../library/stacks_etale_descent_specialization/assets/lib_stacks_covering_site_equivalence.md), [Injective sheaves, presheaf derived inclusion, and Čech acyclicity](../library/stacks_etale_descent_specialization/assets/lib_stacks_sheaf_presheaf_injectives.md).

<a id="proof-86-part-1"></a>

#### 1. Statement and conventions

Let $`\mathcal T`$ be the full category of reduced absolutely integrally closed rings satisfying idempotentwise comparability: for $`a,b\in A`$, there is an idempotent $`e`$ with $`a\mid eb`$ and $`b\mid(1-e)a`$. Absolute integral closure means that every positive-degree monic polynomial has a root. The zero ring is allowed. Put

```math
\mathcal A=\mathrm{Fun}(\mathcal T,\mathrm{Ab}),\qquad
N_Y(A)=\mathbb Z[\mathrm{Hom}(\mathrm{Spec}A,Y)],\qquad
F_M(A)=\mathrm{LC}(\mathrm{Spec}A,M)
```

for a finite abelian group $`M`$. All arrows of these functors are covariant in ring maps. Let $`\mathcal C_Y`$ have objects $`(A,y)`$, where $`A\in\mathcal T`$ and $`y:\mathrm{Spec}A\to Y`$, and arrows the compatible ring maps.

**Finite comparison.** For every qcqs scheme $`Y`$, the canonical pullback cone induces equivalences

<a id="eq-p86.D1"></a>

```math
R\Gamma_{\mathrm{et}}(Y,\underline M)
\xrightarrow{\ \alpha_{Y,M}\ }
R\lim_{(A,y)\in\mathcal C_Y}
R\Gamma_{\mathrm{et}}(\mathrm{Spec}A,\underline M)
\simeq R\mathrm{Hom}_{\mathcal A}(N_Y,F_M).
\qquad\text{(p86.D1)}
```

They are natural jointly in $`Y`$ and in homomorphisms of finite abelian groups $`M\to M'`$. Thus for $`M=\mathbb Z/\ell^r`$ they commute with all canonical reductions, with arbitrary scheme pullbacks, and with the specified geometric Galois pullbacks.

Fix Grothendieck universes $`U\in V\in W`$: test rings and schemes are $`U`$-small, their categories and point sets and coefficient abelian groups are $`V`$-small, and Ext bookkeeping is performed in $`W`$. The collection of $`U`$-small structures and arrows and its finite chains is $`V`$-small. Thus all bar-resolution coproducts and cochain products below remain $`V`$-small. Every covering construction stays in these bounds. A skeleton can be chosen without changing any functor category or limit.



<a id="proof-86-part-2"></a>

#### 2. Primary geometric input, and the exact topology

The geometric descent input is Bhargav Bhatt and Akhil Mathew, *The arc-topology*, preprint 1807.04725v4, [the paper](https://arxiv.org/pdf/1807.04725). Definitions 1.1–1.2 specify the v- and arc-topologies. The proof of Proposition 3.30 supplies, for every ring $`R`$, a [v-cover](../library/bhatt_mathew_arc_topology/definitions/lib_bm_valuation_cover.md) $`\mathrm{Spec}(\prod_i V_i)\to\mathrm{Spec}R`$ with $`V_i`$ absolutely integrally closed valuation rings. Theorem 5.4 says that pullback étale cohomology of a torsion sheaf is a derived arc-sheaf on qcqs schemes. Apply it over $`\mathrm{Spec}\mathbb Z`$ with the constant sheaf $`\underline M`$. There is no invertibility condition on the torsion order in this theorem.

Write $`\mathcal S`$ for the category of qcqs schemes, with the arc Grothendieck topology, and

<a id="eq-p86.D2"></a>

```math
K_M(X)=R\Gamma_{\mathrm{et}}(X,\underline M)\in D^{\geq0}(\mathrm{Ab}).
\qquad\text{(p86.D2)}
```

Here $`D^{\geq0}`$ uses cohomological grading. The cited theorem means [Čech descent in the derived category](../library/bhatt_mathew_arc_topology/definitions/lib_bm_derived_descent.md) with its coherent enhancement: for each cover, the value is the homotopy limit of its Čech diagram. Finite disjoint unions give products. We will prove the bounded-below derived-sheaf recognition we need below; we do not silently promote a sheaf assertion to arbitrary unbounded hyperdescent.

Let $`\mathcal B=\{\mathrm{Spec}A:A\in\mathcal T\}`$, as a full subcategory of $`\mathcal S`$. It is crucial to equip $`\mathcal B`$ with the **induced Grothendieck topology using sieves**. A sieve on $`T\in\mathcal B`$ covers if the sieve it generates in $`\mathcal S`$ covers $`T`$. No claim that fiber products of test rings are test rings is made. Whenever an ambient fiber product occurs, it can instead be covered by objects of $`\mathcal B`$, as proved next. These refinements give the pullback and transitivity axioms for the induced sieve topology. Thus this construction is meaningful without fiber products in $`\mathcal B`$.



<a id="proof-86-part-3"></a>

#### 3. Test rings form a covering full subcategory

First check the algebra rather than substituting another test category. A product $`A=\prod_i V_i`$ of absolutely integrally closed valuation rings is reduced. For a monic polynomial over $`A`$, choose a root in each coordinate $`V_i`$; their tuple is a root in $`A`$. To check comparability, given $`a=(a_i),b=(b_i)`$, take $`e_i=1`$ when $`a_i\mid b_i`$ and $`e_i=0`$ otherwise. In the latter case valuation comparability gives $`b_i\mid a_i`$. Coordinatewise choices of quotients give

```math
a\mid eb,\qquad b\mid(1-e)a.
```

Consequently this product is an object of the actual $`\mathcal T`$. The empty product is the zero ring and causes no exception.

The v-cover from Proposition 3.30 is an arc-cover, because an extension of valuation rings provides the lifts tested in the definition of arc-covers (equivalently, every v-cover is an arc-cover, as stated after Definition 1.5 of that paper). For every affine $`U`$, therefore, there is an arc-cover by a single object of $`\mathcal B`$. A finite affine open covering of a qcqs $`X`$, followed by these covers, gives a covering of $`X`$ by objects of $`\mathcal B`$. The finite disjoint union of these covering affines is again the spectrum of a finite product of test rings, so it can also be used as a single covering test object. The same applies to all ambient qcqs fiber products needed in descent or gluing.

Size is harmless here: in the proof of Proposition 3.30, for $`\kappa=\max(|R|,\aleph_0)`$, one takes a set of representatives of AIC valuation rings of cardinality at most $`\kappa`$ receiving a map from $`R`$. Its product is still small in the fixed universe. The source does not demand a rank bound, and none is imposed here.

We record explicitly the elementary comparison of sheaf categories used below. Restriction along this full covering subcategory gives an exact equivalence

<a id="eq-p86.D3"></a>

```math
\mathrm{Sh}_{\mathrm{Ab}}(\mathcal S_{\mathrm{arc}})
\xrightarrow{\sim}
\mathrm{Sh}_{\mathrm{Ab}}(\mathcal B_{\mathrm{arc}}).
\qquad\text{(p86.D3)}
```

Here and below a sheaf on $`\mathcal B`$ means a sheaf for its sieve topology. To see [(p86.D3)](#eq-p86.D3), extend a sheaf $`E`$ on $`\mathcal B`$ by the compatible-family formula

<a id="eq-p86.D4"></a>

```math
\widetilde E(X)=
\lim_{(T\to X),\ T\in\mathcal B}E(T),
\qquad\text{(p86.D4)}
```

where the diagram is contravariant in scheme maps. Pullbacks of a covering of $`X`$ to a test $`T`$ can be refined by test objects, so compatible sections on that covering glue uniquely by the sheaf condition for $`E`$. This proves that [(p86.D4)](#eq-p86.D4) is a sheaf. For $`X=T\in\mathcal B`$, the identity test map shows that [(p86.D4)](#eq-p86.D4) is $`E(T)`$. Conversely, for a sheaf on $`\mathcal S`$, sections on a test covering of $`X`$ glue provided they agree on its pairwise overlaps; testing that agreement on test coverings of those overlaps suffices. This gives its original value at $`X`$ from [(p86.D4)](#eq-p86.D4). These constructions commute with abelian group operations and are inverse equivalences. Exactness follows because an additive equivalence between abelian categories is exact; in particular restriction in [(p86.D3)](#eq-p86.D3) preserves injectives.

This is the usual full-covering-subcategory comparison argument. [Stacks, Lemma 7.29.1, Tag 03A0](https://stacks.math.columbia.edu/tag/03A0), gives its continuity, cocontinuity, full-faithfulness and covering criteria. The sieve argument above supplies the version needed here, without imposing unavailable fiber products on $`\mathcal B`$. Neither [(p86.D3)](#eq-p86.D3) nor [(p86.D4)](#eq-p86.D4) asserts that the topology on test objects is trivial or that their covers split.



<a id="proof-86-part-4"></a>

#### 4. Bounded-below descent identifies derived sections

We give the homological argument, to avoid assuming that ordinary étale cohomology equals arc cohomology solely because test values are acyclic.

For an abelian presheaf on $`\mathcal S`$, let $`a`$ denote sheafification and $`i`$ the inclusion of abelian sheaves into presheaves. The functor $`a`$ is exact and left adjoint to $`i`$. Thus $`i`$ preserves injectives, and there is a derived adjunction $`a\dashv Ri`$. If $`E`$ is an abelian sheaf and $`E\to I^\bullet`$ is an injective sheaf resolution in nonnegative degrees, then

<a id="eq-p86.D5"></a>

```math
(RiE)(X)=I^\bullet(X)=R\Gamma_{\mathrm{arc}}(X,E).
\qquad\text{(p86.D5)}
```

These facts, including the injectivity in presheaves and the evaluation description of derived inclusion, are verified in [Stacks, §21.12, Lemmas 21.12.1–2, Tag 03FA](https://stacks.math.columbia.edu/tag/03FA). In this application use abelian sheaves and presheaves; equivalently use the constant presheaf ring $`\mathbb Z`$, which is allowed by the presheaf-module version of those lemmas.

**Recognition lemma.** Let $`L`$ be a uniformly bounded-below derived presheaf satisfying Čech descent. If $`aH^n(L)=0`$ for every $`n`$, then $`L(X)=0`$ for every $`X`$.

Indeed suppose that all values lie in $`D^{\geq b}`$. The first-quadrant Čech descent spectral sequence gives

```math
H^b(L(X))=
\mathrm{Eq}\left(
\prod_j H^b(L(U_j))
\rightrightarrows
\prod_{j,k}H^b(L(U_j\times_X U_k))\right)
```

for a covering family $`\{U_j\to X\}`$. Equivalently one can use a single covering finite disjoint union and its Čech nerve. Thus $`H^b(L)`$ is already a sheaf. Since its sheafification is zero, it is zero. Every value of $`L`$ now belongs to $`D^{\geq b+1}`$, and the argument repeats. Induction proves vanishing in every degree. The uniform lower bound is what permits this induction; it would not justify an assertion about arbitrary unbounded presheaves.

For completeness $`RiE`$ satisfies Čech descent. The augmented Čech complex of free abelian representable presheaves becomes exact after sheafification: locally the covering sieve has a section, so the augmented simplicial complex has the usual contraction. Applying Hom into an injective abelian sheaf therefore gives an exact augmented Čech complex. Apply this to each $`I^q`$. The nonnegative double-complex spectral sequences show that $`I^\bullet(X)`$ is the totalization of its Čech diagram. This proves the asserted descent of [(p86.D5)](#eq-p86.D5) without requiring an unbounded convergence assertion.

Apply this to $`K_M`$ from [(p86.D2)](#eq-p86.D2). Its zeroth presheaf cohomology is

<a id="eq-p86.D6"></a>

```math
H^0K_M(X)=\mathrm{LC}(|X|,M)=:\mathscr M(X).
\qquad\text{(p86.D6)}
```

Since $`K_M`$ is nonnegative and satisfies Čech descent, the same lowest-degree argument shows that $`\mathscr M`$ is an arc sheaf.

The second geometric input is [Stacks, Proposition 59.81.5, Tag 0GY7](https://stacks.math.columbia.edu/tag/0GY7): for an [absolutely integrally closed ring](../library/stacks_etale_descent_specialization/definitions/lib_stacks_absolutely_integrally_closed_ring.md) $`A`$ and a finite abelian group $`M`$, the groups $`H^n_{\mathrm{et}}(\mathrm{Spec}A,\underline M)`$ vanish for $`n>0`$. The monic-root definition in this theorem is exactly the one imposed on test rings. Hence

<a id="eq-p86.D7"></a>

```math
K_M(T)\simeq\mathscr M(T)[0]\quad(T\in\mathcal B).
\qquad\text{(p86.D7)}
```

Because every $`X`$ has a test covering, [(p86.D7)](#eq-p86.D7) gives $`aH^n(K_M)=0`$ for $`n>0`$. Exactness of $`a`$ and nonnegativity give a canonical identification $`aK_M\simeq\mathscr M[0]`$. The derived adjunction unit is therefore a natural map

<a id="eq-p86.D8"></a>

```math
K_M\longrightarrow Ri(aK_M)\simeq Ri\mathscr M.
\qquad\text{(p86.D8)}
```

The cone is uniformly bounded below, satisfies Čech descent by the preceding arguments, and has zero sheafified cohomology. The last assertion uses $`aRi\mathscr M\simeq\mathscr M`$: sheafifying an injective sheaf resolution simply recovers that resolution. The recognition lemma proves that [(p86.D8)](#eq-p86.D8) is an objectwise equivalence. We have consequently proved

<a id="eq-p86.D9"></a>

```math
R\Gamma_{\mathrm{et}}(X,\underline M)
\simeq R\Gamma_{\mathrm{arc}}(X,\mathscr M)
\quad(X\in\mathcal S).
\qquad\text{(p86.D9)}
```

This deduction uses both actual arc descent and the covering property of the exact test category. The local vanishing theorem alone would not give [(p86.D9)](#eq-p86.D9).



<a id="proof-86-part-5"></a>

#### 5. An injective resolution in the raw test-functor category

Take an injective resolution $`\mathscr M\to I^\bullet`$ in abelian arc sheaves on $`\mathcal S`$, concentrated in nonnegative degrees. Restriction to $`\mathcal B`$ gives injective sheaves by [(p86.D3)](#eq-p86.D3). Exact sheafification on $`\mathcal B`$ implies that these restricted injectives are also injective in abelian presheaves on $`\mathcal B`$, by the adjunction with its inclusion. This latter presheaf category is precisely $`\mathcal A`$, with ring arrows in the stipulated direction.

Moreover, evaluating the restricted complex at $`T=\mathrm{Spec}A`$ gives, by [(p86.D9)](#eq-p86.D9) and [(p86.D7)](#eq-p86.D7),

<a id="eq-p86.D10"></a>

```math
F_M(A)[0]\xrightarrow{\sim}I^\bullet(T).
\qquad\text{(p86.D10)}
```

This is the augmentation in degree zero. It is natural in all test maps, so $`F_M\to I^\bullet|_{\mathcal B}`$ is an injective resolution in the **raw** category $`\mathcal A`$. We have not replaced raw Ext by sheaf Ext without justification: [(p86.D10)](#eq-p86.D10) and injectivity of its terms provide the justification.

For any abelian arc sheaf $`E`$ on $`\mathcal S`$, density gives

<a id="eq-p86.D11"></a>

```math
\mathrm{Hom}_{\mathcal A}(N_Y,E|_{\mathcal B})\simeq E(Y).
\qquad\text{(p86.D11)}
```

Explicitly a map from $`N_Y`$ is a natural compatible family of sections $`s_{T,y}\in E(T)`$ over every test map $`y:T\to Y`$. Choose a test covering of $`Y`$. The sections of this family agree on every test covering of the overlaps, by naturality, and hence on the overlaps themselves by separatedness of $`E`$. They glue to a unique section $`s\in E(Y)`$. To see that its pullback agrees with the prescribed section on any other $`T\to Y`$, cover $`T\times_Y U`$ by test objects and use the same naturality and separatedness. Thus $`s`$ recovers the entire family, proving [(p86.D11)](#eq-p86.D11). Freeness of $`N_Y`$ converts set-valued natural families into the displayed Hom of abelian functors. No representability of $`Y`$ inside the test category is assumed.

Applying [(p86.D11)](#eq-p86.D11) in every degree and then using [(p86.D9)](#eq-p86.D9) yields

<a id="eq-p86.D12"></a>

```math
\begin{aligned}
R\mathrm{Hom}_{\mathcal A}(N_Y,F_M)
&\simeq \mathrm{Hom}_{\mathcal A}(N_Y,I^\bullet|_{\mathcal B})\\
&\simeq I^\bullet(Y)\\
&\simeq R\Gamma_{\mathrm{arc}}(Y,\mathscr M)\\
&\simeq R\Gamma_{\mathrm{et}}(Y,\underline M).
\end{aligned}
\qquad\text{(p86.D12)}
```



<a id="proof-86-part-6"></a>

#### 6. Projective bar resolution and the derived-limit model

For $`A\in\mathcal T`$, write $`h_A(B)=\mathrm{Hom}_{\mathcal T}(A,B)`$. The abelian functor $`\mathbb Z[h_A]`$ is projective: maps out of it identify by Yoneda with evaluation at $`A`$, and evaluation preserves epimorphisms, since exactness in $`\mathcal A`$ is pointwise. Coproducts of these projectives are projective: a map to an epimorphism lifts on each summand and these lifts assemble. Choice is used in selecting the lifts.

Define an augmented simplicial abelian functor with degree $`q\geq0`$

```math
P_q(Y)=\bigoplus_{c_0\to\cdots\to c_q\text{ in }\mathcal C_Y}
\mathbb Z[h_{p(c_q)}]\ \longrightarrow\ N_Y.
```

Deleting a vertex other than the last leaves the last representable unchanged. Deleting the last vertex uses the natural map $`h_{A_q}\to h_{A_{q-1}}`$ given by precomposition with $`A_{q-1}\to A_q`$. Degeneracies insert identity arrows. The augmentation sends a generator $`g:A\to B`$, on the summand indexed by $`(A,y)`$, to $`[Y(g)y]\in\mathbb Z[Y(B)]`$. These formulas satisfy the simplicial identities by associativity of composition.

Here is the exactness argument, including the direction of the slice category. Evaluate at $`B\in\mathcal T`$. A basis element in degree $`q`$ is a chain $`c_0\to\cdots\to c_q`$ and a ring map $`p(c_q)\to B`$. Its augmentation lies in a unique $`z\in Y(B)`$. The resulting simplicial set for this fixed $`z`$ is the nerve of

```math
\mathcal C_Y/(B,z).
```

Indeed a chain ending in a morphism to $`(B,z)`$ is exactly the displayed data. This slice has terminal object the identity of $`(B,z)`$. Appending this terminal object to a chain gives the usual contraction of its augmented simplicial chain complex: the alternating-boundary identity is $`ds+sd=1`$, with the sign of the appended vertex chosen as $`(-1)^{q+1}`$. In augmented degree $`-1`$, send $`1`$ to the terminal vertex. Thus each summand is an exact augmented free-abelian complex. Their sum over $`z\in Y(B)`$ is exact. This also treats $`Y(B)=\varnothing`$. Exactness at every $`B`$ proves that the alternating chain complex of the $`P_q(Y)`$ is a projective resolution of $`N_Y`$. This contraction is used to prove pointwise exactness; it need not be natural in $`B`$.

Consequently, for every coefficient functor $`F`$, not merely the specific coefficients above,

<a id="eq-E1"></a>

```math
R\mathrm{Hom}_{\mathcal A}(N_Y,F)
\simeq C_Y^\bullet(F),\qquad
C_Y^q(F)=\prod_{c_0\to\cdots\to c_q} F(p(c_q)).\qquad\text{(E1)}
```

In particular, a degree-zero cochain is a family $`a_c\in F(p(c))`$, and its degree-one differential on $`f:c_0\to c_1`$ is

```math
(da)_f=a_{c_1}-F(p(f))a_{c_0}.
```

The general differential is the alternating sum of omission of vertices, with the last-vertex face followed by $`F(A_q\to A_{q+1})`$. Thus its cocycles in degree zero are precisely the compatible families defining $`\lim_{\mathcal C_Y}p^*F`$.

For clarity, this is also the usual complex computing $`R\lim_{\mathcal C_Y}p^*F`$, without an extra acyclicity assumption. In $`\mathrm{Fun}(\mathcal C_Y,\mathrm{Ab})`$, form the analogous resolution of the constant functor $`\mathbb Z`$ using coproducts of free covariant representables indexed by chains. At an object $`c`$, the same terminal-object contraction of $`\mathcal C_Y/c`$ proves exactness. Applying Hom into $`p^*F`$ gives exactly the complex in [(E1)](#eq-E1). Since $`\mathrm{Hom}(\mathbb Z,-)=\lim`$, it computes the right-derived limit. Hence

<a id="eq-E2"></a>

```math
R\mathrm{Hom}_{\mathcal A}(N_Y,F)
\simeq R\lim_{(A,y)\in\mathcal C_Y}F(A).\qquad\text{(E2)}
```

All these identifications respect maps of coefficients. A scheme map $`f:X\to Y`$ gives a functor $`\mathcal C_X\to\mathcal C_Y`$, $`(A,x)\mapsto(A,f(x))`$, and a map of the displayed resolutions. On [(E1)](#eq-E1) the resulting cochain map restricts a family along this functor. This proves that [(E2)](#eq-E2) respects precisely the contravariant pullback on the source's Ext, including automorphisms coming from the specified Galois action. None of this makes $`N_Y`$ projective unless its point functor is actually represented by an object of $`\mathcal T`$.

<a id="proof-86-part-7"></a>

#### 7. Identification of the canonical comparison, and compatibility

The projective-bar computation [(E2)](#eq-E2), proved in [§86.6](#proof-86-part-6), applies to every coefficient functor. Apply it to [(p86.D10)](#eq-p86.D10). It identifies raw RHom with the coherent homotopy limit over $`\mathcal C_Y`$. In the injective model, the map

```math
I^\bullet(Y)\longrightarrow
R\lim_{(A,y)\in\mathcal C_Y}I^\bullet(\mathrm{Spec}A)
```

comes from the ordinary restriction maps of the sheaves $`I^q`$. Under [(p86.D11)](#eq-p86.D11) it is exactly the identification of a section with its compatible family. Consequently [(p86.D12)](#eq-p86.D12) proves that this map is an equivalence. The natural identification [(p86.D8)](#eq-p86.D8) is a map of derived presheaves, so its restriction to all test points and then its homotopy limit identifies this cone with the canonical étale pullback cone defining $`\alpha_{Y,M}`$. This proves [(p86.D1)](#eq-p86.D1) for that actual comparison map, not merely an abstract isomorphism between its source and target.

Every step is natural in a coefficient homomorphism: pullback étale complexes, sheafification, its derived unit, restriction, and derived Hom. Injective resolutions need not be chosen strictly compatibly: the maps are defined by these derived functors, and any resolutions compute those maps. Thus the reductions $`\mathbb Z/\ell^{r+1}\to\mathbb Z/\ell^r`$ commute with [(p86.D1)](#eq-p86.D1) coherently.

For a scheme map $`f:X\to Y`$, a test point of $`X`$ is sent to its composite with $`f`$. Restrictions of compatible families along this functor give exactly the raw Ext pullback. This proves arbitrary pullback compatibility and, in particular, compatibility with the source's pullback action of a Galois automorphism. It does not independently choose a Frobenius convention or replace the source's action by its inverse.

No smoothness, properness, reducedness, or restriction on residue characteristic of $`Y`$ was used. Hence [(p86.D1)](#eq-p86.D1) includes the singular or nonreduced proper special $`W_I`$ in the application, as well as smooth proper generic and special $`Z`$. Nilpotents in those schemes require no extra argument: covers by reduced tests are legitimate arc covers, and Theorem 5.4 already applies to such targets.


<a id="proof-86-part-8"></a>

#### 8. Integral Witt coefficients and their derived limit

The Witt facts used here are the polynomial coordinate description of Witt ring operations and the canonical identity $`W_\ell(\mathbb F_\ell)=\mathbb Z_\ell`$. A checked primary exposition is K. S. Kedlaya, *Notes on prismatic cohomology*, §3.2 and Example 3.3.3, [Witt vectors](https://kskedlaya.org/prismatic/sec_Witt.html). These are coefficient-ring facts, not a geometric comparison theorem.

For any topological space $`S`$, there is a natural ring isomorphism

<a id="eq-E3"></a>

```math
W_\ell(\mathrm{LC}(S,\mathbb F_\ell))
\xrightarrow{\sim}\mathrm{Cont}(S,\mathbb Z_\ell).
\qquad\text{(E3)}
```

To prove it, evaluate Witt vectors at each point of $`S`$. A Witt vector is a sequence $`(a_0,a_1,\ldots)`$ of locally constant $`\mathbb F_\ell`$-valued functions. Its first $`r`$ coordinates, evaluated at a point, give a locally constant function to $`W_r(\mathbb F_\ell)=\mathbb Z/\ell^r`$: a finite tuple of locally constant functions is locally constant. These functions are compatible in $`r`$, hence define a continuous map to $`\mathbb Z_\ell=\lim_r\mathbb Z/\ell^r`$ with its inverse-limit topology. Conversely a continuous map to $`\mathbb Z_\ell`$ has locally constant finite reductions; extracting each Witt coordinate gives the required locally constant $`a_i`$. The two constructions are inverse, since Witt coordinates determine a vector. They preserve ring operations since each finite coordinate of a Witt sum or product is a polynomial in finitely many coordinates, and evaluation commutes with these polynomials. They commute with continuous maps of $`S`$, so with the spectral maps induced by ring homomorphisms. This proves [(E3)](#eq-E3) and its naturality, including the empty spectrum.

Apply [(E3)](#eq-E3) to $`S=\mathrm{Spec}A`$. Reduction mod $`\ell^r`$ gives a natural exact sequence of functors

<a id="eq-E4"></a>

```math
0\longrightarrow\mathcal W\xrightarrow{\ell^r}\mathcal W
\xrightarrow{q_r}F_r\longrightarrow0.\qquad\text{(E4)}
```

Indeed multiplication by $`\ell^r`$ is injective on pointwise $`\mathbb Z_\ell`$-valued functions. A continuous function whose reduction is zero takes values in $`\ell^r\mathbb Z_\ell`$; division by $`\ell^r`$, a homeomorphism of that subspace with $`\mathbb Z_\ell`$, gives a continuous preimage. Finally every locally constant $`\mathbb Z/\ell^r`$-valued function lifts: choose one $`\mathbb Z_\ell`$ representative for each of the finitely many values and compose with that set-theoretic section. The result is locally constant, hence continuous. The lift need not be additive or natural; only objectwise surjectivity is required for exactness in $`\mathcal A`$. In contrast, $`q_r`$ itself is natural and additive.

The same inverse-limit topology argument shows

<a id="eq-E5"></a>

```math
\mathcal W=\lim_r F_r
\quad\text{in }\mathcal A.\qquad\text{(E5)}
```

The transition $`F_{r+1}(A)\to F_r(A)`$ is surjective: compose a locally constant function with a set section of the finite reduction map. This remains true after any product of evaluations. There is no assertion here that $`\mathcal W(A)`$ consists of locally constant $`\mathbb Z_\ell`$-valued functions with discrete target; it consists of continuous functions for the $`\ell`$-adic target topology.

Applying the cochain complex [(E1)](#eq-E1) to [(E4)](#eq-E4) gives the full Bockstein long exact sequence. In particular, if $`E_Y^n(F)=\mathrm{Ext}_{\mathcal A}^n(N_Y,F)`$, its exact three-term portion is

<a id="eq-E6"></a>

```math
0\longrightarrow E_Y^n(\mathcal W)/\ell^r E_Y^n(\mathcal W)
\longrightarrow E_Y^n(F_r)
\longrightarrow E_Y^{n+1}(\mathcal W)[\ell^r]
\longrightarrow0.\qquad\text{(E6)}
```

The maps and exactness follow by taking cohomology of the coefficient exact sequence, not by an assumption of integral finiteness. All maps in [(E6)](#eq-E6), including the connecting homomorphism, are natural in $`Y`$. Equivalently, in the derived category of $`\mathbb Z_\ell`$-modules,

<a id="eq-E7"></a>

```math
R\mathrm{Hom}_{\mathcal A}(N_Y,\mathcal W)
\mathbin{\otimes}^{L}_{\mathbb Z_\ell}\mathbb Z/\ell^r
\simeq R\mathrm{Hom}_{\mathcal A}(N_Y,F_r).
\qquad\text{(E7)}
```

For [(E7)](#eq-E7), resolve $`\mathbb Z/\ell^r`$ by $`[\mathbb Z_\ell\xrightarrow{\ell^r}\mathbb Z_\ell]`$, so the left side is the cone of multiplication by $`\ell^r`$ on [(E1)](#eq-E1). Sequence [(E4)](#eq-E4) identifies that cone with the coefficient complex on the right. This argument does not require commuting a derived tensor product with an infinite product.

#### Derived inverse limit and the order of operations

There is a natural quasi-isomorphism

<a id="eq-E8"></a>

```math
R\mathrm{Hom}_{\mathcal A}(N_Y,\mathcal W)
\simeq R\lim_{r\geq1}
R\mathrm{Hom}_{\mathcal A}(N_Y,F_r).\qquad\text{(E8)}
```

Here is a direct proof that also specifies which limit is derived. Use the **same** projective resolution $`P_\bullet(Y)`$ from [§86.6](#proof-86-part-6) for every $`r`$. Write $`D_r^\bullet=\mathrm{Hom}(P_\bullet(Y),F_r)`$. In degree $`q`$, it is a product of groups $`F_r(A_q)`$, so $`D_{r+1}^q\to D_r^q`$ is surjective by the coefficient surjectivity just proved and choice. Degreewise products and limits commute, giving

```math
\lim_r D_r^\bullet=C_Y^\bullet(\mathcal W).
```

On $`\prod_{r\geq1}D_r^q`$ let $`T`$ be the shift using the transition maps. Then $`1-T`$ is surjective: given $`(b_r)`$, start with any $`a_1`$ and inductively choose $`a_{r+1}`$ mapping to $`a_r-b_r`$. Thus there is an exact sequence of complexes

```math
0\to\lim_r D_r^\bullet\to\prod_rD_r^\bullet
\xrightarrow{1-T}\prod_rD_r^\bullet\to0.
```

The cone $`\mathrm{Cone}(1-T)[-1]`$ is the homotopy inverse limit of the tower and is quasi-isomorphic to its ordinary limit by this exact sequence. Products of abelian groups are exact, so their degreewise product preserves quasi-isomorphisms and has cohomology the product of the cohomologies. This proves [(E8)](#eq-E8); in particular no arbitrary interchange of two right-derived functors is being assumed.

The long exact sequence of this cone gives, for every $`n\geq0`$,

<a id="eq-E9"></a>

```math
0\to\lim_r^1 E_Y^{n-1}(F_r)
\to E_Y^n(\mathcal W)
\to\lim_r E_Y^n(F_r)\to0,\qquad\text{(E9)}
```

where negative Ext is zero. Explicitly $`\lim^1`$ is the cokernel of $`1-T`$ on the product of these degree-$`n-1`$ cohomology groups. We do **not** assert that the transition maps on Ext groups are surjective merely because coefficient transitions are surjective. That would incorrectly discard the first term of [(E9)](#eq-E9).

After tensoring [(E9)](#eq-E9) with $`\mathbb Q_\ell`$, its exactness persists because localization is flat. This is the rationalization used below. All constructions above commute with pullback, coefficient reduction and the specified Galois automorphisms.

<a id="proof-86-part-9"></a>

#### 9. Integral realization of fieldwise cancellation

Let $`\mathcal T`$ be the test category fixed in [§86.1](#proof-86-part-1), consisting of reduced absolutely integrally closed rings $`A`$ such that, for every $`a,b\in A`$, there is an idempotent $`e`$ with

<a id="eq-P1"></a>

```math
a\mid eb,\qquad b\mid(1-e)a.
\qquad\text{(P1)}
```

Keep the universe convention of [§86.1](#proof-86-part-1); in particular the category is small relative to the universe of its abelian-group values. Write $`\mathcal A=\mathrm{Fun}(\mathcal T,\mathrm{Ab})`$. Every functor is covariant in ring maps. For a scheme $`Y`$, let $`N_Y(A)=\mathbb Z[\mathrm{Hom}(\mathrm{Spec}A,Y)]`$. The same notation applies to points with a specified compatible base map.

**Integral realization lemma.** Let $`W,Y`$ be schemes over a common base $`S`$, with $`Y\to S`$ separated and of finite presentation. Let $`I`$ be finite, $`m_i\in\mathbb Z`$, and $`g_i:W\to Y`$ be $`S`$-maps. Assume that for every field-valued point $`x:\mathrm{Spec}k\to W`$,

<a id="eq-P2"></a>

```math
\sum_{i\in I}m_i[g_i x]=0
\quad\text{in }\mathbb Z[Y(k)].
\qquad\text{(P2)}
```

For any coefficient functor $`F\in\mathcal A`$ satisfying

<a id="eq-P3"></a>

```math
F(0)=0,\qquad
F(A)\xrightarrow{\sim}\prod_jF(Ae_j)
\qquad\text{(P3)}
```

for every finite orthogonal idempotent partition $`1=\sum_j e_j`$, one has

<a id="eq-P4"></a>

```math
\sum_i m_i g_i^*=0:
\mathrm{Ext}^n_{\mathcal A}(N_Y,F)
\longrightarrow \mathrm{Ext}^n_{\mathcal A}(N_W,F)
\qquad(n\geq0).
\qquad\text{(P4)}
```

Here $`Ae`$ is a ring with identity $`e`$, and the restriction map is induced by $`A\to Ae`$, $`a\mapsto ae`$. Every direct factor is again a test ring: it is a reduced quotient of $`A`$; lifting the coefficients of a monic polynomial to $`A`$ proves the monic-root property; projecting [(P1)](#eq-P1) proves comparability. The zero ring is included and treated explicitly below. Neither $`W`$ nor $`Y`$ needs to be smooth or reduced. Absolute integral closure is used to retain the exact test category, but the closed-cover argument below needs only reducedness and [(P1)](#eq-P1).

The hypotheses hold for separated finite-type schemes over the residue field in the application. Finite presentation of the diagonal also suffices in place of the stated hypothesis on $`Y`$.

#### Integral realization: Finite closed covers of a test spectrum admit clopen refinements

First suppose $`ab=0`$. Choose $`e`$ by [(P1)](#eq-P1), and write $`eb=ac`$, $`(1-e)a=bd`$. Multiplication by $`b`$, respectively $`a`$, gives $`eb^2=0`$, $`(1-e)a^2=0`$. Since $`A`$ is reduced and $`e,1-e`$ are idempotent,

<a id="eq-P5"></a>

```math
eb=0,\qquad (1-e)a=0.
\qquad\text{(P5)}
```

Thus orthogonal elements can be separated by an idempotent.

Let $`I=(a_1,\dots,a_r)`$, $`J=(b_1,\dots,b_s)`$ be finitely generated ideals with $`IJ=0`$. If either generating list is empty, the ideal concerned is zero and the desired conclusion is immediate. Otherwise apply [(P5)](#eq-P5) to each $`(a_u,b_v)`$, obtaining $`e_{uv}`$ with $`(1-e_{uv})a_u=0`$, $`e_{uv}b_v=0`$. Put

```math
e_u=\prod_v e_{uv},\qquad e=1-\prod_u(1-e_u).
```

Then $`e_ua_u=a_u`$ and $`e_uJ=0`$. Consequently

<a id="eq-P6"></a>

```math
(1-e)I=0,\qquad eJ=0.
\qquad\text{(P6)}
```

The partition $`\mathrm{Spec}A=D(1-e)\amalg D(e)`$ refines $`V(I)\cup V(J)`$ **scheme-theoretically**: the appropriate ideal is zero on each factor.

Now let $`V(I_1),\dots,V(I_t)`$ cover $`\mathrm{Spec}A`$, with each $`I_j`$ finitely generated. Their product is contained in every prime and is therefore zero, since $`A`$ is reduced. For $`t\geq2`$, apply [(P6)](#eq-P6) with $`I=I_1`$ and $`J=I_2\cdots I_t`$. On one clopen factor $`I_1`$ is zero; on the other the product of the remaining ideals is zero, so the remaining closed subsets cover its spectrum. Induction on $`t`$, in the corresponding direct factor ring, yields a finite orthogonal idempotent partition such that each factor kills at least one $`I_j`$. Zero factors are omitted. If $`A=0`$, the empty partition is the conclusion. A cover by no subsets occurs only in this case. This proves the refinement assertion without any assertion about injectivity of restriction on cohomology.

#### Integral realization: Exact clopen additivization

Let $`\mathcal B\subset\mathcal A`$ be the full subcategory of functors satisfying [(P3)](#eq-P3). An object of $`\mathcal B`$ will be called additive for clopen partitions. This means preservation of a finite **product decomposition of a ring by its projections**, not additivity with respect to ring homomorphisms.

For a nonzero test ring $`A`$, let $`\mathscr P(A)`$ be the poset of finite partitions of $`\mathrm{Spec}A`$ into nonempty clopen subsets, ordered by refinement. Equivalently these are finite orthogonal partitions of 1 into nonzero idempotents; ordering the pieces is unnecessary. It is nonempty, and any two partitions have the common refinement consisting of the nonempty intersections. For $`A=0`$, use the single empty partition. Define

<a id="eq-P7"></a>

```math
(aN)(A)=\mathop{\mathrm{colim}}_{P\in\mathscr P(A)}
\prod_{U\in P}N(A_U),
\qquad\text{(P7)}
```

where $`A_U=\Gamma(U,\mathcal O)`$ is the corresponding direct factor. A refinement sends a section on a piece to its restrictions on the smaller pieces. The empty product of abelian groups is zero, so $`(aN)(0)=0`$, irrespective of $`N(0)`$.

A ring map $`f:A\to B`$ pulls a partition back along $`\mathrm{Spec}B\to\mathrm{Spec}A`$. Its nonempty pieces give a partition of $`\mathrm{Spec}B`$, and the maps $`A_U\to B_{f^{-1}U}`$ give the required maps in [(P7)](#eq-P7). Empty inverse images are discarded. Refining before or after pullback has the same common refinement; hence this defines a covariant functor $`aN`$ on the original test category, naturally in $`N`$. The unit $`\eta_N:N\to aN`$ uses the one-piece partition when $`A\ne0`$, and is the zero map at $`A=0`$.

For a fixed partition $`P`$ of $`A`$, partitions refining $`P`$ are cofinal in $`\mathscr P(A)`$. Such a refinement is exactly a choice of partition of each factor $`A_U`$. Finite products of abelian groups commute with filtered colimits. It follows from [(P7)](#eq-P7) that

<a id="eq-P8"></a>

```math
(aN)(A)\xrightarrow{\sim}\prod_{U\in P}(aN)(A_U).
\qquad\text{(P8)}
```

Thus $`aN\in\mathcal B`$. If $`G\in\mathcal B`$, a natural map $`N\to G`$ extends uniquely to $`aN\to G`$: at a partition, apply it to all factors and use $`G(A)\cong\prod_U G(A_U)`$. This construction commutes with refinement and with every ring map. Conversely any extension restricts to the original map along $`\eta_N`$. Therefore

<a id="eq-P9"></a>

```math
a:\mathcal A\rightleftarrows\mathcal B:i,
\qquad a\dashv i,
\qquad\text{(P9)}
```

where $`i`$ is the full inclusion, and the counit $`aiG\to G`$ is an isomorphism.

Both functors in [(P9)](#eq-P9) are exact. Indeed finite products in abelian groups are exact, and filtered colimits are exact. Applying these facts objectwise to [(P7)](#eq-P7) proves exactness of $`a`$. Kernels and cokernels of maps in $`\mathcal B`$, computed in $`\mathcal A`$, still satisfy [(P3)](#eq-P3), because kernels and cokernels commute with finite direct sums. They vanish at 0 as well. Thus $`\mathcal B`$ is abelian, its exact sequences are exactly those of $`\mathcal A`$ on these objects, and $`i`$ is exact and fully faithful.

For completeness $`\mathcal B`$ has enough injectives. Colimits of diagrams in $`\mathcal B`$ exist by applying $`a`$ to the corresponding colimit in $`\mathcal A`$; filtered colimits are already pointwise and are exact. If $`G_0`$ is the coproduct of the free abelian covariant representables, one for each object of a small skeleton of $`\mathcal T`$, then $`G_0`$ generates $`\mathcal A`$. The adjunction shows that $`aG_0`$ generates $`\mathcal B`$: a nonzero map in $`\mathcal B`$ is detected by a map from $`G_0`$ into its source, hence by a map from $`aG_0`$. Thus $`\mathcal B`$ is Grothendieck in the precise sense of [Stacks, Definition 19.10.1, Tag 079A](https://stacks.math.columbia.edu/tag/079A), and has enough injectives by [Theorem 19.11.7, Tag 079H](https://stacks.math.columbia.edu/tag/079H). The generator, partitions, colimits, and abelian groups all remain in the universes fixed in §86.1.

#### Integral realization: Raw Ext with additive coefficients factors through additivization

If $`J`$ is injective in $`\mathcal B`$, then $`iJ`$ is injective in $`\mathcal A`$. To check the lifting property for a monomorphism $`M\hookrightarrow N`$ in $`\mathcal A`$, use

```math
\mathrm{Hom}_{\mathcal A}(N,iJ)
\cong\mathrm{Hom}_{\mathcal B}(aN,J),
```

exactness of $`a`$, and injectivity of $`J`$. Given an injective resolution $`F\to J^\bullet`$ in $`\mathcal B`$, exactness of $`i`$ makes $`iF\to iJ^\bullet`$ an injective resolution in $`\mathcal A`$. Degreewise adjunction consequently gives, naturally in both arguments,

<a id="eq-P10"></a>

```math
\mathrm{Ext}^n_{\mathcal A}(N,iF)
\cong\mathrm{Ext}^n_{\mathcal B}(aN,F).
\qquad\text{(P10)}
```

In particular a morphism $`\delta:M\to N`$ with $`a\delta=0`$ induces the zero pullback on every raw Ext group with coefficients in $`\mathcal B`$. This conclusion concerns the original functor-category Ext. It has not assumed sheafification for the étale or v topology, an equivalence of étale topoi, or any comparison theorem.

The relevant coefficients belong to $`\mathcal B`$. A finite clopen decomposition of a spectrum gives the product decomposition of its locally constant functions. Thus $`A\mapsto\mathrm{LC}(\mathrm{Spec}A,\mathbb Z/\ell^r)`$ is in $`\mathcal B`$, as is the coefficient

<a id="eq-P11"></a>

```math
\mathcal W_\ell(A)=W_\ell\bigl(\mathrm{LC}(\mathrm{Spec}A,\mathbb F_\ell)\bigr).
\qquad\text{(P11)}
```

The Witt-vector assertion follows either directly from its coordinate description (Witt operations are coordinatewise universal polynomials), or from preservation of finite products by this functor. At the zero ring the spectrum is empty, the function ring has one element, and its Witt-vector additive group is zero. The underlying module coefficient therefore satisfies exactly [(P3)](#eq-P3). No coefficient has been reduced modulo the residue characteristic of the special fibre.

#### Integral realization: Fieldwise formal cancellation becomes zero after additivization

Set $`\delta=\sum_i m_iN(g_i):N_W\to N_Y`$. Fix a test ring $`A\ne0`$ and $`x:\mathrm{Spec}A\to W`$; let $`y_i=g_i x`$. There are finitely many partitions $`\pi`$ of $`I`$ for which each block $`B`$ satisfies $`\sum_{i\in B}m_i=0`$. Call such a partition balanced; the empty partition is allowed if $`I`$ is empty.

For a balanced partition $`\pi`$, impose $`y_i=y_j`$ whenever $`i,j`$ belong to the same block. This is a closed subscheme $`E_\pi\subset\mathrm{Spec}A`$, cut out by a finitely generated ideal: each equalizer is a pullback of the diagonal $`Y\to Y\times_S Y`$, a closed immersion of finite presentation, and only finitely many equalizers are being intersected. To see the diagonal's finite-presentation assertion locally, on affine charts the ideal of the diagonal is generated by the differences of a finite list of algebra generators; separatedness makes the immersion closed globally.

For every prime $`\mathfrak q\subset A`$, apply [(P2)](#eq-P2) to $`x`$ after $`A\to\kappa(\mathfrak q)`$. In a free abelian group the coefficient of each basis element is zero. Partitioning $`I`$ by equality of the resulting $`\kappa(\mathfrak q)`$-points therefore gives a balanced partition $`\pi`$, and $`\mathfrak q\in |E_\pi|`$. The finitely many $`E_\pi`$ cover $`\mathrm{Spec}A`$. If there is no balanced partition, this argument already shows that no such nonzero-ring point $`x`$ exists.

By the clopen-refinement argument above there is a finite clopen partition $`P`$ of $`\mathrm{Spec}A`$ such that each factor $`\mathrm{Spec}A_U`$ factors scheme-theoretically through some $`E_\pi`$. On that factor the $`y_i`$ within every block agree as **scheme morphisms**, and hence

<a id="eq-P12"></a>

```math
\delta_A([x])|_{A_U}
=\sum_{B\in\pi}\left(\sum_{i\in B}m_i\right)[y_{i_B}|_{A_U}]
=0
\quad\text{in }N_Y(A_U).
\qquad\text{(P12)}
```

Consequently $`\eta_{N_Y}\delta`$ is zero on every free generator, because [(P12)](#eq-P12) is zero in the filtered colimit [(P7)](#eq-P7). At $`A=0`$ the target $`aN_Y(0)`$ is zero. Thus $`\eta_{N_Y}\delta=0`$ as a natural transformation. Its adjunct $`a\delta:aN_W\to aN_Y`$, using the counit, is zero. Equation [(P10)](#eq-P10) and additivity of Ext in its first morphism variable prove [(P4)](#eq-P4).

This proof allows singular and nonreduced $`W`$: the ring used to test it is reduced, while its equalizer ideals need not be radical. The idempotent refinement kills those ideals on the indicated factors. It also handles zero weights, arbitrary integer signs, and an empty index set. All equalities of formal sums and all block sums take place over $`\mathbb Z`$; passage to $`\mathbb Z_\ell`$ and $`\mathbb Q_\ell`$ is only after the integral cohomological identity.

#### Integral realization: The proved special-fibre Frobenius identity

Suppose $`\kappa=\mathbb F_q`$, $`q=p^f`$, and $`W_\kappa,Z_\kappa`$ are the special schemes in a congruence relation, with $`Z_\kappa`$ separated of finite presentation. Let $`u_i:W_\kappa\to Z_\kappa`$ be the integral legs after reduction, and let $`b_i\geq0`$. Write $`F_{Z,q}`$ for the $`q`$-power **[absolute scheme Frobenius](../library/stacks_etale_descent_specialization/definitions/lib_stacks_frobenius_conventions.md)**, which is a $`\kappa`$-endomorphism. If for every field extension $`k/\kappa`$ and every $`x\in W_\kappa(k)`$,

<a id="eq-P13"></a>

```math
\sum_i m_i[u_i x\circ F_{\mathrm{Spec}k,q}^{b_i}]=0,
\qquad\text{(P13)}
```

then naturality of absolute Frobenius identifies its entries with $`(F_{Z,q}^{b_i}\circ u_i)x`$. The realization lemma applies to $`g_i=F_{Z,q}^{b_i}\circ u_i`$. For $`F`$ as in [(P11)](#eq-P11), or for finite locally constant coefficients, it proves

<a id="eq-P14"></a>

```math
\boxed{\displaystyle
\sum_i m_i\,u_i^*(F_{Z,q}^*)^{b_i}=0:
H^n_{\rm raw}(Z_\kappa,F)\longrightarrow H^n_{\rm raw}(W_\kappa,F).}
\qquad\text{(P14)}
```

Here $`H^n_{\rm raw}(Y,F)=\mathrm{Ext}^n_{\mathcal A}(N_Y,F)`$; the notation applies here also to geometric special fibres. The same proof uses the full test category with the compatible $`\kappa`$-map included in a point, or uses the category of test $`\kappa`$-algebras throughout: finite direct factors preserve that map and all the preceding arguments apply. In the full test category a point of a $`\kappa`$-scheme automatically supplies the requisite $`\kappa`$-algebra structure; incompatible rings have no such points. The zero ring remains harmless.

In the Model application $`b_A=a-r(A)`$. The fieldwise congruence relation of [§79](#proof-79) is exactly cancellation after precomposition with iterated field Frobenius. Its multiplicities and exponents are

<a id="eq-P15"></a>

```math
m_A=(-1)^{r(A)}q^{\binom{r(A)}2},\qquad
{p}\text{-Frobenius exponent}=(a-r(A))f.
\qquad\text{(P15)}
```

Since $`p^{(a-r(A))f}=q^{a-r(A)}`$, this is precisely [(P13)](#eq-P13), after reducing the integral legs by the safe-place map $`R\to\kappa`$, with $`\kappa=\mathbb F_q`$. That residue map exists in the localization setting of [§9](#proof-9): the elements inverted in $`R`$ avoid the safe prime. Thus [(P14)](#eq-P14) supplies the Model formal-sum-to-special-raw-Ext step with the audited integer multiplicities and exponents. Tensoring these groups with $`\mathbb Q_\ell`$ preserves the zero identity. This is the special-fibre additivity bridge, with no appeal to componentwise cohomological injectivity. The required fieldwise point relation was established in [§79](#proof-79); the argument above realizes that same relation on cohomology.

The same identity also holds on a geometric special fibre, with the correct meaning of its Frobenius map. For an extension $`L/\kappa`$, base change the fixed $`\kappa`$-maps $`u_i`$ and $`F_{Z,q}`$ to $`L`$. A field point of $`W_L`$ is an underlying $`\kappa`$-point together with its fixed compatible $`L`$-map. Relation [(P13)](#eq-P13) supplies cancellation of the underlying $`\kappa`$-points, while every term retains that same $`L`$-map; hence it supplies cancellation in $`Z_L`$-points too. Applying the preceding realization argument proves [(P14)](#eq-P14) after base change. In this assertion the map on $`Z_L`$ is $`F_{Z,q}\times_\kappa\mathrm{id}_L`$. For $`L=\overline\kappa`$ it must **not** be confused with the absolute $`q`$-Frobenius of $`Z_L`$, which also raises the $`L`$-coordinates to their $`q`$-th powers and is generally not an $`L`$-map. This distinction is needed before comparing with the source's geometric Galois action.

<a id="proof-87"></a>

### 87. Proper specialization and the safe-place relation away from ell

The general source inputs used in this section are [Proper base change for torsion étale sheaves](../library/stacks_etale_descent_specialization/assets/lib_stacks_proper_base_change.md), [Étale sections and acyclicity on a strictly henselian local scheme](../library/stacks_etale_descent_specialization/assets/lib_stacks_strict_local_etale_acyclicity.md), [Strict-local formula for derived étale direct-image stalks](../library/stacks_etale_descent_specialization/assets/lib_stacks_strict_local_stalk_formula.md), [Smooth base change for invertible torsion étale coefficients](../library/stacks_etale_descent_specialization/assets/lib_stacks_smooth_base_change.md), [Galois-equivariance of geometric cohomology stalks](../library/stacks_etale_descent_specialization/assets/lib_stacks_galois_stalk_equivariance.md), [Scheme Frobenius pullback is inverse arithmetic Galois action](../library/stacks_etale_descent_specialization/assets/lib_stacks_frobenius_inverse_action.md), [Absolute Frobenius acts trivially on constant étale cohomology](../library/stacks_etale_descent_specialization/assets/lib_stacks_absolute_frobenius_constant_action.md).

<a id="proof-87-part-1"></a>

#### 1. Objects and explicit conditional inputs

Write $`\Omega=\overline{\mathbb Q}`$, $`K=\mathbb Q_\ell`$, and $`F=\overline{\mathbb Q}_\ell`$. Fix a safe finite place $`w\nmid\ell`$ of the number field $`E`$, with residue field $`\kappa=\mathbb F_q`$, $`q=p^f`$. The supplied Model has a smooth proper $`R`$-scheme $`Z`$, proper $`R`$-schemes $`W_I`$, and integral legs $`u_{I,B}:W_I\to Z`$. The safe-place argument supplies $`R\subset A`$ for **every** valuation subring $`A\subset\Omega`$ above $`w`$. The generic covering $`\pi_I:W_{I,E}\to Z_E`$ is the finite étale torsor proved in [§81](#proof-81), with deck group $`\Delta_I`$. The special $`W_I`$ need not be smooth, reduced, or flat over the base.

For a geometric scheme $`Y`$, put

<a id="eq-p87.S1"></a>

```math
C_r(Y)=R\Gamma_{\mathrm{et}}(Y,\mathbb Z/\ell^r),\qquad
C(Y)=R\!\lim_r C_r(Y),\qquad
H^n(Y,K)=H^n(C(Y))\otimes_{\mathbb Z_\ell}K.
\qquad\text{(p87.S1)}
```

The coefficient reductions in this definition are the canonical ones. These are ordinary [continuous coefficients](../library/milne_etale_cohomology_2013/definitions/lib_milne_flat_adic_sheaf.md). Write $`H^n_{\mathrm{raw}}(Y,\mathcal W_\ell)`$ for the actual functor-category Ext in the context, without identifying it with ordinary étale cohomology by definition.

The finite-coefficient comparison [(p86.D1)](#eq-p86.D1) is a quasi-isomorphism for $`Z_{\overline\kappa}`$ and **every possibly singular** $`W_{I,\overline\kappa}`$, natural in all special legs and in $`F_{Z,q}\times\mathrm{id}_{\overline\kappa}`$, and coherent with coefficient reduction. To identify the conclusion with the source's generic Ext representation, the same input is required for $`Z_\Omega,W_{I,\Omega}`$, natural in generic legs, deck transformations, and field automorphisms. Combine it with the integral raw-coefficient identity [(E8)](#eq-E8) proved in [§86.8](#proof-86-part-8). Together they give natural isomorphisms

<a id="eq-p87.S2"></a>

```math
R\mathrm{Hom}(N_Y,\mathcal W_\ell)\simeq C(Y).
\qquad\text{(p87.S2)}
```

This proves [(p87.S2)](#eq-p87.S2) for every scheme just listed, including the singular special covers. The special identity used below is the **integral** identity [(P14)](#eq-P14) for $`\mathcal W_\ell`$, proved in [§86.9](#proof-86-part-9). Transporting that identity through [(p87.S2)](#eq-p87.S2) avoids an unjustified inference from separate zero maps on finite-coefficient cohomology to a zero map on a derived inverse limit.

For one finite Hecke coset sum the correspondence identity follows from deck invariance and normalized transfer; [§90](#proof-90) gives the complete construction and its independence of the chosen covering depth. No assertion that the entire Hecke algebra action or its spherical commutativity has already been constructed is needed here.



<a id="proof-87-part-2"></a>

#### 2. Étale cohomology and Frobenius inputs

* [Theorem 59.91.11, Tag 095T](https://stacks.math.columbia.edu/tag/095T): for a proper morphism and an abelian torsion sheaf, the canonical derived base-change map is an isomorphism for every base change. There is no smoothness or noetherianity assumption here.
* [Lemma 59.55.1, Tag 03QO](https://stacks.math.columbia.edu/tag/03QO): on a strictly henselian local scheme, global sections equal the closed geometric stalk and are exact.
* [Theorem 59.53.1, Tag 03Q9](https://stacks.math.columbia.edu/tag/03Q9): for a quasi-compact quasi-separated morphism, a geometric stalk of derived pushforward is the cohomology of the pullback to the [strict localization](../library/stacks_etale_descent_specialization/definitions/lib_stacks_etale_strict_henselization.md). Its stated scope includes bounded-below complexes.
* [Theorem 59.89.2, Tag 0EYU](https://stacks.math.columbia.edu/tag/0EYU): in a cartesian square, pullback along a smooth morphism commutes with higher direct images along a quasi-compact quasi-separated morphism for torsion coefficients whose orders are invertible on the base.
* [Theorem 64.3.9, Tag 03SV](https://stacks.math.columbia.edu/tag/03SV): with the Galois pullback action used in that section, arithmetic $`q`$-Frobenius acts on geometric cohomology as the inverse of pullback by the coordinate $`q`$-Frobenius. [Lemma 64.3.7, Tag 03ST](https://stacks.math.columbia.edu/tag/03ST) identifies this action with the action on the corresponding higher-direct-image stalk.

We use the proper and smooth theorems in their canonical-map versions, so functoriality and coefficient reduction are retained. The bounded-below extension of proper base change used below follows by its hypercohomology spectral sequence: all cohomology sheaves of the complex in question are killed by $`\ell^r`$, and the first-quadrant comparison is an isomorphism on every term. The proof uses no claim that proper base change alone makes higher direct images locally constant.



<a id="proof-87-part-3"></a>

#### 3. Every chosen valuation gives the required geometric specialization

Fix any $`A\subset\Omega`$ above $`w`$, and set $`k_A=A/\mathfrak m_A`$, $`T=\mathrm{Spec}A`$. Its fraction field is $`\Omega`$. The contraction to $`E`$ is $`\mathcal O_{E,w}`$: elements outside $`w`$ are units in $`A`$, while an element of negative $`w`$-valuation has inverse in $`\mathfrak m_A`$. In particular $`\ell`$ is a unit in $`A`$, and the given safe map $`R\to A`$ has special map through $`\kappa`$.

Here are elementary details eliminating a hidden completeness or discreteness hypothesis. A valuation ring is integrally closed: if an integral element $`x`$ of its fraction field had negative valuation, division of a monic equation by its highest power of $`x`$ would give a unit equal to a sum of elements of the maximal ideal. Every monic polynomial over $`A`$ therefore splits into linear factors in $`A`$, since it splits in $`\Omega`$. Lifting a monic polynomial over $`k_A`$ shows that $`k_A`$ is algebraically closed. The same factorization also lifts every simple residue root, so $`A`$ is henselian and hence [strictly henselian](../library/stacks_etale_descent_specialization/definitions/lib_stacks_strictly_henselian_local_ring.md). The identical argument applies to every localization $`A_{\mathfrak p}`$, which is again a valuation ring with fraction field $`\Omega`$.

The field $`k_A`$ is algebraic over $`\kappa`$. Indeed, for $`x\in A`$, choose a nonzero polynomial relation over $`E`$ and multiply its coefficients by an element of $`E`$ so that all lie in $`\mathcal O_{E,w}`$ and at least one is a unit. Reduction gives a nonzero polynomial relation for $`\bar x`$. Its reduction cannot be a nonzero constant because it vanishes at $`\bar x`$. Thus $`k_A`$ is an algebraic closure of $`\kappa`$. One can use $`k_A`$ itself as $`\overline\kappa`$; choosing another identification transports all the maps below functorially.

Put $`h:\mathrm{Spec}\Omega\to T`$. This is affine, hence quasi-compact and quasi-separated. Theorem 03Q9 and the preceding strict-local calculation give

<a id="eq-p87.S3"></a>

```math
(R^t h_*\Lambda_r)_{\bar x}
=H^t(\mathrm{Spec}\Omega,\Lambda_r)
=\begin{cases}\Lambda_r&t=0,\\0&t>0,\end{cases}
\qquad \Lambda_r=\mathbb Z/\ell^r.
\qquad\text{(p87.S3)}
```

Here the strict localization at the underlying point $`\mathfrak p`$ is $`A_{\mathfrak p}`$; its residue field is already algebraically closed. Cohomology of the algebraically closed field in [(p87.S3)](#eq-p87.S3) also follows from 03QO. The identifications in degree zero identify the unit with the identity. Consequently the canonical map

<a id="eq-p87.S4"></a>

```math
\Lambda_{r,T}\longrightarrow Rh_*\Lambda_{r,\Omega}
\qquad\text{(p87.S4)}
```

is a quasi-isomorphism. No assertion about the rank of the valuation, and no choice of a completed local field, was needed.



<a id="proof-87-part-4"></a>

#### 4. Construction, naturality, and smoothness of specialization

Let $`X/T`$ be any proper scheme, such as $`Z_A`$ or $`W_{I,A}`$. Write $`i_X:X_{k_A}\to X`$ and $`j_X:X_\Omega\to X`$. Proper base change and 03QO give a canonical isomorphism

<a id="eq-p87.S5"></a>

```math
i_X^*:R\Gamma(X,\Lambda_r)\xrightarrow{\sim}
R\Gamma(X_{k_A},\Lambda_r).
\qquad\text{(p87.S5)}
```

More explicitly, apply exact global sections on $`T`$ to $`Rf_*\Lambda_r`$, identify them with its closed stalk, and use 095T to identify that stalk with geometric special-fibre cohomology. Define

<a id="eq-p87.S6"></a>

```math
\mathrm{Sp}_{X,r}=j_X^*(i_X^*)^{-1}:
C_r(X_{k_A})\longrightarrow C_r(X_\Omega).
\qquad\text{(p87.S6)}
```

This is canonical relative to the fixed valuation $`A`$. It need not be injective or surjective. It is defined with no smoothness, reducedness, or flatness hypothesis on $`X`$.

Set

<a id="eq-p87.S7"></a>

```math
R\Psi_X\Lambda_r=i_X^{-1}Rj_{X*}\Lambda_r.
\qquad\text{(p87.S7)}
```

The adjunction unit $`\Lambda_{r,X}\to Rj_{X*}\Lambda_r`$ restricts to $`\Lambda_{r,X_{k_A}}\to R\Psi_X\Lambda_r`$. Applying [(p87.S5)](#eq-p87.S5) to the torsion-cohomology complex $`Rj_{X*}\Lambda_r`$, with the bounded-below extension explained in [§2](#proof-87-part-2), identifies

<a id="eq-p87.S8"></a>

```math
R\Gamma(X_{k_A},R\Psi_X\Lambda_r)
\simeq R\Gamma(X,Rj_{X*}\Lambda_r)
\simeq R\Gamma(X_\Omega,\Lambda_r).
\qquad\text{(p87.S8)}
```

Under [(p87.S8)](#eq-p87.S8), the map induced by that unit is [(p87.S6)](#eq-p87.S6). The last equality is composition of derived direct images; inverse image on the étale topoi is exact, so the relevant direct images preserve injectives.

For an integral leg $`u:W_I\to Z`$, pullback commutes with restriction to both fibres. Inverting the natural isomorphisms [(p87.S5)](#eq-p87.S5) therefore gives

<a id="eq-p87.S9"></a>

```math
\mathrm{Sp}_{W_I,r}\,u_{k_A}^*
=u_\Omega^*\,\mathrm{Sp}_{Z,r}.
\qquad\text{(p87.S9)}
```

This proof works for all legs simultaneously; it does not require extending a Frobenius endomorphism to characteristic zero.

For smooth $`X/T`$, apply 0EYU to $`X\to T`$ and $`h`$. Its invertibility hypothesis holds because $`\ell\in A^\times`$, and its quasi-compact/quasi-separated hypothesis holds because $`h`$ is affine. Together with [(p87.S4)](#eq-p87.S4), smooth base change identifies the actual unit

<a id="eq-p87.S10"></a>

```math
\Lambda_{r,X}\longrightarrow Rj_{X*}\Lambda_r
\qquad\text{(p87.S10)}
```

with a quasi-isomorphism. On global cohomology [(p87.S10)](#eq-p87.S10) is $`j_X^*`$. For smooth proper $`X`$, both arrows used in [(p87.S6)](#eq-p87.S6) are therefore isomorphisms. In particular $`\mathrm{Sp}_{Z,r}`$ is an isomorphism. No such assertion about $`\mathrm{Sp}_{W_I,r}`$ is needed.

Every map in [(p87.S5)](#eq-p87.S5)–[(p87.S10)](#eq-p87.S10) commutes with reduction $`\Lambda_{r+1}\to\Lambda_r`$: each is a restriction, an adjunction unit, a canonical base-change map, or the inverse of a natural isomorphism. Hence they give coherent morphisms of coefficient diagrams. Apply $`R\!\lim_r`$, then cohomology, then tensor with $`K`$. This yields natural maps

<a id="eq-p87.S11"></a>

```math
\mathrm{Sp}_X:H^n(X_{k_A},K)\to H^n(X_\Omega,K),
\qquad
\mathrm{Sp}_{W_I}u_{k_A}^*=u_\Omega^*\mathrm{Sp}_Z,
\qquad\text{(p87.S11)}
```

with $`\mathrm{Sp}_Z`$ an isomorphism. A derived inverse limit preserves equivalences and equality of coherent morphisms. No exchange of ordinary cohomology with inverse limit, no Mittag–Leffler assertion, and no torsion-freeness assumption is being inserted at this step. Rationalization is exact because $`K`$ is flat over $`\mathbb Z_\ell`$.



<a id="proof-87-part-5"></a>

#### 5. Decomposition action, inertia, and the exact Frobenius convention

Let $`D_A\subset G_E`$ stabilize $`A`$, and let $`I_A`$ be the kernel of its action on $`k_A`$. Each $`g\in D_A`$ gives a commuting diagram of the schemes in [(p87.S5)](#eq-p87.S5)–[(p87.S8)](#eq-p87.S8): it acts on the generic field by $`g`$, on $`A`$ by restriction, and on $`k_A`$ by $`\bar g`$. Since $`X`$ is obtained from an $`R`$-scheme, these are semilinear base automorphisms fixing its structural coefficients. Naturality of restrictions and proper base change shows, at every coefficient level and after [(p87.S1)](#eq-p87.S1), that

<a id="eq-p87.S12"></a>

```math
\mathrm{Sp}_X\,\rho_{X,k_A}(\bar g)
=\rho_{X,\Omega}(g)\,\mathrm{Sp}_X.
\qquad\text{(p87.S12)}
```

The action is explicitly pullback along $`\mathrm{id}_X\times\mathrm{Spec}g`$. On a test point written $`(x,\omega)`$, its scheme map sends $`(x,\omega)`$ to $`(x,\omega\circ g)`$. This is exactly the source convention in the context and the Galois pullback convention in Stacks §64.3. Naturality of [(p87.S2)](#eq-p87.S2) consequently identifies the actions without taking an inverse or a dual.

For $`g\in I_A`$, the special scheme automorphism is the identity and the coefficient action is trivial. Equation [(p87.S12)](#eq-p87.S12), with $`\mathrm{Sp}_Z`$ invertible, proves that inertia acts trivially on all $`H^n(Z_\Omega,K)`$. It follows also on their finite direct sums, scalar extensions, and Galois subquotients. This unramifiedness assertion is unconditional for the ordinary groups and conditional through [(p87.S2)](#eq-p87.S2) for the raw source groups.

Let $`s\in D_A`$ be **any** geometric Frobenius in the target's sense: $`s^{-1}`$ induces $`x\mapsto x^q`$ on $`k_A`$. Put

<a id="eq-p87.S13"></a>

```math
\Phi_Z=F_{Z_\kappa,q}\times_\kappa\mathrm{id}_{k_A}
:Z_{k_A}\longrightarrow Z_{k_A}.
\qquad\text{(p87.S13)}
```

Theorem 03SV gives $`\rho_{Z,k_A}(\bar s)=\Phi_Z^*`$. To see the sign directly, let $`\sigma:x\mapsto x^q`$ on $`k_A`$. The commuting product of coordinate Frobenius with $`\mathrm{id}\times\mathrm{Spec}\sigma`$ is the **absolute** $`q`$-Frobenius of $`Z_{k_A}`$. The latter induces the identity on constant-coefficient étale cohomology, whereas $`\sigma`$ acts by $`\rho(\sigma)`$. Thus $`\Phi_Z^*=\rho(\sigma^{-1})`$, as asserted. This is the proof and coefficient convention of 03SV. The absolute-Frobenius assertion is [Theorem 64.3.3, Tag 03SN](https://stacks.math.columbia.edu/tag/03SN), whose proof supplies a functorial isomorphism between Frobenius base change of an étale object and that object. It identifies the induced morphism of étale topoi with the identity, and the coefficient map on the constant sheaf is the identity. Thus the identity holds on the derived-sections object with its canonical constant-coefficient identification, naturally in $`\Lambda_r`$; it holds coherently for the whole coefficient diagram. Applying the derived coefficient limit in [(p87.S1)](#eq-p87.S1) consequently preserves it.

Combining with [(p87.S12)](#eq-p87.S12) yields the exact identity

<a id="eq-p87.S14"></a>

```math
\mathrm{Sp}_Z\Phi_Z^*
=\rho_Z(s)\mathrm{Sp}_Z.
\qquad\text{(p87.S14)}
```

The special map here is [(p87.S13)](#eq-p87.S13), not absolute Frobenius of the geometric fibre. Distinct lifts of geometric Frobenius differ by inertia, whose action on $`Z`$'s generic cohomology was just proved trivial. The conclusion consequently holds for every allowed lift. Replacing $`k_A`$ by a chosen isomorphic algebraic closure of $`\kappa`$ transports the diagrams and leaves [(p87.S14)](#eq-p87.S14) unchanged.



<a id="proof-87-part-6"></a>

#### 6. The special zero becomes the generic zero

For the Model point index $`B`$, write $`j(B)`$ for its rank, to distinguish it from the valuation ring $`A`$. The exact input [(P14)](#eq-P14)–[(P15)](#eq-P15), transported by [(p87.S2)](#eq-p87.S2) on the geometric special schemes, is

<a id="eq-p87.S15"></a>

```math
\sum_B(-1)^{j(B)}q^{\binom{j(B)}2}
u_{I,B,k_A}^*(\Phi_Z^*)^{a-j(B)}=0
:H^n(Z_{k_A},K)\longrightarrow H^n(W_{I,k_A},K).
\qquad\text{(p87.S15)}
```

The supplied point relation has $`p`$-Frobenius exponent $`(a-j(B))f`$, hence precisely the power $`a-j(B)`$ of [(p87.S13)](#eq-p87.S13). This uses $`p^{f(a-j)}=q^{a-j}`$; there is no residue-degree factor left over. The sum includes repeated cosets with their original multiplicities.

Postcompose [(p87.S15)](#eq-p87.S15) with $`\mathrm{Sp}_{W_I}`$, use [(p87.S11)](#eq-p87.S11) and [(p87.S14)](#eq-p87.S14) term by term, and precompose with $`\mathrm{Sp}_Z^{-1}`$. This proves

<a id="eq-p87.S16"></a>

```math
\boxed{\displaystyle
\sum_B(-1)^{j(B)}q^{\binom{j(B)}2}
u_{I,B,\Omega}^*\rho_Z(s)^{a-j(B)}=0
:H^n(Z_\Omega,K)\longrightarrow H^n(W_{I,\Omega},K).}
\qquad\text{(p87.S16)}
```

Only $`\mathrm{Sp}_Z`$ was inverted. A kernel or a failure of surjectivity for $`\mathrm{Sp}_{W_I}`$ cannot obstruct this implication. Neither a smooth special source nor a special-fibre trace has entered the proof.



<a id="proof-87-part-7"></a>

#### 7. Generic normalized transfer gives the exact Hecke polynomial

Work now exclusively over $`\Omega`$. Put $`m=|\Delta_I|`$ and use the already proved ordinary normalized transfer

<a id="eq-p87.S17"></a>

```math
\pi_{I*}=m^{-1}\mathrm{Tr}_{\pi_I},\qquad
\pi_{I*}\pi_I^*=1,\qquad
\pi_I^*\pi_{I*}=m^{-1}\sum_{\delta\in\Delta_I}\delta^*.
\qquad\text{(p87.S17)}
```

For a rank $`j`$, let $`U_j=\sum_{B:j(B)=j}u_{I,B,\Omega}^*`$. The exact single-sum descent formula [(p84.O3)](#eq-p84.O3) is

<a id="eq-p87.S18"></a>

```math
\pi_I^*T_{w,j}=U_j,\qquad T_{w,j}=\pi_{I*}U_j.
\qquad\text{(p87.S18)}
```

Here the Hecke coset function aggregates duplicate cosets with their multiplicities. Deck invariance of this sum is the left-level permutation argument already proved with [(p84.O3)](#eq-p84.O3). This is why [(p87.S18)](#eq-p87.S18) has no additional level index or multiplicity divisor. Refinement independence for one finite coset sum is also part of that input.

Apply $`\pi_{I*}`$ to [(p87.S16)](#eq-p87.S16), group by $`j`$, and use [(p87.S18)](#eq-p87.S18). In every degree this gives

<a id="eq-p87.S19"></a>

```math
\boxed{\displaystyle
\sum_{j=0}^{a}(-1)^j q^{\binom j2}
T_{w,j}\rho_Z(s)^{a-j}=0.}
\qquad\text{(p87.S19)}
```

All maps in [(p87.S17)](#eq-p87.S17) are defined over $`E`$, so commute with Galois; the same holds for [(p87.S18)](#eq-p87.S18). No pairwise commutativity theorem for distinct Hecke operators is needed to obtain [(p87.S19)](#eq-p87.S19). Division by $`m`$ is performed only in rational cohomology, where it is valid even if $`\ell\mid m`$.

For completeness, suppose a Galois-stable subquotient $`M`$ of a finite direct sum of $`F\otimes_KH^n(Z_\Omega,K)`$ is supplied, is stable under these $`T_{w,j}`$, and has $`T_{w,j}`$ acting as $`\iota_\ell(t_j)`$. Then [(p87.S19)](#eq-p87.S19) descends to

<a id="eq-p87.S20"></a>

```math
\iota_\ell(Q)(\rho_M(s))=0,\qquad
Q(X)=\sum_{j=0}^{a}(-1)^j q^{\binom j2}t_jX^{a-j}.
\qquad\text{(p87.S20)}
```

This is exactly the target's away-from-$`\ell`$ polynomial normalization, with the given $`q`$, no inversion of $`s`$, and no Tate twist introduced in this step. The existence, nonzero dimension, or rank of $`M`$ is not proved here. Inertia triviality descends to any such $`M`$. Any coefficient embedding $`\gamma:F\to\mathbb C_\ell`$ preserves [(p87.S20)](#eq-p87.S20) by scalar extension; no choice of $`\gamma`$ changes the geometric Frobenius convention. Arithmetic embeddings inducing $`A`$ at $`\ell`$ cannot exist when $`w\nmid\ell`$, since their residue characteristic would be $`\ell`$ rather than $`p`$. Thus this proof neither supplies nor needs a crystalline comparison for those places.


<a id="proof-88"></a>

### 88. All-slopes realization and crystalline Frobenius

The general source inputs used in this section are [The crystalline period ring embeds equivariantly into Bmax](../library/colmez_theorie_iwasawa_representations/assets/lib_colmez_bcris_into_bmax.md), [Proper hyperdescent for locally finitely presented overconvergent modules](../library/zureick_brown_overconvergent_descent/assets/lib_zb_proper_overconvergent_descent.md), [Rigid cohomology equals overconvergent-site cohomology](../library/le_stum_overconvergent_site_ii/assets/lib_le_stum_rigid_site_comparison.md), [Functorial full rigid-to-crystalline specialization](../library/wu_local_invariant_cycle/assets/lib_wu_full_rigid_crystalline_specialization.md), [Wu specialization has the crystalline comparison normalization in good reduction](../library/wu_local_invariant_cycle/assets/lib_wu_good_reduction_comparison.md).

<a id="proof-88-part-1"></a>

#### 1. Primary inputs and the precise comparison used

* David Zureick-Brown, *Cohomological descent on the overconvergent site*, Research in the Mathematical Sciences 1, article 8 (2014), [published full text](https://link.springer.com/article/10.1186/s40687-014-0008-3), **Theorem 1.1**, gives [proper-hypercover cohomological descent](../library/zureick_brown_overconvergent_descent/definitions/lib_zb_overconvergent_modules_descent.md) for locally finitely presented overconvergent modules. Apply it to the structure crystal on [the overconvergent site](../library/zureick_brown_overconvergent_descent/definitions/lib_zb_overconvergent_site.md). Its introductory application (1) explains the resulting rigid-cohomology descent via le Stum's comparison. The convention immediately following the introduction permits nonreduced finite-type schemes. In §§88–89, the [complete nonarchimedean coefficient field](../library/zureick_brown_overconvergent_descent/definitions/lib_zb_overconvergent_base.md) is $`K_0=W(k)[1/p]`$. Its analytic point is good, and the [good overconvergent site](../library/le_stum_overconvergent_site_ii/definitions/lib_le_stum_good_overconvergent_isocrystal.md) is used. Thus the goodness qualification in the beginning of the proof section is satisfied.
* Yi-Tao Wu, *On the p-adic local invariant cycle theorem*, [preprint 1511.08323v2](https://arxiv.org/pdf/1511.08323), **Proposition 1.1**, pp.2–3: for proper flat generically smooth schemes over a complete mixed-characteristic DVR with finite residue field, in [the specialization-base convention](../library/wu_local_invariant_cycle/definitions/lib_wu_specialization_base.md), there is a functorial Frobenius-equivariant map

<a id="eq-p88.A1"></a>

```math
  s_X:H^n_{\mathrm{rig}}(X_s/K_0)\longrightarrow
  D_{\mathrm{cris},K}\bigl(H^n_{\mathrm{et}}(X_{\overline\eta},\mathbb Q_p)\bigr).
  \qquad\text{(p88.A1)}
```

  The construction is in §3.1.2, equations (3.5)–(3.8), pp.7–8, followed by semistable comparison there; §3.2, Proposition 3.2 and equation (3.12), pp.9–11, descend it through alterations. **Lemma 3.3**, pp.11–12, proves independence and functoriality. These locations concern the entire groups. The slope interval $`[0,1)`$ restriction in Wu's Theorem 1.1 concerns an additional isomorphism assertion and is not a restriction on [(p88.A1)](#eq-p88.A1).

Write $`B_c=B_{\mathrm{cris}}`$ for Fontaine's usual crystalline ring and $`B=B_{\max}`$ for the source ring. The equivariant map $`B_c\to B`$ is the natural Frobenius- and Galois-equivariant inclusion of [period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_colmez_bcris_bmax_rings.md) fixed in the opening conventions. The canonical map, available for **every** finite-dimensional $`G_K`$-representation $`V`$, is

<a id="eq-p88.A2"></a>

```math
\epsilon_V:B_c\otimes_{K_0}D_{\mathrm{cris},K}(V)
\longrightarrow B_c\otimes_{\mathbb Q_p}V,
\qquad b\otimes d\longmapsto b\,d.
\qquad\text{(p88.A2)}
```

It is natural in $`V`$. We use no injectivity, surjectivity, or admissibility assertion for [(p88.A2)](#eq-p88.A2) when $`V=V_W`$.



<a id="proof-88-part-2"></a>

#### 2. Formal point cancellation in a proper-descent cohomology theory

Here is a general realization argument, independent of period rings. Let $`k`$ be a field, $`L`$ a characteristic-zero coefficient field, and $`\mathcal C`$ the category of separated finite-type $`k`$-schemes, including nonreduced schemes. Equip it with the topology $`\tau`$ generated by finite jointly surjective families of proper maps, including singleton proper surjections. Proper-hypercover descent and compatibility with finite disjoint unions supply descent for these finite covering families. Fibre products and all the finite disjoint unions used below exist in $`\mathcal C`$.

For $`Y\in\mathcal C`$, let $`L[Y]`$ be the presheaf of free $`L`$-vector spaces

<a id="eq-p88.A3"></a>

```math
L[Y](T)=L[\mathrm{Hom}_k(T,Y)].
\qquad\text{(p88.A3)}
```

Let $`g_i:W\to Y`$, $`i\in I`$, be finitely many maps, and let $`m_i\in\mathbb Z`$. Suppose that for every field extension $`l/k`$ and $`x\in W(l)`$,

<a id="eq-p88.A4"></a>

```math
\sum_{i\in I}m_i[g_i x]=0\quad\text{in }\mathbb Z[Y(l)].
\qquad\text{(p88.A4)}
```

Then the map of presheaves

<a id="eq-p88.A5"></a>

```math
\delta=\sum_i m_iL[g_i]:L[W]\longrightarrow L[Y]
\qquad\text{(p88.A5)}
```

becomes zero after $`\tau`$-sheafification.

Indeed, fix $`x:T\to W`$. A partition $`\pi`$ of $`I`$ is balanced when each block $`C`$ has $`\sum_{i\in C}m_i=0`$. There are finitely many such partitions. For each of them let $`E_\pi\subset T`$ be the simultaneous equalizer of the maps $`g_i x`$ within each block. Separatedness of $`Y/k`$ makes these closed subschemes. They are finite type, hence are objects of the site, and their maps to $`T`$ are proper. For each $`t\in T`$, apply [(p88.A4)](#eq-p88.A4) to $`x`$ at the field $`\kappa(t)`$. Partitioning $`I`$ by equality of the resulting field-valued points gives a balanced partition, and $`t`$ belongs to that $`E_\pi`$. Therefore

<a id="eq-p88.A6"></a>

```math
\coprod_{\pi\ \mathrm{balanced}}E_\pi\longrightarrow T
\qquad\text{(p88.A6)}
```

is proper and surjective. On $`E_\pi`$, the maps in each block are equal **as scheme morphisms**, so their weighted sum is zero in $`L[Y](E_\pi)`$. Thus $`\delta([x])`$ is locally zero. This proves the sheafified assertion on every generator. If there are no balanced partitions, [(p88.A4)](#eq-p88.A4) shows that $`W`$ has no field point, hence is empty; if $`I`$ is empty the assertion is immediate. No reducedness assumption was made, and no radical equalizer ideal was substituted for the actual one.

Now let $`C`$ be a presheaf of complexes of $`L`$-vector spaces, bounded below uniformly, satisfying descent for proper hypercovers. Suppose its value at $`T`$ computes a contravariant cohomology theory. The derived version of the free-presheaf adjunction gives

<a id="eq-p88.A7"></a>

```math
R\mathrm{Hom}_{\mathrm{PSh}}(L[T],C)\simeq C(T).
\qquad\text{(p88.A7)}
```

Here evaluation is exact in presheaves, so $`L[T]`$ is projective and no derived correction in the first argument is hidden. Let $`a`$ be $`\tau`$-sheafification. It is exact on vector-space presheaves. The localization of bounded-below presheaf complexes at maps inducing quasi-isomorphisms on associated sheaf complexes is the derived category of sheaves. Equivalently, a proper-hyperdescent complex is a local object for this localization; this follows by resolving associated sheaves injectively and using hypercover descent to compare that resolution with its presheaf of derived sections. Consequently [(p88.A7)](#eq-p88.A7) also has the form

<a id="eq-p88.A8"></a>

```math
R\mathrm{Hom}_{\mathrm{Sh}_\tau}(aL[T],\mathscr C)\simeq C(T),
\qquad\text{(p88.A8)}
```

where $`\mathscr C`$ is the corresponding derived sheaf object. The inclusion of sheaves into presheaves need not be exact: [(p88.A8)](#eq-p88.A8) uses its **derived** right adjoint. Since $`a\delta=0`$, precomposition by $`a\delta`$ is zero on [(p88.A8)](#eq-p88.A8). By [(p88.A7)](#eq-p88.A7) and naturality, it is exactly $`\sum_i m_i g_i^*`$. Therefore

<a id="eq-p88.A9"></a>

```math
\boxed{\sum_i m_i g_i^*=0:C(Y)\longrightarrow C(W)}
\qquad\text{(p88.A9)}
```

in the derived category and on every cohomology group. This explains why merely checking zero after pulling a cohomology class back to the pieces of a closed cover would have been insufficient: it is the morphism of free sheaves that vanishes, and derived Yoneda then realizes its zero value.

Apply this argument to $`C(T)=R\Gamma_{\mathrm{rig}}(T/K_0)`$ and $`L=K_0`$. Derived sections of the overconvergent structure sheaf provide a functorial nonnegative complex model; the primary proper-hypercover descent stated in [§88.1](#proof-88-part-1) gives the required localization property. All schemes here are finite type, and the structure crystal is locally free of rank one. This proves [(p88.A9)](#eq-p88.A9) on the entire rigid cohomology, with no slope projection and no identification with characteristic-$`p`$ étale cohomology.



<a id="proof-88-part-3"></a>

#### 3. The actual integral models satisfy the specialization hypotheses

Fix any of the permitted local embedding pairs $`L=(e,j)`$ above the safe place. Thus $`K/\mathbb Q_p`$ is finite, $`\mathcal O_K`$ its complete DVR, $`k=\mathbb F_q`$, $`q=p^f`$, and $`K_0=W(k)[1/p]`$. The actual Model base change $`\mathcal Z=Z\times_R\mathcal O_K`$ is smooth proper. Let $`\mathcal W_0=W_I\times_R\mathcal O_K`$. It is projective of finite type. Its generic fibre $`W_K`$ is the previously checked finite étale cover of the smooth proper $`Z_K`$, and hence is smooth proper. The Model does not assert that $`\mathcal W_0`$ is flat.

Replace $`\mathcal W_0`$ by the schematic closure $`\mathcal W`$ of its generic fibre. On an affine chart its ring is the quotient by the kernel of localization at a uniformizer $`\varpi`$, so it embeds into its localization. It is therefore $`\varpi`$-torsion-free and is flat over the DVR. The generic ring is reduced, so the same embedding makes this quotient reduced. Noetherianity makes the closure a closed finite-type subscheme; projectivity and properness are preserved. Its generic fibre is unchanged. Each specified leg $`u_A:\mathcal W_0\to\mathcal Z`$ restricts to $`\mathcal W`$. The Model's fieldwise special relation also restricts along $`\mathcal W_s\to(\mathcal W_0)_s`$. Thus both $`\mathcal Z`$ and $`\mathcal W`$ satisfy Wu's proper, flat, generically smooth hypotheses. Their special fibres may be nonreduced, and $`\mathcal W_s`$ may be singular; neither defect invalidates [§2](#proof-88-part-2) or [(p88.A1)](#eq-p88.A1).

Write

<a id="eq-p88.A10"></a>

```math
V_X=H^n_{\mathrm{et}}(X_{\overline K},\mathbb Q_p),
\quad R_X=H^n_{\mathrm{rig}}(\mathcal X_s/K_0),
\quad D_X=D_{\mathrm{cris},K}(V_X),\quad X=Z,W.
\qquad\text{(p88.A10)}
```

Wu's naturality for each restricted integral leg is the exact square

<a id="eq-p88.A11"></a>

```math
s_W\,u_{A,s}^*=D_{\mathrm{cris}}(u_{A,\eta}^*)\,s_Z.
\qquad\text{(p88.A11)}
```

The maps $`s_X`$ commute with semilinear Frobenius. The target in [(p88.A11)](#eq-p88.A11) is $`D_W`$, even if $`\dim_{K_0}D_W<\dim_{\mathbb Q_p}V_W`$. This inequality is harmless below.



<a id="proof-88-part-4"></a>

#### 4. Good-reduction normalization without comparing two period constructions

For the smooth proper model $`\mathcal Z`$, its special fibre has a single smooth stratum on each disjoint component. In Wu's §3.1.2 construction all higher intersections $`Y^{(j)}`$, $`j>1`$, are empty. The complex $`W\Omega^\bullet_{Y^{(\bullet)}}`$ used for rigid cohomology is then just $`W\Omega^\bullet_{\mathcal Z_s}`$. The Hyodo–Steenbrink construction (3.5) identifies Hyodo–Kato cohomology with the same ordinary crystalline complex, with zero monodromy. Under this identification the inclusion $`\ker(\nu)\hookrightarrow WA^\bullet`$ in (3.8) is the identity: the only column is column zero. Thus

<a id="eq-p88.A12"></a>

```math
R_Z=H^n_{\mathrm{crys}}(\mathcal Z_s/W(k))[1/p]
\xrightarrow[\sim]{s_Z}D_Z
\qquad\text{(p88.A12)}
```

is the good-reduction specialization isomorphism. This uses the entire complex, rather than the projection to Witt-vector degree zero used elsewhere in Wu's slope interval $`[0,1)`$ argument.

For completeness, the semistable comparison used in that construction yields the good-reduction crystalline period isomorphism: its $`B_{\mathrm{st}}`$-linear comparison respects $`N`$; here $`N=0`$ on the Hyodo–Kato factor. Taking the kernels of $`N`$ on both sides restricts it to $`B_c`$, because $`B_{\mathrm{st}}=B_c[\ell]`$ with $`N`$ a nonzero constant multiple of differentiation in $`\ell`$, and characteristic zero gives $`\ker N=B_c`$. This gives precisely the canonical multiplication isomorphism [(p88.A2)](#eq-p88.A2) for $`V_Z`$. This is only a good-reduction assertion for $`Z`$.

Define the inverse-direction comparison

<a id="eq-p88.A13"></a>

```math
J_Z=\epsilon_{V_Z}(1\otimes s_Z):
B_c\otimes_{K_0}R_Z\xrightarrow{\sim}B_c\otimes_{\mathbb Q_p}V_Z.
\qquad\text{(p88.A13)}
```

It is $`G_K`$-equivariant and Frobenius compatible. Extend scalars to $`B`$ and use the same name for the resulting isomorphism. Put

<a id="eq-p88.A14"></a>

```math
\beta'_Z=J_Z(1\otimes\Phi_Z^f)J_Z^{-1}
\quad\text{on } B\otimes_{\mathbb Q_p}V_Z,
\qquad\text{(p88.A14)}
```

where $`\Phi_Z`$ is semilinear crystalline Frobenius and $`\Phi_Z^f`$ is $`K_0`$-linear. The following calculation identifies the required beta operator. Choose a $`K_0`$-basis $`e_j`$ of $`R_Z`$. The vectors $`d_j=J_Z(1\otimes e_j)`$ are an everywhere-fixed $`B`$-basis. For geometric Frobenius $`s\in G_K`$ and its admissible exponent $`f`$, the source semilinear expression $`((\varphi_B^f\circ s)\otimes\rho_Z(s))`$ sends $`d_j`$ to $`J_Z(1\otimes\Phi_Z^f e_j)`$. For a near-fixed vector $`\sum_j b_jd_j`$, its coefficients $`b_j`$ are near-fixed; the exact scalar-period prerequisite [the scalar-period identity](grh_smul_eq_of_fixed_near_one.md) stated in [§89](#proof-89) gives $`\varphi_B^f(s b_j)=b_j`$. Hence [(p88.A14)](#eq-p88.A14) agrees with that source expression on every potentially crystalline period. Those periods span through the $`d_j`$, proving uniqueness and

<a id="eq-p88.A15"></a>

```math
\beta'_Z=\beta_{Z,s,f}.
\qquad\text{(p88.A15)}
```

This uses the explicit scalar-period premise. The compatible comparison constructed here and the fixed period basis identify the uniquely specified linear Frobenius on the full module.



<a id="proof-88-part-5"></a>

#### 5. The Model relation on all rigid slopes

Let $`a`$ be the rank parameter. Index by its finite residue-field submodules $`A`$, and set

<a id="eq-p88.A16"></a>

```math
r_A=\dim_k A,\qquad m_A=(-1)^{r_A}q^{\binom{r_A}{2}},
\qquad b_A=a-r_A.
\qquad\text{(p88.A16)}
```

These are the integer multiplicities and exponents of the fieldwise relation proved in §79. The fieldwise relation uses $`p`$-Frobenius to exponent $`fb_A`$, namely $`q`$-Frobenius to exponent $`b_A`$. Its entries are

<a id="eq-p88.A17"></a>

```math
u_{A,s}x\circ F_{\mathrm{Spec}l,q}^{b_A}
=(F_{\mathcal Z_s,q}^{b_A}\circ u_{A,s})x
\qquad\text{(p88.A17)}
```

for each field $`l/k`$ and $`x\in\mathcal W_s(l)`$, by naturality of absolute Frobenius. Since $`q`$ acts identically on $`k`$, $`F_{\mathcal Z_s,q}`$ is a $`k`$-map. Thus [§88.2](#proof-88-part-2) applies to $`g_A=F_{\mathcal Z_s,q}^{b_A}\circ u_{A,s}`$ and gives

<a id="eq-p88.A18"></a>

```math
\boxed{\sum_A m_A\,u_{A,s}^*(\Phi_Z^f)^{b_A}=0:
R_Z\longrightarrow R_W.}
\qquad\text{(p88.A18)}
```

Here pullback by the $`q`$-power scheme Frobenius is $`\Phi_Z^f`$, under the good-reduction rigid/crystalline identification. Equation [(p88.A18)](#eq-p88.A18) holds on all slopes of $`R_Z`$. It does not use special-fibre $`p`$-adic étale cohomology. On a geometrically base-changed fibre the same map means $`F_{\mathcal Z_s,q}\times_k\mathrm{id}_{\overline k}`$, as in the integral Frobenius calculation of [§86.9](#proof-86-part-9).



<a id="proof-88-part-6"></a>

#### 6. Specialization, evaluation, and the full generic period identity

Compose [(p88.A18)](#eq-p88.A18) with $`s_W`$. Using [(p88.A11)](#eq-p88.A11) and Frobenius equivariance of $`s_Z`$ gives

<a id="eq-p88.A19"></a>

```math
\sum_A m_A\,D_{\mathrm{cris}}(u_{A,\eta}^*)\,
s_Z(\Phi_Z^f)^{b_A}=0:R_Z\longrightarrow D_W.
\qquad\text{(p88.A19)}
```

Extend scalars to $`B_c`$, and compose with $`\epsilon_{V_W}`$. Naturality of canonical multiplication, which follows directly from [(p88.A2)](#eq-p88.A2), says

<a id="eq-p88.A20"></a>

```math
\epsilon_{V_W}(1\otimes D_{\mathrm{cris}}(u_{A,\eta}^*))
=(1\otimes u_{A,\eta}^*)\epsilon_{V_Z}.
\qquad\text{(p88.A20)}
```

Consequently

<a id="eq-p88.A21"></a>

```math
\sum_A m_A(1\otimes u_{A,\eta}^*)J_Z
(1\otimes\Phi_Z^f)^{b_A}=0
\quad\text{on }B_c\otimes_{K_0}R_Z.
\qquad\text{(p88.A21)}
```

The domain comparison $`J_Z`$ is an isomorphism. Precompose by its inverse and extend scalars along $`B_c\to B`$. Using [(p88.A14)](#eq-p88.A14)–[(p88.A15)](#eq-p88.A15) yields

<a id="eq-p88.A22"></a>

```math
\boxed{\sum_A(-1)^{r_A}q^{\binom{r_A}{2}}
(1\otimes u_{A,\eta}^*)\,\beta_{Z,s,f}^{a-r_A}=0:
B\otimes V_Z\longrightarrow B\otimes V_W.}
\qquad\text{(p88.A22)}
```

Scalar extension preserves zero and the isomorphism $`J_Z`$ by extending its inverse; no flatness assertion for $`B_c\to B`$ is necessary. Equations [(p88.A19)](#eq-p88.A19)–[(p88.A22)](#eq-p88.A22) require neither $`s_W`$ nor $`\epsilon_{V_W}`$ to be injective, and never require $`V_W`$ to be crystalline. No trace on the singular special fibre is used.

Finally apply the generic normalized transfer already established for $`\pi:W_K\to Z_K`$. For a fixed rank $`j`$, the generic Hecke identity is $`\pi^*T_j=\sum_{r_A=j}u_{A,\eta}^*`$; its normalized trace makes $`1\otimes\pi^*`$ injective. Thus [(p88.A22)](#eq-p88.A22) proves on the **whole** $`B\otimes V_Z`$

<a id="eq-p88.A23"></a>

```math
\sum_{j=0}^{a}(-1)^jq^{\binom j2}
(1\otimes T_j)\beta_{Z,s,f}^{a-j}=0.
\qquad\text{(p88.A23)}
```

Apply the full coefficient-factor and eigenquotient descent proved in [§89](#proof-89): for Hecke eigenvalues $`\theta_j\in F=\overline{\mathbb Q}_p`$, the polynomial is

<a id="eq-p88.A24"></a>

```math
P(X)=\sum_{j=0}^{a}(-1)^jq^{\binom j2}\theta_jX^{a-j}.
\qquad\text{(p88.A24)}
```

It annihilates the source beta on the entire $`B\otimes_{\mathbb Z_p}U`$, with the coefficients acting on the $`F`$-representation factor as specified there. This last inference retains exactly the exposed draft prerequisites [the scalar-period identity](grh_smul_eq_of_fixed_near_one.md) (the scalar-period identity) and [the fixed-period basis theorem](grh_is_admissible_exists_basis.md) (fixed spanning periods admit a fixed basis), with the hypotheses checked in §89. No single coefficient embedding or slope-zero specialization is substituted for the full tensor module.


<a id="proof-89"></a>

### 89. Full period-module beta and eigenquotient descent

<a id="proof-89-part-1"></a>

#### 1. Comparison and the two period prerequisites

The good-reduction comparison already constructed in the preceding section will be written in the inverse direction as

```math
\Theta_Z=J_Z^{-1}:B\otimes_{\mathbb Q_p}V_Z^n\xrightarrow{\sim}B\otimes_{K_0}H^n_{\mathrm{crys}}(\mathcal Z_k/W(k))[1/p].
```

Here $`\mathcal Z=Z\times_R\mathcal O_K`$ for the arbitrary datum $`L=(e,j)`$ above a safe $`w\mid p`$, $`K=\overline{e(E)}`$, $`k=\mathbb F_{p^f}`$ and $`K_0=W(k)[1/p]`$. The comparison is Galois and Frobenius compatible. We use precisely the two existing draft period premises: a scalar fixed near identity satisfies $`\varphi_B^f(j(s)b)=b`$ for a Weil pair $`(j(s),f)`$, and fixed spanning periods admit a fixed basis. The first is the scalar-period premise, the second the admissible-basis premise. The entire-module calculation, including arbitrary coefficient directions, is as follows.

<a id="proof-89-part-3"></a>

#### 3. A full-module calculation of beta, with geometric Frobenius

Let $`\rho_Z`$ denote the $`G_K`$-representation on $`V_Z^n`$. Choose a $`K_0`$-basis $`e_1,\ldots,e_r`$ of $`D_Z^n=H^n_{\mathrm{crys}}(\mathcal Z_k/W(k))[1/p]`$ and put $`d_i=\Theta_Z^{-1}(1\otimes e_i)`$. These form a B-basis of the **entire** $`B\otimes V_Z^n`$ and are fixed by every g in $`G_K`$. Thus $`\rho_Z`$ is crystalline in the exact source spanning sense, directly from the comparison displayed at the start of §89.

Let s in $`D_A`$ be geometric Frobenius at A. Its image $`j(s)^{-1}`$ induces q-power on the algebraic residue field. Suppose also that (j(s),m) is a Weil pair. Then $`m=f`$. Indeed the two maps $`x\mapsto x^{p^m}`$ and $`x\mapsto x^{p^f}`$ agree on the infinite algebraic closure of $`\mathbb F_p`$. If $`m\ne f`$ the nonzero polynomial $`X^{p^m}-X^{p^f}`$ would have infinitely many roots. This also shows why the universally quantified admissible exponent in [the full local polynomial-annihilation predicate](../definitions/grh_poly_kills_at.md) is exactly f at this place.

$`\Phi_Z^f`$ is $`K_0`$-linear because the Witt-vector Frobenius $`\sigma`$ induced by $`x\mapsto x^p`$ on $`k`$ satisfies $`\sigma^f=1`$ on $`K_0`$. Define a B-linear map on the whole module by

<a id="eq-p89.C6"></a>

```math
\widetilde\beta_Z=
\Theta_Z^{-1}(1\otimes\Phi_Z^f)\Theta_Z.
\qquad\text{(p89.C6)}
```

The semilinear operator in the source definition is

<a id="eq-p89.C7"></a>

```math
A_{s,f}=(\varphi_B^f\circ j(s))\otimes\rho_Z(s).
\qquad\text{(p89.C7)}
```

On $`d_i`$, diagonal Galois invariance and the Frobenius compatibility of Theta give

<a id="eq-p89.C8"></a>

```math
\Theta_Z A_{s,f}(d_i)
=(\varphi_B^f\otimes\Phi_Z^f)(1\otimes e_i)
=1\otimes\Phi_Z^f(e_i).
\qquad\text{(p89.C8)}
```

For any $`d=\sum_i b_id_i`$ fixed near 1, uniqueness of the B-basis expansion and invariance of the $`d_i`$ show that each $`b_i`$ is fixed near 1. Conditional prerequisite 1 gives $`\varphi_B^f(j(s)b_i)=b_i`$. Therefore

<a id="eq-p89.C9"></a>

```math
A_{s,f}(d)=\sum_i b_i A_{s,f}(d_i)
=\widetilde\beta_Z(d).
\qquad\text{(p89.C9)}
```

Thus [(p89.C6)](#eq-p89.C6) satisfies the defining agreement on **all** potentially crystalline periods, not only the everywhere-fixed ones. Any two B-linear maps with this agreement coincide because the $`d_i`$ are themselves potentially crystalline and form a B-basis. The source's chosen operator is consequently forced to equal [(p89.C6)](#eq-p89.C6), on its entire specified tensor module:

<a id="eq-p89.C10"></a>

```math
\boxed{\beta_{Z,s,f}=\Theta_Z^{-1}(1\otimes\Phi_Z^f)\Theta_Z.}
\qquad\text{(p89.C10)}
```

This is independent of the inertia component of the chosen geometric Frobenius lift s. In particular it is $`\Phi^f`$, not $`\Phi^{-f}`$. By the definition of crystalline Frobenius, $`\Phi^f`$ is pullback by the q-power absolute scheme Frobenius of the k-scheme $`\mathcal Z_k`$; because q acts identically on k, this is a k-map. After geometric base change its meaning is $`F_{Z,q}\times\mathrm{id}`$, rather than the absolute Frobenius that also acts on the enlarged field. As a convention check, $`H^2(\mathbb P^1,\mathbb Q_p)=\mathbb Q_p(-1)`$: $`t\otimes v`$ is fixed and [(p89.C7)](#eq-p89.C7) sends it to $`q(t\otimes v)`$; the same q is the degree of $`\mathbb F_q`$ on $`P^1`$. Replacing geometric Frobenius by its inverse would give the wrong comparison pair in [(p89.C7)](#eq-p89.C7).

The argument works for every L separately. It makes no choice of a favored p-adic embedding of E and imposes no compatibility with a CM type.



<a id="proof-89-part-4"></a>

#### 4. All F-coefficient directions, not a single gamma specialization

For any crystalline $`\mathbb Q_p`$-representation V with the comparison displayed at the start of [§89](#proof-89), set $`V_F=F\otimes _{\mathbb Q_p}V`$ with action $`1\otimes\rho`$. Algebraic tensor associativity gives

<a id="eq-p89.C11"></a>

```math
B\otimes_{\mathbb Q_p}V_F
\simeq (B\otimes_{\mathbb Q_p}V)\otimes_{\mathbb Q_p}F.
\qquad\text{(p89.C11)}
```

If $`(a_\lambda)`$ is a $`\mathbb Q_p`$-basis of F, then the $`d_i\otimes a_\lambda`$ form a B-basis of this entire module, and every one of these vectors is fixed by $`G_K`$. In particular $`V_F`$ is crystalline in the exact source definition, despite being infinite dimensional as a $`\mathbb Q_p`$-space. Repeating [(p89.C8)](#eq-p89.C8)–[(p89.C9)](#eq-p89.C9) on this basis proves

<a id="eq-p89.C12"></a>

```math
\beta_{V_F,s,f}=\beta_{V,s,f}\otimes1_F.
\qquad\text{(p89.C12)}
```

Multiplication by any a in F is the operator $`1_B\otimes (a·)`$ on the representation factor and commutes with this beta. It has not been replaced by scalar multiplication by an image of a in B.

An arbitrary coefficient embedding $`\gamma :F\to \mathbb C_p`$ is immaterial to this crystalline calculation. If desired, gamma identifies F with its algebraic image in $`\mathbb C_p`$, transporting the coefficient action. It does not identify $`B\otimes _{\mathbb Q_p}F`$ with B, and testing the identity on one gamma component does not prove it on [(p89.C11)](#eq-p89.C11). The proof above includes every $`\mathbb Q_p`$-basis direction before any such specialization. This distinction also prevents an invalid use of the geometric embedding e as the coefficient embedding gamma.



<a id="proof-89-part-5"></a>

#### 5. General algebra of crystalline images and beta naturality

The assertions use the two period prerequisites stated in [§89.1](#proof-89-part-1).

Let M be a rational representation whose everywhere-fixed periods span $`B\otimes M`$. Prerequisite 2 gives a B-basis $`(d_\lambda)`$ of everywhere-fixed periods, possibly infinite. For a Weil pair (j(s),m), define a B-linear map by $`d_\lambda \mapsto A_{s,m}(d_\lambda)`$. A vector has a finite basis expansion. For a near-fixed vector its coefficients are near-fixed, so prerequisite 1 proves, exactly as in [(p89.C9)](#eq-p89.C9), agreement with $`A_{s,m}`$. Thus this map is the uniquely specified beta, and M is potentially crystalline as well. Since phi commutes with Galois, $`A_{s,m}`$ sends an everywhere-fixed period to another everywhere-fixed period. The same basis also proves that $`F\otimes _{\mathbb Q_p}M`$ is crystalline: tensor its fixed basis with any $`\mathbb Q_p`$-basis of F, as in [§4](#proof-89-part-4); a geometric comparison for M is unnecessary for this scalar-extension argument.

Let $`h:M\to N`$ be a surjective equivariant $`\mathbb Q_p`$-linear map. Tensoring with B is surjective. Its images of the fixed spanning family of $`B\otimes M`$ are fixed and span $`B\otimes N`$, so N is crystalline. This proves image/quotient preservation from the definition; it invokes no exactness of invariants. More generally, for any equivariant map h between two crystalline representations, $`1\otimes h`$ sends near-fixed periods to near-fixed periods and commutes there with $`A_{s,m}`$. Hence

<a id="eq-p89.C13"></a>

```math
(1\otimes h)\beta_M=\beta_N(1\otimes h)
\qquad\text{(p89.C13)}
```

on those periods. They span the domain, so [(p89.C13)](#eq-p89.C13) holds on its entire B tensor module. The same proof applies to $`\mathbb Q_p`$-linear maps into an F-linear representation and to multiplication by any F-coefficient. It also proves $`\beta_{s^d,dm}=\beta_{s,m}^d`$: on an everywhere-fixed basis the first operator is $`\varphi^{dm}`$ on the representation period, and iterating beta gives that same value, since $`\varphi^m`$ preserves fixed periods.



<a id="proof-89-part-6"></a>

#### 6. Exact eigenquotient and polynomial descent

Let $`V_i`$ be the finite collection of rational cohomology representations (in the application $`0\le i\le 2d`$). Assume each $`V_i`$ is crystalline. Let $`T_{i,j}`$ be equivariant rational endomorphisms. Let U be an F-vector space with an F-linear Galois action and $`\mathbb Q_p`$-linear equivariant maps $`F_i:V_i\to U`$ such that

<a id="eq-p89.C14"></a>

```math
U=\mathrm{span}_F\{F_i(x)\},\qquad
F_i(T_{i,j}x)=\theta_jF_i(x),\quad\theta_j\in F.
\qquad\text{(p89.C14)}
```

These are precisely the spanning, equivariance and eigenvalue parts of the displayed source the common eigenquotient definition, the construction just specified. Universality, semisimplicity and dimension claims are unnecessary here.

The map $`\oplus _i(F\otimes V_i)\to U`$ taking $`a\otimes x`$ to $`aF_i(x)`$ is surjective and equivariant. [§89.4](#proof-89-part-4)–[§89.5](#proof-89-part-5) therefore prove that U is crystalline, directly by images of fixed period generators. This remains true for every L because the proof applies to each local restriction.

Let J be finite, let $`m_j`$ be integers and $`d_j`$ nonnegative integers. Suppose the following **full-module** identities have already been established for every i:

<a id="eq-p89.C15"></a>

```math
\sum_{j\in J}m_j(1\otimes T_{i,j})\beta_{i,s,f}^{d_j}=0
\quad\text{on } B\otimes V_i.
\qquad\text{(p89.C15)}
```

For a in F the map $`aF_i`$ is $`\mathbb Q_p`$-linear and equivariant. By [(p89.C13)](#eq-p89.C13) its period extension intertwines $`\beta_i`$ with $`\beta_U`$. Applying it to [(p89.C15)](#eq-p89.C15), and using the eigenvalue condition [(p89.C14)](#eq-p89.C14), gives

<a id="eq-p89.C16"></a>

```math
\left(\sum_{j\in J}(1\otimes m_j\theta_j)\beta_{U,s,f}^{d_j}\right)
\bigl((1\otimes aF_i)y\bigr)=0\quad(y\in B\otimes V_i).
\qquad\text{(p89.C16)}
```

These images span $`B\otimes U`$: expand each u in U as a finite sum $`aF_i(x)`$, then expand every tensor as a finite sum of pure tensors. Thus [(p89.C16)](#eq-p89.C16) proves

<a id="eq-p89.C17"></a>

```math
\boxed{P(\beta_{U,s,f})=0,\qquad
P(X)=\sum_{j\in J}m_j\theta_jX^{d_j}\in F[X].}
\qquad\text{(p89.C17)}
```

The coefficients in [(p89.C17)](#eq-p89.C17) are exactly the coefficient-factor endomorphisms of [coefficient-factor polynomial annihilation](../definitions/grh_is_killed_by.md). Potential crystallinity, its other requirement, follows from the already proved stronger crystallinity. This is a proof on $`B\otimes _{\mathbb Z_p}U`$ itself, by rational tensor associativity, not an identity merely on $`D_{\mathrm{cris}}(U)`$ or its gamma realization.

For the Model polynomial group the individual submodules A by their rank j. The fieldwise Model coefficients are $`(-1)^j`$ $`q^{j(j-1)/2}`$, and $`d_j=a-j`$. A Hecke eigenvalue $`\theta_j`$ therefore gives exactly

<a id="eq-p89.C18"></a>

```math
P(X)=\sum_{j=0}^{a}(-1)^j q^{\binom j2}\theta_jX^{a-j}.
\qquad\text{(p89.C18)}
```

The p-Frobenius exponents are (a-j)f; the power identity in [§5](#proof-89-part-5) converts $`\beta_{s^{a-j},(a-j)f}`$ to $`\beta_{s,f}^{a-j}`$. There is no inverse or extra power of q introduced by the period or quotient calculations.



<a id="proof-90"></a>

### 90. The Hecke algebra action and safe commutativity

<a id="proof-90-part-1"></a>

#### 1. Algebra and coset coefficients

Put $`G=\mathrm{GL}_a(\mathbb A_{E,f})`$. Let $`K=K(N)`$ be the principal congruence subgroup of the integral unitary similitudes congruent to the identity modulo $`N`$. The monoid $`S`$ of unitary similitudes with integral inverse contains $`K`$. Let F be a characteristic-zero coefficient field containing $`Q_\ell`$ and put

```math
V^n=F\otimes_{\mathbb Q_\ell}H^n_{\mathrm{et}}(Z_{\overline E},\mathbb Q_\ell).
```

All constructions are simultaneous in n. For $`b=\sum_gb_g[g]`$ in the finite group algebra F[G], define its aggregated coset coefficients by

<a id="eq-p90.A1"></a>

```math
\beta_b(q)=\sum_{g:gK=q}b_g\quad(q\in G/K).
\qquad\text{(p90.A1)}
```

These sums have finite support. They are exactly the source the aggregated coset coefficient: apply b in the permutation representation F[G/K] to $`e_K`$. Write B for the subalgebra of F[G] supported in S and satisfying

<a id="eq-p90.A2"></a>

```math
\beta_b(\kappa q)=\beta_b(q)\qquad(\kappa\in K).
\qquad\text{(p90.A2)}
```

This is the actual the Hecke algebra, including its preservation of fixed vectors condition. Indeed, that condition implies [(p90.A2)](#eq-p90.A2) by applying it to the K-fixed vector $`e_K`$ in the permutation representation. Conversely, for any representation $`\pi`$ and K-fixed vector v, the equivariant linear map $`F[G/K]\to W`$ sending $`e_{gK}`$ to $`\pi(g)v`$ carries $`\beta_b`$ to $`\pi(b)v`$. Thus [(p90.A2)](#eq-p90.A2) makes $`\pi(b)v`$ K-fixed in every representation, which is precisely that universal condition. This argument uses no representation on a cohomology tower.

For clarity, B is a subalgebra even though the group-algebra elements need not themselves have K-invariant raw coefficients. On $`M=F[G/K]`$, let $`\lambda`$ be left translation. If a,b satisfy [(p90.A2)](#eq-p90.A2), $`\lambda(b)e_K`$ is K-fixed, and the universal property just proved implies $`\lambda(a)\lambda(b)e_K`$ is K-fixed. Also the support of ab is in S by monoid closure. The identity belongs to B. In raw and aggregated form the product is

<a id="eq-p90.A3"></a>

```math
(ab)_t=\sum_{gh=t}a_gb_h,\qquad
\beta_{ab}(q)=\sum_g a_g\beta_b(g^{-1}q).
\qquad\text{(p90.A3)}
```

If $`g'=g\kappa`$, [(p90.A2)](#eq-p90.A2) for b makes $`\beta_b(g'^{-1}q)=\beta_b(g^{-1}q)`$. Consequently the right side can also be aggregated over $`gK`$. This is the precise place where left invariance is needed; replacing raw group-algebra multiplication by multiplication of arbitrary chosen representatives would be unjustified.



<a id="proof-90-part-2"></a>

#### 2. Construction, descent and depth independence

Use the actual the geometric model notation $`u_{I,q}=leg(I,q)`$ and $`\pi_I=u_{I,K}`$. Its index set is the directed set of finite subsets of the specified pair set. The fields the identity-membership axiom and the eventual-translation axiom imply: for each $`g\in S`$, g belongs to s(I) for all sufficiently large I. Choose any index J and apply the latter field with that g and J; its first conclusion is exactly this eventual membership. Finite intersections of these eventual conditions are again eventual: choose the union of finitely many bounding finite sets. No assertion that s(I) itself increases with I is required.

Choose I with $`supp(b)\subset s(I)`$ and set

<a id="eq-p90.A4"></a>

```math
C_I(b)=\sum_g b_g u_{I,gK}^{*}:V^n\longrightarrow V^n(W_I).
\qquad\text{(p90.A4)}
```

Equivalently this is $`\sum_q\beta_b(q)u_{I,q}^*`$. In particular changing a raw presentation without changing $`\beta_b`$ does not change the sum. For each deck element $`\delta`$ the deck-leg compatibility supplies one $`\kappa \in K`$ valid for every $`g\in s(I)`$. Pullback and [(p90.A2)](#eq-p90.A2) give

<a id="eq-p90.A5"></a>

```math
\delta^*C_I(b)=\sum_g b_g u_{I,\kappa gK}^{*}
=\sum_q\beta_b(\kappa^{-1}q)u_{I,q}^{*}=C_I(b).
\qquad\text{(p90.A5)}
```

The last equality is an equality of finite sums after reindexing their coset support. The model defines a leg for every $`q\in G/K`$, so this manipulation does not require $`\kappa g\in s(I)`$; only the original g need satisfy that condition to invoke the deck-leg compatibility axiom.

By [(p84.O2)](#eq-p84.O2), $`\pi_I^*`$ is injective and its image is exactly the deck invariants. Hence there is a unique endomorphism $`T_b`$ with

<a id="eq-p90.A6"></a>

```math
\pi_I^*T_b=C_I(b),\qquad T_b=(\pi_I)_*C_I(b),
\qquad\text{(p90.A6)}
```

where $`(\pi_I)_*`$ is the normalized trace, not the unnormalized trace. Division by the degree is allowed over $`Q_\ell`$ even when ell divides that degree.

To prove independence, take two indices I,J containing the raw support in their respective s-sets. Apply the eventual-translation axiom with $`g=1`$ to each of I,J. At a common sufficiently large H there are morphisms $`f_I:W_H\to W_I`$ and $`f_J:W_H\to W_J`$ satisfying

<a id="eq-p90.A7"></a>

```math
f_Iu_{I,q}=u_{H,q}\quad(q\in s(I)),\qquad
f_Ju_{J,q}=u_{H,q}\quad(q\in s(J)).
\qquad\text{(p90.A7)}
```

Here and below juxtaposition of geometric maps means first the map on the left, as in the source's composition in diagram order. Since 1 belongs to both s-sets, $`f_I\pi_I=f_J\pi_J=\pi_H`$. Pulling [(p90.A6)](#eq-p90.A6) back gives $`\pi_H^*T_b=C_H(b)`$ from either choice, and injectivity of $`\pi_H^*`$ proves equality. If desired choose H also with $`supp(b)\subset s(H)`$; eventual membership permits this independently. This proof needs neither canonical transition maps nor compatibility between independently chosen transition maps, nor a divisibility relation between the auxiliary integers defining the covers.

Taking a common index proves F-linearity in b. Moreover $`\beta_1=e_K`$, $`C_I(1)=\pi_I^*`$, and so $`T_1=1`$. If $`\beta_b=0`$ then $`T_b=0`$. Thus the action factors through the coset-coefficient quotient of B, even though B was defined in a finite group algebra. All maps in [(p90.A6)](#eq-p90.A6) are Galois equivariant: the legs and $`\pi_I`$ are E-defined, and equivariance of $`T_b`$ follows by applying the injective $`\pi_I^*`$ to the desired equality. After extending coefficient fields the same construction is the scalar extension of this one, again by [(p90.A6)](#eq-p90.A6) and injectivity.



<a id="proof-90-part-3"></a>

#### 3. Multiplication and ordered words

Let $`a,b\in B`$. Choose I with $`supp(a)\subset s(I)`$, J with $`supp(b)\subset s(J)`$. Choose one common sufficiently deep H subject to the following finite list of eventual requirements:

* the $`g=1`$ translation to I exists;
* for every $`g\in supp(a)`$, a g-translation $`f_g:W_H\to W_J`$ exists;
* every element of supp(a), every product gh with $`g\in supp(a)`$, $`h\in supp(b)`$, and every element of supp(ab) belongs to s(H).

The final requirement follows from monoid closure and eventual membership; it also avoids assuming that the eventual-translation axiom explicitly asserts $`gq\in s(H)`$. Each $`f_g`$ has

<a id="eq-p90.A8"></a>

```math
f_gu_{J,hK}=u_{H,ghK}\quad(h\in s(J)),\qquad
f_g\pi_J=u_{H,gK},
\qquad\text{(p90.A8)}
```

the second identity using the identity-membership axiom at $`J`$. Let $`f_1^I`$ be the $`g=1`$ translation to I. It has $`f_1^I\pi_I=\pi_H`$ and $`f_1^Iu_{I,gK}=u_{H,gK}`$ for every $`g\in supp(a)`$. Pullback, [(p90.A6)](#eq-p90.A6), and [(p90.A8)](#eq-p90.A8) now give the full calculation

<a id="eq-p90.A9"></a>

```math
\begin{aligned}
\pi_H^*T_aT_b
&=(f_1^I)^*\pi_I^*T_aT_b\\
&=\sum_g a_g u_{H,gK}^*T_b\\
&=\sum_g a_g f_g^*\pi_J^*T_b\\
&=\sum_{g,h}a_gb_h u_{H,ghK}^*\\
&=C_H(ab)=\pi_H^*T_{ab}.
\end{aligned}
\qquad\text{(p90.A9)}
```

All sums are finite. This proves, by injectivity,

<a id="eq-p90.A10"></a>

```math
T_aT_b=T_{ab}.
\qquad\text{(p90.A10)}
```

There is no opposite-algebra error: the transition translates a leg h to gh; contravariant pullback in [(p90.A8)](#eq-p90.A8) produces exactly the fourth line of [(p90.A9)](#eq-p90.A9). Consequently $`b\mapsto T_b`$ is a unital F-algebra homomorphism $`B\to \mathrm{End} _F(V^n)`$. Iteration proves every ordered finite-word identity, including the empty word. If $`C=\sum_Lc_L\tau_{s_1}\cdots\tau_{s_m}`$, then $`T_C=\sum_Lc_LT_{\tau_{s_1}}\cdots T_{\tau_{s_m}}`$, and for any b the deep-level pullback of $`T_bT_C`$ is the coset sum for $`b\,C`$. One simply chooses the single sufficiently deep cover for the finite raw support of $`b\,C`$. Precomposing the input by $`m_{2\alpha }^*`$ replaces each leg pullback $`u^*`$ by $`(m_{2\alpha }\circ u)^*`$, exactly as needed in [§84.6](#proof-84-part-6); no commutation between $`m_{2\alpha }^*`$ and $`T_b`$ is asserted or needed.



<a id="proof-90-part-4"></a>

#### 4. Identification and algebra membership of the actual safe sums

We spell out the positive integral similitude semigroup and its safe coset representatives. Put

```math
j_w(g)=(g^{-\mathsf T}\text{ at }w,\ \bar g\text{ at }\bar w,\ 1\text{ elsewhere}),\quad
c_w=s(\upsilon_w),\quad
g_A=(b_A)^{\mathsf T},\quad r=\dim_{k_w}A.
```

Then the actual individual element and sum are

<a id="eq-p90.A11"></a>

```math
H_{w,A}=c_w^{-r}j_w(g_A),\qquad
\tau_{w,r}=\sum_{\dim A=r}[H_{w,A}].
\qquad\text{(p90.A11)}
```

Here $`j_w(g)`$ has component $`g^{-\mathsf T}`$ at w, component $`\bar g`$ at $`\bar w`$, and identity elsewhere. This is different from the direct split embedding used in [commutativity of split-place spherical Hecke operators](grh_hecke_split_comm.md). The factors $`c_w`$ are central in the entire ambient G. They need not individually belong to S, so no separate cohomological $`T_{c_w^{-r}}`$ is used.

We spell out why the basic matrices give the required right cosets, by an explicit elementary-divisor calculation. Write $`U_w=\mathrm{GL} _a(\mathcal O_w)`$, choose a uniformizer $`\pi`$, and let $`D_{w,r}`$ be the minuscule double coset with integral g, integral $`\pi g^{-1}`$, and determinant valuation r. A matrix in it has elementary divisors only 1 and $`\pi`$. Its reduction kernel has dimension r. Conversely, for each r-subspace $`A\subset k_w^a`$ choose a basis lifting a basis adapted to A and use the diagonal matrix with $`\pi`$ on those r coordinates; conjugating by that integral basis change gives a matrix with reduction kernel A. For b in $`D_{w,r}`$, the preimage of that kernel in $`\mathcal O_w^a`$ is $`\pi b^{-1}\mathcal O_w^a`$. Thus two such b have the same reduction kernel exactly when $`b_1b_2^{-1}\in U_w`$, that is, when they have the same left $`U_w`$-coset. Transposing converts these left cosets to right cosets, and preserves $`D_{w,r}`$. Therefore the actual choices $`g_A=b_A^T`$ give exactly one representative of every right $`U_w`$-coset in $`D_{w,r}`$. The quotient is finite because the residue field has finitely many subspaces. If $`r>a`$ the sum is empty, and $`r=0`$ gives the single coset $`U_w`$. This argument follows the specifications of the defining choice of $`b_A`$, not a declaration claiming a Hecke identity.

Each $`H_{w,A}`$ belongs to S. The element $`j_w(g_A)`$ is unitary. The scalar $`c_w`$ is a similitude because its squared norm is a finite rational idele; such an idele is a positive rational number times a profinite unit, which gives exactly the scalar-frame condition defining GU. For inverse integrality, let y be the prime of $`K_0`$ below w and $`f_w`$ the residue degree of $`E_w/(K_0)_y`$. The local norm of a uniformizer has valuation $`f_w>0`$ at y and zero at every other prime of $`K_0`$. Hence $`c_w`$ has nonnegative valuations, supported at primes over $`\bar y`$, and at $`\bar w`$ its valuation is $`e_wf_w\ge1`$. The inverse of $`j_w(g_A)`$ is integral at w, and its only possible denominator is a single uniformizer at $`\bar w`$, because $`\pi g_A^{-1}`$ is integral. If $`r>0`$, $`c_w^r`$ clears this denominator at $`\bar w`$ and introduces no denominator elsewhere. If $`r=0`$, $`g_A`$ is already integral invertible and $`c_w^r=1`$. Thus

```math
H_{w,A}^{-1}=j_w(g_A)^{-1}c_w^r
```

has integral entries at every finite place, so the unitary similitude $`H_{w,A}`$ lies in $`S`$.

Safety gives $`N\notin w`$ and $`N\notin\bar w`$, the second because $`\bar w`$ lies over $`\bar y`$. Consequently the level condition is vacuous on the pair $`\{w,\bar w\}`$; it follows directly from the principal-level definition that

<a id="eq-p90.A12"></a>

```math
j_w(U_w)\subset K,\qquad j_w(\mathrm{GL} _a(E_w))\cap K=j_w(U_w).
\qquad\text{(p90.A12)}
```

The reverse inclusion in the second identity follows by evaluating the integral invertible matrix at w; inverse transpose preserves $`U_w`$. No full-level hypothesis away from this pair is used.

For completeness the raw sum in [(p90.A11)](#eq-p90.A11) satisfies [(p90.A2)](#eq-p90.A2), even though K may be smaller than the full integral level at other primes. For $`\kappa \in K`$, its components are integral invertible, and $`\kappa`$ is a similitude, so $`\kappa^*\kappa`$ is scalar. Evaluation at $`w`$ and $`\bar w`$ then gives

<a id="eq-p90.A13"></a>

```math
\kappa j_w(g)\kappa^{-1}=j_w(tgt^{-1}),\qquad
t=\kappa_w^{-\mathsf T}\in U_w.
\qquad\text{(p90.A13)}
```

The scalar similitude factor cancels in conjugation at the conjugate component. Since $`c_w`$ is central and $`\kappa e_K=e_K`$, applying $`\kappa`$ to $`\tau_{w,r}e_K`$ replaces $`g_A`$ by $`tg_At^{-1}`$. These matrices permute the right $`U_w`$-cosets of $`D_{w,r}`$. Replacing a representative on the right by an element of $`U_w`$ does not change its action on $`e_K`$ by [(p90.A12)](#eq-p90.A12). Therefore $`\kappa \tau_{w,r}e_K=\tau_{w,r}e_K`$, proving [(p90.A2)](#eq-p90.A2). Together with the support calculation, $`\tau_{w,r}\in B`$. This also proves $`T_{\tau_{w,0}}=1`$ and $`T_{\tau_{w,r}}=0`$ for $`r>a`$, regardless of the particular chosen representative of the index-zero coset.



<a id="proof-90-part-5"></a>

#### 5. Spherical realization on a permutation module

Work first over Q with $`M=Q[G/K]`$ and left translation $`\lambda`$. This representation exists independently of the geometric tower, and so using it is not a claim of a global tower representation. For a split place w put $`C_w=j_w(U_w)`$. The subspace $`M^{C_w}`$ admits the ordinary local spherical action

<a id="eq-p90.A14"></a>

```math
A_{w,f}v=\sum_{gU_w}f(g)\lambda(j_w(g))v,
\quad v\in M^{C_w},
\qquad\text{(p90.A14)}
```

for compactly supported $`U_w`$-biinvariant functions f. The sum is finite because the right $`U_w`$-cosets are open in a compact support. It is independent of representatives by $`C_w`$-invariance, and left $`U_w`$-invariance of f shows its value is again $`C_w`$-fixed. With $`vol(U_w)=1`$, the convolution integral is the finite right-coset sum

<a id="eq-p90.A15"></a>

```math
(f*f')(t)=\sum_{gU_w}f(g)f'(g^{-1}t).
\qquad\text{(p90.A15)}
```

Expanding two sums and collecting $`t=g`$ h proves $`A_{w,f}A_{w,f'}=A_{w,f*f'}`$. Equivalently choose one right-coset representative g for the outer sum; for each fixed g the representatives gh run once over $`G_w/U_w`$ as h does. Formula [(p90.A15)](#eq-p90.A15) supplies the aggregated coefficient. Thus this is a unital algebra action, without any appeal to continuity of $`\lambda`$. The characteristic function of $`U_w`$ acts as the identity on invariants.

For $`f_{w,r}=1_{D_{w,r}}`$, [§4](#proof-90-part-4) gives, on $`M^{C_w}`$,

<a id="eq-p90.A16"></a>

```math
\lambda(\tau_{w,r})
=\lambda(c_w^{-r})A_{w,f_{w,r}}.
\qquad\text{(p90.A16)}
```

Central translation preserves this invariant subspace and commutes with every local action. Both sides of [(p90.A16)](#eq-p90.A16) are used on this subspace only. In particular $`e_K`$ belongs to it by [(p90.A12)](#eq-p90.A12). This is the justified ambient use of the central normalization; [(p90.A16)](#eq-p90.A16) asserts no factorization into individually defined geometric operators.



<a id="proof-90-part-6"></a>

#### 6. Commutativity, including equal and conjugate places

The exact inspected statement of the existing draft [Commutativity of split-place Hecke operators on spherical vectors](grh_hecke_split_comm.md) concerns a representation of the unitary $`G_f`$ and uses the direct split embedding; it does not directly apply to $`V^n`$, to the present $`j_w`$, or to the central factors in [(p90.A11)](#eq-p90.A11). We do not invoke it for that purpose.

The exact statement of the existing draft [Commutativity of the spherical Hecke algebra](../library/satake_spherical_functions/assets/lib_spherical_hecke_algebra_commutative.md) is applicable to the local algebra in [(p90.A14)](#eq-p90.A14): for $`\mathrm{GL} _a(L)`$ over a nonarchimedean local field L, the complex algebra of compactly supported $`\mathrm{GL} _a(\mathcal O_L)`$-biinvariant functions is commutative for convolution normalized by $`vol(\mathrm{GL} _a(\mathcal O_L))=1`$. Its hypothesis $`a\ge 1`$ holds in the application. For $`a=0`$ the group is trivial and the same conclusion is elementary. We prove the commutativity assertion by transposition.

Let $`U=\mathrm{GL} _a(\mathcal O_L)`$. Row and column elimination over the DVR gives $`\mathrm{GL}_a(L)=\bigcup_\lambda U\mathrm{diag}(\pi^{\lambda_1},\ldots,\pi^{\lambda_a})U`$, allowing integer exponents after multiplying a matrix by a power of $`\pi`$. One elimination step chooses an entry of minimal valuation, moves it to the first position, uses its divisibility of every entry to clear its row and column by integral elementary operations, then repeats on the smaller block. Rescaling diagonal units gives the stated form. Transposition fixes each such double coset: if $`x=k_1`$ d $`k_2`$ then $`x^T=k_2^T`$ d $`k_1^T`$ with both new factors in U. Therefore every U-biinvariant function f satisfies $`f^t=f`$, where $`f^t(x)=f(x^T)`$.

Take additive Haar measure $`dM`$ on the $`a^{2}`$ matrix entries. On $`\mathrm{GL} _a(L)`$, the measure $`dg=dM/|\det M|^a`$ is left and right invariant: multiplication on either side by h has additive Jacobian $`|\det h|^a`$, canceled by the determinant denominator. It is also transpose invariant, since transposition permutes the entries and preserves the determinant. Normalize it by $`vol(U)=1`$. This bi-invariant measure is invariant under inversion as well: inversion takes left Haar measure to right Haar measure, and its normalization on the inversion-stable set U is unchanged. Thus the change of variable $`z=x(y^{-1})^T`$ in the convolution integral is measure preserving and gives

<a id="eq-p90.A21"></a>

```math
(f*f')^t(x)=\int f(y)f'(y^{-1}x^T)\,dy
=\int (f')^t(z)f^t(z^{-1}x)\,dz
=((f')^t*f^t)(x).
\qquad\text{(p90.A21)}
```

Convolution is again compactly supported and U-biinvariant, hence fixed by t. Applying this observation to the left side of [(p90.A21)](#eq-p90.A21), and $`f^t=f`$, $`(f')^t=f'`$ to its right side, proves $`f*f'=f'*f`$. This reproves the precise local input instead of using the draft theorem as a premise.

This complex-coefficient calculation implies the needed rational-coefficient one: characteristic functions of double cosets form a basis, and [(p90.A15)](#eq-p90.A15) makes every structure coefficient an integer. Equality of the two products over C is therefore equality of those integer coefficients. It survives extension to Q, F, and the transported coefficient embeddings used in the ordinary seed. We make no unproved assertion that the exact existing library statement itself was formulated for arbitrary coefficient rings.

If $`u=w`$, both local factors in [(p90.A16)](#eq-p90.A16) act on $`M^{C_w}`$ through the same commutative spherical algebra. The central factors commute. Their products therefore commute on $`e_K`$.

If $`u=\bar w`$, identify $`E_u`$ with $`E_w`$ by field conjugation. Directly from the components of j,

<a id="eq-p90.A17"></a>

```math
j_u(h)=j_w(\theta(h)),\qquad
\theta(h)=(\bar h)^{-\mathsf T}.
\qquad\text{(p90.A17)}
```

This is a group isomorphism taking $`U_u`$ to $`U_w`$, so $`C_u=C_w`$. It transports any compactly supported $`U_u`$-biinvariant function to a function in the same spherical algebra at w; the normalized Haar measure is preserved because the compact subgroup has volume one on both sides. The transported basic double coset can have negative elementary divisors. The local proof applies to every compact double coset, so it still commutes with $`f_{w,r}`$. Together with the central factors, this proves commutation on $`e_K`$ also in this case. It is unnecessary and in general inaccurate to identify the transported operator with a positive basic operator of the same index without a central correction.

Finally, if the unordered pairs $`\{w,\bar w\}`$ and $`\{u,\bar u\}`$ are disjoint, the embeddings $`j_w`$ and $`j_u`$ have disjoint component support, so their images commute term by term in G. All c-factors are central, giving commutation of the two raw finite sums in this case. Distinct unordered conjugate pairs exhaust the remaining case.

For every pair of safe split places and every $`r,s\ge 0`$ we have consequently proved

<a id="eq-p90.A18"></a>

```math
(\lambda(\tau_{w,r})\lambda(\tau_{u,s})
-\lambda(\tau_{u,s})\lambda(\tau_{w,r}))e_K=0.
\qquad\text{(p90.A18)}
```

The index ranges above a give the zero operator and are included. Since $`\lambda(b)e_K=\beta_b`$, [(p90.A18)](#eq-p90.A18) states precisely

<a id="eq-p90.A19"></a>

```math
\beta_{\tau_{w,r}\tau_{u,s}-\tau_{u,s}\tau_{w,r}}=0.
\qquad\text{(p90.A19)}
```

Both products lie in B by [§90.4](#proof-90-part-4). Apply [§2](#proof-90-part-2)–3, first the vanishing criterion $`\beta_b=0`$ and then multiplication, to conclude

<a id="eq-p90.A20"></a>

```math
T_{\tau_{w,r}}T_{\tau_{u,s}}
=T_{\tau_{u,s}}T_{\tau_{w,r}}
\quad\text{on every }V^n.
\qquad\text{(p90.A20)}
```

No equality of the corresponding raw group-algebra products is needed for equal or conjugate pairs, and no unitary representation on $`V^n`$ was assumed.


<a id="proof-91"></a>

### 91. A noncircular algebraic-character twist for the seed

<a id="proof-91-part-1"></a>

#### 1. Exact conditional inputs and conventions

Put $`p=\ell`$, $`F=\overline{\mathbb Q}_p`$, and $`B=B_{\mathrm{max}}`$, the ring called $`B_{\max}`$ by the source. The following existing draft statements supply the conditional inputs:

* [the avatar local-Artin formula](grh_avatar_local_artin.md): the avatar evaluated on a local Artin class is iota of the finite character when the local infinity types vanish (or the place is away from p).
* [local Artin representatives for inertia and Frobenius](grh_exists_local_artin_eq.md): an inertia class is represented by a local unit; a geometric Frobenius class is represented by a local uniformizer. Its $`n=0`$ and $`n=1`$ cases give precisely these assertions with the source's Artin normalization.
* [the scalar-period identity](grh_smul_eq_of_fixed_near_one.md): for $`B=B_{\mathrm{max}}`$ and a Weil pair (j(s),k), $`\varphi^k`$ j(s) fixes every scalar in B fixed near the identity.
* [Tate vanishing for nonzero twists](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md): for every finite extension $`K/\mathbb Q_p`$, $`\mathbb C_p^{G_K}=K`$ and $`\mathbb C_p(r)^{G_K}=0`$ for nonzero integer r.
* [the cyclotomic period identities](../library/colmez_theorie_iwasawa_representations/assets/lib_t_frobenius_galois_amax.md): the element t has $`g(t)=\chi(g)t`$ and $`\varphi(t)=pt`$ in $`A_{\mathrm{max}}`$, hence in B.
* [the local-clause twist theorem](grh_local_clauses_twist.md), whose exact four clauses include goodness, the shift of every permitted jump, and polynomial transfer $`Q(cX)`$ to $`Q`$.
* [avatar values at most Frobenius data](grh_eventually_avatar_frob.md): the avatar of any algebraic Hecke character agrees with its finite uniformizer value at most geometric Frobenius data.

Continuity of the avatar is part of [the continuous avatar construction](../definitions/grh_avatar.md); it is not a local-global compatibility assertion. The source's local-place and linear-Frobenius definitions are used literally. The equivariant inclusions $`W(\overline{\mathbb F}_p )\to A_{\mathrm{inf}}\to A_{\mathrm{max}}\to B`$ follow from the Witt construction and [the integral-period ring inclusions](../library/colmez_theorie_iwasawa_representations/assets/lib_amax_bmax_inclusions.md). In particular the unramified periods below are built **directly in $`A_{\max}`$**. No identification of Fontaine's $`B_{\mathrm{cris}}`$ with $`B_{\mathrm{max}}`$, no $`B_{\mathrm{cris}}`$ invariant-ring theorem applied to $`B_{\mathrm{max}}`$, and no external unlocated character-compatibility theorem is required. The generic unramified-period theorem [potentially unramified crystallinity](../library/fontaine_padic_galois_representations/assets/lib_potentially_unramified_crystalline.md) is unnecessary.



<a id="proof-91-part-2"></a>

#### 2. A direct unramified-character calculation on the entire B tensor module

Let $`K/\mathbb Q_p`$ be finite, with residue field $`\mathbb F_q`$, $`q=p^f`$. Let $`\delta :G_K\to F^\times`$ be continuous and unramified. Write $`a=\delta (s)`$ for a geometric Frobenius s. Compactness makes $`|a|=1`$: the image of the compact group $`G_K`$ under the norm is a compact subgroup of the positive real numbers and is therefore trivial. Put $`L=\mathbb Q_p(a)`$. Since the unramified quotient is procyclic and integer powers of s are dense, $`\delta (G_K)`$ lies in $`L^\times`$: powers of a lie there and L is complete, hence closed in F. Thus a is a unit of $`\mathcal O_L`$. Choose a $`\mathbb Z_p`$-basis of $`\mathcal O_L`$ and let A in $`\mathrm{GL} _r(\mathbb Z_p)`$ be multiplication by a, $`r=[L:\mathbb Q_p]`$.

We first construct

<a id="eq-p91.T1"></a>

```math
U\in\mathrm{GL}_r(W(\overline{\mathbb F}_p)),\qquad
\varphi^f(U)=A U. \qquad\text{(p91.T1)}
```

Here is a proof, including the mod-p step, so no Lang theorem is an extra premise. Let h be the finite order of the reduction Abar in $`\mathrm{GL} _r(\mathbb F_p)`$, let $`k'=F_{q^h}`$, and let $`\sigma (x)=x^q`$ on k'. For v in $`(k')^r`$ put

```math
T(v)=\sum_{j=0}^{h-1}\overline A^{-j}\sigma^j(v).
```

$`\bar A ^h=1`$ and $`\sigma ^h=1`$ give $`\sigma(T(v))=\bar A T(v)`$. The vectors T(v) span $`(k')^r`$ over k'. Otherwise a nonzero row lambda annihilates all of them. Taking v with only its t-th coordinate varying gives a polynomial identity

```math
\sum_{j=0}^{h-1}(\lambda\overline A^{-j})_t x^{q^j}=0
\quad(x\in k').
```

Its degree is at most $`q^{h-1}<|k'|`$, so every coefficient is zero; the $`j=0`$ coefficients force $`\lambda=0`$. Select r independent T(v)'s as columns of Ubar. This proves $`\sigma(\bar U)=\bar A\bar U`$ with Ubar invertible.

Lift Ubar to a Witt matrix $`U_1`$. If $`U_n`$ solves [(p91.T1)](#eq-p91.T1) modulo $`p^n`$, the correction $`U_n+p^nV`$ solves it modulo $`p^{n+1}`$ exactly when

```math
\varphi^f(\overline V)-\overline A\,\overline V=-\overline E_n,
\qquad E_n=p^{-n}(\varphi^f(U_n)-A U_n).
```

Writing $`\bar V=\bar UY`$ reduces this to an entrywise equation $`Y^{(q)}-Y=C`$. Each equation $`x^q-x=c`$ is solvable in Fpbar. Choose such corrections successively; Witt completeness gives U, and its determinant is a unit because Ubar is invertible.

Take the representation on the underlying $`\mathbb Q_p`$-space L, with its chosen basis. The columns $`d_1,...,d_r`$ of U, interpreted in $`B\otimes _{\mathbb Q_p}L`$, form a B-basis. Inertia fixes Witt vectors of Fpbar. Geometric Frobenius acts on them as $`\varphi^{-f}`$, and on L as A; hence [(p91.T1)](#eq-p91.T1) says precisely that s fixes every $`d_i`$ under the diagonal action. Continuity and density in $`G_K/I_K`$ extend this to all of $`G_K`$. These periods prove crystallinity in the exact source spanning sense.

Moreover, on these columns the source's semilinear operator is

<a id="eq-p91.T2"></a>

```math
(\varphi^f j(s)\otimes\delta(s))(d_i)=\varphi^f(d_i)
=(1\otimes a)d_i. \qquad\text{(p91.T2)}
```

This calculation holds for every geometric lift s, since inertia fixes U. It remains to identify the source's chosen beta on all potentially crystalline periods. Define the B-linear operator $`\widetilde\beta=1\otimes (a·)`$. If $`d=\sum_i b_id_i`$ is fixed near 1, invariance of $`d_i`$ and uniqueness of the basis expansion make every $`b_i`$ fixed near 1. The exact input [the scalar-period identity](grh_smul_eq_of_fixed_near_one.md) gives $`\varphi^f(j(s)b_i)=b_i`$, and [(p91.T2)](#eq-p91.T2) consequently gives

```math
(\varphi^f j(s)\otimes\delta(s))(d)=\widetilde\beta(d).
```

Thus $`\widetilde\beta`$ satisfies the defining agreement on **every** near-fixed period. Any two B-linear operators satisfying it agree on the invariant basis $`d_i`$, so the chosen source operator is forced to be

<a id="eq-p91.T3"></a>

```math
\beta_{\delta,s,f}=1\otimes(a\cdot). \qquad\text{(p91.T3)}
```

For the source representation on F rather than L, choose an L-basis $`(c_\lambda)`$ of F. Its underlying $`\mathbb Q_p`$ representation is the algebraic direct sum of the stable copies L $`c_\lambda`$. The $`d_i`$ $`c_\lambda`$ form a B-basis of $`B\otimes _{\mathbb Q_p}F`$. Repeat the preceding finite-expansion argument on this basis. This proves both crystallinity and [(p91.T3)](#eq-p91.T3) on the **entire** $`B\otimes _{\mathbb Z_p}F`$, using the canonical equality with $`B\otimes _{\mathbb Q_p}F`$ after inverting p. Multiplication by a acts in the representation factor, not by embedding a into B.

For the Hodge jump, fix any coefficient embedding $`\gamma :F\to \mathbb C_p`$. For a sufficiently small open subgroup H of $`G_K`$, all embeddings of L have values fixed by H. Apply gamma to the representation-factor L in the period matrix U and use the canonical Witt map to $`\mathbb C_p`$. The resulting invertible matrix trivializes the underlying unramified representation over $`\mathbb C_p`$. Projecting the decomposition $`\mathbb C_p\otimes _{\mathbb Q_p}L=\prod _{\eta :L\to \mathbb C_p}\mathbb C_p`$ onto $`\eta =\gamma |L`$ gives an invariant vector with a nonzero coordinate $`v_\gamma`$. Invariance of the original columns gives $`g(v_\gamma)=\gamma(\delta (g))^{-1}v_\gamma`$ on H. Its reciprocal $`z_\gamma=v_\gamma^{-1}`$ is therefore a nonzero scalar period with

```math
g(z_\gamma)=\gamma(\delta(g))z_\gamma\quad(g\in H).
```

A gamma-semilinear map on the one-dimensional F-space is determined by $`b=f(1)`$. The jump-u equation is $`\gamma(\delta (g))b=\chi(g)^{-u}g(b)`$ near 1. Division by $`z_\gamma`$ makes $`b/z_\gamma`$ satisfy $`g(b/z_\gamma)=\chi(g)^u`$ $`b/z_\gamma`$ near 1. For $`u=0`$, the union of these fixed fields over open subgroups is gamma(F); for $`u\ne 0`$ the union is zero, by the stated Tate theorem applied to each finite fixed field. Hence the jump is exactly 1 at 0 and 0 elsewhere, for every gamma. This also explicitly handles the near-identity convention in the source definition.



<a id="proof-91-part-3"></a>

#### 3. Norm normalization of a character of locally constant type

Let $`\omega_E=(\omega_f,n)`$ be an algebraic Hecke character of E. Fix an integer d (in the seed $`d=\mu \ge 0`$). Let $`N_d`$ be the norm character whose finite component is $`|·|_{A_E,f}^d`$, whose infinity type is d at every embedding, and whose value at a local uniformizer is $`q_w^{-d}`$. On a principal idele x, the product formula gives $`N_d(x_f)=\prod _\tau`$ $`\tau(x)^{-d}`$; thus it is an algebraic character with the asserted type. Its finite kernel is open because local units have norm one.

Put

<a id="eq-p91.T4"></a>

```math
\theta=\omega_E/N_d,\qquad
\nu=\chi_{\mathrm{cyc}}^d\,\mathrm{av}(\theta),\qquad
r'(g)=\nu(g)r(g). \qquad\text{(p91.T4)}
```

The character nu and r' are continuous when r is. At a finite place w assume $`\omega_f`$ is unramified and $`n_\tau=d`$ for every tau whose induced p-adic place is w. This type condition is vacuous away from p. Then theta is unramified at w, has local type zero at p, and, writing $`c_w=\omega_f([\pi_w]_w)`$,

<a id="eq-p91.T5"></a>

```math
\theta_f([\pi_w]_w)=q_w^d c_w. \qquad\text{(p91.T5)}
```

Let A be **any** valuation above w. Every inertia class is represented by a local unit, by the $`n=0`$ local-Artin statement. The exact local-avatar formula and unramifiedness of theta therefore give $`\mathrm{av} (\theta)|I_A=1`$. For any geometric Frobenius s, the $`n=1`$ local-Artin statement gives

<a id="eq-p91.T6"></a>

```math
\mathrm{av}(\theta)(s)=\iota_p(q_w^d c_w). \qquad\text{(p91.T6)}
```

If w is away from p, cyclotomic is unramified and $`\chi_{\mathrm{cyc}}(s)=q_w^{-1}`$; hence nu is unramified and $`\nu(s)=\iota _p(c_w)`$. There are no $`\mathrm{Emb} _p(A)`$ in this case, since an inducing embedding would force w above p.

If w divides p, take an arbitrary $`L_{\mathrm{place}}=(e,j)`$ in $`\mathrm{Emb} _p(A)`$ and K the closure of e(E). The place definition identifies $`j(D_A)=G_K`$. The residue field has $`q_w=p^f`$. The preceding section applies to $`\delta =\mathrm{av} (\theta)|D_A`$, and [(p91.T6)](#eq-p91.T6) says its beta is multiplication by $`\iota_p(q_w^dc_w)`$. The cyclotomic power has invariant period $`t^{-d}`$; its beta on a geometric Frobenius Weil pair is $`p^{-fd}=q_w^{-d}`$. Tensor the explicit invariant bases with this period. On every coefficient direction the resulting basis is invariant, and the near-fixed coefficient argument of [§2](#proof-91-part-2) identifies the actual source beta, giving

<a id="eq-p91.T7"></a>

```math
\beta_{\nu,s,f}=1\otimes\iota_p(c_w). \qquad\text{(p91.T7)}
```

Its Hodge jump is -d in the source convention. Indeed the jump equation for nu compared with that for delta replaces u by u+d; the latter has only its jump 0. This avoids any ambiguity about the two usual signs for Hodge–Tate weights.

Every exponent k permitted by the source polynomial definition is f. Its residue action and that of $`s^{-1}`$ are respectively $`x\mapsto x^{p^k}`$ and $`x\mapsto x^{p^f}`$ on the infinite algebraic residue field. Equality forces $`k=f`$, since otherwise a nonzero polynomial $`X^{p^k}-X^{p^f}`$ has infinitely many roots. Thus [(p91.T7)](#eq-p91.T7) checks **all** permitted beta operators. For any permitted $`\tau=\iota_p^{-1}\gamma^{-1}e|_E`$, the valuation is unchanged by $`\gamma^{-1}`$, so $`inducedPrime(\tau)=w`$ and $`n_\tau=d`$. Consequently the jump just calculated is $`-n_\tau`$ for every tau that enters the source quantifiers. This is not a claim about a favored embedding only.

We have proved: nu is good at A; its jump family is $`\tau \mapsto {-n_\tau }`$ on all permitted tau; and $`X-\iota _p(c_w)`$ kills nu at (A,s), for every geometric s and every valuation above w. At p its polynomial evaluation is zero on the full $`B\otimes F`$; away from p its ordinary evaluation is zero. All conclusions hold separately for every $`L_{\mathrm{place}}`$ and gamma.



<a id="proof-91-part-4"></a>

#### 4. Exact Hecke normalization and local transfer

For arbitrary q, a and eigenvalues $`t_j`$, put

```math
Q(X)=\sum_{j=0}^{a}(-1)^j q^{\binom j2}t_jX^{a-j},\quad
Q^{\rm tw}(X)=\sum_{j=0}^{a}(-1)^j q^{\binom j2}t_jc_w^{-j}X^{a-j}.
```

The exact identity, with no monicity or degree assumption, is

<a id="eq-p91.T8"></a>

```math
Q(c_wX)=c_w^a Q^{\rm tw}(X). \qquad\text{(p91.T8)}
```

After mapping coefficients by $`\iota _p`$ the same identity holds. Since $`c_w`$ is nonzero, annihilation by $`Q^{\mathrm{tw}}`$ implies annihilation by $`Q(\iota _p(c_w)X)`$. Apply the existing exact [the local-clause twist theorem](grh_local_clauses_twist.md) with the rank-one character nu just proved good. It carries a spherical local clause for $`r`$ with $`Q^{\mathrm{tw}}`$ to one for $`r'`$ with $`Q`$, shifts every multiset J(tau) by $`-n_\tau`$, and preserves the same multiplicity relation R. This gives the required global twist with all the stated local clauses.



<a id="proof-91-part-5"></a>

#### 5. The particular omega selected in [§17](#proof-17) (the coefficient representation, its restriction and central character)–[§22](#proof-22) (a central eigenvector with every test and Hecke condition)

The character here is not a substituted character with a convenient infinity type. It is the actual central eigencharacter $`\omega_0`$ of $`K_0`$ selected from the finite-dimensional span of the transported original form in [§22](#proof-22) (a central eigenvector with every test and Hecke condition). [§17](#proof-17) (the coefficient representation, its restriction and central character) computed

```math
A(s_0)=\mu=ah_E m,\qquad A(\bar s_0)=\mu-B_0.
```

Use its actual base change $`\omega_E=\omega_0\circ N_{E/K_0}`$. Its type is $`n_\tau=A(\tau |K_0)`$, by the embedding product formula for the norm, and

<a id="eq-p91.T9"></a>

```math
c_w=\omega_0(\upsilon_w). \qquad\text{(p91.T9)}
```

The uniformizer need not have norm a chosen uniformizer of $`K_0`$; [(p91.T9)](#eq-p91.T9) uses the full local norm, exactly as the Hecke transfer does.

At each safe w, $`\omega_E`$ is unramified. For $`x\in O_{E_w}^\times`$, the idele $`b=N([x]_w)`$ is a unit supported at $`y=w|K_0`$. The scalar $`s(b)=overline{i(b)}I_a`$ is integral everywhere, is supported at the E-places above bar y, and belongs to the principal level: safety excludes the support of the level at every such place. The chosen nonzero vector psi is level-fixed, so its central eigenvalue $`\omega_0(b)`$ equals 1. This is $`\omega_E([x]_w)`$, proving the assertion from the actual central character and level.

For a safe w above p, its restriction y is $`y_0`$ rather than $`\bar y_0`$. Indeed $`w_0`$ is in the level and has restriction $`y_0`$, and safety forbids $`y=\bar y_0`$. Since p splits in $`K_0`$, these are the only two places above p. The distinguished $`s_0=\iota_p^{-1}e|_{K_0}`$ induces $`y_0`$; its conjugate induces $`\bar y_0`$. Every tau inducing w consequently restricts to $`s_0`$ and $`n_\tau=\mu `$. This proves the type-constancy hypothesis of [§3](#proof-91-part-3) with $`d=\mu `$. Away from p the hypothesis is vacuous. These are exactly the safe places on the filter used for the seed, including v and w' when its two conjugates avoid S; no extra condition is imposed on $`\omega_0`$.

[§22](#proof-22) (a central eigenvector with every test and Hecke condition) produced the precise eigenvalues $`t_w(j)c_w^{-j}`$. [§18](#proof-18) (exact character and shifted Hodge exponent) produced occurrence in degree $`\mu+z`$ for each prescribed z at an embedding sigma restricting to $`s_0`$. [§91.3](#proof-91-part-3)–[§91.4](#proof-91-part-4) therefore untwist those eigenvalues to $`t_w(j)`$ and shift $`\mu+z`$ to $`z`$. At every permitted tau the same shift is $`-n_\tau=-\mu `$, so the filtered singleton/submultiset of $`J(\tau)+\mu`$ becomes the same filtered singleton/submultiset of $`J(\tau)`$, with exactly the same multiplicity relation. No assertion that $`\omega_0`$ has constant infinity type at both complex embeddings is made or needed.



<a id="proof-91-part-6"></a>

#### 6. Most Frobenius data and attachment normalization

Apply the exact [avatar values at most Frobenius data](grh_eventually_avatar_frob.md) to theta. Intersect its eventual set with the usual eventual exclusion of w|p. There $`\nu(s)=\chi(s)^d\mathrm{av}(\theta)(s)=q_w^{-d}\iota_p(q_w^dc_w)=\iota_p(c_w)`$. The scalar character in [(p91.T4)](#eq-p91.T4) is the **same global character** for every w; it is not reselected locally.

Consequently all most-Frobenius polynomial annihilation relations transfer by [(p91.T8)](#eq-p91.T8). Where the preliminary representation has rank a and characteristic polynomial $`\iota _p(Q_w^{\mathrm{tw}})`$, the matrix identity

```math
\det(X-\nu(s)r(s))=\nu(s)^a\det(X/\nu(s)-r(s))
```

gives exactly $`\iota _p(Q_w)`$, with no norm factor left over. If rank a is obtained only later by the seed's rank argument, this last characteristic-polynomial assertion is used only after that argument, not to assume the rank prematurely.

For an approximate attachment statement with the corresponding monic degree-a systems, the coefficient error in degree i is multiplied by $`\nu(s)^{a-i}`$. Compactness of the global Galois group makes $`|\nu(g)|_p=1`$ for all g, so its norm is unchanged. Intersecting the eventual set with $`\nu(s)=\iota _p(c_w)`$ transfers every prescribed tolerance. Continuity is preserved. Finally $`\mathrm{span} _F{r'(g)}=\mathrm{span} _F{r(g)}`$, since each generator is multiplied by a nonzero F scalar; the trace pairings on these identical matrix spaces coincide. Thus nondegeneracy of the trace form, when present, is preserved as well. This verifies all three parts of attachment without an attached-representation existence theorem.


<a id="proof-92"></a>

### 92. Assembly of the continuous rank-a seeds

<a id="proof-92-part-1"></a>

#### 1. Quantifiers, quadratic orientation, and the assigned jump family


Fix the target data: the given embedded CM field E, arbitrary algebra structure $`i:K_{0}\to E`$ with $`K_{0}=Q(√-D)`$, odd positive a, prime $`p=\ell`$, and $`\iota=\iota_\ell:\mathbb C\to F=\overline{\mathbb Q}_p`$. Write $`G=Gal(\Omega /E)`$. Fix an approximating nonzero eigenform f of weight $`\kappa`$ with prescribed monic degree-a spherical polynomial $`Q_w`$ off a finite S. Write $`J(\tau)=J_{\kappa,a}(\tau)`$. The seed hypotheses give a cuspidal-type place $`w_{0}\in S`$ above p, a place t with t and its conjugate outside S and $`t|K_{0}=w_{0}|K_{0}=y_{0}`$, and an embedding $`\epsilon :\Omega \to F`$ inducing t. They give free integers $`e_{1},\ldots ,e_a`$, each in $`J(\iota^{-1}\epsilon |E)`$. Fix a further place w′ with the stated splitting criterion; if w′|p, assume $`w′|K_{0}=y_{0}`$. The construction may depend on w′. When its local clause is required assume w′ and its conjugate are outside S.

Put $`s_{0}=\iota^{-1}\epsilon i`$, and $`\Sigma^+=\{\sigma:E\to\mathbb C:\sigma i=s_0\}`$. Define the global bookkeeping family

```math
J^+(\sigma)=\begin{cases}J(\sigma)&\sigma \in\Sigma^+,\\\varnothing&\sigma \notin\Sigma^+.\end{cases}
```

For each $`\sigma \in \Sigma^{+}`$ construct the PEL datum with $`\sigma`$ as distinguished embedding, the neat principal level, the definite test eigenform, and its theta Model, as in the already written geometric argument. These data need not be identical for different $`\sigma`$. There are finitely many $`\sigma`$. Each level makes t safe and, when required, w′ safe. For a safe place $`w`$, the quadratic restriction $`y=w|_{K_0}`$ satisfies the splitting criterion of [§1](#proof-1), and the level support contains neither $`w`$ nor any place above $`\bar y`$. For the levels chosen in [§20](#proof-20), this also gives $`w,\bar w\notin S`$. Since that level contains $`w_{0}`$, safety at w|p excludes $`w|_{K_0}=\bar y_0`$; hence $`w|K_{0}=y_{0}`$.

Here is the exact embedding check. Splitting at p implies $`(K_{0})_{y_{0}}=\mathbb Q_{p}`$. Thus $`\epsilon i(K_{0})`$, and also $`e_Li(K_{0})`$ for any local datum $`L=(e_L,j_L)`$ above a place over $`y_{0}`$, lie in the canonical $`\mathbb Q_{p}`$ inside F. The two embeddings $`K_{0}\to F`$ correspond to its two distinct primes above p, so the one inducing $`y_{0}`$ is $`\epsilon i`$. Every $`g\in Gal(F/\mathbb Q_{p})`$ fixes these elements pointwise. Therefore, for every permitted coefficient embedding $`\gamma=c\circ g:F\to \mathbb C_{p}`$ and every permitted local datum L above a safe w|p,

```math
\tau=\iota^{-1}g^{-1}e_L|E\quad\Longrightarrow\quad
\tau i=\iota^{-1}e_Li=\iota^{-1}\epsilon i=s_{0}.
```

Consequently $`J^{+}(\tau)=J(\tau)`$ for **every** embedding entering the local jump predicate at those places. At $`w\nmid p`$ there is no permitted p-adic local datum: such a datum would force the residue characteristic of its pulled-back valuation to be p. The jump clauses are then vacuous. This proves that $`J^{+}`$ may be replaced by J in every local conclusion we will use, including at t and at w′. It does not require any compatibility of i with the original CM type.


<a id="proof-92-part-2"></a>

#### 2. Ordinary finite-dimensional continuous cohomology


The finiteness inputs are [Finiteness of constructible étale cohomology for complete varieties](../library/milne_etale_cohomology_2013/assets/lib_milne_proper_finite_etale_cohomology.md) and [Finite generation and coefficient sequence for flat adic sheaves](../library/milne_etale_cohomology_2013/assets/lib_milne_proper_adic_finite_generation.md); the Galois and dimension conventions use [Discrete continuous Galois action on étale stalks](../library/stacks_etale_descent_specialization/assets/lib_stacks_discrete_galois_stalks.md) and [The twice-dimension bound for proper étale direct images](../library/stacks_etale_descent_specialization/assets/lib_stacks_proper_cohomology_bound.md). The required general infrastructure is the following. For a smooth proper E-scheme Y of pure dimension d, each torsion geometric étale cohomology group $`H^n(Y_\Omega,\mathbb Z/p^r)`$ is finite and is a discrete continuous G-module; it vanishes for $`n>2d`$. For the constant p-adic system, the inverse-limit cohomology module is finitely generated over $`\mathbb Z_{p}`$. Readable source locations are [Milne, Lectures on Étale Cohomology, v2.21](https://www.jmilne.org/math/CourseNotes/LEC.pdf), Theorems 15.1, 19.1–19.2, and Example 12.8. These are ordinary results about varieties over a separably closed field and their Galois descent; they do not concern the source's test-functor Ext construction.

Define $`C(Y)=R\varprojlim_rR\Gamma_{\mathrm{et}}(Y_\Omega,\mathbb Z/p^r)`$. The preceding finite groups are Mittag–Leffler: for each fixed r the descending images of later groups stabilize in a finite group. Thus $`\varprojlim_r^1H^{n-1}(Y_\Omega,\mathbb Z/p^r)=0`$. The derived inverse-limit exact sequence gives

```math
H^n C(Y)=\varprojlim_r H^n(Y_\Omega,\mathbb Z/p^r).
```

This proves the equality for the actual continuous coefficient definition, rather than erasing a possible $`\varprojlim ^{1}`$ by convention. The finiteness theorem makes $`M^n=H^nC(Y)`$ finitely generated over $`\mathbb Z_{p}`$. Its exact coefficient sequence identifies the kernel of $`M^n\to H^n(Y_\Omega,\mathbb Z/p^r)`$ with $`p^rM^n`$. Therefore its inverse-limit topology is its p-adic module topology: the displayed kernels are exactly a neighborhood basis. Since the finite-level G-actions are continuous, the action $`G\times M^n\to M^n`$ is continuous in this topology. After quotienting by the finite torsion and choosing a basis of the resulting finite free $`\mathbb Z_{p}`$-module, every representing matrix entry is continuous. Tensoring with $`\mathbb Q_{p}`$ yields the finite-dimensional continuous $`\mathbb Q_{p}`$-representation

```math
V_Y^n=H^nC(Y)\otimes_{\mathbb Z_p}\mathbb Q_p,
\qquad V_Y^n=0\ (n>2d).
```

These arguments apply to the smooth proper Model base Z and every generic finite étale cover $`W_I`$. They are natural for scheme pullbacks, deck maps, and Galois automorphisms. Integral $`W_I`$ need not be smooth. No finite-dimensionality assertion about their special p-adic étale cohomology is substituted for crystalline comparison.


<a id="proof-92-part-3"></a>

#### 3. The common eigenquotient is an actual continuous representation


Fix $`\sigma \in \Sigma^{+}`$ and its Model base $`Z_{\sigma }`$, dimension $`d_{\sigma }`$. For $`0\le n\le 2d_{\sigma }`$ take $`V_{\sigma }^{n}=V_{Z_{\sigma }}^{n}`$. The ordinary normalized torsor trace defines, for a Hecke element b with finite coset coefficients $`\beta_b`$ and any sufficiently deep cover $`\pi_I:W_I\to Z_{\sigma }`$,

```math
\pi_I^*T_b=\sum_q \beta_b(q)u_{I,q}^*,\qquad
T_b=|\Delta_I|^{-1}\mathrm{Tr}_{\pi_I}\sum_q\beta_b(q)u_{I,q}^*.
```

The right side is deck-invariant because $`\beta_b`$ is left-level invariant. Transition identities and injectivity of $`\pi_I^*`$ prove depth independence. Translating the second leg h by the first leg g gives gh, so pullback expansion proves $`T_bT_c=T_{bc}`$, with this order. All maps are E-defined, hence commute with G. The actual safe generators $`\tau_{w,r}`$ are the sums of $`c_w^{-r}j_w(b_A^T)`$, indexed by r-subspaces of the residue vector space, with $`j_w`$ inverse transpose at w and conjugation at bar w. Their aggregated coset coefficients lie in the Hecke algebra. The local spherical convolution algebra is commutative by transpose and elementary divisors; this also covers the conjugate pair through $`h\mapsto\bar h^{-T}`$. Disjoint pairs commute componentwise. Thus the **actual normalized** $`T_{w,r}`$ commute. No representation on an infinite cohomology tower is needed for these assertions.

The test eigenform has eigenvalues $`\theta_{\sigma,w,r}=\iota(t_w(r)c_{\sigma,w}^{-r})`$, where $`c_{\sigma,w}=\omega_{\sigma,0}(\upsilon_w)`$ and $`\omega_{\sigma,0}`$ is its actual central eigencharacter. Form

```math
U_\sigma=\left(\bigoplus_{n=0}^{2d_\sigma }F\otimes_{\mathbb Q_p}V_\sigma^n\right)
\Big/\mathrm{span}_F\{(1\otimes T_{w,r}-\theta_{\sigma,w,r})v\}.
```

The relation space is G-stable. The quotient has finite F-dimension and a genuine G-action; it may initially have dimension zero. Its quotient maps span it and satisfy all eigenvalue equations. For continuity, choose finitely many relation vectors forming a basis, and a finite extension $`L/\mathbb Q_{p}`$ containing their finitely many coordinates. Their L-span is G-stable, since stability is expressed by L-linear equations and holds after extension to F. In bases adapted to it, quotient matrix entries are blocks of conjugates of the original continuous rational matrices. They are continuous; scalar extension to F preserves this conclusion. Infinite cardinality of the indexing set of Hecke operators causes no issue because its relation **space** has finite dimension.


<a id="proof-92-part-4"></a>

#### 4. Occurrence, including every local/coefficient embedding


For $`\sigma \in \Sigma^{+}`$ and $`z\in J(\sigma)`$, the explicit coefficient character calculation supplies $`\mu_{\sigma }\ge 0`$ and exact word occurrence in degree $`h=\mu_{\sigma }+z\ge 0`$. It supplies occurrence for every polynomial p in finitely many safe generators with $`p(\theta_{\sigma })=1`$, with the same chosen $`\sigma`$-Model and all the required marking tuples. Its inputs are the constructed nonzero definite vector, regular test, weighted trace calculation, odd-sign comparison and finite support. It is not an assumption of a cohomological eigenclass.

Fix an arbitrary safe w, valuation A above it, $`L=(e,j)\in \mathrm{Emb} _{p}(A)`$, and $`\gamma=c\circ g`$ as in the jump definition. Let $`\tau=\iota^{-1}g^{-1}e|E`$. If $`\tau \ne \sigma`$ the assigned singleton-supported family has zero multiplicities, so the positive-multiplicity occurrence relation imposes nothing. If $`\tau=\sigma`$, the identity $`e|E=\gamma \iota \sigma`$ identifies the arithmetic embedding in the natural Hodge–Tate comparison with the complex embedding $`\sigma`$ used for the occurrence calculation. All arithmetic coefficients lie in $`\gamma(F)`$; pulling them through the field isomorphism $`\gamma \iota`$ never applies an inverse to an arbitrary completed scalar.

Suppose the jump of $`U_{\sigma }`$ in weight h vanishes. The finite algebra of the commuting safe operators acting on the weight-h map spaces then supplies a polynomial p over F with $`p(\theta_{\sigma })=1`$ that kills those map spaces; its coefficients can be taken algebraic because the operator algebra is the scalar extension of a finite-dimensional rational algebra. By a Hodge–Tate basis, killing all weight-h coordinate maps kills the whole weight-h summand in every $`V_{\sigma }^{q+h}`$. Naturality of smooth proper Hodge–Tate comparison therefore makes the corresponding coherent pullback sum zero on every $`H^q(\Omega^h)`$. The coefficient map for an arbitrary test correspondence c is the regular wedge map $`\Omega_W^h\to c^!\Omega_Z^h`$, $`\eta \mapsto [\beta \mapsto \eta \wedge dc(\beta)]`$. Coherent duality and the correspondence Lefschetz formula identify its local contribution with $`[t^h]P_y/P_y(1)`$. The marked fibre has cardinality $`|\Delta_I|P_y(1)`$; cancellation gives precisely the unnormalized marked nullity for every b $`p(\tau)`$, with no residual denominator. The same argument applies after every marking pullback because it preserves Hodge–Tate weights. This contradicts word occurrence. Hence the jump in weight $`\mu_{\sigma }+z`$ is nonzero.

The argument is repeated separately for **each** $`A,L,\gamma,g`$ and z; the quotient $`U_{\sigma }`$ and the global character below remain fixed. If $`h>d_{\sigma }`$, the local Lefschetz numerator is zero termwise, and the same counting argument would contradict occurrence; hence any supplied occurring h lies in the permitted coherent range. This also checks the finite range $`q+h\le 2d_{\sigma }`$ used in taking the cohomology direct sum.

Thus $`U_{\sigma }`$ has, at every safe A, the occurrence family which equals $`J(\sigma)+\mu_{\sigma }`$ at $`\tau=\sigma`$ and is empty elsewhere. No equality or rank assertion has yet been made.


<a id="proof-92-part-5"></a>

#### 5. Goodness and polynomial identities on that same quotient


Fix any safe w and any valuation A above w. Safety gives $`R_{\sigma }\subset A`$. If $`w\nmid p`$, proper specialization of torsion cohomology is invertible for the smooth proper base, natural for all integral legs, and compatible with derived coefficient limits. Inertia therefore acts trivially. The fieldwise Model relation is zero after the exact additive test realization; the coefficient-compatible finite descent identifies this with ordinary special cohomology. Coordinate $`q_w`$-Frobenius pullback is geometric Galois Frobenius. Specializing the zero relation and applying generic normalized transfer gives, for **every** geometric Frobenius s at A,

```math
\sum_{r=0}^a(-1)^rq_w^{\binom r2}T_{w,r}\rho_Z(s)^{a-r}=0.
```

Passing through the spanning maps defining $`U_{\sigma }`$ gives $`Q_{\sigma,w}^{\mathrm{tw}}(\rho_{U_{\sigma }}(s))=0`$, where

```math
Q_{\sigma,w}^{\rm tw}(X)=\sum_{r=0}^a(-1)^rq_w^{\binom r2}t_w(r)c_{\sigma,w}^{-r}X^{a-r}.
```

If w|p, fix **any** $`L=(e,j)\in \mathrm{Emb} _{p}(A)`$, set $`K=closure(e(E))`$, $`k=F_{q_w}`$, and $`K_{0}=W(k)[1/p]`$. Smooth proper good reduction of $`Z_{\sigma }`$ gives an equivariant Frobenius comparison over Fontaine's $`B_{\mathrm{cris}}`$. Extend it to the source ring $`B=B_{\mathrm{max}}`$. A fixed period basis identifies the source's entire B-linear $`\beta_{s,f}`$ with conjugation of crystalline $`\Phi^f`$, where $`q_w=p^f`$. Agreement on every near-fixed vector follows from the exact scalar-period prerequisite, so this is the actual chosen $`\beta`$, rather than an operator only on a subspace of periods.

The fieldwise Model point relation realizes zero on **full** rigid cohomology by proper-hypercover descent: its finitely many equalizer covers make the map of free sheaves zero, and derived Yoneda realizes the zero morphism. Replace the possibly nonflat integral cover by the schematic closure of its generic fibre; this is proper flat generically smooth and retains every leg and the special point relation. Wu's full, natural, Frobenius-compatible rigid-to-D_cris specialization, followed by canonical period evaluation, carries this zero to

```math
\sum_A(-1)^{r_A}q_w^{\binom{r_A}2}(1\otimes u_A^*)\beta_{Z,s,f}^{a-r_A}=0
\quad\text{on } B\otimes V_Z^n.
```

Only the comparison for the smooth proper **base** is inverted. Neither the cover's specialization nor its period evaluation is inverted, and its representation is not asserted crystalline. Injectivity of generic $`\pi^*`$ gives the Hecke $`\beta`$-relation. Every F-coefficient direction is retained: a $`\mathbb Q_{p}`$-basis of F tensored with the fixed period basis spans $`B\otimes _{\mathbb Z_{p}}(F\otimes V)`$. Quotient images of these fixed vectors span $`B\otimes U_{\sigma }`$. Thus $`U_{\sigma }`$ is crystalline for every L, and $`\beta`$ naturality through the quotient yields

```math
\iota_*Q_{\sigma,w}^{\rm tw}(\beta_{U_\sigma,s,f})=0
\quad\text{on all of }B\otimes_{\mathbb Z_p}U_{\sigma }.
```

Here coefficients act on the representation factor. No single coefficient embedding or slope projection is substituted for this statement. Any permitted Weil exponent k equals f: both $`s^{-1}`$ and $`p^k`$-Frobenius act as $`p^f`$-power on the infinite algebraic residue field, forcing $`k=f`$. The local polynomial definition therefore holds for **every** permitted exponent and every geometric lift. This proves goodness and the full killing clause on the same $`U_{\sigma }`$ used in the preceding constructions.


<a id="proof-92-part-6"></a>

#### 6. Untwist the actual character, before taking the finite family


The selected central character is $`\omega_{\sigma,0}`$ on $`K_{0}`$, with infinity type $`A_{\sigma }`$ satisfying $`A_{\sigma }(s_{0})=\mu_{\sigma }`$; the opposite value may differ. Let $`\omega_{\sigma,E}=\omega_{\sigma,0}\circ N_{E/K_{0}}`$. Its type at $`\tau`$ is $`n_{\sigma,\tau}=A_{\sigma }(\tau i)`$, and its finite uniformizer value is $`c_{\sigma,w}`$. Local units at a safe place map under the norm to a central scalar contained in the level, so $`\omega_{\sigma,E}`$ is unramified there. At safe w|p every $`\tau`$ inducing w restricts to $`s_{0}`$, hence $`n_{\sigma,\tau}=\mu_{\sigma }`$. This proves precisely the local type-constancy needed below for the **chosen** character.

Let $`N_d`$ have finite component $`|·|_f^d`$ and type constantly d, and put

```math
\nu_\sigma=\chi_{\rm cyc}^{\mu_\sigma }\mathrm{av}(\omega_{\sigma,E}/N_{\mu_\sigma }),
\qquad R_\sigma=\nu_\sigma  U_\sigma .
```

This is one global continuous character, independent of $`w,A,L,\gamma`$ and s. Its normalized avatar is unramified locally with geometric Frobenius value $`\iota(q_w^{\mu_{\sigma }}c_{\sigma,w})`$. Direct Witt periods for an unramified character, tensored with $`t^{-\mu_{\sigma }}`$, prove that $`\nu_{\sigma }`$ is good, has the singleton jump $`-n_{\sigma,\tau}`$ for every permitted $`\tau`$, and its actual $`\beta`$ is multiplication by $`\iota(c_{\sigma,w})`$ on **all** $`B\otimes F`$. Away from p, $`\chi_{\mathrm{cyc}}(s)=q_w^{-1}`$ gives the same ordinary Frobenius value. Local Artin units/uniformizers give these assertions for every A and every geometric lift; the exact avatar local-Artin statement applies because the normalized local type is zero.

The polynomial identity is

```math
Q_w(c_{\sigma,w}X)=c_{\sigma,w}^a Q_{\sigma,w}^{\rm tw}(X).
```

As $`c_{\sigma,w}\ne 0`$, the exact twist theorem transfers the killing relation to $`\iota_*Q_w`$ and preserves goodness. It shifts $`\mu_{\sigma }+z`$ to z in the preceding constructions. An empty assigned multiset stays empty under a shift. Consequently $`R_{\sigma }`$ has, at every safe A, goodness, occurrence of $`1_{\sigma }J^{+}`$ among its jumps, and killing by $`\iota_*Q_w`$ at every geometric Frobenius, including all local-data/β quantifiers. At most Frobenius data the same global $`\nu_{\sigma }`$ has value $`\iota(c_{\sigma,w})`$; no exact rank is needed for the resulting ordinary annihilation. This route uses no avatar-compatibility theorem.


<a id="proof-92-part-7"></a>

#### 7. One multiplicity-free representation carrying every required jump


For $`\sigma \notin \Sigma^{+}`$ assign the zero-dimensional representation $`R_{\sigma }=0`$ and the empty jump family. This representation is continuous, good, and killed by every polynomial. Now form $`V=\oplus _{\sigma :E\to C}R_{\sigma }`$. This is finite-dimensional. Its continuous semisimplification has the same trace, and its image-span trace form is nondegenerate: with simple constituents $`S_i`$ of multiplicity $`m_i\ge 1`$ the image algebra is $`\prod _i`$ $`\mathrm{End} _F(S_i)`$ and its trace is $`\sum_i m_i\mathrm{tr}`$. Characteristic zero makes this trace pairing nondegenerate. Retain one copy of each $`S_i`$ to obtain the continuous direct summand W. Its image span contains every diagonal matrix in a concatenated simple-block basis.

Intersect the safe sets for the finitely many chosen levels. Each contains $`t`$ and, when its local clause is required, $`w'`$, by the choice of level. To check eventual safety for Frobenius data, let $`T`$ be the union of the supports of these nonzero levels. It is finite. Write $`r(w)=w|_{K_0}`$. Apply [cofinite avoidance of finite places and divisors of a nonzero integer](grh_eventually_not_mem_star_not_mem.md) in $`E`$ with $`T`$ and $`D`$, which is nonzero since $`D\equiv3\pmod4`$. In particular we may exclude $`w\in T`$ and $`D\in w`$. Also exclude $`\overline{r(w)}\in r(T)`$: only finitely many $`w`$ lie over the finitely many conjugates of places in $`r(T)`$. For a remaining $`w`$, no level is supported at $`w`$ or at any place above $`\overline{r(w)}`$.

For a Frobenius datum at such a $`w`$, the norm of $`w`$ is a rational prime $`q`$. The residue field at $`y=r(w)`$ embeds in $`\mathbb F_q`$ and contains its prime field, so it too is $`\mathbb F_q`$. Since $`D`$ is nonzero there, choose $`k\in\mathbb Z`$ with $`kD\equiv c_0\pmod y`$. Put $`b=kD`$, $`x=c_0-b`$ and $`s=2c_0-1=\sqrt{-D}`$. Then $`x\in y`$. The identities $`x+\bar x=1-2kD`$, $`x-\bar x=s`$ and $`s^2=-D`$ give the Bézout identity in $`\mathcal O_{K_0}`$

```math
(1-2ks)x+(1+2ks)\bar x=(1-2kD)-2ks^2=1.
```

Thus $`b`$ witnesses the splitting criterion at $`y`$, and $`w`$ is safe for every chosen level. The exclusions on $`w`$ are cofinite and the argument applies to every Frobenius datum at a remaining place. By [transfer of cofinite place conditions to most Frobenius data](grh_eventually_most_frobenii.md), simultaneous safety therefore holds for most Frobenius data. Discarding also the finitely many places above $`\ell`$ gives the ordinary annihilator premise below.

At each place in this intersection and every A above it apply the local trace-limit theorem to $`V^{\mathrm{ss}}`$ with singleton outer index, inner index $`\mathrm{Hom}(E,\mathbb C)`$, coefficients all one, both relations equal to positive-multiplicity occurrence $`\preccurlyeq_{\mathrm{occ}}`$, target assigned family $`J^{+}`$, and input families $`1_{\sigma }J^{+}`$. All input representations are good by the preceding constructions. Trace convergence is exact equality and the outer index is finite. For its quantified multiplicity condition: if $`\mathrm{mult}_{J^{+}(\tau)}(z)>0`$, the $`\tau`$-input has that positive prescribed multiplicity, hence its allowed $`x_\tau`$ is positive; therefore $`\sum_\sigma x_\sigma>0`$. A constant sum converging to N in F equals N, and characteristic zero identifies the natural numbers. If the target multiplicity is zero, the occurrence implication is automatic. This checks condition 6 for **all** global $`\tau,z`$ and $`x_\sigma`$, including $`\tau \notin \Sigma^{+}`$.

For the polynomial conclusion take every input polynomial and target polynomial equal to $`\iota_*Q_w`$ and degree bound a+1. The coefficient-weighted traces agree exactly. The theorem therefore gives goodness, $`J^{+}`$-occurrence and full killing on $`V^{\mathrm{ss}}`$. These pass to W: fixed periods project to fixed spanning periods; inertia triviality restricts; the direct sum of the local weight-map spaces has positive dimension precisely when the sum retaining one copy does. This remains true under the convention assigning dimension zero in infinite dimension, because the sums have finitely many positive multiplicities and are infinite-dimensional simultaneously. For polynomial inheritance use the retract theorem with identity fields, global intertwining inclusion/projection and $`S=G`$. Its polynomial clause requires only $`p\circ i=1`$; its stronger jump clause requiring $`i\circ p=1`$ is not used. This proves the full stated local clauses on W.


<a id="proof-92-part-8"></a>

#### 8. Rank a and exact characteristic polynomials


Use the given $`\epsilon`$ and $`A_t=\epsilon^{-1}(\mathcal O_F)`$. The local embedding-existence theorem supplies an actual allowed $`j:D_{A_t}\to G_{p}`$ with open image. Thus goodness at t is not used vacuously. With coefficient embedding $`c:F\to \mathbb C_{p}`$, the exact Hodge–Tate frame theorem supplies $`H\in \mathrm{GL} _I(\mathbb C_{p})`$ and integer exponents $`\kappa_i`$, with jump multiplicity $`\#\{i:\kappa_i=z\}`$. The quadratic-orientation argument shows $`J^{+}=J`$ at this embedding. Every free $`e_j`$ occurs in $`J(\iota^{-1}\epsilon |E)`$, so occurrence forces every $`e_j`$ into the range of $`\kappa`$. To make the source of this freeness explicit, for the constructed weight at an approximated embedding inducing $`v`$ put $`\eta_j=-\sum_{j< h< a}(\kappa_1(v,h)+1)`$. The two branches of its prescribed jump tuple are

```math
\eta_j+(a-1)-\kappa_2(v),\qquad -\eta_j+\kappa_2(v).
```

The tuple $`\eta`$ is the free tuple constructed in [§4](#proof-4), carried to the form in [§5](#proof-5). A common shift preserves freeness for equal-total-degree monomials, since its contribution to the difference of their scalar products is the shift times the difference of their total degrees, hence zero; negation also preserves equality or inequality of those products. Thus either branch supplies the free tuple of jumps used here, with the same degree bound.

The frame identity gives $`H^{-1}r(d)=\mathrm{diag} (\chi(jd)^{-\kappa })j(d)(H^{-1})`$ near 1. Tate's vanishing $`\mathbb C_{p}(q)^{G_L}=0`$ for $`q\ne 0`$ implies that any stable subspace of finitely many twisted coordinate characters splits by weights: put it in reduced row echelon form, and every nonpivot coordinate between unequal weights is a forbidden nonzero-twist invariant. Applying this to the finite monomial orbit of any matrix polynomial h proves

```math
h(H^{-1}r(g))=0\ \text{near }1
\Longrightarrow
h(\mathrm{diag}(T^\kappa)H^{-1})=0.
```

The coefficients of h may be arbitrary $`\mathbb C_{p}`$ scalars. This is exactly the polynomial-transfer hypothesis of the free-exponent rank argument.

For most Frobenius data, the preceding constructions supply the monic degree-a ordinary annihilator $`\iota_*Q_w`$ (discard w|p). Its order-(a+1) power minors vanish on a dense subset by the exact most-Frobenius density theorem, and hence everywhere by continuity. Polynomial transfer gives their vanishing on $`\mathrm{diag} (T^\kappa)H^{-1}r(x)H`$ for every x. At $`x=1`$ there can be at most a distinct $`\kappa`$-values; since all a free $`e_j`$ occur, these are exactly those values. Freeness lifts the relevant homogeneous Laurent identities to independent variables $`X_{1},\ldots ,X_a`$.

Apply the full scalar-block argument of [§82.2](#proof-82-part-2) with the polynomial-transfer hypothesis supplied by [§83.4](#proof-83-part-4)–5 and the free exponents just checked. Its coefficient integrality, homogeneous degree, constant-term, inverse-block and diagonal-projector arguments all apply to this representation. The multiplicity-free image algebra supplies the diagonal-span hypothesis by [§82.4](#proof-82-part-4)–6. Thus [§82.3](#proof-82-part-3) gives $`\dim_F W=a`$.

The locus where $`1,r(g),\ldots ,r(g)^{a-1}`$ are independent is open dense. Otherwise an open set of order-a minor vanishing, transferred by the same polynomial argument at a chosen x in that set, would force $`a< a`$ by the scalar-block lemma. The inverse image of this open dense locus is a member of the most-Frobenius filter. Intersecting it with the degree-a annihilator condition makes the minimal polynomial degree a there. Both that annihilator and the characteristic polynomial are monic degree-a multiples of it, hence

```math
\det(X-r(s))=\iota_*Q_w(X)\qquad\text{for most Frobenius data }(w,A,s).
```

The multiplicity-free image algebra has nondegenerate trace form, and continuity was preserved throughout. Thus $`r=W`$, in a chosen a-element basis, satisfies all attachment clauses, including any prescribed coefficient tolerance (the error is exactly zero on this filter member).


<a id="proof-92-part-9"></a>

#### 9. Occurrence becomes the full spherical jump equality


At any retained safe w|p, choose any $`A,L,\gamma`$ and compatible g entering the jump predicate. W is crystalline there. Apply the exact frame theorem with that $`\gamma`$. Its jump multiplicities count the a frame exponents, so are finite and their total over $`z\in\mathbb Z`$ is a.

The multiset $`J(\tau)`$ also has a entries and these are distinct. In the original chosen CM-type branch its ordered entries are $`j-\kappa_{2}-\sum_{j< h< a}\kappa_{1}(h)`$, whose next difference is $`1+\kappa_{1}(j+1)>0`$. In the conjugate branch the source ordering has next difference $`-1-\kappa_{1}(j+1)<0`$. Thus every nonzero prescribed multiplicity is exactly one. Positive-multiplicity occurrence from the preceding constructions and $`J^{+}(\tau)=J(\tau)`$ require each of these a different integers to occur among a total frame exponents. Each occurs once, no other exponent occurs, and every jump multiplicity is therefore **equal** to the prescribed one. This proof applies separately to every $`L,\gamma,g`$. At $`w\nmid p`$ the equality predicate has no local-data instances.

Goodness and polynomial killing were already proved before rank and retain all their quantifiers. At the split place $`w'`$, assume $`w',\bar w'\notin S`$ as in [§92.1](#proof-92-part-1). The simultaneous eigenform condition away from $`S`$ supplies the Hecke polynomial $`Q_{w'}`$ of $`f`$ there. Thus $`r`$ is good at every valuation $`A`$ above $`w'`$, has jumps $`J_{\kappa,a}`$ there, and satisfies the killing clause for $`\iota_{\ell,*}Q_{w'}`$ at every geometric Frobenius and every permitted $`\beta`$ exponent. If another polynomial is presented for this same form at $`w'`$, evaluate both eigenvalue equations for each Hecke operator at a nonzero value-coordinate of $`f`$. The eigenvalues agree for each index, so the defining coefficient formula gives the same polynomial $`Q_{w'}`$.

This is the exact seed needed by the conditional final argument. All construction choices may depend on the fixed target place w′; that is sufficient because the final proof fixes u before selecting its family of seeds. None must work simultaneously for all possible target places.


<a id="proof-93"></a>

### 93. Uniform limiting trace and the final local clauses

<a id="proof-93-part-5a"></a>

#### 5a. Original nonzero model and the approximating family

Fix the target data, an arbitrary polynomial system $`P`$, weight $`\kappa`$, and nonzero eigenform $`f`$. Put $`k=\overline{\mathbb Q}_\ell`$ and $`G=\mathrm{Gal}(\Omega/E)`$. Oddness of $`a`$ implies $`a>0`$. The space of scalar functions used below is indexed by pairs $`X=G_f\times I_\kappa`$, where $`I_\kappa`$ is the finite coordinate set of the weight representation. All weight matrices and forms in formulas are transported through $`\iota_\ell`$.

Write

```math
F(d,r)=\bigl[\rho_\kappa(z(d)^{-1})\iota_\ell f(d)\bigr]_r.
```

This is the original moved model, with identity comparison matrix. It is nonzero: choose $`d`$ with $`f(d)\ne0`$; both coefficientwise transport and the weight matrix are invertible, so one coordinate $`F(d,r)`$ is nonzero. Fix $`x_0\in X`$ with $`F(x_0)\ne0`$ and normalize $`F_0=F/F(x_0)`$. This normalization does not change any eigenvalue equation.

Choose $`\epsilon_n=\ell^{-n}`$, $`n\ge1`$. By [§5](#proof-5) (passing from compact coefficients to forms) and [§7](#proof-7) (simultaneous eigenforms at the same typed level), for each $`n`$ there is a finite approximation

<a id="eq-pseed.5.1"></a>

```math
\left|F_0(x)-\sum_{i\in I_n}b_{n,i}Y_{n,i}(x)\right|_\ell\le\epsilon_n
\qquad(x\in X),
\qquad\text{(pseed.5.1)}
```

where each $`Y_{n,i}`$ is a moved model $`F_{\mu_{n,i},M_{n,i},f_{n,i}}`$ of a nonzero simultaneous Hecke eigenform at the same typed level. Discard zero moved models. Every such eigenform is spherical off the same finite set $`S`$, has a polynomial system $`Q_{n,i}`$ there, and has the separated weights required by the seed construction. Every $`M_{n,i}`$ intertwines tuples that are identity on the varying embedding set $`T`$; the weights agree with $`\kappa`$ on $`T^c`$.

Let $`\Lambda=\coprod_{n\ge1}I_n`$, and denote an occurrence of an approximant by $`\lambda=(n,i)`$. We now make precisely the conditional seed assumption: for each $`\lambda`$ there exists

```math
\rho_\lambda:G\longrightarrow\mathrm{GL}_a(k)
```

continuous, attached to $`Q_\lambda`$, and with the complete spherical clause for $`Q_\lambda(u)`$ at the target $`u`$ whenever $`u,\bar u\notin S`$, for every valuation ring above $`u`$ and every permitted local embedding and Frobenius. All these representations have the **same** rank $`a`$. The needed local clause concerns the original spherical Hecke polynomials of $`f_\lambda`$; replacing it by eigenvalues of an unrelated auxiliary test vector would not suffice.



<a id="proof-93-part-5b"></a>

#### 5b. Closed multiplicative simultaneous eigenvalue set

Consider the following subset $`E_0\subset k\times k^\Lambda`$. A tuple $`p=(p_0,(p_\lambda))`$ belongs to $`E_0`$ if there is a $`k`$-linear operator $`A`$ on all functions $`X\to k`$ such that:

* for every real $`r\ge0`$, $`|H(x)|\le r`$ for all $`x`$ implies $`|(AH)(x)|\le r`$ for all $`x`$;
* $`AF_0=p_0F_0`$ and $`AY_\lambda=p_\lambda Y_\lambda`$ for every $`\lambda`$.

The identity operator gives the unit tuple. If operators $`A,B`$ give $`p,q`$, their composite is again a contraction and acts on each of these functions by the product eigenvalue. Thus $`E_0`$ is a multiplicative submonoid; no commutativity of the operators is required. Let $`N`$ be its closure in the product topology. Continuity of coordinatewise multiplication makes $`N`$ a closed submonoid of $`k\times k^\Lambda`$.

Set

```math
c_{n,i}=b_{n,i}Y_{n,i}(x_0).
```

Apply the operator of a tuple in $`E_0`$ to the error in [(pseed.5.1)](#eq-pseed.5.1) and evaluate at $`x_0`$. Since $`F_0(x_0)=1`$, this gives

<a id="eq-pseed.5.2"></a>

```math
\left|p_0-\sum_{i\in I_n}c_{n,i}p_{n,i}\right|_\ell\le\epsilon_n.
\qquad\text{(pseed.5.2)}
```

For each fixed $`n`$, the expression uses finitely many coordinates, and its closed norm ball is closed in the product topology. Therefore [(pseed.5.2)](#eq-pseed.5.2) holds on all of $`N`$, uniformly in $`p\in N`$. In particular, applying it to the unit gives $`\sum_i c_{n,i}\to1`$.

We will repeatedly use the full multiplicative consequence, rather than just [(pseed.5.2)](#eq-pseed.5.2). If $`D`$ is a polynomial over $`k`$ in finitely many variables, and $`p^{(1)}(h),\ldots,p^{(d)}(h)\in N`$ are arbitrary parameterized tuples, then

<a id="eq-pseed.5.3"></a>

```math
\sum_i c_{n,i}D\bigl(p^{(1)}_{n,i}(h),\ldots,p^{(d)}_{n,i}(h)\bigr)
\ \longrightarrow\
D\bigl(p^{(1)}_0(h),\ldots,p^{(d)}_0(h)\bigr)
\qquad\text{(pseed.5.3)}
```

uniformly in $`h`$. To prove this, expand $`D=\sum_\alpha d_\alpha X^\alpha`$. For each monomial, $`\prod_jp^{(j)}(h)^{\alpha_j}`$ belongs to $`N`$, including the unit for the constant monomial. Apply [(pseed.5.2)](#eq-pseed.5.2), multiply by $`d_\alpha`$, and add. The ultrametric inequality bounds the error by $`\epsilon_n\max_\alpha|d_\alpha|_\ell`$, independent of $`h`$. No boundedness assumption on the tuples is used. This is the particular reason multiplication must be retained in constructing $`N`$.



<a id="proof-93-part-5c"></a>

#### 5c. The complete coefficient field

[§6](#proof-6) (finite fields of values and Hecke contractions) supplies a finite extension $`L_f/\mathbb Q_\ell`$ in $`k`$ containing every coordinate of every value of $`\iota_\ell f`$. More explicitly, use the finite double-class representatives at an integral open stabilizer of $`f`$, adjoin their finitely many value coordinates and the finitely many images of $`E`$ in the weight representation. All these elements are algebraic over $`\mathbb Q_\ell`$, hence their compositum is finite. Rational equivariance then gives every remaining value in that field.

All spherical Hecke eigenvalues of this fixed original form lie in $`L_f`$. Indeed choose a nonzero coordinate of one value of $`\iota_\ell f`$ and evaluate the finite Hecke-sum eigenvector equation at that coordinate. Its numerator is a finite sum of form values in $`L_f`$; divide by the fixed nonzero coordinate in $`L_f`$. The integer factors in the Hecke polynomial show that every coefficient of $`\iota_{\ell,*}P(w)`$ at a prescribed spherical place belongs to $`L_f`$. This uses no continuity of $`\iota_\ell`$.

Here is the required completeness check. A finite extension $`L/\mathbb Q_\ell`$ inside $`k`$, with the restricted norm, is complete. Choose a $`\mathbb Q_\ell`$-basis $`e_1,\ldots,e_d`$. The map $`\mathbb Q_\ell^d\to L`$, $`(x_j)\mapsto\sum_jx_je_j`$, is continuous and has an upper norm bound by $`C\max_j|x_j|_\ell`$. On the compact set $`\{x\in\mathbb Z_\ell^d:\max_j|x_j|_\ell=1\}`$ its norm has a strictly positive minimum, since the map is injective. Scaling a nonzero coordinate vector by a suitable power of $`\ell`$ gives a lower bound $`c\max_j|x_j|_\ell`$. Thus the restricted norm is equivalent to the complete coordinate norm. A Cauchy family has Cauchy coordinates and converges in $`L`$. In particular $`L_f`$ is complete and is closed in the metric space $`k`$. We never assert that $`k`$ is complete.



<a id="proof-93-part-5d"></a>

#### 5d. Frobenius filters and the limiting trace

We use the [filter of most Frobenius data](../definitions/grh_most_frobenii.md) on data at places whose absolute norm is prime. We need its proper local refinements; this follows from the exact draft [Chebotarev density theorem](../library/neukirch_algebraic_number_theory/assets/lib_chebotarev_density.md) as follows. For a nonempty open subset $`O\subset G`$, choose a coset of an open normal subgroup contained in $`O`$, hence a prescribed element of a finite Galois quotient. Apply Chebotarev to its inverse to obtain geometric Frobenius in that coset at a positive-density set of primes. Primes of absolute residue degree at least two have Dirichlet density zero: their prime-ideal sum for real $`s>1`$ is bounded by $`[E:\mathbb Q]\sum_p\sum_{r\ge2}p^{-rs}`$, bounded as $`s\downarrow1`$. Thus infinitely many of the Chebotarev primes have prime absolute norm, even after any finite exclusion. Choosing the prime above a place and then extending its valuation to $`\Omega`$ gives a Frobenius datum with the prescribed quotient; a lift of inverse arithmetic Frobenius in its decomposition group provides its geometric Frobenius element.

Consequently the Frobenius elements in every member of the most-Frobenii filter are dense. Indeed its defining property, applied to a given nonempty open $`O`$, supplies a smaller nonempty open set and a finite exceptional set; the preceding Chebotarev argument then supplies a datum in that member. For each $`g\in G`$, let $`\mathcal F_g`$ be the common refinement generated by the most-Frobenii filter and the pullback of the neighborhood filter at $`g`$ along the Frobenius map. The same argument shows $`\mathcal F_g`$ is proper. Along it Frobenius tends to $`g`$ and every continuous scalar function of Frobenius tends to its value at $`g`$.

Discard finitely many places: those above $`\ell`$, the fixed $`S`$ and its conjugate, and the original exceptional places for $`P`$. For every remaining prime-norm place $`w`$, all the approximating forms have their prescribed $`Q_\lambda(w)`$, and the original form has $`P(w)`$. The contractions of [§6](#proof-6) (finite fields of values and Hecke contractions) have scalar $`-1`$ away from $`\ell`$, so, taking the coefficient of degree $`a-1`$, they put

<a id="eq-pseed.5.4"></a>

```math
v(w)=\left(-[X^{a-1}]\iota_{\ell,*}P(w),\
\bigl(-[X^{a-1}]\iota_{\ell,*}Q_\lambda(w)\bigr)_\lambda\right)\in N.
\qquad\text{(pseed.5.4)}
```

Define $`v(w)`$ to be the unit of $`N`$ on the discarded places and on other places where [(pseed.5.4)](#eq-pseed.5.4) is not prescribed. Its first coordinate is always in $`L_f`$. Along $`\mathcal F_g`$, attachment of the seed and continuity show, for every fixed $`\lambda`$,

<a id="eq-pseed.5.5"></a>

```math
v_\lambda(w)\longrightarrow\mathrm{tr}\rho_\lambda(g).
\qquad\text{(pseed.5.5)}
```

Indeed the coefficient of $`X^{a-1}`$ in the characteristic polynomial of a rank-$`a`$ matrix is minus its trace. Attachment makes that coefficient difference arbitrarily small on the most-Frobenii filter, and continuity supplies convergence of the matrix trace. Each argument uses only finitely many seed conditions at a time when a basic product neighborhood is specified.

For fixed $`g`$, [(pseed.5.2)](#eq-pseed.5.2) and [(pseed.5.5)](#eq-pseed.5.5) imply that the first coordinate of $`v(w)`$ is Cauchy along $`\mathcal F_g`$. Given $`\delta>0`$, choose $`n`$ with $`\epsilon_n<\delta`$. The finite sum $`\sum_i c_{n,i}v_{n,i}(w)`$ converges; two sufficiently late first-coordinate values differ by at most the maximum of their two errors $`\epsilon_n`$ and the difference of these sums. Completeness of $`L_f`$ gives a limit $`T(g)\in L_f`$. Closedness of $`N`$ and convergence in each product coordinate give

<a id="eq-pseed.5.6"></a>

```math
\mathcal V(g)=\left(T(g),\bigl(\mathrm{tr}\rho_\lambda(g)\bigr)_\lambda\right)\in N
\qquad(g\in G).
\qquad\text{(pseed.5.6)}
```

In particular,

<a id="eq-pseed.5.7"></a>

```math
\left|T(g)-\sum_i c_{n,i}\mathrm{tr}\rho_{n,i}(g)\right|_\ell\le\epsilon_n
\quad\text{uniformly in }g.
\qquad\text{(pseed.5.7)}
```

The finite sums are continuous, so their uniform limit $`T`$ is continuous. The ordinary neighborhood proof of continuity of a uniform limit applies in $`k`$ once the limit exists; completeness of $`k`$ is unnecessary.



<a id="proof-93-part-5e"></a>

#### 5e. Reconstructing a trace-nondegenerate rank-$`a`$ representation inline

First $`T`$ satisfies every polynomial identity that holds for traces of rank-$`a`$ representations of the abstract group $`G`$. Such an identity involves finitely many elements of $`G`$ and a polynomial $`D`$ in their traces. Substitute the tuples $`\mathcal V(g_j)`$ into [(pseed.5.3)](#eq-pseed.5.3). Every seed representation satisfies the identity, so every sum on the left is zero, and the right is $`D(T(g_1),\ldots,T(g_d))=0`$. Identities involving elements of the group algebra are included by expanding each of their finitely many trace words as a finite $`k`$-linear combination of traces at group elements. This also proves $`T(1)=a`$ and cyclicity.

For clarity, the algebraic reconstruction from these identities is given here directly. Let $`A_0=k[G]`$ and define the $`k`$-linear functional $`t:A_0\to k`$ by $`t(g)=T(g)`$. Cyclicity gives $`t(xy)=t(yx)`$. Let

```math
I=\{x\in A_0:t(xy)=0\text{ for all }y\in A_0\}.
```

It is a two-sided ideal: $`t((bx)y)=t(xyb)=0`$ and $`t((xb)y)=t(xby)=0`$. Thus $`B=A_0/I`$ has an induced cyclic functional $`t`$ with nondegenerate pairing $`(x,y)\mapsto t(xy)`$.

The algebra $`B`$ has dimension at most $`a^2`$. For any $`a^2+1`$ elements $`x_i,y_j\in A_0`$, the determinant $`\det(t(x_i y_j))`$ is a polynomial identity of rank-$`a`$ traces: in matrices, the pairing matrix factors through the $`a^2`$-dimensional matrix space. It therefore vanishes here. If $`a^2+1`$ classes $`x_i\in B`$ were linearly independent, their functionals $`y\mapsto t(x_i y)`$ would be independent by nondegeneracy. The map to $`k^{a^2+1}`$ formed by these functionals would be surjective, so suitable $`y_j`$ would give an invertible pairing matrix, a contradiction.

We next show that $`t`$ vanishes on every nilpotent element $`x\in B`$. Define $`p_m=t(x^m)`$ and define $`e_j`$ by the Newton recurrences, with $`e_0=1`$. For rank-$`a`$ matrices every $`e_j`$ with $`j>a`$ vanishes; these are polynomial trace identities for any chosen group-algebra lift of $`x`$, hence they hold here for every $`j>a`$. Equivalently, for $`E(z)=\sum_{j=0}^a(-1)^je_jz^j`$, the Newton recurrences give the formal-power-series identity

<a id="eq-pseed.5.8"></a>

```math
E'(z)=-E(z)\sum_{m\ge1}p_mz^{m-1}.
\qquad\text{(pseed.5.8)}
```

If $`x`$ is nilpotent, all sufficiently large $`p_m`$ vanish, so the sum on the right is a polynomial. If this polynomial were nonzero, the degree of the right side would be at least $`\deg E`$, whereas $`\deg E'<\deg E`$ (and if $`E`$ is constant the left side is zero). Since $`E(0)=1`$ and characteristic is zero, this is impossible. Thus every $`p_m=0`$, in particular $`t(x)=0`$.

The Jacobson radical of the finite-dimensional algebra $`B`$ is nilpotent. If $`x`$ is in that radical, then $`xy`$ is in it and is nilpotent for every $`y\in B`$; the preceding paragraph gives $`t(xy)=0`$ for every $`y`$. Nondegeneracy implies $`x=0`$. By the finite-dimensional semisimple algebra structure theorem over the algebraically closed field $`k`$,

```math
B\simeq\prod_{j=1}^r M_{d_j}(k).
```

A cyclic functional on a matrix block is a scalar multiple $`m_j\mathrm{tr}`$: off-diagonal matrix units are commutators, and diagonal units have the same value by cyclicity. For a primitive diagonal idempotent $`e`$ in this block, $`t(e^m)=m_j`$ for all $`m\ge1`$. Its $`(a+1)`$st elementary Newton polynomial is the polynomial $`\binom{m_j}{a+1}`$ in $`m_j`$ (the binomial formal-series identity, or the Newton recurrence, gives this directly). It vanishes by the trace identities. Hence

```math
m_j\in\{0,1,\ldots,a\}\subset k.
```

Nondegeneracy excludes $`m_j=0`$. Also $`t(1)=a`$ gives $`\sum_jm_jd_j=a`$ as an integer equality, since $`\mathbb N\hookrightarrow k`$ is injective. Take the standard representation of block $`j`$ with multiplicity $`m_j`$. Restrict the resulting action of $`B`$ on the $`a`$-dimensional direct sum to the units given by the images of $`g\in G`$. Choosing a basis gives a homomorphism

```math
R:G\longrightarrow\mathrm{GL}_a(k),\qquad \mathrm{tr}R(g)=T(g).
```

The images of $`G`$ span $`B`$, and the action is faithful because each $`m_j>0`$. Its trace pairing is exactly $`\sum_jm_j\mathrm{tr}(x_jy_j)`$, nondegenerate in characteristic zero. Thus $`R`$ is trace-nondegenerate.

Finally $`R`$ is continuous. Let $`S_R`$ be the finite-dimensional span of its matrices. Choose group elements $`h_1,\ldots,h_d`$ for which the functionals $`M\mapsto\mathrm{tr}(MR(h_j))`$ form a basis of $`S_R^*`$; such a finite choice exists by trace nondegeneracy and spanning by $`R(G)`$. Every matrix-entry functional on $`S_R`$ is a fixed linear combination of these. Applied to $`R(g)`$, these are the continuous functions $`T(gh_j)`$. Hence every matrix entry of $`R`$ is continuous; its values are invertible, so this proves continuity into $`\mathrm{GL}_a(k)`$ with its matrix topology.



<a id="proof-93-part-5f"></a>

#### 5f. Newton identities give attachment to the original system

For $`0\le j\le a`$, let $`D_j`$ be the polynomial over $`\mathbb Q\subset k`$ that expresses coefficient $`X^j`$ of the characteristic polynomial of an $`a\times a`$ matrix in the power traces $`\mathrm{tr}(A),\ldots,\mathrm{tr}(A^a)`$. Explicitly $`D_{a-r}=(-1)^re_r`$, where $`e_0=1`$ and

```math
r e_r=\sum_{m=1}^r(-1)^{m-1}e_{r-m}p_m\quad(1\le r\le a).
```

This is Newton's recurrence, valid in characteristic zero. Apply [(pseed.5.3)](#eq-pseed.5.3) to $`\mathcal V(g),\mathcal V(g^2),\ldots,\mathcal V(g^a)`$, observing that $`\rho_\lambda(g^m)=\rho_\lambda(g)^m`$ and likewise for $`R`$. It yields

<a id="eq-pseed.5.9"></a>

```math
\sum_i c_{n,i}[X^j]\det(XI-\rho_{n,i}(g))
\longrightarrow [X^j]\det(XI-R(g))
\qquad\text{(pseed.5.9)}
```

uniformly in $`g`$. There are only $`a+1`$ relevant coordinates, so these convergences hold with a common choice of $`n`$ for a given tolerance. The factorial denominators cause fixed constants in the error bounds in [(pseed.5.3)](#eq-pseed.5.3); their norms need not be at most one, but do not depend on $`n`$ or $`g`$.

At every good place $`w`$ used in [(pseed.5.4)](#eq-pseed.5.4), [§6](#proof-6) (finite fields of values and Hecke contractions) applied to any coefficient index $`j`$ also puts the tuple

```math
\bigl(-[X^j]\iota_{\ell,*}P(w),\
(-[X^j]\iota_{\ell,*}Q_\lambda(w))_\lambda\bigr)
\quad\text{in }N.
```

Thus [(pseed.5.2)](#eq-pseed.5.2) implies

<a id="eq-pseed.5.10"></a>

```math
\left|[X^j]\iota_{\ell,*}P(w)-\sum_i c_{n,i}[X^j]\iota_{\ell,*}Q_{n,i}(w)\right|_\ell\le\epsilon_n,
\qquad\text{(pseed.5.10)}
```

uniformly in those $`w`$ and $`j`$. Here we only need $`0\le j\le a`$; higher coefficients vanish by the degree-$`a`$ Hecke-polynomial definition.

Fix $`\eta>0`$. Choose $`n`$ so that the uniform errors in [(pseed.5.9)](#eq-pseed.5.9), for all $`0\le j\le a`$, and $`\epsilon_n`$ are at most $`\eta`$. Set $`C_n=\max(1,\max_i|c_{n,i}|_\ell)`$. For this **fixed finite** family, intersect their attachment conditions with tolerance $`\eta/C_n`$, and intersect with the cofinite good-place condition. This is a member of the most-Frobenii filter. On it, for every datum $`(w,A,s)`$ and $`0\le j\le a`$, write the original characteristic-polynomial error as the sum of:

1. the error of [(pseed.5.9)](#eq-pseed.5.9) at $`g=s`$;
2. $`\sum_i c_{n,i}`$ times the seed characteristic-polynomial errors;
3. the error of [(pseed.5.10)](#eq-pseed.5.10).

Each summand has norm at most $`\eta`$, including the middle term by the definition of $`C_n`$. The ultrametric inequality gives the required bound $`\eta`$. For $`j>a`$, both the rank-$`a`$ characteristic polynomial and the degree-$`a`$ original Hecke polynomial have coefficient zero. Thus the bound holds **for every natural coefficient index on the same filter member**. Continuity and trace nondegeneracy were proved in 5e, and the identity map $`G\to G`$ is open. These are all four parts of attachment, so $`R`$ is attached to $`P`$.



<a id="proof-93-part-6a"></a>

#### 6a. Trace equality for every attached representation

Let $`r:G\to\mathrm{GL}_a(k)`$ be **any** representation attached to this same $`P`$. Along each proper $`\mathcal F_g`$, its attachment condition and continuity imply

```math
-[X^{a-1}]\iota_{\ell,*}P(w)\longrightarrow\mathrm{tr}r(g).
```

The left side already converges to $`T(g)`$ by 5d. Uniqueness of limits in $`k`$ gives $`\mathrm{tr}r(g)=T(g)`$ for every $`g`$. In particular every two attached rank-$`a`$ representations have the same trace. This uses the attachment definition and the proper Frobenius refinements, not a uniqueness assertion about Galois representations. Below replace the first coordinate in [(pseed.5.6)](#eq-pseed.5.6) by $`\mathrm{tr}r(g)`$ for this arbitrary $`r`$.



<a id="proof-93-part-6b"></a>

#### 6b. Spherical hypothesis, local weights, and all local-theorem inputs

Now suppose the original $`f`$ is right invariant under $`K_u`$. Fix **arbitrarily** a valuation ring $`A`$ of $`\Omega`$ above $`u`$. We may make the approximating family above with $`u,\bar u\notin S`$. Here is the level check behind this point. The auxiliary places avoid the pair $`\{u,\bar u\}`$, so the entire integral subgroup supported on this pair lies in the original stabilizer, in both off-part conditions defining the approximation level, and in the kernel of the auxiliary character. Divide this direct factor out before taking a basic open product subgroup in $`K\cap\ker\chi`$, exactly as done for the preserved second auxiliary place in [§7](#proof-7) (simultaneous eigenforms at the same typed level). The exceptional set for that product subgroup may therefore be taken disjoint from $`u,\bar u`$. The same argument for Hecke stability in [§7](#proof-7) (simultaneous eigenforms at the same typed level) still applies. This makes every $`f_\lambda`$ spherical at $`u`$. Equivalently, this family can be chosen at the outset when $`f`$ is spherical. Rebuilding it here would not affect trace equality: every attached representation of $`P`$ has the limiting trace for this family as well.

Put $`J=\mathrm{jumps}(\kappa,a)`$. Every conditional seed $`\rho_\lambda`$ is good at $`A`$ and has the jumps attached to $`\mu_\lambda`$ there. These are exactly $`J`$ at $`A`$. To check rather than assume this, a local embedding $`L\in\mathrm{Emb}_\ell(A)`$ and a coefficient embedding represented by $`g\in\mathrm{Gal}(k/\mathbb Q_\ell)`$ give the complex embedding

```math
\tau=\iota_\ell^{-1}\circ g^{-1}\circ e_L|_E.
```

It induces the place-pair of $`u`$: $`g`$ preserves the $`\ell`$-adic valuation, and the definition of $`\mathrm{Emb}_\ell(A)`$ says the valuation pulled back by $`e_L`$ is $`A`$. The varying set $`T`$ of [§2](#proof-2) excludes embeddings inducing $`u`$ or $`\bar u`$. Therefore the infinite-place weight data entering the formula for $`J(\tau)`$ are unchanged: both the column multiplicities at every height and the determinant exponent coincide with those of $`\kappa`$. The rank parameter in the jump formula is the same $`a`$. This proves equality of the two multisets for every such $`L,g`$, hence proves the required equality of all their jump multiplicities. We do **not** assert that the two weight functions agree at every global complex embedding; only their restrictions relevant to $`A`$ enter this conclusion.

Apply the exact statement of [the local trace-limit theorem](grh_local_clauses_of_trace_limit.md) with:

* target representation the arbitrary $`r`$ of 6a;
* both relations $`R`$ and $`R'`$ equality on $`\mathbb N`$;
* index set $`\mathbb N_{\ge1}`$ and its proper filter at infinity;
* finite fiber $`I_n`$, coefficients $`c_{n,i}`$, representations $`\rho_{n,i}`$;
* $`J'_{n,i}=J`$ as a function on **all** embeddings $`E\to\mathbb C`$.

This last choice is legitimate: the theorem requires the assigned $`J'_{n,i}`$ to give the jumps of the representation **at $`A`$**; 6b establishes exactly that. It does not require the assignment to equal the global expression $`\mathrm{jumps}(\mu_{n,i},a)`$ at irrelevant embeddings. It follows that conditions 1–3 of that theorem hold (continuity, goodness at $`A`$, and equality of local jump multiplicities). Its condition 4 holds by its second alternative: every seed has jumps $`J`$ at $`A`$, even though the index set is infinite. Condition 5 is [(pseed.5.7)](#eq-pseed.5.7) together with trace equality from 6a.

We verify the complete quantified condition 6 next. Evaluate [(pseed.5.7)](#eq-pseed.5.7) at the group identity. Every seed and the target have rank $`a`$, so

```math
a\sum_i c_{n,i}\longrightarrow a.
```

Since $`a>0`$ and $`k`$ has characteristic zero, divide by the nonzero scalar $`a`$ to obtain $`\sum_i c_{n,i}\to1`$. This remains valid if $`\ell\mid a`$; division by $`a`$ is continuous and only changes the tolerance by a fixed factor. Fix any global embedding $`\tau:E\to\mathbb C`$, any integer $`z`$, any family of natural numbers $`x_{n,i}`$, and $`N_0\in\mathbb N`$ as in condition 6. Let $`m=\mathrm{mult}_{J(\tau)}(z)`$. Its equality-relation premise forces $`x_{n,i}=m`$ for every $`n,i`$. Therefore

```math
\sum_i c_{n,i}x_{n,i}=m\sum_i c_{n,i}\longrightarrow m.
```

If these same sums tend to $`N_0`$ in $`k`$, uniqueness of limits and injectivity $`\mathbb N\hookrightarrow k`$ imply $`N_0=m`$. This is precisely the equality-relation conclusion of condition 6, for **every** $`\tau,z,(x_{n,i}),N_0`$ required there.

The local theorem consequently makes $`r`$ good at $`A`$ and gives exactly $`J`$ as its jumps at $`A`$. Its goodness conclusion already includes triviality on inertia when $`\ell`$ is a unit in $`A`$ and crystallinity for every permitted local embedding, according to the exact good-at definition.



<a id="proof-93-part-6c"></a>

#### 6c. Uniform coefficient-weighted traces and arbitrary killing polynomial

Fix **any** polynomial $`Q\in\mathbb C[X]`$ for which the original spherical form $`f`$ has Hecke polynomial $`Q`$ at $`u`$; it need not be the originally assigned value $`P(u)`$. Fix **any** geometric Frobenius $`s`$ at $`A`$. The splitting hypothesis on the quadratic place, and [§1](#proof-1) (splitting and auxiliary places), ensure $`u\ne\bar u`$. For each $`\lambda`$, take $`Q^u_\lambda=Q_\lambda(u)`$. Since $`u,\bar u\notin S`$ by [§93.6b](#proof-93-part-6b), the simultaneous eigenform condition for $`f_\lambda`$ supplies this polynomial at the split place $`u`$. It is monic of degree $`a`$, as is $`Q`$, because the forms are nonzero. The full conditional seed spherical clause says that $`\iota_{\ell,*}Q^u_\lambda`$ annihilates $`\rho_\lambda`$ at $`(A,s)`$ with the full local polynomial-annihilation quantifiers.

For each coefficient index $`j`$, [§6](#proof-6) (finite fields of values and Hecke contractions) gives a nonzero scalar $`\beta_j`$ and a norm contraction with simultaneous eigenvalue tuple

<a id="eq-pseed.6.1"></a>

```math
W_j=\left(\beta_j[X^j]\iota_{\ell,*}Q,\
\bigl(\beta_j[X^j]\iota_{\ell,*}Q^u_\lambda\bigr)_\lambda\right)\in N.
\qquad\text{(pseed.6.1)}
```

The intertwining needed at $`u`$ holds for every selected comparison matrix: the supported tuple has identity components on $`T`$, and the unchanged factors on $`T^c`$ are the same representation. This is the exact matrix cancellation proved in [§5](#proof-5) (passing from compact coefficients to forms)–[§6](#proof-6) (finite fields of values and Hecke contractions). Thus [(pseed.6.1)](#eq-pseed.6.1) remains valid even when $`u\mid\ell`$; we do not replace $`\beta_j`$ by $`-1`$ there. For $`j>a`$ all coefficients vanish and the zero contraction suffices, with $`\beta_j=-1`$.

Apply [(pseed.5.3)](#eq-pseed.5.3) with the two tuple-valued inputs $`W_j`$ and $`\mathcal V(g)`$ and with polynomial $`D(X,Y)=\beta_j^{-1}XY`$. It gives

<a id="eq-pseed.6.2"></a>

```math
\sum_i c_{n,i}[X^j]\iota_{\ell,*}Q^u_{n,i}\ \mathrm{tr}\rho_{n,i}(g)
\ \longrightarrow\
[X^j]\iota_{\ell,*}Q\ \mathrm{tr}r(g)
\qquad\text{(pseed.6.2)}
```

uniformly over all $`g\in G`$, for every $`j\in\mathbb N`$. This is stronger than multiplying separate pointwise convergences; it follows from membership of their product tuples in $`N`$. Its explicit error bound is $`|\beta_j^{-1}|_\ell\epsilon_n`$, and $`\beta_j`$ is fixed for that index.

Use the polynomial part of the local trace-limit theorem with target polynomial $`\iota_{\ell,*}Q`$, family $`\iota_{\ell,*}Q^u_{n,i}`$, and degree bound $`a+1`$. Their degrees are $`a< a+1`$, their required annihilation clauses hold by the seed assumption for the chosen $`A,s`$, and every coefficient-weighted uniform convergence is [(pseed.6.2)](#eq-pseed.6.2). Thus $`\iota_{\ell,*}Q`$ annihilates $`r`$ at $`(A,s)`$. By the theorem's stated conclusion and the definition of the full local polynomial-annihilation predicate, this includes both ordinary matrix annihilation when $`\ell`$ is a unit in $`A`$ and the potentially crystalline linear-Frobenius annihilation for **every** permitted local embedding and **every** Frobenius exponent satisfying its residue-action condition. No extra restriction on these embeddings or exponents was imposed in this application.

All choices were arbitrary in the order required by spherical compatibility: first arbitrary $`P,\kappa,f`$; then any attached $`r`$; assuming $`f`$ is spherical at $`u`$, any valuation ring $`A`$ above $`u`$; then any spherical Hecke polynomial $`Q`$ of that same $`f`$ and any geometric Frobenius $`s`$ at $`A`$. Thus goodness, the original jumps with parameter $`a`$, and the full killing clause hold for every attached representation, not only for the constructed $`R`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AvatarCompatibility.lean#L32-L103)

```lean
lemma sphericalCompat_of_split {ℓ E a D} [ThePrime ℓ] [PadicIso ℓ] [Field E] [CMType E]
  [EmbeddedNumberField E] [StablyUnram E] (ha : Odd a) [HasQuadSubfield D E] {u} (sp : ∀ v,
  ↑ℓ ∈ v.1 ∨ v = u → IsSplitPrimeToDisc (v.below (QuadField D))) :
  SphericalCompat E (Fin a) a u
```
