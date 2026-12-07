---
type: theorem
title: "Sah's lemma"
status: draft
source:
  kind: paper
  paper_id: sah_automorphisms_finite_groups
  location: "proof of Proposition 2.7(b), §2, p. 60 (PDF p. 14): for any group and any left module, multiplication by a central element induces the identity on H^q, so γ−1 annihilates H^1 (stated there as well known); the cocycle identity (γ−1)x(g)=(g−1)x(γ) and the explicit coboundary are a one-line computation not written in the source"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a group and $`M`$ a left $`\mathbb Z[G]`$-module. Let $`x\colon G\to M`$ be a $`1`$-cocycle, that is,

```math
x(hk)=x(h)+h\cdot x(k)\qquad\text{for all }h,k\in G .
```

If $`\gamma`$ lies in the center of $`G`$, then for every $`g\in G`$,

```math
(\gamma-1)\cdot x(g)=(g-1)\cdot x(\gamma).
```

Consequently $`\gamma-1`$ annihilates $`H^1(G,M)`$: the cocycle $`(\gamma-1)x`$ is the coboundary $`g\mapsto(g-1)\cdot x(\gamma)`$.
