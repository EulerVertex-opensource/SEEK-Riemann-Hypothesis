---
type: theorem
title: "Stone-Weierstrass theorem and trigonometric polynomials on a torus"
status: draft
source:
  kind: textbook
  paper_id: folland_real_analysis
  location: "Theorem 4.51 (Complex Stone-Weierstrass), §4.7 (PDF p. 192); torus density in proof of Theorem 8.20, §8.3 (PDF p. 322); torus model §8.1 (PDF p. 311)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

(Complex Stone-Weierstrass theorem.) Let $`X`$ be a compact Hausdorff space and let $`C(X,\mathbb C)`$ carry the uniform norm. If $`\mathcal A\subseteq C(X,\mathbb C)`$ is a closed subalgebra that separates points and is closed under complex conjugation, then either $`\mathcal A=C(X,\mathbb C)`$ or $`\mathcal A=\{f:f(x_0)=0\}`$ for some $`x_0\in X`$. In particular, a subalgebra that contains the constants, separates points and is closed under complex conjugation is uniformly dense in $`C(X,\mathbb C)`$.

Consequently, for every $`n\ge1`$ the trigonometric polynomials on the torus $`\mathbb T^n=\{z\in\mathbb C^n:|z_1|=\dots=|z_n|=1\}`$, that is, the finite sums

```math
\sum_{\nu\in\mathbb Z^n}c_\nu\,z_1^{\nu_1}\cdots z_n^{\nu_n}\qquad(c_\nu\in\mathbb C),
```

are uniformly dense in $`C(\mathbb T^n,\mathbb C)`$.
