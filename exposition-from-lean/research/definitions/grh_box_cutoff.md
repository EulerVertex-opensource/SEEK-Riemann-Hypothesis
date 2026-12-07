---
type: definition
title: "Box-Restricted Archimedean Cutoff for a Filling Class"
status: draft
depends_on: [grh_boxed_points, grh_class_cutoff, grh_filling_classes, grh_frame_box, grh_bessel_size, grh_class_unip, grh_class_unip0, grh_is_box_partition]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.boxCutoff"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "103-103"
  statement_hash: "cca0a6b67990"
  proof_hash: "8a4506a179ff"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`\mathfrak s`$ be a shape, and let $`S`$ be a filling over $`E`$ of shape $`\mathfrak s`$. Fix $`c\in \mathcal C_S`$, the [double-coset space](grh_filling_classes.md) for the standard unitary group on $`X_0`$ with right level the column level of $`S`$. Write $`G_1`$ for the complex unitary group of the form with $`\varrho`$ hyperbolic planes ($`\varrho`$ the number of hyperbolic planes of $`\mathfrak s`$), the identity form on $`X_0`$, and Gram entry $`-1`$ on $`z`$. Put $`Y=\prod_{v\in V_E^\infty}G_1`$, let $`b`$ be the scale of $`S`$, and put $`n=\varrho+1`$.

We write $`\beta^0_c\colon Y\to[0,\infty]`$ for the box-restricted cutoff

```math
\beta^0_c(y)=
\begin{cases}
\beta_c(y), & \text{if for every }v\in V_E^\infty,\ y_v\in\mathrm{Box}(b^{2n^2})\text{ and }\lVert y_v\rVert_{\mathsf S}\le b^{6n+2},\\
0, & \text{otherwise}.
\end{cases}
```

In other words, $`\beta^0_c`$ is $`\beta_c`$ times the indicator function of the set $`G_\infty^{\mathrm{box}}`$ of [boxed archimedean points](grh_boxed_points.md). Here $`y_v\in\mathrm{Box}(R)`$ means that $`y_v`$ lies in the [frame box](grh_frame_box.md): every inverse-transformed frame vector $`y_v^{-1}f_a`$ has Euclidean norm at most $`R`$, where the frame is $`(e_1,\ldots,e_\varrho,z)`$, and $`\lVert y_v\rVert_{\mathsf S}`$ is the [Bessel size](grh_bessel_size.md). The function $`\beta_c`$, the [archimedean cutoff](grh_class_cutoff.md) of the class $`c`$, is the pointwise product of two $`[0,\infty]`$-valued functions on $`Y`$. Let $`\mathsf U_c`$ be the [class unipotent group](grh_class_unip.md) of $`c`$ and $`\mathsf U_c^0=\mathsf U_c\cap\mathsf U^0`$ its [frame-fixing subgroup](grh_class_unip0.md). The first factor is the cutoff given by the [counting-measure cutoff for the archimedean image of a class unipotent subgroup](../assets/grh_exists_cutoff_class_unip.md), for $`\mathsf U_c^0`$ regarded as a subgroup of $`\mathsf U_c`$. It is measurable, and its translates under the archimedean images of the elements of $`\mathsf U_c^0`$ sum to $`1`$ at every $`y\in Y`$. The second is a fixed choice $`\omega`$ of a function that is a [box partition](grh_is_box_partition.md) for $`c`$, if such a function exists, and an arbitrary fixed function otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L103-L103)

```lean
/-- For a class c, the function equal to the cutoff β_c on the set `Filling.boxedPoints` and zero
outside it. -/
noncomputable def boxCutoff := S.boxedPoints.indicator (S.classCutoff c)
```
