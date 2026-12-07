---
type: definition
title: "The floor basis matrix of a hyperbolic basis"
status: draft
depends_on: [grh_bessel_index, grh_floor_pairs, grh_place_2, grh_shape_2, grh_middle_index, grh_hyperbolic_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HyperbolicBasis.floorBasis"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "269-272"
  statement_hash: "adeabb40ede5"
  proof_hash: "7c98a532da76"
uses_definitions: [grh_incl_matrix]
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$, with modulus $`\mathrm{mod}_A`$. Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) with $`\varrho\in\mathbb N`$, finite index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Write $`I_{\mathrm{mid}}=\kappa\sqcup\{*\}`$ for the [middle index set](grh_middle_index.md), with $`*`$ indexing $`z`$, and write $`[r]=\{0,\ldots,r-1\}`$ for $`r\in\mathbb N`$. All disjoint unions in the matrix indices are right-associated.

Let $`\iota`$ be a finite index set, let $`T`$ be an $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`A`$, let $`m\in\mathbb N`$, and take a [hyperbolic basis](grh_hyperbolic_basis.md) $`F\in\mathrm{Hyp}(\iota,T,m)`$. Its matrix $`B_F`$ has rows indexed by $`I_{\mathrm{mid}}`$ and columns indexed by $`[2]\sqcup[m]\sqcup\iota\sqcup[m]`$. The first summand indexes the first hyperbolic plane, the two copies of $`[m]`$ index the two members of each further hyperbolic pair, and $`\iota`$ indexes the orthonormal part. It is required that $`B_F^*TB_F`$, where $`B_F^*`$ is the conjugate transpose, be the block-diagonal sum of the first hyperbolic plane's Gram matrix $`\bigl(\begin{smallmatrix}0&1\\1&0\end{smallmatrix}\bigr)`$ and the Gram matrix on the remaining three summands. In that latter matrix the middle block is $`I_\iota`$, the two copies of $`[m]`$ pair by identity blocks in both directions, and all other blocks are zero. It is also required that $`|\kappa|+1=|\iota|+2m+2`$ and $`\mathrm{mod}_A(\det T)=1`$.

For $`b\in[\varrho+1]`$, put $`S_b=\{a\in[\varrho]:b\le a\}`$, compared as natural numbers, and let $`\mathcal Q_{b,m}=[m]\sqcup S_b`$ be the [pair index set](grh_floor_pairs.md). We write $`B_{F,b}`$ for the matrix with entries in $`A`$, row set the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}=[\varrho]\sqcup I_{\mathrm{mid}}\sqcup[\varrho]`$, and column set $`[2]\sqcup\mathcal Q_{b,m}\sqcup\iota\sqcup\mathcal Q_{b,m}`$, described below. The cutoff is inclusive in the zero-based indices, so $`S_b`$ is empty when $`b=\varrho`$.

Let $`j`$ be the inclusion of $`I_{\mathrm{mid}}`$ into the middle row summand, and let $`u_L(a)`$ and $`u_R(a)`$ be the ambient coordinate columns with entry $`1`$ at row $`a`$ in the first and last row summands, respectively, and $`0`$ in every other row. For a column $`v`$ of $`B_F`$, write $`j_*v`$ for the ambient column with entry $`v(x)`$ at row $`j(x)`$ for $`x\in I_{\mathrm{mid}}`$ and zero in the two outer row summands. The columns of $`B_{F,b}`$ are as follows.

- On $`[2]`$ and on $`\iota`$, take $`j_*v`$ for the column $`v`$ of $`B_F`$ with the same label in the corresponding summand.
- In the first copy of $`\mathcal Q_{b,m}`$, a label from $`[m]`$ gives $`j_*v`$ for the matching column of $`B_F`$ in its first copy of $`[m]`$, and a label $`a`$ from $`S_b`$ gives $`u_L(a)`$.
- In the last copy of $`\mathcal Q_{b,m}`$, a label from $`[m]`$ gives $`j_*v`$ for the matching column of $`B_F`$ in its last copy of $`[m]`$, and a label $`a`$ from $`S_b`$ gives $`u_R(a)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L269-L272)

```lean
/-- The matrix whose columns are the basis of V_b formed by the given basis of V_ϱ and the pairs
e_a, e*_a with a > b. -/
def HyperbolicBasis.floorBasis :
  Matrix 𝔰.BesselIndex (Fin 2 ⊕ FloorPairs b m ⊕ ι ⊕ FloorPairs b m) A := inclMatrix A (inr ∘ inl ⊕ᵥ
  .map (↑) (inr ∘ (↑))) * F.basisMatrix.fromBlocks 0 0 (diagonal 1) * inclMatrix A (inl ∘ inl ⊕ᵥ
  (.map (inr ∘ inl) inl ⊕ᵥ (inl ∘ inr ∘ inr ∘ inl ⊕ᵥ .map (inr ∘ inr ∘ inr) inr)))
```
