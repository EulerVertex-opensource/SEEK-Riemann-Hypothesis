---
type: definition
title: "Block-diagonal Gram matrix on the middle summand"
status: draft
depends_on: [grh_shape_form, grh_shape_2, grh_middle_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.middleGram"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "93-93"
  statement_hash: "ff4f2e532268"
  proof_hash: "9e14494c73ac"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) consisting of a natural number $`\varrho`$ counting hyperbolic planes, a finite index set $`\kappa`$ for the basis of $`X_0`$, and a distinguished index $`k_0\in\kappa`$. For $`N\in R`$, we write $`T_N`$ for the square matrix over $`R`$ whose rows and columns are indexed by the [middle index set](grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$, with $`z`$ denoting the extra basis index of $`V_\varrho=X_0\oplus\langle z\rangle`$. With respect to this decomposition, its defining formula is

```math
T_N=
\begin{pmatrix}
I_\kappa & 0\\
0 & [-N]
\end{pmatrix}.
```

Here $`I_\kappa`$ has entry $`1_R`$ for equal indices and $`0_R`$ otherwise, both mixed blocks are zero, and $`[-N]`$ is the $`1\times 1`$ block with sole entry $`-N`$ at $`(z,z)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L93-L93)

```lean
/-- For N in R, the block diagonal Gram matrix on V_ϱ that is the identity on X₀ and −N at z. -/
def Shape.middleGram (N : R) : 𝔰.Form R := fromBlocks 1 0 0 (of fun _ _ ↦ -N)
```
