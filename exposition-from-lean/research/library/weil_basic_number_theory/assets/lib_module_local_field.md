---
type: theorem
title: "Module of multiplication on a local field and on finite products"
status: draft
source:
  kind: textbook
  paper_id: weil_basic_number_theory
  location: "Chap. I, §2, p. 3 (PDF 20), formula (2) and Lemma 2; p. 4 (PDF 21), ℝ/ℂ values and Proposition 1; §4, Theorem 6 and Definition 3, pp. 12–13 (PDF 29–30)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a non-discrete locally compact field and let $`\mu`$ be a Haar measure on the additive group of $`K`$. For $`x\in K^\times`$ the map $`y\mapsto xy`$ is a topological automorphism of $`(K,+)`$, and there is a real number $`\mathrm{mod}_K(x)>0`$, the module of $`x`$, such that $`\mu(xX)=\mathrm{mod}_K(x)\,\mu(X)`$ for every Borel set $`X\subseteq K`$; put $`\mathrm{mod}_K(0)=0`$. The module does not depend on the choice of $`\mu`$ and is multiplicative.

If $`K=\mathbb R`$, then $`\mathrm{mod}_K(x)=|x|`$; if $`K=\mathbb C`$, then $`\mathrm{mod}_K(x)=|x|^2`$. If $`K`$ is non-archimedean, with ring of integers $`\mathcal O`$, normalized discrete valuation $`v`$ and residue field of $`q`$ elements, then

```math
\mathrm{mod}_K(x)=q^{-v(x)}\qquad(x\in K^\times).
```

More generally, if $`K_1,\dots,K_m`$ are non-discrete locally compact fields and $`x=(x_1,\dots,x_m)\in\prod_i K_i^\times`$, then multiplication by $`x`$ on the additive group of $`\prod_i K_i`$ multiplies its Haar measure by $`\prod_{i=1}^m\mathrm{mod}_{K_i}(x_i)`$.
