---
type: lemma
title: "The floor subgroup is trivial at levels at least $\\varrho+2$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "floorGroup_eq_bot"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "134-135"
  statement_hash: "00d9b3bc1743"
  proof_hash: "627b17d83df6"
---

## Statement

Let $`A`$ be a commutative ring with involution. Let $`\mathfrak{s}`$ be a shape consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ and $`B=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$. Let $`T`$ be any $`M\times M`$ matrix over $`A`$. Its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ has middle block $`T`$ and pairs the two outer blocks by identity matrices. Write $`U(J_T)=\{g\in\mathrm{GL}_B(A):g^*J_Tg=J_T\}`$, where $`g^*`$ is the conjugate transpose.

The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ of an index $`a`$ in either outer copy of $`\{0,\ldots,\varrho-1\}`$ is $`a`$, the floor of $`z`$ is $`\varrho`$, and the floor of each index in $`\kappa`$ is $`\varrho+1`$. For $`l\in\mathbb N`$, let $`H_l`$ be the subgroup of $`U(J_T)`$ whose elements agree with the identity matrix in every column of floor less than $`l`$. If $`\varrho+2\le l`$, then

```math
H_l=\{1\}.
```

## Proof

Every index has floor at most $`\varrho+1< l`$, so every column of an element of $`H_l`$ is an identity column and the element is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L134-L135)

```lean
lemma floorGroup_eq_bot (h : 𝔰.ϱ + 2 ≤ l) : T.GT l = ⊥ :=
  bot_unique fun _ _ ↦ by ext; push_cast; grind
```
