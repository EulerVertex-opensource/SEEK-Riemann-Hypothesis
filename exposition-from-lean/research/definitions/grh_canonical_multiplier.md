---
type: definition
title: "Canonical multiplier of a complex-linear endomorphism"
status: draft
depends_on: [grh_riemann_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "canonicalMultiplier"
  module: "Lib.Shimura.ComplexTheta.CanonicalMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/ComplexTheta/CanonicalMultiplier.lean"
  lines: "18-18"
  statement_hash: "b9f9dbd1dda2"
  proof_hash: "c327feb1a285"
---

## Statement

Let $`V`$ be a finite-dimensional complex normed space, let $`B\colon V\times V\to\mathbb C`$ be a continuous form that is real-linear in its first argument and complex-linear in its second, and let $`b\colon V\to V`$ be a continuous complex-linear map. Let $`E_B\colon V\times V\to\mathbb R`$ be the real bilinear [Riemann form](grh_riemann_form.md)

```math
E_B(u,v)=\frac{\mathrm{Im}\bigl(B(u,v)-B(v,u)\bigr)}{2\pi}.
```

We write $`m_{B,b}\colon V\to\mathbb C`$ for the canonical multiplier associated with $`B`$ and $`b`$, defined for every $`x\in V`$ by

```math
m_{B,b}(x)=\exp\!\bigl(\pi i\,E_B(b(x),x)\bigr).
```

Here $`i`$ is the imaginary unit, $`\pi`$ and $`E_B(b(x),x)`$ are viewed as complex numbers, and $`\exp`$ is the complex exponential.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/ComplexTheta/CanonicalMultiplier.lean#L18-L18)

```lean
/-- The canonical multiplier x ↦ exp(πi E(bx, x)) attached to a complex-linear endomorphism b of
V, where E is the Riemann form of B. -/
def canonicalMultiplier x := (Real.pi * I * B.riemannForm (b x) x).exp
```
