---
type: lemma
title: "Inclusion of the floor-truncated unipotent subgroup in every frame unitriangular subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram, grh_fi_level, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unipotentBelow_le_unitriGroup"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "126-126"
  statement_hash: "9063b777498d"
  proof_hash: "c265ba3c2c04"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be any square matrix over $`A`$ indexed by $`M=\kappa\sqcup\{z\}`$. Write $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$. Denote the indices in the first and last summands by $`e_{a+1}`$ and $`e^*_{a+1}`$, respectively. Let $`U(J_T)`$ be the group of invertible $`I`$-indexed matrices $`g`$ satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose and the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ has middle block $`T`$ and pairs the two outer summands by identity blocks, with all other blocks zero.

Write $`n=\varrho+1`$. The [level](../definitions/grh_fi_level.md) $`\mathrm{lev}`$ and [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ of a basis index are given by
```math
\begin{aligned}
\mathrm{lev}(e_{a+1})&=a, & \mathrm{lev}(x)&=\varrho\quad(x\in M), & \mathrm{lev}(e^*_{a+1})&=2\varrho-a,\\
\mathrm{fl}(e_{a+1})&=a, & \mathrm{fl}(z)&=\varrho, & \mathrm{fl}(x)&=n\quad(x\in\kappa), & \mathrm{fl}(e^*_{a+1})&=a.
\end{aligned}
```
For $`j\in\mathbb N`$, define $`L_j(x)`$ to be $`\mathrm{lev}(x)`$ when $`\mathrm{fl}(x)< j`$ and $`\varrho`$ otherwise. The subgroup $`\mathcal N_{< j}`$ consists of the $`g\in U(J_T)`$ with $`g_{xy}=\delta_{xy}`$ whenever $`L_j(y)\le L_j(x)`$. For $`l\in\mathbb N`$, the subgroup $`Q_l`$ consists of the $`g\in U(J_T)`$ with $`g_{xy}=\delta_{xy}`$ whenever $`\mathrm{lev}(y)\le \mathrm{lev}(x)`$ and either $`\max(\mathrm{fl}(y),\mathrm{lev}(y))< l`$ or $`n< l`$. Here $`\delta_{xy}`$ is the $`(x,y)`$ entry of the identity matrix over $`A`$. For every $`l,j\in\mathbb N`$, one has
```math
\mathcal N_{< j}\subseteq Q_l.
```

## Proof

The level $`L_j`$ is a nondecreasing function of $`\mathrm{lev}`$: it moves the levels of the indices of floor at least $`j`$, which form an interval around $`\varrho`$, to $`\varrho`$. So $`\mathrm{lev}(y)\le\mathrm{lev}(x)`$ implies $`L_j(y)\le L_j(x)`$. Every entry constrained in $`Q_l`$ has $`\mathrm{lev}(y)\le\mathrm{lev}(x)`$, so it is an identity entry for $`g\in\mathcal N_{< j}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L126-L126)

```lean
lemma unipotentBelow_le_unitriGroup : T.unipotentBelow j ≤ unitriGroup l := by grind
```
