---
type: theorem
title: "Galois group of a cyclotomic field"
status: draft
source:
  kind: textbook
  paper_id: washington_cyclotomic_fields
  location: "Theorem 2.5, Chapter 2, p. 11 (PDF p. 25); irreducibility of the cyclotomic polynomial stated on p. 12 (PDF p. 26)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge1`$ be an integer and let $`\zeta_n`$ be a primitive $`n`$-th root of unity. The $`n`$-th cyclotomic polynomial is irreducible over $`\mathbb Q`$, so $`[\mathbb Q(\zeta_n):\mathbb Q]=\varphi(n)`$, and the map

```math
(\mathbb Z/n\mathbb Z)^\times\longrightarrow\mathrm{Gal}(\mathbb Q(\zeta_n)/\mathbb Q),\qquad a\longmapsto\sigma_a,\quad \sigma_a(\zeta_n)=\zeta_n^{a},
```

is a group isomorphism.
