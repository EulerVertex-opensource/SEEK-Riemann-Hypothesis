---
type: theorem
title: "Regular representations are unitary and strongly continuous"
status: draft
source:
  kind: textbook
  paper_id: folland_abstract_harmonic_analysis
  location: "§3.1 Unitary Representations, pp. 67-69 (PDF pp. 78-80), unnumbered text; uses Prop. (2.41), p. 53, and unimodularity, p. 47"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a locally compact group with left Haar measure $`\lambda`$ and modular function $`\Delta`$. On the Hilbert space $`L^2(G,\lambda)`$ define, for $`y\in G`$,

```math
(L(y)f)(x)=f(y^{-1}x),\qquad(R(y)f)(x)=\Delta(y)^{1/2}f(xy).
```

Then $`L`$ and $`R`$ are unitary representations of $`G`$ on $`L^2(G,\lambda)`$: each $`L(y)`$ and $`R(y)`$ is a unitary operator, $`y\mapsto L(y)`$ and $`y\mapsto R(y)`$ are homomorphisms, and they are continuous for the strong operator topology, that is, $`y\mapsto L(y)f`$ and $`y\mapsto R(y)f`$ are continuous maps $`G\to L^2(G,\lambda)`$ for every $`f`$. If $`G`$ is unimodular, then $`\lambda`$ is also a right Haar measure and $`(R(y)f)(x)=f(xy)`$.
