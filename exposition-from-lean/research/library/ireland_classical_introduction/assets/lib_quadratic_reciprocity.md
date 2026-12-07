---
type: theorem
title: "Law of quadratic reciprocity"
status: draft
source:
  kind: textbook
  paper_id: ireland_classical_introduction
  location: "Theorem 1 (a), (c), Ch. 5 §2, p. 53 (PDF p. 67); proofs: (a) Prop. 5.1.2 Cor. 3, p. 52 (PDF p. 66); (c) §5.3, pp. 58-60 (PDF pp. 72-74)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ and $`q`$ be distinct odd primes and let $`\left(\frac{\cdot}{p}\right)`$ denote the Legendre symbol. Then
```math
\left(\frac pq\right)\left(\frac qp\right)=(-1)^{\frac{p-1}2\cdot\frac{q-1}2},
```
and, for the first supplementary law,
```math
\left(\frac{-1}p\right)=(-1)^{(p-1)/2}.
```
