---
type: theorem
title: "Annihilator of the local integers under the standard local character"
status: draft
source:
  kind: paper
  paper_id: tate_fourier_analysis
  location: "§2.2, Lemma 2.2.3 and its proof, pp. 309-310 (scan pp. 163-164); λ and Λ defined p. 309 (scan p. 163)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`K`$ be a finite extension of $`\mathbb Q_p`$ with ring of integers $`\mathcal O`$, and let $`\mathfrak D`$ be the different of $`K/\mathbb Q_p`$, so that its inverse is
```math
\mathfrak D^{-1}=\{x\in K:\ \mathrm{Tr}_{K/\mathbb Q_p}(x\mathcal O)\subseteq\mathbb Z_p\}.
```
For $`y\in\mathbb Q_p`$ let $`\lambda(y)\in\mathbb Z[1/p]`$ be a rational number with $`y-\lambda(y)\in\mathbb Z_p`$; it is well defined modulo $`\mathbb Z`$. The standard local character is the continuous character $`\psi_K\colon K\to\mathbb C^\times`$,
```math
\psi_K(x)=\exp\bigl(2\pi i\,\lambda(\mathrm{Tr}_{K/\mathbb Q_p}x)\bigr).
```
Then for every $`\eta\in K`$,
```math
\bigl(\psi_K(\eta\xi)=1\ \text{for all }\xi\in\mathcal O\bigr)\quad\Longleftrightarrow\quad\eta\in\mathfrak D^{-1}.
```
The same holds with $`\psi_K`$ replaced by its inverse $`x\mapsto\psi_K(-x)`$.
