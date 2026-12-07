---
type: lemma
title: "Sylvester’s Law of Inertia for Complex Sign Matrices"
status: draft
source:
  kind: note
depends_on: [lib_sylvester_law_of_inertia]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "sylvester_law_of_inertia"
  module: "Lib.General.LinearAlgebra.ValuedMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ValuedMatrix.lean"
  lines: "67-73"
  statement_hash: "4a8726b1945a"
  proof_hash: "4cdc430ab0f1"
---

## Statement

Let $`N`$ be a finite index set, let $`h\in\mathbb C^{N\times N}`$, and let $`s,t\colon N\to\mathbb Z^\times=\{-1,1\}`$. Write $`J_s`$ and $`J_t`$ for the complex diagonal sign matrices with diagonal entries $`s(i)`$ and $`t(i)`$, respectively, and write $`h^*`$ for the conjugate transpose of $`h`$. If $`h^*J_s h=J_t`$, then there exists a permutation $`\tau`$ of $`N`$ such that $`s(\tau(j))=t(j)`$ for every $`j\in N`$.

## Proof

Taking determinants in $`h^*J_sh=J_t`$ gives $`|\det h|^2\det J_s=\det J_t=\pm1`$, so $`h`$ is invertible. The matrices $`J_s`$ and $`J_t`$ are Hermitian, and $`J_t=h^*J_sh`$ with $`h`$ nonsingular. By [Sylvester's law of inertia](../library/horn_matrix_analysis/assets/lib_sylvester_law_of_inertia.md), they have the same numbers of positive and of negative eigenvalues. The eigenvalues of a diagonal sign matrix are its diagonal entries, so

```math
\#\{i\in N:s(i)=1\}=\#\{j\in N:t(j)=1\},\qquad \#\{i\in N:s(i)=-1\}=\#\{j\in N:t(j)=-1\}.
```

Choose bijections $`t^{-1}(1)\to s^{-1}(1)`$ and $`t^{-1}(-1)\to s^{-1}(-1)`$. Together they form a permutation $`\tau`$ of $`N`$ with $`s(\tau(j))=t(j)`$ for every $`j`$. The cited result is stated for an arbitrary nonsingular congruence. Here invertibility of $`h`$ comes from the determinant, and equal inertia of two sign matrices amounts to the existence of $`\tau`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ValuedMatrix.lean#L67-L73)

```lean
/-- Sylvester's law of inertia: if hᴴ diag(s) h = diag(t) for signs s, t and a complex matrix h,
then some permutation τ has s_{τ(j)} = t_j for all j. -/
lemma sylvester_law_of_inertia {s t} (e : hᴴ * signMatrix s * h = signMatrix t) : ∃ τ : Perm n, ∀ j,
  s (τ j) = t j := by
  by_contra!
  absurd (PosDef.one.posSemidef_add h.posSemidef_conjTranspose_mul_self).det_pos
  rw [← signMatrix_mul_self, ← e, mul_assoc, mul_assoc, ← mul_add, det_mul, mul_comm, det_apply',
    sum_eq_zero] <;> simp [prod_eq_zero_iff]
  peel this; simp_all [signMatrix, field, sq, ← Int.cast_mul]
```
