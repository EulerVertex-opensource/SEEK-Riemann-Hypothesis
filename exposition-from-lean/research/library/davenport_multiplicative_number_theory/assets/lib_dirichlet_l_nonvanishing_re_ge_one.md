---
type: theorem
title: "Dirichlet L-functions do not vanish on Re s >= 1"
status: draft
source:
  kind: textbook
  paper_id: davenport_multiplicative_number_theory
  location: "§4 (6) p. 31, pp. 32–34 (PDF 42–45); §13 p. 84 (PDF 95); §14 Theorem p. 93 (PDF 104); §5 (3) p. 37 (PDF 48); §9 pp. 69–70 (PDF 80–81); §8 (a) p. 59 (PDF 70)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`q\ge1`$ be an integer, let $`\chi`$ be a Dirichlet character modulo $`q`$, and let $`L(s,\chi)=\sum_{n\ge1}\chi(n)n^{-s}`$ for $`\mathrm{Re}s>1`$, continued meromorphically to $`\mathbb C`$. Let $`\chi_0`$ be the principal character modulo $`q`$.

1. If $`\chi\ne\chi_0`$, then $`L(s,\chi)`$ is entire and $`L(s,\chi)\ne0`$ for every $`s`$ with $`\mathrm{Re}s\ge1`$.
2. For the principal character,

   $`\displaystyle L(s,\chi_0)=\zeta(s)\prod_{p\mid q}\bigl(1-p^{-s}\bigr),`$

   which is holomorphic on $`\mathbb C`$ except for a simple pole at $`s=1`$ with residue $`\prod_{p\mid q}(1-p^{-1})=\varphi(q)/q`$, and $`L(s,\chi_0)\ne0`$ for every $`s\ne1`$ with $`\mathrm{Re}s\ge1`$.
