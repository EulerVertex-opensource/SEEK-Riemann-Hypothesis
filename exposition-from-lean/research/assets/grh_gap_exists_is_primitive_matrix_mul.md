---
type: lemma
title: "Making a left-invertible matrix primitive by a block triangular change of basis"
status: draft
source:
  kind: note
depends_on: [grh_gap_hermite]
uses_definitions: [grh_is_valuation_pair]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsValuationPair.exists_isPrimitiveMatrix_mul"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "74-80"
---

## Statement

Let $`A`$ be a commutative ring and $`R\subseteq A`$ a subring such that $`R\subseteq A`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md). Let $`n`$ and $`k`$ be finite index sets, let $`X\in\mathrm{Mat}_{n\times k}(A)`$ have a left inverse over $`A`$, and let $`\mathrm{wt}\colon k\to\mathbb N`$ (by default $`\mathrm{wt}=0`$). Then there is $`b\in\mathrm{GL}_k(A)`$ that is block upper triangular for $`\mathrm{wt}`$, that is, $`b_{ij}=0`$ whenever $`\mathrm{wt}(j)<\mathrm{wt}(i)`$, such that $`Xb`$ is primitive relative to $`R`$: its entries lie in $`R`$ and it has a left inverse with entries in $`R`$.

## Proof

Let $`L\in\mathrm{Mat}_{k\times n}(A)`$ with $`LX=I_k`$. Put $`n'=n\sqcup k`$, let $`\iota\colon k\to n'`$ be the inclusion of the second summand, and let $`y\in\mathrm{Mat}_{n'\times k}(A)`$ be $`X`$ on the rows $`n`$ and $`0`$ on the rows $`k`$. Padding with zero rows ensures that the injection $`\iota`$ exists. By [the Hermite normal form over a valuation pair](grh_gap_hermite.md), there are $`U\in\mathrm{GL}_{n'}(R)`$ and $`D\in\mathrm{Mat}_{k\times k}(A)`$, block triangular for $`\mathrm{wt}`$, with $`y=U_\iota D`$ and $`(U^{-1})^\iota y=D`$.

Let $`P`$ be the $`n\times k`$ block of $`U`$ on the rows $`n`$ and the columns $`\iota(k)`$, and let $`Q`$ be the $`k\times n`$ block of $`U^{-1}`$ on the rows $`\iota(k)`$ and the columns $`n`$. Both have entries in $`R`$, since $`U\in\mathrm{GL}_{n'}(R)`$. Reading the rows $`n`$ of $`y=U_\iota D`$ gives $`X=PD`$. Since the rows $`k`$ of $`y`$ vanish, $`(U^{-1})^\iota y=D`$ reads $`QX=D`$. From $`(LP)D=LX=I_k`$ and commutativity of $`A`$, the square matrix $`D`$ is invertible. Put $`b=D^{-1}\in\mathrm{GL}_k(A)`$. It is block upper triangular for $`\mathrm{wt}`$, as the inverse of such a matrix. Then $`Xb=P`$ has entries in $`R`$, and $`Q(Xb)=Db=I_k`$ with $`Q`$ having entries in $`R`$. So $`Xb`$ is primitive relative to $`R`$.

## Formalization

```lean
lemma IsValuationPair.exists_isPrimitiveMatrix_mul {X : Matrix n k A} (h : HasLeftInv X) (wt :
  k → ℕ := 0) : ∃ b : GL k A, b.1.BlockTriangular wt ∧ IsPrimitiveMatrix R (X * b.1) :=
```
