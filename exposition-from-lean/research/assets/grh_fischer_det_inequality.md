---
type: lemma
title: "Fischer’s determinant inequality for complex positive semidefinite matrices"
status: draft
source:
  kind: note
depends_on: [grh_ostrowski_taussky]
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "fischer_det_inequality"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "111-114"
---

## Statement

Let $`m`$ and $`n`$ be finite index types and $`z \in M_{m \oplus n}(\mathbb{C})`$ a positive semidefinite complex matrix written in $`2 \times 2`$ block form with diagonal blocks $`z_{11} \in M_m(\mathbb{C})`$ and $`z_{22} \in M_n(\mathbb{C})`$. Then
```math
|\det(z)| \le |\det(z_{11})| \cdot |\det(z_{22})|.
```

## Proof

Set $`H=2z`$ and take the block upper triangular matrix
```math
\Theta=\begin{pmatrix}z_{11}&2z_{12}\\0&z_{22}\end{pmatrix},
```
where $`z_{12}`$ is the upper-right block of $`z`$. The sum $`H=z+z`$ is positive semidefinite. Since $`z`$ is Hermitian, its diagonal blocks are Hermitian and its lower-left block is $`z_{12}^*`$, where $`*`$ denotes conjugate transpose. Hence $`\Theta+\Theta^*=2z=H`$, and $`\Theta+\Theta^*-H=0`$ is positive semidefinite.

The [Ostrowski–Taussky determinant inequality](../assets/grh_ostrowski_taussky.md) gives $`|\det H|\le 2^{|m|+|n|}|\det\Theta|`$. Scaling $`z`$ by $`2`$ gives $`|\det H|=2^{|m|+|n|}|\det z|`$. By block upper triangularity, $`\det\Theta=\det z_{11}\det z_{22}`$. Cancelling the positive factor $`2^{|m|+|n|}`$ gives the stated inequality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L111-L114)

```lean
lemma fischer_det_inequality {n} [Fintype n] {m} [Fintype m] {z : Matrix (m ⊕ n) _ ℂ} (h :
  z.PosSemidef) : ‖z.det‖ ≤ ‖z.toBlocks₁₁.det‖ * ‖z.toBlocks₂₂.det‖ := by simpa [← two_smul ℂ] using
  (ostrowski_taussky (Θ := fromBlocks _ ((z + z).submatrix .inl .inr) 0 _) (h.add h)
  (Eq.subst (by ext ⟨⟩ ⟨⟩ <;> simp [h.1.apply, toBlocks₁₁, toBlocks₂₂]) .zero))
```
