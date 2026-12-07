---
type: definition
title: "A size structure for a split Gram matrix"
status: draft
depends_on: [grh_shape_r, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "15-22"
  statement_hash: "155f721e3dc7"
  proof_hash: "bbc73cfde0ca"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto x^\star`$. Fix a shape $`\mathfrak{s}`$ consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Let $`M=\kappa\sqcup\{\ast\}`$, $`L=\{0,\ldots,\varrho-1\}`$, and $`I=L\sqcup(M\sqcup L)`$, and let $`r=|I|`$ be the [rank](grh_shape_r.md) of the shape. Fix any matrix $`T\in A^{M\times M}`$. Its [split Gram matrix](grh_split_gram.md) $`J_T`$ on $`I`$ is

```math
J_T=\begin{pmatrix}
0&0&\mathbf{1}_L\\
0&T&0\\
\mathbf{1}_L&0&0
\end{pmatrix},
```

where $`\mathbf{1}_L`$ is the identity block pairing the two copies of $`L`$. Write $`J_T^{-1}`$ for the matrix inverse of $`J_T`$, with the convention that it is $`0`$ when $`J_T`$ is not invertible.

A size $`S`$ for $`T`$ consists of a family $`(B_i)_{i\in\mathbb N}`$ of subsets of $`A`$, and it is required that the following properties hold.

- For all $`i,j\in\mathbb N`$ and $`x,y\in A`$, if $`x\in B_i`$ and $`y\in B_j`$, then $`xy\in B_{i+j}`$.
- For every $`i\in\mathbb N`$, every finite set $`N`$, and every function $`f\colon N\to A`$, if $`|N|\le r+1`$ and $`f(a)\in B_i`$ for every $`a\in N`$, then $`\sum_{a\in N} f(a)\in B_{i+1}`$. This includes the empty set, whose sum is $`0`$.
- For every $`i\in\mathbb N`$ and $`x\in A`$, both equivalences $`-x\in B_i\iff x\in B_i`$ and $`x^\star\in B_i\iff x\in B_i`$ hold.
- For every $`i\in\mathbb N`$, both $`0`$ and $`1`$ belong to $`B_i`$.
- For every $`u,v\in I`$, the entry $`(J_T)_{uv}`$ belongs to $`B_1`$, and for every $`u,v\in I`$, the entry $`(J_T^{-1})_{uv}`$ belongs to $`B_1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L15-L22)

```lean
/-- A size: sets B_i ∋ 0, 1 of A, stable under − and involution, B_iB_j ⊂ B_{i+j}, sums of ≤
rank+1 terms of B_i in B_{i+1}, Gram matrix and inverse in B₁. -/
structure Size where
  ofSize : ℕ → Set A
  mul_mem_ofSize {i j x y} : x ∈ ofSize i → y ∈ ofSize j → x * y ∈ ofSize (i + j)
  sum_mem_ofSize {i} {n : Type} [Fintype n] {f : n → A} :
    card n ≤ 𝔰.r + 1 → (∀ a, f a ∈ ofSize i) → ∑ a, f a ∈ ofSize (i + 1)
  neg_star_mem_ofSize {i x} : (-x ∈ ofSize i ↔ x ∈ ofSize i) ∧ (star x ∈ ofSize i ↔ x ∈ ofSize i)
  zero_one_mem_ofSize i : 0 ∈ ofSize i ∧ 1 ∈ ofSize i
  gram_mem_ofSize : (∀ i j, T.splitGram i j ∈ ofSize 1) ∧ ∀ i j, T.splitGram⁻¹ i j ∈ ofSize 1
```
