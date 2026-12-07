---
type: definition
title: "Twisted translation as an endomorphism of the theta space"
status: draft
depends_on: [grh_real_complex_form_dual_lattice, grh_theta_shift, grh_fin_complex_space, grh_is_appell_humbert, grh_theta_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsAppellHumbert.thetaShiftEnd"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "205-206"
  statement_hash: "4364d756c113"
  proof_hash: "63c85242729e"
uses_definitions: []
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed vector space](grh_fin_complex_space.md), $`L`$ a $`\mathbb Z`$-submodule of $`V`$, $`B\colon V\to \mathcal L_{\mathbb C}(V,\mathbb C)`$ a continuous real-linear map, and $`\chi\colon V\to\mathbb C`$ a function. Write $`B(u,v)=B(u)(v)`$ and define
```math
E_B(u,v)=\frac{\mathrm{Im}(B(u,v)-B(v,u))}{2\pi}.
```
Assume that $`(B,\chi)`$ is [Appell–Humbert data](grh_is_appell_humbert.md) for $`L`$: $`\mathrm{Re}B(u,v)=\mathrm{Re}B(v,u)`$ for all $`u,v\in V`$, $`|\chi(l)|=1`$ for all $`l\in L`$, and
```math
\chi(l+m)=\chi(l)\chi(m)\exp\bigl(\pi i E_B(m,l)\bigr)
\qquad(l,m\in L).
```
Let $`\Theta_L(B,\chi)`$ be the [theta space](grh_theta_space.md), the complex vector space of functions $`f\colon V\to\mathbb C`$ that are complex differentiable everywhere and satisfy
```math
f(z+l)=\chi(l)\exp\bigl(B(l,z)+B(l,l)/2\bigr)f(z)
\qquad(l\in L,\ z\in V).
```
For each element $`a`$ of the [dual lattice](grh_real_complex_form_dual_lattice.md) $`L^\perp`$, meaning a vector $`a\in V`$ with $`E_B(a,l)\in\mathbb Z`$ for every $`l\in L`$, we write $`\mathrm{sh}^B_a\colon\Theta_L(B,\chi)\to\Theta_L(B,\chi)`$ for the complex-linear endomorphism
```math
(\mathrm{sh}^B_a f)(z)=\exp\bigl(-B(a,z)-B(a,a)/2\bigr)f(z+a)
\qquad(f\in\Theta_L(B,\chi),\ z\in V).
```
The endomorphism is the restriction of the complex-linear [twisted translation](grh_theta_shift.md) $`\mathrm{sh}^B_a`$ on all functions $`V\to\mathbb C`$. The definition consists of the displayed function together with its membership in $`\Theta_L(B,\chi)`$, which holds because twisted translation by an element $`a\in L^\perp`$ maps a function $`f\in\Theta_L(B,\chi)`$ into $`\Theta_L(B,\chi)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L205-L206)

```lean
/-- For Appell–Humbert data and a in the dual lattice of L, the twisted translation `thetaShift` by
a, as an endomorphism of the theta functions of type (B, χ). -/
abbrev IsAppellHumbert.thetaShiftEnd (a : B.dualLattice) := (B.thetaShift a).restrict fun _ ↦
  hB.thetaShift_mem_of_dual a.2
```
