---
type: lemma
title: "Evaluation of a $p$-adic avatar on a local Artin class"
status: draft
source:
  kind: note
depends_on: [lib_galois_character_of_algebraic_hecke_character, grh_artin_map_loc_idele, grh_artin_at_eq_of_local_artin_eq]
uses_definitions: [grh_induced_prime, grh_local_artin, grh_avatar, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "AlgHeckeChar.avatar_localArtin"
  module: "Lib.ClassField.Global.Avatars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/Avatars.lean"
  lines: "263-267"
  statement_hash: "a0c9f6308a03"
  proof_hash: "cc064e0b3d1a"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K'`$ be a totally complex number field with a chosen embedding into $`\Omega`$. Fix a prime $`p\in\mathbb N`$ and a ring isomorphism $`\iota_p\colon\mathbb C\to\overline{\mathbb Q_p}`$. Let $`\theta=(\chi,(n_\sigma)_\sigma)`$ be an algebraic Hecke character of $`K'`$. Thus $`\chi\colon\mathbb A_{K',f}^\times\to\mathbb C^\times`$ is a homomorphism with open kernel, and the integers $`n_\sigma`$ are indexed by all embeddings $`\sigma\colon K'\to\mathbb C`$. On the diagonal finite idele $`a_f`$ of $`a\in K'^\times`$, the character $`\chi`$ has value $`\prod_\sigma\sigma(a)^{-n_\sigma}`$. Write $`G=\mathrm{Gal}(\Omega/K')`$ and $`\mathrm{av}(\theta)\colon G\to\overline{\mathbb Q_p}^{\times}`$ for the chosen $`p`$-adic [avatar](../definitions/grh_avatar.md).

Let $`A`$ be a valuation subring of $`\Omega`$ and $`v`$ a finite place of $`K'`$. Assume that $`A`$ lies over $`v`$ and that either the image of $`p`$ in $`\mathcal O_{K'}`$ lies outside the prime ideal corresponding to $`v`$, or $`n_\sigma=0`$ for every $`\sigma\colon K'\to\mathbb C`$ for which $`\iota_p\circ\sigma`$ induces $`v`$. Let $`D=D_A`$ be the decomposition subgroup of $`G`$ stabilizing $`A`$. For every $`x\in K'_v{}^\times`$ and $`g\in D`$, if the [local Artin map](../definitions/grh_local_artin.md) $`\mathrm{Art}_{K'_v,A}\colon K'_v{}^\times\to D^{\mathrm{ab}}`$ satisfies $`\mathrm{Art}_{K'_v,A}(x)=[g]_D`$, then, as an equality in $`\overline{\mathbb Q_p}`$,

```math
\mathrm{av}(\theta)(g)=\iota_p\bigl(\chi([x]_v)\bigr).
```

Here $`D^{\mathrm{ab}}=D/\overline{[D,D]}`$, $`[g]_D`$ denotes the class of $`g`$ in that quotient, and $`[x]_v`$ is the finite idele with component $`x`$ at $`v`$ and $`1`$ at every other finite place. The avatar is evaluated on the image of $`g`$ in $`G`$.

## Proof

The [Galois character attached to an algebraic Hecke character](../library/serre_abelian_ladic_representations/assets/lib_galois_character_of_algebraic_hecke_character.md) is fixed here by the defining property of the $`p`$-adic [avatar](../definitions/grh_avatar.md), so the conventions for the Artin map and the infinity type are those of that property; it remains to evaluate it on a local idele.

Apply the defining property to the finite idele $`[x]_v`$ and to $`g`$, viewed in $`G`$. Its hypothesis holds: by [the Artin map on local ideles](grh_artin_map_loc_idele.md), $`\mathrm{Art}([x]_v)=\mathrm{Art}_v(x)`$ (where $`\mathrm{Art}_v`$ is the [geometrically normalized local Artin homomorphism](../definitions/grh_artin_at.md) into $`G/\overline{[G,G]}`$), and by [the comparison of local Artin maps](grh_artin_at_eq_of_local_artin_eq.md), applied to $`A`$ over $`v`$, the assumption $`\mathrm{Art}_{K'_v,A}(x)=[g]_D`$ gives $`\mathrm{Art}_v(x)=[g]`$ in $`G/\overline{[G,G]}`$. Hence

```math
\mathrm{av}(\theta)(g)=\iota_p\bigl(\chi([x]_v)\bigr)\prod_{\sigma}\Bigl(\widehat{\iota_p\circ\sigma}\bigl([x]_v\bigr)\Bigr)^{n_\sigma}.
```

The factor for $`\sigma`$ evaluates $`[x]_v`$ at the place $`v_\sigma`$ above $`p`$ induced by $`\iota_p\circ\sigma`$. If $`v_\sigma\ne v`$, this component is $`1`$ and the factor is $`1`$. If $`v_\sigma=v`$, then $`v`$ lies above $`p`$, so the image of $`p`$ lies in the prime ideal of $`v`$; the first alternative of the hypothesis fails, the second gives $`n_\sigma=0`$, and the factor is again $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/Avatars.lean#L263-L267)

```lean
/-- Let A lie over v, with v ∤ p or n_σ = 0 whenever ιℓ∘σ induces v. If g in the decomposition
group D of A has class Art_v(x) in D^ab, the avatar of (θ, n) at g is ιℓ(θ(x)), x an idele
at v. -/
lemma AlgHeckeChar.avatar_localArtin {A v} (h : IsPlaceOver A v) (hv : ↑p ∉ v.1 ∨ ∀ σ, inducedPrime
  σ = v → θ.1.2.toAdd σ = 0) {x g} (hg : localArtin Gal(Ω/K') A v x = ⟦g⟧) : (avatar θ g).1 =
  ιℓ (θ.1.1 (locIdele v x)) := by erw [(exists_avatar.choose_spec θ).2 (locIdele v x),
  Finset.prod_eq_one fun σ _ ↦ by by_cases inducedPrime σ = v <;> subst_vars <;> simp_all
  [adeleExtension, -RingEquiv.toRingHom_eq_coe]] <;> simp [h.artinAt_eq_of_localArtin_eq hg]
```
