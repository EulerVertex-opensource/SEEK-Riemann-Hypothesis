---
type: lemma
title: "Antitonicity of the unitriangular subgroups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram, grh_fi_level, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unitriGroup_anti"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "128-128"
  statement_hash: "233a8fbe6176"
  proof_hash: "41e7876d4acb"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$, $`n=\varrho+1`$, and $`I=\mathrm{Fin}(\varrho)\sqcup M\sqcup\mathrm{Fin}(\varrho)`$, with $`\mathrm{Fin}(\varrho)=\{0,\ldots,\varrho-1\}`$. Let $`T`$ be any $`M\times M`$ matrix over $`A`$. Write $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$, identity blocks pairing the outer summands, and zeros in the other blocks. Let $`G_T=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$, where $`g^*`$ denotes conjugate transpose.

Write $`\mathrm{lev}`$ for the [level function](../definitions/grh_fi_level.md) on $`I`$. Its values are $`a`$ on a first-block index $`a`$, $`\varrho`$ on $`M`$, and $`2\varrho-a`$ on a last-block index $`a`$. Write $`\mathrm{fl}`$ for the [floor function](../definitions/grh_floor_of.md) on $`I`$. Its values are $`a`$ on index $`a`$ of either outer block, $`\varrho`$ at $`z`$, and $`n`$ on $`\kappa`$. For each $`\ell\in\mathbb N`$, let $`Q_\ell`$ be the subgroup of $`G_T`$ consisting of the matrices $`g`$ satisfying $`g_{ij}=\delta_{ij}`$ for every $`i,j\in I`$ such that

```math
\mathrm{lev}(j)\le\mathrm{lev}(i)
\quad\text{and}\quad
\bigl(\max\{\mathrm{fl}(j),\mathrm{lev}(j)\}<\ell\ \text{or}\ n<\ell\bigr).
```

The map $`\ell\mapsto Q_\ell`$ is antitone. For every $`\ell,m\in\mathbb N`$ with $`\ell\le m`$, one has $`Q_m\subseteq Q_\ell`$.

## Proof

For $`\ell\le m`$, every pair $`(i,j)`$ satisfying the defining condition at threshold $`\ell`$ satisfies it at threshold $`m`$. So an element of $`Q_m`$ meets all the identity-entry conditions of $`Q_\ell`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L128-L128)

```lean
lemma unitriGroup_anti : Antitone T.unitriGroup := by grind
```
