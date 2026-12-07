---
type: theorem
title: "Composition law of the translation operators $U_x$"
status: draft
source:
  kind: textbook
  paper_id: birkenhake_complex_abelian_varieties
  location: "Group law (2) of G(L), §6.1, p. 148 (PDF 158); commutator, Prop. 6.3.1, p. 151 (PDF 161); action (1) on canonical theta functions, §6.4, p. 154 (PDF 164)"
depends_on: []
uses_definitions: [lib_theta_translation_operators, lib_riemann_form_hermitian]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`V`$ be a finite-dimensional complex vector space, $`H`$ a Hermitian form on $`V`$ (complex linear in the first variable) with $`E=\mathrm{Im}H`$, and for $`x\in V`$ let $`U_x`$ be the operator $`(U_xf)(v)=\exp\bigl(-\pi H(v,x)-\frac{\pi}{2}H(x,x)\bigr)f(v+x)`$ on functions $`f\colon V\to\mathbb C`$. Then for all $`x,y\in V`$,

```math
U_xU_y=\exp\bigl(-\pi i\,E(x,y)\bigr)\,U_{x+y},
\qquad
U_xU_yU_x^{-1}U_y^{-1}=\exp\bigl(-2\pi i\,E(x,y)\bigr).
```

Consequently, if $`\Lambda\subset V`$ is a lattice with $`E(\Lambda,\Lambda)\subseteq\mathbb Z`$, $`\chi`$ is a semicharacter for $`H`$ on $`\Lambda`$, and $`x\in\Lambda(H)=\{v\in V:E(v,\Lambda)\subseteq\mathbb Z\}`$, then $`U_x`$ commutes with every $`U_\lambda`$, $`\lambda\in\Lambda`$, and hence maps the space of canonical theta functions for $`(H,\chi)`$ (the holomorphic $`f`$ with $`U_\lambda f=\chi(\lambda)f`$ for every $`\lambda\in\Lambda`$) into itself.
