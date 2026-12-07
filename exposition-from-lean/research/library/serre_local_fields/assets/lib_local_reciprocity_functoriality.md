---
type: theorem
title: "Functoriality of the local reciprocity map"
status: draft
source:
  kind: textbook
  paper_id: serre_local_fields
  location: "Ch. XIII, §4, Props. 10-12, p. 197 (PDF p. 202); limit form: Ch. XI, §3, 'The symbol (a, */E)', diagrams (1)* and (3), p. 171 (PDF p. 177)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a nonarchimedean local field (a field complete for a discrete valuation with finite residue field) and $`K^s`$ a separable closure of $`K`$. For each finite extension $`L`$ of $`K`$ inside $`K^s`$, let $`L^{\mathrm{ab}}\subseteq K^s`$ be the maximal abelian extension of $`L`$ and let

```math
\mathrm{Art}_L\colon L^\times\to\mathrm{Gal}(L^{\mathrm{ab}}/L)
```

be the local reciprocity map, all taken with the same normalization of local class field theory. Then the following hold.

1. (Norm.) If $`L\supseteq K`$ is a finite extension inside $`K^s`$, then $`K^{\mathrm{ab}}\subseteq L^{\mathrm{ab}}`$, and for every $`x\in L^\times`$

   $`\displaystyle \mathrm{Art}_K\bigl(N_{L/K}(x)\bigr)=\mathrm{Art}_L(x)\big|_{K^{\mathrm{ab}}}.`$

2. (Isomorphisms.) Let $`K'`$ be another nonarchimedean local field with separable closure $`K'^s`$, and let $`\sigma\colon K^s\to K'^s`$ be a field isomorphism with $`\sigma(K)=K'`$. Then $`\sigma(K^{\mathrm{ab}})=K'^{\mathrm{ab}}`$, and for every $`x\in K^\times`$

```math
\mathrm{Art}_{K'}\bigl(\sigma(x)\bigr)=\sigma\circ\mathrm{Art}_K(x)\circ\sigma^{-1}.
```

In particular, for a finite extension $`L`$ of $`K`$ inside $`K^s`$ and $`\sigma\in\mathrm{Gal}(K^s/K)`$, one has $`\mathrm{Art}_{\sigma L}(\sigma x)=\sigma\,\mathrm{Art}_L(x)\,\sigma^{-1}`$ for $`x\in L^\times`$.
