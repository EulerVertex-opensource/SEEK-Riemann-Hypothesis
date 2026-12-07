---
type: lemma
title: "The conjugates of the induced places form a split level at the chosen prime"
status: draft
source:
  kind: note
depends_on: [grh_induced_place_mul, grh_n_mod_eq_one, grh_p_mem_induced_place, grh_v_n_eq_exp_neg_one, grh_smul_ne_star, grh_q_eq_of_mod_eq_one, grh_phi_mul]
uses_definitions: [grh_data_n_2, grh_is_split_level, grh_non_induced_places, grh_parameters_2, grh_data_2, grh_data_e, grh_to_cyclo_field, grh_cm_type_2, grh_gal_of_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isSplitLevel_nonInducedPlaces"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "57-61"
  statement_hash: "6f53fcc679d7"
  proof_hash: "220f10f98c5d"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for its [CM field](../definitions/grh_data_e.md) and $`N`$ for its [chosen prime level](../definitions/grh_data_n_2.md). Fix an $`N`$-adic place $`\iota_N\colon\mathbb C\to\mathbb C_N`$, where $`\mathbb C_N`$ is the field of $`N`$-adic complex numbers. For each infinite place $`\tau`$ of $`E`$, let $`\Phi(\tau)\colon E\to\mathbb C`$ be the embedding selected by the specified CM type of $`E`$, and let $`\mathfrak P_\tau`$ be the finite place induced by $`\iota_N\circ\Phi(\tau)`$. Its prime ideal consists of the $`x\in\mathcal O_E`$ with $`\lVert\iota_N(\Phi(\tau)(x))\rVert_N<1`$. Let
```math
S_N=\{\overline{\mathfrak P_\tau}:\tau\text{ an infinite place of }E\}
```
be the set of [conjugates of the induced places](../definitions/grh_non_induced_places.md), where the bar denotes conjugation of finite places by complex conjugation on $`E`$. For a finite place $`w`$, write $`\mathfrak p_w`$ for its prime ideal and $`v_w`$ for the canonical multiplicative valuation on the completion $`E_w`$. Then for every $`w\in S_N`$, one has $`\overline w\notin S_N`$, $`\#(\mathcal O_E/\mathfrak p_w)=N`$, and $`v_w(N)=\mathrm{exp}(-1)`$ in the multiplicatively written integer value group with zero adjoined. Moreover, for every finite place $`w`$ of $`E`$,
```math
N\in\mathfrak p_w\quad\Longleftrightarrow\quad w\in S_N\ \text{or}\ \overline w\in S_N.
```
That is, $`S_N`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$.

## Proof

Since [the induced prime ideal contains the prime](grh_p_mem_induced_place.md), $`N\in\mathfrak p_{\mathfrak P_\tau}`$ for every $`\tau`$. The conjugate ideal is the inverse image under complex conjugation, so membership in a conjugate finite-place ideal and the fact that conjugation fixes $`N`$ give $`N\in\mathfrak p_{\overline w}`$ if and only if $`N\in\mathfrak p_w`$ for every finite place $`w`$. In particular, every member of $`S_N`$ lies above $`N`$. Also, [the congruence of the chosen level modulo the cyclotomic conductor](grh_n_mod_eq_one.md) gives $`N\equiv1\pmod{N_1(s)\,d}`$, where $`s`$ is the tower exponent of $`D`$, since this modulus is the cyclotomic conductor $`N_1d`$.

The infinite places form a group via their identification with $`\mathrm{Gal}(E/K)`$, where $`K=\mathbb Q(i\sqrt d)`$. Use $`\gamma\cdot w`$ for the pullback of $`w`$ by the automorphism corresponding to $`\gamma`$. By [the equivariance of the induced finite place](grh_induced_place_mul.md), $`\mathfrak P_{\tau\gamma}=\gamma\cdot\mathfrak P_\tau`$. Given $`w=\overline{\mathfrak P_\tau}\in S_N`$, suppose that $`\overline w\in S_N`$. Then $`\mathfrak P_\tau=\overline{\mathfrak P_\sigma}`$ for some $`\sigma`$, so $`\mathfrak P_\sigma=\overline{\mathfrak P_\tau}`$ by involutivity. Taking $`\gamma=\tau^{-1}\sigma`$ gives $`\gamma\cdot\mathfrak P_\tau=\mathfrak P_\sigma=\overline{\mathfrak P_\tau}`$. This contradicts the fact that, for a place above a prime satisfying this congruence, [no Galois translate equals its conjugate](grh_smul_ne_star.md), applied to $`\mathfrak P_\tau`$ using the congruence and $`N\in\mathfrak p_{\mathfrak P_\tau}`$. Thus $`\overline w\notin S_N`$.

For each $`w\in S_N`$, apply [the residue field size at primes congruent to one modulo](grh_q_eq_of_mod_eq_one.md) $`N_1d`$ to the congruence and $`N\in\mathfrak p_w`$. It gives $`\#(\mathcal O_E/\mathfrak p_w)=N`$, since the absolute norm $`q_w`$ is the cardinality of the residue ring. The same ideal membership gives $`v_w(N)=\mathrm{exp}(-1)`$ by [the valuation of the chosen level at a finite place above it](grh_v_n_eq_exp_neg_one.md).

Finally, suppose $`N\in\mathfrak p_w`$. The induced place $`\mathfrak P_1`$ at the identity of the group of infinite places also lies above $`N`$. The [rational embedding](../definitions/grh_to_cyclo_field.md) of $`E`$ into the cyclotomic field of order $`N_1(s)d`$ realizes $`E`$ as a subfield of an abelian Galois extension of $`\mathbb Q`$, so $`E/\mathbb Q`$ is Galois. Both prime ideals contract to $`(N)`$ in $`\mathbb Z`$, since both contain the rational prime $`N`$. By Galois transitivity there is a $`g\in\mathrm{Gal}(E/\mathbb Q)`$ such that $`w=g^{-1}(\mathfrak P_1)`$, where the inverse image is taken on prime ideals. Let $`\gamma`$ be the infinite place induced by $`\Phi(1)\circ g`$. By the [choice of CM type](../definitions/grh_cm_type_2.md), this embedding is either $`\Phi(\gamma)`$ or its complex conjugate. Write $`\sigma_\gamma`$ for the [relative automorphism corresponding](../definitions/grh_gal_of_place.md) to $`\gamma`$. Applying [compatibility of the CM embeddings with Galois composition](grh_phi_mul.md) at $`1`$ and $`\gamma`$ gives $`\Phi(\gamma)=\Phi(1)\circ\sigma_\gamma`$. Its conjugate is $`\Phi(\gamma)\circ c`$, where $`c`$ is complex conjugation on the CM field $`E`$. Injectivity of $`\Phi(1)`$ therefore gives $`g=\sigma_\gamma`$ or $`g=\sigma_\gamma\circ c`$. Taking inverse images of $`\mathfrak P_1`$ gives $`w=\gamma\cdot\mathfrak P_1`$ or $`w=\overline{\gamma\cdot\mathfrak P_1}`$. Equivariance gives $`\gamma\cdot\mathfrak P_1=\mathfrak P_\gamma`$. In the first case $`\overline w\in S_N`$, and in the second case $`w\in S_N`$. Conversely, if $`w\in S_N`$ then $`N\in\mathfrak p_w`$ by the first paragraph. If $`\overline w\in S_N`$, then $`N\in\mathfrak p_{\overline w}`$ and conjugation gives $`N\in\mathfrak p_w`$. These are the four conditions for $`S_N`$ to be a split level of norm $`N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L57-L61)

```lean
lemma Data.isSplitLevel_nonInducedPlaces [PadicPlace D.N] : IsSplitLevel D.nonInducedPlaces
  D.N := by use (by simpa [nonInducedPlaces, ← inducedPlace_mul] using fun τ ↦ (P.smul_ne_star
  D.N_modEq_one (D.p_mem_inducedPlace τ) (v := · / τ))) <;> grind [P.q_eq_of_modEq_one
  D.N_modEq_one, v_N_eq_exp_neg_one, p_mem_inducedPlace, mem_star_place, star_natCast, star_star, =_
  inducedPlace_mul, nonInducedPlaces, P.exists_smul_eq_or_star (D.p_mem_inducedPlace 1)]
```
