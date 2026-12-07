---
type: definition
title: "Admissible parameters $(N_0,d)$: a modulus divisible by 18480 and a prime $d$ with $d\\equiv N_0/2-1 \\pmod{N_0}$"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Parameters"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "23-28"
  statement_hash: "63f72891fa59"
  proof_hash: "dcc6da56c590"
---

## Statement

A parameter record packages a pair of natural numbers $`(N_0,d)`$ where $`N_0`$ is a multiple of $`18480`$ and $`d`$ is a prime satisfying a congruence condition modulo $`N_0`$.

**Definition.** A parameter record $`P=(N_0,d)`$ is a pair of natural numbers $`N_0,d\in\mathbb{N}`$ such that the following three conditions hold:

1. $`18480 \mid N_0`$.
2. $`d`$ is prime.
3. Both

   $`\displaystyle N_0 \mid 2(d+1)\quad\text{and}\quad N_0\nmid d+1 .`$

This encodes $`d\equiv N_0/2-1 \pmod{N_0}`$. Indeed, since $`N_0\ge 18480>0`$, the condition $`N_0\mid 2(d+1)`$ with $`N_0\nmid d+1`$ is equivalent to $`d+1\equiv N_0/2 \pmod{N_0}`$, where $`N_0`$ is even because $`2\mid 18480\mid N_0`$.

**Conventions.** Both $`N_0`$ and $`d`$ are natural numbers, and divisibility is in $`\mathbb{N}`$. The three conditions are properties, so a parameter record is determined by $`(N_0,d)`$ alone. We write $`P`$ for a parameter record.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L23-L28)

```lean
@[local grind] structure Parameters where
  (N₀ d : ℕ)
  dvd_N₀ : 18480 ∣ N₀
  d_prime : d.Prime
  /-- `d ≡ N₀/2 - 1 mod N₀`. -/
  d_congr : N₀ ∣ 2 * (d + 1) ∧ ¬N₀ ∣ d + 1
```
