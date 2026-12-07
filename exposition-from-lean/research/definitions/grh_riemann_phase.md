---
type: definition
title: "Riemann phase of a real–complex form"
status: draft
depends_on: [grh_riemann_form, lib_riemann_form_hermitian, grh_fin_complex_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealComplexForm.riemannPhase"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "70-70"
  statement_hash: "bc9d705cbf06"
  proof_hash: "4f697f6d1c45"
uses_definitions: []
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed vector space](grh_fin_complex_space.md). Let $`B\colon V\to\mathcal L_{\mathbb C}(V,\mathbb C)`$ be continuous and real-linear, where $`\mathcal L_{\mathbb C}(V,\mathbb C)`$ is the normed space of continuous complex-linear maps from $`V`$ to $`\mathbb C`$, equipped with the operator norm. Write $`B(u,v)=B(u)(v)`$. For any $`u,v\in V`$, the Riemann phase of $`B`$ at $`(u,v)`$ is the complex number

```math
e^{2\pi i\,E_B(u,v)},\qquad E_B(u,v)=\frac{\mathrm{Im}\bigl(B(u,v)-B(v,u)\bigr)}{2\pi}.
```

Here $`E_B`$ is the real-valued [Riemann form](grh_riemann_form.md) of $`B`$, and its value is viewed as a complex number in the exponent. The phase has modulus one.

## Relation to the standard definition

When $`B(u,v)=\pi H(v,u)`$ for a Hermitian form $`H`$ in the sense of [Hermitian form, its alternating form](../library/birkenhake_complex_abelian_varieties/definitions/lib_riemann_form_hermitian.md) $`E=\mathrm{Im}H`$, and positivity, complex linear in the first variable, one has $`E_B=-E`$ with $`E=\mathrm{Im}H`$. The Riemann phase $`e^{2\pi i\,E_B(u,v)}=\exp(-2\pi i\,E(u,v))`$ is then the pairing $`e_E(u,v)`$ of that definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L70-L70)

```lean
/-- The complex number exp(2πi E(u, v)) of modulus one, where E is the Riemann form
`RealComplexForm.riemannForm` of B. -/
abbrev RealComplexForm.riemannPhase : ℂ := 𝐞 (B.riemannForm u v)
```
