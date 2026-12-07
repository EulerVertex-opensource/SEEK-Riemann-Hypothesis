---
type: lemma
title: "Uniform annihilating polynomials for inertia at conjugate places"
status: draft
source:
  kind: note
depends_on: [grh_is_chosen_star_iff, grh_range_chosen, grh_local_clauses_of_conj_place, grh_is_label_root_pow_eq_one, grh_q_eq_g, grh_nat_le_of_has_log_bound, grh_exists_is_tame_exponent]
uses_definitions: [grh_is_apt, grh_is_chosen, grh_tame_generator, grh_is_labelled_column, grh_twisted_label, grh_poly_kills_at, grh_conj_gal_2, grh_places_above_g, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_char_name, grh_is_killed_by, grh_is_tame_exponent, grh_is_labelled_at_2, grh_is_conj_self_dual, grh_is_column, grh_is_finite_type_at, grh_closure_place, grh_fin_place, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_inertia_eigenvalues"
  module: "New.Selmer.LabelledColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LabelledColumns.lean"
  lines: "40-62"
  statement_hash: "903861f12eb1"
  proof_hash: "c27e65d26df4"
---

## Statement

Let $`\ell`$ be prime and fix a ring isomorphism $`\iota_\ell:\mathbb C\simeq\overline{\mathbb Q}_\ell`$. Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the CM field of $`D`$, let $`\Omega=\overline{\mathbb Q}`$ with the specified embedding of $`E`$, and put $`G=\mathrm{Gal}(\Omega/E)`$. Let $`r,n,m`$ be finite index types, $`O`$ an [auxiliary pair](../definitions/grh_aux_pair_2.md) over $`E`$ with index types $`r,n`$, and $`\vartheta`$ a twist of $`D`$. For each chosen index $`i\in I_{\mathrm{ch}}`$ of $`O`$, write $`w_i=w^{\mathrm{ch}}_i`$ for the chosen place, let $`k_{w_i}`$ be its residue field, and take $`c_i\in k_{w_i}[X]`$. Assume that $`O`$ and $`c`$ are [apt](../definitions/grh_is_apt.md) for $`\vartheta`$. Write $`\tilde c_i`$ for the [twisted label](../definitions/grh_twisted_label.md), the polynomial obtained by scaling the roots of $`c_i`$ by $`\mathrm{name}_{T_i}(\psi_{w_i})^{-1}`$, where $`T_i`$ is the specified faithful multiplicative character on the algebraic closure of $`k_{w_i}`$, $`\psi_{w_i}`$ is the tame character of $`O`$ at $`w_i`$, and $`\mathrm{name}_{T_i}`$ is the [name of a multiplicative character](../definitions/grh_char_name.md).

Let $`l\in\{0,1\}`$, put $`p=g(l)`$, where $`g`$ is the pair of level primes of $`D`$, and let $`v`$ be a finite place of $`E`$ whose prime ideal contains $`p`$. Let $`A\in\mathrm{Spv}(\Omega)`$ be a valuation subring of $`\Omega`$ that lies over $`v`$, and let $`t\in\mathbb N`$. Write $`I_A`$ for the inertia subgroup of $`G`$ at $`A`$, $`\bar A`$ for the conjugate place, and $`g\mapsto g^{\mathsf c}`$ for [conjugation](../definitions/grh_conj_gal_2.md) on $`G`$ by the chosen complex conjugation.

There exists $`\gamma\in I_A`$ such that, if $`v`$ is [chosen](../definitions/grh_is_chosen.md), then $`\gamma=\tau_A`$, the [chosen tame inertia generator](../definitions/grh_tame_generator.md) at $`A`$. For every $`s\in I_A`$ there is a multiset $`\mu`$ of $`\overline{\mathbb Q}_\ell`$ of cardinality $`|r|+t`$, counted with multiplicity, such that every $`y\in\mu`$ satisfies $`y\ne1`$ if $`t=0`$ and $`s=\gamma`$. Every $`y\in\mu`$ also satisfies

```math
y^{p^{|r|!}-1}=1,
\qquad
\exists d\in\mathbb N\quad 1\le d\le r_D\quad\text{and}\quad y^{p^d-1}=1,
```

where $`r_D`$ is the row rank of $`D`$. <!-- lean-cleanup: notation clash -->
For this same multiset, put

```math
Q_\mu(X)=\prod_{y\in\mu}(X-y).
```

For every group homomorphism $`R:G\to\mathrm{GL}_m(\overline{\mathbb Q}_\ell)`$, every $`k\in\mathbb N`$, every function $`J`$ from ring homomorphisms $`E\to\mathbb C`$ to multisets of integers, and every set $`S`$ of finite places of $`E`$, suppose $`R`$ is a [labelled column](../definitions/grh_is_labelled_column.md) for $`O,k,J,S`$ and the label family $`i\mapsto\tilde c_i(X)(X-1)^t`$. Then

```math
Q_\mu\text{ annihilates }R\text{ at }(A,s)
\quad\text{and}\quad
Q_\mu\text{ annihilates }R\text{ at }(\bar A,(s^{-1})^{\mathsf c}).
```

Here "$`Q`$ [annihilates](../definitions/grh_poly_kills_at.md) $`R`$ at $`(B,g)`$" requires $`Q(R(g))=0`$ if $`\ell`$ is a unit at $`B`$. It also requires that for every $`\ell`$-adic place embedding inducing $`B`$ and every Weil pair formed by the image of $`g`$ in the local Galois group and a natural-number Weil exponent, $`Q`$ [kills](../definitions/grh_is_killed_by.md) that element, at that exponent, on the restriction of $`R`$ to the decomposition group of $`B`$.

## Proof

First suppose $`v`$ is chosen. The equality of level-place data in the aptness of $`O`$ and $`c`$, and [the description of the range of the chosen-place projection](grh_range_chosen.md), give an index $`i`$ with $`w_i=v`$. Set $`\rho=|r|`$, let $`K=\overline{k_v}`$, and put $`T=T_i`$. The residue field has cardinality $`p`$ by [the absolute norm of a finite place above a designated prime](grh_q_eq_g.md). By aptness, $`c_i`$ is a label of degree $`\rho`$, and since scaling the roots by a nonzero scalar preserves labels, $`\tilde c_i`$ is monic and squarefree of degree $`\rho`$, with nonzero constant term. By aptness again, it has no root at $`1`$.

Take $`\gamma=\tau_A`$ and fix $`s\in I_A`$. Applying [the existence of tame exponents](grh_exists_is_tame_exponent.md) with input $`\rho`$ and the faithful character $`T`$ gives $`a\in\mathbb N`$ that is a [tame exponent](../definitions/grh_is_tame_exponent.md) of $`s`$ at $`A`$ for $`T`$ and $`\rho!`$. If $`s=\gamma`$, then $`\gcd(a,p^{\rho!}-1)=1`$. Let $`U`$ be the multiset of roots in $`K`$ of $`\tilde c_i(X)(X-1)^t`$, counted with multiplicity. This polynomial is monic of degree $`\rho+t`$ and splits over $`K`$, so $`U`$ has cardinality $`\rho+t`$. Define $`\mu`$ as the image multiset of $`U`$ under $`x\mapsto\iota_\ell(T(x)^a)`$. Mapping preserves the multiset cardinality, including when distinct roots have the same image.

For a root $`x`$ of $`\tilde c_i`$, [the roots of a label are roots of unity with bounded Frobenius periods](grh_is_label_root_pow_eq_one.md), so $`x^{p^{\rho!}-1}=1`$ and $`x^{p^d-1}=1`$ for some $`1\le d\le\rho`$. Aptness gives $`\rho\le r_D`$. Since $`x\ne0`$, the character on $`K^\times`$ and the isomorphism $`\iota_\ell`$ carry both power identities to $`y=\iota_\ell(T(x)^a)`$. If $`t=0`$ and $`s=\gamma`$, every $`x`$ in $`U`$ comes from $`\tilde c_i`$. If its image were $`1`$, injectivity of $`\iota_\ell`$ and faithfulness of $`T`$ would imply $`x^a=1`$. The multiplicative order of $`x`$ would divide both $`a`$ and $`p^{\rho!}-1`$, hence would be $`1`$. This contradicts the absence of the root $`1`$ in $`\tilde c_i`$. The other possible entries of $`U`$ are the $`t`$ copies of $`1`$ from $`(X-1)^t`$. Their images are $`1`$, so both power identities hold with $`d=1`$. This is in range because $`r_D`$ is a positive power of $`3`$ by the definition of an admissible datum.

Now take any $`R,k,J,S`$ satisfying the stated labelled-column condition. Apply its labelling clause at $`i,A`$ to the tame exponent $`a`$. Unfolding the definition of being [tamely labelled](../definitions/grh_is_labelled_at_2.md) shows that $`Q_\mu`$ annihilates $`R`$ at $`(A,s)`$, because its product uses exactly the images of the roots in $`U`$, with their multiplicities. The underlying column supplies the hypothesis that $`R`$ is [conjugate self-dual](../definitions/grh_is_conj_self_dual.md) of weight $`k`$. Also, $`v\in\mathcal P_{g_0g_1}`$, the set of [finite places above the two level primes](../definitions/grh_places_above_g.md), so $`v`$ lies outside $`S\setminus(\{w\mid\ell\}\cup\mathcal P_{g_0g_1})`$ for any $`S`$, where $`\{w\mid\ell\}`$ is the set of finite places dividing $`\ell`$. The local conditions of a [column](../definitions/grh_is_column.md) at $`v,A`$ then give that $`R`$ is [of finite type](../definitions/grh_is_finite_type_at.md) at $`A`$. Apply [the transfer of local conditions to a conjugate place](grh_local_clauses_of_conj_place.md) with target place $`\bar A`$. Its source place is $`\bar{\bar A}=A`$, and its polynomial clause sends the annihilation at $`A`$ for $`s`$ to the annihilation at $`\bar A`$ for $`(s^{-1})^{\mathsf c}`$ with the same polynomial. The construction of $`\mu`$ preceded the choice of $`R,k,J,S`$.

Finally suppose $`v`$ is not chosen. Its conjugate $`\bar v`$ still lies above $`p`$, since complex conjugation fixes the rational integer $`p`$. Since [complex conjugation interchanges chosen and unchosen places above each level prime](grh_is_chosen_star_iff.md), $`\bar v`$ is chosen, and since the conjugate of a valuation subring lies over the conjugate finite place, $`\bar A`$ lies over $`\bar v`$. Apply the chosen case there and denote its witness by $`\gamma_*\in I_{\bar A}`$. Set $`\gamma=(\gamma_*^{-1})^{\mathsf c}\in I_A`$. Inversion preserves inertia, and conjugation by complex conjugation transports Frobenius elements with exponent $`1`$, hence inertia, to the conjugate place. The implication specifying the tame generator at $`v`$ is vacuous in this case. For $`s\in I_A`$, use the multiset furnished at $`\bar A`$ for $`u=(s^{-1})^{\mathsf c}\in I_{\bar A}`$. The map $`s\mapsto(s^{-1})^{\mathsf c}`$ is an involution because $`g\mapsto g^{\mathsf c}`$ is an involutive group automorphism. Thus $`s=\gamma`$ implies $`u=\gamma_*`$, giving the required exclusion of $`1`$ when $`t=0`$. The cardinality and power conditions are unchanged. The two polynomial conditions furnished at $`\bar A`$ are at $`(\bar A,u)`$ and at $`(\bar{\bar A},(u^{-1})^{\mathsf c})=(A,s)`$, which are the required conditions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LabelledColumns.lean#L40-L62)

```lean
/-- For apt c and A above g_l, some γ (the tame generator at chosen places) works: each inertial
s has r + t numbers y, with y^(g_l^{r!} − 1) = 1, y^(g_l^d − 1) = 1 for some 1 ≤ d ≤ D.r, y
≠ 1 if t = 0 and s = γ, such that ∏(X − y) kills s, and s^{−c} at the conjugate place, on
all `IsLabelledColumn` R with labels times (X − 1)^t. -/
lemma exists_inertia_eigenvalues (hc : IsApt O c ϑ) {l} {v : FinPlace _} (hv : ↑(D.g l) ∈ v.1) {A :
  ClosurePlace} (hA : IsPlaceOver A v) t : ∃ γ, (D.IsChosen v → γ = hA.tameGenerator) ∧
  ∀ s ∈ inertiaGroup _ A, ∃ μ, Multiset.card μ = card r + t ∧ (∀ y ∈ μ, (t = 0 → s = ↑γ → y ≠ 1) ∧
  y ^ (D.g l ^ (card r).factorial - 1) = 1 ∧ ∃ d ∈ Set.Icc 1 D.r, y ^ (D.g l ^ d - 1) = 1) ∧
  ∀ {R k J S}, IsLabelledColumn (m := m) O k J (twistedLabel O c · * (X - 1) ^ t) S R → let P :=
    (μ.map (X - C ·)).prod; PolyKillsAt R A s P ∧ PolyKillsAt R (conjPlace A) (conjGal s⁻¹) P := by
  wlog h : D.IsChosen v generalizing v A
  exact (this (by simpa) hA.conjPlace_star ((D.isChosen_star_iff hv).2 h)).elim fun γ w ↦
    ⟨⟨_, conjPlace_conjPlace ▸ γ⁻¹.2.conjPlace_conjGal⟩, h.elim, fun s u ↦
    (w.2 _ (inv_mem u).conjPlace_conjGal).imp (by simp +contextual; grind)⟩
  obtain ⟨i, rfl⟩ : ∃ i, O.chosenPlace i = v := hc.1 ▸ D.range_chosen.ge h
  have l : IsLabel _ (twistedLabel ..) := (hc.isLabel i).scaleRoots _
  refine ⟨_, by tauto, fun s u ↦ ((exists_isTameExponent _ hA _).2 s u).elim fun y ⟨H, F⟩ ↦ ⟨_, by
    simp [l.2, card_aroots_eq_natDegree, l.1.natDegree_mul', ← C_1, -map_one, X_ne_C],
    forall_mem_map_iff.2 fun x hx ↦ ?_, fun N ↦ (fun k ↦
    ⟨k, ((conjPlace_conjPlace ▸ local_clauses_of_conjPlace N.1.1) (N.local_conditions _ (by grind
    [placesAboveG]) hA).1).2.2 s u _ k⟩) ((congrArg prod (map_map ..)).substr (N.labelled H))⟩⟩
  obtain ⟨-, p | ⟨rfl, z⟩⟩ := by simpa using hx
  refine ⟨fun _ e u ↦ hc.isLabel_twistedLabel i (by simp_all [aeval_def, (pow_eq_one_iff_of_coprime
    (F e)).1 ⟨IsFaithfulMulChar.injective (by cases y <;> simp_all [ιℓ.map_eq_one_iff,
    MulChar.pow_apply', ← map_pow]), (l.root_pow_eq_one p).1⟩]), (l.root_pow_eq_one p).imp ?_
    (.imp fun d ↦ .imp (by grind [IsApt]) ?_)⟩ <;> simp_all [D.q_eq_g hv, ← map_pow]
  simpa [z] using ⟨1, .refl, D.nat_le_of_hasLogBound⟩
```
