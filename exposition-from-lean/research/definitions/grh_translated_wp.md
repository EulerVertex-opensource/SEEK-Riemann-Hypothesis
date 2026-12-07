---
type: definition
title: "Weierstrass ℘-function translated and normalized at a point of order two"
status: draft
depends_on: [grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.translatedWp"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "115-115"
  statement_hash: "2d9488e5dc06"
  proof_hash: "e93e980d5135"
uses_definitions: []
---

## Statement

Let $`d\in\mathbb N`$. A [CM lattice](grh_cm_lattice.md) $`C`$ with parameter $`d`$ consists of a period pair $`P`$, with associated lattice $`\Lambda_P`$, Weierstrass function $`\wp_P`$, and invariant $`g_2(P)`$, together with $`t,a_1\in\mathbb C`$ satisfying

```math
g_2(P)=12\wp_P(t)^2-4,\qquad 2t\in\Lambda_P,\qquad t\notin\Lambda_P,\qquad a_1^2=12\wp_P(t).
```

If $`d\ne 0`$, it is also required that $`ax\in\Lambda_P`$ for every $`a\in\mathcal O_{K_d}`$ and every $`x\in\Lambda_P`$, and that both $`\omega_dt\notin\Lambda_P`$ and $`\overline{\omega_d}t\notin\Lambda_P`$, where $`\omega_d=(1+i\sqrt d)/2`$. Here $`\mathcal O_{K_d}\subseteq\mathbb C`$ is the image in $`\mathbb C`$ of the ring of integers of $`\mathbb Q(i\sqrt d)`$ under the indicated algebra maps. These additional conditions apply only when $`d\ne 0`$.

For every $`z\in\mathbb C`$, we write $`\xi_C(z)`$ for the translated Weierstrass function

```math
\xi_C(z)=\wp_P(z+t)-\wp_P(t).
```

Here $`\wp_P`$ denotes the totally defined Weierstrass function on $`\mathbb C`$ that agrees with the classical Weierstrass $`\wp`$-function on $`\mathbb C\setminus\Lambda_P`$ and takes the value $`\wp_P(w)=0`$ for every $`w\in\Lambda_P`$. Thus the domain of $`\xi_C`$ is all of $`\mathbb C`$, and $`\xi_C(z)=-\wp_P(t)`$ whenever $`z+t\in\Lambda_P`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L115-L115)

```lean
/-- The function z ↦ ℘(z+t)−℘(t) for the lattice Λ and its 2-torsion point t. -/
def CMLattice.translatedWp := ℘[C.1] (z + C.t) - ℘[C.1] C.t
```
