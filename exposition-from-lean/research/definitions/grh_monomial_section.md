---
type: definition
title: "Monomial section in theta, squared sigma, and the phi–theta cube"
status: draft
depends_on: [grh_cm_lattice_theta, grh_phi_theta_cube, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.monomialSection"
  module: "Lib.CM.Sigma.PadicSeriesDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/PadicSeriesDefs.lean"
  lines: "22-23"
  statement_hash: "f50052548fb5"
  proof_hash: "2a93849a23f7"
uses_definitions: []
---

## Statement

Let $`d\in\mathbb N`$, let $`C`$ be a [CM lattice](grh_cm_lattice.md) with parameter $`d`$, and let $`(a,b,c)\in\mathbb N\times(\mathbb N\times\mathbb N)`$. We write $`M_{a,b,c}\colon\mathbb C\to\mathbb C`$ for the monomial section of $`C`$, defined for every $`z\in\mathbb C`$ by

```math
M_{a,b,c}(z)=\theta_C(z)^a\bigl((\sigma_C(z)^2)^b G_C(z)^c\bigr).
```

Here $`\sigma_C`$ is the chosen odd sigma function of the underlying period pair of $`C`$, normalized by $`\sigma_C'(0)=1`$. Write $`t\in\mathbb C`$ and $`a_1\in\mathbb C`$ for the two complex numbers of $`C`$, and let $`A`$ be the area of the underlying period lattice. The twisted translate used to define $`\theta_C`$ is the function

```math
T_C(z)=\exp\!\left(-\frac{\pi}{A}\left(z\overline t+\frac{|t|^2}{2}\right)\right)\sigma_C(z+t).
```

The remaining factors, the [normalized twisted sigma translate](grh_cm_lattice_theta.md) $`\theta_C`$ and the [sigma–theta expression](grh_phi_theta_cube.md) $`G_C`$, are defined by

```math
\theta_C(z)=\frac{T_C(z)}{T_C(0)},\qquad
G_C(z)=\sigma_C(z)\left[\sigma_C'(z)\theta_C(z)-\sigma_C(z)\left(\theta_C'(z)+\frac{a_1}{2}\theta_C(z)\right)\right].
```

Division uses the convention $`u/0=0`$. The derivatives are complex derivatives, with the convention that the derivative is zero at a point of nondifferentiability. All products and powers of functions are pointwise, and a zeroth power is $`1`$ even at a zero of the base.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/PadicSeriesDefs.lean#L22-L23)

```lean
/-- For a triple (a, b, c) of natural numbers, the function θ^a·σ^{2b}·G^c on ℂ, with σ the
sigma function and G = `CMLattice.phiThetaCube` the entire function φθ³. -/
@[local simp] noncomputable def CMLattice.monomialSection :=
  C.θ ^ x.1 * ((C.σ ^ 2) ^ x.2.1 * C.phiThetaCube ^ x.2.2)
```
