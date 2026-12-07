---
type: lemma
title: "Determinantal Cauchy–Schwarz inequality for positive semidefinite block matrices"
status: draft
source:
  kind: note
depends_on: [lib_psd_block_offdiagonal_determinant]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_det_sq_le_of_posSemidef"
  module: "Lib.General.LinearAlgebra.HaarUnique"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HaarUnique.lean"
  lines: "78-88"
  statement_hash: "da6a1d18455e"
  proof_hash: "6f795a2e411a"
---

## Statement

Let $`\iota`$ be a finite set and let $`P,A,B,Q`$ be complex $`\iota\times\iota`$ matrices. If the block matrix
```math
M=\begin{pmatrix}P&A\\B&Q\end{pmatrix},
```
indexed by $`\iota\sqcup\iota`$, is positive semidefinite (Hermitian with $`x^*Mx\ge 0`$ for all $`x`$), then
```math
|\det A|^2\le|\det P|\,|\det Q|.
```

## Proof

By [Off-diagonal block determinant bound for positive semidefinite block matrices](../library/horn_matrix_analysis/assets/lib_psd_block_offdiagonal_determinant.md), applied after numbering the elements of $`\iota`$, we get $`|\det A|^2\le\det P\,\det Q`$. The cited result applies because $`M`$ is Hermitian, which forces $`B=A^*`$. The blocks $`P`$ and $`Q`$ are principal submatrices of $`M`$, hence positive semidefinite, so $`\det P,\det Q\ge0`$ and $`\det P\,\det Q=|\det P|\,|\det Q|`$. For $`\iota=\varnothing`$ all determinants equal $`1`$ and the inequality reads $`1\le1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HaarUnique.lean#L78-L88)

```lean
/-- Cauchy–Schwarz inequality for determinants: if the complex block matrix with rows (P, A) and
(B, Q), all blocks square of the same size, is positive semidefinite, then |det A|² ≤ |det
P|·|det Q|. -/
lemma norm_det_sq_le_of_posSemidef {B} (h : (fromBlocks P A B Q).PosSemidef) :
    ‖A.det‖ ^ 2 ≤ ‖P.det‖ * ‖Q.det‖ := by
  by_cases e : Q.det = 0
  simp [*, ← exists_mulVec_eq_zero_iff] at *
  peel e with v _
  simpa [fromBlocks_mulVec, *, dotProduct, funext_iff] using h.dotProduct_mulVec_zero_iff (x :=
    0 ⊕ᵥ v)
  have q : Q.PosDef := (h.submatrix .inr).posDef_iff_det_ne_zero.2 e
  let := q.isUnit.invertible
  simpa [field, mul_comm] using norm_det_le_norm_det_of_posSemidef (.mul_mul_conjTranspose_same
    q.inv.posSemidef A) ((q.fromBlocks₂₂ P A).1 ((isHermitian_fromBlocks_iff.1 h.1).2.1 ▸ h))
```
