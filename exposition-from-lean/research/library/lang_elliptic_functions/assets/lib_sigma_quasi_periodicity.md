---
type: theorem
title: "Quasi-periodicity of the Weierstrass sigma function and Legendre's relation"
status: draft
source:
  kind: textbook
  paper_id: lang_elliptic_functions
  location: "Ch. 18 §1: σ, ζ, η on pp. 239-240 (PDF 235-236); Theorem 1 and Legendre Relation, p. 241 (PDF 237); proof of Legendre, p. 242 (PDF 238). Basis convention Im(ω1/ω2) > 0: Ch. 1 §1, p. 5 (PDF 15)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Lambda=\mathbb Z\omega_1+\mathbb Z\omega_2\subset\mathbb C`$ be a lattice with $`\mathrm{Im}(\omega_2/\omega_1)>0`$. The Weierstrass sigma function

```math
\sigma(z)=z\prod_{\lambda\in\Lambda\setminus\{0\}}\Bigl(1-\frac z\lambda\Bigr)\exp\Bigl(\frac z\lambda+\frac{z^2}{2\lambda^2}\Bigr)
```

is entire, with simple zeros exactly at the points of $`\Lambda`$. The zeta function $`\zeta=\sigma'/\sigma`$ satisfies $`-\zeta'=\wp`$, and there is a $`\mathbb Z`$-linear map $`\eta:\Lambda\to\mathbb C`$ with $`\zeta(z+\lambda)=\zeta(z)+\eta(\lambda)`$ for all $`z`$ and $`\lambda\in\Lambda`$. For every $`\lambda\in\Lambda`$ and $`z\in\mathbb C`$,

```math
\sigma(z+\lambda)=\psi(\lambda)\exp\Bigl(\eta(\lambda)\Bigl(z+\frac\lambda2\Bigr)\Bigr)\sigma(z),
\qquad
\psi(\lambda)=\begin{cases}1,&\lambda\in2\Lambda,\\-1,&\lambda\notin2\Lambda.\end{cases}
```

The quasi-periods satisfy Legendre's relation

```math
\eta(\omega_1)\,\omega_2-\eta(\omega_2)\,\omega_1=2\pi i.
```
