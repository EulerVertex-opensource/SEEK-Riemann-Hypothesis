---
type: definition
title: "Pullback of a real–complex form"
status: draft
depends_on: [grh_fin_complex_space, grh_real_complex_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealComplexForm.pullForm"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "54-55"
  statement_hash: "9a5c0cf3aceb"
  proof_hash: "f9eda9c473f7"
uses_definitions: []
---

## Statement

Let $`V`$ and $`V'`$ be [finite-dimensional complex normed spaces](grh_fin_complex_space.md), let $`\varphi\colon V'\to V`$ be a continuous complex-linear map, and let $`B\in\mathcal L_{\mathbb R}(V,\mathcal L_{\mathbb C}(V,\mathbb C))`$ be a [real–complex form](grh_real_complex_form.md) on $`V`$. Here $`\mathcal L_{\mathbb R}(V,\mathcal L_{\mathbb C}(V,\mathbb C))`$ consists of continuous real-linear maps from $`V`$, regarded as a real normed space, to the normed space $`\mathcal L_{\mathbb C}(V,\mathbb C)`$ of continuous complex-linear maps $`V\to\mathbb C`$, equipped with the operator norm.

We write $`\varphi^*B`$ for the pullback of $`B`$ along $`\varphi`$: the continuous real-linear map from $`V'`$ to the space of continuous complex-linear maps $`V'\to\mathbb C`$ that sends $`u`$ to $`B(\varphi(u))\circ\varphi`$. Thus for every $`u,v\in V'`$,
```math
\bigl((\varphi^*B)(u)\bigr)(v)
= B(\varphi(u))(\varphi(v)).
```
The first argument is handled by composing $`B`$ with $`\varphi`$ viewed as a real-linear map. The second argument is handled by precomposing the resulting complex-linear functional with $`\varphi`$. This precomposition operator is itself viewed as real-linear in the outer composition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L54-L55)

```lean
/-- The pull-back (u, v) ↦ B(φu, φv) of B along a continuous complex-linear map φ from V' to V. -/
@[simps! apply_apply] def RealComplexForm.pullForm :=
  (φ.precomp ℂ).restrictScalars ℝ ∘L B ∘L φ.restrictScalars ℝ
```
