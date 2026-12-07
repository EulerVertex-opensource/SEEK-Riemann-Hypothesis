---
type: theorem
title: "Dimension of the space of canonical theta functions"
status: draft
source:
  kind: textbook
  paper_id: birkenhake_complex_abelian_varieties
  location: "Corollary 3.2.8, §3.2, p. 53 (PDF 63); Theorem 3.2.7, same page; Pf(E) defined p. 50 (PDF 60); semicharacter and L(H, χ), §2.2, pp. 29-30 (PDF 39-40); canonical theta functions p. 49 (PDF 59)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`V`$ be a complex vector space of dimension $`g\ge1`$ and $`\Lambda\subset V`$ a lattice (a discrete subgroup of rank $`2g`$), so that $`X=V/\Lambda`$ is a complex torus. Let $`H`$ be a positive definite Hermitian form on $`V`$, complex linear in the first and conjugate linear in the second variable, whose imaginary part $`E=\mathrm{Im}H`$ takes integer values on $`\Lambda\times\Lambda`$. Let $`\chi:\Lambda\to\{z\in\mathbb C:|z|=1\}`$ be a semicharacter for $`H`$, that is,

```math
\chi(\lambda+\mu)=\chi(\lambda)\chi(\mu)\exp\bigl(\pi i E(\lambda,\mu)\bigr)\qquad(\lambda,\mu\in\Lambda).
```

Then the complex vector space of holomorphic functions $`f:V\to\mathbb C`$ satisfying

```math
f(v+\lambda)=\chi(\lambda)\exp\Bigl(\pi H(v,\lambda)+\frac{\pi}{2}H(\lambda,\lambda)\Bigr)f(v)\qquad(v\in V,\ \lambda\in\Lambda),
```

which is the space of canonical theta functions for $`(H,\chi)`$ and the space of global sections of the line bundle $`L(H,\chi)`$ on $`X`$, has dimension

```math
\mathrm{Pf}(E)=d_1\cdots d_g=\sqrt{\det\bigl(E(\lambda_i,\lambda_j)\bigr)_{i,j=1}^{2g}},
```

where $`\lambda_1,\dots,\lambda_{2g}`$ is any $`\mathbb Z`$-basis of $`\Lambda`$ and $`d_1,\dots,d_g`$ are the elementary divisors of the alternating form $`E`$ on $`\Lambda`$.
