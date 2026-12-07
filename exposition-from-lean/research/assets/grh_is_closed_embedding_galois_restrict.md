---
type: lemma
title: "Closed embedding and index of the subgroup fixing the intermediate field"
status: draft
source:
  kind: note
depends_on: [lib_infinite_galois_theory]
uses_definitions: [grh_is_pro_galois, grh_formalization_conventions]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isClosedEmbedding_galois_restrict"
  module: "Lib.ClassField.Places.ProfiniteGalois"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/ProfiniteGalois.lean"
  lines: "94-101"
---

## Statement

Let $`K \subseteq L \subseteq \Omega`$ be a tower of fields, and let $`\Gamma`$ and $`\Gamma'`$ be topological groups acting on $`\Omega`$ such that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) for $`\Omega / K`$ and $`\Gamma'`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) for $`\Omega / L`$. Let $`\varphi : \Gamma' \to \Gamma`$ be a group homomorphism compatible with the actions on $`\Omega`$, meaning that $`\varphi(g) \cdot x = g \cdot x`$ for all $`g \in \Gamma'`$ and $`x \in \Omega`$. Then:
1. $`\varphi`$ is a closed topological embedding;
2. the image $`\varphi(\Gamma')`$ equals the subgroup of $`\Gamma`$ fixing the image of $`L`$ in $`\Omega`$ pointwise;
3. the subgroup index $`[\Gamma : \varphi(\Gamma')]`$ equals the field degree $`[L : K]`$ (with both taken to be $`0`$ in $`\mathbb{N}`$ when infinite).

## Proof

For each pair $`(H,B)=(\Gamma,K)`$ or $`(\Gamma',L)`$, let $`a_H:H\to\mathrm{Gal}(\Omega/B)`$ be the action homomorphism. In the Krull topology, the pointwise stabilizers of finite subsets of $`\Omega`$ form a neighborhood basis at the identity. Their preimages under $`a_H`$ are finite intersections of open point stabilizers in $`H`$, so $`a_H`$ is continuous. Faithfulness makes $`a_H`$ injective. Since $`H`$ is compact and the Krull topology is Hausdorff, $`a_H`$ is a homeomorphism onto a closed subgroup. Its fixed field is $`B`$ by hypothesis. Since $`\Omega/B`$ is Galois, the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) identifies this closed subgroup with all of $`\mathrm{Gal}(\Omega/B)`$.

Compatibility gives $`a_\Gamma(\varphi(g))=a_{\Gamma'}(g)`$ as automorphisms of $`\Omega`$. Thus under these homeomorphisms $`\varphi`$ is the inclusion of $`\mathrm{Gal}(\Omega/L)`$ into $`\mathrm{Gal}(\Omega/K)`$. The finite point stabilizers defining the two Krull topologies give the subgroup its subspace topology, and the subgroup is closed by the Galois correspondence. This proves that $`\varphi`$ is a closed embedding. Its image is exactly the pointwise stabilizer of $`L`$ in $`\Gamma`$ because every $`L`$-automorphism of $`\Omega`$ is realized by $`\Gamma'`$.

The isomorphism $`a_\Gamma`$ therefore identifies the index of $`\varphi(\Gamma')`$ with the index of the subgroup fixing the image of $`L`$ in $`\Omega`$. For finite $`L/K`$, the fixing-subgroup index formula gives the degree of this image over $`K`$, which is $`[L:K]`$ since the field embedding is a $`K`$-isomorphism onto its image. For infinite $`L/K`$, the Galois correspondence makes the fixing subgroup nonopen, so it has infinitely many cosets (a closed subgroup of finite index is open, since its complement is a finite union of closed cosets). The coset set is then infinite and $`L`$ is infinite-dimensional over $`K`$, so both natural-number values are zero by items 13 and 14 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/ProfiniteGalois.lean#L94-L101)

```lean
lemma isClosedEmbedding_galois_restrict (e : ∀ g (x : Ω), φ g • x = g • x := by tauto) :
  IsClosedEmbedding φ ∧ φ.range = fixingSubgroup Γ (.range (algebraMap L Ω)) ∧ φ.range.index =
  finrank K L := by refine ⟨(continuous_of_equivariant_emb 1 e).isClosedEmbedding fun _ _ _ ↦
  J.faithful.1 (by simp_all [← e]),
  (and_iff_left_of_imp (by rw [·, (toAlgHom K L Ω).equivFieldRange.toLinearEquiv.finrank_eq,
  finrank_eq_fixingSubgroup_index, ← index_comap_of_surjective _ (toAlgAut_surjective Γ)]; rfl)).2
  (le_antisymm ?_ fun g _ ↦ (exists_smul_emb_eq _ 1 (toRingHom _ Ω g) ?_).imp fun _ _ ↦
  G.faithful.1 ?_)⟩ <;> simp_all [LE.le, mem_fixingSubgroup_iff, ext_iff]
```
