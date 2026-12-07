---
type: definition
title: "Vectors of a Given Size"
status: draft
depends_on: [grh_size_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.vecsOfSize"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "47-47"
  statement_hash: "8dc84419d2c0"
  proof_hash: "77b1c2c32208"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`N`$ be an arbitrary index set, and let $`\mathfrak{s}`$ be a shape with finite index set $`\kappa`$. Let $`T`$ be an $`A`$-valued square matrix indexed by $`\kappa\sqcup\{\ast\}`$, and let $`S`$ be a [size structure](grh_size_2.md) for $`T`$. Write $`B_i\subseteq A`$ for the subset assigned to $`i\in\mathbb N`$. For each $`i\in\mathbb N`$, we write $`B_i^N`$ for the set of vectors of size $`i`$:

```math
B_i^N=\{v:N\to A\mid \forall a\in N,\ v(a)\in B_i\}.
```

If $`N`$ is empty, the condition is vacuous and the set contains the unique empty vector.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L47-L47)

```lean
/-- The vector v has size i: all its entries lie in B_i. -/
def vecsOfSize i := {v : n → A | ∀ a, v a ∈ S.ofSize i}
```
