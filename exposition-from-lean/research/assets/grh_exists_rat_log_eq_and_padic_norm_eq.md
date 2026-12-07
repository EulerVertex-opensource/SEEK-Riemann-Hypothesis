---
type: lemma
title: "A positive rational number with prescribed prime exponents"
status: draft
source:
  kind: note
  location: "Appendix A, item A.695 of the paper"
depends_on: [grh_nat_coprime_norm_nat_cast_eq_one]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "exists_rat_log_eq_and_padic_norm_eq"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "21-26"
---

## Statement

Let $`T\subseteq\mathbb N`$ be a finite set and let $`g:\mathbb N\to\mathbb Z`$. Assume that every element of $`T`$ is prime and that $`g(l)=0`$ for every $`l\notin T`$. Then there exists $`q\in\mathbb Q`$ such that $`q>0`$,

```math
\log(q)=\sum_{l\in T}g(l)\log(l),
```

and, for every prime $`l\in\mathbb N`$,

```math
\|q\|_l=\|l\|_l^{g(l)}.
```

Here $`\mathbb C_l`$ denotes the completion of an algebraic closure of the field of $`l`$-adic numbers, and $`\|\cdot\|_l`$ is its extended norm, evaluated on rational numbers via their canonical embedding into $`\mathbb C_l`$. In the logarithmic identity, rational numbers, natural numbers, and integer coefficients are viewed as real numbers. Powers have integer exponents, with negative powers interpreted using inverses.

## Proof

Define

```math
q=\prod_{p\in T}p^{g(p)}.
```

Every $`p\in T`$ is prime, hence positive. Its rational image is therefore positive, as is every integer power of that image. Consequently $`q>0`$ by positivity of finite products of positive numbers.

The embedding of $`\mathbb Q`$ into $`\mathbb R`$ preserves products and integer powers. For any positive real number $`a`$ and integer $`m`$, the logarithm laws give $`\log(a^m)=m\log(a)`$: for nonnegative $`m`$ this follows by repeated multiplication, and for negative $`m`$ it follows additionally from $`\log(a^{-1})=-\log(a)`$. All factors in the defining product for $`q`$ are positive, so the logarithm of a product is the sum of the logarithms of its factors, giving

```math
\log(q)=\sum_{p\in T}\log\bigl(p^{g(p)}\bigr)
=\sum_{p\in T}g(p)\log(p).
```

Now fix any prime $`l`$. The rational embedding into $`\mathbb C_l`$ preserves products and integer powers. The norm is multiplicative and preserves integer powers of nonzero elements: preservation of nonnegative powers follows by multiplication, while preservation of inverse powers follows from $`\|x\|\,\|x^{-1}\|=\|1\|=1`$ for $`x\ne0`$. The prime factors here are nonzero. Thus

```math
\|q\|_l
=\prod_{p\in T}\|p\|_l^{g(p)}.
```

For each $`p\in T`$ with $`p\ne l`$, the primes $`l`$ and $`p`$ are coprime because they are distinct primes. Since $`p`$ is coprime to $`l`$, the norm-one result for natural numbers coprime to $`l`$ gives $`\|p\|_l=1`$, so its factor in this product is $`1`$, even when $`g(p)`$ is negative.

If $`l\in T`$, only the factor indexed by $`l`$ remains, and the product equals $`\|l\|_l^{g(l)}`$. If $`l\notin T`$, every factor equals $`1`$, while the hypothesis gives $`g(l)=0`$, so the required right-hand side also equals $`1`$. This is precisely the reduction of a finite product with at most one factor differing from one, together with the fact that every integer power of one equals one and the fact that the zeroth power equals one. Since $`l`$ was arbitrary, the norm identity holds for every prime. The construction also covers $`T=\varnothing`$: the empty product is $`1`$, the empty sum is $`0`$, and $`g`$ vanishes everywhere.

The proof in the formalization also uses the following results.

- Norm one for natural numbers coprime to $`p`$ [↗](grh_nat_coprime_norm_nat_cast_eq_one.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L21-L26)

```lean
lemma exists_rat_log_eq_and_padic_norm_eq T (g : ℕ → ℤ) (hT : ∀ l ∈ T, l.Prime) (h : ∀ l ∉ T,
  g l = 0) : ∃ q : ℚ, 0 < q ∧ log q = ∑ l ∈ T, g l * log l ∧
  ∀ l [Fact l.Prime], ‖(q : ℂ_[l])‖ = ‖(l : ℂ_[l])‖ ^ g l := ⟨∏ l ∈ T, l ^ g l, by
  simp (disch := grind [zpow_pos, Nat.Prime.pos, Nat.cast_pos]) [log_prod, prod_pos]
  grind [prod_eq_single, Nat.coprime_primes, _root_.Nat.Coprime.norm_natCast_eq_one, one_zpow,
    zpow_zero, Fact]⟩
```
