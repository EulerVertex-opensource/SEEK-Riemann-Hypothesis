---
type: lemma
title: "Frame image of a product of unitary matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameImage_mul"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "187-187"
  statement_hash: "8c0555033959"
  proof_hash: "339704b2a88d"
---

## Statement

Let $`R`$ be a commutative ring with involution. Fix a shape $`\mathfrak{s}=(\rho,\kappa,k_0)`$, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$. Let $`T`$ be any $`M\times M`$ matrix over $`R`$. Let $`J`$ be the block matrix on $`I`$ with middle block $`T`$, identity blocks pairing the first and last summands in both directions, and all other blocks zero. Write $`U(J)=\{g\in\mathrm{GL}_I(R):g^*Jg=J\}`$, where $`g^*`$ is the conjugate transpose. Let $`f\colon\{0,\ldots,\rho\}\to I`$ select the first summand in order and then $`z`$. For an $`I\times I`$ matrix $`A`$, define its [frame image](../definitions/grh_frame_image.md) by $`A[\ast,f]_{ij}=A_{i,f(j)}`$. For every $`s,s'\in U(J)`$, writing $`A_s`$ for the underlying matrix of $`s`$, one has
```math
A_{ss'}[\ast,f]=A_s\,A_{s'}[\ast,f].
```

## Proof

Multiplication in $`U(J)`$ is inherited from the general linear group, so the underlying matrix of $`ss'`$ is $`A_sA_{s'}`$. For every $`i\in I`$ and $`j\in\{0,\ldots,\rho\}`$, the definition of the frame image and the entry formula for matrix multiplication give
```math
\begin{aligned}
A_{ss'}[\ast,f]_{ij}
&=(A_sA_{s'})_{i,f(j)}\\
&=\sum_{k\in I}(A_s)_{ik}(A_{s'})_{k,f(j)}\\
&=\sum_{k\in I}(A_s)_{ik}A_{s'}[\ast,f]_{kj}\\
&=\bigl(A_s\,A_{s'}[\ast,f]\bigr)_{ij}.
\end{aligned}
```
The matrices therefore agree entrywise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L187-L187)

```lean
lemma frameImage_mul : frameImage (s * s') = s.1.1 * frameImage s'.1.1 := rfl
```
