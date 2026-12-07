---
type: lemma
title: "Surjectivity of the global Artin map on finite ideles"
status: draft
source:
  kind: note
depends_on: [lib_global_artin_reciprocity, lib_local_reciprocity_law, grh_artin_map_loc_idele, grh_artin_map_principal_idele]
uses_definitions: [grh_artin_map_2, lib_local_global_artin_maps]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "artinMap_surjective"
  module: "Lib.ClassField.Global.NormTheorems"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/NormTheorems.lean"
  lines: "17-31"
  statement_hash: "518c4c994103"
  proof_hash: "e009007734a1"
---

## Statement

Let $`\Gamma`$ be a compact, totally disconnected topological group. Let $`K`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Suppose $`\Omega/K`$ is Galois and $`\Gamma`$ acts on $`\Omega`$ by field automorphisms as its Galois group, with the stabilizer of every element of $`\Omega`$ open in $`\Gamma`$. Write $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$ for the topological abelianization. The [global Artin homomorphism](../definitions/grh_artin_map_2.md)

```math
\mathrm{Art}\colon \mathbb A_{K,f}^\times\longrightarrow\Gamma^{\mathrm{ab}}
```

is surjective. Thus every element of $`\Gamma^{\mathrm{ab}}`$ is the image of a finite idele of $`K`$.

## Proof

We use the surjectivity of the global norm residue symbol on all ideles, part 2 of [Artin's global reciprocity law for ideles](../library/neukirch_algebraic_number_theory/assets/lib_global_artin_reciprocity.md), and remove the archimedean components with a principal idele of suitable signs.

**Setting up.** The action identifies $`\Gamma`$ with $`G_K=\mathrm{Gal}(\Omega/K)`$ as topological groups (a continuous bijective homomorphism from a compact group onto a Hausdorff one; preimages of the basic open subgroups $`\mathrm{Gal}(\Omega/K(z))`$ are stabilizers, hence open), and $`\Gamma^{\mathrm{ab}}`$ with $`\mathrm{Gal}(K^{\mathrm{ab}}/K)`$. Let $`r_K\colon I_K\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ be the global norm residue symbol, the product of the local symbols, as in [Local and global Artin maps of a number field](../library/neukirch_algebraic_number_theory/definitions/lib_local_global_artin_maps.md). For a finite idele $`a`$ write $`\iota(a)\in I_K`$ for the idele with the same finite components and component $`1`$ at the archimedean places. By the relation recorded in the definition of the [global Artin homomorphism](../definitions/grh_artin_map_2.md), $`\mathrm{Art}(a)=r_K(\iota(a))^{-1}`$.

**Surjectivity.** Let $`\sigma\in\Gamma^{\mathrm{ab}}`$. By the cited theorem, the map $`C_K\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ induced by $`r_K`$ is surjective, so there is $`\alpha\in I_K`$ with $`r_K(\alpha)=\sigma^{-1}`$. By weak approximation, $`K`$ is dense in $`\prod_{v\text{ real}}K_v`$, so there is $`x\in K^\times`$ such that, at every real place $`v`$ with real embedding $`\sigma_v`$, the number $`\sigma_v(x)`$ has the same sign as $`\alpha_v\in\mathbb R^\times`$. Put $`\beta=x^{-1}\alpha`$, with $`x`$ embedded diagonally. By part 1 of the cited theorem, $`r_K(x)=1`$, so $`r_K(\beta)=\sigma^{-1}`$, and $`\beta_v>0`$ at every real place.

Let $`\beta_f\in\mathbb A_{K,f}^\times`$ be the finite part of $`\beta`$, and let $`\beta_\infty`$ be the idele with the archimedean components of $`\beta`$ and component $`1`$ at every finite place, so that $`\beta=\iota(\beta_f)\,\beta_\infty`$. Then $`r_K(\beta_\infty)=\prod_{v\mid\infty}(\beta_v,K_v^{\mathrm{ab}}/K_v)=1`$, since by the [Local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md) the symbol is trivial on $`\mathbb C^\times`$ and on positive real numbers. Therefore $`r_K(\iota(\beta_f))=\sigma^{-1}`$ and

```math
\mathrm{Art}(\beta_f)=r_K(\iota(\beta_f))^{-1}=\sigma.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/NormTheorems.lean#L17-L31)

```lean
/-- The global Artin map from the finite ideles of the number field K to the abelianisation of
its absolute Galois group Γ is surjective. -/
lemma artinMap_surjective : Surjective (artinMap Γ) :=
  Quot.ind (let H := idelesUnitOff ∅ ⊔ (artinMap Γ).ker
  have := finiteIndex_idele_subgroup_of_isOpen H (isOpen_mono le_sup_left (isOpen_idelesUnitOff _))
    fun _ ↦ mem_sup_right ∘ artinMap_principalIdele
  mem_of_forall_abelianLift (H :=
    (artinMap Γ).range) (image_univ.subst (by simpa [H, univ_eq_iUnion_smul H,
    image_iUnion, image_smul_distrib, ← coe_map, Subgroup.map_sup] using! (isCompact_iUnion fun _ ↦
    (isCompact_idelesUnitOff_empty.image_auto _).smul _).isClosed)) ⟦·⟧ fun ψ e ↦ let U := ker ψ
    (U.index_eq_one.1 (by
      rcases (@hasPrimeDensity_const K _ _ U.index).re_le_re (hasPrimeDensity_card_degree_one
        (fixedFieldOf U) 1), (have O := FinPlace.isPlaceOver_placeOver ·
        have D := (O.artinAt_trivial_iff_decompGroup_le ψ).1 (by simp [e, ← artinMap_locIdele])
        And.intro (O.split_completely D) (relIndex_eq_one.2 D ▸ O.ncard_above_mul_relIndex U))
      simp_all [U, ← finrank_fixedFieldOf, and_iff_left_of_imp, finrank_pos.ne',
        le_iff_lt_or_eq])).ge ⟨⟩)
```
