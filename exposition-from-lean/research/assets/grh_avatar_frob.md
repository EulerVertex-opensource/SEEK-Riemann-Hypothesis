---
type: lemma
title: "The ℓ-adic avatar at geometric Frobenius away from ℓ"
status: draft
source:
  kind: note
depends_on: [lib_galois_character_of_algebraic_hecke_character, grh_avatar_local_artin, grh_exists_local_artin_eq]
uses_definitions: [grh_avatar, grh_is_frob_2, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "AlgHeckeChar.avatar_frob"
  module: "Lib.PadicHodge.Characters.LocalCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Characters/LocalCharacters.lean"
  lines: "51-54"
  statement_hash: "e054fd9b111e"
  proof_hash: "bf78168e313e"
---

## Statement

Let $`\ell`$ be a prime and fix a field isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$, where $`\overline{\mathbb Q}_\ell`$ is an algebraic closure of $`\mathbb Q_\ell`$. Let $`E`$ be a totally complex number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`A`$ be a valuation subring of $`\Omega`$, let $`w`$ be a finite place of $`E`$ viewed as a nonzero prime ideal of $`\mathcal O_E`$, and let $`\theta=(\psi,n)`$ be an algebraic Hecke character of $`E`$ with finite idèle component $`\psi`$ and infinity type $`n`$. Write $`\mu_\theta\colon\mathrm{Gal}(\Omega/E)\to\overline{\mathbb Q}_\ell^\times`$ for its $`\ell`$-adic [avatar](../definitions/grh_avatar.md), and $`q_w=|\mathcal O_E/w|`$.

Assume that $`A`$ lies over $`w`$, meaning that the integers of $`E`$ whose images lie in the maximal ideal of $`A`$ are exactly the elements of $`w`$. Assume also that $`\ell\notin w`$ and that $`\psi`$ is unramified at $`w`$, meaning $`\psi([u]_w)=1`$ for every $`u\in\mathcal O_{E_w}^{\times}`$. Here $`E_w`$ is the completion at $`w`$, and the finite idele $`[x]_w`$ has component $`x`$ at $`w`$ and component $`1`$ at every other finite place.

For every $`s\in\mathrm{Gal}(\Omega/E)`$ such that $`s^{-1}`$ stabilizes $`A`$ and satisfies $`s^{-1}(a)\equiv a^{q_w}\pmod{\mathfrak m_A}`$ for all $`a\in A`$, one has

```math
\mu_\theta(s)=\iota_\ell\bigl(\psi^{\varnothing}(\varpi_w)\bigr)
=\iota_\ell\bigl(\psi([\varpi_w]_w)\bigr).
```

Here $`\varpi_w`$ is the chosen uniformizer of $`E_w`$, and $`\psi^{\varnothing}(\varpi_w)`$ is the Hecke coefficient of $`\psi`$ at $`w`$ with empty excluded set. The equality is in $`\overline{\mathbb Q}_\ell`$, with the unit-valued avatar and character values viewed in their respective fields.

## Proof

The cited [Galois character attached to an algebraic Hecke character](../library/serre_abelian_ladic_representations/assets/lib_galois_character_of_algebraic_hecke_character.md) is stated with arithmetic Frobenius elements, an Artin map sending uniformizers to arithmetic Frobenius, and the infinity type written as $`\chi(a)=\prod_\sigma\sigma(a)^{m_\sigma}`$. Here $`s`$ is a geometric Frobenius, since its inverse induces $`x\mapsto x^{q_w}`$ on the residue field; the local Artin map of this project sends elements of valuation $`\exp(-1)`$ to the classes of such geometric Frobenius elements; and the infinity type enters with the opposite sign. These conventions were matched with the cited theorem in [the local Artin compatibility of the avatar](grh_avatar_local_artin.md), which we use together with [the existence of local Artin preimages of Frobenius elements](grh_exists_local_artin_eq.md). The two changes of Frobenius convention cancel, so the value at the geometric Frobenius is $`\iota_\ell(\psi([\varpi_w]_w))`$ rather than its inverse.

Since $`s^{-1}`$ stabilizes $`A`$ and is a $`q_w`$-Frobenius there, the second result (with $`n=1`$) gives $`z\in E_w^\times`$ with $`v(z)=\exp(-1)`$ whose local Artin image is the class of $`s`$ in the abelianized decomposition group of $`A`$. As $`A`$ lies over $`w`$ and $`\ell\notin w`$, the first result gives
```math
\mu_\theta(s)=\iota_\ell\bigl(\psi([z]_w)\bigr).
```
Since $`\psi`$ is unramified at $`w`$, the value of an unramified character on local ideles gives $`\psi([z]_w)=\psi([\varpi_w]_w)^{-\log v(z)}=\psi([\varpi_w]_w)`$. Finally $`\psi([\varpi_w]_w)=\psi^{\varnothing}(\varpi_w)`$ by the definition of the Hecke coefficient with empty excluded set.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Characters/LocalCharacters.lean#L51-L54)

```lean
/-- If w ∤ ℓ and θ is unramified at w, the ℓ-adic avatar of θ at a geometric Frobenius at A over
w equals ι of the value of θ at the local idele of the chosen uniformiser at w. -/
lemma AlgHeckeChar.avatar_frob (hA : IsPlaceOver A w) (l : ↑ℓ ∉ w.1) (u :
  CharUnramifiedAt θ.1.1 w) {s} (hs : IsFrob A w.q s⁻¹) : (avatar θ s).1 =
  ιℓ (heckeCoeff θ.1.1 ∅ w) := (hA.exists_localArtin_eq hs 1).elim fun z e ↦ by simp [e,
  u.apply_locIdele_eq_zpow z, heckeCoeff, θ.avatar_localArtin hA (.inl l) e.2]
```
