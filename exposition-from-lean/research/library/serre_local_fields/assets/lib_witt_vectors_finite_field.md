---
type: theorem
title: "Witt vectors of a perfect field and of a finite field"
status: draft
source:
  kind: textbook
  paper_id: serre_local_fields
  location: "Ch. II, §5, Th. 3, p. 36 (PDF p. 44), with proof pp. 39-40 (PDF pp. 47-48); Ch. II, §6, Th. 8 and Cor., p. 43 (PDF p. 51); unramified case: Ch. III, §5, Th. 2 and Remark 1, pp. 54-55 (PDF pp. 61-62); rank: Ch. II, §5, p. 36 (PDF p. 44)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`k`$ be a perfect field of characteristic $`p`$, and let $`W(k)`$ be the ring of $`p`$-typical Witt vectors of $`k`$. Then $`W(k)`$ is a complete discrete valuation ring of characteristic $`0`$ whose maximal ideal is $`pW(k)`$ and whose residue field is $`k`$. Up to unique isomorphism inducing the identity on residue fields, it is the only complete discrete valuation ring with these properties, and $`W(\mathbb F_p)=\mathbb Z_p`$.

For a finite field $`k=\mathbb F_{p^f}`$ with $`f\ge1`$, the ring $`W(\mathbb F_{p^f})`$ is the ring of integers of the unramified extension of $`\mathbb Q_p`$ of degree $`f`$. In particular $`W(\mathbb F_{p^f})`$ is a free $`\mathbb Z_p`$-module of rank $`f`$.
