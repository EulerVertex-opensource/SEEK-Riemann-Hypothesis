---
type: definition
title: "The orthonormal columns of a level in ambient coordinates"
status: draft
depends_on: [grh_bessel_index, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.orthonormalPart"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "68-69"
  statement_hash: "045586eb0228"
  proof_hash: "dcc2fae3574e"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{*\}`$ for the middle row index set, with $`*`$ indexing $`z`$, and put $`I_r=\{0,\ldots,r-1\}`$ for $`r\in\mathbb N`$, so $`I_0=\varnothing`$. Let $`T\in\mathrm{Mat}_{M\times M}(A)`$ and assume that the [split Gram matrix](grh_split_gram.md) $`J_T`$ is Hermitian and invertible. For $`m\in\mathbb N`$ and a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, let $`B_F`$ be the basis matrix of its hyperbolic basis. Its row index set is $`M`$ and its column index set is $`I_2\sqcup(I_m\sqcup(\iota\sqcup I_m))`$. For $`j\in\iota`$, write $`b_j\in A^M`$ for the column of $`B_F`$ labelled by $`j`$ in the summand $`\iota`$ of its column index set.

We write $`\mathsf O`$ for the matrix with entries in $`A`$, row index set the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}=I_{\varrho}\sqcup(M\sqcup I_{\varrho})`$, and column index set $`\iota`$, whose entries for each $`j\in\iota`$ are

```math
\mathsf O_{r,j}=
\begin{cases}
0 & r=a\text{ in the first block},\quad a\in I_{\varrho},\\
(b_j)_x & r=x\text{ in the middle block},\quad x\in M,\\
0 & r=a\text{ in the last block},\quad a\in I_{\varrho}.
\end{cases}
```

Thus each selected orthonormal column keeps its coordinates in $`V_{\varrho}`$ and receives zero coordinates in the two outer row blocks of the ambient space.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L68-L69)

```lean
/-- The matrix whose columns are the vectors of the orthonormal part of the basis of V_ϱ, read
as vectors of V. -/
abbrev orthonormalPart : Matrix 𝔰.BesselIndex ι A :=
  fromRows 0 (F.basisMatrix.toCols₂.toCols₂.toCols₁.fromRows 0)
```
