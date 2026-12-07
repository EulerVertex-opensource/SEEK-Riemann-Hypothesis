---
type: definition
title: "Ribet element"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsRibetElement"
  module: "New.Selmer.RibetFirstOrder"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RibetFirstOrder.lean"
  lines: "75-77"
  statement_hash: "a90a6d2fb32e"
  proof_hash: "90f5d269f70e"
---

## Statement

A Ribet element is a scalar-valued family whose associated constant-polynomial family belongs to the specified subalgebra and admits a multiplier satisfying the following vanishing and coefficient conditions.

Let $`O`$ and $`L`$ be commutative rings, with $`L`$ an $`O`$-algebra, let $`Y`$ be a set, and let $`J`$ be a finite set. Put $`A=Y\to L[X_j\mid j\in J]`$, with pointwise operations. Let $`S\subseteq A`$ be an $`O`$-subalgebra and let $`\mathcal J`$ be an $`S`$-submodule of $`A`$, where $`S`$ acts by pointwise multiplication. Given $`\beta:Y\to L`$, a subset $`\mathcal X\subseteq Y`$, a point $`\pi\in\mathcal X`$, and $`c\in L`$, define $`B_\beta\in A`$ by $`B_\beta(y)=C(\beta(y))`$, where $`C`$ embeds a scalar as a constant polynomial. Set
```math
m=\sum_{j\in J}e_j\in\mathbb N^{(J)},
```
where $`\mathbb N^{(J)}`$ is the set of finitely supported exponent vectors and $`e_j`$ has value $`1`$ at $`j`$ and $`0`$ elsewhere. We say that $`\beta`$ is a Ribet element for $`(S,\mathcal J)`$ at $`(\mathcal X,\pi,c)`$ if
```math
\beta\text{ is a Ribet element for }(S,\mathcal J)\text{ at }(\mathcal X,\pi,c)
\iff
B_\beta\in S\ \land\ \exists f\in S,\quad
fB_\beta\in\mathcal J
\ \land\ 
\left(\forall x\in\mathcal X,\quad
\beta(x)=0\ \land\ \forall d\in\mathbb N^{(J)},\ d< m\Rightarrow [X^d]f(x)=0\right)
\ \land\ [X^m]f(\pi)=c.
```
Here $`[X^d]p`$ denotes the coefficient of the monomial with exponent vector $`d`$. The relation $`d< m`$ means $`d(j)\le m(j)`$ for every $`j\in J`$ and $`d\ne m`$; equivalently, $`X^d`$ properly divides $`\prod_{j\in J}X_j`$. If $`J`$ is empty, $`m=0`$, the lower-coefficient condition is vacuous, and the last condition specifies the constant coefficient of $`f(\pi)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RibetFirstOrder.lean#L75-L77)

```lean
def IsRibetElement [Fintype J] (β : Y → L) {𝓧 : Set Y} (π : 𝓧) c := (.C <| β ·) ∈ S ∧ ∃ f :
    S, f.1 * (.C <| β ·) ∈ 𝒥 ∧ (∀ x : 𝓧, β x = 0 ∧ ∀ d < ∑ j, .single j 1, (f.1 x).coeff d = 0) ∧
    (f.1 π).coeff (∑ j, .single j 1) = c
```
