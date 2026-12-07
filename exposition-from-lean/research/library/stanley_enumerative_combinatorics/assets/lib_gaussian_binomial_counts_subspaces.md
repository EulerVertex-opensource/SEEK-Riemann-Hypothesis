---
type: theorem
title: "Number of subspaces of a finite vector space"
status: draft
source:
  kind: textbook
  paper_id: stanley_enumerative_combinatorics
  location: "Proposition 1.7.2, §1.7, p. 64 (PDF p. 64); the product formula is (1.72)-(1.73) in its proof, same page; q-binomial coefficient defined p. 62 (PDF p. 62) [numbering of the 2011 draft of the 2nd edition]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`q`$ be a prime power and let $`0\le k\le n`$ be integers. The number of $`k`$-dimensional subspaces of the vector space $`\mathbb F_q^n`$ is the Gaussian binomial coefficient

```math
\binom nk_q=\frac{(q^n-1)(q^{n-1}-1)\cdots(q^{n-k+1}-1)}{(q^k-1)(q^{k-1}-1)\cdots(q-1)}.
```
