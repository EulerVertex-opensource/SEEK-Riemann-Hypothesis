---
type: definition
title: "Tameness of a ring endomorphism at a level"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTameAtLevel"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "353-354"
  statement_hash: "dbe78a1df749"
  proof_hash: "c9ee5321f18e"
---

## Statement

Let $`R`$ be a commutative ring, let $`\sigma\colon R\to R`$ be a unital ring endomorphism, let $`p\in\mathbb N`$, and let $`m\in R`$. Write $`\sigma^i`$ for the $`i`$-fold iterate under composition, with $`\sigma^0=\mathrm{id}_R`$. We say that $`\sigma`$ is tame of order $`p`$ at level $`m`$ exactly when all of the following conditions hold.

- $`\sigma(m)=m`$.
- There exists $`e\in R`$ such that

  $`\displaystyle m\mid\left(\sum_{i=0}^{p-1}\sigma^i(e)\right)-1.`$

  Here divisibility means that the difference belongs to the principal ideal $`mR`$. The sum ranges over the natural numbers $`i< p`$ and is empty when $`p=0`$.
- $`\sigma^p=\mathrm{id}_R`$.
- $`0< p`$.
- For every $`i\in\mathbb N`$ with $`0< i< p`$ and every prime ideal $`P`$ of $`R`$, if $`\sigma^i(x)-x\in P`$ for every $`x\in R`$, then $`m\in P`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L353-L354)

```lean
/-- σ^p = 1, p > 0, σ(m) = m, some e has ∑_{i<p} σ^i(e) ≡ 1 mod m, and for 0 < i < p every prime
ideal modulo which σ^i is the identity contains m. -/
def IsTameAtLevel (σ : R →+* R) p m := σ m = m ∧ (∃ e, m ∣ ∑ i ∈ .range p, (σ ^ i) e - 1)
    ∧ σ ^ p = 1 ∧ 0 < p ∧ ∀ i ∈ Set.Ioo 0 p, ∀ P [Ideal.IsPrime P], (∀ x, (σ ^ i) x - x ∈ P) → m ∈ P
```
