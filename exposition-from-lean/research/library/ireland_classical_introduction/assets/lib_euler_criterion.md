---
type: theorem
title: "Euler's criterion"
status: draft
source:
  kind: textbook
  paper_id: ireland_classical_introduction
  location: "Proposition 5.1.2(a), Ch. 5 §1, p. 51 (PDF p. 65)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be an odd prime and let $`a`$ be an integer not divisible by $`p`$. Let $`\left(\frac ap\right)\in\{\pm1\}`$ be the Legendre symbol, equal to $`1`$ exactly when $`a`$ is a square modulo $`p`$. Then
```math
a^{(p-1)/2}\equiv\left(\frac ap\right)\pmod p.
```
