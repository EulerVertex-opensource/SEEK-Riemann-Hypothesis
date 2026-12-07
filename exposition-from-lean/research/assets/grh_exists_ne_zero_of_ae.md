---
type: lemma
title: "A nonzero lower integral yields a nonzero value on an almost-everywhere predicate"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_ne_zero_of_ae"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "419-420"
  statement_hash: "9ff3252a7bf1"
  proof_hash: "fcf6dee48fb5"
---

## Statement

Let $`A`$ be a commutative ring with involution equipped with a measure space structure. Let $`\mathfrak{s}`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$. Equip $`G=U(J_T)`$, the group of invertible matrices preserving the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ under conjugate transpose, with its inherited measurable structure. Let $`\mu`$ be any measure on $`G`$, let $`f:G\to[0,\infty]`$ be any function, and let $`p`$ be any predicate on $`G`$. Suppose $`p(x)`$ holds for $`\mu`$-almost every $`x`$ and the extended nonnegative lower integral of $`f`$ with respect to $`\mu`$ is nonzero. Then there exists $`x\in G`$ such that $`p(x)`$ holds and $`f(x)\ne 0`$.

## Proof

Otherwise $`f(x)=0`$ at every $`x`$ where $`p(x)`$ holds, hence $`\mu`$-almost everywhere, and the lower integral of $`f`$ would be $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L419-L420)

```lean
lemma exists_ne_zero_of_ae {p : _ → _} (h : ∀ᵐ x ∂μ, p x) (k : lintegral μ f ≠ 0) : ∃ x, p x ∧
  f x ≠ 0 := by contrapose! k; simp [lintegral_congr_of_ae_imp h k]
```
