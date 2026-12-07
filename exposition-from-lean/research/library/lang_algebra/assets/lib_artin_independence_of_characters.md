---
type: theorem
title: "Artin's theorem on linear independence of characters"
status: draft
source:
  kind: textbook
  paper_id: lang_algebra
  location: "Theorem 4.1 (Artin), Ch. VI §4, p. 283 (PDF p. 297); definitions on pp. 282-283 (PDF pp. 296-297)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a monoid and let $`K`$ be a field. A character of $`G`$ in $`K`$ is a monoid homomorphism $`\chi\colon G\to K^\times`$ into the multiplicative group of $`K`$. Let $`\chi_1,\dots,\chi_n`$ be pairwise distinct characters of $`G`$ in $`K`$. Then $`\chi_1,\dots,\chi_n`$ are linearly independent over $`K`$: if $`a_1,\dots,a_n\in K`$ satisfy

```math
a_1\chi_1(x)+\dots+a_n\chi_n(x)=0\qquad\text{for all }x\in G,
```

then $`a_1=\dots=a_n=0`$.
