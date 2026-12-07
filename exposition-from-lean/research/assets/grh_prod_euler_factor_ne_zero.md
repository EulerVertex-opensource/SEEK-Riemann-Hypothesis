---
type: lemma
title: "Nonvanishing of a finite product of Dirichlet Euler factors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "prod_euler_factor_ne_zero"
  module: "Lib.General.NumberTheory.ZeroSymmetry"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/ZeroSymmetry.lean"
  lines: "14-17"
---

## Statement

Let $`N, M \in \mathbb{N}`$, let $`\chi`$ be a complex Dirichlet character modulo $`N`$, and let $`s \in \mathbb{C}`$ satisfy $`\mathrm{Re}(s) \ne 0`$. Let $`P(M)`$ be the set of distinct prime divisors of $`M`$ for $`M > 0`$, and set $`P(0) = \varnothing`$. Then

```math
\prod_{p \in P(M)} \bigl(1 - \chi(p) p^{-s}\bigr) \ne 0,
```

where for $`M = 0`$ the product is the empty product $`1`$.

## Proof

For $`M = 0`$, the product is $`1`$. For $`M > 0`$, it suffices to show that $`1 - \chi(p) p^{-s} \ne 0`$ for each prime $`p \mid M`$. Suppose to the contrary that $`\chi(p) p^{-s} = 1`$, so $`\chi(p) = p^s`$. Since $`\chi`$ is a Dirichlet character, $`\chi(p)`$ is either $`0`$ or a root of unity of modulus $`1`$; here $`p^s \ne 0`$, so $`|\chi(p)| = 1`$. Taking the base-$`p`$ logarithm of $`|p^s| = p^{\mathrm{Re}(s)} = 1`$ yields $`\mathrm{Re}(s) = 0`$, contradicting $`\mathrm{Re}(s) \ne 0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/ZeroSymmetry.lean#L14-L17)

```lean
lemma prod_euler_factor_ne_zero {M : ℕ} {s : ℂ} (h0 : s.re ≠ 0) :
    ∏ p ∈ M.primeFactors, (1 - χ p * p ^ (-s)) ≠ 0 := Finset.prod_ne_zero_iff.2 fun p h e ↦ by
  obtain := congr(Real.logb p ‖$(χ.star_apply' p)‖), show χ p = p ^ s by grind [cpow_neg]
  simp_all [norm_natCast_cpow_of_pos, χ.inv_apply_eq_inv', pos, ne_one]
```
