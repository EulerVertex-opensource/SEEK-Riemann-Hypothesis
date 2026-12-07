---
type: lemma
title: "Invertibility and inverse bound for the identity plus a matrix of small Frobenius norm"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "inv_one_add_bounds"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "33-39"
---

## Statement

Let $`n`$ be a finite index set, let $`X \in M_n(\mathbb{C})`$ equipped with the Frobenius norm, and let $`\sigma \in \mathbb{R}`$ satisfy $`\|X\| \le \sigma \le \frac{1}{2}`$. Then $`I + X`$ is invertible—specifically, $`\det(I + X) \ne 0`$, $`(I + X)(I + X)^{-1} = I`$, and $`(I + X)^{-1}(I + X) = I`$—and its inverse satisfies

```math
\|(I + X)^{-1} - I\| \le 2\sigma.
```

## Proof

Since $`\|-X\| = \|X\| \le \frac{1}{2} < 1`$, the Neumann series unit construction (`Units.oneSub`) shows that $`I + X = I - (-X)`$ is a unit in $`M_n(\mathbb{C})`$. Writing its left inverse as $`I + V`$, we have $`(I + V)(I + X) = I`$, which yields $`\det(I + X) \ne 0`$, $`(I + X)^{-1} = I + V`$, and $`(I + X)(I + X)^{-1} = I`$. Expanding $`(I + V)(I + X) = I`$ gives $`V = -(X + VX)`$. By submultiplicativity of the Frobenius norm,

```math
\|V\| \le \|X\| + \|V\| \, \|X\| \le \sigma + \tfrac{1}{2}\|V\|,
```

whence $`\|(I + X)^{-1} - I\| = \|V\| \le 2\sigma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L33-L39)

```lean
lemma inv_one_add_bounds (h : ‖X‖ ≤ σ) (hσ : σ ≤ 2⁻¹ := by nlinarith) : ((1 + X).det ≠ 0 ∧ (1 + X) *
    (1 + X)⁻¹ = 1 ∧ (1 + X)⁻¹ * (1 + X) = 1) ∧ ‖(1 + X)⁻¹ - 1‖ ≤ 2 * σ := by
  let ⟨V, e⟩ := (add_left_surjective 1).exists.1 (IsUnit.exists_left_inv
    ⟨.oneSub _ (by simp; grind), sub_neg_eq_add _ X⟩)
  simp_all [inv_eq_left_inv e, ↓mul_nonsing_inv, det_ne_zero_of_left_inverse e, mul_add, add_mul,
    add_assoc, add_eq_zero_iff_neg_eq]
  grind [norm_neg, norm_add_le, norm_mul_le_of_le (refl ‖V‖) (h.trans hσ)]
```
