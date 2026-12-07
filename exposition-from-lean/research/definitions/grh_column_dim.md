---
type: definition
title: "Dimension of the column space of a filling"
status: draft
depends_on: [grh_filling_classes, grh_bessel_coord, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_std_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.columnDim"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "268-268"
  statement_hash: "92e4ab6bc20f"
  proof_hash: "e268483c1345"
uses_definitions: []
---

## Statement

The column dimension of a filling $`S`$ is the number of double-coset classes of $`S`$ times the number of tuples of Bessel indices.

**Definition.** Let $`E`$ be a field equipped with a [CM type](grh_cm_type_2.md), let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md), and let $`S`$ be a [filling datum](grh_filling_2.md) for $`E`$ and $`\mathfrak s`$. We write

```math
\dim_{\mathrm{col}}S \;=\; |\mathcal C_S| \cdot |I_S| \;\in\; \mathbb{N}.
```

Here:

- $`\mathcal C_S`$ is the [set of classes](grh_filling_classes.md) of $`S`$, the double coset space $`\Gamma_f\backslash G_f/K_c`$, where $`\Gamma_f`$ is the subgroup attached to the [standard definite space](grh_std_space_2.md) on $`\kappa`$ and $`K_c`$ is the column level of $`S`$. It is finite by the finiteness of the class set of a level subgroup of finite type.
- $`I_S=\prod_{v\in V_E^\infty}I_v`$ is the set of [Bessel coordinate tuples](grh_bessel_coord.md), where $`I_v`$ is the coordinate index set of the local Bessel system $`S_v`$. Each $`I_v`$ is finite, and the product is finite since $`E`$ has finitely many infinite places.
- $`|\cdot|`$ is the number of elements of a finite set, and the product is multiplication in $`\mathbb{N}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L268-L268)

```lean
def columnDim := card S.Classes * card S.BesselCoord
```
