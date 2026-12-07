---
type: lemma
title: "Gram matrix of the floor basis"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_floor_basis, grh_place_2, grh_hyperbolic_basis, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HyperbolicBasis.gram_floorBasis"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "274-277"
  statement_hash: "bb165e1b4aea"
  proof_hash: "4a0445400f6e"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite type, and $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{*\}`$ and $`[r]=\{0,\ldots,r-1\}`$, with $`[0]=\varnothing`$. Let $`\iota`$ be a finite type, let $`T`$ be an $`M\times M`$ matrix over $`A`$, and let $`m\in\mathbb N`$. For every [hyperbolic basis](../definitions/grh_hyperbolic_basis.md) $`F\in\mathrm{Hyp}(\iota,T,m)`$ and every $`b\in[\rho+1]`$, set
```math
S_b=\{i\in[\rho]:b\le i\},\qquad \mathcal Q_{b,m}=[m]\sqcup S_b,
```
where the inequality uses the underlying zero-based indices. The [floor basis matrix](../definitions/grh_floor_basis.md) $`B=B_{F,b}`$ has row index $`[\rho]\sqcup(M\sqcup[\rho])`$ and column index $`[2]\sqcup(\mathcal Q_{b,m}\sqcup(\iota\sqcup\mathcal Q_{b,m}))`$. With $`B^*`$ denoting conjugate transpose, one has
```math
B^*\,J_T\,B
=\begin{pmatrix}0&1\\1&0\end{pmatrix}
\oplus
\begin{pmatrix}0&0&I_{\mathcal Q_{b,m}}\\0&I_{\iota}&0\\I_{\mathcal Q_{b,m}}&0&0\end{pmatrix}.
```
Here the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ has middle block $`T`$, identity blocks pairing the two copies of $`[\rho]`$, and zero elsewhere. The displayed formula also applies at $`b=\rho`$, when $`S_b`$ is empty.

## Proof

By definition $`B=P_g\mathrm{diag}(B_F,I_{S_b\sqcup S_b})P_h`$, where $`g`$ places $`M`$ and the two copies of $`S_b`$ in the row index set and $`h`$ regroups the columns. Here $`P_g`$ and $`P_h`$ are the [matrices of the index maps](../definitions/grh_incl_matrix.md) $`g`$ and $`h`$, respectively. Compressing $`J_T`$ along $`g`$ and using the Gram matrix identity of the hyperbolic basis $`F`$ gives $`B^*J_TB=P_h^*\mathrm{diag}(B_F^*TB_F,H_{S_b})P_h`$, where $`H_{S_b}`$ pairs the two copies of $`S_b`$ by the identity. Compressing along $`h`$ merges the identity pairings of the copies of $`[m]`$ and of $`S_b`$ into the identity pairing of the two copies of $`\mathcal Q_{b,m}`$, which is the stated matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L274-L277)

```lean
lemma HyperbolicBasis.gram_floorBasis : (F.floorBasis b)ᴴ * T.splitGram * F.floorBasis b =
  planeSumGram (hyperbolicGram _ 1) := by rw [floorBasis, gram_mul, gram_inclMatrix, gram_mul,
  gram_inclMatrix, (?_ : submatrix _ _ _ = T.fromBlocks
  0 0 (fromBlocks 0 1 1 0))] <;> simp [F.gram_eq, splitGram]
```
