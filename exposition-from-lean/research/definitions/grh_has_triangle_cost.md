---
type: definition
title: "Triangle cost bound for a submodule of functions"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasTriangleCost"
  module: "New.Selmer.RibetFirstOrder"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RibetFirstOrder.lean"
  lines: "20-24"
  statement_hash: "a85b86bddad8"
  proof_hash: "6ff2d38a67db"
---

## Statement

Let $`O`$ be a commutative ring, $`B`$ an $`O`$-module, $`G`$ a set, and $`J`$ a linearly ordered set. Let $`Z`$ be an $`O`$-submodule of the pointwise module $`M=B^G`$. Fix maps $`\tau,\phi:J\times\{\mathrm{true},\mathrm{false}\}\to G`$, a finite subset $`I\subseteq J`$, a scalar $`C\in O`$, and a bound $`b\in\mathbb N\cup\{\infty\}`$. For $`L\subseteq G`$, write $`V_L=\{c\in M:c(x)=0\text{ for every }x\in L\}`$, and write $`T_C=\{c\in M:Cc=0\}`$ for the submodule of functions annihilated by $`C`$. For an $`O`$-module $`N`$, let $`\ell_O(N)`$ denote its length in $`\mathbb N\cup\{\infty\}`$.

We say that $`Z`$ has triangle cost at most $`b`$ (for $`\tau,\phi,I,C`$) if and only if there exists a subset $`L\subseteq G`$ satisfying both conditions below.

1. For every $`j\in I`$ and every $`c\in Z\cap V_L`$, suppose that every $`i\in J`$ with $`i< j`$ satisfies $`c(\tau(i,\mathrm{true}))=c(\tau(i,\mathrm{false}))`$ and, if $`i\in I`$, also satisfies $`c(\phi(i,\mathrm{true}))=c(\phi(i,\mathrm{false}))`$. Then

   $`\displaystyle C c(\tau(j,\mathrm{true}))=C c(\tau(j,\mathrm{false})).`$

2. For every $`O`$-submodule $`S\subseteq Z\cap V_L`$, suppose that every $`c\in S`$ satisfies $`c(\tau(k))=0`$ for every $`k\in J\times\{\mathrm{true},\mathrm{false}\}`$ and $`c(\phi(j,\mathrm{true}))=c(\phi(j,\mathrm{false}))`$ for every $`j\in I`$. Then

```math
\ell_O\bigl(Z/(Z\cap V_L)\bigr)+\ell_O\bigl(S/(S\cap T_C)\bigr)\le b.
```

Here $`\ell_O\bigl(S/(S\cap T_C)\bigr)`$ is the relative length of $`S`$ and $`T_C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RibetFirstOrder.lean#L20-L24)

```lean
/-- For some L ⊆ G: members of Z zero on L have C·c(τ_j) = C·c(τ'_j), j ∈ I, once earlier
τ-pairs, and earlier φ-pairs in I, agree; and the length of Z restricted to L plus that of S
modulo C-torsion is ≤ b, for S ⊆ Z zero on L and all τ, with equal φ-pairs on I. -/
def HasTriangleCost {B} [AddCommGroup B] [Module O B] (Z : Submodule O (G → B)) (τ φ : _ → G)
    (I : Finset J) C b := ∃ L, (∀ j ∈ I, ∀ c ∈ Z ⊓ .pi L ⊥, (∀ i < j, c (τ (i, true)) =
    c (τ (i, false)) ∧ (i ∈ I → c (φ (i, true)) = c (φ (i, false)))) → C • c (τ (j, true)) =
    C • c (τ (j, false))) ∧ ∀ S ≤ Z ⊓ .pi L ⊥, (∀ c ∈ S, (∀ k, c (τ k) = 0) ∧ ∀ j ∈ I,
    c (φ (j, true)) = c (φ (j, false))) → relLength Z (.pi L ⊥) + relLength S (torsionBy O _ C) ≤ b
```
