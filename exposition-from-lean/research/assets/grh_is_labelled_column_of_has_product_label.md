---
type: lemma
title: "Labelled columns from eigenforms with product labels"
status: draft
source:
  kind: note
depends_on: [grh_is_labelled_at, grh_is_conj_self_dual_of_attached, grh_spherical_compat_std, grh_local_clauses_of_conj_place, grh_is_good_at_iff, grh_is_chosen_chosen_place, grh_gap_inst_weil_data_e]
uses_definitions: [grh_is_apt, grh_std_space_2, grh_attached, grh_has_product_label, grh_faithful_char, grh_is_labelled_column, grh_jumps, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_data_twist, grh_data_level_places, grh_data_omega, grh_char_name, grh_weyl_index, grh_has_hecke_poly_at, grh_most_frobenii, grh_has_label_2, grh_label_char, grh_is_finite_type_at, grh_has_jumps_at, grh_is_good_at, grh_is_tame_exponent, grh_poly_kills_at, grh_is_killed_by, grh_is_conj_self_dual, grh_is_labelled_at_2, grh_spherical_compat, grh_is_column, grh_data_e, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isLabelledColumn_of_hasProductLabel"
  module: "New.Selmer.LabelledColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LabelledColumns.lean"
  lines: "187-197"
  statement_hash: "36e219dfa319"
  proof_hash: "2dc2d0f046ff"
---

## Statement

Let $`\ell`$ be prime and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$. Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`E`$ be the CM field of $`D`$, with its given CM type and embedding in the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Write $`g_0,g_1`$ for the level primes of $`D`$, and $`r_D`$, $`t_D`$ and $`m_D`$ for its row rank, its auxiliary rank parameter and its number of theta lifts. <!-- lean-cleanup: notation clash --> Let $`r,n,m`$ be finite indexing sets and put $`a=|r|`$ and $`M=|m|`$. Take an [auxiliary pair](../definitions/grh_aux_pair_2.md) $`O`$ for $`(E,r,n)`$ and a [twist](../definitions/grh_data_twist.md) $`\vartheta`$ of $`D`$. Write $`I=I_{\mathrm{ch}}`$ for the index set of the chosen places of $`O`$, $`w_i=w^{\mathrm{ch}}_i`$ for the chosen places, $`k_i=k_{w_i}`$ for their residue fields, and $`T_i=\omega_{k_i}\colon\overline{k}_i\to\mathbb C`$ for the [chosen faithful multiplicative character](../definitions/grh_faithful_char.md).

Let $`c=(c_i)_{i\in I}`$ be a family with $`c_i\in k_i[X]`$, let $`R\colon\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_m(\overline{\mathbb Q}_\ell)`$ be a group homomorphism, and let $`S`$ be any set of finite places of $`E`$. Let $`d=(d_i)_{i\in I}`$ be another family with $`d_i\in k_i[X]`$. Assume that $`O`$ and $`d`$ are [apt](../definitions/grh_is_apt.md) for $`\vartheta`$. Thus the level-place datum of $`O`$ equals the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_{\vartheta^{\mathrm{tame}}}`$ of $`D`$ for the tame character $`\vartheta^{\mathrm{tame}}`$ of $`\vartheta`$, and $`\psi^O_w=\omega_w^j\psi^\vartheta_w`$ for every finite place $`w`$, for some integer $`1\le j\le m_D`$, where $`\psi^O`$ and $`\psi^\vartheta`$ are the residue characters of $`O`$ and $`\vartheta`$ and $`\omega_w`$ is the [residue character](../definitions/grh_data_omega.md) of $`D`$. Both $`a`$ and $`|n|-a`$ are odd, with $`a\le r_D`$ and $`|n|-a\le t_D`$. Each $`d_i`$ is monic and squarefree of degree $`a`$ with nonzero constant term. For each $`j\in\{0,1\}`$, some $`w_i`$ lies over $`g_j`$ and satisfies either $`a=r_D`$ with $`d_i`$ irreducible and having a root of multiplicative order $`|k_i|^a-1`$ in $`\overline{k}_i`$, or $`a=1`$ with $`d_i=X-1`$. For each $`i`$, scaling the roots of $`d_i`$ by the inverse of the unit $`\mathrm{name}_{T_i}(\psi^O_{w_i})`$ [naming](../definitions/grh_char_name.md) the residue character $`\psi^O_{w_i}`$ gives a polynomial without the root $`1`$.

Let $`\kappa=(\kappa_1,\kappa_2)`$ be a weight, where $`\kappa_1`$ assigns a function $`\mathbb N\to\mathbb N`$ and $`\kappa_2`$ an integer to each infinite place of $`E`$. Let $`f\colon G_f(E,m)\to(I_{m,\kappa_1}\to\mathbb C)`$, where $`I_{m,\kappa_1}`$ is the [Weyl index set](../definitions/grh_weyl_index.md), let $`s\in\mathbb N`$, and let $`H`$ assign a polynomial in $`\mathbb C[X]`$ to every finite place of $`E`$. Assume that $`f`$ belongs to the space of algebraic modular forms of weight $`\kappa`$ on the [standard definite space](../definitions/grh_std_space_2.md) $`I_m`$ of rank $`M`$, that $`f`$ is an eigenform for the Hecke polynomials $`H`$, and that $`R`$ is [attached](../definitions/grh_attached.md) to $`H`$ with the identity comparison map. The eigenform condition means that $`f\ne0`$ and that all but finitely many finite places of prime norm are split and $`f`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`H(v)`$ at them. Attachment requires continuity, nondegeneracy of the trace pairing on the span of $`R(\mathrm{Gal}(\Omega/E))`$, and, for every $`\eta>0`$, coefficientwise distance at most $`\eta`$ between the characteristic polynomial at geometric Frobenius and $`\iota_\ell H(v)`$ eventually along the [filter](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$ of most Frobenii.

Write $`B_g`$ for the places above $`g_0`$ or $`g_1`$, $`B_\ell`$ for the places above $`\ell`$, and $`C=\{w_i:i\in I\}\cup\{\bar w_i:i\in I\}`$. Assume that for every finite place $`v\notin S\setminus(B_\ell\cup B_g)`$, if $`v\notin C`$ then $`f`$ is spherical at $`v`$. Here spherical means fixed under right translation by the subgroup of the standard integral compact whose components away from $`v`$ and $`\bar v`$ are the identity.

Let $`I_s=\{0,\ldots,s-1\}`$ and $`t\colon I_s\to\mathbb N`$. Assume that for each $`i\in I`$, $`f`$ [has a product label](../definitions/grh_has_product_label.md) of degree $`a`$ at the split place $`w_i`$, with faithful character $`T_i`$, polynomial $`c_i`$, the trivial multiplicative character in every slot, and ranks $`t(j)`$. This means $`c_i`$ is monic and squarefree of degree $`a`$ with nonzero constant term, the polynomial $`c_i\prod_{j\in I_s}(X-1)`$ is separable, and $`a+\sum_{j\in I_s}t(j)=M`$. The local label that $`f`$ [has](../definitions/grh_has_label_2.md) is the restriction to $`\mathrm{GL}_m(k_i)`$ of the Hall induction product of the Green [label function](../definitions/grh_label_char.md) $`\Xi_{c_i}`$ (formed with $`T_i`$) and the rank-$`t(j)`$ part of the trivial determinant character for each $`j\in I_s`$. Assume $`m`$ is nonempty.

Then $`R`$ is a [labelled column](../definitions/grh_is_labelled_column.md) for $`O`$ with rank parameter $`M`$, jump family $`J=J_{\kappa,M}`$ (the [multisets of jumps](../definitions/grh_jumps.md)), level $`S`$, and label $`p_i=c_i(X-1)^{\max(M-a,0)}`$ at $`w_i`$. More explicitly, the conclusion consists of the following conditions.

1. The representation $`R`$ is continuous and its trace pairing on the linear span of its image is nondegenerate. For every $`\sigma\in\mathrm{Gal}(\Omega/E)`$ it satisfies

   $`\displaystyle \mathrm{tr}R(\sigma^c)=\chi_{\ell,\overline{\mathbb Q}_\ell}^{-1}(\sigma)^{M-1}\mathrm{tr}R(\sigma^{-1}),`$

   where $`\sigma^c`$ is conjugation by the chosen complex conjugation on $`\Omega`$ and $`\chi_{\ell,\overline{\mathbb Q}_\ell}^{-1}`$ is the inverse $`\ell`$-adic cyclotomic character.

2. For every finite place $`v\notin S\setminus(B_\ell\cup B_g)`$ and every valuation subring $`A`$ of $`\Omega`$ lying over $`v`$, $`R`$ is [of finite type](../definitions/grh_is_finite_type_at.md) at $`A`$ and [has Hodge–Tate jumps](../definitions/grh_has_jumps_at.md) $`J`$ there. If $`v\notin B_g`$, it is also [good](../definitions/grh_is_good_at.md) at $`A`$. Finite type requires triviality on inertia in a neighbourhood of the identity when $`\ell`$ has valuation $`1`$ at $`A`$, and potential crystallinity along every $`\ell`$-adic place embedding inducing $`A`$. Goodness requires triviality on all inertia when $`\ell`$ has valuation $`1`$ at $`A`$, and crystallinity along every such embedding. The jump condition specifies the Hodge–Tate multiplicities for each compatible embedding. For a complex embedding $`\tau`$ inducing the infinite place $`u`$, the multiset $`J(\tau)`$ has one entry for each $`1\le j\le M`$. With $`\lambda_j=\kappa_2(u)+\sum_{j\le h< M}\kappa_1(u)(h)`$, the entry is $`j-1-\lambda_j`$ if $`\tau=\Phi(u)`$ is the chosen CM embedding and $`\lambda_j+M-j`$ otherwise.

3. For every $`i\in I`$, every valuation subring $`A`$ of $`\Omega`$, every $`\sigma\in\mathrm{Gal}(\Omega/E)`$ and every $`e\in\mathbb N`$ that is a [tame exponent](../definitions/grh_is_tame_exponent.md) of $`\sigma`$ at $`A`$ (for $`w_i`$, $`T_i`$ and $`a!`$), the polynomial

   $`\displaystyle Q_{i,e}(X)=\prod_{x\text{ a root of }p_i\text{ in }\overline{k}_i}\bigl(X-\iota_\ell((T_i^e)(x))\bigr)`$

   [annihilates](../definitions/grh_poly_kills_at.md) $`R`$ at $`(A,\sigma)`$, with roots counted with multiplicity. In particular, the tame-exponent relation requires $`A`$ to lie over $`w_i`$ and $`\sigma`$ to belong to its inertia group. The annihilation condition requires $`Q_{i,e}(R(\sigma))=0`$ when $`\ell`$ has valuation $`1`$ at $`A`$. It also requires, for every $`\ell`$-adic place embedding inducing $`A`$ and every Weil pair obtained from $`\sigma`$ through that embedding, that $`Q_{i,e}`$ [kills](../definitions/grh_is_killed_by.md) the corresponding element. This latter condition asserts potential crystallinity and polynomial annihilation of the corresponding linear Frobenius operator, with coefficients acting through the representation.

## Proof

By [conjugate self-duality of a Galois representation attached to a Hecke eigenform](grh_is_conj_self_dual_of_attached.md), the eigenform and attachment hypotheses give that $`R`$ is [conjugate self-dual](../definitions/grh_is_conj_self_dual.md) of weight $`M`$, which is the first condition.

By definition, the [CM field](../definitions/grh_data_e.md) of $`D`$ is the cyclotomic splitting field attached to the admissible parameter pair $`P`$ and the exponent of $`D`$, equipped with its CM type of embeddings over the quadratic field of $`P`$. By [Weil data on the cyclotomic field of the parameters](grh_gap_inst_weil_data_e.md), $`E`$ carries a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ for this CM type; we fix $`\mathcal W_E`$ for both local–global compatibility steps below.

Fix $`i\in I`$ and a valuation subring $`A`$ over $`w_i`$. The chosen places satisfy $`\bar w_i\ne w_i`$ by the apartness condition of a level-places datum. The character $`T_i`$ is faithful because $`k_i`$ is finite. Apply [local–global compatibility for a product label at a split place](grh_is_labelled_at.md) with $`\mathcal W_E`$, using the nonemptiness of $`m`$ and the modular-form, eigenform, attachment and product-label hypotheses at $`w_i`$. It gives finite type and jumps $`J`$ at $`A`$. It also gives that the polynomial label

```math
c_i\prod_{j\in I_s}\bigl(X-\mathrm{name}_{T_i}(1)\bigr)^{t(j)}
```

is [tamely labelled](../definitions/grh_is_labelled_at_2.md) at $`w_i`$ for the character $`T_i`$ and factorial parameter $`a!`$.

The map $`\mathrm{name}_{T_i}`$ is a multiplicative equivalence, so it sends the trivial character to the unit $`1`$, whose image as a constant polynomial is $`1`$. Multiplying the resulting powers of $`X-1`$ adds their exponents. The rank identity in the product-label hypothesis gives $`\sum_j t(j)=M-a`$ and $`M\ge a`$. Thus the polynomial label is exactly $`p_i`$. The local compatibility theorem gives a conjunction for each tame-exponent witness. Its first component is the annihilation of $`R`$ at $`(A,\sigma)`$ by the polynomial formed from the roots of $`p_i`$, and its second component is a determinant identity conditional on $`\ell`$ having valuation $`1`$ at $`A`$.

Now fix a finite place $`v\notin S\setminus(B_\ell\cup B_g)`$ and a valuation subring $`A`$ over $`v`$. If $`v\notin C`$, the spherical hypothesis applies. The local implication in [spherical local–global compatibility](grh_spherical_compat_std.md), unfolded using the definition of [spherical compatibility](../definitions/grh_spherical_compat.md), applies with $`\mathcal W_E`$ and the nonemptiness of $`m`$ to the given attached representation $`R`$ and gives goodness and jumps $`J`$ at $`A`$. The [characterization of goodness](grh_is_good_at_iff.md) gives finite type from goodness. This proves the required local conditions in this case.

If $`v=w_i`$ for some $`i`$, the product-label compatibility at $`A`$ already gives finite type and jumps $`J`$. Since [chosen level places lie above one of the two level primes](grh_is_chosen_chosen_place.md), applied to the equality of level-place data in the aptness hypothesis, $`w_i\in B_g`$. Hence the implication requiring goodness when $`v\notin B_g`$ holds.

In the remaining case $`v=\bar w_i`$ for some $`i`$. Conjugation on finite places is involutive, and since the conjugate of a valuation subring lies over the conjugate finite place, the conjugate $`\bar A`$ lies over $`w_i`$. Product-label compatibility there gives finite type and jumps $`J`$ at $`\bar A`$. Using conjugate self-duality, the first two conclusions of [the transfer of local conditions to a conjugate place](grh_local_clauses_of_conj_place.md) transport finite type and the jumps $`J_{\kappa,M}`$ to $`A`$. Since conjugation fixes each rational integer $`g_j`$, membership of $`g_j`$ in a prime ideal is equivalent to membership in its conjugate. Thus $`B_g`$ is conjugation invariant and $`v\in B_g`$, so the conditional goodness clause holds here as well. This proves all the local conditions of a [conjugate self-dual column of level](../definitions/grh_is_column.md) $`S`$.

Finally, fix arbitrary $`i,A,\sigma,e`$ as in the third condition. The tame-exponent witness supplies the hypothesis that $`A`$ lies over $`w_i`$. Apply the local product-label compatibility at this $`A`$ to the given witness. With the polynomial label identified above as $`p_i`$, its first component is exactly the annihilation of $`R`$ at $`(A,\sigma)`$ by $`Q_{i,e}`$. This gives the labelling condition for every $`i`$ and $`A`$. Together with the column conditions, it proves that $`R`$ is a labelled column.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LabelledColumns.lean#L187-L197)

```lean
/-- The representation attached to an eigenform of rank m, spherical at the places off S or above ℓg
that are neither chosen nor conjugate to a chosen place, and with label c_i (`HasProductLabel`) at
each chosen place, is a labelled column with labels c_i·(X − 1)^{m−r}. -/
lemma isLabelledColumn_of_hasProductLabel {d} (hc : IsApt O d ϑ) {κ f s H} (hf :
  f ∈ (stdSpace _ m).forms κ) (he : IsEigenform f H) (hR : Attached H R) (hK : ∀ v ∉ S \
  (placesDividing _ ℓ ∪ placesAboveG D), v ∉ (Set.range O.chosenPlace).conjClosure → f ∈ sphericalAt
  (rightRegular ℂ ..) v) {t : Fin s → ℕ} (h : ∀ i, HasProductLabel f (O.isConjApart_chosenPlace.2 i
  i) (faithfulChar (ResField (O.chosenPlace i))) (card r) (c i) 1 t) [Nonempty m] :
  IsLabelledColumn O (card m) (jumps κ (card m))
  (c · * (X - 1) ^ (card m - card r)) S R := have L i := (hR.isLabelledAt (A := ·) hf he (h i))
  ⟨⟨isConjSelfDual_of_attached he hR, fun v k A hA ↦ by grind [(sphericalCompat_std v hf he).2 hR,
    local_clauses_of_conjPlace (isConjSelfDual_of_attached he hR), !isChosen_chosenPlace hc.1,
    hA.conjPlace_star, isGoodAt_iff]⟩, fun i A _ _ H ↦ by simpa [Finset.prod_pow_eq_pow_sum, ← (h
    i).2.2.1] using ((L i A H.1).2.2 H).1⟩
```
