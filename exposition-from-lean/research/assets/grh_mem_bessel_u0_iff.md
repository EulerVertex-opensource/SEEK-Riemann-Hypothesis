---
type: lemma
title: "Bessel frame stabilizer membership via the frame submatrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_matrix, grh_shape_2, grh_split_gram, grh_bessel_u, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_besselU0_iff"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "162-163"
  statement_hash: "567e1b5e9a35"
  proof_hash: "f36a3d50e498"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md) with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`B=\mathrm{Fin}(\rho)\sqcup(\kappa\sqcup\{z\})\sqcup\mathrm{Fin}(\rho)`$ for the full basis index set and $`G(T)=\mathrm U(J_T)`$ for the subgroup of $`\mathrm{GL}_B(A)`$ preserving the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ under conjugate transpose. Let $`\mathsf U`$ be the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) of $`G(T)`$, consisting of block upper unitriangular matrices for the [level function](../definitions/grh_fi_level.md) $`\mathrm{lev}`$, and let $`\mathsf U^0`$ be its subgroup fixing every vector of the ordered frame $`(e_1,\ldots,e_\rho,z)`$. For every $`x\in G(T)`$, let $`x[f,f]`$ be the [frame submatrix](../definitions/grh_frame_matrix.md), with both rows and columns taken from that frame in the indicated order. Then
```math
x\in \mathsf U^0 \quad\Longleftrightarrow\quad x\in \mathsf U\ \text{and}\ x[f,f]=I_{\rho+1}.
```

## Proof

A non-frame index has level at least $`\rho`$, hence at least the level of every frame index, so for $`x\in\mathsf U`$ the frame columns of $`x`$ vanish outside the frame rows. Thus $`x\in\mathsf U`$ fixes every frame vector exactly when $`x[f,f]=I_{\rho+1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L162-L163)

```lean
lemma mem_besselU0_iff : x ∈ besselU0 ↔ x ∈ besselU ∧
  frameMatrix x = 1 := by simp [besselU0, ← ext_iff]; grind
```
