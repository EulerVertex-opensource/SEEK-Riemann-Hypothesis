---
type: lemma
title: "Measurability of the near set at a level"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_near, grh_place_2, grh_shape_2, grh_split_gram, grh_level_2, grh_agree_with_one_on, grh_fi_level, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.measurableSet_isNear"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "35-37"
  statement_hash: "b2dcd38dfeef"
  proof_hash: "5fc95d37ebbb"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md), and let $`m,j\in\mathbb N`$. Write $`\varrho`$ and $`\kappa`$ for the number of hyperbolic planes and the finite index set of $`\mathfrak s`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$, and assume its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. On the index set $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\}`$, let $`G=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$, where $`g^*`$ is conjugate transpose. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), write $`B_{\mathrm{box}}\subseteq G`$ for its box, and let $`Q_j\leq G`$ be the subgroup unitriangular on the first $`j`$ frame vectors, specified by the identity-entry conditions recalled below. Then the set

```math
\{g\in G:\exists\,\xi\in Q_j,\ \xi g\in B_{\mathrm{box}}\}
```

is measurable in $`G`$.

## Proof

The place structure makes $`A`$ a Hausdorff topological ring with a Polish topology and its Borel measurable structure. The matrix ring on $`I`$ has the finite product topology, and matrix multiplication is continuous because each entry of a product is a finite sum of products of entries. The general linear group has the units topology, induced by $`u\mapsto(u,u^{-1})`$ into two copies of the matrix ring. In these coordinates inversion exchanges the two coordinates, and the product of the pairs for $`u`$ and $`v`$ is $`(uv,v^{-1}u^{-1})`$. Hence multiplication and inversion are continuous on the general linear group and on its subgroup $`G`$. The matrix ring is Polish with its Borel structure, its group of units carries the Borel structure, and $`G`$ carries the induced Borel structure, so closed subsets of $`G`$ are measurable.

By the definition of $`Q_j`$ as a [subgroup agreeing with the identity on a relation](../definitions/grh_agree_with_one_on.md), membership in $`Q_j`$ prescribes that the $`(r,s)`$ entry equals the corresponding identity-matrix entry whenever $`\ell(s)\leq\ell(r)`$ and either $`\max(\mathrm{fl}(s),\ell(s))< j`$ or $`\varrho+1< j`$. Here $`\ell`$ is the [level of an index](../definitions/grh_fi_level.md) and $`\mathrm{fl}`$ is the [floor of a basis index](../definitions/grh_floor_of.md). Each prescribed equality defines a closed subset of $`G`$, since entry evaluation is continuous and singletons in $`A`$ are closed. Their intersection is $`Q_j`$. This is the closedness of a unitary subgroup defined by identity-matrix entries. The definition of a level requires $`B_{\mathrm{box}}`$ to be compact.

The pointwise product $`Q_jB_{\mathrm{box}}=\{qb:q\in Q_j,\ b\in B_{\mathrm{box}}\}`$ is closed. To see this, first note that the result is immediate if $`B_{\mathrm{box}}`$ is empty. Otherwise, let $`g_0\notin Q_jB_{\mathrm{box}}`$. For each $`b\in B_{\mathrm{box}}`$ we have $`g_0b^{-1}\notin Q_j`$. By continuity of $`(g,c)\mapsto gc^{-1}`$ and closedness of $`Q_j`$, there are open neighborhoods $`U_b`$ of $`g_0`$ and $`V_b`$ of $`b`$ such that $`gc^{-1}\notin Q_j`$ for every $`(g,c)\in U_b\times V_b`$. Finitely many of the $`V_b`$ cover $`B_{\mathrm{box}}`$ by compactness. The intersection of the corresponding $`U_b`$ is a neighborhood of $`g_0`$ on which $`gc^{-1}\notin Q_j`$ for every $`c\in B_{\mathrm{box}}`$. It is therefore disjoint from $`Q_jB_{\mathrm{box}}`$. This proves that the product of a closed set and a compact set is closed, as used here.

If $`\xi\in Q_j`$ and $`\xi g\in B_{\mathrm{box}}`$, then $`g=\xi^{-1}(\xi g)\in Q_jB_{\mathrm{box}}`$ because $`Q_j`$ is a subgroup. Conversely, if $`g=qb`$ with $`q\in Q_j`$ and $`b\in B_{\mathrm{box}}`$, then $`q^{-1}\in Q_j`$ and $`q^{-1}g=b\in B_{\mathrm{box}}`$. Thus the stated near set equals $`Q_jB_{\mathrm{box}}`$, so it is measurable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L35-L37)

```lean
lemma Level.measurableSet_isNear : MeasurableSet {g | F.IsNear j g} := ((isClosed_of_entries_eq_one
  (S := unitriGroup j) .rfl).mul_right_of_isCompact F.box_spec.1).measurableSet.congr
  (ext fun _ ↦ inv_surjective.exists.trans (by simp [IsNear, inv_mul_eq_iff_eq_mul]))
```
