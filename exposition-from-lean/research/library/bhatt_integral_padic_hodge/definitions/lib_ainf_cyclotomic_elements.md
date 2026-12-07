---
type: definition
title: "The cyclotomic elements $\\varepsilon$, $\\mu$, $\\varphi^{-1}(\\mu)$ and $\\xi$ of $A_{\\inf}$"
status: draft
source:
  kind: paper
  paper_id: bhatt_integral_padic_hodge
  location: "Example 3.16 and Proposition 3.17(iii), §3.2, p. 25 (PDF p. 25); opening paragraph of §3.3, p. 27 (PDF p. 27); tilt and A_inf: §3.1, Definition 3.1 and Lemma 3.2(i), p. 19 (PDF p. 19); phi^{-1}(mu) = [eps]^{1/p} - 1 also written in §9, p. 71 (PDF p. 71) [numbering of arXiv:1602.03148v3]"
depends_on: [lib_tilt_oc, lib_ainf]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`C=\mathbb C_p`$ with ring of integers $`\mathcal O_C`$, let $`\mathcal O_C^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$ be its tilt, and let $`A_{\inf}=W(\mathcal O_C^\flat)`$, with Teichmüller lifts $`[x]`$ and Witt vector Frobenius $`\varphi`$ (an automorphism). Fix a compatible system $`(\zeta_{p^n})_{n\ge0}`$ of primitive $`p^n`$-th roots of unity in $`\mathcal O_C`$, so $`\zeta_1=1`$, $`\zeta_p\ne1`$ and $`\zeta_{p^{n+1}}^p=\zeta_{p^n}`$, and let

```math
\varepsilon=(1,\zeta_p,\zeta_{p^2},\dots)\in\mathcal O_C^\flat
```

be the element whose $`n`$-th coordinate is the image of $`\zeta_{p^n}`$ in $`\mathcal O_C/p\mathcal O_C`$; thus $`\varepsilon^\sharp=1`$. Since $`\mathcal O_C^\flat`$ is perfect, $`\varepsilon`$ has unique $`p^n`$-th roots, and $`\varepsilon^{1/p}=(\zeta_p,\zeta_{p^2},\dots)`$; more generally $`\varepsilon^{q}\in\mathcal O_C^\flat`$ is defined for every $`q\in\mathbb Z[1/p]`$, $`q\ge0`$. Define the elements of $`A_{\inf}`$

```math
\mu=[\varepsilon]-1,\qquad \varphi^{-1}(\mu)=[\varepsilon^{1/p}]-1,\qquad \xi=\frac{\mu}{\varphi^{-1}(\mu)}=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i .
```

Here $`\xi`$ is the sum displayed on the right, and the identity $`\mu=\xi\,\varphi^{-1}(\mu)`$ holds in $`A_{\inf}`$. Applying $`\varphi`$ gives $`\varphi(\mu)=\varphi(\xi)\,\mu`$ with $`\varphi(\xi)=\sum_{i=0}^{p-1}[\varepsilon]^i`$.
