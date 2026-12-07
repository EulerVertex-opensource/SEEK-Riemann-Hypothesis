---
type: theorem
title: "Total ramification of p in the p-power cyclotomic field"
status: draft
source:
  kind: textbook
  paper_id: washington_cyclotomic_fields
  location: "k=1: Proposition 1.2 and Lemma 1.4, Ch. 1, pp. 1-2 (PDF pp. 15-16); general k: Exercise 1.1, p. 7 (PDF p. 21), Theorem 2.6, p. 11 (PDF p. 25), proof of Prop. 2.1, p. 9 (PDF p. 23), and p. 15 (PDF p. 29)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\ell`$ be a prime, let $`k\ge1`$, and let $`\zeta`$ be a primitive $`\ell^k`$-th root of unity. The ring of integers of $`\mathbb Q(\zeta)`$ is $`\mathbb Z[\zeta]`$, the ideal $`(1-\zeta)`$ is prime, and

```math
\ell\,\mathbb Z[\zeta]=(1-\zeta)^{\varphi(\ell^k)},\qquad \varphi(\ell^k)=[\mathbb Q(\zeta):\mathbb Q].
```

Thus $`\ell`$ is totally ramified in $`\mathbb Q(\zeta)`$, and the inertia group of the prime $`(1-\zeta)`$ is all of $`\mathrm{Gal}(\mathbb Q(\zeta)/\mathbb Q)`$.
