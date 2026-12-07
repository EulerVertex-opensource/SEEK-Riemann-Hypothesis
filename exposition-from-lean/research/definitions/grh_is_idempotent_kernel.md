---
type: definition
title: "Continuous integrable idempotent kernel on a group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsIdempotentKernel"
  module: "Lib.DiscreteSeries.CuspKernel.CircleMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/CircleMean.lean"
  lines: "84-89"
---

## Statement

Let $`G`$ be a group equipped with a topology and a measure (denoted by the default measure on $`G`$). A function $`e : G \to \mathbb{C}`$ is a *continuous integrable idempotent kernel* if it satisfies:
1. $`e`$ is continuous;
2. $`e`$ is integrable on $`G`$;
3. $`e(g^{-1}) = \overline{e(g)}`$ for all $`g \in G`$;
4. $`e(1) \neq 0`$;
5. for all $`x, y \in G`$,

   $`\displaystyle \int_G e(z)\, e\bigl((zx)^{-1} y\bigr)\, dz = \frac{e(x^{-1})}{e(1)}\, e(y).`$

The Bochner integral on the left is defined to be zero whenever its integrand is nonintegrable with respect to the default measure on $`G`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/CircleMean.lean#L84-L89)

```lean
structure IsIdempotentKernel (e : G → ℂ) where
  continuous : Continuous e
  integrable : Integrable e
  apply_inv g : e g⁻¹ = conj (e g)
  apply_one_ne_zero : e 1 ≠ 0
  convolution_eq x y : ∫ z, e z * e ((z * x)⁻¹ * y) = e x⁻¹ / e 1 * e y
```
