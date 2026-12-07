---
type: theorem
title: "Weak approximation for rational groups, in particular unitary groups"
status: draft
source:
  kind: textbook
  paper_id: platonov_algebraic_groups
  location: "§7.1, Proposition 7.3, p. 402 (PDF p. 208), and Proposition 7.4 with (7.2), p. 403 (PDF p. 208), proof continued on p. 404 (PDF p. 209). Weak approximation definition (1), p. 399 (PDF p. 206)."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a connected linear algebraic group defined over a number field $`k`$ whose underlying variety is $`k`$-rational. Then $`G`$ has weak approximation with respect to every finite set $`S`$ of places of $`k`$: the image of $`G(k)`$ under the diagonal embedding is dense in

```math
\prod_{v\in S}G(k_v),
```

each $`G(k_v)`$ carrying its $`v`$-adic topology. This applies to the unitary group $`U(h)`$ of a non-degenerate hermitian form $`h`$ on a finite-dimensional vector space over a quadratic extension $`L/k`$: the Cayley transform $`X\mapsto(1-X)(1+X)^{-1}`$ is a $`k`$-birational isomorphism between $`U(h)`$ and the vector space of $`h`$-skew-hermitian endomorphisms, so $`U(h)`$ is $`k`$-rational.
