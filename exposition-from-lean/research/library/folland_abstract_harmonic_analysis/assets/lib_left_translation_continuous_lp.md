---
type: proposition
title: "Left translation is continuous on L^p of a locally compact group"
status: draft
source:
  kind: textbook
  paper_id: folland_abstract_harmonic_analysis
  location: "Proposition (2.41), §2.5 Convolutions, p. 53 (PDF p. 64); L_y defined in (2.5), p. 33 (PDF p. 44)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a locally compact group with a left Haar measure $`\lambda`$, let $`1\le p<\infty`$, and let $`f\in L^p(G,\lambda)`$. For $`y\in G`$ put $`(L_yf)(x)=f(y^{-1}x)`$. Then $`L_yf\in L^p(G,\lambda)`$ with $`\|L_yf\|_p=\|f\|_p`$, and the map $`G\to L^p(G,\lambda)`$, $`y\mapsto L_yf`$, is continuous. In particular

```math
\lim_{y\to1}\|L_yf-f\|_p=0,
```

so for every $`\varepsilon>0`$ the set $`\{y\in G:\ \|L_yf-f\|_p<\varepsilon\}`$ is a neighbourhood of $`1`$ in $`G`$.
