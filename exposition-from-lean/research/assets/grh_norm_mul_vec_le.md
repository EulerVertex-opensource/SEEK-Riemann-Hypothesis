---
type: lemma
title: "Sup-norm bound for matrix–vector multiplication over an ultrametric field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "norm_mulVec_le"
  module: "Lib.General.LinearAlgebra.SubmersionZero"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/SubmersionZero.lean"
  lines: "23-26"
---

## Statement

Let $`K`$ be a normed field with an ultrametric distance, let $`l`$ and $`m`$ be finite index sets, let $`M \in M_{l \times m}(K)`$, and let $`c \ge 0`$ be a real number such that $`\|M_{i,j}\| \le c`$ for all $`i \in l`$ and $`j \in m`$. Then for every vector $`x \in K^m`$, the sup norms satisfy

```math
\|M x\| \le c \|x\|.
```

## Proof

For each coordinate $`i \in l`$, $`(M x)_i = \sum_{j \in m} M_{i,j} x_j`$. Each summand satisfies $`\|M_{i,j} x_j\| = \|M_{i,j}\| \, \|x_j\| \le c \|x\|`$. By the ultrametric triangle inequality for finite sums (`IsUltrametricDist.norm_sum_le_of_forall_le_of_nonneg`), $`\|(M x)_i\| \le c \|x\|`$ for every $`i \in l`$, whence $`\|M x\| \le c \|x\|`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/SubmersionZero.lean#L23-L26)

```lean
lemma norm_mulVec_le {K l m} [NormedField K] [IsUltrametricDist K] [Fintype l] [Fintype m]
    {M : Matrix l m K} {c} (h : ∀ i j, ‖M i j‖ ≤ c) x (o : 0 ≤ c := by simp) : ‖M.mulVec x‖ ≤
    c * ‖x‖ := by simp [*, pi_norm_le_iff_of_nonneg, mul_le_mul, mul_nonneg, norm_le_pi_norm,
    IsUltrametricDist.norm_sum_le_of_forall_le_of_nonneg, M.mulVec_apply_eq_sum]
```
