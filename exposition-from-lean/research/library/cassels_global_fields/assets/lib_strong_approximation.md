---
type: theorem
title: "Strong approximation theorem"
status: draft
source:
  kind: textbook
  paper_id: cassels_global_fields
  location: "Ch. II, §15, Theorem (Strong approximation theorem) and the equivalent form at the start of its proof, p. 67 (scan p. 42); proof completed p. 68 (scan p. 43)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`k`$ be a global field and let $`v_0`$ be a place of $`k`$. Let $`S`$ be a finite set of places of $`k`$ not containing $`v_0`$, let $`\alpha_v\in k_v`$ for $`v\in S`$, and let $`\varepsilon>0`$. Then there exists $`x\in k`$ with

```math
|x-\alpha_v|_v<\varepsilon\quad(v\in S),\qquad |x|_v\le1\quad(v\notin S\cup\{v_0\}).
```

Equivalently, $`k`$, embedded diagonally, is dense in the restricted product of the completions $`k_v`$ over all places $`v\ne v_0`$ with respect to the rings of integers $`\mathcal O_v`$ of the non-archimedean completions. In particular, if $`k`$ is a number field (take $`v_0`$ archimedean and project away the remaining archimedean components), $`k`$ is dense in its ring of finite adeles $`\mathbb A_{k,f}`$.
