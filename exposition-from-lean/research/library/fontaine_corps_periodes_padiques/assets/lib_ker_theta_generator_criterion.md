---
type: theorem
title: "Generators of the kernel of $\\theta$ on $A_{\\inf}$"
status: draft
source:
  kind: paper
  paper_id: fontaine_corps_periodes_padiques
  location: "n° 5.1.2, p. 90 (PDF p. 33); also n° 2.3.3, p. 78 (PDF p. 21) (principality, equivalent criterion on x_1); example ξ = p − [u_0] in n° 4.3.1-4.3.2, p. 87 (PDF p. 30)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`C=\mathbb C_p`$ be the completion of an algebraic closure $`\overline{\mathbb Q}_p`$, with ring of integers $`\mathcal O_C`$, and let $`\mathcal O_C^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$, with $`x\mapsto x^\sharp\in\mathcal O_C`$ the usual multiplicative map. Let $`A_{\inf}=W(\mathcal O_C^\flat)`$ be its ring of $`p`$-typical Witt vectors, with Teichmüller lifts $`[x]`$, and let $`\theta\colon A_{\inf}\to\mathcal O_C`$ be Fontaine's surjective ring homomorphism $`\sum_{n\ge0}p^n[x_n]\mapsto\sum_{n\ge0}p^nx_n^\sharp`$. Let $`v^\flat`$ be the valuation on $`\mathcal O_C^\flat`$ given by $`v^\flat(x)=v_p(x^\sharp)`$, where $`v_p(p)=1`$. Then an element $`a\in\ker\theta`$ generates the ideal $`\ker\theta`$ if and only if its image $`\bar a`$ in $`\mathcal O_C^\flat=A_{\inf}/pA_{\inf}`$ satisfies $`v^\flat(\bar a)=1`$. In particular $`\ker\theta`$ is principal, generated for instance by $`[p^\flat]-p`$, where $`p^\flat\in\mathcal O_C^\flat`$ is any element with $`(p^\flat)^\sharp=p`$.
