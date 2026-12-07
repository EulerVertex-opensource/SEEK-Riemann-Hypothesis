---
type: theorem
title: "Frobenius and Galois action on Fontaine's element t in A_max"
status: draft
source:
  kind: paper
  paper_id: colmez_theorie_iwasawa_representations
  location: "§III.1, p. 24 (PDF p. 24) (t = log[eps], sigma(t) = chi(sigma)t); §III.2, p. 24 (PDF p. 24) (t in B_max, phi(t) = pt); Lemme III.3.9 and proof, pp. 28-29 (PDF pp. 28-29) (t/([eps]-1) in 1 + pA_max, so t in A_max) [numbering of the author's version]"
depends_on: []
uses_definitions: [lib_amax_bmax, lib_ainf_cyclotomic_elements]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`G_{\mathbb Q_p}=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, let $`\chi\colon G_{\mathbb Q_p}\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character, and let $`A_{\max}`$ be [Colmez's ring](../definitions/lib_amax_bmax.md), with its Frobenius $`\varphi`$ and its action of $`G_{\mathbb Q_p}`$ by $`\mathbb Z_p`$-algebra endomorphisms. Let $`\varepsilon=(1,\zeta_p,\zeta_{p^2},\dots)`$ be the [cyclotomic element](../../bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) of $`\mathcal O_C^\flat`$ and let

```math
t=\log[\varepsilon]=\sum_{n\ge1}(-1)^{n+1}\frac{([\varepsilon]-1)^n}{n},
```

a series that converges in $`A_{\max}`$. Then, in $`A_{\max}`$,

```math
\varphi(t)=p\,t\qquad\text{and}\qquad g(t)=\chi(g)\,t\quad\text{for every }g\in G_{\mathbb Q_p},
```

where $`\chi(g)\in\mathbb Z_p`$ acts through the structure map $`\mathbb Z_p\to A_{\max}`$.
