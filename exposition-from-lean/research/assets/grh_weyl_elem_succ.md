---
type: lemma
title: "Successor identity for Weyl elements"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weyl_elem, grh_floor_weyl, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylElem_succ"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "202-203"
  statement_hash: "cf4df94decf6"
  proof_hash: "8065e00b97d1"
---

## Statement

Let $`A`$ be a commutative ring with involution $`c\mapsto\bar c`$. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ for the middle basis index set and let $`T`$ be any $`M\times M`$ matrix over $`A`$. Let $`G(T)`$ be the group of invertible matrices $`g`$ satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose and $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and identity pairings between the two outer blocks.

Index the hyperbolic pairs $`(e_a,e_a^*)`$ by $`0\le a<\varrho`$. For every $`l\in\mathbb N`$ and every $`p\colon\mathbb N\to A^\times`$, write $`p_a`$ for the underlying scalar of $`p(a)`$. The [Weyl element](../definitions/grh_weyl_elem.md) $`w_{T,l}(p)`$ acts on each pair with $`a< l`$ by $`e_a\mapsto p_a e_a^*`$ and $`e_a^*\mapsto(\overline{p_a})^{-1}e_a`$, and fixes all other basis vectors. The [Weyl element at floor](../definitions/grh_floor_weyl.md) $`l`$, $`s_l(p_l)`$, applies the same rule just to the pair with index $`l`$ if $`l<\varrho`$, and is the identity if $`l\ge\varrho`$. Then in $`G(T)`$,

```math
w_{T,l+1}(p)=s_l(p_l)\,w_{T,l}(p).
```

## Proof

Check both sides on basis vectors. On the pairs with $`a< l`$ only $`w_{T,l}(p)`$ acts. On the pair $`a=l`$, which exists only if $`l<\varrho`$, only $`s_l(p_l)`$ acts. Each acts by the same rule as $`w_{T,l+1}(p)`$, and all three elements fix every other basis vector.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L202-L203)

```lean
lemma weylElem_succ : (weylElem (l + 1) p : T.G) =
  floorWeyl l (p l).1 * weylElem l p := by ext; simp; grind
```
