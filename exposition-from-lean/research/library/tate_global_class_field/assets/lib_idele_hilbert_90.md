---
type: theorem
title: "Cohomology of the ideles and Hilbert's Theorem 90 for ideles"
status: draft
source:
  kind: paper
  paper_id: tate_global_class_field
  location: "Ch. VII, §7.3 Proposition (b) and §7.4 Corollary (a), p. 177 (scan p. 97); setting §7.1-7.2, p. 176 (scan p. 97); notation G^v, L^v §6.1, p. 174 (scan p. 96)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L/K`$ be a finite Galois extension of number fields with group $`G`$, and let $`J_L`$ be the idele group of $`L`$, on which $`G`$ acts through its action on the places and completions of $`L`$. For each place $`v`$ of $`K`$ choose a place $`w`$ of $`L`$ above $`v`$, and let $`G_w\subseteq G`$ be its decomposition group, which acts on $`L_w^\times`$. Then for every $`q\ge1`$
```math
H^q(G,J_L)\;\cong\;\bigoplus_{v}H^q(G_w,L_w^\times),
```
the sum over all places $`v`$ of $`K`$. In particular, by Hilbert's Theorem 90 for the local extensions $`L_w/K_v`$,
```math
H^1(G,J_L)=0.
```
