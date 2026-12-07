---
type: definition
title: "Entrywise size of a matrix"
status: draft
depends_on: [grh_size_2, grh_bessel_index, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.HasMatSize"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "50-50"
  statement_hash: "2e8ffdfef6ec"
  proof_hash: "255b209faf7b"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be an $`A`$-valued square matrix indexed by $`\kappa\sqcup\{\ast\}`$. Fix a [size structure](grh_size_2.md) $`S`$ for $`T`$. Its family of subsets is $`B_j\subseteq A`$ for $`j\in\mathbb N`$. Each $`B_j`$ contains $`0`$ and $`1`$, and membership is invariant under negation and involution. Products of an element of $`B_j`$ and an element of $`B_k`$ lie in $`B_{j+k}`$. A sum of a family of elements of $`B_j`$ indexed by a finite set of cardinality at most $`r+1`$ lies in $`B_{j+1}`$, where $`r`$ is the cardinality of the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ of $`\mathfrak s`$. Every entry of the [split Gram matrix](grh_split_gram.md) $`J_T`$ and of its matrix inverse $`J_T^{-1}`$ belongs to $`B_1`$, where the matrix inverse is taken to be $`0`$ when $`J_T`$ is not invertible.

Let $`L`$ and $`N`$ be arbitrary row and column index sets, let $`i`$ be a natural number, and let $`X`$ be an $`A`$-valued matrix indexed by $`L\times N`$. We say that $`X`$ has size $`i`$ (with respect to $`S`$) if

```math
\forall a\in L,\ \forall b\in N,\quad X_{ab}\in B_i.
```

The condition holds vacuously if either index set is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L50-L50)

```lean
/-- The matrix X has size i: all its entries lie in B_i. -/
def HasMatSize i (X : Matrix l n A) := ∀ a b, X a b ∈ S.ofSize i
```
