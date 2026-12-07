---
type: theorem
title: "Galois action on Gauss sums"
status: draft
source:
  kind: textbook
  paper_id: ireland_classical_introduction
  location: "Prop. 8.2.1, §8.2, p. 91 (PDF p. 105); proof of Prop. 14.3.1, §14.3, p. 208 (PDF p. 222); proof of Lemma 8, §14.4, p. 214 (PDF p. 228). No single statement of the general formula"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`\zeta_p\in\mathbb C`$ be a primitive $`p`$-th root of unity, and let $`\chi`$ be a nontrivial character of $`(\mathbb Z/p\mathbb Z)^\times`$ of order $`m`$ (so $`m\mid p-1`$), extended to $`\mathbb Z/p\mathbb Z`$ by $`\chi(0)=0`$. Let $`\zeta_m=e^{2\pi i/m}`$, choose a primitive $`mp`$-th root of unity $`\zeta_{mp}`$, and let
```math
g(\chi)=\sum_{t\in\mathbb Z/p\mathbb Z}\chi(t)\,\zeta_p^{t}\in\mathbb Q(\zeta_m,\zeta_p)=\mathbb Q(\zeta_{mp})
```
be the Gauss sum. Let $`\sigma\in\mathrm{Gal}(\mathbb Q(\zeta_{mp})/\mathbb Q)`$, and let $`a`$ and $`b`$ be integers, prime to $`m`$ and to $`p`$ respectively, with $`\sigma(\zeta_m)=\zeta_m^a`$ and $`\sigma(\zeta_p)=\zeta_p^b`$. Then
```math
\sigma\bigl(g(\chi)\bigr)=\chi(b)^{-a}\,g(\chi^a)=\overline{\chi^a(b)}\,g(\chi^a).
```
