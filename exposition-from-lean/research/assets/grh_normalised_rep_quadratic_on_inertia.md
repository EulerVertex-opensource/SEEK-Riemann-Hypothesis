---
type: lemma
title: "A quadratic identity for the normalised representation on inertia"
status: draft
source:
  kind: note
depends_on: [grh_chi_one_inv_spec, grh_local_clauses_of_conj_place, grh_is_conj_self_dual_of_attached, grh_avatar_conj_gal_mul, grh_exists_is_tame_exponent, grh_is_labelled_at_avatar, grh_is_labelled_at, grh_has_parahoric_type_has_product_label, grh_omega_eq_one_of_not_is_chosen, grh_level_norm_mem_and_not_mem_of_mem_q, grh_as_algebra_hom_eq_sum]
uses_definitions: [grh_is_apt, grh_is_auxiliary, grh_bad_places, grh_std_space_2, grh_aux_pair_kappa, grh_aux_pair_det_exp, grh_attached, grh_has_parahoric_type, grh_normalised_rep, grh_is_finite_type_at, grh_poly_kills_at, grh_conj_gal_2, grh_faithful_char, grh_padic_iso, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_data_twist, grh_data_level_places, grh_space_forms, grh_most_frobenii, grh_inv_avatar, grh_chi_one_inv, grh_pi_g_bar, grh_label_char, grh_char_name, grh_is_tame_exponent, grh_is_labelled_at_2, grh_label_idem, grh_places_dividing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "normalisedRep_quadratic_on_inertia"
  module: "New.Selmer.LabelledColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LabelledColumns.lean"
  lines: "130-155"
  statement_hash: "41949e17797f"
  proof_hash: "9ad6b4f6aced"
---

## Statement

Let $`\ell`$ be a prime, fix the [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$, and let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the CM field of $`D`$, with its prescribed embedding in $`\Omega=\overline{\mathbb Q}`$, and put $`G_E=\mathrm{Gal}(\Omega/E)`$. Write $`g_0,g_1`$ for the two level primes of $`D`$, $`N`$ for its chosen level prime, $`m`$ for its number of theta lifts, $`r_D`$ for its row rank and $`t=5r_D`$ for its auxiliary rank parameter. <!-- lean-cleanup: notation clash --> Let $`r,n`$ be finite index sets with $`n`$ nonempty, let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$, and let $`\vartheta\in\mathrm{Twist}`$ be a [twist](../definitions/grh_data_twist.md) of $`D`$. Write $`Q=Q_\vartheta`$ for its modulus set. The twist has weight zero and tame characters $`\psi^\vartheta_w`$ that are nontrivial precisely at $`w\in Q`$. Write $`k_w`$ for the residue field at $`w`$ and $`q_w=|k_w|`$.

Let $`c=(c_i)_{i\in I_{\mathrm{ch}}}`$, indexed by the chosen indices of $`O`$, with $`c_i\in k_{w^{\mathrm{ch}}_i}[X]`$. Assume that $`O`$ and $`c`$ are [apt](../definitions/grh_is_apt.md) for $`\vartheta`$. Thus the level-places datum of $`O`$ equals the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_\vartheta`$, and $`\psi^O_w=\omega_w^j\psi^\vartheta_w`$ for every $`w`$ and some natural number $`1\le j\le m`$, where $`\psi^O`$ is the residue character of $`O`$ and $`\omega_w`$ that of $`D`$. The ranks $`|r|`$ and $`|n|-|r|`$ are odd and are bounded above by $`r_D`$ and $`t`$, respectively. Each $`c_i`$ is monic and squarefree of degree $`|r|`$ with nonzero constant term, and the polynomial obtained by scaling its roots by the residue-field name of $`(\psi^O_{w^{\mathrm{ch}}_i})^{-1}`$ has no root at $`1`$. For each $`k\in\{0,1\}`$ there is a chosen index $`i`$ whose place contains $`g_k`$ and for which either $`|r|=r_D`$ and $`c_i`$ is a primitive label of degree $`|r|`$, or $`|r|=1`$ and $`c_i=X-1`$. A primitive label here is an irreducible label with a root of order $`q_w^{|r|}-1`$ at its place $`w`$. Also assume that $`Q`$ is [auxiliary](../definitions/grh_is_auxiliary.md) for the set $`\mathrm{Bad}=\mathrm{Bad}(D,\ell)`$ of [bad places](../definitions/grh_bad_places.md). Explicitly, for every $`w\in Q`$, the norm $`q_w`$ is prime, $`\bar w\notin Q`$, and both $`w`$ and $`\bar w`$ lie outside the set of places dividing $`\ell g_0g_1N`$.

Let $`f`$ be an algebraic modular form on the [standard definite hermitian space](../definitions/grh_std_space_2.md) $`I_n`$ of weight $`(\kappa_O,e_O)`$, where $`\kappa_O`$ is the [mixed weight](../definitions/grh_aux_pair_kappa.md) and $`e_O`$ the [determinant exponent](../definitions/grh_aux_pair_det_exp.md) of $`O`$. This is membership in the [space of forms](../definitions/grh_space_forms.md) $`\mathcal A_{(\kappa_O,e_O)}(I_n)`$, the space of functions on the finite adelic unitary group with open right stabiliser and the prescribed left equivariance under the rational unitary group. Let $`H\colon\Sigma_f\to\mathbb C[X]`$ be defined on the finite places of $`E`$ and let $`R\colon G_E\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ be a group homomorphism, with rows and columns indexed by $`n`$. Assume that $`f`$ is an eigenform for the Hecke polynomials $`H`$, meaning that $`f\ne0`$ and that at all but finitely many places $`w`$ of prime norm, $`w`$ is split and $`f`$ has spherical Hecke polynomial $`H(w)`$. Assume that $`R`$ is [attached](../definitions/grh_attached.md) to $`H`$ with the identity comparison map. In this attachment condition $`R`$ is continuous and the trace pairing on the linear span of its image is nondegenerate. For every real $`\eta>0`$, eventually along the [filter](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$ of most Frobenii, the characteristic polynomial of $`R(s)`$ and the polynomial obtained by applying $`\iota_\ell`$ to the coefficients of $`H(w)`$ differ in each coefficient by at most $`\eta`$ in the $`\ell`$-adic norm, where $`(w,A,s)`$ is a geometric Frobenius datum. Here eventuality means that every nonempty open subset of $`G_E`$ contains a nonempty open subset $`U`$ such that, for all but finitely many places $`w`$ of prime norm, the bound holds for every $`A`$ above $`w`$ and every geometric Frobenius $`s`$ at $`A`$ lying in $`U`$. The openness condition in the attachment is automatic for the identity map.

For every $`i\in I_{\mathrm{tw}}`$, the index set of the twist places of $`O`$, put $`w=w^{\mathrm{tw}}_i`$. Assume that $`f`$ has the following [parahoric type](../definitions/grh_has_parahoric_type.md) at the split place $`w`$. The block index of $`x\in n`$ is $`2`$ if $`x\in\mathrm{im}(u_O)`$, the image of the injection $`u_O\colon r\hookrightarrow n`$ of $`O`$, and $`1`$ otherwise. Block $`0`$ is empty, its character is trivial, and the vector assigned to the unique element of $`\mathrm{GL}_0(k_w)`$ is $`f`$. For every $`k\in\mathrm{GL}_n(\mathcal O_{E_w})`$ whose reduction is block upper triangular for these indices, right translation by $`\iota_w(k)`$, the image under the split-place embedding, sends $`f`$ to $`(\psi^O_w)^{-1}(\det \bar k_2)f`$, where $`\bar k_2`$ is the diagonal block of index $`2`$ in the reduction. The determinant of an empty block is $`1`$.

Let $`a=\psi_{\vartheta,\iota_\ell}`$ be the $`\ell`$-adic [avatar of the base change](../definitions/grh_inv_avatar.md) of $`\vartheta^{-1}`$. Let $`\chi_{O,\ell}^{-1}`$ be the [normalizing character](../definitions/grh_chi_one_inv.md) of $`O`$, the avatar of the algebraic Hecke character $`\mathrm{bc}((\upsilon|_{U(1)})^{-r_-})\upsilon^{|r|}|\cdot|^{|r|/2}`$, where $`\upsilon`$ is the prescribed splitting character and $`r_-`$ counts the negative signs of $`O`$. Put $`u(g)=\chi_{O,\ell}^{-1}(g)R(g)`$. Then for every $`g\in G_E`$ belonging to the inertia group of some valuation subring $`A`$ of $`\Omega`$ above some $`w\in Q\cup\bar Q`$, one has the following identity in the matrix algebra over $`\overline{\mathbb Q}_\ell`$ with indices $`n`$.

```math
\bigl(u(g)-a(g)I\bigr)\bigl(u(g)-I\bigr)=0.
```

## Proof

For $`s\in G_E`$, put $`p_s(X)=(X-a(s))(X-1)`$. We will show that if $`A`$ lies over $`w\in Q\cup\bar Q`$ and $`s\in I_A`$, then $`R`$ is [of finite type](../definitions/grh_is_finite_type_at.md) at $`A`$ and $`p_s`$ [annihilates](../definitions/grh_poly_kills_at.md) $`R`$ at $`(A,s)`$. At each such $`w`$, auxiliaryness implies $`\ell\notin w`$, since any place containing $`\ell`$ divides $`\ell g_0g_1N`$. By the criterion for natural numbers of valuation one at a place over a finite place, the multiplicative valuation of $`\ell`$ at $`A`$ is therefore $`1`$. Moreover, an $`\ell`$-adic embedding inducing $`A`$, an element of $`\mathrm{Emb}_\ell(A)`$, would identify $`A`$ with the pullback of the valuation ring of $`\overline{\mathbb Q}_\ell`$. The valuation of $`\ell`$ at that pullback is strictly less than $`1`$ by the valuation of the prime in the pulled-back $`p`$-adic valuation ring, a contradiction. Consequently, at such an $`A`$, the annihilation of $`R`$ at $`(A,s)`$ by a polynomial $`p`$ is equivalent to the ordinary matrix identity $`p(R(s))=0`$. The same observation applies to a one-dimensional representation.

First let $`w\in Q`$ and $`s\in I_A`$. The equality of level-place data in aptness identifies $`Q`$ with the image of the twist-place family, so choose $`i`$ with $`w=w^{\mathrm{tw}}_i`$. This place is split. By [the level norm membership and exclusion at tame places](grh_level_norm_mem_and_not_mem_of_mem_q.md), $`w`$ does not contain $`\overline{\pi_G}`$, the [complex conjugate](../definitions/grh_pi_g_bar.md) of $`\pi_G`$, and hence is outside the chosen places. Since [the residue character is trivial at every unchosen finite place](grh_omega_eq_one_of_not_is_chosen.md), $`\omega_w=1`$. The tame-part equality in aptness now gives $`\psi^O_w=\psi^\vartheta_w`$. Set $`\chi_0=1`$ and $`\chi_1=(\psi^\vartheta_w)^{-1}`$ for the two residue characters in the parahoric hypothesis. These two characters are distinct, since $`\psi^\vartheta_w`$ is nontrivial for $`w\in Q`$.

Apply [the passage from parahoric type to a product label](grh_has_parahoric_type_has_product_label.md) with the zero-dimensional block, the trivial action of $`\mathrm{GL}_0(k_w)`$ on the ambient space of functions, the identity linear map on that space, the vector $`f`$, and the polynomial $`1\in k_w[X]`$. The linear map is injective. The polynomial $`1`$ is a degree-zero label. Indeed it is monic and squarefree, with constant term $`1`$. Its [label character](../definitions/grh_label_char.md) $`\Xi_1`$ is the Hall algebra unit because $`c\mapsto\Xi_c`$ is a monoid homomorphism. This unit has value $`1`$ on the unique element of $`\mathrm{GL}_0(k_w)`$, whose similarity class has dimension zero. The formula for the label idempotent $`e_1`$ thus gives coefficient $`1`$ on that sole group element, so the idempotent acts as the identity and sends $`f`$ to the nonzero vector $`f`$. Scaling the roots of $`1`$ by the name of the trivial block-$`0`$ character leaves the polynomial $`1`$, which has no roots. Together with the distinctness of the two residue characters, this verifies the remaining hypotheses of the passage from parahoric type to a product label.

Let $`T=\omega_{k_w}`$ be the [chosen faithful multiplicative character](../definitions/grh_faithful_char.md) on $`\overline{k_w}`$, write $`x_j=\mathrm{name}_T(\chi_j)\in k_w^\times`$ for the [name](../definitions/grh_char_name.md) of $`\chi_j`$, $`j=0,1`$, and set $`d_0=|n\setminus\mathrm{im}(u_O)|`$ and $`d_1=|\mathrm{im}(u_O)|`$. Thus $`x_0=1`$. In the product label just obtained, the distinguished polynomial is $`1`$, its degree is zero, and the two block sizes are $`d_0,d_1`$, in that order. Applying [local–global compatibility for a product label at a split place](grh_is_labelled_at.md) to the form membership, eigenform property, attachment, product label, and place $`A`$ gives that $`R`$ is of finite type at $`A`$ and an inertia label for $`R`$ with exponent parameter $`0!=1`$ and residue polynomial

```math
L(X)=(X-x_0)^{d_0}(X-x_1)^{d_1}.
```

By [the existence of tame exponents](grh_exists_is_tame_exponent.md) with factorial input $`0`$, there is a natural number $`e`$ that is a [tame exponent](../definitions/grh_is_tame_exponent.md) of $`s`$ at $`A`$ (for $`T`$ and $`1`$). For $`x\in\{x_0,x_1\}`$ write $`\alpha_s(x)=\iota_\ell((T^e)(x))`$, using the inclusion of $`k_w`$ in its algebraic closure. The definition of being [tamely labelled](../definitions/grh_is_labelled_at_2.md), applied to this tame exponent and the roots of $`L`$ with multiplicity, shows that $`R`$ is annihilated at $`(A,s)`$ by

```math
P_s(X)=(X-1)^{d_0}\bigl(X-\alpha_s(x_1)\bigr)^{d_1},
```

since $`(T^e)(x_0)=(T^e)(1)=1`$.

The inverse weight-zero character $`\vartheta^{-1}`$ has tame character $`\chi_1`$ at $`w`$ and trivial tame character at $`\bar w`$, because $`\bar w\notin Q`$. Apply [the tame inertia label of the rank-one avatar at a split place](grh_is_labelled_at_avatar.md) with algebraic parameters $`(0,0)`$ and exponent parameter $`1`$. It gives the inertia label $`X-x_1`$ for the one-dimensional representation with value $`a(s)`$. Using the same tame exponent $`e`$, it gives the local annihilation condition for $`X-\alpha_s(x_1)`$. The valuation of $`\ell`$ at $`A`$ is $`1`$, so evaluation on the one-dimensional matrix yields $`a(s)=\alpha_s(x_1)`$. Hence every root of $`P_s`$ is a root of $`p_s`$, including when $`a(s)=1`$ or a block has size zero. Because $`R`$ is of finite type at $`A`$ and the valuation of $`\ell`$ at $`A`$ is $`1`$, there is an identity neighborhood $`U`$ in the Krull topology of $`G_E`$ such that $`R(t)=I`$ for every $`t\in U\cap I_A`$. Since $`U`$ contains an open subgroup of finite index in $`G_E`$ and $`s\in I_A`$, there is a positive integer $`k`$ with $`s^k\in U\cap I_A`$, so $`R(s)^k=R(s^k)=I`$. Both $`X^k-1`$ and $`P_s`$ therefore annihilate $`R(s)`$, and hence so does their greatest common divisor $`h=\gcd(X^k-1,P_s)`$ in $`\overline{\mathbb Q}_\ell[X]`$. Because $`\mathrm{char}(\overline{\mathbb Q}_\ell)=0`$ and $`k\ge 1`$, the polynomial $`X^k-1`$ has no repeated roots, so its divisor $`h`$ splits over the algebraically closed field $`\overline{\mathbb Q}_\ell`$ into distinct linear factors. Every root of $`h`$ is a root of $`P_s`$ and thus a root of $`p_s`$, so $`h`$ divides $`p_s`$ in $`\overline{\mathbb Q}_\ell[X]`$, which yields $`p_s(R(s))=0`$. Since $`\mathrm{Emb}_\ell(A)`$ is empty, the matrix identity shows that $`p_s`$ annihilates $`R`$ at $`(A,s)`$. This proves both local conditions at all places above $`Q`$.

Now let $`w\in\bar Q`$ with $`w\notin Q`$ and let $`s\in I_A`$ at a place $`A`$ above $`w`$. The conjugate place $`\bar A`$ lies over $`\bar w\in Q`$ because the conjugate of a valuation subring lies over the conjugate finite place. Write $`g\mapsto g^{\mathsf c}`$ for [conjugation by the chosen complex conjugation](../definitions/grh_conj_gal_2.md). The element $`s'=(s^{-1})^{\mathsf c}`$ belongs to $`I_{\bar A}`$ by inversion in $`I_A`$ and since this conjugation carries $`I_A`$ onto $`I_{\bar A}`$. The case already proved supplies finite type at $`\bar A`$ and the annihilation of $`R`$ at $`(\bar A,s')`$ by $`p_{s'}`$. By [conjugate self-duality of a Galois representation attached to a Hecke eigenform](grh_is_conj_self_dual_of_attached.md), $`R`$ is conjugate self-dual in the sense needed by [the transfer of local conditions to a conjugate place](grh_local_clauses_of_conj_place.md). That lemma transfers the finite-type condition to $`A`$ and transfers the same polynomial $`p_{s'}`$ to $`((s')^{-1})^{\mathsf c}=s`$ at $`A`$. The last equality uses that $`g\mapsto g^{\mathsf c}`$ is a homomorphism and an involution. For the avatar of $`\vartheta^{-1}`$, [the cyclotomic product of an avatar and its complex conjugate](grh_avatar_conj_gal_mul.md) with algebraic parameters $`(0,0)`$ says $`a(g^{\mathsf c})a(g)=1`$ for every $`g\in G_E`$. Taking $`g=s^{-1}`$ gives $`a(s')=a(s)`$, because $`a`$ is a character with nonzero values. Thus $`p_{s'}=p_s`$, proving the desired local conditions at the conjugate places.

Finally, take any $`s`$ in the stated union of inertia groups and choose $`w,A`$ witnessing its membership. Since $`s^{-1}\in I_A`$, it is a $`q_w^0`$-Frobenius at $`A`$, with $`q_w^0=1`$. Applying [the Frobenius values of the inverse normalizing character away](grh_chi_one_inv_spec.md) from $`\ell`$ with $`k=0`$ and $`\ell\notin w`$ gives $`\chi_{O,\ell}^{-1}(s)=1`$. Thus $`u(s)=R(s)`$. The ordinary matrix-evaluation clause of the annihilation of $`R`$ at $`(A,s)`$ by $`p_s`$ now gives the required identity, since scalar polynomial coefficients act by scalar multiples of $`I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LabelledColumns.lean#L130-L155)

```lean
/-- For apt data with Q auxiliary, let R be attached to an eigenform of parahoric type (1,
ψ_w⁻¹) at each w in Q. Then u = Rχ₁⁻¹ satisfies (u − a)(u − 1) = 0 on inertia above Q ∪ Q̄,
a the avatar of ϑ⁻¹. -/
lemma normalisedRep_quadratic_on_inertia [Nonempty n] (hc : IsApt O c ϑ) (hQ :
  IsAuxiliary (badPlaces D ℓ) ϑ.Q) {f : (stdSpace _ n).forms (O.κ, O.detExp)} {H R} (he :
  IsEigenform f.1 H) (h : Attached H R) (p : ∀ i, HasParahoricType f.1 (O.apart.2 _ (.inr i))
  (ρ := Empty) .ofIsEmpty (if · ∈ Set.range O.incl then 2 else 1) 1 ![1, (O.ψ _)⁻¹] fun _ ↦ f) :
  ∀ g ∈ inertiaAbove (.conjClosure ϑ.Q),
  ((normalisedRep O R g).1 - ϑ.invAvatar g • 1) * ((normalisedRep O R g).1 - 1) = 0 := by
  rintro s ⟨w, hv, A, hA, hs⟩
  have : ↑ℓ ∉ w.1 := by grind [placesDividing]
  suffices IsFiniteTypeAt R A ∧ PolyKillsAt R A s ((X - C (ϑ.invAvatar s)) * (X - 1)) by
    simp_all [Units.smul_def, chiOneInv_spec hA _ 0 (inv_mem hs), PolyKillsAt,
      hA.valuation_natCast_eq_one_iff]
  wlog hw : w ∈ ϑ.Q generalizing w A s
  refine (this (conjGal s⁻¹) _ ?_ _ hA.conjPlace_star ?_ ?_ ?_).elim fun a q ↦
    cast ?_ ((local_clauses_of_conjPlace (isConjSelfDual_of_attached he h) a).imp_right
    (·.2 _ ?_ _ q)) <;> simp_all [eq_inv_of_mul_eq_one_left (avatar_conjGal_mul _ 0 0 s)]
  obtain ⟨⟨i, rfl⟩ : ∃ i, O.twistPlace i = w, y, G, -⟩ := hc.1 ▸ ⟨⟨_, hw⟩, rfl⟩,
    (exists_isTameExponent (faithfulChar (ResField w)) hA _).2 s hs
  have := isLabelledAt_avatar ϑ.hasWeight.inv 0 0 (by simp_all [ϑ.1.5, ϑ.1.6]) (by grind) G
  refine (h.isLabelledAt f.2 he (HasParahoricType.hasProductLabel (χ := ![1, _⁻¹]) (σ := 1)
    (c := 1) 1 (by tauto) ?_ (by simpa [congrFun hc.tame_part_eq.choose_spec.2 _,
    D.omega_eq_one_of_not_isChosen (D.levelNorm_mem_and_notMem_of_mem_Q _ ‹_›).2.1] using! p i)
    ?_ ?_) hA).elim fun F b ↦ ⟨F, (F.aeval_eq_zero_of_roots · hs (b.2 G).1 _ ?_),
    absurd ?_ (‹PadicPlaceEmbedding ..›.inducesPlace.1.1 ▸
    valuation_comap_intQpBar_lt_one _).ne⟩ <;> open Calc in simp_all [or_imp,
    hA.valuation_natCast_eq_one_iff, PolyKillsAt, he.1, algebraMap_eq_diagonal, funext_iff,
    labelIdem, IsLabel, asAlgebraHom_eq_sum, Hall.evalGL, ϑ.psi_ne_one]
```
