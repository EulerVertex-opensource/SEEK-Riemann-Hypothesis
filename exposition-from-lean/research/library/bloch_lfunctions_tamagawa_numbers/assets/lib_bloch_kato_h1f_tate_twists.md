---
type: theorem
title: "Bloch–Kato groups $H^1_f$ of nonpositive Tate twists"
status: draft
source:
  kind: paper
  paper_id: bloch_lfunctions_tamagawa_numbers
  location: "§3, Example 3.9 (table, rows r < 0 and r = 0, and the sentence after it), p. 359 (PDF p. 27); definition (3.7.2), p. 353 (PDF p. 21)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`K`$ be a finite extension of $`\mathbb Q_p`$ inside an algebraic closure $`\overline{\mathbb Q}_p`$, let $`G_K=\mathrm{Gal}(\overline{\mathbb Q}_p/K)`$, and let $`I_K\subseteq G_K`$ be its inertia subgroup. Let $`\chi_{\mathrm{cyc}}\colon G_K\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character, and for $`r\in\mathbb Z`$ let $`\mathbb Q_p(r)`$ be $`\mathbb Q_p`$ with $`G_K`$ acting through $`\chi_{\mathrm{cyc}}^r`$. For a continuous finite-dimensional $`\mathbb Q_p`$-representation $`V`$ of $`G_K`$, let

```math
H^1_f(K,V)=\ker\bigl(H^1(K,V)\to H^1(K,B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V)\bigr)
```

be the Bloch–Kato finite subgroup of continuous cohomology, where $`B_{\mathrm{cris}}`$ is Fontaine's crystalline period ring. Then:

1. If $`r\le-1`$, then $`H^1_f(K,\mathbb Q_p(r))=0`$.
2. If $`r=0`$, then $`H^1_f(K,\mathbb Q_p)`$ is the unramified subgroup

```math
H^1_f(K,\mathbb Q_p)=\ker\bigl(H^1(K,\mathbb Q_p)\to H^1(I_K,\mathbb Q_p)\bigr)=\mathrm{Hom}_{\mathrm{cont}}(G_K/I_K,\mathbb Q_p),
```

so that a continuous homomorphism $`G_K\to\mathbb Q_p`$ lies in $`H^1_f(K,\mathbb Q_p)`$ if and only if it vanishes on $`I_K`$.
