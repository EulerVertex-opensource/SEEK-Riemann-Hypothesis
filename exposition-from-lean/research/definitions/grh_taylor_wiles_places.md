---
type: definition
title: "Taylor–Wiles auxiliary places"
status: draft
depends_on: [grh_frobenius_datum, grh_is_conj_apart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "TaylorWilesPlaces"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "126-130"
  statement_hash: "f79d9fb4b459"
  proof_hash: "39e5442a5203"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$. Let $`J`$ be an arbitrary index set and $`m\in\mathbb N`$. A set of Taylor–Wiles auxiliary places for $`(E,J,m)`$, denoted $`\mathsf Q`$, consists of the following data and requirements.

- A family of [Frobenius data](grh_frobenius_datum.md) $`(w_j,A_j,s_j)\in\mathsf{Frob}(E)`$, one for each $`j\in J`$: a finite place $`w_j`$ of $`E`$, a valuation subring $`A_j`$ of $`\Omega`$, and an element $`s_j\in\mathrm{Gal}(\Omega/E)`$. Here $`w_j`$ is a nonzero prime ideal of $`\mathcal O_E`$, and its absolute norm $`q_j=|\mathcal O_E/w_j|`$ is prime. The condition that $`A_j`$ lies over $`w_j`$ means that for every $`x\in\mathcal O_E`$, $`v_{A_j}(x)<1`$ if and only if $`x\in w_j`$, where $`x`$ is viewed in $`\Omega`$ through the chosen embedding. The geometric Frobenius convention means that $`s_j^{-1}`$ stabilizes $`A_j`$ and, for every $`z\in\Omega`$ with $`v_{A_j}(z)\le 1`$, satisfies $`v_{A_j}(s_j^{-1}(z)-z^{q_j})<1`$. Here $`v_{A_j}`$ is the valuation attached to $`A_j`$.
- It is required that the places are [conjugate-apart](grh_is_conj_apart.md): $`j\mapsto w_j`$ is injective and $`\overline{w_i}\ne w_j`$ for every $`i,j\in J`$, including $`i=j`$, where the bar denotes CM conjugation.
- It is required that $`m\mid(q_j-1)`$ in $`\mathbb N`$ for every $`j\in J`$. Since $`q_j`$ is prime, $`q_j-1`$ is the ordinary nonnegative difference. For $`m=0`$, the divisibility condition means $`q_j-1=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L126-L130)

```lean
/-- Auxiliary places: a family x_j (j in J) of `FrobeniusDatum` data at distinct places w_j of prime
norm q_j ≡ 1 mod m, no conjugate w̄_i being among the w_j. -/
structure TaylorWilesPlaces (E J : Type) [Field E] [NumberField E] [IsCMField E] (m : _)
    [Algebra E Ω] where
  frobData : J → FrobeniusDatum E
  apart : IsConjApart (frobData · |>.w)
  dvd_q_sub_one j : m ∣ (frobData j).w.q - 1
```
