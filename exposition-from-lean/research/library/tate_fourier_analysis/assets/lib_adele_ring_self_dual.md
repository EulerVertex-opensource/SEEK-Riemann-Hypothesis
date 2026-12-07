---
type: theorem
title: "Self-duality of the adele ring under the standard character"
status: draft
source:
  kind: paper
  paper_id: tate_fourier_analysis
  location: "§4.1, Theorem 4.1.1, p. 328 (scan p. 173); Lemma 4.1.5, p. 331 (scan p. 174); Theorem 4.1.4, p. 331 (scan p. 174); §4.2, first paragraph after Lemma 4.2.1, p. 332 (scan p. 175); local input §2.2, λ, Lemma 2.2.2, Theorem 2.2.1, p. 309 (scan p. 163)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field, let $`\mathbb A_K`$ be its adele ring, and embed $`K`$ diagonally in $`\mathbb A_K`$. For each place $`v`$ of $`K`$ define a character $`\psi_v`$ of the completion $`K_v`$ as follows. If $`v`$ is archimedean, $`\psi_v(x)=\exp(-2\pi i\mathrm{Tr}_{K_v/\mathbb R}x)`$. If $`v`$ lies over the prime $`p`$, $`\psi_v(x)=\exp(2\pi i\,\lambda_p(\mathrm{Tr}_{K_v/\mathbb Q_p}x))`$, where $`\lambda_p(y)\in\mathbb Z[1/p]`$ is any rational number with $`y-\lambda_p(y)\in\mathbb Z_p`$. For $`x=(x_v)_v\in\mathbb A_K`$ put
```math
\psi(x)=\prod_v\psi_v(x_v),
```
a product in which almost all factors equal $`1`$. Then:

1. $`\psi`$ is a nontrivial continuous character of $`\mathbb A_K`$ that is trivial on $`K`$.
2. The map sending $`a\in\mathbb A_K`$ to the character $`x\mapsto\psi(ax)`$ is an isomorphism of topological groups from $`\mathbb A_K`$ onto its Pontryagin dual. In particular, if $`a\in\mathbb A_K`$ and $`\psi(ax)=1`$ for every $`x\in\mathbb A_K`$, then $`a=0`$.
3. Under this isomorphism the annihilator of $`K`$ is $`K`$ itself: an adele $`a`$ satisfies $`\psi(a\xi)=1`$ for every $`\xi\in K`$ if and only if $`a\in K`$. Consequently the Pontryagin dual of the compact group $`\mathbb A_K/K`$ is identified with $`K`$.
