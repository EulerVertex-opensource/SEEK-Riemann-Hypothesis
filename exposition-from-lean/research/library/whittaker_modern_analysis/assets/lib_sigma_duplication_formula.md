---
type: theorem
title: "Duplication formula for the Weierstrass sigma function"
status: draft
source:
  kind: textbook
  paper_id: whittaker_modern_analysis
  location: "Chapter XX, Miscellaneous Examples, Example 24 (Math. Trip. 1912), p. 459 (PDF p. 473); σ defined in §20.42, p. 447 (PDF p. 461); also the case n = 2 of Example 33 (Kiepert), p. 460 (PDF p. 474), and the limit y → z of §20.53 Example 1, p. 451 (PDF p. 465) [3rd edition (1920)]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Lambda=\mathbb Z\omega_1+\mathbb Z\omega_2\subset\mathbb C`$ be a lattice, let $`\wp`$ be its Weierstrass $`\wp`$-function, and let

```math
\sigma(z)=z\prod_{\omega\in\Lambda\setminus\{0\}}\Bigl(1-\frac z\omega\Bigr)\exp\Bigl(\frac z\omega+\frac{z^2}{2\omega^2}\Bigr)
```

be its Weierstrass sigma function, so that $`\wp(z)=-\frac{d^2}{dz^2}\log\sigma(z)`$. Then for every $`z\in\mathbb C\setminus\Lambda`$,

```math
\sigma(2z)=-\wp'(z)\,\sigma(z)^4.
```
