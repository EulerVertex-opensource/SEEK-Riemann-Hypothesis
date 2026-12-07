---
type: definition
title: "Nearness of a rational unitary element"
status: draft
depends_on: [grh_boxed_points, grh_rat_to_inf, grh_filling_g_2, grh_bessel_size]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.IsNear"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "111-111"
  statement_hash: "e5c1c14b8200"
  proof_hash: "ee5cfeccb420"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`\mathfrak s`$ be a shape, and let $`S`$ be filling data for $`E`$ and $`\mathfrak s`$. Write $`\varrho`$ for the hyperbolic rank of $`\mathfrak s`$, $`N`$ for the prime of $`S`$, and $`b`$ for the real parameter of $`S`$. Let $`\gamma\in G_S(E)`$, the [unitary group](grh_filling_g_2.md) over $`E`$ for the Hermitian form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$.

Let $`G_1`$ be the complex unitary group of $`\mathfrak s`$, for the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-1)`$. The archimedean group is the product of one copy of $`G_1`$ for each infinite place $`v`$ of $`E`$, with multiplication and inversion taken componentwise. Write $`\gamma_\infty`$ for the [rescaled archimedean image](grh_rat_to_inf.md) of $`\gamma`$: the tuple obtained by the diagonal adelic embedding, followed at each infinite place by evaluation and the prescribed diagonal change of basis to $`G_1`$.

Let $`G_\infty^{\mathrm{box}}`$ be the set of [boxed archimedean points](grh_boxed_points.md) of $`S`$: the tuples $`y=(y_v)_v`$ in this product such that, at every infinite place $`v`$, both conditions hold:

- Every vector $`y_v^{-1}f_a`$ of the inverse-transformed frame $`(f_a)_a=(e_1,\ldots,e_{\varrho},z)`$ has Euclidean norm at most $`b^{2(\varrho+1)^2}`$.
- The [Bessel size](grh_bessel_size.md) $`\lVert y_v\rVert_{\mathsf S}`$ is at most $`b^{6(\varrho+1)+2}`$.

We say that $`\gamma`$ is near for $`S`$ if

```math
\exists y\in G_\infty^{\mathrm{box}}\quad \gamma_\infty^{-1}y\in G_\infty^{\mathrm{box}}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L111-L111)

```lean
/-- The rational element γ is near: there is an archimedean point y such that both y and γ⁻¹y
lie in the set `Filling.boxedPoints` of boxed points. -/
def Filling.IsNear := ∃ y ∈ S.boxedPoints, (S.ratToInf γ)⁻¹ * y ∈ S.boxedPoints
```
