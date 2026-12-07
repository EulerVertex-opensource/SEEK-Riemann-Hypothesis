---
type: theorem
title: "Quotient integral formula"
status: draft
source:
  kind: textbook
  paper_id: deitmar_harmonic_analysis
  location: "§1.5, Lemma 1.5.1 and Theorem 1.5.3 (Quotient Integral Formula), p. 18 (PDF p. 29); L¹ extension and its explanation, p. 19 (PDF p. 30), proved on pp. 19-20 (PDF pp. 30-31)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a locally compact Hausdorff group and $`H`$ a closed subgroup, with left Haar measures $`dx`$ on $`G`$ and $`dh`$ on $`H`$, and suppose that the modular functions satisfy $`\Delta_G|_H=\Delta_H`$ (for instance, $`G`$ and $`H`$ unimodular). Then there is a nonzero $`G`$-invariant Radon measure $`d\dot x`$ on $`G/H`$, unique up to a positive scalar, and it can be normalized so that for every $`f\in C_c(G)`$ the function $`xH\mapsto\int_H f(xh)\,dh`$ belongs to $`C_c(G/H)`$ and

```math
\int_G f(x)\,dx=\int_{G/H}\int_H f(xh)\,dh\,d\dot x.
```

The formula extends to every $`f\in L^1(G)`$: the inner integral then exists for almost every $`xH`$ and defines an integrable function on $`G/H`$.
