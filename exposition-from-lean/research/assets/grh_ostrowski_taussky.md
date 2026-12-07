---
type: lemma
title: "Ostrowski–Taussky determinant inequality"
status: draft
source:
  kind: note
depends_on: [lib_ostrowski_taussky_inequality]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "ostrowski_taussky"
  module: "Lib.General.Analysis.OstrowskiTaussky"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/OstrowskiTaussky.lean"
  lines: "97-106"
  statement_hash: "0937392bf7be"
  proof_hash: "8cbcfda8c018"
---

## Statement

Let $`I`$ be a finite index set of cardinality $`N`$, and let $`\Theta,H\in\mathbb C^{I\times I}`$. If $`H`$ and $`\Theta+\Theta^*-H`$ are positive semidefinite, where $`\Theta^*`$ is the conjugate transpose, then

```math
|\det H|\le 2^N|\det\Theta|.
```

The index set may be empty, in which case the determinant is the empty product $`1`$.

## Proof

If $`\det H=0`$ there is nothing to prove, so assume $`\det H\ne0`$. A positive semidefinite matrix with nonzero determinant is positive definite, so $`H`$ is positive definite. Since $`\Theta+\Theta^*-H`$ is positive semidefinite, $`\Theta+\Theta^*\ge H`$ in the Loewner order, so $`\Theta+\Theta^*`$ is positive definite too. Thus the Hermitian part $`\tfrac12(\Theta+\Theta^*)`$ of $`\Theta`$ is positive definite, and the [Ostrowski–Taussky inequality](../library/horn_matrix_analysis/assets/lib_ostrowski_taussky_inequality.md) gives $`\det\tfrac12(\Theta+\Theta^*)\le|\det\Theta|`$, that is, $`\det(\Theta+\Theta^*)\le2^N|\det\Theta|`$. The determinant is monotone on positive definite matrices for the Loewner order: if $`0< H\le M`$, then $`\det H\le\det M`$, as one sees by comparing the eigenvalues of $`H^{-1/2}MH^{-1/2}\ge I`$. Hence

```math
|\det H|=\det H\le\det(\Theta+\Theta^*)\le2^N|\det\Theta|.
```

Compared with the cited result, the hypotheses here are semidefinite. The case $`\det H=0`$ is trivial, and otherwise the hypotheses force positive definiteness. The factor $`2^N`$ comes from replacing the Hermitian part by $`\Theta+\Theta^*`$. For $`N=0`$ both determinants are $`1`$ and the inequality reads $`1\le1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/OstrowskiTaussky.lean#L97-L106)

```lean
/-- Ostrowski–Taussky inequality: if H is a positive semidefinite complex n × n matrix and
Θ + Θ* − H is positive semidefinite, then |det H| ≤ 2^n |det Θ|. -/
lemma ostrowski_taussky {Θ H : Matrix n n ℂ} (hH : H.PosSemidef)
    (h : (Θ + Θᴴ - H).PosSemidef) : ‖H.det‖ ≤ 2 ^ Fintype.card n * ‖Θ.det‖ := by
  by_cases H.det = 0; simp [*]
  have k := (H⁻¹ * (2 : ℂ) • Θ).charpoly.roots.prod_induction (1 ≤ ‖·‖)
  simp [← det_eq_prod_roots_charpoly, field, eval_charpoly, ← exists_mulVec_eq_zero_iff] at k
  refine k (by bound) fun l _ v o e ↦ ?_
  apply_fun (star v ⬝ᵥ H *ᵥ · |>.re) at e
  cases h.dotProduct_mulVec_nonneg v
  simp_all [← star_mulVec_dotProduct, star_dotProduct (Θ *ᵥ v)]
  nlinarith! [l.re_le_norm, (hH.posDef_iff_det_ne_zero.2 ‹_›).re_dotProduct_pos o]
```
