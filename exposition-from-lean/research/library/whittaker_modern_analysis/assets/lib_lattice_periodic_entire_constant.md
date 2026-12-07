---
type: theorem
title: "An entire function periodic for a lattice is constant"
status: draft
source:
  kind: textbook
  paper_id: whittaker_modern_analysis
  location: "§20.12 (IV) (Liouville's theorem for elliptic functions), pp. 431-432 (PDF pp. 445-446); definition of elliptic function: §20.1, p. 429 (PDF p. 443); Liouville's theorem: §5.63, p. 105 (PDF p. 119) [3rd edition (1920)]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Lambda=\mathbb Z\omega_1+\mathbb Z\omega_2\subset\mathbb C`$, where $`\omega_1,\omega_2\in\mathbb C`$ are linearly independent over $`\mathbb R`$. Let $`f\colon\mathbb C\to\mathbb C`$ be an entire function with $`f(z+\lambda)=f(z)`$ for every $`z\in\mathbb C`$ and every $`\lambda\in\Lambda`$. Then $`f`$ is constant.

(An elliptic function without poles is a constant: $`f`$ is bounded, since it is continuous and its values are those on the compact closed fundamental parallelogram, so Liouville's theorem applies.)
