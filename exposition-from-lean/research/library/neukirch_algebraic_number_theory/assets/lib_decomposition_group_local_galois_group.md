---
type: theorem
title: "Decomposition group as local Galois group"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. II, Prop. (9.6) and the paragraph before it, p. 170 (PDF p. 185); Def. (9.2), p. 167 (PDF p. 182); L_w = LK_v: Ch. II, §8, p. 161 (PDF p. 176)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L/K`$ be a finite Galois extension of number fields with group $`G`$, let $`v`$ be a place of $`K`$ and $`w`$ a place of $`L`$ above $`v`$, with completions $`L_w\supseteq K_v`$. Let $`G_w=\{\sigma\in G: w\circ\sigma=w\}`$ be the decomposition group. Then $`L_w/K_v`$ is Galois, every $`\sigma\in\mathrm{Gal}(L_w/K_v)`$ maps $`L`$ into itself, and restriction $`\sigma\mapsto\sigma|_L`$ is an isomorphism

```math
\mathrm{Gal}(L_w/K_v)\;\xrightarrow{\ \sim\ }\;G_w.
```
