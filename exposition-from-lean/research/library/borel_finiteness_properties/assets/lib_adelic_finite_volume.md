---
type: theorem
title: "Finite volume of adelic quotients"
status: draft
source:
  kind: paper
  paper_id: borel_finiteness_properties
  location: "Theorem 5.8 with 5.7 (4), §5, p. 21-22 (PDF p. 18-19); special case X_k(G)=1: Theorem 5.6 (i), p. 21 (PDF p. 18); discreteness of G_k: §1.2, p. 7 (PDF p. 4)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a connected linear algebraic group defined over a number field $`k`$, let $`X_k(G)`$ be the group of $`k`$-rational characters of $`G`$, and put

```math
G(\mathbb A_k)^1=\bigcap_{\chi\in X_k(G)}\ker\bigl(g\mapsto|\chi(g)|_{\mathbb A}\bigr),
```

where $`|\cdot|_{\mathbb A}`$ is the idelic norm. Then $`G(k)`$ is a discrete subgroup of $`G(\mathbb A_k)^1`$ and the quotient $`G(k)\backslash G(\mathbb A_k)^1`$ carries a finite $`G(\mathbb A_k)^1`$-invariant measure. In particular, if $`X_k(G)`$ is trivial, then $`G(k)\backslash G(\mathbb A_k)`$ has finite volume for the quotient of a Haar measure on $`G(\mathbb A_k)`$ by counting measure on $`G(k)`$.
