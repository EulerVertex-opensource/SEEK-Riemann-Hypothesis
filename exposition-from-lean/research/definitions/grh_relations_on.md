---
type: definition
title: "Matrix-valued linear relations on a submodule"
status: draft
depends_on: [grh_rel_eval]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "relationsOn"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "51-51"
  statement_hash: "c9ad6d5f2378"
  proof_hash: "ac4c5f7676f6"
---

## Statement

Let $`O`$ be a commutative ring, let $`\Gamma`$ be an arbitrary index set, let $`n`$ be a finite index set, and let $`Z`$ be an $`O`$-submodule of the module of functions $`\Gamma\to O^n`$ with pointwise operations. Write $`\mathrm{Mat}_{n\times n}(O)`$ for the matrices over $`O`$ whose rows and columns are indexed by $`n`$. We write $`Z^\perp`$ for the set of finitely supported functions $`f\colon\Gamma\to\mathrm{Mat}_{n\times n}(O)`$ such that, for every $`z\in Z`$,

```math
\sum_{\gamma\in\mathrm{supp}(f)} f(\gamma)z(\gamma)=0\quad\text{in }O^n.
```

Here $`\mathrm{supp}(f)=\{\gamma\in\Gamma:f(\gamma)\ne 0\}`$ is finite, and the product uses ordinary matrix multiplication with $`z(\gamma)`$ viewed as a column vector. An empty sum is the zero vector. In terms of the [evaluation](grh_rel_eval.md) $`f\cdot z`$, this says $`Z^\perp=\{f:\ f\cdot z=0\ \forall z\in Z\}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L51-L51)

```lean
/-- The linear relations of Z: the finitely supported matrix-valued f on Γ with Σ_γ f(γ)z(γ) = 0
in O^n for all z in Z. -/
def relationsOn := {f : _ →₀ Matrix n n O | ∀ z ∈ Z, relEval O f z = 0}
```
