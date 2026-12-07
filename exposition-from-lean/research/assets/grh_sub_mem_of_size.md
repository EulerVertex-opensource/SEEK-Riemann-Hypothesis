---
type: lemma
title: "Subtraction raises the size bound by one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_size_2, grh_shape_r]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.sub_mem_ofSize"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "64-65"
  statement_hash: "dff1cb736104"
  proof_hash: "0f6d8a4599b3"
---

## Statement

Let $`A`$ be a commutative ring with a ring involution. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$. For all $`\alpha,\beta\in A`$, $`i\in\mathbb N`$, and every [size](../definitions/grh_size_2.md) $`S`$ for $`T`$, write $`B_j\subseteq A`$ for its size sets, $`j\in\mathbb N`$. If $`\alpha\in B_i`$ and $`\beta\in B_i`$, then $`\alpha-\beta\in B_{i+1}`$.

## Proof

Let $`r`$ be the [rank](../definitions/grh_shape_r.md) of $`\mathfrak s`$, the cardinality of the full basis index set. Its middle part is indexed by $`\kappa\sqcup\{\ast\}`$, so it contains the index $`\ast`$. Thus $`r\ge 1`$ and $`2\le r+1`$. Since membership in $`B_i`$ is invariant under negation, the hypothesis $`\beta\in B_i`$ implies $`-\beta\in B_i`$. Define $`f\colon\{0,1\}\to A`$ by $`f(0)=\alpha`$ and $`f(1)=-\beta`$. Both values belong to $`B_i`$, and the index set has cardinality $`2\le r+1`$. The finite-sum axiom of a size therefore puts $`f(0)+f(1)`$ in $`B_{i+1}`$. This sum is $`\alpha+(-\beta)=\alpha-\beta`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L64-L65)

```lean
lemma sub_mem_ofSize : α ∈ S.ofSize i → β ∈ S.ofSize i → α - β ∈ S.ofSize (i + 1) := by
  simpa [sub_eq_add_neg] using S.sum_mem_ofSize (f := ![α, -β]) (by simp +arith)
```
