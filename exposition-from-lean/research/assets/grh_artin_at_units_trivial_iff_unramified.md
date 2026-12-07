---
type: lemma
title: "Triviality on local units is equivalent to triviality on inertia"
status: draft
source:
  kind: note
depends_on: [lib_local_reciprocity_law, lib_conjugacy_of_extended_valuations, lib_decomposition_inertia_algebraic_closure, grh_artin_at_eq_of_local_artin_eq, grh_exists_local_artin_eq]
uses_definitions: [grh_artin_at, grh_is_pro_galois, grh_local_artin, grh_place_over, grh_inertia_group]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.artinAt_units_trivial_iff_unramified"
  module: "Lib.ClassField.Global.AlbertBrauerHasseNoether"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/AlbertBrauerHasseNoether.lean"
  lines: "120-124"
  statement_hash: "ccfdc83ea36c"
  proof_hash: "adc9b1e42aec"
---

## Statement

Fix $`\Omega=\overline{\mathbb Q}`$. Let $`\Gamma`$ be a group equipped with a topology, let $`K`$ be a number field with a chosen embedding into $`\Omega`$, let $`A`$ be a valuation subring of $`\Omega`$, and let $`v`$ be a nonzero prime ideal of $`\mathcal O_K`$. Let $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ be a continuous character, with $`\mathbb Q/\mathbb Z`$ discrete. Assume that $`A`$ lies over $`v`$, meaning that for every $`a\in\mathcal O_K`$ its image in $`\Omega`$ has $`A`$-valuation strictly less than $`1`$ exactly when $`a\in v`$. Suppose $`\Gamma`$ acts on $`\Omega`$ by field automorphisms and is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, the action realizes $`\Gamma`$ as its Galois group, and $`\Gamma`$ is a compact, totally disconnected topological group with open stabilizers of elements of $`\Omega`$.

Write $`K_v`$ for the completion at $`v`$ and $`|\cdot|_v`$ for its multiplicative valuation. Let $`\mathrm{Art}_v\colon K_v^\times\to\Gamma^{\mathrm{ab}}`$ be the [local Artin homomorphism](../definitions/grh_artin_at.md), obtained from the local Artin map at the chosen place over $`v`$ by the map induced by inclusion of its decomposition group. Here abelianizations are topological, and $`\chi^{\mathrm{ab}}\colon\Gamma^{\mathrm{ab}}\to\mathbb Q/\mathbb Z`$ is the character induced by $`\chi`$, written additively. Let $`I_A`$ be the inertia subgroup, the subgroup of $`\Gamma`$ that stabilizes $`A`$ and acts trivially on its residue field. Then

```math
\bigl(\forall x\in K_v^\times,\ |x|_v=1\ \Longrightarrow\ \chi^{\mathrm{ab}}(\mathrm{Art}_v(x))=0\bigr)
\quad\Longleftrightarrow\quad I_A\subseteq\ker\chi.
```

## Proof

By [Local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md), the norm residue symbol maps $`\mathcal O_{K_v}^\times`$ onto the inertia group of $`K_v^{\mathrm{ab}}/K_v`$. We transfer this to the chosen place and then to $`A`$.

Let $`A_v`$ be the [chosen valuation subring](../definitions/grh_place_over.md) over $`v`$ used in $`\mathrm{Art}_v`$; it lies over $`v`$, because such valuation subrings exist by [Existence and conjugacy of extensions of places](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md). Item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$ identifies $`D_{A_v}`$ with $`\mathrm{Gal}(\overline{K_v}/K_v)`$ compatibly with the valuation rings, so the inertia group of $`K_v^{\mathrm{ab}}/K_v`$ corresponds to the image of $`I_{A_v}`$ in $`D_{A_v}^{\mathrm{ab}}`$. By the relation recorded in [The Local Artin Map at a Finite Place](../definitions/grh_local_artin.md), $`\mathrm{Art}_{K_v,A_v}`$ is the norm residue symbol followed by inversion, which preserves this subgroup. Hence the elements $`x\in K_v^\times`$ with $`|x|_v=1`$ are mapped by $`\mathrm{Art}_v`$ onto the image of $`I_{A_v}`$ in $`\Gamma^{\mathrm{ab}}`$, and the left-hand condition says $`\chi(I_{A_v})=0`$, that is, $`I_{A_v}\subseteq\ker\chi`$.

Both $`A`$ and $`A_v`$ lie over $`v`$, so $`A=\sigma A_v`$ for some $`\sigma\in\Gamma`$ by [Existence and conjugacy of extensions of places](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md), and $`I_A=\sigma I_{A_v}\sigma^{-1}`$. Since $`\ker\chi`$ is normal, $`I_{A_v}\subseteq\ker\chi`$ if and only if $`I_A\subseteq\ker\chi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean#L120-L124)

```lean
lemma IsPlaceOver.artinAt_units_trivial_iff_unramified :
  (∀ x, Valued.v x.1 = 1 → abelianLift χ (artinAt Γ v x) = 1) ↔ inertiaGroup Γ A ≤ ker
  χ := ⟨fun H g a ↦ (h.exists_localArtin_eq (inv_mem a) 0).elim fun x ⟨b, e⟩ ↦
  (h.artinAt_eq_of_localArtin_eq e ▸ H x b :), fun H _ a ↦ (h.exists_inertia_eq_localArtin a).elim
  fun _ e ↦ (h.artinAt_eq_of_localArtin_eq e.2).substr (by tauto)⟩
```
