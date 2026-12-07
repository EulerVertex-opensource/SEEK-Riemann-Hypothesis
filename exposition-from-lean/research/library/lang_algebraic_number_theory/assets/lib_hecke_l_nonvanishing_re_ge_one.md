---
type: theorem
title: "Hecke L-functions do not vanish on Re s >= 1"
status: draft
source:
  kind: textbook
  paper_id: lang_algebraic_number_theory
  location: "Nonvanishing: Ch. XV §4, Theorem 2, p. 313 (PDF p. 314) and Theorem 3, p. 314 (PDF p. 315); continuation: Ch. XIV §7 Theorems 12-13, pp. 295-296 (PDF pp. 297-298), §8 L(s,chi) and Theorem 14, p. 299 (PDF p. 301)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with idele group $`\mathbb A_K^\times`$, and let $`\chi\colon\mathbb A_K^\times/K^\times\to\{z\in\mathbb C:|z|=1\}`$ be a continuous character (a unitary Hecke character). Let $`S`$ be a finite set of places of $`K`$ containing the archimedean places and the finite places at which $`\chi`$ is ramified, that is, at which $`\chi`$ is nontrivial on the local unit group. For a finite place $`v\notin S`$ write $`\chi(\mathfrak p_v)=\chi_v(\varpi_v)`$ for a uniformizer $`\varpi_v`$ of $`K_v`$, and $`\mathfrak N\mathfrak p_v`$ for the absolute norm. The partial Hecke $`L`$-function
```math
L_S(s,\chi)=\prod_{v\notin S}\bigl(1-\chi(\mathfrak p_v)\,\mathfrak N\mathfrak p_v^{-s}\bigr)^{-1}
```
converges absolutely and is nonzero for $`\mathrm{Re}s>1`$, and it extends to a meromorphic function on $`\mathbb C`$. Moreover:

1. If $`\chi`$ is not of the form $`x\mapsto|x|_{\mathbb A}^{i\tau}`$ for any $`\tau\in\mathbb R`$, then $`L_S(s,\chi)`$ is holomorphic and nonzero at every $`s`$ with $`\mathrm{Re}s\ge1`$.
2. If $`\chi=|\cdot|_{\mathbb A}^{i\tau}`$ with $`\tau\in\mathbb R`$, then $`L_S(s,\chi)=\zeta_{K,S}(s+i\tau)`$, where $`\zeta_{K,S}`$ is the Dedekind zeta function with the Euler factors at $`S`$ removed; it is holomorphic and nonzero at every $`s`$ with $`\mathrm{Re}s\ge1`$ except for a simple pole at $`s=1-i\tau`$.
