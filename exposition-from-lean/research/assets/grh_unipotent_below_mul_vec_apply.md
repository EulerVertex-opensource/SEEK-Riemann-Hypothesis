---
type: lemma
title: "Coordinate preservation under the subgroup unipotent below a floor"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_e_star, grh_floor_of, grh_fi_level, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unipotentBelow_mulVec_apply"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "229-231"
  statement_hash: "a634d56c0a10"
  proof_hash: "0d0f0a6bfd7d"
---

## Statement

Let $`A`$ be a commutative ring with involution. Fix a shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`F=\{b\in\mathbb N:b<\varrho\}`$, $`M=\kappa\sqcup\{z\}`$, and $`I=F\sqcup M\sqcup F`$. Write $`e_b`$ and $`e_b^*`$ for the [indices](../definitions/grh_e_star.md) labeled by $`b`$ in the first and last copies of $`F`$. The [floor](../definitions/grh_floor_of.md) function $`\mathrm{fl}`$ takes value $`b`$ on $`e_b`$ and $`e_b^*`$, value $`\varrho+1`$ on $`\kappa`$, and value $`\varrho`$ on $`z`$. The [level](../definitions/grh_fi_level.md) function $`\mathrm{lev}`$ takes value $`b`$ on $`e_b`$, value $`\varrho`$ on $`M`$, and value $`2\varrho-b`$ on $`e_b^*`$. Here $`b<\varrho`$ ensures that the truncated subtraction on $`\mathbb N`$ agrees with ordinary subtraction.

Let $`T\in A^{M\times M}`$ and let $`U(J_T)`$ be the group of invertible $`I\times I`$ matrices preserving the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ with middle block $`T`$ and identity blocks pairing the two copies of $`F`$. For $`j\in\mathbb N`$, let $`\mathcal N_{< j}`$ be the subgroup of $`U(J_T)`$ that is block upper triangular with identity diagonal blocks for the block levels $`L_j(k)=\mathrm{lev}(k)`$ if $`\mathrm{fl}(k)< j`$ and $`L_j(k)=\varrho`$ if $`j\le \mathrm{fl}(k)`$, ordered by increasing level.

Let $`g\in U(J_T)`$, $`v\colon I\to A`$, and $`j\in\mathbb N`$. Suppose $`g\in \mathcal N_{< j}`$ and that $`v(e_b^*)=0`$ for every $`b\in F`$ with $`b< j`$. Then for every $`i\in I`$ with $`j\le \mathrm{fl}(i)`$ or $`\varrho<\mathrm{lev}(i)`$, one has $`(gv)(i)=v(i)`$.

## Proof

Since $`g`$ is block unitriangular for $`L_j`$, we have $`g_{ik}=\delta_{ik}`$ whenever $`L_j(k)\le L_j(i)`$, and the hypothesis on $`i`$ gives $`L_j(i)\ge\varrho`$. Every column $`k`$ with $`L_j(k)>\varrho`$ is some $`e_b^*`$ with $`b< j`$, where $`v(k)=0`$. Hence $`(gv)(i)=\sum_k g_{ik}v(k)=\sum_k\delta_{ik}v(k)=v(i)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L229-L231)

```lean
lemma unipotentBelow_mulVec_apply (hν : g ∈ unipotentBelow j) (hv : ∀ b : Fin _, b < j →
  v (eStar b) = 0) i (hi : j ≤ floorOf i ∨ 𝔰.ϱ < level i) : (g *ᵥ v) i =
  v i := congr($(one_mulVec v) i) ▸ sum_congr _ _ (by grind [level_le_or_exists_dual ·])
```
