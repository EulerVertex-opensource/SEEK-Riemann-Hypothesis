---
type: definition
title: "Spread condition for a family of complex linear maps"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsSpread"
  module: "New.Heights.OneDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/OneDeterminant.lean"
  lines: "90-92"
  statement_hash: "f1f9bc7e609b"
  proof_hash: "54a379018b9f"
---

## Statement

A family of linear maps is $`\eta`$-spread if every subspace of the target has a sufficiently small inverse image under at least one map in the family.

Let $`V`$ and $`W`$ be complex vector spaces, $`S`$ any index set, $`B:S\to\mathrm{Hom}_{\mathbb C}(V,W)`$, and $`\eta\in\mathbb R`$. Write $`d(U)=\dim_{\mathbb C}U`$, meaning the complex dimension when it is finite and $`0`$ when it is infinite. We say that $`B`$ is $`\eta`$-spread if
```math
\forall F\leq_{\mathbb C}W,\quad
\exists s\in S,\quad
d\bigl(B(s)^{-1}(F)\bigr)
\leq
\left(\frac{1+d(F)/d(W)}{2}+\eta\right)d(V).
```
Here $`F`$ ranges over all complex linear subspaces of $`W`$, and $`B(s)^{-1}(F)=\{v\in V:B(s)(v)\in F\}`$. All dimensions in the displayed inequality are viewed as real numbers, and division is real division with $`a/0=0`$. There is no restriction on $`\eta`$, no nonemptiness assumption on $`S`$, and no finite-dimensionality assumption on $`V`$ or $`W`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/OneDeterminant.lean#L90-L92)

```lean
def IsSpread {W} [AddCommMonoid W] [Module ℂ W] (B : S → V →ₗ[ℂ] W) η :=
  ∀ F : Submodule .., let φ : ℝ := finrank ℂ F / finrank ℂ W
  ∃ s, finrank ℂ (comap (B s) F) ≤ ((1 + φ) / 2 + η) * finrank ℂ V
```
