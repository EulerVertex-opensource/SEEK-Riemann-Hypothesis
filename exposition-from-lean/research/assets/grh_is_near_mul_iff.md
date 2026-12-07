---
type: lemma
title: "Nearness is invariant under left multiplication by the unitriangular subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_near, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.isNear_mul_iff"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "28-29"
  statement_hash: "f971e16af7c8"
  proof_hash: "4ecd2ce892be"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md) for these data. Let $`\iota`$ be a finite index set, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`m,j\in\mathbb N`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Assume that its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, formed by adjoining $`\varrho`$ hyperbolic pairs, is Hermitian and invertible. Let $`G=U(J_T)`$, the group of invertible matrices $`u`$ satisfying $`u^*J_Tu=J_T`$, where $`u^*`$ denotes conjugate transpose. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), with box $`B_{\mathrm{box}}\subseteq G`$, and let $`Q_j\le G`$ be the subgroup unitriangular on the first $`j`$ frame vectors, attached to $`T`$. A point $`x\in G`$ is [near](../definitions/grh_is_near.md) at $`j`$ if there exists $`u\in Q_j`$ with $`ux\in B_{\mathrm{box}}`$. For every $`g,\xi\in G`$ with $`\xi\in Q_j`$, one has

```math
\xi g\ \text{is near at}\ j\quad\Longleftrightarrow\quad g\ \text{is near at}\ j.
```

## Proof

Suppose $`\xi g`$ is near at $`j`$. By definition, there is a $`u\in Q_j`$ with $`u(\xi g)\in B_{\mathrm{box}}`$. Since $`Q_j`$ is a subgroup and $`\xi\in Q_j`$, the product $`u\xi`$ belongs to $`Q_j`$. Associativity gives $`(u\xi)g=u(\xi g)\in B_{\mathrm{box}}`$, so $`u\xi`$ witnesses that $`g`$ is near at $`j`$.

Conversely, suppose $`g`$ is near at $`j`$ and choose $`v\in Q_j`$ with $`vg\in B_{\mathrm{box}}`$. The subgroup contains $`\xi^{-1}`$ and therefore contains $`v\xi^{-1}`$. By associativity and the inverse law,

```math
(v\xi^{-1})(\xi g)=v(\xi^{-1}\xi)g=vg\in B_{\mathrm{box}}.
```

Thus $`v\xi^{-1}`$ witnesses that $`\xi g`$ is near at $`j`$. These two witness transformations are right multiplication by $`\xi`$ and by its inverse, which are mutually inverse bijections of $`Q_j`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L28-L29)

```lean
@[simp] lemma Level.isNear_mul_iff (h : ξ ∈ unitriGroup j) : F.IsNear j (ξ * g) ↔ F.IsNear j g :=
    (Equiv.mulRight ξ).exists_congr (by simp_all [mul_mem_cancel_right])
```
