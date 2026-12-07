---
type: definition
title: "Degree-$`m`$ theta sections of a CM lattice"
status: draft
depends_on: [grh_multiplier, grh_cm_lattice, grh_riemann_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.sections"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "108-108"
  statement_hash: "4c8c767d10e3"
  proof_hash: "dc0e83aff588"
uses_definitions: []
---

## Statement

For $`d\in\mathbb N`$, a [CM lattice](grh_cm_lattice.md) $`C`$ for $`d`$, and $`m\in\mathbb N`$, let $`L`$ be the period pair of $`C`$, with periods $`\omega_1,\omega_2`$, lattice $`\Lambda=\Lambda_L\subseteq\mathbb C`$, and distinguished point $`t`$ of $`C`$. Set $`A=\mathrm{area}(L)=|\mathrm{Im}(\overline{\omega_1}\omega_2)|`$ and let $`H=H_L`$ be the Hermitian form $`H(u,v)=(\pi/A)\overline u\,v`$ for $`u,v\in\mathbb C`$, with the real factor viewed in $`\mathbb C`$. Write $`E_H`$ for the [Riemann form](grh_riemann_form.md) associated to $`H`$. Define $`\varepsilon_L(\ell)`$ to be $`1`$ if $`\ell/2\in\Lambda`$ and $`-1`$ otherwise. The [multiplier](grh_multiplier.md) on $`\mathbb C`$ is $`\chi_C(\ell)=\varepsilon_L(\ell)\exp(2\pi i E_H(\ell,t))`$.

The degree-$`m`$ sections, denoted $`\Theta_C(m)`$, form the complex submodule of $`\mathbb C^{\mathbb C}`$ consisting of the entire functions $`f:\mathbb C\to\mathbb C`$ such that for every $`\ell\in\Lambda`$ and every $`z\in\mathbb C`$,

```math
f(z+\ell)=\chi_C(\ell)^m\exp\!\left(mH(\ell,z)+\frac{mH(\ell,\ell)}{2}\right)f(z).
```

The submodule uses pointwise addition and complex scalar multiplication. The power of the multiplier is pointwise, and at $`m=0`$ the transformation law is $`f(z+\ell)=f(z)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L108-L108)

```lean
/-- The sections of degree m: theta functions for the lattice Λ with hermitian form mH and
multiplier χ^m, with H = `PeriodPair.hermitianForm` and χ = `CMLattice.multiplier`. -/
abbrev CMLattice.sections := (m • C.hermitianForm).thetaSpace (C.multiplier ^ m)
```
