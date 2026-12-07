---
type: lemma
title: "The floor weight at a successor index"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_floor_weight, grh_floor_values, grh_volume_exponent, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.floorWeight_succ"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "68-70"
  statement_hash: "eebc1de28839"
  proof_hash: "d1a740078016"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure with volume measure $`\mathrm{vol}`$, and a [place structure](../definitions/grh_place_2.md) for these data. Let $`\iota`$ be a finite index set, and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`m\in\mathbb N`$, and let $`a\in\{0,\ldots,\varrho-1\}`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and assume its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), and let $`x,y\in U(J_T)=\{u\in\mathrm{GL}(A):u^*J_Tu=J_T\}`$, where the matrices in this group are indexed by the full split basis and $`u^*`$ denotes conjugate transpose. Then

```math
\wp_{a+1}(x,xy)
=\wp_a(x,xy)\,\mathrm{vol}\bigl(\mathfrak g_a(x,xy)\bigr)^{s_F}.
```

Here $`\wp_j`$ is the [floor weight](../definitions/grh_floor_weight.md), $`\mathfrak g_a`$ is the set of [floor values](../definitions/grh_floor_values.md), and the two floor-weight indices $`a`$ and $`a+1`$ are natural numbers. The products and powers are taken in $`[0,\infty]`$, with natural exponent the [volume exponent](../definitions/grh_volume_exponent.md) $`s_F=\max\{\#\iota-(3(\varrho+1)+1+m),0\}`$.

## Proof

Write $`I=\{b\in\mathbb N:b<\varrho\}`$. For $`b\in I`$, set $`c_b=\mathrm{vol}(\mathfrak g_b(x,xy))^{s_F}`$. By the definition of the floor weight, for each natural number $`j`$ we have

```math
\wp_j(x,xy)=\prod_{\substack{b\in I\\b< j}}c_b.
```

Since $`a,b`$ are natural numbers, $`b< a+1`$ is equivalent to $`b\le a`$. Consequently, the indices in $`I`$ with $`b< a+1`$ are the disjoint union of the indices with $`b< a`$ and the singleton $`\{a\}`$. The singleton lies in $`I`$ because $`a<\varrho`$. The finite product over this disjoint union is the product over the first set times $`c_a`$, by associativity and commutativity of multiplication in $`[0,\infty]`$. Substituting the definitions gives the claimed identity. When $`a=0`$, the first set is empty and its product is $`1`$. When $`a=\varrho-1`$, the successor product runs over all of $`I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L68-L70)

```lean
lemma Level.floorWeight_succ : F.floorWeight (a + 1) x y =
  F.floorWeight a x y * volume (F.floorValues a x y) ^ F.volumeExponent := by
  simp [floorWeight, filter_gt_eq_Iio, prod_Iio_mul_eq_prod_Iic, filter_ge_eq_Iic]
```
