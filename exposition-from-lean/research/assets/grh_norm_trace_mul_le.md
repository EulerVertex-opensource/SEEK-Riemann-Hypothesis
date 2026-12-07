---
type: lemma
title: "Frobenius norm bound for the trace of a matrix product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "norm_trace_mul_le"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "20-22"
---

## Statement

Let $`n`$ be a finite index set, let $`X, Y \in M_n(\mathbb{C})`$ equipped with the Frobenius (Hilbert–Schmidt) norm, and let $`\rho, \sigma \in \mathbb{R}`$ satisfy $`\|X\| \le \rho`$ and $`\|Y\| \le \sigma`$. Then

```math
|\mathrm{tr}(XY)| \le \rho \sigma.
```

## Proof

Rewriting $`\mathrm{tr}(XY) = \mathrm{tr}(YX) = \sum_{i,j} \overline{(X^*)_{i,j}} Y_{i,j} = \langle X^*, Y \rangle`$ as the Frobenius inner product on $`\ell^2(n \times n, \mathbb{C})`$, the Cauchy–Schwarz inequality gives $`|\mathrm{tr}(XY)| \le \|X^*\| \, \|Y\| = \|X\| \, \|Y\| \le \rho \sigma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L20-L22)

```lean
lemma norm_trace_mul_le (a : ‖X‖ ≤ ρ := by rfl) (b : ‖Y‖ ≤ σ := by rfl) : ‖(X * Y).trace‖ ≤ ρ * σ :=
  ((innerSL ℂ (toLp 2 (toLp 2 <| Xᴴ ·))).le_of_opNorm_le_of_le (x := toLp ..)
  (by simpa using norm_star X ▸ a) b).trans' (by simp [↓X.trace_mul_comm, inner, trace, mul_apply])
```
