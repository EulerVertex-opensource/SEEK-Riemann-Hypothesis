---
type: definition
title: "Direct sum of Hermitian spaces with adelic points"
status: draft
depends_on: [grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.sum"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "212-212"
  statement_hash: "862fbc9cc452"
  proof_hash: "d457e49c12ae"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ and $`m`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$. Given [Hermitian spaces with adelic points](grh_space_2.md) $`V`$ of signs $`s`$ and $`W`$ of signs $`t`$, their sum, denoted $`V\oplus W`$, is the space on the disjoint union $`n\sqcup m`$, with $`n`$ indexing the first block and $`m`$ the second. Its sign function $`s\sqcup t`$ restricts to $`s`$ on the first summand and to $`t`$ on the second.

Write $`\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$ for the adelic ring used here. The matrix $`J`$ over $`E`$ and the point $`x\in\mathrm{GL}_{n\sqcup m}(\mathbb A_E)`$ of $`V\oplus W`$ are defined by

```math
J=\begin{pmatrix}J_V&0\\0&J_W\end{pmatrix},\qquad
x=\begin{pmatrix}x_V&0\\0&x_W\end{pmatrix}.
```

The inverse of $`x`$ is the block diagonal matrix with blocks $`x_V^{-1}`$ and $`x_W^{-1}`$ in that order. The Gram condition of $`V\oplus W`$ is

```math
x^*\,\iota(J)\,x=J_{s\sqcup t,\mathbb A}.
```

Here $`*`$ denotes conjugate transpose for the adelic involution, and $`\iota(J)`$ applies the diagonal map $`E\to\mathbb A_E`$ entrywise, using the chosen embeddings at infinity and the canonical map to the finite adeles. The right-hand side is the [standard adelic sign form](grh_std_form_2.md), diagonal with entries given by $`s\sqcup t`$ at every infinite place, and its finite adelic component is the identity matrix. The two diagonal blocks of the left-hand side are the left-hand sides of the Gram conditions of $`V`$ and $`W`$, and both off-diagonal blocks are zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L212-L212)

```lean
/-- For spaces V, W with signs s, t, the space with concatenated signs whose matrix and point
are the block diagonal sums of those of V and W. -/
def sum : Space E _ (s ⊕ᵥ t) := ⟨V.J.fromBlocks 0 0 W.J, blockGL (V.x, W.x), by simp⟩
```
