---
type: definition
title: "Inverse floor weight on the near set"
status: draft
depends_on: [grh_is_near, grh_floor_weight, grh_place_2, grh_split_gram, grh_level_2, grh_floor_values, grh_bessel_index, grh_close_pairs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.invWeight"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "259-259"
  statement_hash: "235e48b7448a"
  proof_hash: "7b173608a520"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md). Let $`\iota`$ be a finite index set, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$. Assume that the [split Gram matrix](grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic pairs to $`T`$, is Hermitian and invertible. Write $`G=U(J_T)`$ for the group of invertible matrices $`u`$ satisfying $`u^*J_Tu=J_T`$.

For $`m\in\mathbb N`$, take a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$ with compact box $`B_{\mathrm{box}}`$. For every $`j\in\mathbb N`$ and every $`x\in G`$, we write $`\check\wp_{j,x}`$ for the inverse weight, the function $`G\to[0,\infty]`$ given by

```math
\check\wp_{j,x}(z)=
\begin{cases}
\displaystyle\left(\prod_{\substack{a\in\{0,\ldots,\varrho-1\}\\a< j}}\mathrm{vol}_A\bigl(\mathfrak g_a(z,zx)\bigr)^{s_F}\right)^{-1},
& \text{if there exists }\xi\in Q_j\text{ with }\xi z\in B_{\mathrm{box}},\\
0,&\text{otherwise},
\end{cases}
```

where $`Q_j`$ is the subgroup of $`G`$ unitriangular on the first $`j`$ frame vectors, so that the first case says that $`z`$ [is near](grh_is_near.md) at $`j`$, and $`s_F=\max\{0,|\iota|-[3(\varrho+1)+1+m]\}`$. Thus on the near set $`\check\wp_{j,x}(z)`$ is the reciprocal of the [floor weight](grh_floor_weight.md) $`\wp_j(z,zx)`$. Here $`a< j`$ compares the zero-based index $`a`$ with the natural number $`j`$, and $`\mathrm{vol}_A`$ is the given measure on $`A`$. The set $`\mathfrak g_a(z,zx)`$ of [floor values](grh_floor_values.md) consists of the coordinates $`w(e_a^*)`$ of vectors $`w\in A^{I_{\mathrm{Bessel}}}`$, where $`I_{\mathrm{Bessel}}`$ is the [Bessel index set](grh_bessel_index.md), for which $`(z^{-1}w,(zx)^{-1}w)`$ lies in the set $`\mathcal B^{(2)}`$ of [close pairs](grh_close_pairs.md) and $`w(e_b^*)=0`$ for every $`b\in\{0,\ldots,\varrho-1\}`$ with $`b< a`$. The product is taken in the extended nonnegative reals. An empty product is $`1`$, and a zeroth power is $`1`$ even for base $`0`$ or $`\infty`$. On the near set, the reciprocal uses $`0^{-1}=\infty`$ and $`\infty^{-1}=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L259-L259)

```lean
/-- The function z ↦ 1/℘_j(z, zx), the inverse weight (`Level.floorWeight`) of the pair (z, zx), on
the points z near at j, and 0 elsewhere. -/
def invWeight := {z | F.IsNear j z}.indicator fun z ↦ (F.floorWeight j z x)⁻¹
```
