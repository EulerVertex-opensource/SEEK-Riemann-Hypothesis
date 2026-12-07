---
type: definition
title: "Hyperbolic basis data with determinant normalization of the form"
status: draft
depends_on: [grh_middle_index, grh_split_index, grh_shape_k, grh_place_2, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HyperbolicBasis"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "236-240"
  statement_hash: "221452ca591b"
  proof_hash: "15aa413a7535"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto\bar a`$, equipped with a topology, a measurable structure and measure, and a [place structure](grh_place_2.md) $`P`$ for these choices. Write $`\mathrm{mod}_A\colon A\to[0,\infty]`$ for its multiplicative modulus. Fix a [shape](grh_shape_2.md) $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`I_{\mathrm{mid}}=\kappa\sqcup\{*\}`$ be the [middle index set](grh_middle_index.md) and $`k=|\kappa|`$. Fix a finite index set $`\iota`$, a matrix $`T\in A^{I_{\mathrm{mid}}\times I_{\mathrm{mid}}}`$, and $`m\in\mathbb N`$. Let $`[r]=\{0,\ldots,r-1\}`$, with $`[0]=\varnothing`$, and use tagged disjoint unions in the column index set $`J=[2]\sqcup([m]\sqcup(\iota\sqcup[m]))`$.

We write $`\mathrm{Hyp}(\iota,T,m)`$ for the set of hyperbolic bases of type $`(\iota,m)`$. A hyperbolic basis $`F\in\mathrm{Hyp}(\iota,T,m)`$ consists of a matrix $`B_F\in A^{I_{\mathrm{mid}}\times J}`$, and the following three properties are required.

- The Gram matrix identity below holds, where $`B_F^\ast`$ is the transpose of $`B_F`$ with the involution applied entrywise. The outer block partition of the right-hand side is $`[2]\sqcup([m]\sqcup(\iota\sqcup[m]))`$, and the second diagonal block uses the partition $`[m],\iota,[m]`$ in that order. Each identity matrix is indexed by the set in its subscript, and each zero block has the size determined by its row and column indices.

  $`\displaystyle B_F^\ast T B_F = \begin{pmatrix} H & 0\\ 0 & G \end{pmatrix},\qquad H=\begin{pmatrix}0&1\\1&0\end{pmatrix},\qquad G=\begin{pmatrix}0&0&I_{[m]}\\0&I_\iota&0\\I_{[m]}&0&0\end{pmatrix}.`$

- $`k+1=|\iota|+2m+2`$.
- $`\mathrm{mod}_A(\det T)=1`$ in $`[0,\infty]`$, with the determinant taken on the square matrix $`T`$ indexed by $`I_{\mathrm{mid}}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L236-L240)

```lean
/-- A volume-preserving basis of V_ϱ = X₀ ⊕ Az made of m+1 hyperbolic pairs and an orthonormal
part indexed by ι. -/
structure HyperbolicBasis where
  basisMatrix : Matrix 𝔰.MiddleIndex (_ ⊕ SplitIndex m ι) A
  gram_eq : basisMatrixᴴ * T * basisMatrix = planeSumGram (hyperbolicGram _ 1)
  card_eq : 𝔰.k + 1 = card ι + 2 * m + 2
  md_det : P.md T.det = 1
```
