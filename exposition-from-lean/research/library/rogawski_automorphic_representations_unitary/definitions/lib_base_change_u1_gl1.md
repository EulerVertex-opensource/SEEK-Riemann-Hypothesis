---
type: definition
title: "Base change of automorphic characters from $U(1)$ to $\\mathrm{GL}(1)$"
status: draft
source:
  kind: textbook
  paper_id: rogawski_automorphic_representations_unitary
  location: "No location: no copy of the book was available; cited without a location and not checked against the source (researcher, 2026-12-01)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`E/F`$ be a quadratic extension of number fields with nontrivial automorphism $`x\mapsto\bar x`$, extended to the adeles $`\mathbb A_E`$. Let $`U(1)`$ be the unitary group in one variable, the algebraic group over $`F`$ with
```math
U(1)(\mathbb A_F)=\{x\in\mathbb A_E^\times:\ x\bar x=1\},\qquad U(1)(F)=\{x\in E^\times:\ x\bar x=1\}.
```
An automorphic character of $`U(1)`$ is a continuous homomorphism $`\mu\colon U(1)(\mathbb A_F)\to\mathbb C^\times`$ trivial on $`U(1)(F)`$, and a Hecke character of $`E`$ is a continuous homomorphism $`\chi\colon\mathbb A_E^\times\to\mathbb C^\times`$ trivial on $`E^\times`$. By Hilbert's Theorem 90, $`x\mapsto x/\bar x`$ maps $`\mathbb A_E^\times`$ onto $`U(1)(\mathbb A_F)`$ and $`E^\times`$ onto $`U(1)(F)`$.

The base change of an automorphic character $`\mu`$ of $`U(1)`$ is the Hecke character $`\mu_E`$ of $`E`$ given by
```math
\mu_E(x)=\mu\!\left(\frac{x}{\bar x}\right),\qquad x\in\mathbb A_E^\times .
```
It is trivial on $`E^\times`$ and on $`\mathbb A_F^\times`$, and $`\mu\mapsto\mu_E`$ is an injective homomorphism of character groups, unitary characters going to unitary characters; its image is the set of Hecke characters of $`E`$ trivial on $`\mathbb A_F^\times`$. Locally, at a place $`v`$ of $`F`$, $`\mu_{E,v}(x)=\mu_v(x/\bar x)`$ for $`x\in(E\otimes_F F_v)^\times`$.
