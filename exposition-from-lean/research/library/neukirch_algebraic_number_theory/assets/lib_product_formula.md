---
type: theorem
title: "Product formula"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. III, Prop. (1.3), p. 185 (PDF p. 199); normalizations: Ch. III, §1, p. 184 (PDF p. 198)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field. For a finite place $`\mathfrak p`$, use the [absolute ideal norm and normalized valuation](lib_ideal_theory_ring_of_integers.md) to define $`|x|_{\mathfrak p}=\mathfrak N(\mathfrak p)^{-v_{\mathfrak p}(x)}`$; for a real place given by $`\tau\colon K\to\mathbb R`$ put $`|x|_v=|\tau x|`$; for a complex place given by $`\tau\colon K\to\mathbb C`$ put $`|x|_v=|\tau x|^2`$. For every $`x\in K^\times`$ one has $`|x|_v=1`$ for almost all places $`v`$, and

```math
\prod_v|x|_v=1.
```
