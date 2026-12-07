---
type: definition
title: "The tilt $\\mathcal O_C^\\flat$ of the ring of integers of $\\mathbb C_p$"
status: draft
source:
  kind: paper
  paper_id: fontaine_corps_periodes_padiques
  location: "n° 1.2.2, pp. 62-63 (PDF pp. 5-6), with n° 1.3.1 (R = R_{O_C}), pp. 65-66 (PDF pp. 8-9); setting n° 0.1, p. 59 (PDF p. 2)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`C=\mathbb C_p`$ be the completion of an algebraic closure $`\overline{\mathbb Q}_p`$ of $`\mathbb Q_p`$, and let $`\mathcal O_C`$ be its ring of integers. The tilt of $`\mathcal O_C`$ is the ring

```math
\mathcal O_C^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C,
```

the inverse limit of copies of $`\mathcal O_C/p\mathcal O_C`$ indexed by $`n\ge0`$, with every transition map the Frobenius $`x\mapsto x^p`$. Its elements are the sequences $`(x_n)_{n\ge0}`$ in $`\mathcal O_C/p\mathcal O_C`$ with $`x_{n+1}^p=x_n`$ for all $`n`$, with coordinatewise addition and multiplication; it is a perfect ring of characteristic $`p`$. For $`x=(x_n)\in\mathcal O_C^\flat`$ and any lifts $`\widehat x_n\in\mathcal O_C`$ of the $`x_n`$, the limit

```math
x^\sharp=\lim_{m\to\infty}\widehat x_m^{\,p^m}
```

exists in $`\mathcal O_C`$ and is independent of the lifts; the map $`x\mapsto x^\sharp`$ is multiplicative, and $`x\mapsto(x^{1/p^n})^\sharp`$ identifies $`\mathcal O_C^\flat`$ with the set of sequences $`(y_n)_{n\ge0}`$ in $`\mathcal O_C`$ with $`y_{n+1}^p=y_n`$. Fontaine denotes this ring by $`R`$.
