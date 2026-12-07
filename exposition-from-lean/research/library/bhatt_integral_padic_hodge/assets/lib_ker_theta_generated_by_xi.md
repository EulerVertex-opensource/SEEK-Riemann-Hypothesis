---
type: theorem
title: "The element xi generates the kernel of theta and is distinguished"
status: draft
source:
  kind: paper
  paper_id: bhatt_integral_padic_hodge
  location: "Example 3.16, §3.2, p. 25 (PDF p. 25), with Remark 3.11, p. 23 (PDF p. 23) for 'distinguished' and Lemma 3.12, pp. 23-24 (PDF pp. 23-24) for ker(theta o phi^{-1}); restated in §3.3, p. 27 (PDF p. 27) [numbering of arXiv:1602.03148v3]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`\mathcal O_C`$ be the ring of integers of $`C=\mathbb C_p`$, let $`\mathcal O_C^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$, let $`A_{\inf}=W(\mathcal O_C^\flat)`$ with Witt vector Frobenius $`\varphi`$ (an automorphism), and let $`\theta\colon A_{\inf}\to\mathcal O_C`$ be Fontaine's map, $`\theta([x])=x^\sharp`$, where $`[x]`$ denotes the Teichmüller lift of $`x\in\mathcal O_C^\flat`$ and $`x^\sharp`$ is the image of $`x`$ under the multiplicative untilting map $`\mathcal O_C^\flat\to\mathcal O_C`$. Fix $`\varepsilon=(1,\zeta_p,\zeta_{p^2},\dots)\in\mathcal O_C^\flat`$ given by a compatible system of $`p`$-power roots of unity with $`\zeta_p\ne1`$, and put
```math
\mu=[\varepsilon]-1,\qquad \xi=\frac{\mu}{\varphi^{-1}(\mu)}=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i .
```
Then $`\ker\theta=\xi A_{\inf}`$. Moreover $`\theta(\varphi(\xi))=p`$, the element $`\varphi(\xi)`$ generates $`\ker(\theta\circ\varphi^{-1})`$, and $`\xi`$ is distinguished: the element
```math
\delta(\xi)=\frac{\varphi(\xi)-\xi^p}{p}\in A_{\inf}
```
is a unit of $`A_{\inf}`$.
