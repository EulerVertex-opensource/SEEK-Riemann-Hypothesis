---
type: lemma
title: "Norm of a real scalar multiple with scalar in [0,1] stays below the bound"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "norm_smul_le_of_le_one"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "30-31"
---

## Statement

Let $`n`$ be a finite index set, let $`X \in M_n(\mathbb{C})`$ equipped with the Frobenius norm, and let $`\rho, \sigma \in \mathbb{R}`$. If $`\|X\| \le \sigma`$ and $`0 \le \rho \le 1`$, then $`\|\rho X\| \le \sigma`$.

## Proof

Since $`\rho \ge 0`$, we have $`\|\rho X\| = \rho \|X\| \le 1 \cdot \sigma = \sigma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L30-L31)

```lean
lemma norm_smul_le_of_le_one (ρ : ℝ) (a : ‖X‖ ≤ σ) (h : 0 ≤ ρ ∧ ρ ≤ 1 := by grind) : ‖ρ • X‖ ≤
  σ := by grw [norm_smul_of_nonneg, h.2, a] <;> bound
```
