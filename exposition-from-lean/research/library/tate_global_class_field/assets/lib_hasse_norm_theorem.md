---
type: theorem
title: "Hasse norm theorem"
status: draft
source:
  kind: paper
  paper_id: tate_global_class_field
  location: "Ch. VII, §9.6 (Consequence), p. 185 (scan p. 101); notation L^v: §6.1, p. 174 (scan p. 96)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L/K`$ be a cyclic extension of number fields, and let $`x\in K^\times`$. For each place $`v`$ of $`K`$, archimedean or not, choose a place $`w`$ of $`L`$ above $`v`$ and let $`L_w/K_v`$ be the extension of completions. Then $`x`$ is a norm from $`L`$, that is, $`x=N_{L/K}(z)`$ for some $`z\in L^\times`$, if and only if for every place $`v`$ of $`K`$ the image of $`x`$ in $`K_v^\times`$ lies in $`N_{L_w/K_v}(L_w^\times)`$.
