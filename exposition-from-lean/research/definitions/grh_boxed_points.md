---
type: definition
title: "Boxed archimedean points of a filling"
status: draft
depends_on: [grh_frame_box, grh_box_size, grh_in_cut, grh_bessel_index, grh_bessel_size, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.boxedPoints"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "106-107"
  statement_hash: "d9a3b5ebefef"
  proof_hash: "f7111959d179"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a choice, for each infinite place, of a complex embedding inducing that place. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Fix a [filling datum](grh_filling_2.md) $`S`$ of shape $`\mathfrak{s}`$ over $`E`$, write $`b\in\mathbb R`$ for its real parameter, and put $`n=\varrho+1`$.

Write $`G_1`$ for the complex unitary group of the form with $`\varrho`$ hyperbolic planes, the identity Gram matrix on the summand $`X_0`$ indexed by $`\kappa`$, and Gram entry $`-1`$ on the line spanned by $`z`$. Its matrices are indexed by the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$. In the ordered Bessel frame $`(f_a)_{0\le a\le\varrho}`$, $`f_a=e_a`$ is the first-block coordinate basis vector at $`a`$ for $`0\le a<\varrho`$, and $`f_{\varrho}=z`$. Write $`\mathsf S`$ for the Bessel subgroup of $`G_1`$ associated with this frame. We write $`G_\infty^{\mathrm{box}}`$ for the set of boxed archimedean points of $`S`$: all functions $`y\colon V_E^\infty\to G_1`$ on the set $`V_E^\infty`$ of infinite places of $`E`$ such that, for every infinite place $`v`$, both

```math
\bigl(\forall a\in\{0,\ldots,\varrho\},\ \|y(v)^{-1}f_a\|_2\le b^{2n^2}\bigr)
\quad\text{and}\quad
\inf_{s\in\mathsf S}\bigl(\|s\,y(v)\|_{2\to2}+1\bigr)\le b^{6n+2}
```

hold. Here $`\|\cdot\|_2`$ is the standard Euclidean norm on the complex coordinate space, and $`\|\cdot\|_{2\to2}`$ is the corresponding matrix operator norm. The first bound is membership $`y(v)\in\mathrm{Box}(b^{2n^2})`$ in the [frame box](grh_frame_box.md) whose radius is the [box size](grh_box_size.md) $`b^{2n^2}`$, and the second is the [Bessel size cutoff](grh_in_cut.md) $`\lVert y(v)\rVert_{\mathsf S}\le b^{6n+2}`$ for the [Bessel size](grh_bessel_size.md) at $`b`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L106-L107)

```lean
/-- The set of archimedean points y such that at every infinite place y_v lies in `frameBox` of size
`Filling.boxSize` and `besselSize` y_v ≤ b^{6(ϱ+1)+2}. -/
def Filling.boxedPoints :=
  {y : NumberField.InfinitePlace E → 𝔰.G₁ | ∀ v, y v ∈ frameBox S.boxSize ∧ InCut (y v) S.b}
```
