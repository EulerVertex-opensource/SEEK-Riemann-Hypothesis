---
type: theorem
title: "Differential equation of the Weierstrass function"
status: draft
source:
  kind: textbook
  paper_id: silverman_arithmetic_elliptic_curves
  location: "Theorem VI.3.5(b) and Remark VI.3.5.1, §VI.3, p. 169 (PDF p. 189); definitions of ℘ and G_2k on p. 165 (PDF p. 185)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Lambda\subset\mathbb C`$ be a lattice. Let
```math
\wp(z)=\frac1{z^2}+\sum_{\omega\in\Lambda\setminus\{0\}}\left(\frac1{(z-\omega)^2}-\frac1{\omega^2}\right)
```
be its Weierstrass function, let $`G_{2k}=\sum_{\omega\in\Lambda\setminus\{0\}}\omega^{-2k}`$ for $`k\ge2`$ be its Eisenstein series, and put $`g_2=60G_4`$ and $`g_3=140G_6`$. Then for every $`z\in\mathbb C\setminus\Lambda`$,
```math
\wp'(z)^2=4\wp(z)^3-g_2\wp(z)-g_3.
```
