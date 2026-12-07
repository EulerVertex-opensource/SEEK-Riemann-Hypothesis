---
type: lemma
title: "Squared Frobenius norm as the sum of squared entry norms"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "frobenius_norm_sq_eq_sum"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "17-18"
  statement_hash: "56e0b2781533"
  proof_hash: "1d2608a716f4"
---

## Statement

Let $`n`$ be a finite index set. For every complex matrix $`X\in\mathbb C^{n\times n}`$, equipped with the Frobenius norm,
```math
\|X\|_F^2=\sum_{i\in n}\sum_{j\in n}|X_{ij}|^2.
```
Here $`|X_{ij}|`$ is the complex modulus, and both sums range over all elements of $`n`$.

## Proof

Set
```math
S=\sum_{i\in n}\sum_{j\in n}|X_{ij}|^2.
```
Each summand is nonnegative, so $`S\geq 0`$. The formula for the Frobenius norm, identifying real powers with exponent $`2`$ with ordinary squares, gives
```math
\|X\|_F=S^{1/2}.
```
By the identity between the one-half power and the square root of a nonnegative real number, this equals $`\sqrt S`$. Since $`S\geq 0`$, squaring yields
```math
\|X\|_F^2=(\sqrt S)^2=S,
```
which proves the assertion. If the index set is empty, both sums and the Frobenius norm are zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L17-L18)

```lean
lemma frobenius_norm_sq_eq_sum : ‖X‖ ^ 2 = ∑ i, ∑ j, ‖X i j‖ ^ 2 := by
  simp (disch := positivity) [frobenius_norm_def, ↓← Real.sqrt_eq_rpow]
```
