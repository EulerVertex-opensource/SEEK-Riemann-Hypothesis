---
type: theorem
title: "Finite volume of adelic quotients of reductive and unitary groups"
status: draft
source:
  kind: paper
  paper_id: borel_finiteness_properties
  location: "Theorem 5.8 with 5.7 (4), §5, p. 21-22 (PDF p. 18-19); discreteness of G_k: §1.2, p. 7 (PDF p. 4). The unitary-group paragraph is not in the source."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a connected reductive group defined over a number field $`E`$, let $`X_E(G)`$ be the group of $`E`$-rational characters of $`G`$, and put

```math
G(\mathbb A_E)^1=\bigcap_{\chi\in X_E(G)}\ker\bigl(g\mapsto|\chi(g)|_{\mathbb A_E}\bigr),
```

where $`|\cdot|_{\mathbb A_E}`$ is the idelic norm. Then $`G(E)`$ is a discrete subgroup of $`G(\mathbb A_E)^1`$, and the quotient $`G(E)\backslash G(\mathbb A_E)^1`$ has finite volume for the quotient of a Haar measure on $`G(\mathbb A_E)^1`$ by counting measure on $`G(E)`$.

In particular, let $`L/E`$ be a quadratic extension of number fields, let $`V`$ be a finite-dimensional $`L`$-vector space with a nondegenerate hermitian form relative to $`L/E`$, and let $`U(V)`$ be its unitary group, a connected reductive group over $`E`$. Every $`E`$-rational character of $`U(V)`$ factors through $`\det\colon U(V)\to U_1=\ker(N_{L/E}\colon R_{L/E}\mathbb G_m\to\mathbb G_m)`$, and the anisotropic torus $`U_1`$ has no nontrivial $`E`$-rational character, so $`U(V)(\mathbb A_E)^1=U(V)(\mathbb A_E)`$. Here $`R_{L/E}`$ denotes Weil restriction from $`L`$ to $`E`$. Hence $`U(V)(E)\backslash U(V)(\mathbb A_E)`$ has finite volume.
