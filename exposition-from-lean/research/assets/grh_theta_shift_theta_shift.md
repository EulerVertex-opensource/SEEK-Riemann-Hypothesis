---
type: lemma
title: "Composition law for Appell–Humbert theta shifts"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_theta_shift, grh_riemann_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsAppellHumbert.thetaShift_thetaShift"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "158-159"
  statement_hash: "df2756045ccc"
  proof_hash: "50484c490ab8"
---

## Statement

Let $`V`$ be a finite-dimensional complex normed vector space, let $`L\subseteq V`$ be a $`\mathbb Z`$-submodule, and let $`\chi,f:V\to\mathbb C`$ be functions. Let $`B\in\mathcal L_{\mathbb R}(V,\mathcal L_{\mathbb C}(V,\mathbb C))`$ be a continuous real-linear map into the space of continuous complex-linear functionals on $`V`$, and write its value at $`(x,y)`$ as $`B(x,y)`$. Define its [Riemann form](../definitions/grh_riemann_form.md) by
```math
E_B(x,y)=\frac{\mathrm{Im}(B(x,y)-B(y,x))}{2\pi}.
```
Assume that $`(B,\chi)`$ satisfies the Appell–Humbert conditions: $`\mathrm{Re}B(x,y)=\mathrm{Re}B(y,x)`$ for all $`x,y\in V`$, $`|\chi(\ell)|=1`$ for every $`\ell\in L`$, and for every $`\ell\in L`$ and every $`m\in L`$,
```math
\chi(\ell+m)=\chi(\ell)\chi(m)\exp\bigl(\pi i E_B(m,\ell)\bigr).
```
For $`a\in V`$, define the [twisted translation](../definitions/grh_theta_shift.md) $`\mathrm{sh}^B_a`$ on functions $`g:V\to\mathbb C`$ by
```math
(\mathrm{sh}^B_a g)(z)=\exp\left(-B(a,z)-\tfrac12 B(a,a)\right)g(z+a).
```
Then for every $`u,v\in V`$,
```math
\mathrm{sh}^B_u(\mathrm{sh}^B_v f)=\exp\bigl(\pi i E_B(u,v)\bigr)\,\mathrm{sh}^B_{u+v}f,
```
where the scalar multiplication on the right is pointwise.

## Proof

Expanding by additivity, the exponent of $`\mathrm{sh}^B_u(\mathrm{sh}^B_vf)`$ at $`z`$ exceeds that of $`\mathrm{sh}^B_{u+v}f`$ by $`\tfrac12(B(u,v)-B(v,u))`$. Since $`\mathrm{Re}B`$ is symmetric, this number is purely imaginary with imaginary part $`\pi E_B(u,v)`$, so it equals $`\pi iE_B(u,v)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L158-L159)

```lean
lemma IsAppellHumbert.thetaShift_thetaShift u v : B.thetaShift u (B.thetaShift v f) = exp (π * I *
  B.riemannForm u v) • B.thetaShift (u + v) f := by simp [← exp_add]; grind [sub_eq_riemannForm]
```
