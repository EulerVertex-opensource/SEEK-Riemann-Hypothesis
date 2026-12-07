---
type: definition
title: "Translated Weierstrass derivative with a linear correction"
status: draft
depends_on: [grh_translated_wp, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.translatedWpDeriv"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "118-118"
  statement_hash: "3075a350b77e"
  proof_hash: "1f1845b35709"
uses_definitions: []
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](grh_cm_lattice.md) with parameter $`d`$. Write $`P`$ for the period pair of $`C`$, $`\Lambda_C`$ for the associated lattice, and $`t,a_1\in\mathbb C`$ for its two complex numbers. It is required that $`2t\in\Lambda_C`$, $`t\notin\Lambda_C`$, $`g_2(P)=12\wp_P(t)^2-4`$, and $`a_1^2=12\wp_P(t)`$. If $`d\ne0`$, it is also required that $`ax\in\Lambda_C`$ for every $`a`$ in the image in $`\mathbb C`$ of the ring of integers of $`\mathbb Q(i\sqrt d)`$ and every $`x\in\Lambda_C`$, as well as $`\omega_d t\notin\Lambda_C`$ and $`\overline{\omega_d}\,t\notin\Lambda_C`$, where $`\omega_d=(1+i\sqrt d)/2`$.

For every $`z\in\mathbb C`$, let $`\xi_C`$ be the [translated Weierstrass function](grh_translated_wp.md), and write $`\eta_C`$ for the translated Weierstrass derivative:

```math
\xi_C(z)=\wp_P(z+t)-\wp_P(t),\qquad
\eta_C(z)=\frac{\wp'_P(z+t)-a_1\xi_C(z)}{2}.
```

Here $`\wp_P`$ and $`\wp'_P`$ denote the totally defined Weierstrass function of $`P`$ and its derivative on $`\mathbb C`$ that agree with the classical Weierstrass $`\wp`$-function and $`\wp'`$-function on $`\mathbb C\setminus\Lambda_C`$ and take the values $`\wp_P(w)=0`$ and $`\wp'_P(w)=0`$ for every $`w\in\Lambda_C`$. Thus the domain of $`\eta_C`$ is all of $`\mathbb C`$, and whenever $`z+t\in\Lambda_C`$ one has $`\xi_C(z)=-\wp_P(t)`$ and $`\eta_C(z)=a_1\wp_P(t)/2`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L118-L118)

```lean
/-- The function φ(z)=½(℘′(z+t)−a₁ξ(z)), where ξ(z)=℘(z+t)−℘(t). -/
def CMLattice.translatedWpDeriv := (℘'[C.1] (z + C.t) - C.a₁ * C.translatedWp z) / 2
```
