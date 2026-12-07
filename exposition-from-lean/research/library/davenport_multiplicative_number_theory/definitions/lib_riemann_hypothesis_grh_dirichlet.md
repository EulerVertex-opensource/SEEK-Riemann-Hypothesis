---
type: definition
title: >-
  The Riemann hypothesis and the generalized Riemann hypothesis for Dirichlet
  $L$-functions
status: draft
source:
  kind: textbook
  paper_id: davenport_multiplicative_number_theory
  location: to be located when the source is imported
depends_on: []
tags:
  - grh-lean
  - cited-standard
---

## Statement

Let $`\zeta(s)`$ be the Riemann zeta function, $`\zeta(s)=\sum_{n\ge1}n^{-s}`$ for $`\mathrm{Re}s>1`$, continued meromorphically to $`\mathbb C`$ with a single simple pole at $`s=1`$. For an integer $`q\ge1`$ and a Dirichlet character $`\chi`$ modulo $`q`$, let $`L(s,\chi)=\sum_{n\ge1}\chi(n)n^{-s}`$ for $`\mathrm{Re}s>1`$, continued meromorphically to $`\mathbb C`$; it is entire unless $`\chi`$ is the principal character $`\chi_0`$ modulo $`q`$, in which case its only pole is a simple pole at $`s=1`$. The open strip $`0<\mathrm{Re}s<1`$ is the critical strip and the line $`\mathrm{Re}s=\tfrac12`$ is the critical line. The zeros of $`\zeta(s)`$ at $`s=-2,-4,-6,\ldots`$ are its trivial zeros.

1. The Riemann hypothesis (RH) is the proposition that every zero $`\rho`$ of $`\zeta(s)`$ in the critical strip satisfies $`\mathrm{Re}\rho=\tfrac12`$.

2. The generalized Riemann hypothesis for Dirichlet $`L`$-functions (GRH) is the proposition that for every integer $`q\ge1`$, every Dirichlet character $`\chi`$ modulo $`q`$ (principal or not, primitive or not), and every zero $`\rho`$ of $`L(s,\chi)`$ in the critical strip,

   $`\displaystyle \mathrm{Re}\rho=\tfrac12 .`$

3. GRH for primitive characters is the same proposition with $`\chi`$ restricted to primitive Dirichlet characters, that is, characters whose conductor equals their modulus (the modulus $`q=1`$, with $`L(s,\chi)=\zeta(s)`$, included).

4. The nonvanishing form of GRH is the proposition that for every integer $`q\ge1`$, every Dirichlet character $`\chi`$ modulo $`q`$, and every $`s\in\mathbb C`$ with $`\mathrm{Re}s>\tfrac12`$, other than the pole $`s=1`$ when $`\chi=\chi_0`$,

   $`\displaystyle L(s,\chi)\ne0 .`$
