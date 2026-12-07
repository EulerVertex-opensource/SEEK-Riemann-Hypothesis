---
type: theorem
title: "Primes of degree one have density one"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. VII, §13, unnumbered discussion after Def. (13.1), p. 543 (PDF p. 554); Def. (13.1), p. 542 (PDF p. 553)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field and let $`P_1`$ be the set of nonzero prime ideals $`\mathfrak p`$ of $`\mathcal O_K`$ of absolute degree $`1`$, that is, whose absolute norm $`\mathfrak N(\mathfrak p)`$ is a prime number. Then $`P_1`$ has Dirichlet density $`1`$:

```math
\lim_{s\to1^+}\frac{\sum_{\mathfrak p\in P_1}\mathfrak N(\mathfrak p)^{-s}}{\log\frac1{s-1}}=1.
```

In particular $`P_1`$ is infinite.
