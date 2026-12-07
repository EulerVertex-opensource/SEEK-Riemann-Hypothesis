---
type: definition
title: "Valuation of a factorial times a power of an interval product"
status: draft
depends_on: [grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lambdaLoss"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "74-75"
  statement_hash: "aa78b9a7c5d0"
  proof_hash: "1319a334eff3"
---

## Statement

For $`h,b,\ell\in\mathbb N`$, we write $`\mathrm{loss}_\lambda(h,b,\ell)\in\mathbb N`$ for

```math
\mathrm{loss}_\lambda(h,b,\ell)
=v_\ell\!\left((2b)!\left(\prod_{\substack{k\in\mathbb N\\ \max\{b-30h^3,0\}< k\le b+30h^3}} k\right)^{h^3}\right).
```

The lower endpoint is truncated at zero and excluded. The upper endpoint is included, and the empty product is $`1`$. Here $`v_\ell(n)`$ is the divisibility exponent of item 11 of the [total-function conventions](grh_formalization_conventions.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L74-L75)

```lean
/-- The l-adic valuation of (2b)! times the h³-th power of the product of the natural numbers k
with max(b − 30h³, 0) < k ≤ b + 30h³. -/
@[irreducible] def lambdaLoss (h b l : ℕ) := padicValNat l
    ((2 * b).factorial * (∏ k ∈ .Ioc (b - 30 * h ^ 3) (b + 30 * h ^ 3), k) ^ h ^ 3)
```
