---
type: lemma
title: "Invariance of the floor weight under left multiplication by the floor unitriangular subgroup"
status: draft
source:
  kind: note
depends_on: [grh_floor_values_mul]
uses_definitions: [grh_floor_weight, grh_place_2, grh_split_gram, grh_level_2, grh_floor_values, grh_fi_level, grh_floor_of, grh_agree_with_one_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.floorWeight_mul_left"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "76-77"
  statement_hash: "3946cd876707"
  proof_hash: "33e3df032f01"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`m,j\in\mathbb N`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Assume its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic pairs, is Hermitian and invertible. Write $`G=U(J_T)`$ for its unitary group and $`Q_j`$ for the floor unitriangular subgroup of $`G`$, unitriangular on the first $`j`$ frame vectors. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md). For all $`x,y,\xi\in G`$, if $`\xi\in Q_j`$, then

```math
\wp_j(\xi x,\xi xy)=\wp_j(x,xy).
```

Here the [floor weight](../definitions/grh_floor_weight.md) $`\wp_j`$ takes values in $`[0,\infty]`$ and is the product of $`\mathrm{vol}(\mathfrak g_a(x,xy))^{s}`$ over $`a\in\{0,\ldots,\varrho-1\}`$ with $`a< j`$, where $`\mathfrak g_a`$ is the set of [floor values](../definitions/grh_floor_values.md), $`s=\max\{0,|\iota|-(3(\varrho+1)+1+m)\}`$, and the empty product is $`1`$.

## Proof

Write $`n=\varrho+1`$, and denote the [level](../definitions/grh_fi_level.md) and the [floor](../definitions/grh_floor_of.md) of a basis index $`v`$ by $`\ell(v)`$ and $`\mathrm{fl}(v)`$, respectively. By the definition of $`Q_k`$ as a [subgroup agreeing with the identity on a relation](../definitions/grh_agree_with_one_on.md), an element of $`Q_k`$ agrees with the identity at every matrix entry $`(u,v)`$ for which $`\ell(v)\le\ell(u)`$ and either $`\max\{\mathrm{fl}(v),\ell(v)\}< k`$ or $`n< k`$. If $`k\le j`$, each of the latter two strict inequalities with right-hand side $`k`$ implies the corresponding inequality with right-hand side $`j`$. Thus every entry required to agree with the identity for $`Q_k`$ is also required to do so for $`Q_j`$. Both subgroups lie in the same unitary group, so $`Q_j\subseteq Q_k`$.

Fix any $`a\in\{0,\ldots,\varrho-1\}`$ with $`a< j`$. Then $`a+1\le j`$, so $`\xi\in Q_{a+1}`$. [The invariance of floor values under the unitriangular subgroup](grh_floor_values_mul.md) at index $`a`$ gives

```math
\mathfrak g_a(\xi x,\xi xy)=\mathfrak g_a(x,xy).
```

Taking the volume of these equal sets and raising both sides to the same natural exponent $`s`$ gives equality of the factors at $`a`$. Hence the products over the common index set are equal. When the index set is empty, both products are $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L76-L77)

```lean
@[simp] lemma Level.floorWeight_mul_left : F.floorWeight j (ξ * x) y = F.floorWeight j x y :=
  prod_congr rfl (by grind [floorValues_mul])
```
