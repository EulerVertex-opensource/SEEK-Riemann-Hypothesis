---
type: theorem
title: "Arithmetic subgroups are discrete, and finite when the group is compact at infinity"
status: draft
source:
  kind: textbook
  paper_id: platonov_algebraic_groups
  location: "Lemma 5.7 and remark after it, §5.2, p. 256 (PDF p. 135); §5.4, p. 267 (PDF p. 140); §4.7 before Thm 4.17, p. 227 (PDF p. 120); proof of Cor. 2 of Thm 4.11, §4.5, p. 210 (PDF p. 112)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a linear algebraic group defined over a number field $`k`$, let $`K`$ be an open compact subgroup of $`G(\mathbb A_{k,f})`$, and let $`x\in G(\mathbb A_{k,f})`$. Then

```math
\Gamma=G(k)\cap xKx^{-1},
```

with $`G(k)`$ embedded diagonally in $`G(\mathbb A_{k,f})`$, is an arithmetic subgroup of $`G(k)`$, and its image under the diagonal embedding $`G(k)\to G_\infty=G(k\otimes_{\mathbb Q}\mathbb R)`$ is a discrete subgroup of $`G_\infty`$. Consequently, if $`G_\infty`$ is compact, then $`\Gamma`$ is finite.
