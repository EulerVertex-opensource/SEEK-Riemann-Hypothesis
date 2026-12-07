---
type: lemma
title: "Left multiplication by a unitary matrix preserves the Frobenius norm"
status: draft
source:
  kind: note
depends_on: [grh_trace_star_mul_self_eq_norm_sq]
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "frobenius_norm_mul_of_unitary"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "27-28"
---

## Statement

Let $`n`$ be a finite index set, and let $`X, Y \in M_n(\mathbb{C})`$ equipped with the Frobenius norm. If $`X^* X = I`$, then $`\|XY\| = \|Y\|`$.

## Proof

Since both norms are nonnegative, it suffices to compare their squares as complex numbers. Using the [trace formula for the squared Frobenius norm](../assets/grh_trace_star_mul_self_eq_norm_sq.md), we have

```math
\|XY\|^2 = \mathrm{tr}\bigl((XY)^* (XY)\bigr) = \mathrm{tr}(Y^* X^* X Y) = \mathrm{tr}(Y^* Y) = \|Y\|^2.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L27-L28)

```lean
lemma frobenius_norm_mul_of_unitary (h : Xᴴ * X = 1) Y : ‖X * Y‖ = ‖Y‖ := by
  rw [← sq_eq_sq₀, ← ofReal_inj] <;> simp [↓← trace_star_mul_self_eq_norm_sq]; grind
```
