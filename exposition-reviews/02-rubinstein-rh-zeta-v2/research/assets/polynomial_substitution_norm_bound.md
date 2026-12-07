---
type: lemma
title: "Norm of a substitution on polynomials with column degrees (the polynomial bound on the sphere)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'Where the bound for the polynomial comes from', (III.42)–(III.44), pp. 73–74"
tags: [part-iii, size, gaussian-norms]
---

# Norm of a substitution on polynomials with column degrees (the polynomial bound on the sphere)

For integers $\nu_1\ge\dots\ge\nu_r\ge0$ let $W_\nu$ be the polynomials $f(X)$ on complex $r\times r$ matrices of degree $\nu_i$ in column $i$ and unchanged when a multiple of an earlier column is added to a later column, with $\|f\|_G^2=\pi^{-r^2}\int|f(X)|^2e^{-\sum|X_{ij}|^2}dX$. If $A$ is $r\times b$ ($b\ge r$) with singular values $s_1\ge\dots\ge s_r\ge0$, then for a $b\times r$ variable matrix $Y$

$$
\|f(AY)\|_G\le\Big(\prod_{i=1}^rs_i^{\nu_i}\Big)\|f\|_G,\qquad\sum_is_i^2=\sum_{i,j}|A_{ij}|^2 .
$$

## Proof

Transcribed from the source (the passage that gives the argument):

**Where the bound for the polynomial comes from.** The numbers $s_i$ are the singular values of the matrix of variables. The integers $\nu_i$ are its prescribed column degrees. We prove the estimate directly from the two properties defining the polynomials. Let $\nu_1\ge\cdots\ge\nu_r\ge0$ be integers. Write $W_\nu$ for the polynomials $f(X)$ on complex $r$ by $r$ matrices which have degree $\nu_i$ in column $i$ (every monomial has that degree) and are unchanged when a multiple of an earlier column is added to a later column. Use the squared Gaussian norm
$$
\|f\|_G^2=\pi^{-r^2}\int |f(X)|^2 e^{-\sum_{i,j}|X_{ij}|^2}\,dX . \tag{III.42}
$$
 Here and below integration on a space of complex matrices uses ordinary Lebesgue measure on the real and imaginary parts of its entries. The same definition, with one factor $\pi^{-1}$ per entry, applies to rectangular matrices. If $A$ is $r$ by $b$, with $b\ge r$, let $s_1\ge\cdots\ge s_r\ge0$ be its singular values. For a $b$ by $r$ variable matrix $Y$ we claim that
 $$
 \|f(AY)\|_G\le\Big(\prod_{i=1}^r s_i^{\nu_i}\Big)\|f\|_G,
 \qquad \sum_i s_i^2=\sum_{i,j}|A_{ij}|^2 . \tag{III.43}
 $$
  Factors of exponent zero are taken as one.

First consider a monomial occurring in $f$, and let $d_i$ be its degree in row $i$. Then
$$
\sum_{i\le k}d_i\le\sum_{i\le k}\nu_i\quad(1\le k<r),\qquad
\sum_i d_i=\sum_i\nu_i . \tag{III.44}
$$
 To see this, multiply the first $k$ rows of $X$ by an indeterminate $t$. On the dense set where the upper left $k$ by $k$ minor is invertible, subtract combinations of the first $k$ columns from each later column to make its first $k$ entries zero. These operations commute with the row scaling and preserve $f$. Now $t$ occurs only in the first $k$ columns, so the resulting polynomial in $t$ has degree at most $\sum_{i\le k}\nu_i$. This holds for all $X$ by polynomial identity. Equality for $k=r$ is total homogeneity.

Row substitutions by unitary matrices preserve both the Gaussian norm and the two defining properties of $W_\nu$. Hence the singular value decomposition of $A$ reduces the claim to diagonal row scaling by the $s_i$, with the unused rows of $Y$ integrated out. For positive $s_i$, partial summation of the degree inequalities against the decreasing numbers $\log s_i$ gives $\sum_i d_i\log s_i\le\sum_i\nu_i\log s_i$. Thus the multiplier of every monomial is at most $\prod_i s_i^{\nu_i}$. Distinct monomials are orthogonal in the Gaussian norm by coordinate rotations. This proves the claim. Zero singular values follow by continuity, and the sum of their squares is the trace of $AA^*$.
