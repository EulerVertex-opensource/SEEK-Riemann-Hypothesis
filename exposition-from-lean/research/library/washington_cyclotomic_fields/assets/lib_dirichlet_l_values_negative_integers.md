---
type: theorem
title: "Dirichlet L-values at nonpositive integers and generalized Bernoulli numbers"
status: draft
source:
  kind: textbook
  paper_id: washington_cyclotomic_fields
  location: "Theorem 4.2, Ch. 4, p. 32 (PDF p. 46); definition of B_{n,chi} and the zero/nonzero pattern p. 31 (PDF p. 45); parity vanishing of B_{n,chi} p. 32"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\chi`$ be a primitive Dirichlet character of conductor $`f\ge1`$, with $`L(s,\chi)=\sum_{m\ge1}\chi(m)m^{-s}`$ continued meromorphically to $`\mathbb C`$ (so $`L(s,\chi)=\zeta(s)`$ when $`f=1`$). Define the generalized Bernoulli numbers $`B_{n,\chi}`$ by

```math
\sum_{a=1}^{f}\frac{\chi(a)\,t\,e^{at}}{e^{ft}-1}=\sum_{n=0}^{\infty}B_{n,\chi}\frac{t^n}{n!}.
```

Then for every integer $`n\ge1`$,

```math
L(1-n,\chi)=-\frac{B_{n,\chi}}{n}.
```

Moreover $`B_{n,\chi}=0`$ if $`\chi(-1)\ne(-1)^n`$, except when $`\chi`$ is trivial and $`n=1`$ (where $`B_{1,\chi}=\tfrac12`$), and $`B_{n,\chi}\ne0`$ if $`\chi(-1)=(-1)^n`$. Consequently, for $`n\ge1`$ and $`(\chi,n)`$ not equal to (trivial character, $`1`$), $`L(1-n,\chi)=0`$ if and only if $`\chi(-1)\ne(-1)^n`$.
