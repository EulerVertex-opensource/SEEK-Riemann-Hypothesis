---
type: theorem
title: "Poisson summation formula for the adele ring"
status: draft
source:
  kind: paper
  paper_id: tate_fourier_analysis
  location: "§4.2, Lemma 4.2.4 (Poisson Formula), p. 333 (scan p. 175); translated form from Lemmas 4.2.2 and 4.2.3, p. 332 (scan p. 175); Fourier transform Theorem 4.1.2, p. 328 (scan p. 173)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with adele ring $`\mathbb A_K`$, with $`K`$ embedded diagonally. Let $`\psi=\prod_v\psi_v`$ be the standard character of $`\mathbb A_K`$: $`\psi_v(x)=\exp(-2\pi i\mathrm{Tr}_{K_v/\mathbb R}x)`$ at archimedean places, and $`\psi_v(x)=\exp(2\pi i\,\lambda_p(\mathrm{Tr}_{K_v/\mathbb Q_p}x))`$ at a place over the prime $`p`$, where $`\lambda_p(y)\in\mathbb Z[1/p]`$ satisfies $`y-\lambda_p(y)\in\mathbb Z_p`$. Let $`\mu`$ be the self-dual Haar measure on $`\mathbb A_K`$: the product of Lebesgue measure $`dx`$ at real places, twice Lebesgue measure $`2\,dx\,dy`$ at complex places, and at each finite place $`\mathfrak p`$ the Haar measure giving the local integers $`\mathcal O_{\mathfrak p}`$ volume $`\mathfrak N(\mathfrak D_{\mathfrak p})^{-1/2}`$, where $`\mathfrak D_{\mathfrak p}`$ is the local different and $`\mathfrak N`$ is the absolute ideal norm. For an integrable function $`f`$ on $`\mathbb A_K`$ write
```math
\widehat f(y)=\int_{\mathbb A_K}f(x)\,\psi(xy)\,d\mu(x).
```
Let $`f\colon\mathbb A_K\to\mathbb C`$ be continuous and $`\mu`$-integrable. Assume that the series $`\sum_{\xi\in K}f(x+\xi)`$ converges absolutely and uniformly in $`x\in\mathbb A_K`$, and that $`\sum_{\xi\in K}|\widehat f(\xi)|<\infty`$. Then
```math
\sum_{\xi\in K}f(\xi)=\sum_{\xi\in K}\widehat f(\xi).
```
Applied to the translates $`f(\,\cdot\,+x)`$, this gives $`\sum_{\xi\in K}f(x+\xi)=\sum_{\xi\in K}\widehat f(\xi)\,\psi(-\xi x)`$ for every $`x\in\mathbb A_K`$.
