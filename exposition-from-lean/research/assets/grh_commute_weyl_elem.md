---
type: lemma
title: "The Weyl element of length $l$ commutes with the subgroup fixing the floors below $l$"
status: draft
source:
  kind: note
depends_on: [grh_commute_weyl_on]
uses_definitions: [grh_weyl_elem, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "commute_weylElem"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "208-208"
  statement_hash: "7cf696c1d018"
  proof_hash: "543b6da21686"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and $`\varrho`$ hyperbolic pairs $`(e_a,e_a^*)`$ indexed by $`0\le a<\varrho`$. Let $`U(J_T)=\{g\in\mathrm{GL}(J_T;A):g^*J_Tg=J_T\}`$ be its unitary group, where $`\mathrm{GL}(J_T;A)`$ denotes the group of invertible matrices over $`A`$ with the same index set as $`J_T`$, and $`g^*`$ is conjugate transpose.

Let $`l\in\mathbb N`$, $`s\in U(J_T)`$, and $`p\colon\mathbb N\to A^\times`$. Assign floor $`a`$ to both vectors of the pair $`(e_a,e_a^*)`$, floor $`\varrho`$ to $`z`$, and floor $`\varrho+1`$ to the basis vectors indexed by $`\kappa`$. Let $`H_l`$ be the subgroup of $`U(J_T)`$ fixing every basis vector of floor strictly less than $`l`$. The [Weyl element](../definitions/grh_weyl_elem.md) $`w_{T,l}(p)`$ sends $`e_a`$ to $`p(a)e_a^*`$ and $`e_a^*`$ to $`\overline{p(a)}^{-1}e_a`$ on each existing pair with $`a< l`$, and fixes all other basis vectors. If $`s\in H_l`$, then
```math
w_{T,l}(p)s=s\,w_{T,l}(p).
```

## Proof

The element $`w_{T,l}(p)`$ acts only on the span of the $`e_a,e_a^*`$ with $`a< l`$ and fixes the other basis vectors. An element $`s\in H_l`$ fixes these $`e_a,e_a^*`$, and because it preserves their pairings its rows at these indices are identity rows too. Hence both elements are block diagonal for the same splitting of the basis, with one of them the identity on each block, so they commute.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L208-L208)

```lean
lemma commute_weylElem : s ∈ GT l → Commute (weylElem l p) s := commute_weylOn (by lia)
```
