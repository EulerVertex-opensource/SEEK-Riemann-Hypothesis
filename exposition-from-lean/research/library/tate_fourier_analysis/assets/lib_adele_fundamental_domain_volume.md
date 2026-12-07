---
type: theorem
title: "Fundamental domain and volume of the adele quotient"
status: draft
source:
  kind: textbook
  paper_id: tate_fourier_analysis
  location: "J. T. Tate, §4.1 (Additive Theory): Lemma 4.1.3, p. 329 (scan p. 173); Lemma 4.1.4, Definition 4.1.2, and Theorem 4.1.3, p. 330 (scan p. 174); proof of Theorem 4.1.3, pp. 330–331, and Corollary 4.1.1, p. 331 (scan p. 174)."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field of degree $`n`$ with discriminant $`d_K`$ and ring of integers $`\mathcal O_K`$, let $`\mathbb A_K`$ be its adele ring, and let $`K`$ be embedded diagonally in $`\mathbb A_K`$. Then $`K`$ is a discrete subgroup of $`\mathbb A_K`$ and $`\mathbb A_K/K`$ is compact. More precisely, let $`K_\infty=\prod_{v\mid\infty}K_v\cong K\otimes_{\mathbb Q}\mathbb R`$, let $`D_\infty\subseteq K_\infty`$ be a fundamental parallelotope for the lattice $`\mathcal O_K\subseteq K_\infty`$, and put

```math
D=D_\infty\times\prod_{\mathfrak p\nmid\infty}\mathcal O_{\mathfrak p}.
```

Then every adele $`x`$ can be written uniquely as $`x=a+y`$ with $`a\in K`$ and $`y\in D`$.

Let $`\mu`$ be the self-dual Haar measure on $`\mathbb A_K`$ for the standard character: the product of Lebesgue measure $`dx`$ at real places, $`2\,dx\,dy`$ at complex places, and at each finite place $`\mathfrak p`$ the Haar measure on $`K_{\mathfrak p}`$ giving $`\mathcal O_{\mathfrak p}`$ volume $`\mathfrak N(\mathfrak D_{\mathfrak p})^{-1/2}`$, where $`\mathfrak D_{\mathfrak p}`$ is the local different and $`\mathfrak N`$ is the absolute ideal norm. Then

```math
\mu(D)=1,
```

that is, $`\mathbb A_K/K`$ has volume $`1`$ for the self-dual measure.
