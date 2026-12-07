---
type: theorem
title: "Weierstrass division in a power series ring over a p-adic integer ring"
status: draft
source:
  kind: textbook
  paper_id: washington_cyclotomic_fields
  location: "Proposition 7.2, §7.1, p. 114 (PDF p. 128); proof pp. 114-115"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\mathcal O`$ be the ring of integers of a finite extension of $`\mathbb Q_p`$, with uniformizer $`\pi`$, and let $`\mathcal O[[T]]`$ be the ring of formal power series over $`\mathcal O`$. Let

```math
f(T)=\sum_{i\ge0}a_iT^i\in\mathcal O[[T]]
```

and let $`n\ge0`$ be such that $`\pi\mid a_i`$ for $`0\le i\le n-1`$ and $`a_n\in\mathcal O^\times`$. Then for every $`g\in\mathcal O[[T]]`$ there are unique $`q\in\mathcal O[[T]]`$ and $`r\in\mathcal O[T]`$ with $`\deg r\le n-1`$ (so $`r=0`$ when $`n=0`$) such that

```math
g=q\,f+r .
```
