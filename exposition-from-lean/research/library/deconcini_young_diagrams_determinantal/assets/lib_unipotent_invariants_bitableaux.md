---
type: theorem
title: "Basis of the unipotent invariants of the coordinate ring of matrices"
status: draft
source:
  kind: paper
  paper_id: deconcini_young_diagrams_determinantal
  location: "Theorem 3.3, part 0), §3, p. 147 (PDF p. 20); Remark after Corollary 3.5, p. 149 (PDF p. 22); Theorem 2.1, p. 141 (PDF p. 14); canonical/anticanonical tableaux, §1B, pp. 138-139 (PDF pp. 11-12)"
depends_on: [lib_standard_bitableaux_basis]
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`R`$ be a commutative ring, let $`m,n\ge1`$, and let $`X=(x_{ij})`$ be an $`m\times n`$ matrix of indeterminates over $`R`$. For $`1\le i_1<\dots< i_k\le m`$ and $`1\le j_1<\dots< j_k\le n`$ write $`[i_1\cdots i_k\,|\,j_1\cdots j_k]`$ for the corresponding $`k\times k`$ minor of $`X`$. Let $`\lambda=(\lambda_1\ge\lambda_2\ge\dots\ge\lambda_h\ge1)`$ be a partition with $`\lambda_1\le\min(m,n)`$. A tableau of shape $`\lambda`$ with entries in $`\{1,\dots,N\}`$ is an array whose $`r`$-th row is a strictly increasing sequence $`S_r`$ of $`\lambda_r`$ such entries; it is standard if its columns are weakly increasing from top to bottom. For tableaux $`S`$ (entries $`\le m`$) and $`T`$ (entries $`\le n`$) of the same shape $`\lambda`$, the bitableau is
```math
(S\,|\,T)=\prod_{r=1}^{h}\,[S_r\,|\,T_r]\in R[x_{ij}],
```
and it is standard if both $`S`$ and $`T`$ are standard. For a shape $`\lambda`$ let $`C_\lambda`$ be the canonical tableau whose $`r`$-th row is $`(1,2,\dots,\lambda_r)`$. Let $`U`$ be the generic $`n\times n`$ upper unitriangular matrix, with indeterminate entries $`u_{ij}`$ for $`i< j`$, and call $`f\in R[x_{ij}]`$ invariant under the upper unitriangular group if $`f(XU)=f(X)`$ in $`R[x_{ij},u_{ij}]`$. Then the invariant polynomials form a free $`R`$-module with basis the standard bitableaux $`(S\,|\,C_\lambda)`$, where $`\lambda`$ runs over partitions with $`\lambda_1\le\min(m,n)`$ and $`S`$ over standard tableaux of shape $`\lambda`$ with entries in $`\{1,\dots,m\}`$. The bitableau $`(S\,|\,C_\lambda)`$ is moreover an eigenvector of the diagonal torus acting by $`X\mapsto X\mathrm{diag}(a_1,\dots,a_n)`$, with eigencharacter $`\prod_{j}a_j^{\lambda'_j}`$, where $`\lambda'_j`$ is the number of rows of $`\lambda`$ of length at least $`j`$.
