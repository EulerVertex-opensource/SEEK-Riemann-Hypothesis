---
type: definition
title: "Close pairs of vectors at a level"
status: draft
depends_on: [grh_place_2, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.closePairs"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "72-72"
  statement_hash: "bde587badd4a"
  proof_hash: "cca1e8adeb2f"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md) for these data. Let $`\iota`$ be a finite index set and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`J=\kappa\sqcup\{*\}`$ and $`I=\{0,\ldots,\varrho-1\}\sqcup(J\sqcup\{0,\ldots,\varrho-1\})`$, where $`\{0,\ldots,\varrho-1\}`$ is empty when $`\varrho=0`$. Let $`T`$ be a $`J\times J`$ matrix over $`A`$. Assume its split Gram matrix $`J_T`$, with middle block $`T`$, identity blocks pairing the two outer copies of $`\{0,\ldots,\varrho-1\}`$, and all other blocks zero, is Hermitian and invertible. Let $`m\in\mathbb N`$ and let $`F\in\mathcal L(\iota,T,m)`$ be a [level](grh_level_2.md).

Set $`V=A^I`$. Write $`g_F\in A^\times`$ for the unit of $`F`$ and $`\mathcal B_F\subseteq V`$ for its open set containing zero with compact closure. We write $`\mathcal B^{(2)}`$ for the set of close pairs at $`F`$:

```math
\mathcal B^{(2)}=\{(u,u')\in V\times V\mid u\in\mathcal B_F\ \text{and}\ g_F^{-1}\cdot(u-u')\in\mathcal B_F\}.
```

Here $`g_F^{-1}`$ is inverted in the unit group $`A^\times`$, and as an element of $`A`$ it acts by coordinatewise multiplication on the pointwise difference $`u-u'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L72-L72)

```lean
/-- The set of pairs (u, u') of vectors of V such that u and (u − u')/g lie in the ball 𝔅. -/
abbrev closePairs := {u : _ × _ | u.1 ∈ F.𝔅 ∧ F.g⁻¹.1 • (u.1 - u.2) ∈ F.𝔅}
```
