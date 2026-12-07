---
type: theorem
title: "Banaszczyk's transference bound for the covering radius"
status: draft
source:
  kind: paper
  paper_id: banaszczyk_transference_theorems
  location: "Theorem (2.2), §2, p. 632 (PDF p. 9); definitions of L*, mu(L), lambda_i(L) in the Introduction, pp. 625-626 (PDF pp. 2-3)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge1`$ and let $`L\subset\mathbb R^n`$ be a lattice of rank $`n`$, with the standard inner product and Euclidean norm. Let $`L^*=\{y\in\mathbb R^n:\langle y,x\rangle\in\mathbb Z\text{ for all }x\in L\}`$ be the dual lattice, let $`\lambda_1(L^*)`$ be the minimum norm of a nonzero vector of $`L^*`$, and let

```math
\mu(L)=\max_{u\in\mathbb R^n}\ \min_{x\in L}\ \|u-x\|
```

be the covering radius of $`L`$. Then

```math
\mu(L)\,\lambda_1(L^*)\le\frac n2.
```
