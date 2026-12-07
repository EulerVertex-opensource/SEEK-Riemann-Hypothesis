---
type: definition
title: "Positivity of the Riemann form"
status: draft
depends_on: [grh_riemann_form, lib_riemann_form_hermitian, grh_fin_complex_space, grh_real_complex_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsPosRiemann"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "82-82"
  statement_hash: "26ceacd070c8"
  proof_hash: "26ceacd070c8"
uses_definitions: []
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed vector space](grh_fin_complex_space.md), and let $`B\in\mathcal L_{\mathbb R}(V,\mathcal L_{\mathbb C}(V,\mathbb C))`$ be a [real–complex form](grh_real_complex_form.md), where $`\mathcal L_{\mathbb K}(X,Y)`$ denotes the space of continuous $`\mathbb K`$-linear maps from $`X`$ to $`Y`$. Thus $`B`$ is real-linear in its first variable and complex-linear in its second. Its [Riemann form](grh_riemann_form.md) is the real bilinear form $`E_B\colon V\times V\to\mathbb R`$ defined for all $`u,v\in V`$ by

```math
E_B(u,v)=\frac{\mathrm{Im}\bigl(B(u,v)-B(v,u)\bigr)}{2\pi}.
```

We say that the Riemann form of $`B`$ is positive if for every $`u\in V`$ with $`u\ne 0`$,

```math
0< E_B(u,iu),
```

where $`iu`$ denotes complex scalar multiplication by the imaginary unit.

## Relation to the standard definition

When $`B(u,v)=\pi H(v,u)`$ for a Hermitian form $`H`$ in the sense of [Hermitian form, its alternating form](../library/birkenhake_complex_abelian_varieties/definitions/lib_riemann_form_hermitian.md) $`E=\mathrm{Im}H`$, and positivity, complex linear in the first variable, one has $`E_B(u,v)=E(v,u)`$ and hence $`E_B(u,iu)=E(iu,u)=H(u,u)`$. So the Riemann form of $`B`$ is positive exactly when $`H`$ is positive definite, which is the positivity condition of that definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L82-L82)

```lean
/-- The Riemann form E of B is positive: E(u, iu) > 0 for every u ≠ 0. -/
@[mk_iff pr_iff] class IsPosRiemann where riemannForm_pos : ∀ u ≠ 0, 0 < B.riemannForm u (I • u)
```
