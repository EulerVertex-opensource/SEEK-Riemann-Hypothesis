---
type: theorem
title: "Nonvanishing of the discriminant of a lattice"
status: draft
source:
  kind: textbook
  paper_id: silverman_arithmetic_elliptic_curves
  location: "Proposition VI.3.6(a) and its proof, §VI.3, p. 170 (PDF p. 190)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Lambda=\mathbb Z\omega_1+\mathbb Z\omega_2\subset\mathbb C`$ be a lattice with Weierstrass function $`\wp`$ and invariants $`g_2=60\sum_{\omega\ne0}\omega^{-4}`$ and $`g_3=140\sum_{\omega\ne0}\omega^{-6}`$ (sums over $`\omega\in\Lambda\setminus\{0\}`$). Put $`e_1=\wp(\omega_1/2)`$, $`e_2=\wp(\omega_2/2)`$, $`e_3=\wp((\omega_1+\omega_2)/2)`$. Then $`e_1,e_2,e_3`$ are pairwise distinct,
```math
4x^3-g_2x-g_3=4(x-e_1)(x-e_2)(x-e_3),
```
and consequently the discriminant
```math
\Delta(\Lambda)=g_2^3-27g_3^2
```
is nonzero.
