---
type: theorem
title: "The q-binomial theorem"
status: draft
source:
  kind: textbook
  paper_id: stanley_enumerative_combinatorics
  location: "Equation (1.87) (the q-binomial theorem), §1.8, p. 74 (PDF p. 74); q-binomial coefficient defined in §1.7, p. 62 (PDF p. 62), with (n)! defined in §1.3, p. 37 (PDF p. 37) [numbering of the 2011 draft of the 2nd edition]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

For every integer $`n\ge0`$ one has the polynomial identity in the indeterminates $`q`$ and $`x`$

```math
\prod_{i=0}^{n-1}\bigl(1+q^{i}x\bigr)=\sum_{k=0}^{n}q^{k(k-1)/2}\binom nk_q x^{k},
```

where $`\binom nk_q=\dfrac{(1-q^n)(1-q^{n-1})\cdots(1-q^{n-k+1})}{(1-q^k)(1-q^{k-1})\cdots(1-q)}\in\mathbb Z[q]`$ is the Gaussian polynomial and the empty product is $`1`$. In particular the identity holds for all complex values of $`q`$ and $`x`$.
