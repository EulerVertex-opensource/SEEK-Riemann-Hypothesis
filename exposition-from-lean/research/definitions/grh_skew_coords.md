---
type: definition
title: "Real-linear coordinate map for complex matrices"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "skewCoords"
  module: "Lib.DiscreteSeries.Haar.UnitaryNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/UnitaryNorm.lean"
  lines: "33-34"
  statement_hash: "c2f72544332c"
  proof_hash: "40d3fbc10c92"
---

## Statement

For any index set $`n`$, we write $`\mathrm{sc}\colon M_n(\mathbb C)\to M_n(\mathbb R)`$ for the real coordinate map defined as follows. For every complex matrix $`X`$ and every $`a,b\in n`$, it is given entrywise by

```math
\bigl(\mathrm{sc}(X)\bigr)_{ab}
=\frac{\mathrm{Re}(X_{ab})+\mathrm{Im}(X_{ab})}{\begin{cases}1 & a=b,\\ \sqrt{2} & a\ne b.\end{cases}}
```

It is real-linear: $`\mathrm{sc}(X+Y)=\mathrm{sc}(X)+\mathrm{sc}(Y)`$ for all complex matrices $`X,Y`$, and $`\mathrm{sc}(rX)=r\mathrm{sc}(X)`$ for every $`r\in\mathbb R`$ and every complex matrix $`X`$. Both identities hold entrywise because real and imaginary parts are real-linear and the denominator depends only on $`a,b`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/UnitaryNorm.lean#L33-L34)

```lean
/-- The real linear map sending a complex matrix x to the real matrix with entries Re x_ab + Im
x_ab, divided by √2 off the diagonal; a left inverse of `skewOfReal`. -/
noncomputable def skewCoords : Matrix n n ℂ →ₗ[ℝ] Matrix n n ℝ := by use! (fun x ↦
  Matrix.of fun a b ↦ ((x a b).re + (x a b).im) / ite (a = b) 1 √2) <;> simp [funext_iff] <;> grind
```
