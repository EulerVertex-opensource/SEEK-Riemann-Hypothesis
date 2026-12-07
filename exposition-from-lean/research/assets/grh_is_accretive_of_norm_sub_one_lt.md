---
type: lemma
title: "Accretivity within Frobenius distance one of the identity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_matrix_is_accretive]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isAccretive_of_norm_sub_one_lt"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "85-89"
---

## Statement

Let $`n`$ be a finite index set and let $`X \in M_n(\mathbb{C})`$ satisfy $`\|X - I\| < 1`$ in the Frobenius norm. Then $`X`$ is [accretive](../definitions/grh_matrix_is_accretive.md), meaning $`X + X^* > 0`$.

## Proof

Since $`X + X^*`$ is self-adjoint, it is positive definite if and only if every element $`x`$ of its real spectrum is strictly positive (`StarOrderedRing.isStrictlyPositive_iff_spectrum_pos`). Suppose $`x \le 0`$. Then $`2 - x \ge 2 > 0`$, and

```math
x I - (X + X^*) = (x - 2)\left(I - \frac{1}{2 - x}\bigl((I - X) + (I - X)^*\bigr)\right).
```

Because $`\|X - I\| < 1`$ and $`\|(X - I)^*\| = \|X - I\|`$, the Frobenius norm of $`\frac{1}{2 - x}((I - X) + (I - X)^*)`$ is strictly less than $`\frac{2}{2 - x} \le 1`$. By the Neumann series unit criterion (`Units.oneSub`), $`x I - (X + X^*)`$ is invertible, so $`x`$ does not lie in the spectrum of $`X + X^*`$. Thus the spectrum of $`X + X^*`$ lies in $`(0, \infty)`$, proving $`X + X^* > 0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L85-L89)

```lean
lemma isAccretive_of_norm_sub_one_lt (h : ‖X - 1‖ < 1) : X.IsAccretive :=
  ((StarOrderedRing.isStrictlyPositive_iff_spectrum_pos _ (.add_star_self X)).2 fun x ↦ Not.imp_symm
    fun _ ↦ ⟨Units.mk0 (x - 2 : ℝ) (by grind) • .oneSub ((2 - x)⁻¹ • (1 - X - star (X - 1))) (by
    grw [norm_smul_of_nonneg, norm_sub_le, norm_sub_rev, norm_star, h] <;> bound), by
    simp [Algebra.algebraMap_eq_smul_one]; match_scalars <;> grind⟩).posDef
```
