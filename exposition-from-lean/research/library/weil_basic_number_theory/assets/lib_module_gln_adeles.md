---
type: theorem
title: "Module of an element of $\\mathrm{GL}_n$ of the adeles"
status: draft
source:
  kind: textbook
  paper_id: weil_basic_number_theory
  location: "Chap. IV, §3, Proposition 3, p. 73 (PDF p. 90), with |a|_A defined just above it; proof ends p. 74 (PDF p. 91); |x|_v = mod_{k_v}(x): Chap. III, §1, p. 44 (PDF p. 61)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`k`$ be a number field and let $`\mathbb A_k`$ be its adele ring, the restricted product of the completions $`k_v`$ over all places $`v`$ with respect to the rings of integers $`\mathcal O_v`$ at the finite places. For each place $`v`$ let $`|\cdot|_v=\mathrm{mod}_{k_v}`$ be the normalized absolute value, the factor by which multiplication scales Haar measure on $`(k_v,+)`$; thus $`|z|_v=|z|^2`$ at a complex place and $`|z|_v=|z|`$ at a real place. For an idele $`u=(u_v)_v\in\mathbb A_k^\times`$ put $`|u|_{\mathbb A}=\prod_v|u_v|_v`$, where almost all factors equal $`1`$.

Let $`n`$ be a finite index set and let $`\mu`$ be a Haar measure on the additive group $`\mathbb A_k^n`$. For every $`a\in\mathrm{GL}_n(\mathbb A_k)`$ the map $`x\mapsto ax`$ is a topological automorphism of $`\mathbb A_k^n`$, $`\det a`$ is an idele, and for every Borel set $`X\subseteq\mathbb A_k^n`$,

```math
\mu(aX)=|\det a|_{\mathbb A}\,\mu(X).
```

Equivalently, the image measure of $`\mu`$ under $`x\mapsto ax`$ is $`|\det a|_{\mathbb A}^{-1}\,\mu`$, so that $`\int_{\mathbb A_k^n}F(ax)\,d\mu(x)=|\det a|_{\mathbb A}^{-1}\int_{\mathbb A_k^n}F(x)\,d\mu(x)`$ for every Borel function $`F\colon\mathbb A_k^n\to[0,\infty]`$.
