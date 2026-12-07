---
type: theorem
title: "Compactness criterion for adelic quotients"
status: draft
source:
  kind: paper
  paper_id: borel_finiteness_properties
  location: "Theorem 5.8 with 5.7 (4), §5, p. 21-22 (PDF p. 18-19); also Theorem 5.6 (ii), p. 21 (PDF p. 18). The equivalence with k-anisotropy of the derived group in item 2 is not in the source."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a connected linear algebraic group defined over a number field $`k`$, with unipotent radical $`R_u(G)`$, and let $`G(\mathbb A_k)^1`$ be the intersection of the kernels of $`g\mapsto|\chi(g)|_{\mathbb A}`$ over all $`k`$-rational characters $`\chi`$ of $`G`$. Then $`G(k)\backslash G(\mathbb A_k)^1`$ is compact if and only if every unipotent element of $`G(k)`$ lies in $`R_u(G)`$. In particular:

1. if $`G`$ is unipotent, then $`G(k)\backslash G(\mathbb A_k)`$ is compact;
2. if $`G`$ is reductive and $`G(k)`$ has no unipotent element other than $`1`$ (equivalently, the derived group of $`G`$ is $`k`$-anisotropic), then $`G(k)\backslash G(\mathbb A_k)^1`$ is compact.
