---
type: theorem
title: "Bounded linear operators commute with the Bochner integral"
status: draft
source:
  kind: textbook
  paper_id: diestel_uhl_vector_measures
  location: "Theorem II.2.6 (Hille), §II.2 The Bochner integral, p. 47 (PDF p. 59)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`(X,\mathcal M,\mu)`$ be a measure space, let $`B`$ and $`C`$ be complex Banach spaces, and let $`T\colon B\to C`$ be a bounded complex-linear operator. If $`F\colon X\to B`$ is Bochner integrable with respect to $`\mu`$, then $`T\circ F\colon X\to C`$ is Bochner integrable with respect to $`\mu`$ and

```math
T\Bigl(\int_X F\,d\mu\Bigr)=\int_X T\bigl(F(x)\bigr)\,d\mu(x).
```

In particular, for every continuous complex-linear functional $`\varphi\colon B\to\mathbb C`$, the function $`\varphi\circ F`$ is $`\mu`$-integrable and $`\varphi\bigl(\int_XF\,d\mu\bigr)=\int_X\varphi(F(x))\,d\mu(x)`$.
