---
type: definition
title: "Normalized sigma function of a lattice"
status: draft
source:
  kind: textbook
  paper_id: lang_elliptic_functions
  location: "Ingredients only: Theorem 1 and Legendre Relation, Ch. 18 §1, p. 241 (PDF 237); R-linear η(z, L) and Klein forms, Ch. 19 §1, p. 260 (PDF 255). The function σ* = exp(−s z²/2)σ itself is not in Lang"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Lambda=\mathbb Z\omega_1+\mathbb Z\omega_2\subset\mathbb C`$ be a lattice and let $`A=|\mathrm{Im}(\overline{\omega_1}\omega_2)|`$ be the area of a fundamental parallelogram. Let $`\sigma`$ be the Weierstrass sigma function of $`\Lambda`$, and let $`\eta\colon\Lambda\to\mathbb C`$ be its quasi-period map, so that $`\sigma(z+\lambda)=\psi(\lambda)\exp\bigl(\eta(\lambda)(z+\lambda/2)\bigr)\sigma(z)`$ with $`\psi(\lambda)=1`$ for $`\lambda\in2\Lambda`$ and $`\psi(\lambda)=-1`$ otherwise. By Legendre's relation there is a unique complex number $`s=s(\Lambda)`$ such that

```math
\eta(\lambda)=s\,\lambda+\frac{\pi}{A}\,\overline{\lambda}\qquad\text{for all }\lambda\in\Lambda .
```

The normalized sigma function of $`\Lambda`$ is

```math
\sigma^*_\Lambda(z)=\exp\Bigl(-\frac{s}{2}z^2\Bigr)\sigma(z)\qquad(z\in\mathbb C).
```

It is entire and odd, has simple zeros exactly at the points of $`\Lambda`$, satisfies $`(\sigma^*_\Lambda)'(0)=1`$, and for every $`\lambda\in\Lambda`$ and $`z\in\mathbb C`$,

```math
\sigma^*_\Lambda(z+\lambda)=\psi(\lambda)\exp\Bigl(\frac{\pi}{A}\,\overline{\lambda}\,z+\frac{\pi}{2A}\,|\lambda|^2\Bigr)\sigma^*_\Lambda(z).
```

Equivalently, with the positive definite Hermitian form $`H(z,w)=z\overline w/A`$, whose imaginary part takes the values $`\pm1`$ on a basis of $`\Lambda`$, $`\sigma^*_\Lambda`$ is a theta function for the line bundle $`L(H,\psi)`$ on $`\mathbb C/\Lambda`$ with Appell–Humbert data $`(H,\psi)`$. The space of such theta functions is one-dimensional, so $`\sigma^*_\Lambda`$ is the unique entire function with this functional equation and derivative $`1`$ at $`0`$.
