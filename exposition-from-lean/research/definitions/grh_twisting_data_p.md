---
type: definition
title: "Prime power of a twisting datum"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "TwistingData.P"
  module: "New.TwistedHecke.TwistingData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/TwistedHecke/TwistingData.lean"
  lines: "42-42"
  statement_hash: "c814e99575aa"
  proof_hash: "d4b812778287"
---

## Statement

Let $`N\in\mathbb N`$, let $`W`$ be a commutative local ring, let $`R`$ be a commutative ring, and let $`T`$ be a twisting datum for $`(N,W,R)`$. The datum consists of natural numbers $`p`$ and $`o_0`$, a family of unital ring homomorphisms $`\iota_s:W\to R`$ indexed by $`s\in\mathbb Z/N\mathbb Z`$, a parity on the same index set declaring each letter $`s`$ even or not, and an element $`w\in R`$. It is required that $`p`$ is prime, $`5\le p^{o_0}`$, and $`w^2=p`$ in $`R`$, where $`p`$ is viewed in $`R`$. For each $`s\in\mathbb Z/N\mathbb Z`$ and each $`x\in W`$, the element $`\iota_{s+1}(x)-\iota_s(x)^{p^{o_0}}`$ is divisible by the image of $`p`$ in $`R`$. For each $`s`$, the letter $`s+1`$ is even exactly when the letter $`s`$ is not even. The cardinality of the residue field of $`W`$, as a natural number, is $`(p^{o_0})^N`$, with the convention that this cardinality is zero for an infinite residue field. For $`N=0`$ the index set is $`\mathbb Z`$.

We write $`q_T`$ for the natural number

```math
q_T=p^{o_0},
```

where $`p`$ and $`o_0`$ are the corresponding fields of $`T`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/TwistedHecke/TwistingData.lean#L42-L42)

```lean
/-- The prime power P = p^o₀ of the twisting data. -/
abbrev P := T.p ^ T.o₀
```
