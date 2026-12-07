---
type: theorem
title: "Bruhat functions for proper actions"
status: draft
source:
  kind: textbook
  paper_id: bourbaki_integration
  location: "Ch. VII, §2, No. 4, Proposition 8, pp. INT VII.36-37 (PDF pp. 42-43); f^♭ defined in No. 2, formula (3), p. VII.30 (PDF p. 36); group case: No. 5, p. VII.39 (PDF p. 45) and remark d) after Theorem 2, p. VII.42 (PDF p. 48)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`H`$ be a locally compact group with a right Haar measure $`\nu`$, and let $`H`$ act continuously and properly on a locally compact Hausdorff space $`X`$ whose orbit space $`X/H`$ is paracompact (for example, $`X`$ $`\sigma`$-compact). Then there exists a continuous function $`w\colon X\to[0,\infty)`$ such that, for every compact set $`C\subseteq X`$, the intersection of the support of $`w`$ with the saturation $`HC`$ is compact, and

```math
\int_H w(hx)\,d\nu(h)=1\qquad\text{for every }x\in X.
```

Such a function is called a Bruhat function for the action. In particular, for a closed subgroup $`H`$ of a locally compact group $`G`$ acting by left translation, there is a continuous $`w\ge 0`$ on $`G`$ with $`\int_H w(hx)\,d\nu(h)=1`$ for all $`x\in G`$.
