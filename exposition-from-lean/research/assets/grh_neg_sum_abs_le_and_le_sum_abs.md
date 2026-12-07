---
type: lemma
title: "Each integer weight lies between the negative and positive total absolute weight"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, kb-fill-promoted]
formal:
  system: lean4
  decl: "neg_sum_abs_le_and_le_sum_abs"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "20-21"
  statement_hash: "82585fe3ec82"
  proof_hash: "d364c4a1e406"
---

## Statement

Let $`n`$ be a finite type. For every function $`w:n\to\mathbb Z`$ and every $`i\in n`$,
```math
-\sum_{j\in n}|w(j)|\le w(i)
\quad\text{and}\quad
w(i)\le\sum_{j\in n}|w(j)|.
```
Both sums range over all elements of $`n`$ and are integer-valued.

## Proof

Fix $`w:n\to\mathbb Z`$ and $`i\in n`$, and write $`S=\sum_{j\in n}|w(j)|`$. Every summand is nonnegative. Separating the summand indexed by $`i`$ gives
```math
S=|w(i)|+\sum_{j\in n\setminus\{i\}}|w(j)|\ge |w(i)|.
```
The defining inequalities for absolute value give
```math
-|w(i)|\le w(i)\le |w(i)|.
```
Since $`|w(i)|\le S`$, negation gives $`-S\le-|w(i)|`$. Combining these inequalities yields $`-S\le w(i)\le S`$, which is precisely the asserted conjunction. If $`n`$ is empty, there is no index $`i`$, so the universally quantified assertion is vacuous.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L20-L21)

```lean
lemma neg_sum_abs_le_and_le_sum_abs (w : n → ℤ) i : -∑ j, |w j| ≤ w i ∧ w i ≤ ∑ j, |w j| := by
  grw [← abs_le, ← single_le_sum] <;> simp
```
