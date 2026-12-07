---
type: lemma
title: "Almost-everywhere membership in the unipotent subgroup for ascending Heisenberg convolution"
status: draft
source:
  kind: note
depends_on: [grh_ae_mem_floor_unipotent]
uses_definitions: [grh_asc_conv, grh_heisenberg_measure, grh_place_2, grh_split_gram, grh_heisenberg_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ae_ascConv_mem_unipotentBelow"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "460-462"
  statement_hash: "bca11507975b"
  proof_hash: "cbd1edcfee67"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\mathfrak s`$ be a shape with $`\rho`$ hyperbolic pairs, a finite middle-block index set $`\kappa\sqcup\{z\}`$, and a distinguished index $`k_0\in\kappa`$. Let $`T`$ be a matrix over $`A`$ indexed by the middle block, and assume that its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`U(J_T)=\{g\in\mathrm{GL}(A):g^*J_Tg=J_T\}`$, where the matrices are indexed by $`\{0,\ldots,\rho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\rho-1\}`$ and $`g^*`$ denotes conjugate transpose.

For each $`l\in\mathbb N`$, let $`\eta_l`$ be the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) on $`U(J_T)`$. For $`l<\rho`$, this is the pushforward of the product of volume on the coordinate space for floor $`l+1`$ and $`P`$'s measure $`\mathrm{vol}_{A^-}`$ on skew elements, under the map $`(v,\beta)\mapsto\nu_l(v,\beta)`$ given by the [Heisenberg element](../definitions/grh_heisenberg_elem.md) at floor $`l`$. For $`l\ge\rho`$, it is the Dirac mass at the identity. Set $`\mu_0=\delta_1`$ and $`\mu_{l+1}=\mu_l*_m\eta_l`$, where $`*_m`$ denotes multiplicative convolution; thus $`\mu_j=\eta_0\ast_m\cdots\ast_m\eta_{j-1}`$ is the [ascending convolution](../definitions/grh_asc_conv.md).

For a basis index $`u`$, let $`L_j(u)`$ be $`a`$ on the first copy of the index $`a\in\{0,\ldots,\rho-1\}`$ when $`a< j`$, and $`2\rho-a`$ on the last copy when $`a< j`$. Give every other index level $`\rho`$. The subtraction here is ordinary subtraction since $`a<\rho`$. Write $`\mathcal N_{< j}`$ for the block-unipotent subgroup of $`U(J_T)`$ below floor $`j`$, consisting of matrices $`g`$ with $`g_{uv}=\delta_{uv}`$ whenever $`L_j(v)\le L_j(u)`$. Then for every $`j\in\mathbb N`$, $`\mu_j`$-almost every $`g\in U(J_T)`$ belongs to $`\mathcal N_{< j}`$.

## Proof

Induct on $`j`$; all measures involved are s-finite. The case $`j=0`$ holds because $`1\in\mathcal N_{<0}`$. For the step, $`\mu_j`$ is carried by $`\mathcal N_{< j}\subseteq\mathcal N_{< j+1}`$, since $`L_j`$ is obtained from $`L_{j+1}`$ by a nondecreasing map of levels, and $`\eta_j`$ is carried by the floor unipotent subgroup at floor $`j`$, which lies in $`\mathcal N_{< j+1}`$; a convolution of measures carried by the closed, hence measurable, subgroup $`\mathcal N_{< j+1}`$ is carried by it.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L460-L462)

```lean
lemma ae_ascConv_mem_unipotentBelow : ∀ᵐ x ∂ascConv heisenbergMeasure j, x ∈ T.unipotentBelow j :=
  j.rec (by simp [ascConv]) fun _ h ↦ ae_mem_mconv (h.mono (by grind)) (ae_mem_floorUnipotent.mono
  fun _ ↦ (·.2)) (isClosed_of_entries_eq_one mem_unipotentBelow).measurableSet
```
