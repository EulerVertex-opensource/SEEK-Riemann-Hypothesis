---
type: definition
title: "Nearness to the level box at index $j$"
status: draft
depends_on: [grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.IsNear"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "64-64"
  statement_hash: "60c06629e4da"
  proof_hash: "7cd2549ba2d8"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md). Let $`\iota`$ be a finite index set, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`m\in\mathbb N`$. Let $`T`$ be an $`A`$-valued square matrix indexed by $`\kappa\sqcup\{z\}`$. Write $`J_T`$ for the [split Gram matrix](grh_split_gram.md) with middle block $`T`$ and identity blocks pairing the two outer copies of $`\{0,\ldots,\varrho-1\}`$, with all other blocks zero. Assume $`J_T`$ is Hermitian and invertible, and write $`G=U(J_T)`$ for the group of invertible matrices $`u`$ satisfying $`u^{\mathrm H}J_Tu=J_T`$.

Fix a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, and write $`B_{\mathrm{box}}\subseteq G`$ for its compact box. For every $`j\in\mathbb N`$ and $`g\in G`$, we say that $`g`$ is near at $`j`$ if

```math
g\ \text{is near at}\ j\;\Longleftrightarrow\;\exists\,\xi\in Q_j\text{ such that }\xi g\in B_{\mathrm{box}},
```

where $`Q_j`$ is the subgroup of $`G`$ unitriangular on the first $`j`$ frame vectors. Explicitly, $`Q_j`$ consists of the matrices $`\xi\in G`$ whose entry in row $`p`$ and column $`q`$ equals the corresponding identity-matrix entry whenever

```math
\ell(q)\le\ell(p)\quad\text{and}\quad
\bigl(\max\{f(q),\ell(q)\}< j\ \text{or}\ \varrho+1< j\bigr).
```

On an index $`a\in\{0,\ldots,\varrho-1\}`$ in the first or last block, the floor $`f`$ is $`a`$ in both cases, and the level $`\ell`$ is $`a`$ in the first block and $`2\varrho-a`$ in the last. On the middle block, $`\ell=\varrho`$, while $`f(z)=\varrho`$ and $`f(q)=\varrho+1`$ for $`q\in\kappa`$. Thus $`g`$ is near at $`j`$ exactly when the right coset $`Q_jg`$ meets $`B_{\mathrm{box}}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L64-L64)

```lean
/-- The point g is near at j: the coset Q_j g meets the box Bx of the level. -/
def IsNear j g := ∃ ξ ∈ unitriGroup j, ξ * g ∈ F.boxSet
```
