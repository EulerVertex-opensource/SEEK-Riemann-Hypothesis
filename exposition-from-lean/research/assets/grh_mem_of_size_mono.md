---
type: lemma
title: "Monotonicity of membership in size sets"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_size_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.mem_ofSize_mono"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "61-62"
  statement_hash: "098257016e60"
  proof_hash: "9fc9deea1a74"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak{s}`$ be a shape with finite index set $`\kappa`$, and let $`T\in\mathrm{Mat}_{\kappa\sqcup\{\ast\}}(A)`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$. For every $`\alpha\in A`$, every $`i,j\in\mathbb N`$, and every [size](../definitions/grh_size_2.md) $`S`$ for $`T`$, write $`B_k\subseteq A`$ for its size sets. If $`\alpha\in B_i`$ and $`i\le j`$, then $`\alpha\in B_j`$.

## Proof

Let $`k=j-i`$, with subtraction in $`\mathbb N`$. Since $`i\le j`$, the difference is nonnegative and $`i+k=j`$. The size axioms give $`1\in B_k`$. Applying the product axiom $`B_iB_k\subseteq B_{i+k}`$ to $`\alpha\in B_i`$ and $`1\in B_k`$ gives $`\alpha\cdot 1\in B_{i+k}`$. The identity $`\alpha\cdot 1=\alpha`$ and the equality $`i+k=j`$ yield $`\alpha\in B_j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L61-L62)

```lean
lemma mem_ofSize_mono (h : α ∈ S.ofSize i) (e : i ≤ j := by lia) :
  α ∈ S.ofSize j := by grind [S.mul_mem_ofSize h (S.zero_one_mem_ofSize (j - i)).2]
```
