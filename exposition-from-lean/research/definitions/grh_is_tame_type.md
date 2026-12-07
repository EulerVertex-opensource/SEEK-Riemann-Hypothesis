---
type: definition
title: "Tame type for a polynomial predicate"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.IsTameType"
  module: "New.Lift.ExponentTheorems"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentTheorems.lean"
  lines: "39-40"
  statement_hash: "08fe929d86da"
  proof_hash: "3f6884a8ae75"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`O`$ be a commutative ring with a $`p`$-adic integer ring structure, and let $`r,N\in\mathbb N`$. This structure makes $`O`$ a discrete valuation ring of characteristic zero, finite and free as a $`\mathbb Z_p`$-module, with finite quotients by nonzero ideals. Write $`\iota\colon\mathbb Z_p\to O`$ for its algebra map, and let $`K`$ be a predicate on $`O[X]`$.

Set

```math
M=\mathrm{lcm}\{p^j-1\mid j\in\mathbb N,\ 1\le j\le r\},
```

where the least common multiple of the empty set is $`1`$. We say that $`K`$ is of tame type $`(r,N)`$ if $`K(X^M-1)`$ holds and there exists a monic polynomial $`q\in\mathbb Z_p[X]`$ with $`\deg q\le N`$ such that $`K(q^{\iota})`$ holds. Here $`q^{\iota}\in O[X]`$ is obtained by applying $`\iota`$ to every coefficient of $`q`$. Since $`q`$ is monic, it is nonzero, so the convention $`\deg 0=0`$ plays no role.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentTheorems.lean#L39-L40)

```lean
/-- K holds for X^M − 1, M = lcm of the p^j − 1 for 1 ≤ j ≤ r, and for some monic polynomial over
ℤ_p of degree ≤ N. -/
def IsTameType (K : O[X] → _) := K (X ^ (Icc 1 r).lcm (p ^ · - 1) - 1) ∧
  ∃ q : ℤ_[p][X], q.Monic ∧ q.natDegree ≤ N ∧ K (q.map (algebraMap ..))
```
