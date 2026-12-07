---
type: definition
title: "Translation operators on functions attached to a Hermitian form"
status: draft
source:
  kind: textbook
  paper_id: birkenhake_complex_abelian_varieties
  location: "Canonical factor a_L, §2.2-2.3, pp. 30, 32 (PDF 40, 42); canonical theta functions, §3.2, p. 49 (PDF 59); theta group G(L) of pairs [α, w], §6.1, p. 148 (PDF 158); its action, §6.4 formula (1), p. 154 (PDF 164)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`V`$ be a finite-dimensional complex vector space and $`H`$ a Hermitian form on $`V`$, complex linear in the first and antilinear in the second variable, with alternating form $`E=\mathrm{Im}H`$. For $`x\in V`$ put

```math
e_x(v)=\exp\Bigl(\pi H(v,x)+\frac{\pi}{2}H(x,x)\Bigr)\qquad(v\in V),
```

and define the translation operator $`U_x`$ on the complex vector space of all functions $`f\colon V\to\mathbb C`$ by

```math
(U_xf)(v)=e_x(v)^{-1}f(v+x)=\exp\Bigl(-\pi H(v,x)-\frac{\pi}{2}H(x,x)\Bigr)f(v+x).
```

Each $`U_x`$ is complex linear and invertible, and it maps holomorphic functions to holomorphic functions. For a lattice $`\Lambda\subset V`$ with $`E(\Lambda,\Lambda)\subseteq\mathbb Z`$ and a semicharacter $`\chi`$ for $`H`$ on $`\Lambda`$ (a map $`\chi\colon\Lambda\to\{z\in\mathbb C:|z|=1\}`$ with $`\chi(\lambda+\mu)=\chi(\lambda)\chi(\mu)\exp\bigl(\pi i E(\lambda,\mu)\bigr)`$ for $`\lambda,\mu\in\Lambda`$), the canonical factor of automorphy is $`\chi(\lambda)e_\lambda(v)`$ (Birkenhake–Lange's canonical factor; what they call the classical factor is a different, equivalent factor), and a holomorphic function $`f`$ is a canonical theta function for $`(H,\chi)`$, that is

```math
f(v+\lambda)=\chi(\lambda)\exp\Bigl(\pi H(v,\lambda)+\frac{\pi}{2}H(\lambda,\lambda)\Bigr)f(v)\qquad(v\in V,\ \lambda\in\Lambda),
```

exactly when $`U_\lambda f=\chi(\lambda)f`$ for every $`\lambda\in\Lambda`$. The operators $`\alpha U_x`$ with $`\alpha\in\mathbb C^\times`$ and $`x\in\Lambda(H)=\{v\in V:E(v,\Lambda)\subseteq\mathbb Z\}`$ realize the action of the theta group on the space of these theta functions.
