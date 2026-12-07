---
type: definition
title: "The complex multiplier attached to a CM lattice"
status: draft
depends_on: [grh_sigma_sign, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.multiplier"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "104-104"
  statement_hash: "05fffc8656dd"
  proof_hash: "71970efd1d29"
uses_definitions: []
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](grh_cm_lattice.md) with parameter $`d`$, with underlying period pair $`L=(\omega_1,\omega_2)`$, period lattice $`\Lambda_L=\mathbb Z\omega_1+\mathbb Z\omega_2`$, and distinguished point $`t\in\mathbb C`$. Set $`A=|\mathrm{Im}(\overline{\omega_1}\omega_2)|`$. The Hermitian form and its associated Riemann form are given for $`u,v\in\mathbb C`$ by

```math
H(u,v)=\frac{\pi}{A}\,\overline u\,v,\qquad E(u,v)=\frac{\mathrm{Im}(H(u,v)-H(v,u))}{2\pi}.
```

We write $`\chi_C\colon\mathbb C\to\mathbb C`$ for the multiplier of $`C`$, the function given for every $`\ell\in\mathbb C`$ by

```math
\chi_C(\ell)=\begin{cases}
\exp(2\pi i E(\ell,t)), & \ell/2\in\Lambda_L,\\
-\exp(2\pi i E(\ell,t)), & \ell/2\notin\Lambda_L.
\end{cases}
```

The parameter $`d`$ may be zero, and the formula applies to all complex inputs $`\ell`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L104-L104)

```lean
/-- The multiplier l ↦ ±exp(2πi E(l,t)), with sign + exactly when l/2 ∈ Λ, and E the Riemann
form of H. -/
def CMLattice.multiplier l := sigmaSign C.1 l * C.hermitianForm.riemannPhase l C.t
```
