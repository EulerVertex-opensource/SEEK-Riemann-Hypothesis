---
type: lemma
title: "Values of the quadratic character $\\chi_K$ at a prime $p$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_chi_k_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "chiK_cases"
  module: "Lib.General.NumberTheory.QuadFieldSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadFieldSplitting.lean"
  lines: "69-71"
---

## Statement

Let $`d`$ and $`p`$ be primes, and let $`\chi_K`$ [↗](../definitions/grh_chi_k_2.md) be the quadratic character modulo $`d`$. Then either:

- $`p = d`$ and $`\chi_K(p) = 0`$; or
- $`p \ne d`$ and $`\chi_K(p) \in \{1, -1\}`$.

## Proof

By definition, $`\chi_K(p)`$ is the quadratic character of $`(p \bmod d)`$ in $`\mathbb{Z}/d\mathbb{Z}`$ (`quadraticCharFun`), which is $`0`$ when $`(p : \mathbb{Z}/d\mathbb{Z}) = 0`$ and $`\pm 1`$ otherwise. Since $`p`$ and $`d`$ are both prime, $`(p : \mathbb{Z}/d\mathbb{Z}) = 0`$ holds if and only if $`p = d`$ (`ZMod.natCast_self`, `ZMod.prime_ne_zero`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadFieldSplitting.lean#L69-L71)

```lean
lemma chiK_cases (d p : ℕ) [hp : Fact p.Prime] [Fact d.Prime] :
    p = d ∧ chiK d p = 0 ∨ p ≠ d ∧ (chiK d p = 1 ∨ chiK d p = -1) := by
  simp [chiK, quadraticCharFun]; grind [prime_ne_zero, natCast_self d]
```
