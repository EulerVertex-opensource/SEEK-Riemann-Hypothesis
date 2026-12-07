---
type: lemma
title: "A split-level set of finite places is disjoint from its conjugate"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_split_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.disjoint_star"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "383-383"
  statement_hash: "1da709a2cdd4"
  proof_hash: "39a6981de151"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`c`$ for the involution on the finite places of $`E`$ given by pulling back prime ideals along complex conjugation on $`\mathcal O_E`$. Let $`P`$ be a finite set of finite places of $`E`$, and let $`N\in\mathbb N`$. Assume that $`P`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$, which consists of the following four conditions:

- For every $`w\in P`$, one has $`c(w)\notin P`$.
- For every $`w\in P`$, the absolute norm of $`w`$ equals $`N`$.
- For every $`w\in P`$, the multiplicative valuation of $`N`$ in the completion $`E_w`$ equals $`\exp(-1)`$, the value of a uniformizer.
- For every finite place $`w`$, the image of $`N`$ in $`\mathcal O_E`$ lies in the prime ideal corresponding to $`w`$ if and only if $`w\in P`$ or $`c(w)\in P`$.

Then, viewing $`P`$ as a subset of the finite places of $`E`$,

```math
P\cap c^{-1}(P)=\varnothing.
```

## Proof

Suppose a finite place $`w`$ belongs to $`P\cap c^{-1}(P)`$. Membership in $`P`$ gives $`c(w)\notin P`$ by the first split-level condition. Membership in $`c^{-1}(P)`$ gives $`c(w)\in P`$ by the definition of preimage. This contradiction shows that the intersection is empty, which says precisely that $`P`$ is disjoint from its conjugate.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L383-L383)

```lean
lemma disjoint_star : Set.IsConjDisjoint (E := E) P := by grind [star_notMem]
```
