---
type: lemma
title: "The ℓ-adic avatar agrees with the Hecke coefficient for most geometric Frobenius data"
status: draft
source:
  kind: note
depends_on: [lib_galois_character_of_algebraic_hecke_character, grh_avatar_frob, grh_eventually_most_frobenii]
uses_definitions: [grh_most_frobenii, grh_avatar]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "AlgHeckeChar.eventually_avatar_frob"
  module: "Lib.PadicHodge.Characters.LocalCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Characters/LocalCharacters.lean"
  lines: "56-58"
  statement_hash: "75164eda630c"
  proof_hash: "627bac8c9ba7"
---

## Statement

Let $`\ell`$ be a prime and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`E`$ be a totally complex number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`\theta`$ be an algebraic Hecke character of $`E`$, write $`\psi\colon(\mathbb A_{E,f})^\times\to\mathbb C^\times`$ for its finite idele character, and let $`\mu_\theta\colon\mathrm{Gal}(\Omega/E)\to\overline{\mathbb Q}_\ell^{\times}`$ be its $`\ell`$-adic [avatar](../definitions/grh_avatar.md).

For a finite place $`w`$, let $`q_w`$ be its residue field cardinality, let $`\pi_w`$ be the chosen uniformizer of $`E_w`$, and let $`[\pi_w]_w`$ be the finite idele with component $`\pi_w`$ at $`w`$ and $`1`$ elsewhere. A Frobenius datum $`y=(w,A,s)`$ consists of a finite place $`w`$ with $`q_w`$ prime, a valuation subring $`A`$ of $`\Omega`$ lying over $`w`$, and an element $`s\in\mathrm{Gal}(\Omega/E)`$ whose inverse stabilizes $`A`$ and induces the map $`x\mapsto x^{q_w}`$ on its residue field. Here lying over $`w`$ means that the maximal ideal of $`A`$ contracts to the prime ideal of $`\mathcal O_E`$ corresponding to $`w`$.

Eventually in the [filter of most Frobenius elements](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$ on these data, one has the following equality in $`\overline{\mathbb Q}_\ell`$, with unit values viewed in their underlying fields.

```math
\mu_\theta(s)=\iota_\ell\!\left(\psi\bigl([\pi_w]_w\bigr)\right).
```

Explicitly, for every nonempty open subset $`V`$ of $`\mathrm{Gal}(\Omega/E)`$ there is a nonempty open subset $`U\subseteq V`$ such that, for all but finitely many finite places $`w`$ of $`E`$, the equality holds for every Frobenius datum $`(w,A,s)`$ with $`s\in U`$.

## Proof

This is [the value of the avatar at a geometric Frobenius](grh_avatar_frob.md), which carries the comparison with the cited [Galois character attached to an algebraic Hecke character](../library/serre_abelian_ladic_representations/assets/lib_galois_character_of_algebraic_hecke_character.md) (geometric Frobenius, the project's local Artin map and the chosen uniformizer), restated along the filter of Frobenius data. Since $`\ker\psi`$ is open in $`(\mathbb A_{E,f})^\times`$, it contains $`\prod_{w\notin S}\mathcal O_{E_w}^\times`$ for some finite set $`S`$ of finite places, so $`\psi`$ is unramified at every $`w\notin S`$. Only finitely many finite places contain $`\ell`$. Hence the property "$`w\notin S`$ and $`\ell\notin w`$" holds for all but finitely many $`w`$. For every Frobenius datum $`(w,A,s)`$ at such a $`w`$, the place $`A`$ lies over $`w`$ and $`s^{-1}`$ is a $`q_w`$-Frobenius at $`A`$, so the cited value gives
```math
\mu_\theta(s)=\iota_\ell\bigl(\psi^{\varnothing}(\pi_w)\bigr)=\iota_\ell\bigl(\psi([\pi_w]_w)\bigr),
```
the last equality by the definition of the Hecke coefficient. By [the criterion for membership in the filter of most Frobenius elements](grh_eventually_most_frobenii.md), the equality holds eventually along $`\mathcal F_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Characters/LocalCharacters.lean#L56-L58)

```lean
lemma AlgHeckeChar.eventually_avatar_frob : ∀ᶠ y in mostFrobenii E, (avatar θ y.frob).1 =
  ιℓ (heckeCoeff θ.1.1 ∅ y.w) := eventually_mostFrobenii ((eventually_unramified _ θ.2.1).and
  (finite_natCast_mem ℓ).compl_mem_cofinite) fun y ⟨a, b⟩ ↦ θ.avatar_frob y.isPlaceOver b a y.isFrob
```
