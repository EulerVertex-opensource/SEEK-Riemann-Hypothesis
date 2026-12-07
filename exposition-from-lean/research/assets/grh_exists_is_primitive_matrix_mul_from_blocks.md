---
type: lemma
title: "Making a left-invertible matrix primitive by an upper block triangular change of columns"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_is_primitive_matrix_mul]
uses_definitions: [grh_is_adelic, grh_is_valuation_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isPrimitiveMatrix_mul_fromBlocks"
  module: "Lib.General.Algebra.LatticeComplement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/LatticeComplement.lean"
  lines: "60-64"
  statement_hash: "b0bf59f3655f"
  proof_hash: "29b3a81aa065"
---

## Statement

Let $`A`$ be a commutative ring with an involution and a topology, and let $`R\subseteq A`$ be a subring such that $`R\subseteq A`$ [is adelic](../definitions/grh_is_adelic.md). Let $`\pi`$, $`\sigma`$, and $`\tau`$ be finite index sets, and write $`S=\sigma\sqcup\tau`$. For every $`m\in A^{\pi\times S}`$, if there is a matrix $`L\in A^{S\times\pi}`$ with $`Lm=I_S`$, then there exist $`a\in\mathrm{GL}_{\sigma}(A)`$, $`e\in\mathrm{GL}_{\tau}(A)`$, and $`z\in A^{\sigma\times\tau}`$ such that

```math
X=m\begin{pmatrix}a&z\\0&e\end{pmatrix}
```

has all its entries in $`R`$ and admits a left inverse $`K\in R^{S\times\pi}`$ with $`KX=I_S`$. Here $`\mathrm{GL}_{\sigma}(A)`$ and $`\mathrm{GL}_{\tau}(A)`$ are the groups of invertible square matrices over $`A`$ indexed by $`\sigma`$ and $`\tau`$, respectively.

## Proof

Suppose $`Lm=I_S`$ for some $`L\in A^{S\times\pi}`$. Define a weight $`w\colon S\to\mathbb N`$ by assigning weight $`0`$ to the $`\sigma`$ summand and weight $`1`$ to the $`\tau`$ summand. Since $`R\subseteq A`$ is adelic, $`R\subseteq A`$ [is a valuation pair](../definitions/grh_is_valuation_pair.md). Apply the [primitivity theorem for valuation pairs](grh_gap_exists_is_primitive_matrix_mul.md) to $`m`$, its left-invertibility hypothesis, and $`w`$. It gives an invertible matrix $`b\in\mathrm{GL}_S(A)`$ such that $`b`$ is block upper triangular with respect to $`w`$ and $`mb`$ is primitive relative to $`R`$.

For each row in the $`\tau`$ summand and each column in the $`\sigma`$ summand, the column weight is $`0`$ and the row weight is $`1`$. Since the column weight is strictly smaller than the row weight, block triangularity forces that entry of $`b`$ to vanish. Thus the lower-left block is zero. Writing $`a_0`$, $`z`$, and $`e_0`$ for the upper-left, upper-right, and lower-right blocks, respectively, the block decomposition of $`b`$ gives

```math
b=\begin{pmatrix}a_0&z\\0&e_0\end{pmatrix}.
```

This block matrix is a unit because $`b`$ is invertible. By the forward implication of invertibility of a block upper triangular matrix, both $`a_0`$ and $`e_0`$ are units in their respective square matrix rings. Take $`a\in\mathrm{GL}_{\sigma}(A)`$ and $`e\in\mathrm{GL}_{\tau}(A)`$ to be the corresponding units, whose underlying matrices are $`a_0`$ and $`e_0`$. The resulting product $`X`$ is exactly $`mb`$. By the definitions of primitive matrices and of matrices with entries in a subring, the statement that $`mb`$ is primitive relative to $`R`$ means that all its entries lie in $`R`$ and that it has a left inverse with all entries in $`R`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/LatticeComplement.lean#L60-L64)

```lean
lemma exists_isPrimitiveMatrix_mul_fromBlocks (m : Matrix π (σ ⊕ τ) A) : HasLeftInv m → ∃ᵉ
  (a : GL σ A) (e : GL τ A) (z), IsPrimitiveMatrix R (m * fromBlocks a.1 z 0 e.1) :=
  (have ⟨b, _, h⟩ := ad.isValuationPair.exists_isPrimitiveMatrix_mul · (0 ⊕ᵥ 1)
  have e := (by aesop : toBlocks₂₁ _ = 0) ▸ b.1.fromBlocks_toBlocks
  (isUnit_fromBlocks_zero₂₁'.1 ⟨b, e.symm⟩).elim (⟨·.unit, ·.unit, _, e ▸ h⟩))
```
