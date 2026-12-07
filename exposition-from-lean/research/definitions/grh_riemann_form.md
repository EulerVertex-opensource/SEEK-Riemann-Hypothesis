---
type: definition
title: "The Riemann form as an additive map"
status: draft
depends_on: [grh_real_complex_form, lib_riemann_form_hermitian, grh_fin_complex_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealComplexForm.riemannForm"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "65-66"
  statement_hash: "87b11d23c5c5"
  proof_hash: "c3eb97cbd08b"
uses_definitions: []
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed vector space](grh_fin_complex_space.md), viewed over $`\mathbb R`$ by restriction of scalars. Let $`\mathcal L_{\mathbb R}(V,\mathcal L_{\mathbb C}(V,\mathbb C))`$ be the additive group of [real–complex forms](grh_real_complex_form.md), the continuous real-linear maps from $`V`$ to the space of continuous complex-linear maps $`V\to\mathbb C`$, with its operator norm and with addition defined pointwise. Write $`B(u,v)=B(u)(v)`$.

For $`B\in\mathcal L_{\mathbb R}(V,\mathcal L_{\mathbb C}(V,\mathbb C))`$, we write $`E_B`$ for the Riemann form of $`B`$, the real-valued $`\mathbb R`$-bilinear form on $`V`$ whose value at $`u,v\in V`$ is

```math
E_B(u,v)=\frac{\mathrm{Im}\bigl(B(u,v)-B(v,u)\bigr)}{2\pi}.
```

For fixed $`B`$, the formula is real-linear in each argument. The map $`B\mapsto E_B`$, from $`\mathcal L_{\mathbb R}(V,\mathcal L_{\mathbb C}(V,\mathbb C))`$ to the additive group of real-valued $`\mathbb R`$-bilinear forms on $`V`$, preserves zero and addition, so $`E_0=0`$ and $`E_{B_1+B_2}=E_{B_1}+E_{B_2}`$ for all $`B_1,B_2\in\mathcal L_{\mathbb R}(V,\mathcal L_{\mathbb C}(V,\mathbb C))`$.

## Relation to the standard definition

When $`B(u,v)=\pi H(v,u)`$ for a Hermitian form $`H`$ in the sense of [Hermitian form, its alternating form](../library/birkenhake_complex_abelian_varieties/definitions/lib_riemann_form_hermitian.md) $`E=\mathrm{Im}H`$, and positivity, complex linear in the first variable, the Riemann form is
```math
E_B(u,v)=-\mathrm{Im}H(u,v)=E(v,u),
```
the alternating form $`E=\mathrm{Im}H`$ of that definition with its arguments exchanged. For a general real–complex form $`B`$, the form $`E_B`$ need not be of this kind.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L65-L66)

```lean
/-- The Riemann form of B: the real bilinear form (u, v) ↦ Im(B(u, v) − B(v, u))/(2π) on V, as
an additive map in B. -/
def RealComplexForm.riemannForm : RealComplexForm V →+ LinearMap.BilinForm ℝ V := .mk' (fun B ↦ by
  apply mk₂ ℝ fun u v ↦ (B u v - B v u).im / (2 * π) <;> simp <;> grind) (by simp [ext_iff₂]; grind)
```
