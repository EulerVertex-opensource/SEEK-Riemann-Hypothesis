---
type: definition
title: "Central projection in the complex group algebra"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "IsCentralProj"
  module: "Lib.General.Groups.CentralProjections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CentralProjections.lean"
  lines: "22-22"
  statement_hash: "a6c83d917a12"
  proof_hash: "8e454dafb351"
---

## Statement

A central projection in the complex group algebra of a group $`H`$ is an idempotent element whose coefficient function is a [class function](grh_is_class_function.md).

Let $`e\in\mathbb{C}[H]`$, where $`\mathbb{C}[H]`$ is the monoid algebra of $`H`$ over $`\mathbb{C}`$. Write $`e = \sum_{h\in H} e(h)\, h`$, where $`e(h)\in\mathbb{C}`$ is the coefficient of the basis element $`h`$ and only finitely many coefficients are nonzero. The predicate is

```math
\mathrm{is\,central\,idempotent}(e) \;:\iff\; \big(e\cdot e = e\big)\ \wedge\ \Big(\forall g\in H,\ \forall x\in H,\ e\big(x g x^{-1}\big) = e(g)\Big).
```

Here $`e\cdot e`$ is the product in $`\mathbb{C}[H]`$, namely convolution. The quantifier order in the class-function condition is $`\forall g\,\forall x`$. The condition says that the coefficient function is constant on conjugacy classes of $`H`$. The group $`H`$ may be finite or infinite.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CentralProjections.lean#L22-L22)

```lean
def IsCentralProj (e : ℂ[H]) := IsIdempotentElem e ∧ IsClassFunction e.coeff
```
