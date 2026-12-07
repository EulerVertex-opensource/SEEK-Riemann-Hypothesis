---
type: theorem
title: "Irreducible polynomials dividing $x^{q^n}-x$"
status: draft
source:
  kind: textbook
  paper_id: lidl_finite_fields
  location: "Ch. 2 §2, Lemma 2.13, p. 52 (PDF p. 66); Lemma 2.12, p. 51 (PDF p. 65)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\mathbb F_q`$ be a finite field with $`q`$ elements and let $`f\in\mathbb F_q[x]`$ be irreducible of degree $`m`$. For every integer $`n\ge1`$, the polynomial $`f`$ divides $`x^{q^n}-x`$ in $`\mathbb F_q[x]`$ if and only if $`m`$ divides $`n`$. Consequently, if $`\beta`$ is a root of $`f`$ in an extension field of $`\mathbb F_q`$, then for every integer $`n\ge0`$,

```math
\beta^{q^n}=\beta\iff m\mid n.
```
