---
type: lemma
title: "The identity matrix has every size"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_has_mat_size, grh_bessel_index, grh_size_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.HasMatSize.one"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "70-70"
  statement_hash: "15d7cef1b484"
  proof_hash: "c200c05c3603"
---

## Statement

Let $`A`$ be a commutative ring with a ring involution, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{\ast\}`$ for the middle index set, with $`\ast`$ a new index, and set $`J=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$. For every $`M\times M`$ matrix $`T`$ over $`A`$, every $`i\in\mathbb N`$, and every [size](../definitions/grh_size_2.md) $`S`$ for $`T`$, the $`J\times J`$ identity matrix over $`A`$ has size $`i`$ with respect to $`S`$. That is, every entry of the identity matrix lies in the size set $`B_i\subseteq A`$ of $`S`$.

## Proof

Fix $`T`$, $`i`$, and $`S`$. The size axioms give $`0\in B_i`$ and $`1\in B_i`$. For arbitrary $`a,b\in J`$, the $`(a,b)`$ entry of the identity matrix is $`1`$ if $`a=b`$ and $`0`$ if $`a\ne b`$. In either case the entry belongs to $`B_i`$. This is exactly the entrywise condition defining a matrix of [size](../definitions/grh_has_mat_size.md) $`i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L70-L70)

```lean
lemma HasMatSize.one : S.HasMatSize i (1 : Matrix 𝔰.BesselIndex 𝔰.BesselIndex A) := by simp
```
