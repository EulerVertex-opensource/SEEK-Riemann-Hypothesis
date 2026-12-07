---
type: definition
title: "Floor weight from hyperbolic coordinate volumes"
status: draft
depends_on: [grh_floor_values, grh_volume_exponent, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.floorWeight"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "85-85"
  statement_hash: "b0dd2ac1798f"
  proof_hash: "37c92382ef9b"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure with distinguished measure $`\mathrm{vol}_A`$, and a [place structure](grh_place_2.md) for these data. Fix a finite index set $`\iota`$, a shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$, a square matrix $`T`$ over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and $`m\in\mathbb N`$. Write $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$, where $`\{z\}`$ denotes a separate singleton index. Let $`J_T`$ be the [split Gram matrix](grh_split_gram.md), indexed by $`I`$, with middle block $`T`$, identity blocks pairing the first and last blocks, and zero elsewhere. Assume $`J_T`$ is Hermitian and invertible, and let $`G=\{h\in\mathrm{GL}_I(A):h^*J_Th=J_T\}`$, where $`h^*`$ is the conjugate transpose.

Fix a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$. Write $`g`$ for its self-adjoint unit and $`\mathcal B\subseteq A^I`$ for its open neighborhood of zero with compact closure. For each $`j\in\mathbb N`$ and $`x,y\in G`$, we write $`\wp_j(x,xy)\in[0,\infty]`$ for the floor weight

```math
\wp_j(x,xy)
=\prod_{\substack{a\in\{0,\ldots,\varrho-1\}\\a< j}}
\bigl(\mathrm{vol}_A(\mathfrak g_a(x,xy))\bigr)^{s_F},
\qquad s_F=\max\{0,\,|\iota|-(3(\varrho+1)+1+m)\}.
```

Here $`s_F`$ is the [volume exponent](grh_volume_exponent.md) of $`F`$ and $`e_a^*`$ denotes the index of $`a`$ in the last block of $`I`$. The set $`\mathfrak g_a(x,xy)\subseteq A`$ of [floor values](grh_floor_values.md) is the coordinate image

```math
\mathfrak g_a(x,xy)=
\left\{w_{e_a^*}:\ w\in A^I,\ x^{-1}w\in\mathcal B,\
 g^{-1}\bigl(x^{-1}w-(xy)^{-1}w\bigr)\in\mathcal B,\
 w_{e_b^*}=0\ \text{for every }b\in\{0,\ldots,\varrho-1\}\text{ with }b< a\right\}.
```

The group elements act by matrix multiplication on column vectors, and $`g^{-1}`$ acts by scalar multiplication. The exponent is a natural number, so every factor is $`1`$ when $`s_F=0`$, including for base $`0`$ or $`\infty`$. The empty product is $`1`$. For $`j\ge\varrho`$ the product includes every hyperbolic pair.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L85-L85)

```lean
/-- The weight ℘_j(x, xy): the product, over the first j hyperbolic pairs a, of vol(𝔤_a(x,
xy))^s, with 𝔤_a = `Level.floorValues` and s = `Level.volumeExponent`. -/
def floorWeight j x y := ∏ a with a.1 < j, volume (F.floorValues a x y) ^ F.volumeExponent
```
