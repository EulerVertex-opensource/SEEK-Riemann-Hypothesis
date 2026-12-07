---
type: definition
title: "Weyl kernel polynomial"
status: draft
depends_on: [grh_row_subst, grh_highest_poly]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylKernel"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "190-190"
  statement_hash: "6e79c52e6973"
  proof_hash: "0a95a1866a49"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`n_\tau`$ be a finite set for each $`\tau\in\Phi`$. Write $`r_\tau=|n_\tau|`$ and $`S=\bigsqcup_{\tau\in\Phi}n_\tau`$. Given $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$ and an array $`y:S\times\mathbb N\to R`$, we write $`f^+_\kappa(y^{\mathsf T}X)`$ ($`n`$ implicit) for the Weyl kernel, a polynomial in $`R[X_{(\tau,a),j}\mid (\tau,a)\in S,\ j\in\mathbb N]`$.

For each $`\tau`$, let $`Y_\tau`$ have entries $`y((\tau,a),i)`$ for $`a\in n_\tau`$ and $`0\le i< r_\tau`$, and let $`X_\tau`$ have entries $`X_{(\tau,a),j}`$ for $`a\in n_\tau`$ and $`j\in\mathbb N`$. The blockwise [row substitution](grh_row_subst.md) sends the variable in block $`\tau`$, row $`i< r_\tau`$, and column $`j`$ to
```math
(Y_\tau^{\mathsf T}X_\tau)_{i,j}=\sum_{a\in n_\tau}y((\tau,a),i)X_{(\tau,a),j}.
```
Applying this substitution to the product of leading principal minors (the [highest polynomial](grh_highest_poly.md) $`f^+_{\kappa,r}`$) gives
```math
f^+_\kappa(y^{\mathsf T}X)
=\prod_{\tau\in\Phi}\ \prod_{0\le h< r_\tau}
\det\!\left(\bigl((Y_\tau^{\mathsf T}X_\tau)_{i,j}\bigr)_{0\le i,j< h}\right)^{\kappa(\tau)(h)}.
```
Indices start at zero. The determinant of the $`0\times0`$ matrix and any empty product are both $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L190-L190)

```lean
/-- For an array y over R, the polynomial x ↦ f(yᵀx), taken blockwise with the first |n_τ|
columns of y, f the product of leading minors `highestPoly`. -/
def weylKernel := rowSubst (fun τ ↦ of fun i ↦ (y ⟨⟨τ, ·⟩, i.1⟩)) (highestPoly R κ (rankAt n))
```
