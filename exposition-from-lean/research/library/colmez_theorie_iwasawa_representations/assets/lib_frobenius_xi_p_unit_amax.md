---
type: theorem
title: "$\\varphi(\\xi)$ is $p$ times a unit of $A_{\\max}$"
status: draft
source:
  kind: paper
  paper_id: colmez_theorie_iwasawa_representations
  location: "§III.2, p. 24 (PDF p. 24) (phi extends by continuity to B_max); proof of Lemme III.3.8, p. 28 (PDF p. 28) (formula for phi(omega/p) - 1) [numbering of the author's version]"
depends_on: []
uses_definitions: [lib_ainf, lib_fontaine_theta, lib_ainf_cyclotomic_elements, lib_amax_bmax]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`A_{\inf}=W(\mathcal O_C^\flat)`$ for $`C=\mathbb C_p`$, with Witt vector Frobenius $`\varphi`$, let $`\theta\colon A_{\inf}\to\mathcal O_C`$ be Fontaine's map, and let $`\xi`$ be a generator of $`\ker\theta`$ (for instance the cyclotomic element $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$, for which $`\varphi(\xi)=\sum_{i=0}^{p-1}[\varepsilon]^i`$). Let $`A_{\max}`$ be the $`p`$-adic completion of $`A_{\inf}[\xi/p]`$, and regard $`A_{\inf}\subseteq A_{\max}`$ through the canonical map. Then
```math
\varphi(\xi)=p\,v\qquad\text{for a unit }v\in A_{\max}^\times .
```
More precisely, $`\varphi(\xi)=\xi^p+p\,\delta(\xi)`$ with $`\delta(\xi)\in A_{\inf}^\times`$, and $`v=\delta(\xi)+p^{p-1}(\xi/p)^p\in A_{\inf}^\times+pA_{\max}`$. Consequently $`\varphi`$ extends uniquely to a continuous ring endomorphism of $`A_{\max}`$, with $`\varphi(\xi/p)=v`$, and then to $`B_{\max}^+=A_{\max}[1/p]`$.
