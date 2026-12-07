---
type: lemma
title: "Unitriangular action preserves a dual coordinate when earlier dual coordinates vanish"
status: draft
source:
  kind: note
depends_on: [grh_unitri_group_dual_row]
uses_definitions: [grh_e_star]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unitriGroup_mulVec_dual"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "240-242"
  statement_hash: "0d6e801fbaff"
  proof_hash: "063a76601470"
---

## Statement

Let $`A`$ be a commutative ring with involution. Fix a shape $`\mathfrak{s}=(\rho,\kappa,k_0)`$, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`F=\{0,\ldots,\rho-1\}`$, $`M=\kappa\sqcup\{z\}`$, and $`I=F\sqcup M\sqcup F`$. For $`b\in F`$, let $`e_b^*`$ denote the index $`b`$ in the last block of $`I`$. Let $`T`$ be an arbitrary $`M\times M`$ matrix over $`A`$, and let $`G_T`$ be the group of invertible $`I\times I`$ matrices preserving the split Gram matrix with middle block $`T`$ and identity pairings between the first and last blocks. Let $`a\in F`$, $`s\in G_T`$, $`v\colon I\to A`$, and $`j\in\mathbb N`$. Suppose $`s\in Q_j`$, the [unitriangular subgroup](grh_mem_unitri_group.md) of $`G_T`$ at $`j`$, and suppose $`a< j`$, where $`a`$ is viewed as a natural number. If $`v(e_b^*)=0`$ for every $`b\in F`$ with $`b< a`$, then

```math
(sv)(e_a^*)=v(e_a^*).
```

## Proof

By the row description of $`Q_j`$ at $`e_a^*`$, we have $`s_{e_a^*,k}=\delta_{e_a^*,k}`$ for every $`k`$ other than the $`e_b^*`$ with $`b< a`$, and $`v`$ vanishes at those. Hence $`(sv)(e_a^*)=\sum_k s_{e_a^*,k}v(k)=v(e_a^*)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L240-L242)

```lean
lemma unitriGroup_mulVec_dual (hs : s ∈ unitriGroup j) (ha : a < j) (h : ∀ b < a, v (eStar b) = 0) :
  (s.1.1 *ᵥ v) (eStar a) =
  v (eStar a) := congr($(one_mulVec v) _) ▸ sum_congr _ _ (by grind [unitriGroup_dual_row])
```
