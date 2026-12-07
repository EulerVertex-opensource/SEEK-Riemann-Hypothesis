---
type: lemma
title: "Invariance of floor values under left multiplication by the unitriangular subgroup"
status: draft
source:
  kind: note
depends_on: [grh_unitri_group_mul_vec_dual]
uses_definitions: [grh_floor_values, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.floorValues_mul"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "57-61"
  statement_hash: "6bdc26e3abf6"
  proof_hash: "fcf866ce25c8"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) for these data. Let $`\iota`$ be a finite index set, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`m\in\mathbb N`$. Take $`a\in\{0,\ldots,\varrho-1\}`$ and a matrix $`T`$ over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ with middle block $`T`$ and identity blocks pairing the two hyperbolic index blocks is Hermitian and invertible. Set $`V=A^{\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}}`$ and $`G=\{s\in\mathrm{GL}(V):s^*J_Ts=J_T\}`$. Write $`w_{e_b^*}`$ for the coordinate of $`w`$ at index $`b`$ in the last block.

Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), and let $`x,y,\xi\in G`$. Write $`\mathcal B_F`$ for the open set of $`F`$ and $`g_F\in A^\times`$ for its unit. For $`u,v\in G`$, the set of [floor values](../definitions/grh_floor_values.md) is

```math
\mathfrak g_a(u,uv)=\left\{w_{e_a^*}:w\in V,\ u^{-1}w\in\mathcal B_F,\ g_F^{-1}\bigl(u^{-1}w-(uv)^{-1}w\bigr)\in\mathcal B_F,\ \forall b\in\{0,\ldots,\varrho-1\}\ (b< a\Rightarrow w_{e_b^*}=0)\right\}.
```

Let $`Q_l`$ denote the subgroup of $`G`$ unitriangular on the first $`l`$ frame vectors. If $`\xi\in Q_{a+1}`$, then

```math
\mathfrak g_a(\xi x,\xi xy)=\mathfrak g_a(x,xy).
```

## Proof

Fix $`s\in Q_{a+1}`$ and suppose $`w\in V`$ has $`w_{e_b^*}=0`$ for every $`b< a`$. For each $`c\in\{0,\ldots,\varrho-1\}`$ with $`c\le a`$, we have $`c< a+1`$, and $`w_{e_b^*}=0`$ for every $`b< c`$ because $`b< c\le a`$. Applying [the invariance of a dual coordinate under the unitriangular action](grh_unitri_group_mul_vec_dual.md) at $`c`$ with subgroup index $`a+1`$ gives $`(sw)_{e_c^*}=w_{e_c^*}`$. Thus $`sw`$ has the required zero coordinates for $`c< a`$ and has the same coordinate as $`w`$ at $`e_a^*`$.

Suppose $`t\in\mathfrak g_a(x,xy)`$ and choose a witnessing vector $`w`$. Set $`w'=sw`$. By associativity of the matrix action and the group inverse identities, $`(sx)^{-1}w'=x^{-1}w`$ and $`((sx)y)^{-1}w'=(xy)^{-1}w`$, since $`(sx)y=s(xy)`$. The two vectors used in the ball conditions are therefore unchanged, including their difference multiplied by $`g_F^{-1}`$. The coordinate calculation shows that $`w'`$ satisfies every required zero condition and that $`w'_{e_a^*}=t`$. Hence $`t\in\mathfrak g_a(sx,sxy)`$.

This inclusion holds for every $`s\in Q_{a+1}`$ and every first argument $`x\in G`$. Since $`Q_{a+1}`$ is a subgroup, $`\xi^{-1}\in Q_{a+1}`$. Apply the inclusion with $`s=\xi^{-1}`$ and first argument $`\xi x`$. The identity $`\xi^{-1}(\xi x)=x`$ gives the reverse inclusion, and the inclusion with $`s=\xi`$ gives equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L57-L61)

```lean
lemma Level.floorValues_mul (h : ξ ∈ unitriGroup (a + 1)) : F.floorValues a (ξ * x) y =
  F.floorValues a x y := by
  ext
  use .imp' (mulVec ξ⁻¹) ?_, .imp' (mulVec ξ) ?_ <;> simp <;>
    grind [unitriGroup_mulVec_dual, inv_mem h, coe_units_inv, Subgroup.coe_inv]
```
