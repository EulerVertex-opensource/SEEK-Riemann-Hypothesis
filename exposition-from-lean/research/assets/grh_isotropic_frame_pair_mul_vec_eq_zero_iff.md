---
type: lemma
title: "Kernel criterion for the isotropic frame pair"
status: draft
source:
  kind: note
depends_on: [grh_split_gram_mul_vec, grh_bessel_frame_cast_succ]
uses_definitions: [grh_isotropic_frame_pair, grh_split_gram, grh_e_star, grh_frame_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isotropicFramePair_mulVec_eq_zero_iff"
  module: "New.Filling.StableCells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StableCells.lean"
  lines: "21-24"
  statement_hash: "d0f6c5152acb"
  proof_hash: "587daee69f80"
---

## Statement

Let $`F`$ be a commutative ring with involution. Let $`\mathfrak{s}`$ be a shape consisting of $`\rho\in\mathbb{N}`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Put $`A=\{0,\ldots,\rho-1\}`$, $`M=\kappa\sqcup\{z\}`$, and $`B=A\sqcup(M\sqcup A)`$, where $`A`$ is empty if $`\rho=0`$. Write $`e_a`$ for the coordinate vector at index $`a`$ in the first copy of $`A`$, and $`e_a^*`$ for the corresponding index in the last copy. For any $`M\times M`$ matrix $`T`$ over $`F`$, let $`J=J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md)
```math
J=\begin{pmatrix}0&0&I_A\\0&T&0\\I_A&0&0\end{pmatrix}.
```
Let $`\gamma`$ be an invertible $`B\times B`$ matrix satisfying $`\gamma^H J\gamma=J`$, where $`H`$ denotes conjugate transpose. Let $`P=(f_X\mid\gamma f_X)`$ be the [isotropic frame pair](../definitions/grh_isotropic_frame_pair.md), the matrix with columns indexed by $`A\sqcup A`$, given by $`e_a`$ on the first copy and $`\gamma e_a`$ on the second. For every $`t\in F^B`$,
```math
t\in\ker(P^H J)\quad\Longleftrightarrow\quad
\bigl(\forall a\in A,\ t_{e_a^*}=0\bigr)
\ \land\ 
\bigl(\forall a\in A,\ (\gamma^{-1}t)_{e_a^*}=0\bigr).
```

## Proof

By definition, $`(f_X\mid\gamma f_X)`$ selects the columns $`0,\ldots,\rho-1`$ in each half of the [frame pair](../definitions/grh_frame_pair.md) $`(f\mid\gamma f)`$. By [the restriction of the Bessel frame to the first](grh_bessel_frame_cast_succ.md) $`\rho`$ positions, the frame index at position $`a<\rho`$ is the index of $`e_a`$. The first half of $`(f\mid\gamma f)`$ selects these columns from the identity matrix, and the second half selects them from $`\gamma`$. Thus $`(f_X\mid\gamma f_X)`$ has columns $`e_a`$ and $`\gamma e_a`$ as described.

Multiplying $`\gamma^H J\gamma=J`$ on the right by $`\gamma^{-1}`$ gives $`\gamma^H J=J\gamma^{-1}`$, as in the intertwining identity for the form matrix. For any $`v\in F^B`$, the coordinate $`e_a^H Jv`$ is the $`a`$-th coordinate in the first block of $`Jv`$. The first block row of $`J`$ selects the last block of $`v`$, so $`e_a^H Jv=v_{e_a^*}`$, as in [the action of the split Gram matrix on a vector](grh_split_gram_mul_vec.md). Consequently the first-copy coordinate of $`P^H Jt`$ at $`a`$ is $`t_{e_a^*}`$. The second-copy coordinate at $`a`$ is
```math
(\gamma e_a)^H Jt=e_a^H\gamma^H Jt=e_a^H J(\gamma^{-1}t)=(\gamma^{-1}t)_{e_a^*}.
```
A vector indexed by $`A\sqcup A`$ is zero exactly when every coordinate in both copies is zero. This gives the equivalence, including when both copies are empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StableCells.lean#L21-L24)

```lean
@[simp ↓] lemma isotropicFramePair_mulVec_eq_zero_iff {t} :
  t ∈ ((isotropicFramePair γ)ᴴ * T.splitGram).mulVecLin.ker ↔ (∀ a, t (eStar a) = 0) ∧
  ∀ a, (γ⁻¹.1.1 *ᵥ t) (eStar a) = 0 := have := congr($(U.form_mul_inv_eq γ) *ᵥ t); by
  simp_all [← mulVec_mulVec, splitGram_mulVec, mulVec_apply_eq_sum, funext_iff]
```
