---
type: definition
title: "Fontaine's map $\\theta\\colon A_{\\inf}\\to\\mathcal O_C$"
status: draft
source:
  kind: paper
  paper_id: fontaine_corps_periodes_padiques
  location: "n° 1.2.2, p. 63 (PDF p. 6) (definition and surjectivity); n° 1.5.1, p. 71 (PDF p. 14) (extension to A_inf[1/p] → C); n° 1.5.7, p. 74 (PDF p. 17) (Galois action on the graded pieces)"
depends_on: [lib_tilt_oc, lib_ainf]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`C=\mathbb C_p`$ with ring of integers $`\mathcal O_C`$, let $`\mathcal O_C^\flat`$ be its tilt with the multiplicative map $`x\mapsto x^\sharp\in\mathcal O_C`$, and let $`A_{\inf}=W(\mathcal O_C^\flat)`$ with Teichmüller lifts $`[x]`$. Fontaine's map is

```math
\theta\colon A_{\inf}\to\mathcal O_C,\qquad \theta\Bigl(\sum_{n\ge0}p^n[x_n]\Bigr)=\sum_{n\ge0}p^nx_n^\sharp .
```

It is a surjective ring homomorphism, $`G_{\mathbb Q_p}`$-equivariant, and it is the unique ring homomorphism $`A_{\inf}\to\mathcal O_C`$ with $`\theta([x])=x^\sharp`$ for all $`x\in\mathcal O_C^\flat`$. Equivalently, for every $`w\in A_{\inf}`$ and every $`n\ge0`$, the reduction of $`\theta(w)`$ modulo $`p^{n+1}`$ is the $`n`$-th ghost component, computed in $`\mathcal O_C/p^{n+1}\mathcal O_C`$, of the Witt vector obtained from $`\varphi^{-n}(w)`$ by reducing its coordinates to $`\mathcal O_C/p\mathcal O_C`$ through the projection $`\mathcal O_C^\flat\to\mathcal O_C/p\mathcal O_C`$, $`(x_m)\mapsto x_0`$. Inverting $`p`$, $`\theta`$ extends to a surjection $`A_{\inf}[1/p]\to C`$, also denoted $`\theta`$.
