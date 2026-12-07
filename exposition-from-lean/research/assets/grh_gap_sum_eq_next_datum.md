---
type: lemma
title: "The square law transfers a sum to the normalized extension"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_square_law, grh_swap_first_two_2, grh_next_datum, grh_is_partner]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "SquareLaw.sum_eq_nextDatum"
  module: "New.Exchange.SquareLawFourier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/SquareLawFourier.lean"
  lines: "111-127"
---

## Statement

Let $`R`$ be a finite commutative ring and let $`a,b,n`$ be finite index sets. Let $`\chi`$ be a multiplicative character of $`R`$, let $`c\in\mathbb C`$, and let $`L\colon\mathrm{Mat}_{n\sqcup b,\;n\sqcup(a\sqcup b)}(R)\to\mathbb C`$ and $`L'\colon\mathrm{Mat}_{n\sqcup(a\sqcup b),\;a}(R)\to\mathbb C`$ satisfy the [square law](../definitions/grh_square_law.md) with constant $`c`$ for $`\chi`$ and the [exchange bijection](../definitions/grh_swap_first_two_2.md) $`\sigma\colon a\sqcup(n\sqcup b)\cong n\sqcup(a\sqcup b)`$. Write $`\iota_a\in\mathrm{Mat}_{a\sqcup b,\,a}(R)`$ and $`\iota_n\in\mathrm{Mat}_{n\sqcup b,\,n}(R)`$ for the inclusion matrices of the left summands. Then for every $`p\colon\mathrm{Mat}_{n,a}(R)\to\mathbb C`$, with $`\mathrm{ext}(p)`$ the [normalized extension](../definitions/grh_next_datum.md),

```math
|\mathrm{GL}_a(R)|\sum_{y\in\mathrm{Mat}_{n,a}(R)}p(y)\,L'\!\begin{pmatrix}y\\ \iota_a\end{pmatrix}
=c\,|\mathrm{GL}_{n\sqcup b}(R)|\sum_{x\in\mathrm{Mat}_{n\sqcup b,\,a\sqcup b}(R)}\mathrm{ext}(p)(x)\,L\bigl(\iota_n\;\;x\bigr),
```

where $`\begin{pmatrix}y\\ \iota_a\end{pmatrix}`$ stacks the rows of $`y`$ above those of $`\iota_a`$ and $`(\iota_n\;\;x)`$ places the columns of $`\iota_n`$ before those of $`x`$.

## Proof

Put $`N=n\sqcup(a\sqcup b)`$. In the [square law](../definitions/grh_square_law.md) the matrices $`L`$ act on $`\mathrm{Mat}_{(n\sqcup b)\times N}(R)`$ and $`L'`$ on $`\mathrm{Mat}_{N\times a}(R)`$, and the [exchange bijection](../definitions/grh_swap_first_two_2.md) $`\sigma`$ identifies $`N`$ with $`a\sqcup(n\sqcup b)`$. Through $`\sigma`$ we write a matrix with rows or columns indexed by $`N`$ in blocks for $`a\sqcup(n\sqcup b)`$; for $`k\in\mathrm{GL}_N(R)`$ write $`k=\begin{pmatrix}A&B\\C&D\end{pmatrix}`$ and $`k^{-1}=\begin{pmatrix}A'&B'\\C'&D'\end{pmatrix}`$ in these blocks. Then, in the notation of the [partner condition](../definitions/grh_is_partner.md), $`Y_k=\binom{A}{C}`$ and $`X_k=(C'\ \ D')`$.

**Claim.** Fix $`x\in\mathrm{Mat}_{n,a}(R)`$ and $`s\in\mathrm{Mat}_{n,b}(R)`$. Then

```math
|\mathrm{GL}_a(R)|\,L'\!\begin{pmatrix}-x\\ \iota_a\end{pmatrix}=c\,|\mathrm{GL}_{n\sqcup b}(R)|\,L\begin{pmatrix}1_n&x&s\\0&0&1_b\end{pmatrix},
```

where the matrix on the right has rows $`n\sqcup b`$ and columns $`n\sqcup(a\sqcup b)`$.

*Proof.* Let $`w=\binom{x}{0}\in\mathrm{Mat}_{n\sqcup b,\,a}(R)`$. In the block notation above, define $`\Phi`$ on $`\mathrm{Mat}_{(n\sqcup b)\times N}(R)`$ by $`\Phi(X_1\ X_2)=\chi(\det X_2)^{-1}`$ if $`X_2`$ is invertible and $`X_1=X_2w`$, and $`\Phi=0`$ otherwise; and define $`\Psi`$ on $`\mathrm{Mat}_{N\times a}(R)`$ by $`\Psi\binom{Y_1}{Y_2}=\chi(\det Y_1)^{-1}`$ if $`Y_1`$ is invertible and $`Y_2=-wY_1`$, and $`\Psi=0`$ otherwise. These are partners for $`(R,\sigma,\chi)`$. Indeed, if $`\Phi(X_1\ X_2)\ne0`$ then $`(X_1\ X_2)=X_k`$ for $`k^{-1}=\begin{pmatrix}1&0\\X_2w&X_2\end{pmatrix}`$, and if $`\Psi\binom{Y_1}{Y_2}\ne0`$ then $`\binom{Y_1}{Y_2}=Y_k`$ for $`k=\begin{pmatrix}Y_1&0\\-wY_1&1\end{pmatrix}`$. For a general $`k`$, Jacobi's identity for complementary minors gives $`\det D'=\det A/\det k`$, so $`D'`$ is invertible exactly when $`A`$ is; in that case $`C'A+D'C=0`$ (from $`k^{-1}k=1`$) gives $`D'^{-1}C'=-CA^{-1}`$, so $`C'=D'w`$ exactly when $`C=-wA`$, and $`\chi(\det D')^{-1}=\chi(\det k)\,\chi(\det A)^{-1}`$. Hence $`\Phi(X_k)=\chi(\det k)\Psi(Y_k)`$ in all cases.

The square law gives $`\sum_Y\Psi(Y)L'(Y)=c\sum_X\Phi(X)L(X)`$. The matrices with $`\Phi(X)\ne0`$ are $`X=gX_0`$ with $`g\in\mathrm{GL}_{n\sqcup b}(R)`$ and $`X_0=(w\ \ 1)`$, each obtained once, and $`L(gX_0)=\chi(\det g)L(X_0)`$ by the left transformation law; so the right side is $`c\,|\mathrm{GL}_{n\sqcup b}(R)|\,L(X_0)`$. Likewise the $`Y`$ with $`\Psi(Y)\ne0`$ are $`Y=Y_0h`$ with $`h\in\mathrm{GL}_a(R)`$ and $`Y_0=\binom{1}{-w}`$, and the right transformation law gives $`|\mathrm{GL}_a(R)|\,L'(Y_0)`$ for the left side. Returning to the order $`n\sqcup(a\sqcup b)`$ of $`N`$, $`Y_0`$ is the matrix $`\binom{-x}{\iota_a}`$ and $`X_0=\begin{pmatrix}1_n&x&0\\0&0&1_b\end{pmatrix}`$. Finally $`\begin{pmatrix}1_n&x&s\\0&0&1_b\end{pmatrix}=\begin{pmatrix}1_n&s\\0&1_b\end{pmatrix}X_0`$, and the left transformation law with this matrix of determinant $`1`$ shows that $`L`$ takes the same value at both matrices.

Now we prove the identity. On the right, $`\mathrm{ext}(p)(z)`$ vanishes unless $`z=\begin{pmatrix}z_{11}&s\\0&1_b\end{pmatrix}`$, and for such $`z`$ the matrix $`(\iota_n\ \ z)`$ is the matrix of the Claim with $`x=z_{11}`$. By the [definition of the normalized extension](../definitions/grh_next_datum.md) and the Claim,

```math
c\,|\mathrm{GL}_{n\sqcup b}(R)|\sum_z\mathrm{ext}(p)(z)L(\iota_n\ z)=\sum_{x\in\mathrm{Mat}_{n,a}(R)}\ \sum_{s\in\mathrm{Mat}_{n,b}(R)}\frac{p(-x)}{|\mathrm{Mat}_{n,b}(R)|}\,|\mathrm{GL}_a(R)|\,L'\!\begin{pmatrix}-x\\ \iota_a\end{pmatrix}.
```

The inner sum has $`|\mathrm{Mat}_{n,b}(R)|`$ equal terms, and the substitution $`y=-x`$ turns the result into $`|\mathrm{GL}_a(R)|\sum_yp(y)L'\binom{y}{\iota_a}`$.

## Formalization

```lean
lemma SquareLaw.sum_eq_nextDatum {χ c L L'} (h : SquareLaw χ (@swapFirstTwo a b n) c L L') p :
  card (GL a R) * ∑ y, p y * L' (fromRows y (inclMatrix R .inl)) = c * card (GL (n ⊕ b) R) * ∑ x,
  nextDatum p x * L (fromCols (inclMatrix R .inl) x) :=
```
