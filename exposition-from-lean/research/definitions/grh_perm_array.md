---
type: definition
title: "Indicator array of a family of maps to the natural numbers"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "permArray"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "142-142"
  statement_hash: "26744b6de1b5"
  proof_hash: "e9fa4648ad5b"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be an index set, and let $`n(\tau)`$ be a set for each $`\tau\in\Phi`$. Given a family of maps $`e_\tau\colon n(\tau)\to\mathbb N`$ indexed by $`\tau\in\Phi`$, we write $`\delta_e`$ for the $`R`$-valued array on $`(\bigsqcup_{\tau\in\Phi}n(\tau))\times\mathbb N`$ defined below. Its rows are pairs $`(\tau,a)`$ with $`a\in n(\tau)`$, and its columns are indexed by $`\mathbb N=\{0,1,2,\ldots\}`$. For each row $`(\tau,a)`$ and column $`i`$, the entry is

```math
\delta_e((\tau,a),i)
=\begin{cases}
1_R & \text{if } e_\tau(a)=i,\\
0_R & \text{otherwise}.
\end{cases}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L142-L142)

```lean
/-- For maps e_τ from rows to natural numbers, the array over R whose entry at row (τ,a), column
i is 1 if e_τ(a)=i and 0 otherwise. -/
def permArray (e : ∀ τ, n τ → ℕ) (x : (Σ τ, n τ) × ℕ) := @ite R (e _ x.1.2 = x.2) _ 1 0
```
