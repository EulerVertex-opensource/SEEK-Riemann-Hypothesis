---
type: theorem
title: "Standard basis theorem for bitableaux"
status: draft
source:
  kind: paper
  paper_id: deconcini_young_diagrams_determinantal
  location: "Theorem 2.1 (Doubilet-Rota-Stein), §2, p. 141 (PDF p. 14); definitions of tableaux, standard tableaux and double tableaux in §1B, pp. 137-138 (PDF pp. 10-11); setting at start of §2, p. 140 (PDF p. 13)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`R`$ be a commutative ring, let $`m,n\ge1`$, and let $`X=(x_{ij})`$ be an $`m\times n`$ matrix of indeterminates over $`R`$. For $`1\le i_1<\dots< i_k\le m`$ and $`1\le j_1<\dots< j_k\le n`$ write $`[i_1\cdots i_k\,|\,j_1\cdots j_k]`$ for the corresponding $`k\times k`$ minor of $`X`$. Let $`\lambda=(\lambda_1\ge\lambda_2\ge\dots\ge\lambda_h\ge1)`$ be a partition with $`\lambda_1\le\min(m,n)`$. A tableau of shape $`\lambda`$ with entries in $`\{1,\dots,N\}`$ is an array whose $`r`$-th row is a strictly increasing sequence $`S_r`$ of $`\lambda_r`$ such entries; it is standard if its columns are weakly increasing from top to bottom. For tableaux $`S`$ (entries $`\le m`$) and $`T`$ (entries $`\le n`$) of the same shape $`\lambda`$, the bitableau is
```math
(S\,|\,T)=\prod_{r=1}^{h}\,[S_r\,|\,T_r]\in R[x_{ij}],
```
and it is standard if both $`S`$ and $`T`$ are standard. Then the standard bitableaux, over all shapes $`\lambda`$ with $`\lambda_1\le\min(m,n)`$ (including the empty shape, giving $`1`$), form a basis of $`R[x_{ij}]`$ as a free $`R`$-module. In particular they are linearly independent over $`R`$.
