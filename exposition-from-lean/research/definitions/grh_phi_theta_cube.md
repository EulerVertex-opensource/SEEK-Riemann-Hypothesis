---
type: definition
title: "The sigma–theta expression for the theta cube"
status: draft
depends_on: [grh_cm_lattice_theta, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.phiThetaCube"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "121-121"
  statement_hash: "ccef9aa721ce"
  proof_hash: "2d2836fa07a2"
uses_definitions: []
---

## Statement

For each $`d\in\mathbb N`$ and each [CM lattice](grh_cm_lattice.md) $`C`$ with parameter $`d`$, we write $`G_C`$ for the function on all of $`\mathbb C`$ defined by

```math
G_C(z)=\sigma(z)\left[\sigma'(z)\theta(z)-\sigma(z)\left(\theta'(z)+\frac{a_1}{2}\theta(z)\right)\right].
```

All products and sums in this formula are pointwise. The primes denote the complex derivative, with the convention that it is zero at a point where the function is not complex differentiable.

The data of $`C`$ are a period pair $`L`$ with lattice $`\Lambda`$ and two complex numbers $`t,a_1`$. It is required that $`2t\in\Lambda`$, $`t\notin\Lambda`$, $`g_2(L)=12\wp_L(t)^2-4`$, and $`a_1^2=12\wp_L(t)`$. If $`d\ne0`$, it is also required that $`ax\in\Lambda`$ for every $`a\in\mathcal O_{K_d}`$ and $`x\in\Lambda`$, and that both $`\omega_d t\notin\Lambda`$ and $`\overline{\omega_d}\,t\notin\Lambda`$, where $`\omega_d=(1+i\sqrt d)/2`$ and $`\mathcal O_{K_d}\subseteq\mathbb C`$ is the image in $`\mathbb C`$ of the ring of integers of $`\mathbb Q(i\sqrt d)`$.

Writing $`A`$ for the area of $`\Lambda`$, the function $`\sigma`$ is the chosen odd entire theta function of $`L`$ with $`\sigma'(0)=1`$. Its transformation law, for every $`\lambda\in\Lambda`$ and $`z\in\mathbb C`$, is

```math
\sigma(z+\lambda)=\varepsilon(\lambda)\exp\!\left(\frac{\pi}{A}\left(\overline\lambda z+\frac{|\lambda|^2}{2}\right)\right)\sigma(z),
```

where $`\varepsilon(\lambda)=1`$ if $`\lambda/2\in\Lambda`$ and $`-1`$ otherwise. The function $`\theta`$ is the [normalized twisted sigma translate](grh_cm_lattice_theta.md) at $`t`$, defined by

```math
F(z)=\exp\!\left(-\frac{\pi}{A}\left(z\overline t+\frac{|t|^2}{2}\right)\right)\sigma(z+t),
\qquad \theta(z)=\frac{F(z)}{F(0)}.
```

The quotient uses the convention that division by zero gives zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L121-L121)

```lean
/-- The entire function G = σ·(σ′θ − σθ′ − ½a₁σθ), which equals φθ³ off t + Λ. -/
def CMLattice.phiThetaCube := C.σ * (deriv C.σ * C.θ - C.σ * (deriv C.θ + (C.a₁ / 2) • C.θ))
```
