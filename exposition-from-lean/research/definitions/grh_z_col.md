---
type: definition
title: "The standard basis column for the distinguished coordinate $z$"
status: draft
depends_on: [grh_shape_z, grh_shape_2, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.zCol"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "50-50"
  statement_hash: "82a540199c48"
  proof_hash: "3c1321dd57c7"
uses_definitions: [grh_incl_matrix]
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$ is a distinguished index. Let $`\mathbf{1}=\{*\}`$ be the singleton index set, let $`I=I_{\mathrm{Bessel}}`$ be the [Bessel index set](grh_bessel_index.md), and let $`z\in I`$ be the [index](grh_shape_z.md) of $`z`$:

```math
I=\{0,\dots,\varrho-1\}\sqcup\bigl((\kappa\sqcup\mathbf{1})\sqcup\{0,\dots,\varrho-1\}\bigr),
\qquad
z=*\in\kappa\sqcup\mathbf{1}\subset I.
```

Thus $`z`$ is the point of the singleton summand of the middle block $`\kappa\sqcup\mathbf 1`$. We write $`[z]\in M_{I\times\mathbf{1}}(\mathbb C)`$ for the column matrix given by

```math
[z]_{i,*}=(\mathrm{Id}_{I})_{i,z}=\begin{cases}1,&i=z,\\0,&i\ne z,\end{cases}
\qquad i\in I.
```

It is the [inclusion matrix](grh_incl_matrix.md) $`\mathrm{incl\,matrix}_{\mathbb C}(u)`$ of the map $`u\colon\mathbf 1\to I`$, $`*\mapsto z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L50-L50)

```lean
/-- The complex matrix with a single column, the standard basis vector z. -/
abbrev Shape.zCol := inclMatrix ℂ fun _ : Unit ↦ 𝔰.z
```
