---
type: theorem
title: "Basic properties of the Bochner integral and dominated convergence"
status: draft
source:
  kind: textbook
  paper_id: diestel_uhl_vector_measures
  location: "Ch. II: Def. II.1.1 and Thm II.1.2 (Pettis), pp. 41-42; Def. II.2.1, Thms II.2.2, II.2.3, II.2.4(ii), pp. 44-46 (PDF pp. 53-58)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`(X,\mathcal M,\mu)`$ be a measure space and let $`B`$ be a complex Banach space. A function $`F\colon X\to B`$ is strongly $`\mu`$-measurable if it is the $`\mu`$-almost everywhere limit of a sequence of $`\mu`$-simple functions.

1. (Measurability.) Let $`X`$ be a topological space with $`\mathcal M`$ its Borel $`\sigma`$-algebra. A Borel measurable function $`F\colon X\to B`$ whose range $`F(X)`$ is separable is strongly $`\mu`$-measurable; in particular this holds for every continuous $`F`$ when $`X`$ is second countable. If $`\varphi\colon X\to\mathbb C`$ and $`F\colon X\to B`$ are strongly $`\mu`$-measurable, then so is $`x\mapsto\varphi(x)F(x)`$, and so is $`x\mapsto\|F(x)\|`$.

2. (Bochner integrability, norm inequality, linearity.) A strongly $`\mu`$-measurable $`F`$ is Bochner integrable if and only if $`\int_X\|F\|\,d\mu<\infty`$. For Bochner integrable $`F`$,

   $`\displaystyle \Bigl\|\int_XF\,d\mu\Bigr\|\le\int_X\|F\|\,d\mu .`$

   The Bochner integrable functions form a complex vector space and $`F\mapsto\int_XF\,d\mu`$ is complex linear on it.

3. (Dominated convergence.) Let $`F_k\colon X\to B`$ $`(k\ge1)`$ be strongly $`\mu`$-measurable, let $`F\colon X\to B`$ satisfy $`F_k(x)\to F(x)`$ for $`\mu`$-almost every $`x`$, and let $`g\colon X\to[0,\infty)`$ be $`\mu`$-integrable with $`\|F_k(x)\|\le g(x)`$ for every $`k`$ and $`\mu`$-almost every $`x`$. Then $`F`$ and every $`F_k`$ are Bochner integrable, $`\int_X\|F_k-F\|\,d\mu\to0`$, and

   $`\displaystyle \int_XF_k\,d\mu\longrightarrow\int_XF\,d\mu\quad\text{in }B .`$
