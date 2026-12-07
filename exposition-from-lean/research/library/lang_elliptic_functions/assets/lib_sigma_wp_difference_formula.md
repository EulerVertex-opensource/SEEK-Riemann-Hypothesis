---
type: theorem
title: "Difference of Weierstrass values as a quotient of sigma functions"
status: draft
source:
  kind: textbook
  paper_id: lang_elliptic_functions
  location: "Theorem 2, Ch. 18 §1, p. 243 (PDF p. 239); σ defined p. 239 (PDF 235)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Lambda\subset\mathbb C`$ be a lattice, let $`\wp`$ be its Weierstrass function, and let
```math
\sigma(z)=z\prod_{\omega\in\Lambda\setminus\{0\}}\left(1-\frac z\omega\right)\exp\!\left(\frac z\omega+\frac{z^2}{2\omega^2}\right)
```
be its Weierstrass sigma function, an odd entire function whose zeros are simple and are exactly the points of $`\Lambda`$, with $`(\log\sigma)''=-\wp`$. Then for all $`z,u\in\mathbb C\setminus\Lambda`$,
```math
\wp(z)-\wp(u)=-\frac{\sigma(z+u)\,\sigma(z-u)}{\sigma(z)^2\,\sigma(u)^2}.
```
