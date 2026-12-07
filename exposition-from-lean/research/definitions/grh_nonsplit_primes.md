---
type: definition
title: "Set of primes below $x_1$ at which $\\chi_K$ is not $1$"
status: draft
depends_on: [grh_data_x1]
uses_definitions: [grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.nonsplitPrimes"
  module: "New.Columns.SizeEstimates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/SizeEstimates.lean"
  lines: "25-25"
  statement_hash: "4a66645dc643"
  proof_hash: "5d1eb1865422"
---

## Statement

We write $`\mathcal P_{\mathrm{ns}}`$ for the finite set of natural primes $`p<\lceil x_1\rceil_{\mathbb N}`$ for which the character $`\chi_K`$ of modulus $`d`$, evaluated at $`p \bmod d`$, is not equal to $`1`$.

Scope and conventions: $`P`$ is the ambient parameter record and $`D\in\mathrm{Data}(P)`$ is admissible data. Let $`d`$ be the prime of $`P`$, and let $`x_1=\exp(\log x_1)`$ be the [scale](grh_data_x1.md) $`x_1`$ of $`D`$, given by its stored logarithm. The character $`\chi_K`$ is the quadratic character modulo $`d`$, a Dirichlet character modulo $`d`$ with values in $`\mathbb Z`$, defined as the quadratic character of $`\mathbb Z/d\mathbb Z`$. It is a multiplicative map $`\mathbb Z/d\mathbb Z\to\mathbb Z`$. It is applied to $`p`$ through the reduction map $`\mathbb N\to\mathbb Z/d\mathbb Z`$. The ceiling $`\lceil x_1\rceil_{\mathbb N}`$ is the natural-number ceiling, the least natural number at least $`x_1`$. The set $`\mathcal P_{\mathrm{ns}}`$ is a finite set of natural numbers:

```math
\mathcal P_{\mathrm{ns}}=\{\,p\in\{0,1,\dots,\lceil x_1\rceil_{\mathbb N}-1\}\;:\;p\text{ is prime and }\chi_K(p\bmod d)\neq 1\,\}.
```

For natural $`p`$, the condition $`p<\lceil x_1\rceil_{\mathbb N}`$ is equivalent to $`p< x_1`$. This holds for every real $`x_1`$, by the defining property of the natural ceiling.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/SizeEstimates.lean#L25-L25)

```lean
noncomputable abbrev nonsplitPrimes := {p ∈ range ⌈D.x₁⌉₊ | Nat.Prime p ∧ chiK P.d p ≠ 1}
```
