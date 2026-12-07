---
type: lemma
title: "Level forms are spherical outside the level places and their conjugates"
status: draft
source:
  kind: note
depends_on: [grh_alg_form_rep_eq_self_of_mem, grh_max_compact_at_le_level_of]
uses_definitions: [grh_level_places_places, grh_level_places, grh_place_at, grh_level_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.mem_sphericalAt"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "86-87"
  statement_hash: "bdfb92c394f7"
  proof_hash: "d031dae222cb"
---

## Statement

Let $`E`$ be a CM number field equipped, at each infinite place, with a chosen complex embedding inducing that place. Let $`n`$ be a finite matrix index set. Let $`\mathsf P`$ be a [level-places datum](../definitions/grh_level_places.md) with finite chosen and twist index sets. Write $`I`$ for their disjoint union and $`w_i`$ for the corresponding [finite place](../definitions/grh_place_at.md). The map $`i\mapsto w_i`$ is injective and satisfies $`\overline{w_i}\ne w_j`$ for all $`i,j\in I`$. Put $`T=\mathrm{places}(\mathsf P)=\{w_i:i\in I\}`$, the [set of places](../definitions/grh_level_places_places.md) of $`\mathsf P`$, and $`\overline T=\{\bar t:t\in T\}`$, where the bar denotes conjugation of finite places.

For a finite place $`x`$, let $`k_x`$ be the residue field of the ring of integers of the completion $`E_x`$. Let $`H\le\prod_{i\in I}\mathrm{GL}_n(k_{w_i})`$ and let $`\chi\colon H\to(\mathbb C,\cdot)`$ be a monoid homomorphism. Let $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e\colon V_E^\infty\to\mathbb Z`$.

Let $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$, where $`g^*`$ is conjugate transpose for the involution induced by CM conjugation, and let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the product of the local rings of integers at all finite places. Write $`r`$ for the homomorphism on $`K_0`$ given by reduction at the places $`w_i`$, $`K_H=r^{-1}(H)`$ for the corresponding level subgroup, and $`r_H\colon K_H\to H`$ for its reduction map. Let $`R_{\kappa,e}`$ be the right-translation representation of $`G_f`$ on algebraic forms of weight $`(\kappa,e)`$ for the standard definite Hermitian space $`I_n`$.

Let $`\phi\in\mathcal A_{\kappa,e}`$ be a [level form](../definitions/grh_level_form.md) for $`(\mathsf P,H,\chi,\kappa,e)`$, and write $`f`$ for its underlying algebraic form, so that $`R_{\kappa,e}(y)f=\chi(r_H(y))f`$ for every $`y\in K_H`$. For every finite place $`v`$ of $`E`$ with $`v\notin T\cup\overline T`$, let $`K_v`$ be the [local integral subgroup](../definitions/grh_max_compact_at.md) consisting of the elements of $`K_0`$ whose components outside $`\{v,\bar v\}`$ are the identity. Then $`f`$ is spherical at $`v`$, meaning $`R_{\kappa,e}(y)f=f`$ for every $`y\in K_v`$.

## Proof

Let $`y\in K_0`$ have identity components outside $`\{v,\bar v\}`$. Since $`v\notin T\cup\overline T`$, no $`w_i`$ equals $`v`$ or $`\bar v`$, so $`y`$ reduces to the identity at every $`w_i`$. Thus $`y\in K_H`$ with $`r_H(y)=1_H`$, and $`R_{\kappa,e}(y)f=\chi(1_H)f=f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L86-L87)

```lean
lemma LevelForm.mem_sphericalAt {w} (hS : w ∉ S.places.conjClosure) : φ.1 ∈ sphericalAt
  (algFormRep ..) w := by simp [↓algFormRep_eq_self_of_mem, maxCompactAt_le_levelOf hS _]
```
