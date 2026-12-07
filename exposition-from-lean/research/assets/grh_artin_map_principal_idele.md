---
type: lemma
title: "The global Artin map kills totally positive principal finite ideles"
status: draft
source:
  kind: note
depends_on: [lib_global_artin_reciprocity, lib_local_reciprocity_law, grh_artin_reciprocity]
uses_definitions: [grh_artin_map_2, grh_is_pro_galois, grh_cyclic_class, lib_local_global_artin_maps]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "artinMap_principalIdele"
  module: "Lib.ClassField.Global.ArtinReciprocity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/ArtinReciprocity.lean"
  lines: "127-129"
  statement_hash: "141343d006ea"
  proof_hash: "2d1c44bfd1dd"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`\Gamma`$ be a topological group acting on $`\Omega`$ by field automorphisms, such that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, the action realizes $`\Gamma`$ as its Galois group, $`\Gamma`$ is compact and totally disconnected, and the stabilizer of every element of $`\Omega`$ is open. Write $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$ for the topological abelianization and $`\mathrm{Art}:\mathbb A_{K,f}^\times\to\Gamma^{\mathrm{ab}}`$ for the [global Artin map](../definitions/grh_artin_map_2.md) on finite ideles.

For every $`x\in K^\times`$ such that $`\phi(x)>0`$ for every unital ring homomorphism $`\phi:K\to\mathbb R`$, the diagonal finite idele $`x_f`$ has trivial Artin image.

```math
\mathrm{Art}(x_f)=1.
```

The positivity condition is vacuous when $`K`$ has no real embeddings.

## Proof

We apply the reciprocity law, part 1 of [Artin's global reciprocity law for ideles](../library/neukirch_algebraic_number_theory/assets/lib_global_artin_reciprocity.md), to the principal idele of $`x`$ and remove its archimedean components.

As usual, the action identifies $`\Gamma`$ with $`G_K=\mathrm{Gal}(\Omega/K)`$ as topological groups (a continuous bijective homomorphism from a compact group onto a Hausdorff one; preimages of the basic open subgroups $`\mathrm{Gal}(\Omega/K(z))`$ are stabilizers, hence open), and $`\Gamma^{\mathrm{ab}}`$ with $`\mathrm{Gal}(K^{\mathrm{ab}}/K)`$. Let $`r_K\colon I_K\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ be the global norm residue symbol, the product of the local symbols, as in [Local and global Artin maps of a number field](../library/neukirch_algebraic_number_theory/definitions/lib_local_global_artin_maps.md). For a finite idele $`a`$ write $`\iota(a)\in I_K`$ for the idele with the same finite components and component $`1`$ at the archimedean places. By the relation recorded in the definition of the [global Artin homomorphism](../definitions/grh_artin_map_2.md), $`\mathrm{Art}(a)=r_K(\iota(a))^{-1}`$.

Let $`x\in K^\times`$ be totally positive and let $`x\in I_K`$ also denote its principal idele. Then $`x=\iota(x_f)\,x_\infty`$, where $`x_\infty`$ has component $`x`$ at every archimedean place and $`1`$ at every finite place. By the reciprocity law $`r_K(x)=1`$, so

```math
r_K(\iota(x_f))=r_K(x_\infty)^{-1}=\prod_{v\mid\infty}(x,K_v^{\mathrm{ab}}/K_v)^{-1}.
```

At a complex place the local symbol is trivial. At a real place $`v`$, given by a real embedding $`\phi`$, the component of $`x`$ is $`\phi(x)>0`$, and the symbol of a positive real number is trivial by the [Local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md). Hence $`r_K(\iota(x_f))=1`$, and $`\mathrm{Art}(x_f)=r_K(\iota(x_f))^{-1}=1`$. If $`K`$ has no real embeddings, only complex places occur and the positivity hypothesis is not used.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/ArtinReciprocity.lean#L127-L129)

```lean
/-- The global Artin map kills the principal finite idele of every totally positive x ∈ K^×. -/
lemma artinMap_principalIdele {x} (h : IsTotallyPositive x.1) :
    artinMap Γ (principalIdele x) = 1 := abelianization_ext fun _ ↦
  (h.exists_resH2_cyclicClass_eq_zero.choose_spec.elim (artin_reciprocity _)).trans (by simp)
```
