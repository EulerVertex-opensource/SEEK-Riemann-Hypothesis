---
type: definition
title: "Normalized twisted sigma translate at a two-torsion point"
status: draft
depends_on: [grh_twisted_translate, lib_normalized_sigma_function, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.θ"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "112-112"
  statement_hash: "665033a1a1c8"
  proof_hash: "030ec8446a72"
uses_definitions: []
---

## Statement

For each $`d\in\mathbb N`$ and each [CM lattice](grh_cm_lattice.md) $`C`$ for $`d`$, we write $`\theta_C\colon\mathbb C\to\mathbb C`$ for the function defined below. The data of $`C`$ consist of the period pair $`L`$ of $`C`$ and two complex numbers $`t`$ and $`a_1`$. Write $`\Lambda`$ for the lattice of $`L`$, $`A=\mathrm{area}(L)`$ for its area, and $`g_2(L)`$ and $`\wp_L`$ for its Weierstrass invariant and function. It is required that $`g_2(L)=12\wp_L(t)^2-4`$, $`t+t\in\Lambda`$, $`t\notin\Lambda`$, and $`a_1^2=12\wp_L(t)`$. When $`d\ne0`$, it is further required that $`ax\in\Lambda`$ for every $`a\in\mathcal O_{K_d}`$ and every $`x\in\Lambda`$, and that both $`\omega t`$ and $`\overline\omega t`$ lie outside $`\Lambda`$. Here $`\mathcal O_{K_d}`$ is the image in $`\mathbb C`$ of the ring of integers of the field $`\mathbb Q(i\sqrt d)`$ under the canonical algebra maps, and $`\omega=(1+i\sqrt d)/2`$.

Set $`H_L(y,z)=(\pi/A)\overline y z`$. The function $`\sigma_L`$ is the chosen [odd entire sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) with complex derivative $`1`$ at $`0`$ and with the transformation law

```math
\sigma_L(z+\ell)=\varepsilon_L(\ell)\exp\!\left(H_L(\ell,z)+\tfrac12 H_L(\ell,\ell)\right)\sigma_L(z)
```

for every $`\ell\in\Lambda`$ and $`z\in\mathbb C`$, where $`\varepsilon_L(w)=1`$ if $`w/2\in\Lambda`$ and $`\varepsilon_L(w)=-1`$ otherwise. For $`m\in\mathbb N`$, $`y\in\mathbb C`$, and $`f\colon\mathbb C\to\mathbb C`$, the [twisted translation](grh_twisted_translate.md) is

```math
(\mathrm{sh}^{(m)}_y f)(z)=\exp\!\left(-m\bigl(H_L(y,z)+\tfrac12 H_L(y,y)\bigr)\right)f(z+y).
```

For every $`z\in\mathbb C`$, define

```math
\theta_C(z)=\frac{(\mathrm{sh}^{(1)}_t\sigma_L)(z)}{(\mathrm{sh}^{(1)}_t\sigma_L)(0)}
=\frac{\exp\!\left(-\frac{\pi}{A}\left(z\overline t+\frac{|t|^2}{2}\right)\right)\sigma_L(z+t)}{\exp\!\left(-\frac{\pi}{A}\frac{|t|^2}{2}\right)\sigma_L(t)}.
```

The quotient uses the convention $`u/0=0`$ for complex division. If the denominator is nonzero, $`\theta_C(0)=1`$. If the denominator is zero, the formula gives zero at every $`z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L112-L112)

```lean
/-- The function z ↦ (U_tσ)(z)/(U_tσ)(0): the twisted translate of the sigma function by the
2-torsion point t, normalised to 1 at 0. -/
def CMLattice.θ := C.twistedTranslate 1 C.t C.σ z / C.twistedTranslate 1 C.t C.σ 0
```
