---
type: theorem
title: "Ring of integers and different of a quadratic field"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. III, Prop. (2.4), p. 197 (PDF p. 211) (different of a monogenic extension); Ch. I, §2, Exercise 4, p. 15 (PDF p. 31) (integral basis of ℚ(√D), exercise only)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`D\neq1`$ be a squarefree integer with $`D\equiv1\pmod 4`$, let $`K=\mathbb Q(\sqrt D)`$ and $`\omega=(1+\sqrt D)/2`$. Then the ring of integers of $`K`$ is

```math
\mathcal O_K=\mathbb Z[\omega],
```

and the different of $`K/\mathbb Q`$ is the principal ideal $`\mathfrak D_{K/\mathbb Q}=\sqrt D\,\mathcal O_K`$. This is the case $`\mathcal O_K=\mathbb Z[\omega]`$ of the general rule that if the ring of integers $`\mathcal O_L`$ of a number field $`L`$ equals $`\mathbb Z[\alpha]`$ and $`f`$ is the minimal polynomial of $`\alpha`$ over $`\mathbb Q`$, then $`\mathfrak D_{L/\mathbb Q}=f'(\alpha)\mathcal O_L`$; here $`f=X^2-X+(1-D)/4`$ and $`f'(\omega)=2\omega-1=\sqrt D`$.
