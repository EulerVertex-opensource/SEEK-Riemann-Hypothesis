---
type: lemma
title: "Continuity of the global Artin map on finite ideles"
status: draft
source:
  kind: note
depends_on: [lib_global_artin_reciprocity]
uses_definitions: [grh_artin_map_2, grh_is_pro_galois, grh_artin_at, lib_local_global_artin_maps]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "continuous_artinMap"
  module: "Lib.ClassField.Global.AlbertBrauerHasseNoether"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/AlbertBrauerHasseNoether.lean"
  lines: "157-158"
  statement_hash: "9e4d8fad4648"
  proof_hash: "b0ff0c80a4f4"
---

## Statement

Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`\Gamma`$ be a group equipped with a topology and an action on $`\Omega`$ by field automorphisms. Assume that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. This means that $`\Omega/K`$ is Galois, $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, $`\Gamma`$ is a compact, totally disconnected topological group, and the stabilizer of every $`x\in\Omega`$ is open in $`\Gamma`$. Then the [global Artin homomorphism](../definitions/grh_artin_map_2.md)

```math
\mathrm{Art}\colon \mathbb A_{K,f}^\times\longrightarrow \Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}
```

is continuous for the finite idele topology on the domain and the quotient topology on the target. Here $`\mathbb A_{K,f}`$ is the finite adele ring of $`K`$.

## Proof

We compare $`\mathrm{Art}`$ with the global norm residue symbol of [Artin's global reciprocity law for ideles](../library/neukirch_algebraic_number_theory/assets/lib_global_artin_reciprocity.md), whose continuity is part of that theorem.

**Identifications.** Because the action of $`\Gamma`$ on $`\Omega`$ has fixed field $`K`$, it defines a group homomorphism $`\Gamma\to\mathrm{Gal}(\Omega/K)`$. This homomorphism is continuous for the Krull topology: for every $`x\in\Omega`$, the preimage of the open subgroup $`\mathrm{Gal}(\Omega/K(x))`$ is the stabilizer of $`x`$ in $`\Gamma`$, which is open, and finite intersections of the subgroups $`\mathrm{Gal}(\Omega/K(x))`$ form a neighborhood basis of the identity in $`\mathrm{Gal}(\Omega/K)`$. Since $`\Gamma`$ is compact and $`\mathrm{Gal}(\Omega/K)`$ is Hausdorff, the image of $`\Gamma`$ is compact and therefore closed in $`\mathrm{Gal}(\Omega/K)`$. Because $`\Omega/K`$ is Galois and this closed subgroup has fixed field $`K`$, the infinite Galois correspondence implies that it equals $`\mathrm{Gal}(\Omega/K)`$, so the homomorphism is surjective. Faithfulness of the action gives injectivity. Thus $`\Gamma\to\mathrm{Gal}(\Omega/K)`$ is a continuous bijection from a compact space to a Hausdorff space, hence a homeomorphism. Since $`\Omega`$ is an algebraic closure of $`K`$, this identifies $`\Gamma`$ with $`G_K`$ as topological groups, and hence $`\Gamma^{\mathrm{ab}}`$ with $`G_K^{\mathrm{ab}}=\mathrm{Gal}(K^{\mathrm{ab}}/K)`$, with $`K^{\mathrm{ab}}\subseteq\Omega`$ the maximal abelian extension.

**Comparison.** Let $`I_K`$ be the idele group and $`r_K=(\,\cdot\,,K^{\mathrm{ab}}/K)\colon I_K\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ the global norm residue symbol; it is the map $`\mathrm{Art}_K`$ of [Local and global Artin maps of a number field](../library/neukirch_algebraic_number_theory/definitions/lib_local_global_artin_maps.md). Let $`\iota\colon\mathbb A_{K,f}^\times\to I_K`$ send a finite idele $`a`$ to the idele with finite components $`a_v`$ and component $`1`$ at every archimedean place. By the relation recorded in the definition of the [global Artin homomorphism](../definitions/grh_artin_map_2.md),

```math
\mathrm{Art}(a)=r_K(\iota(a))^{-1}\qquad(a\in\mathbb A_{K,f}^\times).
```

**Continuity.** Since $`I_K=\mathbb A_{K,f}^\times\times\prod_{v\mid\infty}K_v^\times`$ as topological groups, $`\iota`$ is continuous. The symbol $`r_K`$ is continuous by the cited theorem, and inversion on $`\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ is continuous. Hence $`\mathrm{Art}\colon a\mapsto r_K(\iota(a))^{-1}`$ is continuous for the finite idele topology and the quotient topology on $`\Gamma^{\mathrm{ab}}`$, which is the Krull topology on $`\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ under the identification above.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean#L157-L158)

```lean
/-- The global Artin map from the finite ideles of K to the abelianisation of Γ is continuous. -/
@[fun_prop] lemma continuous_artinMap : Continuous (artinMap Γ) := continuous_iff_isOpen_ker.2
  fun χ ↦ isOpen_of_mem_nhds _ ((nhds 1).3 (eventually_artinAt_eq_one χ) (by aesop_cat))
```
