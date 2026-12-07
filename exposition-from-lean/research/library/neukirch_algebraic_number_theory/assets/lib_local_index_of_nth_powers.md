---
type: theorem
title: "Index of n-th powers in a p-adic field"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. II, Cor. (5.8), §5, p. 142 (PDF p. 157); normalized absolute value: Ch. II §5, p. 134 (PDF p. 149)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$ with residue field of $`q`$ elements and normalized absolute value $`|x|=q^{-v_K(x)}`$, where $`v_K`$ is the normalized valuation. Let $`n\ge1`$ be an integer and $`\mu_n(K)`$ the group of $`n`$-th roots of unity in $`K`$. Then

```math
[K^\times:K^{\times n}]=\frac{n}{|n|}\,\#\mu_n(K).
```
