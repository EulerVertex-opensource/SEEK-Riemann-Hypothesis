---
type: lemma
title: "Inclusion of the local integral subgroup away from the level places and their conjugates"
status: draft
source:
  kind: note
depends_on: [grh_inf_trivial_on_le_level_of]
uses_definitions: [grh_level_of_2, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "maxCompactAt_le_levelOf"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "29-31"
  statement_hash: "ee699909bd23"
  proof_hash: "0c5ff22b3391"
---

## Statement

Let $`E`$ be a CM number field, let $`N`$ be a finite matrix index set, and let $`I`$ be an arbitrary index set. Let $`u\colon I\to\Sigma_f`$ be a family of finite places, let $`w`$ be a finite place of $`E`$, and let $`H\leq\prod_{i\in I}\mathrm{GL}_N(k_{u(i)})`$, where $`k_v`$ is the residue field of the ring of integers of the completion $`E_v`$. Write $`\bar v`$ for the complex conjugate of a finite place $`v`$ and $`S=u(I)`$.

Let $`G_f`$ be the group of matrices $`g\in\mathrm{GL}_N(\mathbb A_{E,f})`$ satisfying $`g^*g=1`$, with $`g^*`$ the conjugate transpose for the adelic involution induced by complex conjugation. Let $`K_0=G_f\cap\mathrm{GL}_N(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. Let $`K_w`$ be the integral subgroup supported at $`w`$ and its conjugate: the subgroup of $`K_0`$ whose elements have identity component at every finite place outside $`\{w,\bar w\}`$. Let $`K(u,H)`$ be the [congruence level subgroup](../definitions/grh_level_of_2.md): the subgroup of $`K_0`$ whose elements have a tuple of reductions at the places $`u(i)`$ belonging to $`H`$.

If $`w\notin S\cup\{v\in\Sigma_f:\bar v\in S\}`$, then
```math
K_w\subseteq K(u,H).
```

## Proof

An element $`g\in K_w`$ lies in $`K_0`$ and has identity component at every finite place other than $`w`$ and $`\bar w`$. The hypothesis says that no $`u(i)`$ equals $`w`$ or $`\bar w`$, so $`g`$ has identity component, hence identity reduction, at every $`u(i)`$, and the tuple of its reductions is $`1\in H`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L29-L31)

```lean
lemma maxCompactAt_le_levelOf {ι} {u : ι → FinPlace E} {w H} (h : w ∉ (Set.range u).conjClosure) :
  maxCompactAt n w ≤ levelOf u H :=
  .trans (by simp_all [LE.le]; grind [star_star]) inf_trivialOn_le_levelOf
```
