---
type: theorem
title: "Multiplication by an idele scales adelic Haar measure by its idelic norm"
status: draft
source:
  kind: textbook
  paper_id: weil_basic_number_theory
  location: "Chap. IV, §3, Proposition 3 (case n = 1) and its Corollary, pp. 73–74 (PDF pp. 90–91); finite-adele part not stated (cf. Chap. IV §1, p. 60, PDF p. 77)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`k`$ be a number field. For each place $`v`$ let $`k_v`$ be the completion and $`|\cdot|_v=\mathrm{mod}_{k_v}`$ the normalized absolute value, the factor by which multiplication scales Haar measure on $`(k_v,+)`$. Let $`\mathbb A_k`$ be the adele ring, the restricted product of the $`k_v`$ with respect to the rings of integers $`\mathcal O_v`$ at the finite places, and let $`\mathbb A_k^\times`$ be the idele group. For every idele $`a=(a_v)_v`$, the map $`x\mapsto ax`$ is a topological automorphism of the additive group of $`\mathbb A_k`$, and for every Haar measure $`\mu`$ on $`\mathbb A_k`$ and every Borel set $`X\subseteq\mathbb A_k`$,

```math
\mu(aX)=|a|_{\mathbb A}\,\mu(X),\qquad |a|_{\mathbb A}=\prod_v|a_v|_v,
```

where $`|a_v|_v=1`$ for all but finitely many $`v`$. The same holds for the ring of finite adeles $`\mathbb A_{k,f}`$ (the restricted product over the finite places only) and a finite idele $`a=(a_v)_{v\nmid\infty}`$, with the product taken over the finite places.
