---
type: definition
title: "Twisted translation for a scaled Hermitian form"
status: draft
depends_on: [grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.twistedTranslate"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "100-100"
  statement_hash: "ec0ca229d805"
  proof_hash: "648d16329f7a"
uses_definitions: []
---

## Statement

Let $`d\in\mathbb N`$, let $`C`$ be a [CM lattice](grh_cm_lattice.md) with parameter $`d`$ and with underlying period pair $`(\omega_1,\omega_2)`$, and set $`A=|\mathrm{Im}(\overline{\omega_1}\omega_2)|`$. For $`m\in\mathbb N`$, $`y\in\mathbb C`$, and any function $`f\colon\mathbb C\to\mathbb C`$, we write $`\mathrm{sh}^{(m)}_y f\colon\mathbb C\to\mathbb C`$ for the twisted translate, defined by
```math
(\mathrm{sh}^{(m)}_y f)(z)=\exp\!\left(-m\frac{\pi}{A}\left(z\overline y+\frac{|y|^2}{2}\right)\right) f(z+y),\qquad z\in\mathbb C.
```
Here $`\exp`$ is the complex exponential and $`m`$ acts by natural-number scaling of the Hermitian form. For fixed $`C`$, $`m`$, and $`y`$, this is a complex-linear operator on the space of all functions $`\mathbb C\to\mathbb C`$. In particular, $`m=0`$ gives ordinary translation.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L100-L100)

```lean
/-- The twisted translation by y for the form mH: (U^m_y F)(z) = exp(−mπ(zȳ + |y|²/2)/A)·F(z +
y), A the area of Λ. -/
abbrev CMLattice.twistedTranslate y f := (m • C.hermitianForm).thetaShift y f
```
