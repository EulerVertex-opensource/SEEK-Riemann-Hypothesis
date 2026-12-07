---
type: lemma
title: "Measurability of the floor Weyl map"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weyl_on, grh_place_2, grh_split_gram, grh_floor_weyl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "measurable_floorWeyl"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "334-339"
  statement_hash: "d6ae938974f7"
  proof_hash: "e8c767dbbf8f"
---

## Statement

Let $`A`$ be a commutative ring with involution $`c\mapsto\bar c`$, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix $`l\in\mathbb N`$. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and suppose that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit, that is, Hermitian and invertible. The matrix $`J_T`$ has middle block $`T`$ and pairs the two outer blocks of size $`\varrho`$ by identity matrices. Write $`U(J_T)=\{g\in\mathrm{GL}_{2\varrho+|\kappa|+1}(A):g^*J_Tg=J_T\}`$ for its unitary group, with the measurable structure used in the entrywise measurability criterion for unitary-group-valued maps.

Then the map $`c\mapsto s_l(c)`$ from $`A`$ to $`U(J_T)`$, where $`s_l(c)`$ is the [Weyl element at floor](../definitions/grh_floor_weyl.md) $`l`$, is measurable. If $`l<\varrho`$ and $`c`$ is a unit, $`s_l(c)`$ sends $`e_{l+1}`$ to $`c e^*_{l+1}`$ and $`e^*_{l+1}`$ to $`(\bar c)^{-1}e_{l+1}`$, and fixes every other basis vector. If $`l\ge\varrho`$ or $`c`$ is a nonunit, $`s_l(c)`$ is the identity.

## Proof

By the entrywise measurability criterion for unitary-group-valued maps, it suffices that each matrix entry of $`s_l(c)`$ be measurable in $`c`$. The [place structure](../definitions/grh_place_2.md) makes $`A`$ a Polish topological ring with its Borel $`\sigma`$-algebra. The inverse pairs $`\Gamma=\{(c,d)\in A\times A:cd=1\}`$ form a closed subset of $`A\times A`$ by continuity of multiplication, so $`\Gamma`$ is Polish. Its first projection is continuous and injective by uniqueness of inverses in the commutative ring $`A`$. By the Lusin–Souslin theorem, its image, the unit locus, is Borel and the projection has a Borel inverse on that locus. The second coordinate of this inverse is $`c\mapsto c^{-1}`$ on the units. Extending it by zero on the Borel complement gives a measurable map $`i:A\to A`$. For fixed indices, the [Weyl matrix formula](../definitions/grh_weyl_on.md) gives a constant entry off the unit locus. On the unit locus the entry is constant, $`c`$, or $`i(\bar c)`$. Since the involution is continuous, each branch is measurable, and pasting on the Borel unit locus gives a measurable entry.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L334-L339)

```lean
/-- For a place A and any l, the map from A to the unitary group sending c to the Weyl element
w_l(c) (`floorWeyl`) is measurable. -/
@[fun_prop] lemma measurable_floorWeyl [H : IsHermUnit T.splitGram] :
    Measurable (floorWeyl l : A → T.G) :=
  measurable_unitary_of_coe (by
  have : Measurable (@IsUnit A _) := measurableEmbedding_units_val.measurableSet_range.mem
  repeat apply measurable_pi_lambda <;> intro
  simp [floorWeyl, weylOn, eq_ite_iff]; apply_rules [Measurable.ite] <;> measurability)
```
