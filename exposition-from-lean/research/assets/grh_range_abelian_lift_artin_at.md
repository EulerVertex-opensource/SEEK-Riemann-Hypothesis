---
type: lemma
title: "The image of the local Artin map under a character"
status: draft
source:
  kind: note
depends_on: [lib_local_reciprocity_law, lib_conjugacy_of_extended_valuations, lib_decomposition_inertia_algebraic_closure, grh_artin_at_eq_of_local_artin_eq, lib_infinite_galois_theory]
uses_definitions: [grh_artin_at, grh_to_hom, grh_is_pro_galois, grh_local_artin, grh_place_over]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.range_abelianLift_artinAt"
  module: "Lib.ClassField.Global.AlbertBrauerHasseNoether"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/AlbertBrauerHasseNoether.lean"
  lines: "110-114"
  statement_hash: "5de5cd3cb899"
  proof_hash: "976bcec17d0b"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$. Let $`\Gamma`$ be a group equipped with a topology, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Fix a valuation subring $`A`$ of $`\Omega`$, a nonzero prime ideal $`v`$ of $`\mathcal O_K`$, and a continuous character $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$, where $`\mathbb Q/\mathbb Z`$ is discrete. Assume that $`A`$ lies over $`v`$, meaning that an element of $`\mathcal O_K`$ maps into the maximal ideal of $`A`$ exactly when it belongs to $`v`$.

For any action of $`\Gamma`$ on $`\Omega`$ by ring automorphisms for which $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$, write $`D_A=\{g\in\Gamma:g(A)=A\}`$ for the decomposition group of $`A`$. The hypothesis says that $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, that $`\Omega/K`$ is Galois, and that $`\Gamma`$ is a compact, totally disconnected topological group with open stabilizers of elements of $`\Omega`$. Write $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$ and let $`\chi^{\mathrm{ab}}\colon\Gamma^{\mathrm{ab}}\to\mathbb Q/\mathbb Z`$ be the homomorphism induced by $`\chi`$. Let $`K_v`$ be the completion at $`v`$ and let $`\mathrm{Art}_v\colon K_v^\times\to\Gamma^{\mathrm{ab}}`$ be the [local Artin homomorphism](../definitions/grh_artin_at.md), formed from the local Artin map for the chosen place above $`v`$ by passing to the topological abelianization of $`\Gamma`$. Then, as subgroups of $`\mathbb Q/\mathbb Z`$,

```math
\mathrm{im}(\chi^{\mathrm{ab}}\circ\mathrm{Art}_v)=\chi(D_A).
```

Here the common target $`\mathbb Q/\mathbb Z`$ is written multiplicatively.

## Proof

By [Local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md), the norm residue symbol $`K_v^\times\to\mathrm{Gal}(K_v^{\mathrm{ab}}/K_v)`$ has dense image. We transfer this to the chosen place and then to $`A`$.

Let $`\rho\colon\Gamma\to G=\mathrm{Gal}(\Omega/K)`$ be the action homomorphism, with $`G`$ given the Krull topology. For each finite subextension $`M/K`$, the preimage of $`\mathrm{Gal}(\Omega/M)`$ is the intersection of the open stabilizers of a finite set of field generators of $`M/K`$. These subgroups of $`G`$ form a neighborhood basis at the identity, so $`\rho`$ is continuous. Its image $`H`$ is compact and hence closed in the Hausdorff group $`G`$. Since $`\Omega/K`$ is Galois and $`\Omega^H=\Omega^\Gamma=K`$, the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) gives $`H=\mathrm{Gal}(\Omega/\Omega^H)=G`$. Faithfulness gives injectivity, so $`\rho`$ is a continuous bijection from a compact space to a Hausdorff space and thus a homeomorphism. For every valuation ring $`B`$ of $`\Omega`$, $`\rho(g)(B)=g(B)`$, so $`\rho`$ identifies $`D_B`$ with the decomposition group of $`B`$ in $`G`$.

Let $`A_v`$ be the [chosen valuation subring](../definitions/grh_place_over.md) over $`v`$ used in $`\mathrm{Art}_v`$, and put $`D=D_{A_v}`$. Valuation subrings over $`v`$ exist by [Existence and conjugacy of extensions of places](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md), so $`A_v`$ lies over $`v`$. Item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$ identifies $`D`$ with $`\mathrm{Gal}(\overline{K_v}/K_v)`$, and hence $`D^{\mathrm{ab}}`$ with $`\mathrm{Gal}(K_v^{\mathrm{ab}}/K_v)`$. By the relation recorded in [The Local Artin Map at a Finite Place](../definitions/grh_local_artin.md), under this identification $`\mathrm{Art}_{K_v,A_v}`$ is the norm residue symbol followed by inversion, so its image is dense in $`D^{\mathrm{ab}}`$.

The restriction of $`\chi`$ to $`D`$ induces a continuous homomorphism $`D^{\mathrm{ab}}\to\mathbb Q/\mathbb Z`$ into a discrete group. It is locally constant, so it takes the same values on a dense subgroup as on all of $`D^{\mathrm{ab}}`$. Composed with $`\mathrm{Art}_{K_v,A_v}`$ it equals $`\chi^{\mathrm{ab}}\circ\mathrm{Art}_v`$, by the [definition](../definitions/grh_artin_at.md) of $`\mathrm{Art}_v`$, so
```math
\mathrm{im}(\chi^{\mathrm{ab}}\circ\mathrm{Art}_v)=\chi(D_{A_v}).
```
Both $`A`$ and $`A_v`$ lie over $`v`$, so by [Existence and conjugacy of extensions of places](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md) there is $`\tau\in G`$ with $`\tau(A_v)=A`$. Taking $`\sigma=\rho^{-1}(\tau)`$ gives $`\sigma A_v=A`$. Then $`D_A=\sigma D_{A_v}\sigma^{-1}`$, and $`\chi(D_A)=\chi(D_{A_v})`$ because $`\chi`$ is a homomorphism to an abelian group.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean#L110-L114)

```lean
/-- For A lying over v and a character χ of Γ, the image of K_v^× under χ∘Art_v equals the image
under χ of the decomposition group of A. -/
lemma IsPlaceOver.range_abelianLift_artinAt : ((abelianLift χ).comp (artinAt Γ v)).range =
  (decompGroup Γ A).map (toHom χ) :=
  le_antisymm (fun _ ⟨_, e⟩ ↦ e ▸ ⟨_, by simp, congr(abelianLift χ $((h.artinAt_eq_of_localArtin_eq
  (Quot.out_eq _).symm).symm))⟩) (Set.forall_mem_image.2 (h.denseRange_localArtin.exists_mem_open
  ((continuous_abelianLift _).1 {_} ⟨⟩) ⟨⟦⟨·, ·⟩⟧, rfl⟩ |>.imp (h.abelianLift_artinAt χ · ▸ ·)))
```
