---
type: lemma
title: "Adelic vectors at the point of a direct sum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_sum, grh_vec_at_point, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.sum_vecAtPoint"
  module: "Lib.Adelic.Unitary.SpaceBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceBasic.lean"
  lines: "73-74"
  statement_hash: "aa2e99a61584"
  proof_hash: "8516efc4d559"
---

## Statement

Let $`I`$ and $`K`$ be finite index sets, and let $`s\colon I\to\mathbb Z^\times`$ and $`t\colon K\to\mathbb Z^\times`$ be sign functions. Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place of $`E`$. Let $`V`$ and $`W`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) over $`E`$, with index sets and sign functions $`(I,s)`$ and $`(K,t)`$ respectively, and let $`x_V,x_W`$ be their points. For every $`y\colon I\to E`$ and $`z\colon K\to E`$, one has the following equality of functions on $`I\sqcup K`$ with values in the adele ring $`\mathbb A_E`$, where $`y\mapsto x_V^{-1}y`$ denotes the [adelic coordinates at the point](../definitions/grh_vec_at_point.md).

```math
x_{V\oplus W}^{-1}(y\oplus z)
=x_V^{-1}y\oplus x_W^{-1}z.
```

Here $`\oplus`$ on functions takes the first function on the left summand and the second on the right. The [direct sum](../definitions/grh_space_sum.md) $`V\oplus W`$ is indexed by $`I\sqcup K`$ with sign function $`s\sqcup t`$.

## Proof

The point of $`V\oplus W`$ is $`\mathrm{diag}(x_V,x_W)`$, whose inverse is $`\mathrm{diag}(x_V^{-1},x_W^{-1})`$, and the diagonal embedding acts coordinatewise, so multiplying the image of $`y\oplus z`$ by this inverse gives $`x_V^{-1}y\oplus x_W^{-1}z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceBasic.lean#L73-L74)

```lean
lemma sum_vecAtPoint y z : (V.sum W).vecAtPoint (y ⊕ᵥ z) =
  V.vecAtPoint y ⊕ᵥ W.vecAtPoint z := by simp
```
