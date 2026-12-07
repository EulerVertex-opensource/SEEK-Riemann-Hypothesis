---
type: theorem
title: "Module of an element of $\\mathrm{GL}_n$ of the finite adeles"
status: draft
source:
  kind: textbook
  paper_id: weil_basic_number_theory
  location: "Full-adele version: Chap. IV, §3, Proposition 3, pp. 73–74 (PDF pp. 90–91); splitting of k_A: Chap. IV, §1, p. 60 (PDF p. 77); Lemma 2 of Chap. I, §2, p. 3 (PDF p. 20); finite-adele statement itself not in the source"
depends_on: [lib_module_linear_automorphism_det, lib_module_idele_multiplication]
uses_definitions: [lib_module_locally_compact_ring]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`k`$ be a number field, let $`\mathbb A_{k,f}`$ be its ring of finite adeles (the restricted product of the completions $`k_v`$ at the finite places $`v`$ with respect to their rings of integers $`\mathcal O_v`$), and let $`n\ge1`$. For an idele $`u=(u_v)_v\in\mathbb A_{k,f}^\times`$ put $`|u|_{\mathbb A_f}=\prod_{v\nmid\infty}|u_v|_v`$, where $`|\cdot|_v=\mathrm{mod}_{k_v}`$ is the normalized absolute value and almost all factors equal $`1`$. Let $`\mu`$ be a Haar measure on the additive group $`\mathbb A_{k,f}^n`$.

For every $`a\in\mathrm{GL}_n(\mathbb A_{k,f})`$ the map $`x\mapsto ax`$ is a topological automorphism of $`\mathbb A_{k,f}^n`$, and for every Borel set $`X\subseteq\mathbb A_{k,f}^n`$,

```math
\mu(aX)=|\det a|_{\mathbb A_f}\,\mu(X).
```

Equivalently, the image measure of $`\mu`$ under $`x\mapsto ax`$ is $`|\det a|_{\mathbb A_f}^{-1}\,\mu`$.
