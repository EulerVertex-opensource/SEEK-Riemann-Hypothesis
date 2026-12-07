---
type: theorem
title: "Reciprocity law for Brauer classes and the invariant of a cup product"
status: draft
source:
  kind: textbook
  paper_id: tate_global_class_field
  location: "Part 1: Ch. VII, §9.6 (13), p. 185 (scan p. 101); §9.7, p. 186 (scan p. 102); Theorem B, §10.2, p. 188 (scan p. 103); §11.2 (bis), p. 196 (scan p. 107). Part 2: Ch. VII, §10.3 Lemma, p. 189 (scan p. 103) and §10.4 display (1), p. 191 (scan p. 104), both resting on Ch. VI (Serre), §2.3 Proposition 1, p. 140 (scan p. 79) and §2.9, p. 145 (scan p. 81)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field. For each place $`v`$ of $`K`$ let $`\mathrm{inv}_v\colon\mathrm{Br}(K_v)\to\mathbb Q/\mathbb Z`$ be the local invariant, an isomorphism onto $`\mathbb Q/\mathbb Z`$ for $`v`$ finite, onto $`\tfrac12\mathbb Z/\mathbb Z`$ for $`v`$ real, and zero for $`v`$ complex. Let $`\mathrm{Art}_v\colon K_v^\times\to\mathrm{Gal}(K_v^{\mathrm{ab}}/K_v)`$ be the local reciprocity map; at a real place it sends negative numbers to complex conjugation and positive numbers to the identity.

1. The sequence

   $`\displaystyle 0\longrightarrow\mathrm{Br}(K)\longrightarrow\bigoplus_v\mathrm{Br}(K_v)\xrightarrow{\ \sum_v\mathrm{inv}_v\ }\mathbb Q/\mathbb Z\longrightarrow0,`$

   whose first map is given by restriction to the completions, is exact. In particular $`\sum_v\mathrm{inv}_v(c_v)=0`$ for every $`c\in\mathrm{Br}(K)`$, where $`c_v`$ is the image of $`c`$ in $`\mathrm{Br}(K_v)`$.

2. For every place $`v`$, every continuous character $`\chi\colon\mathrm{Gal}(\overline{K_v}/K_v)\to\mathbb Q/\mathbb Z`$ and every $`a\in K_v^\times`$,

```math
\mathrm{inv}_v(a\cup\delta\chi)=\chi\bigl(\mathrm{Art}_v(a)\bigr),
```

where $`\delta\chi\in H^2(\mathrm{Gal}(\overline{K_v}/K_v),\mathbb Z)`$ is the image of $`\chi`$ under the connecting homomorphism of $`0\to\mathbb Z\to\mathbb Q\to\mathbb Q/\mathbb Z\to0`$, and $`a\cup\delta\chi`$ lies in $`H^2(\mathrm{Gal}(\overline{K_v}/K_v),\overline{K_v}^{\times})=\mathrm{Br}(K_v)`$.
