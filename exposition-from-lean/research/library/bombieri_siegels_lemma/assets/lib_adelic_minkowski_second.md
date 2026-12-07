---
type: theorem
title: "Minkowski's second theorem over a number field"
status: draft
source:
  kind: paper
  paper_id: bombieri_siegels_lemma
  location: "Upper bound: Theorem 3, (3.3), §III.1, p. 18 (PDF p. 9); lower bound: Theorem 6, (3.17), §III.4, p. 23 (PDF p. 14); setting (3.1)-(3.2) p. 18; Haar measure normalization §II.2, p. 16 (PDF p. 7)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field of degree $`d`$ with $`r_1`$ real and $`r_2`$ complex places and discriminant $`\Delta_K`$, and let $`N\ge1`$. For each archimedean place $`v`$ let $`S_v\subseteq K_v^N`$ be a compact convex set with nonempty interior that is symmetric ($`-S_v=S_v`$), and for complex $`v`$ balanced ($`\alpha S_v\subseteq S_v`$ for $`|\alpha|\le1`$). Put $`S=\prod_{v\mid\infty}S_v\subseteq\prod_{v\mid\infty}K_v^N\cong\mathbb R^{dN}`$, let $`\mathrm{Vol}`$ be Lebesgue measure on $`\mathbb R^{r_1N}\times\mathbb C^{r_2N}=\mathbb R^{dN}`$, and embed $`\mathcal O_K^N`$ diagonally. For $`1\le j\le N`$ let $`\lambda_j`$ be the infimum of the $`\lambda>0`$ such that $`\lambda S`$ contains $`j`$ vectors of $`\mathcal O_K^N`$ that are linearly independent over $`K`$. Then
```math
\frac{2^{dN}\pi^{r_2N}}{2^{r_2N}(N!)^{r_1}((2N)!)^{r_2}}\;\le\;(\lambda_1\lambda_2\cdots\lambda_N)^d\mathrm{Vol}(S)\;\le\;\frac{2^{dN}}{2^{r_2N}}\,|\Delta_K|^{N/2}.
```
Equivalently, with the Haar measure on $`\prod_{v\mid\infty}K_v^N`$ normalized so that $`\mathcal O_K^N`$ has covolume $`1`$, the bounds read $`2^{dN}\pi^{r_2N}|\Delta_K|^{-N/2}/\bigl((N!)^{r_1}((2N)!)^{r_2}\bigr)`$ and $`2^{dN}`$.
