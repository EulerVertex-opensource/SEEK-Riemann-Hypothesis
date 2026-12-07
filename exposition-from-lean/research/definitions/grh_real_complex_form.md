---
type: definition
title: "Continuous forms real-linear in the first variable and complex-linear in the second"
status: draft
depends_on: [grh_fin_complex_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealComplexForm"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "37-37"
  statement_hash: "be214bca4d24"
  proof_hash: "6f15864cac76"
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed vector space](grh_fin_complex_space.md). Write $`\mathcal L_{\mathbb K}(X,Y)`$ for the space of continuous $`\mathbb K`$-linear maps from $`X`$ to $`Y`$. We write

```math
\mathcal L_{\mathbb R}\bigl(V,\mathcal L_{\mathbb C}(V,\mathbb C)\bigr)
```

for the space of real–complex forms on $`V`$. An element is an assignment $`u\mapsto T_u`$, where each $`T_u\colon V\to\mathbb C`$ is continuous and complex-linear. The assignment is real-linear and continuous for the operator norm on $`\mathcal L_{\mathbb C}(V,\mathbb C)`$. Here $`V`$ and the space of operators are viewed as real vector spaces by restriction of scalars. The corresponding form is $`B(u,v)=T_u(v)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L37-L37)

```lean
/-- The continuous complex-valued forms B(u, v) on V that are real-linear in u and
complex-linear in v. -/
abbrev RealComplexForm V [FinComplexSpace V] := V →L[ℝ] V →L[ℂ] ℂ
```
