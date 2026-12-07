---
type: definition
title: "Normalized length for a coefficient ring"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CoeffRing.normLength"
  module: "Lib.General.NumberTheory.Valuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/Valuation.lean"
  lines: "54-55"
  statement_hash: "cc4a21dd9f85"
  proof_hash: "43039ea508d8"
---

## Statement

Let $`\ell`$ be a prime natural number and let $`O`$ be a coefficient ring for $`\ell`$, that is, the ring of integers of a finite Galois extension of $`\mathbb{Q}_\ell`$ inside $`\overline{\mathbb{Q}}_\ell`$. Let $`\varpi\in O`$ be a chosen irreducible element of $`O`$, and take its norm in the ambient $`\overline{\mathbb{Q}}_\ell`$. Define the nonnegative real coefficient

```math
c=\max\{0,-\log_\ell\|\varpi\|\}.
```

We write $`\lambda_O`$ for the normalized length, the additive monoid homomorphism from $`\mathbb{N}\cup\{\infty\}`$ to $`[0,\infty]`$ with underlying function

```math
\lambda_O(t)=\begin{cases}
nc, & t=n\in\mathbb{N},\\
\infty, & t=\infty.
\end{cases}
```

In the finite case, $`n`$ is viewed as a nonnegative real, and the product is then included in $`[0,\infty]`$. As a homomorphism, $`\lambda_O`$ satisfies $`\lambda_O(0)=0`$ and $`\lambda_O(s+t)=\lambda_O(s)+\lambda_O(t)`$ for all extended natural numbers $`s,t`$, with the usual extended addition in both monoids.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/Valuation.lean#L54-L55)

```lean
/-- Normalised length: the additive map sending n to n·v(ϖ), ϖ a uniformiser of O and v(ℓ) = 1,
so that O mod ℓ has length 1. -/
noncomputable def normLength : ℕ∞ →+ ℝ≥0∞ := .ENatMap
    ⟨⟨(· * (-logb ℓ ‖(exists_irreducible O).choose.1‖).toNNReal), by simp⟩, by simp [add_mul]⟩
```
