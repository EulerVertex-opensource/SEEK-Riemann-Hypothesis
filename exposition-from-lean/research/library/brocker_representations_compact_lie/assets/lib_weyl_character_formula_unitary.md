---
type: theorem
title: "Weyl character formula for the unitary group"
status: draft
source:
  kind: textbook
  paper_id: brocker_representations_compact_lie
  location: "Ch. VI, Weyl character formula (1.7), p. 242 (PDF p. 252) and (1.1), p. 240; U(n): V, (6.2), p. 218 (PDF p. 228) and VI, (5.2)(x), p. 269 (PDF p. 279); dominant weight VI, (2.6)–(2.7), pp. 252–253; products II, (4.14)–(4.15), p. 82 (PDF p. 92)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

1. Let $`n\ge1`$ and let $`T\subseteq U(n)`$ be the maximal torus of diagonal unitary matrices $`t=\mathrm{diag}(x_1,\dots,x_n)`$, $`|x_i|=1`$. The irreducible continuous complex representations of $`U(n)`$ are, up to isomorphism, in bijection with their highest weights $`\lambda=(\lambda_1,\dots,\lambda_n)\in\mathbb Z^n`$ with $`\lambda_1\ge\lambda_2\ge\dots\ge\lambda_n`$. The character $`\chi_\lambda`$ of the representation with highest weight $`\lambda`$ satisfies, for every $`t=\mathrm{diag}(x_1,\dots,x_n)\in T`$,

   $`\displaystyle \prod_{1\le i< j\le n}(x_i-x_j)\;\chi_\lambda(t)=\det\bigl(x_i^{\lambda_j+n-j}\bigr)_{1\le i,j\le n}=\sum_{w\in S_n}\mathrm{sgn}(w)\prod_{i=1}^{n}x_{w(i)}^{\lambda_i+n-i},`$

   and $`\chi_\lambda|_T`$ is a Laurent polynomial in $`x_1,\dots,x_n`$ (a Schur polynomial times a power of $`x_1\cdots x_n`$).
2. If $`G_1`$ and $`G_2`$ are compact groups, the irreducible continuous finite-dimensional representations of $`G_1\times G_2`$ are, up to isomorphism, exactly the outer tensor products $`\pi_1\boxtimes\pi_2`$ of irreducible representations $`\pi_1`$ of $`G_1`$ and $`\pi_2`$ of $`G_2`$, and $`\chi_{\pi_1\boxtimes\pi_2}(g_1,g_2)=\chi_{\pi_1}(g_1)\chi_{\pi_2}(g_2)`$.
