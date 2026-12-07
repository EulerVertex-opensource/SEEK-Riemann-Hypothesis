---
type: theorem
title: "Adeles of a finite extension and Galois invariants"
status: draft
source:
  kind: textbook
  paper_id: cassels_global_fields
  location: "Ch. II, §14, Lemma (14.2) with its proof, p. 63-64 (scan pp. 40-41); conorm embedding (19.1)-(19.2), §19, p. 73 (scan p. 45). Galois invariants not stated in Ch. II; the idele analogue is Ch. VII (Tate), §7.1 and §7.3(a), p. 176-177 (scan p. 97)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L/K`$ be a finite extension of number fields of degree $`n`$, and let $`\mathbb A_K\subseteq\mathbb A_L`$ be the adele rings, with $`\mathbb A_K`$ embedded in $`\mathbb A_L`$ by sending $`(x_v)_v`$ to the adele whose component at each place $`w`$ of $`L`$ is $`x_v`$ for the place $`v`$ of $`K`$ below $`w`$. Then the natural map

```math
\mathbb A_K\otimes_K L\;\longrightarrow\;\mathbb A_L
```

is an isomorphism of topological rings, where $`\mathbb A_K\otimes_K L\cong\mathbb A_K^n`$ carries the product topology induced by a $`K`$-basis of $`L`$. Consequently, if $`L/K`$ is Galois with group $`G`$ acting on $`\mathbb A_L`$ through its action on $`L`$, then the $`G`$-invariants of $`\mathbb A_L`$ are exactly $`\mathbb A_K`$.
