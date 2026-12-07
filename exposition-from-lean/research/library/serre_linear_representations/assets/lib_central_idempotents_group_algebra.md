---
type: theorem
title: "Central idempotents of a complex group algebra"
status: draft
source:
  kind: textbook
  paper_id: serre_linear_representations
  location: "§6.3, Propositions 12-13 and Exercise 6.4, p. 50 (PDF p. 57); §2.6, Theorem 8(ii), p. 21 (PDF p. 29); §2.1, Proposition 1(ii), p. 10 (PDF p. 18)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a finite group of order $`|G|`$, and let $`\chi_1,\dots,\chi_h`$ be the distinct irreducible complex characters of $`G`$, of degrees $`n_i=\chi_i(1)`$. For each $`i`$ put

```math
e_i=\frac{n_i}{|G|}\sum_{g\in G}\overline{\chi_i(g)}\,g\ \in\mathbb C[G],
```

where $`\overline{\chi_i(g)}=\chi_i(g^{-1})`$. Then each $`e_i`$ lies in the centre of $`\mathbb C[G]`$, and

```math
e_i^2=e_i,\qquad e_ie_j=0\ (i\ne j),\qquad e_1+\dots+e_h=1.
```

The elements $`e_1,\dots,e_h`$ form a basis of the centre of $`\mathbb C[G]`$. Consequently the idempotents of the centre of $`\mathbb C[G]`$ are exactly the sums $`\sum_{i\in S}e_i`$ for subsets $`S\subseteq\{1,\dots,h\}`$. For every linear representation $`\rho`$ of $`G`$ on a finite-dimensional complex vector space $`V`$, the operator $`\rho(e_i)=\frac{n_i}{|G|}\sum_g\overline{\chi_i(g)}\rho(g)`$ is the projection of $`V`$ onto its isotypic component of type $`\chi_i`$, along the sum of the other isotypic components.
