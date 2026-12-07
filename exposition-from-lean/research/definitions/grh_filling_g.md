---
type: definition
title: "Product of the level primes of a filling datum"
status: draft
depends_on: [grh_cm_type_2, grh_shape_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.g"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "70-70"
  statement_hash: "cd693fe38aed"
  proof_hash: "5c005d1f18ee"
uses_definitions: []
---

## Statement

The natural number $`g`$ attached to a filling datum $`S`$ is the product of the two level primes of $`S`$.

**Definition.** Let $`E`$ be a field equipped with a [CM type](grh_cm_type_2.md), let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md), and let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak{s}`$. Here $`S`$ includes two level primes $`g_0`$ and $`g_1`$, indexed by $`\{0,1\}`$. Each $`g_i`$ is prime and differs from the prime $`N`$ of $`S`$. They also satisfy $`b^{10} \le g_i \le b^{11}`$, where $`b`$ is the real scale of $`S`$. We write

```math
g := g_0 \cdot g_1 \in \mathbb{N},
```

with multiplication taken in $`\mathbb{N}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L70-L70)

```lean
abbrev g := S.levelPrime 0 * S.levelPrime 1
```
