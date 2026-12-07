---
type: definition
title: "Fixed prime: a bundled witness that a natural number is prime"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "ThePrime"
  module: "Lib.General.Algebra.AdicRingHomExt"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/AdicRingHomExt.lean"
  lines: "75-75"
  statement_hash: "d0b8280daade"
  proof_hash: "d0b8280daade"
---

## Statement

Let $`p`$ be a natural number. We say that $`p`$ is the fixed prime when a proof that $`p`$ is prime is bundled as a datum attached to $`p`$.

**Definition.** The datum consists of a single fact,

```math
p \text{ is prime},
```

and adds nothing else. Primality of the natural number $`p`$ is the statement

```math
p \ge 2 \ \text{ and }{p}\text{ has no divisors other than }{1}\text{ and }{p},
```

that is,

```math
p \ge 2 \ \text{ and } \ \forall d \in \mathbb{N},\ d \mid p \Rightarrow d = 1 \text{ or } d = p.
```

**Conventions.** The datum does not force uniqueness of $`p`$: data for different primes can coexist.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/AdicRingHomExt.lean#L75-L75)

```lean
class ThePrime (p : outParam ℕ) extends Fact p.Prime
```
