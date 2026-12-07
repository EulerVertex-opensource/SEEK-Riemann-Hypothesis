---
type: lemma
title: "Fischer’s inequality for principal minors on disjoint index sets"
status: draft
source:
  kind: note
depends_on: [lib_fischer_inequality]
uses_definitions: [grh_principal_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "fischer_inequality"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "116-121"
  statement_hash: "513c78a44c56"
  proof_hash: "6694052c0db6"
---

## Statement

Let $`I`$ be a finite index set and let $`Z\in\mathbb C^{I\times I}`$ be positive semidefinite. Let $`P,Q,R\subseteq I`$. Assume that $`P\cap Q=\varnothing`$ and that, for every $`i\in I`$, $`i\in R`$ if and only if $`i\in P`$ or $`i\in Q`$. Writing $`Z[S,S]`$ for the principal submatrix indexed by $`S`$ and $`\Delta_S(Z)=\det Z[S,S]`$ for the corresponding [principal minor](../definitions/grh_principal_minor.md), we have

```math
\left|\Delta_R(Z)\right|\leq \left|\Delta_P(Z)\right|\,\left|\Delta_Q(Z)\right|.
```

Here $`|\cdot|`$ is the complex modulus, and the determinant of an empty principal submatrix is $`1`$.

## Proof

A positive semidefinite matrix is Hermitian, and each of its principal submatrices is again Hermitian positive semidefinite. Its determinant is the product of its eigenvalues, which are nonnegative reals. So every principal minor of $`Z`$ is a nonnegative real number and equals its modulus. Number the finite set $`I`$ as $`\{1,\dots,n\}`$. By [Fischer's determinant inequality](../library/horn_matrix_analysis/assets/lib_fischer_inequality.md), in its form for disjoint index sets with $`\alpha=P`$, $`\beta=Q`$ and $`\alpha\cup\beta=R`$, we get $`\Delta_R(Z)\le\Delta_P(Z)\,\Delta_Q(Z)`$. Taking moduli gives the claim. The convention that an empty principal minor is $`1`$ is the same on both sides.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L116-L121)

```lean
lemma fischer_inequality {n} [Fintype n] {z : Matrix n n ℂ} (hz : z.PosSemidef) p q {r}
  [DecidablePred p] [DecidablePred q] [DecidablePred r] (h : ∀ i, p i → ¬q i) (e : ∀ i, r i ↔ p i ∨
  q i) : ‖principalMinor z r‖ ≤ ‖principalMinor z p‖ * ‖principalMinor z q‖ := by
  rw [principalMinor,
    ← det_reindex_self (.trans (.subtypeEquivRight e) (subtypeOrEquiv p q (by tauto)))]
  exact fischer_det_inequality (hz.submatrix _)
```
