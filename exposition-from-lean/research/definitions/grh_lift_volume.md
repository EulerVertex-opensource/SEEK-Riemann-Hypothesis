---
type: definition
title: "Volume of the theta lift on good forms"
status: draft
depends_on: [grh_m_fold_twist, grh_good_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.liftVolume"
  module: "New.Rows.RowVolume"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/RowVolume.lean"
  lines: "23-23"
  statement_hash: "20d0358f3a5f"
  proof_hash: "c1aa558e8384"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data for $`P`$, and let $`\vartheta\in\mathrm{Twist}^{(m)}`$ be an $`m`$-fold [twist](grh_m_fold_twist.md) for $`D`$, where $`m`$ is the natural number $`m`$ of $`D`$. Thus, for every natural number $`n`$ with $`1\le n\le m`$ and every place $`w`$ in the finite set $`Q`$ of the twist, its tame character satisfies $`\psi_w^n\ne 1`$.

For each $`j\in\mathbb N`$, form the tame character $`\vartheta^j`$ by raising the underlying automorphic character and each tame character $`\psi_w`$ to the $`j`$th power, keeping $`Q`$ fixed. At $`j=0`$ these powers are the identity characters. Let $`u_j`$ be the [adjoint theta lift](grh_good_lift.md) for $`(\vartheta^j,j)`$ restricted to the good forms on $`U(W_j)`$. The good forms are $`G_j=\mathrm{im}(\rho_{D,W_j}(e_0))\subseteq\mathcal F_D(W_j)`$, as in the definition of the good lift. The target of $`u_j`$ is the space of algebraic forms on $`V_j=I_{r+t}`$ prescribed by the auxiliary pair for $`(\vartheta^j,j)`$, with $`r`$ the natural number $`r`$ of $`D`$ and $`t=5r`$.

We write $`\lambda_j`$ for the lift volume, the complex number
```math
\lambda_j=\bigl\lvert\det u_j\bigr\rvert^2,
```
where $`\lvert\det u_j\rvert`$ is the norm of the determinant of $`u_j`$ as a map from the good forms to its range, computed in orthonormal bases of equal size and defined to be zero if no such bases exist. This real number is coerced to $`\mathbb C`$ before squaring.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/RowVolume.lean#L23-L23)

```lean
/-- For an m-fold twist ϑ, the volume det(u*u) of u = θ_j^* for the twist ϑ^j, restricted to the
good forms on U(W_j). -/
noncomputable def Data.liftVolume (ϑ : D.MFoldTwist) j := ((D.goodLift (ϑ.pow j) j).normDet : ℂ) ^ 2
```
