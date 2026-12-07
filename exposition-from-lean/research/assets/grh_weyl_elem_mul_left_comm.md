---
type: lemma
title: "A Weyl element and its inverse commute with left multiplication by the floor subgroup"
status: draft
source:
  kind: note
depends_on: [grh_commute_weyl_elem]
uses_definitions: [grh_weyl_elem, grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylElem_mul_left_comm"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "212-214"
  statement_hash: "612565bef30f"
  proof_hash: "c8e5f46c4760"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Let $`G(T)`$ be the group of invertible matrices $`u`$ satisfying $`u^*J_Tu=J_T`$, where $`u^*`$ is the conjugate transpose and $`J`$ is the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ formed from $`\varrho`$ hyperbolic pairs and the middle block $`T`$.

For every $`l\in\mathbb N`$, every $`g,s\in G(T)`$, and every $`p\colon\mathbb N\to A^\times`$, let $`w=w_{T,l}(p)`$ be the [Weyl element](../definitions/grh_weyl_elem.md). On each hyperbolic pair of zero-based index $`a<\min(l,\varrho)`$ it sends $`e_a`$ to $`p(a)e_a^*`$ and $`e_a^*`$ to $`\overline{p(a)}^{-1}e_a`$, and it fixes the other basis vectors. Let $`H_l`$ be the subgroup of $`G(T)`$ fixing every basis vector whose index $`j`$ satisfies $`\mathrm{fl}(j)< l`$, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md). If $`s\in H_l`$, then both identities hold:

```math
w(sg)=s(wg),\qquad w^{-1}(sg)=s(w^{-1}g).
```

## Proof

Since $`w`$ commutes with every element of $`H_l`$, associativity gives $`w(sg)=(ws)g=(sw)g=s(wg)`$. Also $`w^{-1}s=sw^{-1}`$, as the inverse of an element commuting with $`s`$, which gives the second identity in the same way.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L212-L214)

```lean
lemma weylElem_mul_left_comm (h : s ∈ GT l) : weylElem l p * (s * g) = s * (weylElem l p * g) ∧
  (weylElem l p)⁻¹ * (s * g) =
  s * ((weylElem l p)⁻¹ * g) := by simp [← weylElem_star, (commute_weylElem h).left_comm, -weylElem]
```
