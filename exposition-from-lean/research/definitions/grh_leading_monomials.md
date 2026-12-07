---
type: definition
title: "The submonoid of Laurent polynomials with a specified leading exponent"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Orbital.leadingMonomials"
  module: "Lib.DiscreteSeries.Character.LaurentAlternants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/LaurentAlternants.lean"
  lines: "37-41"
  statement_hash: "8810cef33127"
  proof_hash: "693179c4354a"
---

## Statement

Let $`n`$ be a finite index set and fix a weight vector $`l\colon n\to\mathbb Z`$. Write $`A=\mathbb Z^n`$ and identify a Laurent polynomial with a finite sum $`P=\sum_{\gamma\in A}c_\gamma(P)x^\gamma`$ in the group algebra $`\mathbb C[A]`$. Here $`c_\gamma(P)=0`$ for exponents outside the support, and $`x^\gamma x^\delta=x^{\gamma+\delta}`$. The ambient monoid is $`A\times\mathbb C[A]`$, where $`A`$ is written multiplicatively, so that its multiplication is addition of exponent vectors.

We write $`\mathcal M_l`$ for the submonoid of $`A\times\mathbb C[A]`$ consisting of exactly the pairs $`(a,P)`$ satisfying

```math
c_a(P)=1\quad\text{and}\quad
\forall\gamma\in A,\quad c_\gamma(P)\ne0\ \Longrightarrow\ \bigl(0\le\gamma\ \land\ (\gamma=a\ \lor\ l\cdot\gamma< l\cdot a)\bigr).
```

Here $`0\le\gamma`$ means $`\gamma(i)\ge0`$ for every $`i\in n`$, and $`l\cdot\gamma=\sum_{i\in n}l(i)\gamma(i)`$. That $`\mathcal M_l`$ is a submonoid means that $`(0,1)`$ lies in $`\mathcal M_l`$, where $`1=x^0`$, and that whenever $`(a,P)`$ and $`(b,Q)`$ lie in $`\mathcal M_l`$, their product $`(a+b,PQ)`$ lies in $`\mathcal M_l`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/LaurentAlternants.lean#L37-L41)

```lean
/-- The monoid of pairs (a, P), P a Laurent polynomial with coefficient 1 at x^a whose exponents
γ are all ≥ 0 and satisfy ⟨l,γ⟩ < ⟨l,a⟩ unless γ = a. -/
def leadingMonomials : Submonoid (Multiplicative (n → ℤ) × ℂ[n → ℤ]) := ⟨⟨{p | p.2.1 p.1.toAdd = 1 ∧
  ∀ γ, p.2.1 γ ≠ 0 → 0 ≤ γ ∧ (γ = p.1.toAdd ∨ l ⬝ᵥ γ < l ⬝ᵥ p.1.toAdd)}, @fun a b ↦ by simp; grind
  [by simpa [subset_iff, mem_add] using a.2.support_coeff_mul_subset b.2, UniqueAdd, add_nonneg,
  coeff_mul_add_of_uniqueAdd, dotProduct_add, dotProduct_add l a.1.toAdd b.1.toAdd]⟩,
  by simp [← Finsupp.mem_support_iff]⟩
```
