---
type: definition
title: "Appell–Humbert conditions for a form and a function"
status: draft
depends_on: [grh_lattice_form_2, grh_riemann_form, grh_fin_complex_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsAppellHumbert"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "76-79"
  statement_hash: "1cb075354920"
  proof_hash: "d587611607ab"
uses_definitions: []
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed vector space](grh_fin_complex_space.md), and let $`L`$ be a $`\mathbb Z`$-submodule of $`V`$, viewed as an additive subgroup. Let $`B`$ be a continuous real-linear map from $`V`$ to the space of continuous complex-linear maps $`V\to\mathbb C`$, a [real–complex form tagged](grh_lattice_form_2.md) by $`L`$; the tag imposes no further condition on $`B`$. Write $`B(u,v)=B(u)(v)`$. Let $`\chi\colon V\to\mathbb C`$ be any function. Define the real bilinear [Riemann form](grh_riemann_form.md) of $`B`$ by

```math
E_B(u,v)=\frac{\mathrm{Im}\bigl(B(u,v)-B(v,u)\bigr)}{2\pi}\qquad(u,v\in V).
```

We say that $`(B,\chi)`$ is Appell–Humbert data for $`L`$ if the following three conditions hold.

1. For every $`u,v\in V`$, $`\mathrm{Re}B(u,v)=\mathrm{Re}B(v,u)`$.
2. For every $`l\in L`$, $`|\chi(l)|=1`$.
3. For every $`l\in L`$ and every $`m\in L`$, the semicharacter identity holds:

```math
\chi(l+m)=\chi(l)\chi(m)\exp\bigl(\pi i\,E_B(m,l)\bigr),
```

where $`\exp`$ is the complex exponential and $`i`$ is the imaginary unit.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L76-L79)

```lean
/-- Appell–Humbert data: Re B is symmetric, and on L one has |χ| = 1 and χ(l + m) =
χ(l)χ(m)·exp(πi E(m, l)), E the Riemann form of B. -/
@[mk_iff] class IsAppellHumbert (B : LatticeForm L) (χ : V → ℂ) where
  re_symm u v : (B u v).re = (B v u).re
  norm_eq_one : ∀ l ∈ L, ‖χ l‖ = 1
  semicharacter : ∀ᵉ (l ∈ L) (m ∈ L), χ (l + m) = χ l * χ m * exp (π * I * B.riemannForm m l)
```
