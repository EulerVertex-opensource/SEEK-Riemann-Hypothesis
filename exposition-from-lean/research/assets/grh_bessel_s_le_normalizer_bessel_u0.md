---
type: lemma
title: "The Bessel subgroup normalizes the frame-fixing unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_bessel_s_le_normalizer_bessel_u, grh_frame_matrix_mul, grh_mem_bessel_s, grh_mem_bessel_u0_iff]
uses_definitions: [grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselS_le_normalizer_besselU0"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "191-195"
  statement_hash: "e5a02710a576"
  proof_hash: "98002e5091c4"
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto\bar a`$ and a chosen element $`\tau\in A`$ satisfying $`\tau+\bar\tau=1`$. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$ and $`B=R\sqcup M\sqcup R`$, where $`R=\{0,\ldots,\rho-1\}`$. Let $`T`$ be an $`M\times M`$ matrix over $`A`$. Assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ on $`B`$, with middle block $`T`$ and identity blocks pairing the two outer copies of $`R`$, is Hermitian and invertible.

In $`U(J_T)=\{g\in\mathrm{GL}_B(A):g^*J_Tg=J_T\}`$, where $`g^*`$ denotes conjugate transpose, let $`\mathsf S=Q_{\rho+1}`$ be the subgroup acting by upper unitriangular matrices on the span of the ordered frame $`(e_1,\ldots,e_\rho,z)`$, where $`e_i`$ is the basis vector at index $`i-1`$ of the first copy of $`R`$ and $`z`$ is the basis vector at the distinguished middle index. Let $`\mathsf U`$ be the subgroup of $`U(J_T)`$ that is block upper triangular with identity diagonal blocks for the levels $`i`$ on the first copy of $`R`$, $`\rho`$ on $`M`$, and $`2\rho-i`$ on the last copy. Let $`\mathsf U^0`$ consist of the elements of $`\mathsf U`$ that fix each vector of the frame. Then

```math
\mathsf S\subseteq N_{U(J_T)}(\mathsf U^0).
```

## Proof

Let $`s\in\mathsf S`$ and $`u\in\mathsf U^0`$. Then $`sus^{-1}\in\mathsf U`$ because $`\mathsf S`$ normalizes $`\mathsf U`$, and an element of $`\mathsf U`$ lies in $`\mathsf U^0`$ exactly when its frame submatrix is the identity, since the frame columns of an element of $`\mathsf U`$ vanish outside the frame rows. The span of the frame is stable under $`\mathsf S`$ and fixed pointwise by $`\mathsf U^0`$, so the frame submatrix is multiplicative on these elements, and that of $`sus^{-1}`$ is $`s_{ff}\,I\,(s_{ff})^{-1}=I`$, where $`s_{ff}`$ is the frame submatrix of $`s`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L191-L195)

```lean
/-- If the Gram matrix of the whole space is hermitian and invertible, the Bessel subgroup 𝖲 of
the unitary group normalises the subgroup 𝖴⁰ of elements of 𝖴 fixing the frame. -/
lemma besselS_le_normalizer_besselU0 : T.besselS ≤ .normalizer T.besselU0 :=
  le_normalizer_iff.2 fun s a u h ↦ by
  obtain ⟨⟨_, _, ⟨⟩⟩⟩ := mem_besselS.1 (inv_mem a), mul_inv_cancel s ▸ one_mem T.besselU0,
    besselS_le_normalizer_besselU a u
  simp_all [mem_besselU0_iff, ← mul_assoc, frameMatrix_mul_besselH, frameMatrix_mul]
```
