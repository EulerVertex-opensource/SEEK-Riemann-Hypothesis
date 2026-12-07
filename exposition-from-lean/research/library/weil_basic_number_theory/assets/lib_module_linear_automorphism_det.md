---
type: theorem
title: "Module of a linear automorphism equals the module of its determinant"
status: draft
source:
  kind: textbook
  paper_id: weil_basic_number_theory
  location: "Chap. I, §2, Corollary 3 of Theorem 3, p. 7 (PDF p. 24); topology on V: Corollary 1 of Theorem 3, p. 6 (PDF p. 23)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a non-discrete locally compact commutative field, with module $`\mathrm{mod}_K`$ (the factor by which multiplication by an element scales Haar measure on $`(K,+)`$), and let $`V`$ be a finite-dimensional vector space over $`K`$ with its natural locally compact topology. For every $`K`$-linear automorphism $`\alpha`$ of $`V`$, the module of $`\alpha`$, that is, the positive real number $`\mathrm{mod}_V(\alpha)`$ with $`\mu(\alpha X)=\mathrm{mod}_V(\alpha)\,\mu(X)`$ for every Haar measure $`\mu`$ on $`(V,+)`$ and every Borel set $`X\subseteq V`$, is

```math
\mathrm{mod}_V(\alpha)=\mathrm{mod}_K(\det\alpha).
```
